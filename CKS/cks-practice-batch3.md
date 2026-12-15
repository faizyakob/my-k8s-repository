# CKS Practice Exercises: Image Signing, Secrets, TLS and a Mixed Mock Exam

Each exercise follows the same layout: **Environment → Setup → Task → Validate → Solution (collapsed)**. Try the task, run the validation, and only open the solution if you are stuck or want to compare.

**Environment key**
- ✅ Any cluster: works on a kubeadm homelab or on iximiuzlab
- 🔧 Needs setup: extra install or a specific cluster feature (stated in the flag)
- ⚠️ Ubuntu required: needs Ubuntu node features (none in this set)

`k` stands for `kubectl` (`alias k=kubectl`). Nodes are called `k8s-cp` (control plane), `k8s-w1` and `k8s-w2` (workers). Adjust the names to your cluster.

| # | Topic | Environment | Time |
|---|---|---|---|
| 24 | Image signing with cosign | 🔧 Needs `cosign`, `jq`, and a local registry (podman or docker) | 12 min |
| 25 | Secrets handling | ✅ Any cluster | 10 min |
| 26 | Ingress TLS | 🔧 Needs an ingress controller, `openssl`, `curl` | 12 min |
| 27 | Mutual TLS with nginx | ✅ Any cluster (needs `openssl`, `curl`) | 12 min |
| 28 | Container immutability and risky pod settings | ✅ Any cluster (needs `jq`) | 10 min |
| 29 | Mixed mock exam (7 tasks) | ✅ Any cluster; task 2 needs a CNI that enforces NetworkPolicy; task 7 needs SSH to a kubeadm worker | 60 min |

---

## 24. Image signing with cosign

**Environment:** 🔧 Needs `cosign` (pre-built binary from the sigstore/cosign GitHub releases), `jq`, and a local registry. The commands below use podman; replace `podman` with `docker` if that is what you have. The flags shown are for cosign v2.x. Cosign v3 changed several defaults (bundle format, signing configuration), so check `cosign sign --help` if a flag is rejected. · **Time:** 12 min

**Setup**
```bash
podman run -d --name registry -p 5000:5000 docker.io/library/registry:2
podman pull busybox:1.36
podman tag busybox:1.36 localhost:5000/demo/app:1.0
podman push --tls-verify=false localhost:5000/demo/app:1.0
```

**Task**
1. Generate a cosign key pair (empty password is fine for the drill).
2. Sign `localhost:5000/demo/app:1.0` with the private key, without uploading to a public transparency log.
3. Verify the signature with the public key and record the image **digest** that cosign reports.
4. Simulate tag tampering: push a **different** image to the same tag and show that verification now fails.
5. Show that the original, signed image is still verifiable by its digest.

**Validate**
```bash
cosign verify --key cosign.pub --insecure-ignore-tlog=true --allow-insecure-registry \
  localhost:5000/demo/app@sha256:<original-digest> | jq -r '.[0].critical.image["docker-manifest-digest"]'
# prints the original digest (step 5)

cosign verify --key cosign.pub --insecure-ignore-tlog=true --allow-insecure-registry localhost:5000/demo/app:1.0
# after tampering (step 4): Error: no signatures found / no matching signatures
```

<details>
<summary>Show solution</summary>

**Steps 1-3: key, sign, verify**
```bash
COSIGN_PASSWORD="" cosign generate-key-pair            # creates cosign.key and cosign.pub
cosign sign --key cosign.key --tlog-upload=false --allow-insecure-registry --yes localhost:5000/demo/app:1.0
cosign verify --key cosign.pub --insecure-ignore-tlog=true --allow-insecure-registry localhost:5000/demo/app:1.0 \
  | tee verify.json | jq .
DIGEST=$(jq -r '.[0].critical.image["docker-manifest-digest"]' verify.json)
echo $DIGEST
```
(Cosign warns that signing by tag is discouraged. The signature is stored against the digest the tag pointed to at signing time.)

