# CKS Practice Exercises: API Access, Control Plane Hardening, Certificates and Kernel Settings

Each exercise follows the same layout: **Environment → Setup → Task → Validate → Solution (collapsed)**. Try the task, run the validation, and only open the solution if you are stuck or want to compare.

**Environment key**
- ✅ Any cluster: works on a kubeadm homelab or on iximiuzlab
- 🔧 Needs setup: extra install or a specific cluster feature (stated in the flag)
- ⚠️ Ubuntu required: needs Ubuntu node features (none in this set)

`k` stands for `kubectl` (`alias k=kubectl`). Nodes are called `k8s-cp` (control plane), `k8s-w1` and `k8s-w2` (workers). Adjust the names to your cluster.

**Before any API server edit:** `mkdir -p /root/backup && cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/backup/`. Keep backups **outside** the manifests directory (a stray `.bak` file inside it can be picked up by the kubelet). After an edit, wait 30-60 seconds; `kubectl` fails while the static pod restarts.

| # | Topic | Environment | Time |
|---|---|---|---|
| 30 | Calling the API from a pod | ✅ Any cluster | 12 min |
| 31 | RBAC: pipeline ServiceAccounts and name-restricted Secrets | ✅ Any cluster | 12 min |
| 32 | Control plane hardening flags and kube-bench | 🔧 Needs kube-bench | 15 min |
| 33 | etcd hardening and unauthorized access | ✅ Any kubeadm cluster | 10 min |
| 34 | Encryption at rest with aesgcm, key rotation, disabling | ✅ Any kubeadm cluster | 15 min |
| 35 | Broken API server: syntax, missing file, wrong port | ✅ Any kubeadm cluster | 12 min |
| 36 | Audit policy and investigation | ✅ Any kubeadm cluster (needs `jq`) | 15 min |
| 37 | PKI inspection and certificate expiry | ✅ Any kubeadm cluster | 12 min |
| 38 | Signing users manually and through the CSR API | ✅ Any kubeadm cluster | 12 min |
| 39 | Ingress with several paths, TLS and the one-liner | 🔧 Needs ingress-nginx | 12 min |
| 40 | Security contexts and Linux capabilities | ✅ Any cluster | 15 min |
| 41 | Sysctls: node hardening and pod-level settings | ✅ Any cluster (root on a node) | 10 min |

---

## 30. Calling the API from a pod

**Environment:** ✅ Any cluster · **Time:** 12 min

**Setup**
```bash
kubectl create ns k75
kubectl create ns k97
kubectl -n k75 run target --image=nginx
kubectl -n k97 create sa sa-api
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pod-list
  namespace: k97
spec:
  serviceAccountName: sa-api
  containers:
  - name: pods-operation
    image: alpine/curl:3.14
    command:
    - sh
    - -c
    - |-
      while true; do
        code=$(curl -s -o /dev/null -w '%{http_code}' -k -m 5 \
          -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
          https://kubernetes.default.svc.cluster.local/api/v1/namespaces/k75/pods)
        echo "HTTP $code"
        sleep 10
      done
EOF
```

**Task**
1. Read the pod's logs and explain why it fails.
2. Without changing the pod, grant the ServiceAccount the **least** privilege needed to list pods in `k75`, and nothing else.
3. From inside the pod, use `curl` to produce and name each outcome: no credentials, an invalid token, a valid token **without** permission (do this before step 2), and a valid token **with** permission.
4. With `kubectl get --raw`, fetch the pod list of `k75` and the deployment list of `default`. Write down how the path differs between the core group and a named group.

**Validate**
```bash
kubectl -n k97 logs pod-list --tail=3                                          # HTTP 200 (wait about 10 s after the fix)
kubectl auth can-i list pods   -n k75 --as system:serviceaccount:k97:sa-api    # yes
kubectl auth can-i list pods   -n k97 --as system:serviceaccount:k97:sa-api    # no
kubectl auth can-i delete pods -n k75 --as system:serviceaccount:k97:sa-api    # no
```

<details>
<summary>Show solution</summary>

**Steps 1 and 3: diagnose from inside the pod**
```bash
kubectl -n k97 logs pod-list --tail=3                       # HTTP 403
API=https://kubernetes.default.svc.cluster.local
kubectl -n k97 exec pod-list -- sh -c "curl -sk -o /dev/null -w '%{http_code}\n' $API/api/v1/namespaces/k75/pods"                                   # no credentials: 403 (system:anonymous is denied by RBAC)
kubectl -n k97 exec pod-list -- sh -c "curl -sk -o /dev/null -w '%{http_code}\n' -H 'Authorization: Bearer invalid' $API/api/v1/namespaces/k75/pods"  # invalid token: 401
kubectl -n k97 exec pod-list -- sh -c "curl -sk -H \"Authorization: Bearer \$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)\" $API/api/v1/namespaces/k75/pods"
# valid token, no permission: 403 and a Status body saying: User "system:serviceaccount:k97:sa-api" cannot list resource "pods" ... in the namespace "k75"
```

**Step 2: least privilege, in the namespace of the resource**
```bash
kubectl -n k75 create role pod-lister --verb=list --resource=pods
kubectl -n k75 create rolebinding pod-lister --role=pod-lister --serviceaccount=k97:sa-api
```
The Role and RoleBinding live in `k75` (where the pods are). The subject lives in `k97`. Wait about 10 seconds and the log changes to `HTTP 200`.

**Step 4: API paths**
```bash
kubectl get --raw /api/v1/namespaces/k75/pods | head -c 200
kubectl get --raw /apis/apps/v1/namespaces/default/deployments | head -c 200
```
- Core group: `/api/v1/namespaces/<ns>/<resource>[/<name>]`
- Named groups: `/apis/<group>/<version>/namespaces/<ns>/<resource>[/<name>]`
- Subresources append to the name, e.g. `/api/v1/namespaces/<ns>/pods/<name>/log`

**Why**
- The request pipeline is: **authentication** (who are you? failure = 401), **authorization** (are you allowed? failure = 403), then admission, then etcd. A bad token fails at the first step; a good token without RBAC fails at the second.
- kubeadm clusters accept anonymous requests (user `system:anonymous`), so a request with **no** credentials gets past authentication and is then refused with 403. If anonymous auth were disabled, the same request would get 401.
- `list` is enough for `GET /api/v1/namespaces/k75/pods`; reading a single pod needs `get`. Granting only what the loop needs is the point of the task.
- A ClusterRoleBinding here would grant pod listing in **every** namespace.

</details>

---

## 31. RBAC: pipeline ServiceAccounts and name-restricted Secrets

**Environment:** ✅ Any cluster · **Time:** 12 min

