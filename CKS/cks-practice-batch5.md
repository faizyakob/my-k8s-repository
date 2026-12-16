# CKS Practice Exercises: Runtime Security, Images and Host Hardening

Each exercise follows the same layout: **Environment → Setup → Task → Validate → Solution (collapsed)**. Try the task, run the validation, and only open the solution if you are stuck or want to compare.

**Environment key**
- ✅ Any cluster: works on a kubeadm homelab or on iximiuzlab
- 🔧 Needs setup: extra install or a specific cluster feature (stated in the flag)
- ⚠️ Ubuntu required: needs Ubuntu node features (`apt`, AppArmor, `ufw`)

`k` stands for `kubectl`. Nodes are called `k8s-cp` (control plane), `k8s-w1` and `k8s-w2` (workers). Adjust the names to your cluster.

**Install tips for RHEL 10:** development packages are missing from the default subscribed repos, so prefer pre-built binaries (GitHub release tarballs, vendor RPM repos) over building from source. The homelab is arm64, so pick `arm64`/`aarch64` builds. iximiuzlab is typically amd64.

| # | Topic | Environment | Time |
|---|---|---|---|
| 42 | seccomp: audit profile and container-level override | ✅ Any cluster (root on a node) | 12 min |
| 43 | AppArmor: complain vs enforce, RuntimeDefault, Unconfined | ⚠️ Ubuntu node with AppArmor enabled | 15 min |
| 44 | Falco: change a rule, investigate, remediate | 🔧 Falco on one worker | 15 min |
| 45 | Trivy: local image tarball, CVE search, CycloneDX | 🔧 Trivy, podman, root on a worker | 15 min |
| 46 | SBOMs with the `bom` tool | 🔧 `bom`, `jq` | 8 min |
| 47 | Cilium IPsec encryption and agent commands | 🔧 Cluster running Cilium | 15 min |
| 48 | Image digests and imagePullSecrets | ✅ Any cluster | 10 min |
| 49 | Wiring ConfigMaps and Secrets into pods | ✅ Any cluster | 10 min |
| 50 | Image hardening and shared PID namespaces | 🔧 podman or docker | 15 min |
| 51 | Distroless multi-stage build for a Go service | 🔧 podman or docker | 12 min |
| 52 | gVisor from the apt repository | ⚠️ Ubuntu | 12 min |
| 53 | Host hardening: find and remove a rogue listener, SSH, permissions | ⚠️ Ubuntu | 12 min |
| 54 | Verify binaries and Kubernetes image signatures | ✅ Any cluster (needs `cosign`, `jq`) | 12 min |
| 55 | ImagePolicyWebhook with a real backend written in Go | ✅ Any kubeadm cluster (needs Go) | 20 min |

---

## 42. seccomp: audit profile and container-level override

**Environment:** ✅ Any cluster · needs root on `k8s-w1` and `auditd` tools for the syscall name lookup (`dnf install audit` / `apt install auditd`) · **Time:** 12 min

**Setup (on `k8s-w1`)**
```bash
mkdir -p /var/lib/kubelet/seccomp
cat > /var/lib/kubelet/seccomp/seccomp-audit.json <<'EOF'
{ "defaultAction": "SCMP_ACT_LOG" }
EOF
sysctl kernel.seccomp.actions_logged        # must include "log"
kubectl create ns seccomp
```

**Task**
1. Run pod `audited` in namespace `seccomp` on `k8s-w1` with the **pod-level** `Localhost` profile `seccomp-audit.json`. Its command: `sh -c 'while true; do cat /etc/hostname > /dev/null; sleep 3; done'`.
2. Find the logged syscall events on the node, list the five most frequent syscall **numbers**, and translate them to names.
3. Run pod `overridden` on the same node with the same pod-level profile, but a **container-level** `Unconfined` override, and command `tail -f /dev/null`. Show that it produces **no** events.

**Validate**
```bash
kubectl -n seccomp exec audited -- grep Seccomp /proc/1/status        # Seccomp: 2
kubectl -n seccomp exec overridden -- grep Seccomp /proc/1/status     # Seccomp: 0
# on k8s-w1 (auditd running):
grep type=SECCOMP /var/log/audit/audit.log | grep -c 'comm="cat"'    # greater than 0
grep type=SECCOMP /var/log/audit/audit.log | grep -c 'comm="tail"'   # 0
```
Without auditd the events are in the kernel log: `journalctl -k | grep -i seccomp` or `dmesg | grep 'type=1326'`.

<details>
<summary>Show solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: audited
  namespace: seccomp
spec:
  nodeName: k8s-w1
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: seccomp-audit.json
  containers:
  - name: c
    image: busybox:1.36
    command: ["sh", "-c", "while true; do cat /etc/hostname > /dev/null; sleep 3; done"]
---
apiVersion: v1
kind: Pod
metadata:
  name: overridden
  namespace: seccomp
spec:
  nodeName: k8s-w1
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: seccomp-audit.json
  containers:
  - name: c
    image: busybox:1.36
    command: ["tail", "-f", "/dev/null"]
    securityContext:
      seccompProfile:
        type: Unconfined
```

**Step 2: find and translate**
```bash
grep -h 'type=SECCOMP' /var/log/audit/audit.log | grep -o 'syscall=[0-9]*' | sort | uniq -c | sort -rn | head -5
ausyscall 63          # replace 63 with a number from your output (numbers differ between x86_64 and arm64)
ausyscall --dump | head
```
The same lines contain `comm="..."`, the process that made the call, which is how you tie an event to a container's process.

**Why**
- `SCMP_ACT_LOG` allows every syscall **and** records it in the kernel audit log. It is the standard way to build a profile for an unknown workload: run it under the audit profile, collect the syscalls it really uses, then write an allow-list profile (`defaultAction: SCMP_ACT_ERRNO` plus those names).
- A **container-level** `securityContext.seccompProfile` overrides the pod-level one. That is also how a single sidecar can be exempted (or locked down harder) than the rest of the pod.
- `Seccomp: 2` means a filter is installed (a logging-only filter counts), `0` means none.
- Syscall numbers are architecture specific. Translate them on the same architecture they were logged on.
- `Localhost` profiles are resolved relative to `/var/lib/kubelet/seccomp/` on **the node the pod runs on**. If the file is missing the container fails to start (`CreateContainerError`).

</details>

---

## 43. AppArmor: complain vs enforce, RuntimeDefault, Unconfined

**Environment:** ⚠️ **Ubuntu node with AppArmor enabled.** Check on the worker you will use:
```bash
cat /sys/module/apparmor/parameters/enabled       # must print Y
systemctl status apparmor --no-pager | head -5    # active
aa-status | head -5
apt-get install -y apparmor-utils                 # provides aa-complain and aa-enforce
```
If `enabled` prints `N`, the kernel was booted without AppArmor and `update-grub` will not help on a cloud VM whose boot parameters are injected by the hypervisor. Use an iximiuzlab Ubuntu node instead (or fix the boot parameters at the provisioning layer). RHEL nodes use SELinux, so this exercise cannot run there. · **Time:** 15 min

**Setup (on the Ubuntu worker `<ubuntu-worker>`)**
```bash
cat > /etc/apparmor.d/k8s-deny-write <<'EOF'
#include <tunables/global>