**Step 4: tamper**
```bash
podman pull alpine:3.20
podman tag alpine:3.20 localhost:5000/demo/app:1.0
podman push --tls-verify=false localhost:5000/demo/app:1.0
cosign verify --key cosign.pub --insecure-ignore-tlog=true --allow-insecure-registry localhost:5000/demo/app:1.0   # fails
```

**Step 5: original still verifiable by digest**
```bash
cosign verify --key cosign.pub --insecure-ignore-tlog=true --allow-insecure-registry \
  localhost:5000/demo/app@${DIGEST} | jq -r '.[0].critical.image["docker-manifest-digest"]'
```

**Why**
- A tag is a **mutable pointer**. Anyone with push access can move `1.0` to different content. A signature is bound to the **digest** (the content hash), so after the tag moves, the new digest has no signature and verification fails.
- Therefore, reference images by digest (`image: registry/app@sha256:...`) in workloads. A tag-only reference can silently change under you.
- Cosign stores the signature in the registry next to the image (a tag like `sha256-<digest>.sig`). No separate signature file needs to be distributed; only the public key does.
- `--tlog-upload=false` and `--insecure-ignore-tlog=true` skip the public Rekor transparency log. That is acceptable for a private drill; in production the log gives you a public audit trail of signing events.
- Keep the private key out of the cluster and out of Git. Only the public key is needed to verify.

</details>

---

## 25. Secrets handling

**Environment:** ✅ Any cluster · **Time:** 10 min

**Setup**
```bash
kubectl create ns secrets-demo
kubectl -n secrets-demo create configmap app-config --from-literal=LOG_LEVEL=info --from-literal=DB_PASSWORD=hunter2
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: secrets-demo
spec:
  replicas: 1
  selector:
    matchLabels: {app: app}
  template:
    metadata:
      labels: {app: app}
    spec:
      containers:
      - name: app
        image: busybox:1.36
        command: ["sleep", "3600"]
        envFrom:
        - configMapRef: {name: app-config}
EOF
```

**Task:** The database password is stored in a ConfigMap and exposed as an environment variable. Fix it:
1. Create Secret `db-credentials` with key `password` holding the value, and make the Secret **immutable**.
2. Remove `DB_PASSWORD` from the ConfigMap. `LOG_LEVEL` must keep working.
3. Mount the Secret into the Deployment as a **read-only volume** at `/etc/db`, so the password is the file `/etc/db/password` with mode `0440`.
4. The container must run as non-root user `10001`, and that user must be able to read the file.

**Validate**
```bash
kubectl -n secrets-demo rollout status deploy/app
kubectl -n secrets-demo exec deploy/app -- sh -c 'env | grep -E "DB_PASSWORD|LOG_LEVEL"'   # only LOG_LEVEL=info
kubectl -n secrets-demo exec deploy/app -- id -u                                           # 10001
kubectl -n secrets-demo exec deploy/app -- cat /etc/db/password                            # hunter2
kubectl -n secrets-demo exec deploy/app -- stat -c '%a %u:%g' /etc/db/password             # 440 0:10001
kubectl -n secrets-demo exec deploy/app -- sh -c 'echo x > /etc/db/password'               # Read-only file system
kubectl -n secrets-demo get cm app-config -o yaml | grep -c hunter2                        # 0
kubectl -n secrets-demo get secret db-credentials -o jsonpath='{.immutable}'               # true
kubectl -n secrets-demo patch secret db-credentials -p '{"stringData":{"password":"x"}}'   # fails: field is immutable
```

<details>
<summary>Show solution</summary>

**Secret and ConfigMap**
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: secrets-demo
immutable: true
stringData:
  password: hunter2