**Setup**
```bash
kubectl create ns ns1
kubectl create ns ns2
kubectl create ns production
kubectl -n ns1 create secret generic app-db-credentials --from-literal=pw=x
kubectl -n ns1 create secret generic other-secret       --from-literal=pw=y
```

**Task**
1. Create ServiceAccount `pipeline` in both `ns1` and `ns2`.
2. With **one** ClusterRoleBinding named `pipeline-view`, give both ServiceAccounts the built-in `view` ClusterRole.
3. Both ServiceAccounts may `create` and `delete` Deployments, but only in **their own** namespace. Use one ClusterRole named `pipeline-deployment-manager` and bind it with RoleBindings.
4. ServiceAccount `pipeline` in `ns1` may additionally `get` the Secret `app-db-credentials`, and no other Secret.
5. In namespace `production`, create Role `pod-reader` (`get`, `list`, `watch` on pods) and bind it to **both** user `alice@example.com` and ServiceAccount `default` of `kube-system`, in a single RoleBinding named `read-pods`.

**Validate**
```bash
P1=system:serviceaccount:ns1:pipeline
P2=system:serviceaccount:ns2:pipeline
k auth can-i create deployments -n ns1 --as $P1                 # yes
k auth can-i delete deployments -n ns1 --as $P1                 # yes
k auth can-i update deployments -n ns1 --as $P1                 # no
k auth can-i create deployments -n ns2 --as $P1                 # no
k auth can-i create deployments -n ns2 --as $P2                 # yes
k auth can-i update deployments -n default --as $P2             # no
k auth can-i list pods -A --as $P1                              # yes
k auth can-i list secrets -A --as $P2                           # no (view excludes secrets)
k auth can-i get secret/app-db-credentials -n ns1 --as $P1      # yes
k auth can-i get secret/other-secret -n ns1 --as $P1            # no
k auth can-i list secrets -n ns1 --as $P1                       # no
k auth can-i list pods -n production --as alice@example.com                              # yes
k auth can-i list pods -n production --as system:serviceaccount:kube-system:default      # yes
k auth can-i list pods -n default    --as alice@example.com                              # no
```

<details>
<summary>Show solution</summary>

```bash
k -n ns1 create sa pipeline
k -n ns2 create sa pipeline

# 2. cluster-wide read access through the built-in ClusterRole
k get clusterrole view
k create clusterrolebinding pipeline-view --clusterrole view \
  --serviceaccount ns1:pipeline --serviceaccount ns2:pipeline

# 3. one ClusterRole, bound per namespace with RoleBindings
k create clusterrole pipeline-deployment-manager --verb create,delete --resource deployments
k -n ns1 create rolebinding pipeline-deployment-manager --clusterrole pipeline-deployment-manager --serviceaccount ns1:pipeline
k -n ns2 create rolebinding pipeline-deployment-manager --clusterrole pipeline-deployment-manager --serviceaccount ns2:pipeline

# 4. one named Secret, get only
k -n ns1 create role secret-getter --verb get --resource secrets --resource-name app-db-credentials
k -n ns1 create rolebinding secret-getter --role secret-getter --serviceaccount ns1:pipeline

# 5. one binding, two subjects
k -n production create role pod-reader --verb get,list,watch --resource pods
k -n production create rolebinding read-pods --role pod-reader \
  --user alice@example.com --serviceaccount kube-system:default
```

**Why**
- A **ClusterRoleBinding** always grants cluster-wide and cannot be limited to a namespace. A **RoleBinding that references a ClusterRole** grants those permissions only in the RoleBinding's namespace. That is how one reusable ClusterRole is scoped per namespace.
- `resourceNames` restricts `get`, `update`, `delete` and `patch` to named objects. A `list` or `watch` request without a name filter asks for everything, so it can't be limited by name, which is why `list secrets` stays denied.
- The built-in `view` role deliberately excludes Secrets, so `view` is safe to hand out widely.
- A binding can have several subjects of different kinds (User, Group, ServiceAccount). Users have no Kubernetes object; the name is whatever the certificate or token provider asserts.

</details>

---

## 32. Control plane hardening flags and kube-bench

**Environment:** 🔧 Needs kube-bench on the control plane (pre-built binary from the aquasecurity/kube-bench releases, with its `cfg/` directory) and `jq` · **Node:** `k8s-cp` · **Time:** 15 min

**Setup:** back up all control plane manifests: `mkdir -p /root/backup && cp /etc/kubernetes/manifests/*.yaml /root/backup/`.

**Task**
1. Run the control plane checks and list the IDs of the failing checks as JSON-processed output.
2. Apply these settings, only where they are not already present:
   - kube-apiserver: `--profiling=false`, `--tls-min-version=VersionTLS12`
   - kube-controller-manager: `--profiling=false`, `--terminated-pod-gc-threshold=10`, `--use-service-account-credentials=true`, `--bind-address=127.0.0.1`
   - kube-scheduler: `--profiling=false`, `--bind-address=127.0.0.1`
3. Confirm the flags are in effect and that the cluster is healthy.
4. Run kube-bench **inside the cluster as a Job** and read the result from the Job's logs.
5. Optional, on a disposable cluster only: add `--anonymous-auth=false` to the API server and observe what happens.

**Validate**
```bash
kube-bench run --targets master --json | jq -r '.Controls[].tests[].results[] | select(.status=="FAIL") | .test_number' | head   # before and after: fewer IDs
grep -H -E 'profiling=false|tls-min-version|terminated-pod-gc-threshold|use-service-account-credentials|bind-address' /etc/kubernetes/manifests/kube-*.yaml
kubectl get pods -n kube-system                                  # all Running, no new restarts
kubectl logs job/kube-bench | grep -E '^\[(FAIL|WARN)\]' | head # step 4
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
kube-bench run --targets master --json | jq -r '.Controls[].tests[].results[] | select(.status=="FAIL") | "\(.test_number) \(.test_desc)"'
vi /etc/kubernetes/manifests/kube-apiserver.yaml            # add under command:
#   - --profiling=false
#   - --tls-min-version=VersionTLS12
vi /etc/kubernetes/manifests/kube-controller-manager.yaml   # add: --profiling=false, --terminated-pod-gc-threshold=10
vi /etc/kubernetes/manifests/kube-scheduler.yaml            # add: --profiling=false
```
kubeadm already sets `--use-service-account-credentials=true`, `--bind-address=127.0.0.1` on the controller manager and scheduler, and `--authorization-mode=Node,RBAC` with NodeRestriction on the API server. Check before adding a duplicate flag.

