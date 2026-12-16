# CKS Practice Exercises: Network Exposure, Tokens, Upgrades and Runtime Analysis

Each exercise follows the same layout: **Environment → Setup → Task → Validate → Solution (collapsed)**. Try the task, run the validation, and only open the solution if you are stuck or want to compare.

**Environment key**
- ✅ Any cluster: works on a kubeadm homelab or on iximiuzlab
- 🔧 Needs setup: extra install or a specific cluster feature (stated in the flag)
- ⚠️ Ubuntu required: needs Ubuntu node features (none in this set)

`k` stands for `kubectl`. Nodes are called `k8s-cp` (control plane), `k8s-w1` and `k8s-w2` (workers). Adjust the names to your cluster.

| # | Topic | Environment | Time |
|---|---|---|---|
| 56 | NetworkPolicy variants and protecting the node metadata endpoint | 🔧 CNI that enforces NetworkPolicy (Calico or Cilium, not plain Flannel) | 12 min |
| 57 | Reducing the exposure of a web UI (Kubernetes Dashboard) | ✅ Any cluster (needs internet access to GitHub) | 12 min |
| 58 | ServiceAccount tokens: lifetime, audience, revocation | ✅ Any cluster (needs `jq`) | 12 min |
| 59 | Upgrade readiness: version skew, dry-run, drain and uncordon | ✅ Any kubeadm cluster | 12 min |
| 60 | Behavioural analysis of a container with strace | 🔧 `strace`, `crictl`, root on a worker | 10 min |
| 61 | Static analysis of manifests with KubeLinter | 🔧 KubeLinter binary | 8 min |

---

## 56. NetworkPolicy variants and protecting the node metadata endpoint

**Environment:** 🔧 Needs a CNI that **enforces** NetworkPolicy (Calico, Cilium). Plain Flannel accepts the objects and silently ignores them. The metadata part uses an external IP as a stand-in and needs outbound internet from the pods. · **Time:** 12 min

**Setup**
```bash
kubectl create ns np-a
kubectl create ns np-b
kubectl label ns np-b team=blue
kubectl -n np-a run web --image=busybox:1.36 --labels=app=web --port=80 -- \
  sh -c 'mkdir -p /www && echo web > /www/index.html && httpd -f -p 80 -h /www'
kubectl -n np-a expose pod web --port=80
kubectl -n np-b run client --image=busybox:1.36 --labels=app=client -- sleep 3600
kubectl run outsider --image=busybox:1.36 -- sleep 3600           # in the default namespace, no team label
```

**Task**
1. From `client` (namespace `np-b`) reach the service in `np-a` by its **fully qualified name**.
2. In `np-a`, create a policy that denies **all ingress** to every pod. Then add a second policy that **allows all ingress**. Show the effect of each and explain the result. Delete the allow-all policy afterwards.
3. Allow ingress to pods labelled `app=web` on TCP 80 **only from namespaces labelled `team=blue`**. Show that `client` works and `outsider` does not.
4. In `np-b`, restrict **egress** of all pods so that they may reach everything **except** the single address `1.1.1.1` (a stand-in for a cloud metadata endpoint such as `169.254.169.254`). In-cluster traffic and DNS must keep working.

**Validate**
```bash
kubectl -n np-b exec client -- wget -qO- -T3 http://web.np-a.svc.cluster.local             # web (before step 2)
kubectl -n np-b exec client -- wget -qO- -T3 http://web.np-a.svc.cluster.local             # step 3: web
kubectl exec outsider -- wget -qO- -T3 http://web.np-a.svc.cluster.local                   # step 3: wget: download timed out
kubectl -n np-b exec client -- wget --spider -T3 http://1.1.1.1                            # step 4: download timed out (blocked)
kubectl -n np-b exec client -- wget --spider -T3 http://1.0.0.1                            # step 4: any HTTP answer or error, but NOT a timeout
kubectl -n np-b exec client -- wget -qO- -T3 http://web.np-a.svc.cluster.local             # step 4: still resolves (and works if np-a allows it)
```