EOF
kubectl -n secrets-demo patch configmap app-config --type=json -p='[{"op":"remove","path":"/data/DB_PASSWORD"}]'
```

**Deployment**
```bash
kubectl -n secrets-demo edit deploy app
```
```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        fsGroup: 10001
      containers:
      - name: app
        image: busybox:1.36
        command: ["sleep", "3600"]
        envFrom:
        - configMapRef: {name: app-config}
        volumeMounts:
        - name: db
          mountPath: /etc/db
          readOnly: true
      volumes:
      - name: db
        secret:
          secretName: db-credentials
          defaultMode: 0440
```
The edit triggers a new rollout, which is what makes the pod drop the old `DB_PASSWORD` environment variable. Environment variables are fixed when the container starts, so removing the key from the ConfigMap alone changes nothing for running pods.

**Why**
- Environment variables leak easily: they show up in `kubectl describe`, `/proc/<pid>/environ`, crash dumps, and child processes. A file with restrictive permissions on a read-only mount is a smaller exposure.
- Secret volume files are owned by root. With `fsGroup: 10001` the group of the files becomes `10001`, and mode `0440` gives that group read access. Without `fsGroup` (and with mode `0400`) a non-root user can't read its own secret.
- **Base64 is encoding, not encryption.** Anyone allowed to `get` the Secret can decode it (`kubectl get secret ... -o jsonpath='{.data.password}' | base64 -d`). The protections are RBAC, encryption at rest in etcd, and not putting secrets in ConfigMaps.
- `immutable: true` prevents accidental or malicious edits and lets the kubelet stop watching the Secret. To change it, delete and recreate it (and restart the pods).

</details>

---

## 26. Ingress TLS

**Environment:** 🔧 Needs an ingress controller, `openssl`, and `curl`. Any controller works; the exercise is controller-agnostic. ingress-nginx was retired in March 2026 (it still installs, but gets no fixes), so for a new setup Traefik is an easy alternative:
```bash
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik -n traefik --create-namespace --set service.type=NodePort
kubectl -n traefik get svc traefik          # note the NodePort mapped to 443
kubectl get ingressclass                    # note the class name (traefik)
```
· **Time:** 12 min

**Setup**
```bash
kubectl create ns tls-demo
kubectl -n tls-demo create deploy web --image=nginx
kubectl -n tls-demo expose deploy web --port=80
```
Replace `<class>`, `<node-ip>` and `<https-nodeport>` below with your values.

**Task**
1. Create a self-signed certificate for host `secure.example.local` (with a matching subjectAltName), valid for 365 days.
2. Store it as TLS Secret `web-tls` in `tls-demo`.
3. Create Ingress `web` that serves `secure.example.local` over TLS using that Secret and routes `/` to Service `web` port 80.
4. Prove the controller serves **your** certificate. Then delete the Secret, prove the controller falls back to its **default** certificate, and restore the Secret.

**Validate**
```bash
curl --cacert tls.crt --resolve secure.example.local:<https-nodeport>:<node-ip> \
  https://secure.example.local:<https-nodeport>/                                  # nginx welcome page, no certificate error
echo | openssl s_client -connect <node-ip>:<https-nodeport> -servername secure.example.local 2>/dev/null \
  | openssl x509 -noout -subject -issuer                                          # subject=CN = secure.example.local, issuer identical (self-signed)
```
After deleting the Secret, the same `openssl` command shows the controller's default certificate (a different subject, for example "Fake Certificate" or "DEFAULT CERT"), and `curl --cacert tls.crt ...` fails with a verification error.

<details>
<summary>Show solution</summary>

**Steps 1-2: certificate and Secret**
```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=secure.example.local" \
  -addext "subjectAltName=DNS:secure.example.local"
kubectl -n tls-demo create secret tls web-tls --cert=tls.crt --key=tls.key
```

**Step 3: Ingress**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: tls-demo
spec:
  ingressClassName: <class>
  tls:
  - hosts:
    - secure.example.local
    secretName: web-tls
  rules:
  - host: secure.example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```
```bash
kubectl apply -f ingress.yaml
kubectl -n tls-demo get ingress web
```