**Step 3**
```bash
grep -H -E 'profiling|tls-min-version|terminated-pod-gc' /etc/kubernetes/manifests/kube-*.yaml
kube-bench run --targets master --check <id-1>,<id-2>      # IDs from YOUR first scan; they differ between benchmark versions
```

**Step 4: as a Job**
```bash
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml   # control plane checks (job.yaml runs the node checks)
kubectl wait --for=condition=complete job/kube-bench --timeout=120s
kubectl logs job/kube-bench | grep -E '^\[(FAIL|WARN)\]' | head
kubectl delete job kube-bench
```

**Step 5: anonymous auth**
Add `--anonymous-auth=false`, then watch `crictl ps -a | grep kube-apiserver` and `kubectl -n kube-system get pod -l component=kube-apiserver`. With kubeadm, the API server's own health probes are plain HTTPS requests without credentials, so on most versions they start failing (401) and the pod restarts repeatedly. Restore the backup. Newer Kubernetes versions let you keep anonymous access only for the health endpoints (`/livez`, `/readyz`, `/healthz`) through an `AuthenticationConfiguration` file instead of the flag.

**Why**
- kube-bench scores flags and file permissions against the CIS benchmark. `PASS`, `FAIL`, `WARN` (manual check) and `INFO` describe the outcome of each check.
- `--profiling=false` removes the pprof debug endpoints (information disclosure). `--bind-address=127.0.0.1` keeps the controller manager and scheduler off the network. `--tls-min-version` rejects old TLS versions.
- Two flags often quoted in older guides no longer apply: `--insecure-port` was removed in Kubernetes 1.24, so passing it now stops the API server from starting, and the controller manager's signing-key flag is `--service-account-private-key-file` (with `-file`).

</details>

---

## 33. etcd hardening and unauthorized access

**Environment:** ✅ Any kubeadm cluster · **Node:** `k8s-cp` · **Time:** 10 min

**Setup:** `etcdctl` on the host, or use the etcd pod: `kubectl -n kube-system exec etcd-k8s-cp -- etcdctl ...` with the same flags.
```bash
ETCD="etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key"
```

**Task**
1. Review `/etc/kubernetes/manifests/etcd.yaml` and report, for each of these flags, whether it is present and correct: `--cert-file`, `--key-file`, `--trusted-ca-file`, `--client-cert-auth=true`, `--peer-cert-file`, `--peer-key-file`, `--peer-trusted-ca-file`, `--peer-client-cert-auth=true`, and `--listen-client-urls` (must never be `0.0.0.0`).
2. Show which addresses etcd listens on.
3. Prove that a client **without** a certificate cannot use etcd, and that the API server's client certificate can.
4. With the certificate, write, read and delete a test key outside `/registry`.
5. Show that anyone with etcd access can read Secrets, and explain what protects them.

**Validate**
```bash
grep -E 'cert-file|key-file|trusted-ca-file|client-cert-auth|listen-client-urls' /etc/kubernetes/manifests/etcd.yaml
ss -tlnp | grep 2379                                   # 127.0.0.1:2379 (and the node IP), never 0.0.0.0 or [::]
curl -sk https://127.0.0.1:2379/health                 # fails with a TLS error (no client certificate)
ETCDCTL_API=3 $ETCD endpoint health                    # 127.0.0.1:2379 is healthy
ETCDCTL_API=3 $ETCD put /lab/key1 value1 && ETCDCTL_API=3 $ETCD get /lab/key1 && ETCDCTL_API=3 $ETCD del /lab/key1
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
grep -E 'cert-file|key-file|trusted-ca-file|client-cert-auth|listen-client-urls|listen-peer-urls' /etc/kubernetes/manifests/etcd.yaml
ss -tlnp | grep -E '2379|2380'
```
Expected kubeadm values:
```
--cert-file=/etc/kubernetes/pki/etcd/server.crt
--key-file=/etc/kubernetes/pki/etcd/server.key
--trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
--client-cert-auth=true
--peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt
--peer-key-file=/etc/kubernetes/pki/etcd/peer.key
--peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
--peer-client-cert-auth=true
--listen-client-urls=https://127.0.0.1:2379,https://<node-ip>:2379
```
If a flag is missing or wrong, fix it in the manifest; the kubelet restarts etcd.

**Step 3**
```bash
curl -sk https://127.0.0.1:2379/health                                   # TLS error: the server demands a client certificate
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --insecure-skip-tls-verify get / --keys-only   # also fails (certificate required)
ETCDCTL_API=3 $ETCD endpoint health                                      # works with the API server's client certificate
```
From a worker, `nc -zv <cp-ip> 2379` may connect at TCP level (kubeadm also listens on the node IP), but the TLS handshake fails without a certificate. Add firewall rules so only the control plane can reach 2379 and 2380.

**Steps 4-5**
```bash
ETCDCTL_API=3 $ETCD put /lab/key1 value1
ETCDCTL_API=3 $ETCD get /lab/key1
ETCDCTL_API=3 $ETCD del /lab/key1

kubectl create secret generic leak-demo --from-literal=password=supersecret
ETCDCTL_API=3 $ETCD get /registry/secrets/default/leak-demo | hexdump -C | head -20      # the value is readable in plaintext
kubectl delete secret leak-demo
```

**Why**
- etcd holds all cluster state, including every Secret. Only the API server should talk to it, authenticated with a client certificate (`apiserver-etcd-client.crt`), signed by etcd's own CA.
- `--client-cert-auth=true` makes the server demand and verify client certificates. Without it, anyone who can reach the port can read everything.
- Without encryption at rest, Secrets are stored unencrypted in etcd. Encryption at rest (next exercises) protects etcd backups and direct reads, not API access.
- Keep test keys outside `/registry`, which belongs to Kubernetes. Never edit it by hand.

</details>

---

## 34. Encryption at rest with aesgcm, key rotation and disabling

**Environment:** ✅ Any kubeadm cluster · **Node:** `k8s-cp` · **Time:** 15 min

**Setup:** The API server must have **no** encryption configuration yet (remove an old `--encryption-provider-config` flag and its mount first if one exists). Back up the manifest. Define the etcd helper from the previous exercise (or use the etcd pod).
```bash
for n in one two three; do
  kubectl create ns $n
  kubectl -n $n create secret generic s1 --from-literal=password=supersecret
done
ETCD="etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"
```

**Task**
1. Enable encryption of Secrets with `aesgcm` and key `key1`, stored in `/etc/kubernetes/etcd/ec.yaml`. Keep `identity` as the last provider. Make sure **existing** secrets in all three namespaces are encrypted too.
2. **Rotate:** add `key2` as the new primary key, make every secret use it, then remove `key1`.
3. **Disable** encryption again and show the Secrets are plaintext in etcd.