<details>
<summary>Show solution</summary>

**Step 1**
```bash
kubectl -n np-b exec client -- wget -qO- -T3 http://web.np-a.svc.cluster.local
```
**Step 2**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: np-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-ingress
  namespace: np-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - {}
```
With only the first policy, everything to `np-a` pods times out. With **both**, everything works again: policies are **additive** allow-lists, and `ingress: [{}]` is one rule that allows all sources. Delete `allow-all-ingress` before continuing.

**Step 3**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-blue
  namespace: np-a
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          team: blue
    ports:
    - protocol: TCP
      port: 80
```
**Step 4**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: block-metadata
  namespace: np-b
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 1.1.1.1/32
    - namespaceSelector: {}
```
On a cloud node, use `169.254.169.254/32` in `except` and test with `curl -m 3 http://169.254.169.254/` from a pod.

**Why**
- Service names resolve as `<service>.<namespace>.svc.cluster.local`. The short name only works inside the same namespace.
- **Empty `podSelector: {}` selects all pods** in the namespace. A policy with no `ingress` rules and `policyTypes: [Ingress]` means "allow nothing in". A policy with `ingress: [{}]` means "allow everything in". They look similar and do opposite things.
- `namespaceSelector` matches namespace **labels**. The label `kubernetes.io/metadata.name` is set automatically on every namespace and is the safe way to select one by name.
- Cloud providers expose instance metadata (and often credentials) on `169.254.169.254`. A compromised pod can use it to steal the node's cloud identity, so deny that address in egress policies for workload namespaces.
- `ipBlock` is meant for **cluster-external** addresses. Some CNIs (Cilium) don't apply it to in-cluster pod IPs, which is why the policy adds `namespaceSelector: {}` for cluster traffic. Check your CNI's behaviour before relying on it.

</details>

---

## 57. Reducing the exposure of a web UI (Kubernetes Dashboard)

**Environment:** ✅ Any cluster with internet access for the manifest. The Dashboard project is archived, but the v2.7.0 manifest remains available and is only used here as a realistic example of a risky web UI. Needs `jq`. · **Time:** 12 min