**Step 4: fallback behaviour**
```bash
kubectl -n tls-demo delete secret web-tls
echo | openssl s_client -connect <node-ip>:<https-nodeport> -servername secure.example.local 2>/dev/null | openssl x509 -noout -subject -issuer
kubectl -n tls-demo create secret tls web-tls --cert=tls.crt --key=tls.key      # restore
```

**Why**
- The TLS Secret must be in the **same namespace as the Ingress**, and have type `kubernetes.io/tls` with keys `tls.crt` and `tls.key`. A Secret in the wrong namespace, or with the wrong name, is the classic reason a controller serves its default certificate instead.
- The default certificate is a strong diagnostic: if you see "Fake Certificate" (ingress-nginx) or a default cert (other controllers), the controller could not load your Secret.
- A self-signed certificate has `Issuer == Subject`. Clients reject it unless they are told to trust it. `curl --cacert tls.crt` trusts that one certificate, and `-k` skips verification entirely (fine for a drill, not for real use).
- The SAN matters: modern clients ignore the CN and check the subjectAltName, so a certificate with only a CN fails verification even when the CN is correct.
- `--resolve` lets you test a hostname without editing DNS or `/etc/hosts`.

</details>

---

## 27. Mutual TLS with nginx

**Environment:** ✅ Any cluster (needs `openssl` and `curl` on your workstation) · **Time:** 12 min

**Task**
1. Create a private CA, a **server** certificate for `mtls.local`, and a **client** certificate with CN `client1`, all signed by that CA.
2. Run an nginx pod `mtls` that listens on port 8443 with TLS and **requires** a client certificate signed by your CA. A request should return `hello <client certificate subject>`.
3. Prove three cases: no client certificate is rejected, a valid client certificate works, and a client certificate from a **different CA** is rejected.

**Validate** (from the workstation, with `kubectl port-forward pod/mtls 8443:8443 &` running)
```bash
curl -s --cacert ca.crt --resolve mtls.local:8443:127.0.0.1 https://mtls.local:8443/
# 400 Bad Request ... No required SSL certificate was sent

curl -s --cacert ca.crt --cert client.crt --key client.key --resolve mtls.local:8443:127.0.0.1 https://mtls.local:8443/
# hello CN=client1

curl -s --cacert ca.crt --cert rogue.crt --key rogue.key --resolve mtls.local:8443:127.0.0.1 https://mtls.local:8443/
# fails: curl error 56 (alert unknown ca) or HTTP 400, depending on the TLS version negotiated
```

<details>
<summary>Show solution</summary>

**Step 1: certificates**
```bash
# CA
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.crt -days 365 -subj "/CN=demo-ca"

# server certificate (with SAN)
openssl req -newkey rsa:2048 -nodes -keyout tls.key -out server.csr -subj "/CN=mtls.local"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out tls.crt -days 365 \
  -extfile <(printf "subjectAltName=DNS:mtls.local")

# client certificate
openssl req -newkey rsa:2048 -nodes -keyout client.key -out client.csr -subj "/CN=client1"
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt -days 365

# a certificate from a different, untrusted CA (for the negative test)
openssl req -x509 -newkey rsa:2048 -nodes -keyout rogue-ca.key -out rogue-ca.crt -days 365 -subj "/CN=rogue-ca"
openssl req -newkey rsa:2048 -nodes -keyout rogue.key -out rogue.csr -subj "/CN=client1"
openssl x509 -req -in rogue.csr -CA rogue-ca.crt -CAkey rogue-ca.key -CAcreateserial -out rogue.crt -days 365
```