profile k8s-deny-write flags=(attach_disconnected) {
  #include <abstractions/base>
  file,
  deny /** w,
}
EOF
apparmor_parser -q /etc/apparmor.d/k8s-deny-write
```

**Task**
1. Put the profile in **complain** mode. Run pod `aa-complain` (busybox, `sleep 3600`, pinned to the node) confined by it. Show that writes **succeed** but are **logged** as `ALLOWED`.
2. Switch the profile to **enforce** mode without touching the pod. Show that writes are now blocked and logged as `DENIED`.
3. Run pod `aa-default` with the runtime's default profile and pod `aa-open` with no confinement. Report what `/proc/1/attr/current` says for each.
4. Run a pod that references a profile that is **not loaded** (`does-not-exist`) and report what happens.

**Validate**
```bash
aa-status | grep -B1 -A3 k8s-deny-write                                  # listed under complain, then under enforce
kubectl exec aa-complain -- touch /tmp/t1 && echo "write ok"            # step 1: succeeds
journalctl -k | grep 'apparmor="ALLOWED"' | grep k8s-deny-write | tail -2   # (or grep apparmor /var/log/syslog)
kubectl exec aa-complain -- touch /tmp/t2                               # step 2: Permission denied
journalctl -k | grep 'apparmor="DENIED"' | grep k8s-deny-write | tail -2
kubectl exec aa-default -- cat /proc/1/attr/current                     # cri-containerd.apparmor.d (enforce)
kubectl exec aa-open    -- cat /proc/1/attr/current                     # unconfined
```

<details>
<summary>Show solution</summary>

**Step 1: complain mode**
```bash
aa-complain /etc/apparmor.d/k8s-deny-write
aa-status | grep -A3 'profiles are in complain mode'
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: aa-complain
spec:
  nodeName: <ubuntu-worker>
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
    securityContext:
      appArmorProfile:
        type: Localhost
        localhostProfile: k8s-deny-write
```
**Step 2: enforce mode**
```bash
aa-enforce /etc/apparmor.d/k8s-deny-write
kubectl exec aa-complain -- touch /tmp/t2
```
**Step 3: other profile types**
```yaml
# aa-default
securityContext:
  appArmorProfile:
    type: RuntimeDefault
# aa-open
securityContext:
  appArmorProfile:
    type: Unconfined
```
**Step 4: profile not loaded.** Use `localhostProfile: does-not-exist`. The container does not start and `kubectl describe pod` shows an error that the AppArmor profile cannot be enforced because it is not loaded.

The legacy form of the same thing is the annotation `container.apparmor.security.beta.kubernetes.io/<container>: localhost/<profile>`. The `securityContext.appArmorProfile` field is the current form on Kubernetes 1.30 and later.

**Why**
- **Complain** mode logs what a profile *would* block without blocking it. It is how you develop a profile safely: run the workload, read the log, adjust. **Enforce** mode blocks. Switching modes reloads the profile in the kernel, so already running containers are affected immediately.
- The pod only **names** the profile. It must already be loaded **on the node the pod lands on**, so pin the pod with `nodeName` or load the profile everywhere (for example with a DaemonSet).
- `RuntimeDefault` uses the container runtime's built-in profile (`cri-containerd.apparmor.d` with containerd), `Unconfined` disables AppArmor for the container.
- The value of `localhostProfile` is the name after the `profile` keyword in the file, which can differ from the file name.
- Profiles loaded with `apparmor_parser` are gone after a reboot unless they sit in `/etc/apparmor.d/` and the `apparmor` service loads them at boot.

</details>

---

## 44. Falco: change a rule, investigate, remediate

**Environment:** 🔧 Needs Falco installed on **one worker** (`k8s-w1`) as a systemd service, which is how the exam runs it. On RHEL 10 use the modern eBPF driver, which needs no kernel headers:
```bash
rpm --import https://falco.org/repo/falcosecurity-packages.asc
curl -s -o /etc/yum.repos.d/falcosecurity.repo https://falco.org/repo/falcosecurity-rpm.repo
dnf install -y falco
systemctl list-unit-files | grep falco          # pick the modern eBPF unit, usually falco-modern-bpf
systemctl enable --now falco-modern-bpf
```
On Ubuntu, add the falcosecurity apt repository from falco.org and `apt install falco`. Needs `jq`. · **Time:** 15 min

**Setup**
```bash
kubectl create ns falco-lab
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata: {name: noisy, namespace: falco-lab}
spec:
  replicas: 1
  selector: {matchLabels: {app: noisy}}
  template:
    metadata: {labels: {app: noisy}}
    spec:
      nodeName: k8s-w1
      containers:
      - name: c
        image: busybox:1.36
        command: ["sh", "-c", "while true; do echo x >> /etc/evil; sleep 5; done"]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: quiet, namespace: falco-lab}
spec:
  replicas: 1
  selector: {matchLabels: {app: quiet}}
  template:
    metadata: {labels: {app: quiet}}
    spec:
      nodeName: k8s-w1
      containers:
      - name: c
        image: busybox:1.36
        command: ["sleep", "3600"]
EOF
```

**Task**
1. Find **which file** defines the rule `Write below etc`.
2. Change that rule so its output is exactly `%evt.time,%user.name,%container.id` and its priority is `CRITICAL`. Validate the rules and restart Falco.
3. Switch Falco to JSON output and also write alerts to `/var/log/falco-alerts.log`.
4. From the alerts, find the container ID of the offender, map it to a **pod** in `falco-lab`, and stop it by scaling its Deployment to zero. Show that the alerts stop.

**Validate**
```bash
falco --validate /etc/falco/falco_rules.yaml                          # (or the file you edited) reports OK
jq -r '.output' /var/log/falco-alerts.log | tail -3                   # lines like  12:00:05.12345: Critical 12:00:05.12345,root,3f2a9c1b7d4e
kubectl -n falco-lab get deploy                                       # noisy 0/0, quiet 1/1
sleep 15; wc -l /var/log/falco-alerts.log; sleep 15; wc -l /var/log/falco-alerts.log   # the line count no longer grows
```

<details>
<summary>Show solution</summary>

**Step 1: find the rule**
```bash
grep -l 'Write below etc' /etc/falco/falco*.yaml /etc/falco/rules.d/* 2>/dev/null
```
**Step 2: edit it** (in the exam you edit the file you found, in place):
```yaml
- rule: Write below etc
  desc: an attempt to write to any file below /etc
  condition: write_etc_common
  output: "%evt.time,%user.name,%container.id"
  priority: CRITICAL
  tags: [filesystem, mitre_persistence]
```
```bash
falco --validate /etc/falco/falco_rules.yaml
```
In real life, leave the shipped file alone and change the rule from `/etc/falco/falco_rules.local.yaml`, which is loaded afterwards, using an override:
```yaml
- rule: Write below etc
  override:
    output: replace
    priority: replace
  output: "%evt.time,%user.name,%container.id"
  priority: CRITICAL
```
If your Falco version ships no rule with that name, define your own in `falco_rules.local.yaml`: `condition: open_write and container and fd.name startswith /etc/`.

**Step 3: outputs.** In `/etc/falco/falco.yaml`:
```yaml
json_output: true
file_output:
  enabled: true
  keep_alive: false
  filename: /var/log/falco-alerts.log
```
```bash
systemctl restart falco-modern-bpf
journalctl -u falco-modern-bpf --no-pager | tail -5        # also visible in the journal (/var/log/syslog on Ubuntu)
```

**Step 4: from alert to pod**
```bash
CID=$(jq -r '.output' /var/log/falco-alerts.log | tail -1 | awk -F, '{print $NF}')
echo $CID
crictl ps | grep $CID
kubectl get pods -n falco-lab -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].containerID}{"\n"}{end}' | grep $CID
kubectl -n falco-lab scale deploy noisy --replicas=0
```

**Why**
- Falco's `%container.id` is the **short** (12 character) ID. A pod's `containerStatuses[].containerID` is `containerd://<64 hex characters>`, so match on the prefix.
- A Falco rule is `condition` (what to match), `output` (what to print, with `%field` placeholders) and `priority`. Reusable pieces are **macros** (`write_etc_common`) and **lists**. Rule files are loaded in order, so later files (`falco_rules.local.yaml`, `rules.d/`) can override earlier ones.
- Always `--validate` before restarting. A broken rules file stops Falco from starting.
- Scaling to zero is the quick containment; the investigation (which image, who deployed it, how it got in) happens afterwards.
- Optional, on a different cluster so two Falco instances don't alert on the same node: install through Helm with `helm install falco falcosecurity/falco -n falco --create-namespace --set driver.kind=modern_ebpf --set tty=true`, then read alerts with `kubectl logs -n falco -l app.kubernetes.io/name=falco`.

</details>

---

## 45. Trivy: local image tarball, CVE search, CycloneDX

**Environment:** 🔧 Needs Trivy (pre-built tarball from the aquasecurity/trivy releases; needs internet for the vulnerability database), `podman`, `jq`, and root on a worker with containerd · **Time:** 15 min

**Setup (workstation)**
```bash
podman pull docker.io/library/alpine:3.12
podman tag alpine:3.12 localhost/app:0.1-5
podman save -o app.tar localhost/app:0.1-5
scp app.tar root@k8s-w1:/root/
```

**Task**
1. On `k8s-w1`, import the tarball so that **Kubernetes can use it**, and show it with `crictl images`. First try the import without the right containerd namespace and explain what you see.
2. Create pod `app` on that node from `localhost/app:0.1-5` that never tries to pull the image.
3. Scan the tarball with Trivy and list only `CRITICAL` findings. Search the output for one specific CVE ID of your choice from the report.
4. Produce a CycloneDX SBOM of the image restricted to vulnerability scanning, and count its components.
5. Optional: scan the cluster's workloads with `trivy k8s`.

**Validate**
```bash
ctr -n k8s.io images ls | grep app:0.1-5                      # present in the k8s.io namespace
crictl images | grep 'localhost/app'                          # visible to the kubelet
kubectl get pod app -o jsonpath='{.status.phase}'             # Running
trivy image --input app.tar --severity CRITICAL --exit-code 10 >/dev/null; echo "exit=$?"   # 10 = critical findings exist
jq '.components | length' app-sbom.cdx.json                   # a number greater than 0
```

<details>
<summary>Show solution</summary>

**Step 1: import into the right namespace**
```bash
ctr images import /root/app.tar               # goes to namespace "default"
crictl images | grep app                      # NOT listed: the kubelet only looks in the k8s.io namespace
ctr images rm localhost/app:0.1-5             # optional clean-up of the wrong import
ctr -n k8s.io images import /root/app.tar
crictl images | grep app
```
**Step 2**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  nodeName: k8s-w1
  containers:
  - name: c
    image: localhost/app:0.1-5
    imagePullPolicy: Never
    command: ["sleep", "3600"]
```
**Steps 3-4**
```bash
trivy image --input app.tar --severity CRITICAL
trivy image --input app.tar | grep -E 'CVE-2021-28831'                         # choose an ID from your own results
trivy image --input app.tar --scanners vuln --format cyclonedx --output app-sbom.cdx.json
jq '.components | length' app-sbom.cdx.json
```
**Step 5**
```bash
trivy k8s --report summary cluster
trivy k8s --report all deployment/<name> -n <namespace>
```
(Recent Trivy versions are moving cluster scanning to the Trivy Operator. If `trivy k8s` is missing in your version, skip this step.)

**Why**
- containerd keeps images in **namespaces**. Kubernetes uses `k8s.io`; plain `ctr` commands use `default`, so an image imported there is invisible to the kubelet. Always pass `-n k8s.io`.
- `imagePullPolicy: Never` makes the kubelet use only what is already on the node. With a non-existent registry (`localhost/...`) an automatic pull would fail.
- Scanning a **tarball** (`--input`) works without a registry, so it fits air-gapped pipelines.
- The `--scanners` flag replaced the old `--security-checks` flag, which is rejected by current Trivy versions. Choose the scanners you need: `vuln`, `misconfig`, `secret`, `license`.
- Useful filters: `--severity HIGH,CRITICAL`, `--ignore-unfixed` (hide CVEs with no available fix), `--exit-code 10` (distinguish "findings" from a scan error), `--format json`.

</details>

---

## 46. SBOMs with the `bom` tool

**Environment:** 🔧 Needs the kubernetes-sigs `bom` binary and `jq`. Flags can differ between versions; `bom generate --help` is authoritative. · **Time:** 8 min

**Setup**
```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -L -o bom https://github.com/kubernetes-sigs/bom/releases/latest/download/bom-${ARCH}-linux
chmod +x bom && sudo mv bom /usr/local/bin/
bom version
```

**Task**
1. Generate an SPDX SBOM in JSON for the image `registry.k8s.io/pause:3.9` and save it as `pause.spdx.json`.
2. Print the document's outline.
3. Count the packages in the SBOM and list their names.
4. Generate a second SBOM for `registry.k8s.io/kube-apiserver:v1.33.1` and find the entries that mention a Go module of your choice (for example `golang.org/x/net`).

**Validate**
```bash
jq '.packages | length' pause.spdx.json                       # a number greater than 0
jq -r '.packages[].name' pause.spdx.json | sort | head
bom document outline pause.spdx.json | head -20
grep -c 'golang.org/x/net' apiserver.spdx.json                # greater than 0
```

<details>
<summary>Show solution</summary>

```bash
bom generate --image registry.k8s.io/pause:3.9 --format json --output pause.spdx.json
bom document outline pause.spdx.json
jq '.packages | length' pause.spdx.json
jq -r '.packages[].name' pause.spdx.json | sort

bom generate --image registry.k8s.io/kube-apiserver:v1.33.1 --format json --output apiserver.spdx.json
jq -r '.packages[] | select(.name | test("golang.org/x/net")) | "\(.name) \(.versionInfo)"' apiserver.spdx.json
```

**Why**
- An SBOM (software bill of materials) lists every component inside an artifact, with versions. SPDX and CycloneDX are the two common formats. Kubernetes itself publishes SPDX SBOMs for its releases, produced with `bom`.
- With an SBOM you can answer "are we affected by CVE-X?" later **without** rescanning the image: search the inventory for the vulnerable package and version.
- An SBOM says what is inside. A vulnerability scanner (Trivy) says what is wrong with it. They complement each other.
- Pair an SBOM with a signature (cosign) so consumers can trust that the inventory belongs to the image.

</details>

---

## 47. Cilium IPsec encryption and agent commands

**Environment:** 🔧 Needs a cluster whose CNI is **Cilium**, the `cilium` CLI, and nodes without encryption enabled. Replacing the CNI on a live homelab is disruptive, so use iximiuzlab or a fresh kubeadm cluster. · **Time:** 15 min

**Setup**
```bash
cilium status --wait
kubectl run p1 --image=busybox:1.36 --overrides='{"spec":{"nodeName":"<worker-1>"}}' -- sleep 3600
kubectl run p2 --image=busybox:1.36 --overrides='{"spec":{"nodeName":"<worker-2>"}}' -- sleep 3600
kubectl get pods -o wide                 # note p2's IP
```

**Task**
1. Identify the Cilium components in the cluster: the **agent** (per-node), the **operator**, the **CNI configuration** on a node, and the in-agent CLI.
2. Create the IPsec key Secret `cilium-ipsec-keys` in `kube-system` (AES-GCM 128, key ID 3), then enable IPsec encryption.
3. Prove that encryption is active and that pod-to-pod traffic still works.
4. Show the encrypted traffic on the wire.

**Validate**
```bash
cilium status | grep -i encryption                                                  # Encryption: IPsec ...
kubectl -n kube-system exec ds/cilium -- cilium-dbg encrypt status                   # Encryption: IPsec, keys in use
kubectl exec p1 -- ping -c3 <p2-ip>                                                   # still works
ip xfrm state | head                                                                  # on a node: ESP security associations
tcpdump -ni any esp -c 5                                                              # on a node while the ping runs: ESP packets
```

<details>
<summary>Show solution</summary>

**Step 1: components**
```bash
kubectl -n kube-system get ds cilium                      # agent, one pod per node
kubectl -n kube-system get deploy cilium-operator         # operator (cluster-wide tasks: IPAM, garbage collection)
ls /etc/cni/net.d/                                        # on a node: 05-cilium.conflist (the CNI plugin config)
kubectl -n kube-system exec ds/cilium -- cilium-dbg status
kubectl -n kube-system exec ds/cilium -- cilium-dbg endpoint list
```
(In older versions the in-agent command is `cilium`, not `cilium-dbg`.)

**Step 2: key and enable**
```bash
PSK=$(dd if=/dev/urandom count=20 bs=1 2>/dev/null | xxd -p -c 64)
kubectl create -n kube-system secret generic cilium-ipsec-keys --from-literal=keys="3 rfc4106(gcm(aes)) $PSK 128"
cilium upgrade --set encryption.enabled=true --set encryption.type=ipsec
kubectl -n kube-system rollout restart ds/cilium
cilium status --wait
```
**Steps 3-4:** run the validation commands.

**Why**
- The key line format is `<key-id> <algorithm> <key in hex> <ICV length>`. For `rfc4106(gcm(aes))` with a 128-bit key, the hex string is 20 bytes: 16 bytes of key plus a 4-byte salt. That is why exactly 20 random bytes are read.
- IPsec encrypts node-to-node traffic with ESP. Check `ip xfrm state` for the kernel's security associations.
- **WireGuard vs IPsec:** WireGuard generates and distributes keys per node by itself (simpler, needs the `wireguard` kernel module). IPsec needs a shared key Secret you must rotate yourself (raise the key ID and update the Secret), but works on older kernels.
- Both give **transparent** encryption: applications change nothing and pod traffic between nodes is no longer readable by anyone sniffing the node network.
- Agent restarts are needed because the agent reads the encryption configuration at startup.

</details>

---

## 48. Image digests and imagePullSecrets

**Environment:** ✅ Any cluster · **Time:** 10 min

**Task**
1. Run pod `tagged` from `nginx:1.27`. Read the **digest** of the image it actually runs from the pod status.
2. Run pod `pinned` from the same image **by digest**.
3. Change pod `tagged` to use the digest by patching the live pod (no delete) and show the container restarted.
4. Create a docker-registry Secret `regcred` for the fake registry `registry.example.com` (user `robot`, password `s3cr3t`). Decode it and confirm what is stored.
5. Make **every new pod** in namespace `pull` use the Secret by attaching it to the default ServiceAccount, and prove it with a new pod.

**Validate**
```bash
kubectl get pod tagged -o jsonpath='{.status.containerStatuses[0].imageID}{"\n"}'       # ...nginx@sha256:<digest>
kubectl get pod pinned -o jsonpath='{.spec.containers[0].image}{"\n"}'                  # nginx@sha256:<digest>
kubectl get pod tagged -o jsonpath='{.status.containerStatuses[0].restartCount}{" "}{.spec.containers[0].image}{"\n"}'   # 1 nginx@sha256:...
kubectl -n pull get secret regcred -o jsonpath='{.type}{"\n"}'                          # kubernetes.io/dockerconfigjson
kubectl -n pull get pod probe -o jsonpath='{.spec.imagePullSecrets}{"\n"}'              # [{"name":"regcred"}]
```

<details>
<summary>Show solution</summary>

```bash
kubectl run tagged --image=nginx:1.27
kubectl wait --for=condition=Ready pod/tagged --timeout=90s
DIGEST=$(kubectl get pod tagged -o jsonpath='{.status.containerStatuses[0].imageID}' | sed 's/.*@//')
echo $DIGEST

kubectl run pinned --image=nginx@$DIGEST

kubectl patch pod tagged --type=json \
  -p="[{\"op\":\"replace\",\"path\":\"/spec/containers/0/image\",\"value\":\"nginx@$DIGEST\"}]"
kubectl get pod tagged -w                                              # the container restarts with the new image reference

kubectl create ns pull
kubectl -n pull create secret docker-registry regcred \
  --docker-server=registry.example.com --docker-username=robot --docker-password='s3cr3t'
kubectl -n pull get secret regcred -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq .

kubectl -n pull patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'
kubectl -n pull run probe --image=busybox:1.36 --command -- sleep 3600
kubectl -n pull get pod probe -o jsonpath='{.spec.imagePullSecrets}'
```
Or reference it in a single pod: `spec.imagePullSecrets: [{name: regcred}]`.

**Why**
- A tag is a **movable label**; a digest identifies **exact content**. Running by digest means the image can't change underneath you, even if someone re-pushes the tag, and it is the form you verify signatures against.
- A pod's `image` field is one of the few mutable pod fields, which is why a live patch works (the kubelet restarts the container). Most other fields need a new pod.
- A `docker-registry` Secret (type `kubernetes.io/dockerconfigjson`) stores registry credentials as base64 JSON. Anyone who can read the Secret can recover the password (see the decode), so limit RBAC on it.
- Attaching the Secret to a **ServiceAccount** is the way to apply it to all pods that use that account without editing each manifest. The admission controller copies it into each new pod. Existing pods are not changed.

</details>

---

## 49. Wiring ConfigMaps and Secrets into pods

**Environment:** ✅ Any cluster · **Time:** 10 min

**Setup**
```bash
kubectl create ns wiring
kubectl -n wiring create configmap app-cm --from-literal=key1=value1 --from-literal=key2=value2
kubectl -n wiring create secret generic app-secret --from-literal=username=admin --from-literal=password=s3cr3t
```

**Task:** Create pod `wiring` in namespace `wiring` (busybox, `sleep 3600`) with **all** of these, using the right mechanism for each:
1. Every key of `app-secret` as an environment variable of the same name.
2. Every key of `app-cm` as an environment variable with the prefix `CM_`.
3. Variable `DATABASE_USER` from the key `username` of `app-secret`.
4. Variable `SINGLE_KEY` from the key `key1` of `app-cm`.
5. Variable `OPTIONAL_VAR` from a ConfigMap that does **not** exist, without making the pod fail.
6. The Secret mounted as files at `/etc/secret-volume` and the ConfigMap as files at `/etc/cm-volume`, both read-only.

Then: (a) show that editing the ConfigMap updates the mounted **file** but not the **environment variable** of the running pod; (b) show what a pod does when a **required** key does not exist.

**Validate**
```bash
kubectl -n wiring exec wiring -- env | grep -E '^(username|password|CM_key1|CM_key2|DATABASE_USER|SINGLE_KEY|OPTIONAL_VAR)='
# username=admin  password=s3cr3t  CM_key1=value1  CM_key2=value2  DATABASE_USER=admin  SINGLE_KEY=value1   (no OPTIONAL_VAR line)
kubectl -n wiring exec wiring -- cat /etc/secret-volume/password /etc/cm-volume/key2
kubectl -n wiring patch configmap app-cm -p '{"data":{"key2":"changed"}}'
sleep 75
kubectl -n wiring exec wiring -- sh -c 'cat /etc/cm-volume/key2; echo; env | grep CM_key2'   # file: changed   env: CM_key2=value2 (unchanged)
```

<details>
<summary>Show solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wiring
  namespace: wiring
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
    envFrom:
    - secretRef:
        name: app-secret
    - prefix: CM_
      configMapRef:
        name: app-cm
    env:
    - name: DATABASE_USER
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: username
    - name: SINGLE_KEY
      valueFrom:
        configMapKeyRef:
          name: app-cm
          key: key1
    - name: OPTIONAL_VAR
      valueFrom:
        configMapKeyRef:
          name: does-not-exist
          key: anything
          optional: true
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secret-volume
      readOnly: true
    - name: cm-vol
      mountPath: /etc/cm-volume
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: app-secret
  - name: cm-vol
    configMap:
      name: app-cm
```

**(b) Required key missing**
```bash
kubectl -n wiring run broken --image=busybox:1.36 --overrides='{"spec":{"containers":[{"name":"broken","image":"busybox:1.36","command":["sleep","3600"],"env":[{"name":"X","valueFrom":{"secretKeyRef":{"name":"app-secret","key":"nope"}}}]}]}}'
kubectl -n wiring get pod broken            # CreateContainerConfigError
kubectl -n wiring describe pod broken | tail -5   # couldn't find key nope in Secret wiring/app-secret
```

**Why**
- `envFrom` imports **all** keys (with an optional `prefix`); `env[].valueFrom` picks **one** key and lets you rename it. Keys that are not valid environment variable names are skipped.
- A missing **required** ConfigMap, Secret or key leaves the pod in `CreateContainerConfigError`. `optional: true` turns that into "variable simply absent".
- Environment variables are fixed when the container starts, so config changes need a pod restart. **Volume** contents are refreshed by the kubelet (typically within a minute or so), **except** when mounted with `subPath`, which never updates.
- For secrets, files are preferable to environment variables (see the earlier discussion of leakage through `describe`, crash dumps and child processes).

</details>

---

## 50. Image hardening and shared PID namespaces

**Environment:** 🔧 Needs `podman` (or `docker`; replace the command name) · **Time:** 15 min

**Setup:** save as `Dockerfile.bad`:
```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get -y install curl
ENV URL https://example.com/this-will-fail?secret-token=
CMD ["sh", "-c", "curl --head $URL=2e064aad-3a90-4cde-ad86-16fad1f8943e"]
```

**Task**
1. Harden `Dockerfile.bad` into `Dockerfile.good`: pinned base image, fewer layers with no leftover package lists, **no secret in the image**, no `bash` in the final image, and no root user. The token must be supplied at **run time**.
2. Build it, run it with the token, and prove each property.
3. Build an alpine image that runs as a non-root user `appuser` and show the user inside the container.
4. Run two containers so that the second **shares the PID namespace** of the first, and show both processes from the second.
5. Do the same in Kubernetes with a two-container pod, and show the difference compared with a pod that doesn't share.

**Validate**
```bash
podman build -f Dockerfile.good -t hardened:1 .
podman run --rm -e TOKEN=abc123 hardened:1                               # curl runs; the token came from the environment of this run
podman run --rm --entrypoint bash hardened:1                             # fails: executable file not found
podman run --rm --entrypoint sh hardened:1 -c id                         # not uid=0
podman history hardened:1 | grep -i -c 2e064aad                          # 0 (token is not in any layer)
podman exec app2 ps aux                                                  # both "sleep 1d" and "sleep 2d" are listed
kubectl exec shared -c app2 -- ps aux                                    # lists both containers' processes
kubectl exec separate -c app2 -- ps aux                                  # lists only its own
```

<details>
<summary>Show solution</summary>

**Steps 1-2**
```dockerfile
# Dockerfile.good
FROM ubuntu:24.04
RUN apt-get update \
 && apt-get -y install --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && rm /usr/bin/bash
ENV URL=https://example.com/this-will-fail?secret-token=
USER 65534:65534
CMD ["sh", "-c", "curl --head \"$URL$TOKEN\""]
```
```bash
podman build -f Dockerfile.good -t hardened:1 .
podman run --rm -e TOKEN=abc123 hardened:1
```
**Step 3**
```dockerfile
FROM alpine:3.20
RUN adduser -D -g '' appuser
USER appuser
CMD ["sh", "-c", "sleep 1d"]
```
```bash
podman build -t alpine-user .
podman run -d --name nonroot alpine-user
podman exec nonroot whoami                                  # appuser
```
**Step 4**
```bash
podman run -d --name app1 alpine:3.20 sleep 1d
podman run -d --name app2 --pid=container:app1 alpine:3.20 sleep 2d
podman exec app2 ps aux
```
**Step 5**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  shareProcessNamespace: true
  containers:
  - {name: app1, image: alpine:3.20, command: ["sleep", "1d"]}
  - {name: app2, image: alpine:3.20, command: ["sleep", "2d"]}
---
apiVersion: v1
kind: Pod
metadata:
  name: separate
spec:
  containers:
  - {name: app1, image: alpine:3.20, command: ["sleep", "1d"]}
  - {name: app2, image: alpine:3.20, command: ["sleep", "2d"]}
```

**Why**
- Anything written in a Dockerfile (`ENV`, `COPY`, `ARG` values) ends up in a **layer** and in the image's metadata, readable by anyone who can pull the image. Secrets belong in runtime configuration (environment, mounted Secrets).
- Pin the base image tag (ideally by digest), merge `RUN` steps so cleanup happens **in the same layer** as the install (deleting files in a later layer doesn't shrink or hide them), and skip recommended packages.
- Removing the shell makes post-exploitation harder, and a non-root `USER` limits what the process can do. Prefer a numeric user so Kubernetes can enforce `runAsNonRoot`.
- Sharing a PID namespace lets containers see and signal each other's processes and read each other's `/proc/<pid>/environ` and root filesystem views. It is useful for debugging sidecars and risky for isolation, so it is off by default in Kubernetes (`shareProcessNamespace: false`).

</details>

---

## 51. Distroless multi-stage build for a Go service

**Environment:** 🔧 Needs `podman` (or `docker`) and internet access to pull `golang` and `gcr.io/distroless` images · **Time:** 12 min

**Setup**
```bash
mkdir -p ~/distroless && cd ~/distroless
cat > main.go <<'EOF'
package main

import (
	"fmt"
	"log"
	"net/http"
	"os"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "hello from uid %d\n", os.Getuid())
	})
	log.Fatal(http.ListenAndServe(":8080", nil))
}
EOF
printf 'module example.com/server\n\ngo 1.22\n' > go.mod
```

**Task**
1. Write a **multi-stage** `Dockerfile` that compiles the program in a Go image and ships only the binary in a **distroless** image, running as the image's non-root user.
2. Build and run it, and call the service.
3. Prove the final image has **no shell**.
4. Compare the size with a naive single-stage build on the full `golang` image.

**Validate**
```bash
podman run -d --name srv -p 8080:8080 server:distroless
curl -s localhost:8080                                           # hello from uid 65532
podman exec srv sh                                               # fails: no shell in the image
podman run --rm --entrypoint sh server:distroless                # fails as well
podman images | grep -E 'server'                                 # distroless image is tens of times smaller than the single-stage one
```

<details>
<summary>Show solution</summary>

```dockerfile
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o server .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /app/server /server
USER nonroot
ENTRYPOINT ["/server"]
```
```bash
podman build -t server:distroless .

cat > Dockerfile.naive <<'EOF'
FROM golang:1.22
WORKDIR /app
COPY go.mod main.go ./
RUN go build -o server .
CMD ["./server"]
EOF
podman build -f Dockerfile.naive -t server:naive .
podman images | grep server
```
A `FROM scratch` final stage works too for a static binary. It is even smaller, but lacks CA certificates and a user database, so you add those by hand.

**Why**
- The final image contains **only** the compiled binary and the minimal runtime files: no package manager, no shell, no compilers, far fewer CVEs for a scanner to find, and almost nothing for an attacker to use after a compromise.
- `CGO_ENABLED=0` produces a static binary that doesn't need libc, which is why the `static` distroless variant works. A binary that needs libc needs `base` or `cc` variants.
- The `:nonroot` tag runs as UID 65532, so `runAsNonRoot` is satisfiable.
- Debugging a shell-less pod is done with an **ephemeral debug container** (`kubectl debug -it <pod> --image=busybox --target=<container>`), not by adding tools to the production image.
- Keep the build stage pinned too, and scan the final image with Trivy.

</details>

---

## 52. gVisor from the apt repository

**Environment:** ⚠️ **Ubuntu** with root. Docker is optional (only for the `docker run` check); the containerd part works without it. · **Time:** 12 min

**Task**
1. Install `runsc` from the official gVisor apt repository.
2. Register it as a containerd runtime named `runsc` **next to** the default `runc` runtime (do not replace the existing configuration).
3. If Docker is installed, register `runsc` as a Docker runtime and prove isolation with `docker run`.
4. Create a RuntimeClass `gvisor` and run pod `sandboxed` with it; compare with a normal pod.

**Validate**
```bash
runsc --version
grep -A3 'runtimes.runsc' /etc/containerd/config.toml                       # the runsc block exists next to runc
docker run --rm --runtime=runsc busybox uname -r                            # 4.4.0 (gVisor's emulated kernel)
docker run --rm busybox uname -r                                            # the real host kernel
kubectl exec sandboxed -- uname -r                                          # 4.4.0
kubectl exec sandboxed -- dmesg | head -3                                   # gVisor boot-style messages
```

<details>
<summary>Show solution</summary>

**Step 1: install**
```bash
apt-get update && apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" > /etc/apt/sources.list.d/gvisor.list
apt-get update && apt-get install -y runsc
runsc --version
```
**Step 2: containerd.** Append to `/etc/containerd/config.toml` (check `grep '^version' /etc/containerd/config.toml` for the format):
```toml
# version = 2
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```
```toml
# version = 3 (containerd 2.x)
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runsc]
  runtime_type = 'io.containerd.runsc.v1'
```
```bash
systemctl restart containerd
```
**Step 3: Docker (optional)**
```bash
runsc install                        # adds the runsc runtime to /etc/docker/daemon.json
systemctl restart docker
docker run --rm --runtime=runsc busybox dmesg | head
```
**Step 4: Kubernetes**
```bash
kubectl label node <ubuntu-worker> runtime=gvisor
```
```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
scheduling:
  nodeSelector:
    runtime: gvisor
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: gvisor
  containers:
  - name: c
    image: busybox:1.36
    command: ["sleep", "3600"]
```

**Why**
- The containerd config needs **both** runtimes: the default (`runc`) for ordinary pods and `runsc` for sandboxed ones. Replacing the file with only `runsc` breaks every other pod on the node.
- The RuntimeClass `handler` must equal the runtime name in the containerd config (`runsc`). `scheduling.nodeSelector` keeps pods off nodes that don't have the runtime.
- gVisor interposes a user-space kernel, so a kernel exploit from inside the container hits gVisor's implementation, not the host's. The price is some performance and incomplete syscall coverage.

</details>

---

## 53. Host hardening: rogue listener, SSH, permissions

**Environment:** ⚠️ **Ubuntu** with root. Parts 1-3 are safe on any Ubuntu VM. Part 4 needs a kubeadm node. · **Time:** 12 min

**Setup**
```bash
apt-get install -y netcat-openbsd lsof
cp -L "$(command -v nc)" /usr/local/bin/app1
(/usr/local/bin/app1 -lk 1234 >/dev/null 2>&1 &)
apt-get install -y telnet nmap tcpdump
```

**Task**
1. Something listens on port 1234. Find the process **and its binary on disk**, stop it, and delete the binary.
2. Remove `telnet`, `nmap` and `tcpdump` completely. Disable `snapd`, `cups` and `avahi-daemon` if they exist.
3. Harden SSH: no root login, no password authentication, at most 3 authentication attempts. **Test the configuration before reloading, and keep your session open until you confirm key login still works.**
4. On a kubeadm node: make `/etc/kubernetes/kubelet.conf` and `/var/lib/kubelet/config.yaml` owned by root with mode `600`.
5. List the ports a worker node should expose.

**Validate**
```bash
ss -tlnp | grep 1234                                         # no output
ls /usr/local/bin/app1                                       # No such file or directory
dpkg -l | grep -E '^ii\s+(telnet|nmap|tcpdump)\s'            # no output
sshd -T | grep -E '^(permitrootlogin|passwordauthentication|maxauthtries)'   # no / no / 3
stat -c '%a %U:%G %n' /etc/kubernetes/kubelet.conf /var/lib/kubelet/config.yaml   # 600 root:root for both
```

<details>
<summary>Show solution</summary>

**Step 1: from port to binary**
```bash
lsof -i :1234                                # shows the process name and PID
PID=$(lsof -t -i :1234 | head -1)
ls -l /proc/$PID/exe                         # -> /usr/local/bin/app1
kill $PID
rm /usr/local/bin/app1
ss -tlnp | grep 1234
```
**Step 2: packages and services**
```bash
apt-get purge -y telnet nmap tcpdump && apt-get autoremove -y
for s in snapd cups avahi-daemon; do systemctl disable --now $s 2>/dev/null; done
dpkg -l | grep -E 'telnet|nmap|tcpdump'
```
**Step 3: SSH**
```bash
cat > /etc/ssh/sshd_config.d/99-hardening.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
EOF
sshd -t && systemctl reload ssh              # the service is called "ssh" on Ubuntu
sshd -T | grep -E '^(permitrootlogin|passwordauthentication|maxauthtries)'
```
Open a **second** terminal and log in with your key before closing the first one.

**Step 4**
```bash
chown root:root /etc/kubernetes/kubelet.conf /var/lib/kubelet/config.yaml
chmod 600 /etc/kubernetes/kubelet.conf /var/lib/kubelet/config.yaml
```
**Step 5: ports on a worker**
| Port | Use |
|---|---|
| 22/tcp | SSH (restrict to a management network) |
| 10250/tcp | kubelet API (control plane only) |
| 10256/tcp | kube-proxy health check |
| 30000-32767/tcp | NodePort services (only if you use them) |

The control plane additionally has 6443 (API server), 2379-2380 (etcd), 10257 (controller manager) and 10259 (scheduler).

**Why**
- `lsof -i :PORT` names the process, and `/proc/<pid>/exe` is a symlink to the **binary that is actually running**, which shows what to delete even if the process renamed itself.
- Delete the binary after stopping the process, or the next restart brings it back.
- Every installed tool is something an intruder can use (`nmap`, `tcpdump`, `telnet`). Every running service is a listening port.
- Always `sshd -t` first: a syntax error plus a reload can lock you out. Disabling password logins is only safe once key login is proven.
- The kubelet kubeconfig and config contain credentials and security settings. World-readable is a finding in the CIS benchmark.

</details>

---

## 54. Verify binaries and Kubernetes image signatures

**Environment:** ✅ Any cluster · needs `curl`, `jq`, and `cosign` for part C · **Node:** `k8s-cp` · **Time:** 12 min

**Setup** (part A)
```bash
VERSION=$(kubectl version --client -o json | jq -r .clientVersion.gitVersion)     # e.g. v1.33.1
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
mkdir -p /opt/tools /tmp/dl && cd /tmp/dl
curl -LO https://dl.k8s.io/release/$VERSION/bin/linux/$ARCH/kubectl
cp kubectl /opt/tools/kubectl-a
cp kubectl /opt/tools/kubectl-b && echo "tampered" >> /opt/tools/kubectl-b
```

**Task**
- **A.** Two binaries, `/opt/tools/kubectl-a` and `/opt/tools/kubectl-b`, claim to be the official `kubectl`. Download the published SHA-256 checksum, decide which one is genuine, and **delete the other**.
- **B.** Download the server tarball for the node's Kubernetes version, extract it, and compare the SHA-512 hash of the node's `kubelet` and `kubeadm` binaries with the ones inside the tarball. Report whether they match.
- **C.** Verify the signature of the control plane image `registry.k8s.io/kube-apiserver:<version>` with cosign (keyless) and read the signer identity from the output.

**Validate**
```bash
ls /opt/tools                                                            # only the genuine file remains
echo "$(cat kubectl.sha256)  /opt/tools/kubectl-a" | sha256sum --check   # OK (for whichever file is genuine)
sha512sum /usr/bin/kubelet kubernetes/server/bin/kubelet                 # same hash
cosign verify ... | jq -r '.[0].optional.Issuer // .[0].critical.identity'   # identity of the release signer
```

<details>
<summary>Show solution</summary>

**A**
```bash
cd /tmp/dl
curl -LO https://dl.k8s.io/release/$VERSION/bin/linux/$ARCH/kubectl.sha256
for f in /opt/tools/kubectl-a /opt/tools/kubectl-b; do
  echo "$(cat kubectl.sha256)  $f" | sha256sum --check
done
rm /opt/tools/kubectl-b        # delete the one that reports FAILED
```
**B**
```bash
NODEVER=$(kubelet --version | awk '{print $2}')
curl -LO https://dl.k8s.io/$NODEVER/kubernetes-server-linux-$ARCH.tar.gz
curl -LO https://dl.k8s.io/$NODEVER/kubernetes-server-linux-$ARCH.tar.gz.sha512
echo "$(cat kubernetes-server-linux-$ARCH.tar.gz.sha512)  kubernetes-server-linux-$ARCH.tar.gz" | sha512sum --check
tar -xzf kubernetes-server-linux-$ARCH.tar.gz
sha512sum /usr/bin/kubelet kubernetes/server/bin/kubelet
sha512sum /usr/bin/kubeadm kubernetes/server/bin/kubeadm
```
If the hashes differ, the node's binary was modified or built or packaged differently from the release.

**C**
```bash
cosign verify registry.k8s.io/kube-apiserver:$NODEVER \
  --certificate-identity krel-trust@k8s-releng-prod.iam.gserviceaccount.com \
  --certificate-oidc-issuer https://accounts.google.com | jq .
```
Take the exact identity and issuer values for your version from the Kubernetes documentation page "Verify Signed Artifacts". A wrong value fails with an error that the expected identity didn't match, which also shows you what is expected.

**Why**
- Compare against a hash from the **official source**. A hash that came from the same place as the (possibly tampered) binary proves nothing.
- On a kubeadm cluster the API server, controller manager and scheduler are **container images**, not host binaries. Verify those through the image digest and signature, and only `kubelet`, `kubeadm` and `kubectl` live on the host.
- `.sha256` files contain only the hash, so supply the file name yourself in the `hash  filename` format (two spaces) that `sha256sum --check` expects.
- **Keyless** cosign signatures are tied to an **identity** (who signed) and an **issuer** (who vouches for that identity), recorded in a public transparency log. Verification checks both, not a long-lived key.

</details>

---

## 55. ImagePolicyWebhook with a real backend written in Go

**Environment:** ✅ Any kubeadm cluster · needs Go 1.21 or newer and `openssl` on `k8s-cp` (or build the binary elsewhere for the same architecture). This exercise is **disruptive**: with `defaultAllow: false`, no pod can be created while the backend is down. Prefer a disposable cluster. · **Node:** `k8s-cp` · **Time:** 20 min

**Setup:** back up the API server manifest (`mkdir -p /root/backup && cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/backup/`).

**Task**
1. Write a small HTTPS service in Go that answers Kubernetes `ImageReview` requests on `https://localhost:1234/image_policy`. It denies any image that has **no tag**, uses the **`latest`** tag, and allows tagged or digest-pinned images.
2. Create a self-signed certificate for `localhost`, run the service, and test it with `curl`.
3. Configure the API server's `ImagePolicyWebhook` admission plugin to call it, **failing closed** (`defaultAllow: false`).
4. Prove the policy: a tagged image is admitted; an untagged image and a `latest` image are rejected.
5. Stop the service and show what happens to a pod that would otherwise be allowed. Start it again.
6. Remove the plugin and restore the cluster.

**Validate**
```bash
kubectl run ok  --image=nginx:1.27          # pod/ok created
kubectl run bad --image=nginx               # Error ... pods "bad" is forbidden: image policy webhook backend denied one or more images: ...
kubectl run bad2 --image=nginx:latest       # Error ... forbidden
# service stopped:
kubectl run ok2 --image=nginx:1.27          # Error ... forbidden (fail closed)
# at the end:
diff /root/backup/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml   # no output
```

<details>
<summary>Show solution</summary>

**Step 1: the service**
```bash
mkdir -p /etc/kubernetes/policywebhook /opt/image-policy && cd /opt/image-policy
cat > main.go <<'EOF'
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"strings"
)

type container struct {
	Image string `json:"image"`
}

type reviewSpec struct {
	Containers []container `json:"containers"`
	Namespace  string      `json:"namespace"`
}

type reviewStatus struct {
	Allowed bool   `json:"allowed"`
	Reason  string `json:"reason,omitempty"`
}

type imageReview struct {
	APIVersion string        `json:"apiVersion"`
	Kind       string        `json:"kind"`
	Spec       *reviewSpec   `json:"spec,omitempty"`
	Status     *reviewStatus `json:"status,omitempty"`
}

// denied reports whether an image reference is unpinned: no tag, or the "latest" tag.
func denied(image string) bool {
	if strings.Contains(image, "@sha256:") {
		return false
	}
	last := image[strings.LastIndex(image, "/")+1:]
	return !strings.Contains(last, ":") || strings.HasSuffix(last, ":latest")
}

func handler(w http.ResponseWriter, r *http.Request) {
	var review imageReview
	if err := json.NewDecoder(r.Body).Decode(&review); err != nil || review.Spec == nil {
		http.Error(w, "invalid ImageReview", http.StatusBadRequest)
		return
	}
	status := &reviewStatus{Allowed: true}
	for _, c := range review.Spec.Containers {
		if denied(c.Image) {
			status.Allowed = false
			status.Reason = "image " + c.Image + " must use an explicit tag other than latest, or a digest"
			break
		}
	}
	log.Printf("namespace=%s allowed=%v reason=%q", review.Spec.Namespace, status.Allowed, status.Reason)
	review.Status = status
	review.Spec = nil
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(review)
}

func main() {
	http.HandleFunc("/image_policy", handler)
	log.Println("listening on :1234")
	log.Fatal(http.ListenAndServeTLS(":1234",
		"/etc/kubernetes/policywebhook/server.crt",
		"/etc/kubernetes/policywebhook/server.key", nil))
}
EOF
go mod init imagepolicy && go build -o image-policy-webhook .
```
**Step 2: certificate, run, test**
```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /etc/kubernetes/policywebhook/server.key -out /etc/kubernetes/policywebhook/server.crt \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
nohup /opt/image-policy/image-policy-webhook > /var/log/image-policy.log 2>&1 &
curl -s --cacert /etc/kubernetes/policywebhook/server.crt https://localhost:1234/image_policy \
  -d '{"apiVersion":"imagepolicy.k8s.io/v1alpha1","kind":"ImageReview","spec":{"containers":[{"image":"nginx"}]}}'
# {"apiVersion":"imagepolicy.k8s.io/v1alpha1","kind":"ImageReview","status":{"allowed":false,"reason":"image nginx must use ..."}}
```
**Step 3: API server configuration**
```bash
cat > /etc/kubernetes/policywebhook/admission_config.json <<'EOF'
{
  "apiVersion": "apiserver.config.k8s.io/v1",
  "kind": "AdmissionConfiguration",
  "plugins": [
    {
      "name": "ImagePolicyWebhook",
      "configuration": {
        "imagePolicy": {
          "kubeConfigFile": "/etc/kubernetes/policywebhook/kubeconf",
          "allowTTL": 100,
          "denyTTL": 50,
          "retryBackoff": 500,
          "defaultAllow": false
        }
      }
    }
  ]
}
EOF
cat > /etc/kubernetes/policywebhook/kubeconf <<'EOF'
apiVersion: v1
kind: Config
clusters:
- name: image-policy
  cluster:
    certificate-authority: /etc/kubernetes/policywebhook/server.crt
    server: https://localhost:1234/image_policy
contexts:
- name: webhook
  context:
    cluster: image-policy
    user: api-server
current-context: webhook
users:
- name: api-server
  user: {}
EOF
```
API server manifest:
```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/policywebhook/admission_config.json
    # ...
    volumeMounts:
    - name: policywebhook
      mountPath: /etc/kubernetes/policywebhook
      readOnly: true
  volumes:
  - name: policywebhook
    hostPath:
      path: /etc/kubernetes/policywebhook
      type: DirectoryOrCreate
```
The API server pod runs with `hostNetwork: true`, so `localhost:1234` reaches the service running on the node.

**Steps 4-5:** run the validation commands. To stop and start the service: `pkill image-policy-webhook`, then run the `nohup` line again.

**Step 6: cleanup**
```bash
pkill image-policy-webhook
cp /root/backup/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
kubectl delete pod ok --ignore-not-found
rm -rf /etc/kubernetes/policywebhook /opt/image-policy
```

**Why**
- The plugin sends the API server's pod spec (the images) as an `ImageReview`, and the backend answers `allowed: true` or `false` with a reason. The backend owns the policy; the cluster only enforces its answer.
- **`defaultAllow`** decides what happens when the backend can't answer. `false` = fail closed: safe, but an outage blocks all pod creation (the exercise shows it). `true` = fail open: available, but anyone who can break the backend bypasses the policy.
- **TTL caching**: `allowTTL` and `denyTTL` cache answers for that many seconds. While testing, use a new image or pod name each time, or you will see cached results.
- The API server reads the admission configuration only at **startup**. The `kubeConfigFile` path is the path **inside the API server container**, hence the volume mount.
- The backend must be highly available and its certificate trusted by the API server. Run it as a Deployment or service in real setups, not with `nohup`.
- Admission-time checks complement, not replace, scanning and signing in the build pipeline.

</details>