**Setup**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
kubectl -n kubernetes-dashboard rollout status deploy/kubernetes-dashboard --timeout=120s
# make it risky
kubectl -n kubernetes-dashboard patch svc kubernetes-dashboard -p '{"spec":{"type":"NodePort"}}'
kubectl -n kubernetes-dashboard create sa dashboard-admin
kubectl create clusterrolebinding dashboard-admin --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:dashboard-admin
kubectl -n kubernetes-dashboard patch deploy kubernetes-dashboard --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--enable-skip-login"}]'
```

**Task**
1. Audit the exposure: how is the Service reachable from outside the cluster? Which subjects tied to the Dashboard have `cluster-admin`? Is login skipping enabled?
2. Reduce the exposure: the Service must **not** be reachable from outside the cluster (access only through a tunnel from the admin's workstation).
3. Remove the over-privileged binding and create a ServiceAccount `dashboard-viewer` with **read-only** access cluster-wide, without access to Secrets.
4. Disable login skipping.
5. Show that the Dashboard is still reachable through the tunnel.

**Validate**
```bash
kubectl -n kubernetes-dashboard get svc kubernetes-dashboard                                  # TYPE ClusterIP
kubectl get clusterrolebinding -o json | jq -r '.items[] | select(.roleRef.name=="cluster-admin") | select(.subjects[]?.namespace=="kubernetes-dashboard") | .metadata.name'   # no output
kubectl auth can-i list pods -A --as system:serviceaccount:kubernetes-dashboard:dashboard-viewer          # yes
kubectl auth can-i get secrets -A --as system:serviceaccount:kubernetes-dashboard:dashboard-viewer        # no
kubectl auth can-i delete pods -A --as system:serviceaccount:kubernetes-dashboard:dashboard-viewer        # no
kubectl -n kubernetes-dashboard get deploy kubernetes-dashboard -o jsonpath='{.spec.template.spec.containers[0].args}'   # no --enable-skip-login
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443 &  curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:8443/   # 200
```

<details>
<summary>Show solution</summary>

**Step 1: audit**
```bash
kubectl -n kubernetes-dashboard get svc kubernetes-dashboard                       # NodePort: reachable on every node's IP
kubectl get clusterrolebinding -o json | jq -r '.items[] | select(.roleRef.name=="cluster-admin") | "\(.metadata.name): \([.subjects[]? | "\(.kind)/\(.namespace // "-")/\(.name)"] | join(", "))"'
kubectl -n kubernetes-dashboard get deploy kubernetes-dashboard -o jsonpath='{.spec.template.spec.containers[0].args}'
```
**Steps 2-4**
```bash
kubectl -n kubernetes-dashboard patch svc kubernetes-dashboard --type=merge -p '{"spec":{"type":"ClusterIP","ports":[{"port":443,"targetPort":8443,"nodePort":null}]}}'
kubectl delete clusterrolebinding dashboard-admin
kubectl -n kubernetes-dashboard delete sa dashboard-admin
kubectl -n kubernetes-dashboard create sa dashboard-viewer
kubectl create clusterrolebinding dashboard-viewer --clusterrole=view --serviceaccount=kubernetes-dashboard:dashboard-viewer
kubectl -n kubernetes-dashboard edit deploy kubernetes-dashboard     # delete the line: - --enable-skip-login
```
If the Service patch is rejected because of the leftover `nodePort`, run `kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard`, set `type: ClusterIP` and delete the `nodePort:` line.

**Step 5**
```bash
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443
# browse to https://localhost:8443 and log in with a token:
kubectl -n kubernetes-dashboard create token dashboard-viewer
```
**Why**
- A Dashboard is a graphical front end to the API with whatever permissions its ServiceAccount (or the logged-in token) has. Exposed on a NodePort with `cluster-admin`, it is a one-click cluster takeover for anyone who can reach the port, which is how real clusters have been compromised.
- Keep the Service `ClusterIP` and reach it with `kubectl port-forward` or `kubectl proxy` from an authenticated workstation.
- Give the UI the **least** privilege it needs: the built-in `view` role is read-only and excludes Secrets.
- `--enable-skip-login` lets anyone enter the UI without a token, which means they act as the Dashboard's own ServiceAccount.
- Prefer short-lived tokens (`kubectl create token`) over long-lived Secret tokens for logging in.

</details>

---

## 58. ServiceAccount tokens: lifetime, audience, revocation

**Environment:** ✅ Any cluster (needs `jq`) · **Time:** 12 min

**Setup**
```bash
kubectl create ns tok
kubectl -n tok create sa app-sa
# helper: decode the payload of a JWT
jwt() { jq -R 'split(".")[1] | gsub("-";"+") | gsub("_";"/") | @base64d | fromjson'; }
API=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
```

**Task**
1. Request a token for `app-sa` valid for 10 minutes, decode it, and report its expiry, audience and subject.
2. Create pod `projected` with **automatic token mounting disabled** and an explicitly **projected** token at `/var/run/secrets/tokens/api-token` with audience `my-audience` and a 10-minute lifetime. Decode the token from inside the pod and compare its claims with the first token.
3. Create a **long-lived** token Secret for `app-sa` (type `kubernetes.io/service-account-token`). Decode it and report what is missing compared with the bound tokens.
4. Prove the API server accepts the long-lived token, then **revoke** it by deleting the Secret and prove it is rejected.

**Validate**
```bash
kubectl -n tok create token app-sa --duration 10m | jwt | jq '{exp, aud, sub}'
kubectl -n tok exec projected -- cat /var/run/secrets/tokens/api-token | jwt | jq '{exp, aud, pod: ."kubernetes.io".pod.name}'   # aud ["my-audience"], pod "projected"
kubectl -n tok get secret app-sa-token -o jsonpath='{.data.token}' | base64 -d | jwt | jq 'has("exp")'       # false
T=$(kubectl -n tok get secret app-sa-token -o jsonpath='{.data.token}' | base64 -d)
curl -sk -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $T" $API/api/v1/namespaces/tok/pods          # 403 (authenticated, no RBAC)
kubectl -n tok delete secret app-sa-token
curl -sk -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $T" $API/api/v1/namespaces/tok/pods          # 401 (rejected)
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
kubectl -n tok create token app-sa --duration 10m
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: projected
  namespace: tok