**Step 2: nginx configuration and pod**
```bash
cat > nginx.conf <<'EOF'
events {}
http {
  server {
    listen 8443 ssl;
    server_name mtls.local;
    ssl_certificate         /etc/nginx/certs/tls.crt;
    ssl_certificate_key     /etc/nginx/certs/tls.key;
    ssl_client_certificate  /etc/nginx/certs/ca.crt;
    ssl_verify_client       on;
    location / {
      return 200 "hello $ssl_client_s_dn\n";
    }
  }
}
EOF
kubectl create secret generic mtls-server --from-file=tls.crt --from-file=tls.key --from-file=ca.crt
kubectl create configmap nginx-mtls --from-file=nginx.conf
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mtls
spec:
  containers:
  - name: nginx
    image: nginx:stable
    ports:
    - containerPort: 8443
    volumeMounts:
    - name: certs
      mountPath: /etc/nginx/certs
      readOnly: true
    - name: conf
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf
      readOnly: true
  volumes:
  - name: certs
    secret:
      secretName: mtls-server
  - name: conf
    configMap:
      name: nginx-mtls
```
```bash
kubectl apply -f pod.yaml
kubectl wait --for=condition=Ready pod/mtls --timeout=60s
kubectl port-forward pod/mtls 8443:8443 &
```

**Step 3:** run the three `curl` commands from the validation section.

**Why**
- In ordinary TLS only the **client verifies the server**. In **mutual** TLS the server also demands a certificate and verifies it against a CA it trusts (`ssl_client_certificate` plus `ssl_verify_client on`).
- Trust is defined by the CA, not by the name in the certificate. The rogue certificate also says `CN=client1`, but it chains to a CA the server doesn't trust, so it fails. This is why an identity must always be checked against a trusted issuer.
- The server certificate needs a subjectAltName for the hostname the client uses; the client needs `ca.crt` to trust the server. Both directions need a CA.
- Kubernetes uses the same idea everywhere inside the control plane (API server ↔ kubelet, API server ↔ etcd). A client certificate's CN and O become the username and group.
- Service meshes automate certificate issuing and rotation for pod-to-pod mTLS. The mechanism underneath is what you just built by hand.

</details>

---

## 28. Container immutability and risky pod settings

**Environment:** ✅ Any cluster (needs `jq`) · **Time:** 10 min

**Setup**
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: lockdown
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lockdown
spec:
  replicas: 1
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: nginx
        image: nginx:stable
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: debug
  namespace: lockdown
spec:
  replicas: 1
  selector:
    matchLabels: {app: debug}
  template:
    metadata:
      labels: {app: debug}
    spec:
      containers:
      - name: tools
        image: busybox:1.36
        command: ["sleep", "3600"]
        securityContext:
          privileged: true
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monitor
  namespace: lockdown
spec:
  replicas: 1
  selector:
    matchLabels: {app: monitor}
  template:
    metadata:
      labels: {app: monitor}
    spec:
      hostPID: true
      containers:
      - name: watcher
        image: busybox:1.36
        command: ["sleep", "3600"]
        volumeMounts:
        - name: hostlogs
          mountPath: /host/var/log
      volumes:
      - name: hostlogs
        hostPath:
          path: /var/log
EOF
```

**Task**
1. List the pods in namespace `lockdown` that run privileged containers, share the host's PID, network or IPC namespace, or mount `hostPath` volumes. Write them as `namespace/name`, one per line, to `/tmp/risky.txt`.
2. Fix `debug` and `monitor` so they no longer do any of those things, while still running.
3. Make `web` immutable: read-only root filesystem, and it must still serve traffic.

**Validate**
```bash
cat /tmp/risky.txt                                    # lockdown/debug-<hash>  and  lockdown/monitor-<hash>

# after the fix, this returns nothing:
kubectl -n lockdown get pods -o json | jq -r '.items[] | select(
  (.spec.hostPID==true) or (.spec.hostNetwork==true) or (.spec.hostIPC==true)
  or (any(.spec.containers[]; .securityContext.privileged==true))
  or (any(.spec.volumes[]?; has("hostPath")))
) | "\(.metadata.namespace)/\(.metadata.name)"'