**Validate** (prefix shows the provider and key name; a plaintext secret shows no `enc:` prefix and contains the value)
```bash
chk() { ETCDCTL_API=3 $ETCD get /registry/secrets/$1/s1 | grep -a -o 'k8s:enc:[a-z]*:v1:[a-z0-9]*' || echo "no encryption prefix"; }
chk one; chk two; chk three                            # step 1: k8s:enc:aesgcm:v1:key1   step 2: ...:key2
ETCDCTL_API=3 $ETCD get /registry/secrets/one/s1 | grep -a -c supersecret      # step 3: 1 (plaintext); while encrypted: 0
kubectl -n one get secret s1 -o jsonpath='{.data.password}' | base64 -d          # supersecret in every state
```

<details>
<summary>Show solution</summary>

**Step 1: enable**
```bash
mkdir -p /etc/kubernetes/etcd
KEY1=$(head -c 32 /dev/urandom | base64)
cat > /etc/kubernetes/etcd/ec.yaml <<EOF
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aesgcm:
          keys:
            - name: key1
              secret: ${KEY1}
      - identity: {}
EOF
chmod 600 /etc/kubernetes/etcd/ec.yaml
```
API server manifest:
```yaml
    - --encryption-provider-config=/etc/kubernetes/etcd/ec.yaml
    # ...
    volumeMounts:
    - name: etcd-enc
      mountPath: /etc/kubernetes/etcd
      readOnly: true
  volumes:
  - name: etcd-enc
    hostPath:
      path: /etc/kubernetes/etcd
      type: DirectoryOrCreate
```
After the API server is back, re-write all existing secrets so they are stored encrypted:
```bash
kubectl get secrets -A -o json | kubectl replace -f -
```

**Step 2: rotate.** Put the **new** key first (the first key encrypts; all listed keys can decrypt).
```yaml
      - aesgcm:
          keys:
            - name: key2
              secret: <new base64 key>
            - name: key1
              secret: <old base64 key>
      - identity: {}
```
Restart the API server so it reads the file (move the manifest out and back, or set `--encryption-provider-config-automatic-reload=true`). Then `kubectl get secrets -A -o json | kubectl replace -f -`, confirm the prefix says `key2`, and finally delete `key1` from the file and restart again.

**Step 3: disable.** Put `identity` **first** (new writes are plaintext) and keep the aesgcm key so existing data can still be read:
```yaml
    providers:
      - identity: {}
      - aesgcm:
          keys:
            - name: key2
              secret: <key2>
```
Restart the API server, run `kubectl get secrets -A -o json | kubectl replace -f -`, verify plaintext, then remove the `aesgcm` provider (or the whole flag) and restart once more.

**Why**
- **Order decides behaviour.** The first provider is used to write. Every provider listed is tried when reading. Removing a key that data is still encrypted with makes that data **unreadable** (API errors), so never remove a key before re-writing everything.
- Existing objects stay in their old form until they are written again, hence the `kubectl replace` after every change.
- AES-GCM needs a fresh random nonce per write and becomes unsafe after about 2^32 writes with the same key, so rotate regularly. `aescbc` has no such limit but offers weaker integrity guarantees. `secretbox` is a third option.
- Keys must be 16, 24 or 32 bytes before base64. The file holds key material, so keep it `600` and out of backups that leave the control plane. It must exist on **every** control plane node.
- Verify by reading etcd directly. The API always returns decrypted data, so `kubectl` can't tell you.

</details>

---

## 35. Broken API server: syntax, missing file, wrong port

**Environment:** ✅ Any kubeadm cluster · **Node:** `k8s-cp` · **Time:** 12 min

**Setup:** run this **without reading the cases**:
```bash
mkdir -p /root/backup && cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/backup/kube-apiserver.yaml.orig
cd /etc/kubernetes/manifests
case $((RANDOM%3)) in
 0) sed -i 's|- --allow-privileged=true|- "--allow-privileged=true|' kube-apiserver.yaml;;
 1) sed -i 's|^    - kube-apiserver$|    - kube-apiserver\n    - --audit-policy-file=/etc/kubernetes/audit/missing.yaml|' kube-apiserver.yaml;;
 2) sed -i 's|--secure-port=6443|--secure-port=6444|' kube-apiserver.yaml;;
esac
cd ~
```

**Task:** `kubectl` no longer works. Using only node-level tools (`crictl`, `/var/log/pods`, `journalctl`, `ss`, the manifest), find which fault you hit, say which output gave it away, and restore the cluster.

**Validate**
```bash
kubectl get nodes                                                                           # works again
diff /root/backup/kube-apiserver.yaml.orig /etc/kubernetes/manifests/kube-apiserver.yaml    # no output
crictl ps | grep kube-apiserver                                                             # Running
```

<details>
<summary>Show solution</summary>

**Decision tree**
```bash
crictl ps -a | grep kube-apiserver
```
| What you see | Fault | Where to look |
|---|---|---|
| **No** kube-apiserver container at all (or only an old exited one) | 0: YAML syntax error (the manifest never starts) | `journalctl -u kubelet --no-pager \| grep -i -E 'manifest\|yaml'` shows `Could not process manifest file` with the YAML error. On Ubuntu `/var/log/syslog` has it too. |
| Container **Exited**, restarts quickly | 1: a flag references a file that doesn't exist | `crictl logs <id> 2>&1 \| tail`, or `/var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log`: `no such file or directory` naming `/etc/kubernetes/audit/missing.yaml` |
| Container **Running**, logs look healthy, but it is killed and restarted every minute or so | 2: wrong `--secure-port` | `ss -tlnp \| grep kube-apiserver` shows 6444; `journalctl -u kubelet \| grep -i probe` shows liveness/readiness probes failing with connection refused on 6443 |

**Fix**
```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml     # restore the original line; delete the injected flag for fault 1
# the kubelet notices the change and recreates the pod; wait up to a minute
kubectl get nodes
```
If `crictl` can't connect, set `runtime-endpoint: unix:///run/containerd/containerd.sock` in `/etc/crictl.yaml`.

**Why**
- Three different failure shapes need three different tools. A manifest that doesn't parse never produces a container, so only the **kubelet** logs know. A container that exits has logs in `crictl logs`. A container that runs but fails its probes has clean logs, and the evidence is in the **kubelet journal** and in what is actually listening.
- `kubectl logs` can't work when the API server is down, which is why the exam expects `crictl` and `/var/log/pods`.
- The manifest is the single source of truth for a static pod. Fixing the file is the fix, and a backup outside the manifests directory lets you diff against the original.

</details>

---

## 36. Audit policy and investigation