spec:
  serviceAccountName: app-sa
  automountServiceAccountToken: false
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
    volumeMounts:
    - name: api-token
      mountPath: /var/run/secrets/tokens
      readOnly: true
  volumes:
  - name: api-token
    projected:
      sources:
      - serviceAccountToken:
          path: api-token
          audience: my-audience
          expirationSeconds: 600
```
**Step 3**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-sa-token
  namespace: tok
  annotations:
    kubernetes.io/service-account.name: app-sa
type: kubernetes.io/service-account-token
```
Apply it, wait a few seconds for the token controller to fill in the token, then run the validation commands.

**Why**
- **Bound** tokens (from `kubectl create token` or a projected volume) expire (`exp`), carry an **audience** (`aud`), and for pods are tied to the pod object (the `kubernetes.io` claim lists the pod and its UID). They stop working when the pod is deleted and the kubelet rotates them before expiry.
- A token meant for another service should carry that service's **audience**, so it can't be replayed against the API server (and vice versa).
- A **legacy** Secret-based token has **no expiry** and works until the Secret or the ServiceAccount is deleted. That makes a leaked token dangerous. Kubernetes no longer creates them automatically, so a request for one should be treated as a smell.
- `401` means "I don't know who you are" (invalid or revoked token). `403` means "I know who you are, and you are not allowed". The change from 403 to 401 after deleting the Secret shows the token was revoked.
- `automountServiceAccountToken: false` plus an explicit projected token gives the pod **only** the credential it needs, with the lifetime and audience you choose.

</details>

---

## 59. Upgrade readiness: version skew, dry-run, drain and uncordon

**Environment:** ✅ Any kubeadm cluster with internet access. Nothing in this exercise upgrades the cluster. · **Node:** `k8s-cp` and `k8s-w1` · **Time:** 12 min

**Setup**
```bash
kubectl create deploy web --image=nginx --replicas=3
kubectl get pods -o wide
```

**Task**
1. Record the versions of `kubeadm`, `kubectl`, `kubelet` and the API server, and state whether the current skew is allowed.
2. Ask kubeadm which versions you can upgrade to. Run a **dry run** of the upgrade to the next patch or minor version it offers (or `kubeadm upgrade diff` if the cluster is already current).
3. Drain `k8s-w1` as you would before upgrading a worker, show where its pods went, then bring the node back.
4. Check that the Kubernetes packages are **held** so a routine package update can't upgrade them by accident.
5. Write the ordered steps for upgrading one worker.

**Validate**
```bash
kubeadm version -o short; kubectl version; kubelet --version; kubectl get nodes -o wide
kubeadm upgrade plan                                                      # lists target versions, or says the cluster is up to date
kubectl get nodes                                                         # during step 3: k8s-w1 Ready,SchedulingDisabled
kubectl get pods -o wide                                                  # nothing from "web" on k8s-w1 while drained
kubectl get nodes                                                         # after uncordon: k8s-w1 Ready
apt-mark showhold            # Ubuntu: kubeadm kubectl kubelet      |   grep exclude /etc/yum.repos.d/kubernetes.repo   # RHEL
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
kubeadm upgrade plan
kubeadm upgrade apply <target-version> --dry-run        # on the control plane; prints what would change, changes nothing
kubeadm upgrade diff <target-version>                   # shows manifest differences
```
**Step 3**
```bash
kubectl drain k8s-w1 --ignore-daemonsets --delete-emptydir-data
kubectl get nodes
kubectl get pods -o wide
kubectl uncordon k8s-w1
```
**Step 4**
```bash
apt-mark showhold                                       # Ubuntu; set with: apt-mark hold kubeadm kubelet kubectl
grep -n exclude /etc/yum.repos.d/kubernetes.repo        # RHEL: the repo file excludes kubelet kubeadm kubectl from normal updates
```
**Step 5: upgrading one worker (after the control plane)**
1. Upgrade the `kubeadm` package to the target version (unhold, install the exact version, hold again).
2. `kubeadm upgrade node`
3. `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`
4. Upgrade the `kubelet` and `kubectl` packages, then `systemctl daemon-reload && systemctl restart kubelet`
5. `kubectl uncordon <node>`