kubectl -n lockdown rollout status deploy/web
kubectl -n lockdown exec deploy/web -- touch /etc/probe                 # Read-only file system
kubectl -n lockdown exec deploy/web -- touch /tmp/probe && echo OK      # OK (writable emptyDir)
kubectl -n lockdown run curl --rm -it --restart=Never --image=busybox:1.36 -- \
  wget -qO- -T3 http://$(kubectl -n lockdown get pod -l app=web -o jsonpath='{.items[0].status.podIP}')   # nginx welcome page
kubectl -n lockdown get pods                                            # all Running
```

<details>
<summary>Show solution</summary>

**Step 1: find the risky pods**
```bash
kubectl -n lockdown get pods -o json | jq -r '.items[] | select(
  (.spec.hostPID==true) or (.spec.hostNetwork==true) or (.spec.hostIPC==true)
  or (any(.spec.containers[]; .securityContext.privileged==true))
  or (any(.spec.volumes[]?; has("hostPath")))
) | "\(.metadata.namespace)/\(.metadata.name)"' | tee /tmp/risky.txt
```
Run the same filter without `-n lockdown` (use `-A`) to see the whole cluster. Expect system pods in `kube-system` (control plane static pods, CNI, kube-proxy) to appear. They legitimately need host access.

**Step 2: fix `debug` and `monitor`**
```bash
kubectl -n lockdown patch deploy debug --type=json -p='[
  {"op":"remove","path":"/spec/template/spec/containers/0/securityContext/privileged"}
]'
kubectl -n lockdown edit deploy monitor       # delete: hostPID: true, the volumeMounts entry, and the hostPath volume
```
Optionally harden them further:
```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

**Step 3: make `web` immutable**
```bash
kubectl -n lockdown edit deploy web
```
```yaml
spec:
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:stable
        securityContext:
          readOnlyRootFilesystem: true
        volumeMounts:
        - {name: cache, mountPath: /var/cache/nginx}
        - {name: run,   mountPath: /var/run}
        - {name: tmp,   mountPath: /tmp}
      volumes:
      - {name: cache, emptyDir: {}}
      - {name: run,   emptyDir: {}}
      - {name: tmp,   emptyDir: {}}
```

**Why**
- **Immutable containers**: an attacker who gets code execution can't drop tools or modify binaries on a read-only root filesystem. Anything the app really must write goes to an explicit `emptyDir`, so writable paths are deliberate and visible.
- nginx writes its cache, pid file and temp files at startup. That is why exactly those paths need writable volumes. The official image's entrypoint may log that it "can not modify /etc/nginx/conf.d/default.conf (read-only file system?)". That is harmless.
- `privileged: true` gives the container nearly all host capabilities and device access. `hostPID` lets it see and signal every process on the node. `hostPath` exposes node files (a mounted `/var/log` or container runtime socket is often an escape route).
- Look for these settings during reviews and in audits. Pod Security `baseline` already blocks all of them in a namespace.

</details>

---

## 29. Mixed mock exam

**Environment:** ✅ Any cluster. Task 2 needs a CNI that enforces NetworkPolicy. Task 7 needs SSH access to a kubeadm worker (`k8s-w2`). · **Time:** 60 minutes for all seven tasks

Rules for a realistic session: no hints from the exercises above, only the official Kubernetes documentation, and a timer. Validation commands are given for each task. Solutions are collapsed.

**Setup** (run once, before starting the timer; task 7 has its own setup when you reach it)
```bash
kubectl create ns mock

# task 1
kubectl -n mock create sa reporter
kubectl create clusterrolebinding mock-reporter --clusterrole=edit --serviceaccount=mock:reporter

# task 2
kubectl -n mock run server --image=busybox:1.36 --labels=role=server --port=80 -- \
  sh -c 'mkdir -p /www && echo server > /www/index.html && httpd -f -p 80 -h /www'
kubectl -n mock expose pod server --port=80
kubectl -n mock run client --image=busybox:1.36 --labels=role=client -- sleep 3600
kubectl -n mock run other  --image=busybox:1.36 --labels=role=other  -- sleep 3600

# task 3
kubectl create ns mock-psa
kubectl -n mock-psa create deploy app --image=nginx

# task 4
kubectl -n mock create deploy leaky --image=busybox:1.36 -- sleep 3600
kubectl -n mock set env deploy/leaky API_KEY=abc123
```
Save this for task 6 as `Dockerfile.mock`:
```dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN npm install && chmod -R 777 /app
ENV API_TOKEN=s3cr3t-token
EXPOSE 3000
CMD ["node", "server.js"]
```