**Environment:** ✅ Any kubeadm cluster (needs `jq`) · **Node:** `k8s-cp` · **Time:** 15 min

**Setup:** back up the API server manifest. Then:
```bash
mkdir -p /etc/kubernetes/audit /var/log/kubernetes/audit
cat > /etc/kubernetes/audit/policy.yaml <<'EOF'
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - "RequestReceived"
rules:
  - level: None
    users: ["system:kube-proxy"]
    verbs: ["watch"]
    resources:
      - group: ""
        resources: ["endpoints", "services"]
  - level: None
    userGroups: ["system:authenticated"]
    nonResourceURLs: ["/api*", "/version", "/healthz*", "/livez*", "/readyz*"]
  - level: Request
    resources:
      - group: ""
        resources: ["pods/exec", "pods/attach", "pods/portforward"]
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps"]
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["pods"]
  - level: Metadata
EOF
```

**Task**
1. Enable this policy on the API server. Log to `/var/log/kubernetes/audit/audit.log`, keep 7 days, 3 backups, rotate at 50 MB.
2. Generate the incident:
   ```bash
   kubectl create ns prod
   kubectl -n prod run web --image=nginx
   kubectl -n prod create secret generic db-pass --from-literal=pw=s3cr3t
   kubectl -n prod create rolebinding mallory-edit --clusterrole=edit --user=mallory
   kubectl --as mallory -n prod exec web -- id
   kubectl --as mallory -n prod delete secret db-pass
   kubectl --as mallory -n prod get pods
   ```
3. Using only the audit log, answer: who ran a command inside a pod, in which pod, and which command? Who deleted the Secret, when, and from which source IP? List everything user `mallory` did, with HTTP status codes.

**Validate**
```bash
LOG=/var/log/kubernetes/audit/audit.log
jq -c 'select(.objectRef.subresource=="exec") | {who:.impersonatedUser.username, by:.user.username, pod:.objectRef.name, ns:.objectRef.namespace, uri:.requestURI}' $LOG
jq -c 'select(.verb=="delete" and .objectRef.resource=="secrets") | {who:.impersonatedUser.username, name:.objectRef.name, ts:.requestReceivedTimestamp, ip:.sourceIPs, code:.responseStatus.code}' $LOG
jq -c 'select(.impersonatedUser.username=="mallory") | {verb, uri:.requestURI, code:.responseStatus.code}' $LOG
```
Expect: `exec` on pod `web` with `command=id` in the URI, a `delete` of `db-pass` with code 200, and three-plus events for `mallory`.

<details>
<summary>Show solution</summary>

**Step 1: flags and mounts**
```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-maxage=7
    - --audit-log-maxbackup=3
    - --audit-log-maxsize=50
    # ...
    volumeMounts:
    - name: audit-policy
      mountPath: /etc/kubernetes/audit
      readOnly: true
    - name: audit-log
      mountPath: /var/log/kubernetes/audit
  volumes:
  - name: audit-policy
    hostPath:
      path: /etc/kubernetes/audit
      type: DirectoryOrCreate
  - name: audit-log
    hostPath:
      path: /var/log/kubernetes/audit
      type: DirectoryOrCreate
```
**Steps 2-3:** run the scenario, then the `jq` queries from the validation section. Other handy filters:
```bash
jq 'select(.user.username=="kubernetes-admin")' $LOG | head          # everything an authenticated user did
jq -c 'select(.verb=="create" and .objectRef.resource=="pods") | {name:.objectRef.name, user:.user.username}' $LOG
```

**Why**
- The four levels are `None` (drop), `Metadata` (who, what, when, no bodies), `Request` (adds the request body) and `RequestResponse` (adds the response body too). Bodies of **Secrets** must never be logged above `Metadata`, or the audit log becomes a copy of your secrets.
- Rules are evaluated top to bottom and **the first match wins**, so put the noise-dropping `None` rules first and the catch-all last.
- `omitStages: RequestReceived` halves the volume: only the completed request is logged.
- `pods/exec` is a separate resource from `pods`, so it needs its own rule. It is the most useful single event for catching someone entering a container.
- With impersonation (`--as`), `user` is the **real** caller and `impersonatedUser` is the identity assumed. Check both fields when hunting.
- `exec` may appear as verb `create` or `get` depending on the kubectl and API server versions (WebSocket vs SPDY), so filter on the subresource, not the verb.
- The log path must be a mounted `hostPath`, or the file disappears with the container.

</details>

---

## 37. PKI inspection and certificate expiry

**Environment:** ✅ Any kubeadm cluster · **Node:** `k8s-cp` (root) · **Time:** 12 min

**Setup:** `cp -r /etc/kubernetes/pki /root/backup/pki` before step 5.

**Task**
1. For every certificate in `/etc/kubernetes/pki` (including the `etcd/` directory), print subject, issuer and expiry. State which CA signed each of: `apiserver.crt`, `apiserver-kubelet-client.crt`, `apiserver-etcd-client.crt`, `etcd/server.crt`, `etcd/peer.crt`, `front-proxy-client.crt`.
2. Show the subjectAltNames of `apiserver.crt`.
3. Decode the client certificate in your kubeconfig: once by array index, once by user name. Report its subject and expiry.
4. Run `kubeadm certs check-expiration`.
5. Renew the API server's serving certificate with kubeadm, restart the API server, and prove that the new certificate is in use.
6. Read this log line and say: what failed, whose certificate it most likely is, and what you would run.
   ```
   authentication.go:75] "Unable to authenticate the request" err="[x509: certificate has expired or is not yet valid: current time 2026-09-10T04:34:13Z is after 2025-09-01T00:00:00Z, ...]"
   ```

**Validate**
```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate           # later date after step 5
echo | openssl s_client -connect 127.0.0.1:6443 2>/dev/null | openssl x509 -noout -enddate   # same date as the file: the new cert is served
kubectl get nodes                                                             # works after the restart
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```bash
cd /etc/kubernetes/pki
for c in ca apiserver apiserver-kubelet-client apiserver-etcd-client front-proxy-ca front-proxy-client \
         etcd/ca etcd/server etcd/peer etcd/healthcheck-client; do
  echo "== $c"; openssl x509 -in $c.crt -noout -subject -issuer -enddate