**Why**
- Order matters: upgrade the **control plane first**, then the workers, **one minor version at a time**. The API server must never be older than its kubelets. A kubelet may be up to three minor versions **older** than the API server (and never newer); `kubectl` may be one minor version either way.
- Keeping up with patch releases is itself a security control: many CVEs are fixed only in newer releases.
- `drain` cordons the node (no new pods) and evicts the existing ones, which respects PodDisruptionBudgets. `--ignore-daemonsets` is required because DaemonSet pods can't be evicted, and `--delete-emptydir-data` accepts that `emptyDir` contents are lost.
- Holding the packages prevents an unattended `apt upgrade` or `dnf update` from moving one component alone and breaking the skew rules.
- A dry run shows the plan (including certificate renewals and component versions) with no risk. Take an etcd snapshot before a real upgrade.

</details>

---

## 60. Behavioural analysis of a container with strace

**Environment:** 🔧 Needs `strace` on the worker (`dnf install strace` / `apt install strace`), `crictl`, and root on `k8s-w1` · **Time:** 10 min

**Setup**
```bash
kubectl run suspicious --image=busybox:1.36 --overrides='{"spec":{"nodeName":"k8s-w1"}}' -- \
  sh -c 'while true; do cat /etc/shadow > /dev/null 2>&1; echo $RANDOM > /tmp/x; sleep 2; done'
```

**Task** (on `k8s-w1`, as root)
1. Find the container's **process ID on the host**.
2. Show its command line, its executable and its environment from `/proc`.
3. Trace it for about 10 seconds, following child processes, and produce (a) a **summary of syscalls by count** and (b) a **list of files it opens**.
4. State which sensitive file the workload keeps touching, and which syscalls you would have to allow in a seccomp profile for it to keep working.

**Validate**
```bash
cat /tmp/strace.sum | head -15                          # table of syscalls with counts: openat, read, write, nanosleep/clock_nanosleep ...
grep -c shadow /tmp/strace.open                         # greater than 0
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
CID=$(crictl ps --name suspicious -q)
PID=$(crictl inspect --output go-template --template '{{.info.pid}}' $CID)
echo $PID
ls -l /proc/$PID/exe
tr '\0' ' ' < /proc/$PID/cmdline; echo
tr '\0' '\n' < /proc/$PID/environ | head
ps -ef --forest | grep -B2 -A3 " $PID "                  # the container process under its containerd-shim
```
**Step 3**
```bash
timeout 10 strace -f -c -p $PID -o /tmp/strace.sum
timeout 10 strace -f -e trace=openat,open -p $PID -o /tmp/strace.open
grep -E 'shadow|/tmp/x' /tmp/strace.open | head
```
(`timeout` ends the trace; the summary is written when strace exits.)

**Step 4:** the workload repeatedly opens `/etc/shadow`, which is the credential file and a typical target of an attacker. For an allow-list seccomp profile you would permit at least the syscalls listed in the summary (for example `openat`, `read`, `write`, `close`, `clock_nanosleep`/`nanosleep`, `execve` and `clone`/`wait4`, because each loop iteration starts `cat` and `sleep`).