---

### Task 1: RBAC least privilege (8 min)

ServiceAccount `reporter` in namespace `mock` has far more access than it needs. It should only be able to `get` and `list` pods **in `mock`**. Remove everything else it has.

**Validate**
```bash
SA=system:serviceaccount:mock:reporter
kubectl auth can-i list pods -n mock --as $SA            # yes
kubectl auth can-i get pods -n mock --as $SA             # yes
kubectl auth can-i delete pods -n mock --as $SA          # no
kubectl auth can-i get secrets -n mock --as $SA          # no
kubectl auth can-i list pods -n default --as $SA         # no
kubectl get clusterrolebinding mock-reporter             # NotFound
```

<details>
<summary>Show solution</summary>

```bash
kubectl delete clusterrolebinding mock-reporter
kubectl -n mock create role pod-reader --verb=get,list --resource=pods
kubectl -n mock create rolebinding reporter-pod-reader --role=pod-reader --serviceaccount=mock:reporter
```
The `edit` ClusterRole bound cluster-wide gave write access to most resources in **every** namespace. A namespaced Role plus RoleBinding limits both the verbs and the scope.

</details>

---

### Task 2: NetworkPolicy (9 min)

In namespace `mock`, allow ingress to pods labelled `role=server` **only** from pods labelled `role=client`, on TCP port 80. Do not restrict egress for any pod.

**Validate**
```bash
kubectl -n mock exec client -- wget -qO- -T2 http://server     # server
kubectl -n mock exec other  -- wget -qO- -T2 http://server     # wget: download timed out
```

<details>
<summary>Show solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: server-ingress
  namespace: mock
spec:
  podSelector:
    matchLabels:
      role: server
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: client
    ports:
    - protocol: TCP
      port: 80
```
Listing only `Ingress` in `policyTypes` leaves egress unrestricted for every pod, which is what the task asks.

</details>

---

### Task 3: Pod Security Admission (7 min)

In namespace `mock-psa`, **enforce** the `baseline` standard, and **warn** and **audit** on `restricted`. Show that a privileged pod is rejected and that a normal pod is admitted with a warning.

**Validate**
```bash
kubectl get ns mock-psa --show-labels
kubectl -n mock-psa run priv --image=nginx --privileged   # Error ... violates PodSecurity "baseline:latest": privileged
kubectl -n mock-psa run ok --image=nginx                  # pod/ok created, preceded by a Warning about "restricted:latest"
```

<details>
<summary>Show solution</summary>

```bash
kubectl label ns mock-psa \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```
The three modes are independent: `enforce` rejects, `warn` prints a warning to the client, `audit` records an audit annotation. Using a stricter level for `warn` and `audit` than for `enforce` is the usual way to see what would break before tightening enforcement.

</details>

---

### Task 4: Secret instead of environment variable (9 min)

Deployment `leaky` in `mock` has the API key in an environment variable. Store the value in a Secret named `api-key`, and make the container read it from the file `/etc/api/key` (mode `0400`, read-only mount). The environment variable must be gone, and the plain value must not appear in the Deployment spec.

**Validate**
```bash
kubectl -n mock rollout status deploy/leaky
kubectl -n mock exec deploy/leaky -- sh -c 'env | grep API_KEY'                 # no output
kubectl -n mock exec deploy/leaky -- cat /etc/api/key                           # abc123
kubectl -n mock exec deploy/leaky -- stat -c '%a' /etc/api/key                  # 400
kubectl -n mock get deploy leaky -o yaml | grep -c abc123                       # 0
```

<details>
<summary>Show solution</summary>

```bash
kubectl -n mock create secret generic api-key --from-literal=key=abc123
kubectl -n mock edit deploy leaky
```
```yaml
spec:
  template:
    spec:
      containers:
      - name: busybox
        image: busybox:1.36
        command: ["sleep", "3600"]
        # delete the env: entry for API_KEY
        volumeMounts:
        - name: api
          mountPath: /etc/api
          readOnly: true
      volumes:
      - name: api
        secret:
          secretName: api-key
          defaultMode: 0400