done
openssl x509 -in apiserver.crt -noout -ext subjectAltName
```
Who signs what:
| Certificate | Signed by |
|---|---|
| `apiserver.crt`, `apiserver-kubelet-client.crt` | cluster CA (`ca.crt`, CN `kubernetes`) |
| `apiserver-etcd-client.crt`, `etcd/server.crt`, `etcd/peer.crt`, `etcd/healthcheck-client.crt` | etcd CA (`etcd/ca.crt`, a separate CA for isolation) |
| `front-proxy-client.crt` | front proxy CA (`front-proxy-ca.crt`, for the aggregation layer) |

**Step 3**
```bash
kubectl config view --raw --minify -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -issuer -enddate
kubectl config view --raw -o jsonpath='{.users[?(@.name=="kubernetes-admin")].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -enddate
```
The subject is `CN = kubernetes-admin` with a group (`O`) such as `kubeadm:cluster-admins` (older clusters: `system:masters`).

**Steps 4-5**
```bash
kubeadm certs check-expiration
kubeadm certs renew apiserver
mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 20 && mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate
echo | openssl s_client -connect 127.0.0.1:6443 2>/dev/null | openssl x509 -noout -enddate
```

**Step 6: reading the log**
- `authentication.go` is the API server's **authentication** stage, so the failing certificate is one a **client presented** to the API server (a user's kubeconfig, or a component such as the kubelet), not the API server's own serving certificate.
- `current time ... is after 2025-09-01` means the certificate's `notAfter` date has passed.
- Find the owner by decoding the suspect (as in step 3, or `/var/lib/kubelet/pki/kubelet-client-current.pem` for a kubelet). Renew with `kubeadm certs renew admin.conf` (admin kubeconfig), `kubeadm certs renew all`, or let the kubelet rotate its own client certificate (`rotateCertificates`). Control plane static pods need a restart to pick up renewed files.

**Why**
- kubeadm leaf certificates last 1 year, CAs 10 years. `kubeadm upgrade` renews leaf certificates automatically, so clusters that are never upgraded are the ones that hit expiry.
- A certificate is only trusted if it chains to a CA the verifier trusts. That is why the cluster, etcd and front proxy each have their own CA: a leaked etcd client certificate does not give API access.
- Always check the SANs when a TLS name mismatch appears. Clients verify the **SAN**, not the CN.

</details>

---

## 38. Signing users manually and through the CSR API

**Environment:** ✅ Any kubeadm cluster · **Node:** `k8s-cp` (root, needs the CA key) · **Time:** 12 min

**Task**
1. **Manual signing:** create user `60099@internal.users`: private key, CSR with that CN, sign it **directly with the cluster CA** valid for 500 days, and create a kubectl context that uses it. Show that the user exists (authenticated) but has no permissions.
2. **API signing:** create user `70001@internal.users` the same way but through the CertificateSigningRequest API, with a lifetime of 24 hours. Extract the certificate.
3. Compare the two certificates' validity and issuer.
4. Explain, flag by flag, what this command does: `openssl req -nodes -new -x509 -keyout accounting.key -out accounting.crt -subj "/CN=accounting.tls"`. Check who issued the result.

**Validate**
```bash
kubectl --context 60099@internal.users get ns                 # Error ... User "60099@internal.users" cannot list resource "namespaces" (authenticated, but forbidden)
kubectl --context 60099@internal.users auth whoami            # Username 60099@internal.users
openssl x509 -in 60099.crt -noout -subject -issuer -enddate   # issuer CN = kubernetes, about 500 days
openssl x509 -in 70001.crt -noout -subject -issuer -enddate   # issuer CN = kubernetes, about 24 hours
openssl x509 -in accounting.crt -noout -issuer -subject -dates   # issuer == subject, 30 days
```

<details>
<summary>Show solution</summary>

**Step 1: manual**
```bash
openssl genrsa -out 60099.key 2048
openssl req -new -key 60099.key -out 60099.csr -subj "/CN=60099@internal.users"
openssl x509 -req -in 60099.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key \
  -CAcreateserial -CAserial /tmp/ca.srl -out 60099.crt -days 500