**Why**
- `strace` shows syscalls as they happen. It is the direct way to see what a suspicious process really does, regardless of what the image claims. `-f` follows child processes, `-c` summarizes, `-e trace=` filters.
- A container is just a process on the host. `crictl inspect` gives its host PID, and `/proc/<pid>` shows its true executable, arguments, environment and open files from outside the container, which is where an attacker can't hide them.
- The same method feeds hardening: the observed syscalls become an allow-list seccomp profile, and file access you didn't expect becomes an AppArmor deny rule or a Falco rule.
- Tracing slows the process down and needs privileges (`CAP_SYS_PTRACE`), so use it for investigation, not as continuous monitoring (that is what Falco is for).

</details>

---

## 61. Static analysis of manifests with KubeLinter

**Environment:** 🔧 Needs the KubeLinter binary (from the stackrox/kube-linter GitHub releases; pick `kube-linter-linux.tar.gz` or `kube-linter-linux_arm64.tar.gz`). It analyses files, so no cluster is needed. · **Time:** 8 min

**Setup:** save as `bad.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bad-app
  labels:
    app: bad-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: bad-app
  template:
    metadata:
      labels:
        app: bad-app
    spec:
      hostNetwork: true
      containers:
      - name: app
        image: nginx:latest
        securityContext:
          privileged: true
```

**Task**
1. Lint `bad.yaml`, list the checks that fire, and read the remediation text for each.
2. Write `fixed.yaml` that lints **clean** with the default checks.
3. Write a `.kube-linter.yaml` that runs **only** these checks: `privileged-container`, `latest-tag`, `run-as-non-root`, `no-read-only-root-fs`, `unset-cpu-requirements`, `unset-memory-requirements`. Show it reports on `bad.yaml` and not on `fixed.yaml`.

**Validate**
```bash
kube-linter lint bad.yaml; echo "exit=$?"                                       # findings, exit=1
kube-linter lint fixed.yaml; echo "exit=$?"                                     # No lint errors found / exit=0
kube-linter lint --config .kube-linter.yaml bad.yaml | grep -c 'check:'          # the selected checks only (6 or fewer)
kube-linter checks list | head
```

<details>
<summary>Show solution</summary>

**Step 1**
```bash
kube-linter lint bad.yaml
kube-linter checks list                       # all checks with descriptions
kube-linter checks list --format json | jq -r '.[] | select(.Name=="latest-tag") | .Remediation'
```
**Step 2**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: good-app
  labels:
    app: good-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: good-app
  template:
    metadata:
      labels:
        app: good-app
    spec:
      containers:
      - name: app
        image: nginxinc/nginx-unprivileged:1.27
        ports:
        - containerPort: 8080
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          runAsNonRoot: true
          runAsUser: 10001
          capabilities:
            drop: ["ALL"]
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 250m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /
            port: 8080
        readinessProbe:
          httpGet:
            path: /
            port: 8080
```
If another default check still reports something on your version, its output names the check and the remediation; apply it the same way.

**Step 3**
```yaml
# .kube-linter.yaml
checks:
  doNotAutoAddDefaults: true
  include:
  - privileged-container
  - latest-tag
  - run-as-non-root
  - no-read-only-root-fs
  - unset-cpu-requirements
  - unset-memory-requirements
```
```bash
kube-linter lint --config .kube-linter.yaml bad.yaml
kube-linter lint --config .kube-linter.yaml fixed.yaml
```

**Why**
- Static analysis catches risky settings **before** anything is deployed, from the manifest alone: privileged containers, `latest` tags, root users, missing limits and probes, host namespaces. It belongs in CI so a bad manifest never reaches the cluster.
- KubeLinter returns a non-zero exit code when it finds problems, which is what makes it usable as a pipeline gate. Each finding names the **check** and gives a **remediation**.
- It complements Kubesec, which scores a manifest numerically, and Trivy, which can also scan manifests for misconfiguration (`trivy config`) and images for CVEs. Different tools, overlapping coverage: none replaces runtime controls such as Pod Security Admission.
- `doNotAutoAddDefaults` plus an explicit `include` list is how you run a deliberately small, agreed policy instead of the full default set.

</details>