```
The secret's key name (`key`) becomes the file name, so the file is `/etc/api/key`.

</details>

---

### Task 5: Service account tokens (6 min)

New pods in namespace `mock` that use the default ServiceAccount must **not** get an API token mounted, without having to edit each pod.

**Validate**
```bash
kubectl -n mock run t5 --image=busybox:1.36 -- sleep 3600
kubectl -n mock wait --for=condition=Ready pod/t5 --timeout=60s
kubectl -n mock exec t5 -- ls /var/run/secrets/kubernetes.io/serviceaccount     # No such file or directory
```

<details>
<summary>Show solution</summary>

```bash
kubectl -n mock patch serviceaccount default -p '{"automountServiceAccountToken": false}'
```
The setting on the ServiceAccount is the default for all pods using it. A pod can still opt in with its own `automountServiceAccountToken: true`. Pods that already exist keep the token until they are recreated.

</details>

---

### Task 6: Dockerfile review (7 min)

List the security problems in `Dockerfile.mock` and write a corrected version.

**Validate** (tick each problem you found)
- [ ] Unpinned, large base image (`latest`)
- [ ] `COPY . .` copies the whole build context (possible `.env`, `.git`, keys)
- [ ] `chmod -R 777`
- [ ] Secret in `ENV`
- [ ] Runs as root (no `USER`)
- [ ] `npm install` instead of a reproducible, production-only install

<details>
<summary>Show solution</summary>

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --chown=node:node src/ ./src/
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```
Add a `.dockerignore` containing `.git`, `.env`, `node_modules`, and similar. Supply `API_TOKEN` at runtime from a Kubernetes Secret, not at build time. The `node` user ships with the official image. Pin the base image by digest for fully reproducible builds.

</details>

---

### Task 7: Broken kubelet (14 min)

**Setup**, only when you start this task. On `k8s-w2`:
```bash
mkdir -p /root/backup && cp /var/lib/kubelet/config.yaml /root/backup/kubelet-config.yaml.orig
sed -i 's|clientCAFile: /etc/kubernetes/pki/ca.crt|clientCAFile: /etc/kubernetes/pki/ca.crtt|' /var/lib/kubelet/config.yaml
systemctl restart kubelet
```
After about a minute, `kubectl get nodes` shows `k8s-w2` as `NotReady`. Using only node-level tools, find the cause and bring the node back to `Ready`.

**Validate**
```bash
kubectl get nodes                                                                 # k8s-w2 Ready
systemctl is-active kubelet                                                       # active   (on k8s-w2)
diff /root/backup/kubelet-config.yaml.orig /var/lib/kubelet/config.yaml           # no output (on k8s-w2)
```

<details>
<summary>Show solution</summary>

```bash
# on k8s-w2
systemctl status kubelet --no-pager
journalctl -u kubelet --no-pager | tail -20        # open /etc/kubernetes/pki/ca.crtt: no such file or directory
vi /var/lib/kubelet/config.yaml                    # fix clientCAFile: /etc/kubernetes/pki/ca.crt
systemctl restart kubelet
systemctl is-active kubelet
```
Then `kubectl get nodes` from the control plane. The kubelet can't start without its configuration, so no heartbeat reaches the API server and the node goes `NotReady`. The kubelet journal is the first place to look because the API server can't tell you why a node went silent.

</details>