CLUSTER=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
kubectl config set-credentials 60099@internal.users --client-key=60099.key --client-certificate=60099.crt --embed-certs=true
kubectl config set-context 60099@internal.users --cluster=$CLUSTER --user=60099@internal.users
kubectl config get-contexts
```

**Step 2: through the API**
```bash
openssl genrsa -out 70001.key 2048
openssl req -new -key 70001.key -out 70001.csr -subj "/CN=70001@internal.users"
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: 70001@internal.users
spec:
  request: $(base64 -w0 < 70001.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
  - client auth
EOF
kubectl certificate approve 70001@internal.users
kubectl get csr 70001@internal.users -o jsonpath='{.status.certificate}' | base64 -d > 70001.crt
```

**Step 4: the one-liner**
- `-new`: create a new request.
- `-x509`: instead of a CSR, output a **self-signed certificate** directly (the key signs its own certificate).
- `-nodes`: do not encrypt the private key with a passphrase.
- `-keyout` / `-out`: where the key and certificate go. `-subj`: sets the subject so there is no interactive prompt.
- With no `-days`, the default validity is 30 days. Issuer equals subject because nobody else signed it.

**Why**
- In `openssl x509 -req`, `-req` means "the input is a **CSR**". In `openssl req`, `-x509` means "output a **certificate** instead of a CSR". The two flags are easy to mix up.
- The **CN becomes the username** and any `O` entries become groups. A certificate signed by the cluster CA is trusted by the API server as-is: that is why access to `ca.key` is as dangerous as cluster-admin, and why the CA key must never leave the control plane.
- Manual signing needs the CA key and root. The CSR API lets an admin approve requests without ever touching the key, and supports a shorter lifetime (`expirationSeconds`, minimum 600). The signer also caps it at `--cluster-signing-duration`.
- Authentication success with no authorization looks like `Forbidden`, not `Unauthorized`: the server knows who you are and has refused you. `kubectl auth whoami` confirms the identity the server sees.
- There is no revocation list for Kubernetes client certificates. Short lifetimes are the realistic mitigation.

</details>

---

## 39. Ingress with several paths, TLS and the one-liner

**Environment:** 🔧 Needs **ingress-nginx** (the annotations below are nginx-specific). It was retired in March 2026 but still installs:
```bash
helm upgrade --install ingress-nginx ingress-nginx --repo https://kubernetes.github.io/ingress-nginx \
  -n ingress-nginx --create-namespace --set controller.service.type=NodePort
kubectl -n ingress-nginx get svc ingress-nginx-controller      # note the HTTP and HTTPS NodePorts
kubectl get ingressclass                                       # class name: nginx
```
Needs `openssl` and `curl`. Replace `<node-ip>`, `<https-port>` and `<http-port>`. · **Time:** 12 min

**Setup**
```bash
kubectl create ns world
for c in europe asia; do
  kubectl -n world run $c --image=busybox:1.36 --labels=app=$c -- sh -c "mkdir -p /www && echo $c > /www/index.html && httpd -f -p 80 -h /www"
  kubectl -n world expose pod $c --port=80
done
kubectl create ns t75
kubectl -n t75 run accounting --image=busybox:1.36 --labels=app=accounting -- sh -c "mkdir -p /www && echo accounting > /www/index.html && httpd -f -p 80 -h /www"
kubectl -n t75 expose pod accounting --port=80 --name=accounting-service
```

**Task**
1. Create a self-signed certificate for host `world.universe.mine` and a TLS Secret `ingress-tls` in `world`.
2. Create Ingress `world` with TLS for that host, routing `/europe` to Service `europe` and `/asia` to Service `asia` (both port 80), so the backend receives `/`.
3. Show that plain HTTP is redirected to HTTPS by default, then disable the redirect with an annotation and show HTTP works.
4. In namespace `t75`, create TLS Secret `accounting-secret` (CN `accounting.internal.acme.com`), then create Ingress `accounting-ingress` with **one `kubectl create ingress` command**: host `accounting.internal.acme.com`, path `/accounting` as a **Prefix**, backend `accounting-service:80`, TLS with that Secret.

**Validate**
```bash
curl -sk --resolve world.universe.mine:<https-port>:<node-ip> https://world.universe.mine:<https-port>/europe     # europe
curl -sk --resolve world.universe.mine:<https-port>:<node-ip> https://world.universe.mine:<https-port>/asia       # asia
curl -sI --resolve world.universe.mine:<http-port>:<node-ip> http://world.universe.mine:<http-port>/europe | head -1   # 308 Permanent Redirect (default); 200 after the annotation
kubectl get ingress accounting-ingress -n t75 -o jsonpath='{.spec.tls[0].secretName} {.spec.rules[0].http.paths[0].pathType}{"\n"}'   # accounting-secret Prefix
curl -sk --resolve accounting.internal.acme.com:<https-port>:<node-ip> https://accounting.internal.acme.com:<https-port>/accounting   # accounting
```

<details>
<summary>Show solution</summary>

**Steps 1-3**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout cert.key -out cert.crt \
  -subj "/CN=world.universe.mine/O=world.universe.mine" -addext "subjectAltName=DNS:world.universe.mine"
kubectl -n world create secret tls ingress-tls --key cert.key --cert cert.crt
```
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: world
  namespace: world
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "false"      # add this only for the last part of step 3
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - world.universe.mine
    secretName: ingress-tls
  rules:
  - host: world.universe.mine
    http:
      paths:
      - path: /europe
        pathType: Prefix
        backend:
          service:
            name: europe
            port:
              number: 80
      - path: /asia
        pathType: Prefix
        backend:
          service:
            name: asia
            port:
              number: 80
```
Apply it **without** the `ssl-redirect` annotation first and run the HTTP check (308). Then add the annotation and check again (200).

**Step 4: one-liner**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout acc.key -out acc.crt \
  -subj "/CN=accounting.internal.acme.com" -addext "subjectAltName=DNS:accounting.internal.acme.com"
kubectl -n t75 create secret tls accounting-secret --key acc.key --cert acc.crt
kubectl create ingress accounting-ingress -n t75 --class=nginx \
  --rule="accounting.internal.acme.com/accounting*=accounting-service:80,tls=accounting-secret"
kubectl -n t75 get ingress accounting-ingress -o yaml
```

**Why**
- The TLS settings live under `.spec.tls` (hosts and secret). The Secret must be of type `kubernetes.io/tls`, in the **same namespace** as the Ingress. The `rules` section only describes routing.
- The trailing `*` in the one-liner's path means `pathType: Prefix`; without it the path is `Exact`.
- With a TLS section present, ingress-nginx redirects HTTP to HTTPS (308) unless `ssl-redirect` is `"false"`. In production you normally want the redirect.
- `rewrite-target: /` replaces the matched path with `/` before the request reaches the backend. Without it the backend would see `/europe` and answer 404. Regex rewrites (`/$1`) need `use-regex` and a capture group in the path.
- `--resolve` lets you test a hostname without editing DNS.

</details>

---

## 40. Security contexts and Linux capabilities

**Environment:** ✅ Any cluster · **Time:** 15 min

**Setup**
```bash
kubectl create ns ctx
kubectl create ns baseline-ns
kubectl label ns baseline-ns pod-security.kubernetes.io/enforce=baseline
```

**Task**
1. In namespace `ctx`, create pod `ctx-demo` (image `busybox:1.36`, `sleep 3600`) with these **pod-level** settings: user 1000, group 3000, `fsGroup` 2000, supplemental group 4000, seccomp `RuntimeDefault`. **Container-level:** no privilege escalation, read-only root filesystem, drop **all** capabilities and add back only `NET_BIND_SERVICE`. Give it a writable `emptyDir` at `/data`.
2. Prove each setting from inside the container (user and groups, `/data` ownership, `NoNewPrivs`, seccomp mode, capability set, read-only root).
3. Create pod `ctx-default` with no securityContext and compare its user and capability set.
4. In `baseline-ns`, show that adding `SYS_ADMIN` is rejected and adding `NET_BIND_SERVICE` is accepted.
5. Pin the enforced Pod Security level of `baseline-ns` to the policy version of an older release (for example `v1.30`) and show the label.

**Validate**
```bash
kubectl -n ctx exec ctx-demo -- id                                           # uid=1000 gid=3000 groups=2000,3000,4000 (order may differ)
kubectl -n ctx exec ctx-demo -- ls -ld /data                                 # group 2000, setgid bit (drwxrwsrwx)
kubectl -n ctx exec ctx-demo -- sh -c 'touch /data/ok && echo writable; touch /nope'   # writable, then: Read-only file system
kubectl -n ctx exec ctx-demo -- grep -E 'NoNewPrivs|Seccomp:' /proc/1/status           # NoNewPrivs: 1   Seccomp: 2
kubectl -n ctx exec ctx-demo -- grep CapBnd /proc/1/status                   # 0000000000000400  (bit 10 = NET_BIND_SERVICE)
kubectl -n ctx exec ctx-default -- id                                        # uid=0(root)
kubectl -n ctx exec ctx-default -- grep CapBnd /proc/1/status                # a much larger default set (typically 00000000a80425fb)
kubectl get ns baseline-ns -o jsonpath='{.metadata.labels}'                  # includes enforce-version
```

<details>
<summary>Show solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ctx-demo
  namespace: ctx
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    supplementalGroups: [4000]
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    emptyDir: {}
---
apiVersion: v1
kind: Pod
metadata:
  name: ctx-default
  namespace: ctx
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
```
Decode the capability mask on a host with libcap: `capsh --decode=0000000000000400` → `cap_net_bind_service`.

**Steps 4-5**
```bash
kubectl -n baseline-ns run bad --image=busybox:1.36 --overrides='{"spec":{"containers":[{"name":"bad","image":"busybox:1.36","command":["sleep","3600"],"securityContext":{"capabilities":{"add":["SYS_ADMIN"]}}}]}}'
# Error ... violates PodSecurity "baseline:latest": non-default capabilities (container "bad" must not include "SYS_ADMIN" ...)
kubectl -n baseline-ns run ok --image=busybox:1.36 --overrides='{"spec":{"containers":[{"name":"ok","image":"busybox:1.36","command":["sleep","3600"],"securityContext":{"capabilities":{"add":["NET_BIND_SERVICE"]}}}]}}'
kubectl label ns baseline-ns pod-security.kubernetes.io/enforce-version=v1.30 --overwrite
```

**Why**
- Pod-level `securityContext` applies to all containers; **container-level values override** it where both exist. `fsGroup` changes group ownership of volumes. `supplementalGroups` adds extra group IDs.
- `capabilities` split root's power into units. The default set is generous (chown, setuid, net_raw ...). **Drop `ALL`**, then add back only what the app needs. A non-root process shows `CapEff: 0` anyway, so check `CapBnd` (the bounding set) to see what the container could ever have.
- Dangerous capabilities: `SYS_ADMIN` (mounts and much of root's power, close to privileged), `NET_ADMIN` (reconfigure the network), `SYS_PTRACE` (inspect and tamper with other processes), `DAC_READ_SEARCH` (bypass file read permission checks, historically used for container escapes).
- `allowPrivilegeEscalation: false` sets the kernel's `no_new_privs` bit, which blocks setuid binaries and `sudo` from raising privileges. It is required by the `restricted` Pod Security level. `readOnlyRootFilesystem` is a good immutability control but is **not** part of the `restricted` standard.
- `baseline` allows only a short list of capabilities (including `NET_BIND_SERVICE`) and rejects the rest.
- `pod-security.kubernetes.io/<mode>-version` pins the policy definition to the rules that shipped with a given Kubernetes minor version, so an upgrade can't suddenly change what a namespace admits. `latest` (the default) follows the cluster version.

</details>

---

## 41. Sysctls: node hardening and pod-level settings

**Environment:** ✅ Any cluster · needs root on a node. These changes alter node kernel settings, so use a lab node and note the original values first. · **Node:** `k8s-w1` · **Time:** 10 min

**Task**
1. On `k8s-w1`, create `/etc/sysctl.d/99-k8s-hardening.conf` with: `net.ipv4.conf.all.rp_filter = 1`, `net.ipv4.conf.default.rp_filter = 1`, `kernel.dmesg_restrict = 1`, `kernel.kptr_restrict = 2`, `fs.protected_hardlinks = 1`, `fs.protected_symlinks = 1`, `net.ipv4.tcp_syncookies = 1`. Keep the settings Kubernetes needs: `net.ipv4.ip_forward = 1` and `net.bridge.bridge-nf-call-iptables = 1`. Apply them and verify.
2. Run pod `sysctl-safe` with the **safe** pod-level sysctls `net.ipv4.ip_local_port_range="1024 65535"` and `kernel.shm_rmid_forced=1`, and prove the values inside the container.
3. Run pod `sysctl-unsafe` on `k8s-w1` with `kernel.msgmax=65536`. Show it is refused.
4. Allow that sysctl on the node through the kubelet configuration, and prove the pod now runs.

**Validate**
```bash
sysctl -n kernel.dmesg_restrict kernel.kptr_restrict net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables   # 1 2 1 1
kubectl exec sysctl-safe -- cat /proc/sys/net/ipv4/ip_local_port_range      # 1024 65535
kubectl exec sysctl-safe -- cat /proc/sys/kernel/shm_rmid_forced            # 1
kubectl get pod sysctl-unsafe                                               # SysctlForbidden (before step 4)
kubectl describe pod sysctl-unsafe | grep -i -A1 forbidden                  # forbidden sysctl: "kernel.msgmax" not allowlisted
kubectl exec sysctl-unsafe -- cat /proc/sys/kernel/msgmax                   # 65536 (after step 4)
```

<details>
<summary>Show solution</summary>

**Step 1 (on `k8s-w1`)**
```bash
cat > /etc/sysctl.d/99-k8s-hardening.conf <<'EOF'
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
kernel.dmesg_restrict = 1
kernel.kptr_restrict = 2
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
net.ipv4.tcp_syncookies = 1
EOF
modprobe br_netfilter          # the bridge setting only exists when this module is loaded
sysctl --system
sysctl -n kernel.dmesg_restrict kernel.kptr_restrict net.ipv4.ip_forward
```

**Steps 2-4**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sysctl-safe
spec:
  securityContext:
    sysctls:
    - name: net.ipv4.ip_local_port_range
      value: "1024 65535"
    - name: kernel.shm_rmid_forced
      value: "1"
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: sysctl-unsafe
spec:
  nodeName: k8s-w1
  securityContext:
    sysctls:
    - name: kernel.msgmax
      value: "65536"
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
```
Allow it: in `/var/lib/kubelet/config.yaml` on `k8s-w1` add
```yaml
allowedUnsafeSysctls:
- "kernel.msg*"
```
then `systemctl restart kubelet`, delete and re-create `sysctl-unsafe`.

**Why**
- **Node-level** sysctls change the host kernel for everything on the node. `rp_filter` drops packets with spoofed source addresses, `dmesg_restrict` and `kptr_restrict` hide kernel logs and addresses from unprivileged users (useful to attackers building exploits), `protected_hardlinks`/`protected_symlinks` block classic link-based privilege escalation, and `tcp_syncookies` helps against SYN floods. `ip_forward` and `bridge-nf-call-iptables` are **required** for pod networking, so never turn them off in a hardening pass.
- **Pod-level** sysctls only affect the pod's own namespaces. Only a short allow-list counts as **safe** by default (for example `kernel.shm_rmid_forced`, `net.ipv4.ip_local_port_range`, `net.ipv4.tcp_syncookies`, `net.ipv4.ping_group_range`, `net.ipv4.ip_unprivileged_port_start`). It is not "all `net.*`". Anything else is **unsafe** and refused unless the node's kubelet explicitly allows it. Check the official docs for the list of your version.
- The pod is refused at the kubelet (status `SysctlForbidden`), not by the API server, so the pod object exists but never runs.
- Spell the sysctl names carefully: it is `net.ipv4.ip_local_port_range`, with an underscore between `local` and `port`.

</details>
