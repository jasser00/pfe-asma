# Documentation — Kubernetes cluster with Vagrant + VirtualBox (kubeadm)

This document explains how this workspace provisions a Kubernetes cluster on a Linux host using **Vagrant** and **VirtualBox**, and what each file/script is responsible for.

> Scope: This is an original, high-level documentation of the provisioning flow and the intent of each section. For exact implementation details, refer to the files themselves.

---

## 1. What you get

- **1 control-plane VM**: `controlplane`
- **N worker VMs**: `node01..node0N` (default: 2)
- Container runtime: **CRI-O**
- Kubernetes installed via apt packages: **kubelet, kubeadm, kubectl**
- CNI plugin: **Calico**
- Optional: **Kubernetes Dashboard** + token generation

All cluster artifacts needed by the host (kubeconfig, join command, dashboard token) are written into the shared folder:

- `/vagrant/configs/` inside VMs
- `./configs/` on the host (same directory via Vagrant shared folder)

---

## 2. Prerequisites (host machine)

On Linux (bash):

- VirtualBox installed
- Vagrant installed
- Enough resources (typical): 8GB+ RAM recommended

> Notes:
> - The VM box used is Ubuntu (`bento/ubuntu-24.04` by default).
> - You may need to allow VirtualBox host-only networks for your IP range (see `README.md`).

---

## 3. Quick start (host machine)

From the repository root:

1) Bring up the cluster:

- `vagrant up`

2) Configure kubectl on the host using the generated kubeconfig:

- `cd configs`
- `export KUBECONFIG=$(pwd)/config`

3) Validate cluster nodes:

- `kubectl get nodes -o wide`

4) (Optional) Access dashboard:

- `kubectl proxy`
- Open the URL printed by the dashboard script (token stored in `configs/token`).

---

## 4. Workspace overview

### Core files

- `settings.yaml` — cluster configuration, versions, node counts/sizing
- `Vagrantfile` — defines VMs, networking, and provisioning order

### Provisioning scripts

- `scripts/common.sh` — shared baseline for all nodes
- `scripts/master.sh` — control plane setup (`kubeadm init`, CNI, metrics)
- `scripts/node.sh` — worker join + node labeling
- `scripts/dashboard.sh` — optional dashboard installation and token extraction

---

## 5. Configuration: `settings.yaml`

`settings.yaml` is the main configuration input.

### 5.1 Network configuration

- `network.control_ip`: IP used by the control-plane VM on the private network.
- `network.dns_servers`: DNS addresses injected into systemd-resolved inside each VM.
- `network.pod_cidr`: cluster pod network CIDR (must match the CNI requirements).
- `network.service_cidr`: service CIDR used by Kubernetes.

### 5.2 Nodes sizing and count

- `nodes.control.cpu` / `nodes.control.memory`: VirtualBox resources for `controlplane`.
- `nodes.workers.count`: number of workers.
- `nodes.workers.cpu` / `nodes.workers.memory`: resources per worker.

### 5.3 Software versions

- `software.kubernetes`: apt package version pattern (example: `1.31.0-*`).
- `software.calico`: Calico manifest version.
- `software.dashboard`: dashboard version; empty or commented to disable.

---

## 6. VM creation + provisioning: `Vagrantfile`

### 6.1 How IPs are computed

The `Vagrantfile` extracts the first three octets of `network.control_ip` (e.g., `10.0.0.`) and the last octet (e.g., `10`).

- Control plane uses exactly `control_ip`.
- Workers use `control_ip + i` for `i=1..N`.

### 6.2 /etc/hosts entries

A first inline provisioning step appends hostnames to `/etc/hosts` inside each VM so nodes can resolve:

- `controlplane`
- `node01..node0N`

### 6.3 VM definitions

- `controlplane`:
  - Hostname: `controlplane`
  - Private network IP: `settings.network.control_ip`
  - Runs:
    1) `scripts/common.sh`
    2) `scripts/master.sh`

- Each worker `node0i`:
  - Hostname: `node0i`
  - Private network IP: computed
  - Runs:
    1) `scripts/common.sh`
    2) `scripts/node.sh`
  - The last worker also runs `scripts/dashboard.sh` if enabled.

### 6.4 Passing settings into scripts

The `Vagrantfile` passes values as environment variables to scripts, for example:

- `DNS_SERVERS`
- `KUBERNETES_VERSION` and `KUBERNETES_VERSION_SHORT`
- `CALICO_VERSION`
- `CONTROL_IP`, `POD_CIDR`, `SERVICE_CIDR`

This is how the scripts remain generic while `settings.yaml` controls behavior.

---

## 7. Common node setup: `scripts/common.sh`

This script runs on *every* VM (control plane and workers) and prepares the OS and Kubernetes dependencies.

### 7.1 Strict bash settings

- `set -euxo pipefail`
  - `-e`: fail on errors
  - `-u`: fail on unset variables
  - `-x`: print executed commands (useful for troubleshooting)
  - `pipefail`: fail if any command in a pipeline fails

### 7.2 DNS configuration

Creates a systemd-resolved drop-in to set DNS servers using `$DNS_SERVERS` and restarts `systemd-resolved`.

Purpose: ensure reliable name resolution for apt repositories and image pulls.

### 7.3 Swap disable

- `swapoff -a`
- adds a `@reboot` crontab entry to keep swap disabled after reboot

Purpose: kubelet/kubeadm expects swap off unless explicitly configured.

### 7.4 Kernel modules and sysctl

Loads and persists:

- `overlay`
- `br_netfilter`

Applies sysctl settings to enable:

- bridged traffic through iptables
- ipv4 forwarding

Purpose: required for Kubernetes networking.

### 7.5 Install CRI-O

Adds the CRI-O apt repository and installs `cri-o`, then enables/starts the service.

Purpose: Kubernetes needs a CRI-compatible runtime; CRI-O is used here.

### 7.6 Install Kubernetes components

Adds the Kubernetes apt repository for the configured `KUBERNETES_VERSION_SHORT`, then installs:

- `kubelet`
- `kubectl`
- `kubeadm`

Also installs `jq` (used to parse JSON output from `ip --json`).

Then holds packages to prevent unintended upgrades.

### 7.7 Force kubelet node IP

The script detects the IP of interface `eth1` and sets:

- `KUBELET_EXTRA_ARGS=--node-ip=<eth1-ip>`

Purpose:
- in multi-NIC VMs (NAT + private network), kubelet might pick the wrong IP; this ensures the node registers with the private network address.

---

## 8. Control plane setup: `scripts/master.sh`

Runs only on `controlplane`.

### 8.1 Pre-pull images

- `kubeadm config images pull`

Purpose: reduce chances of init failing due to missing images/timeouts.

### 8.2 kubeadm init

Initializes the cluster with:

- API server advertised address = `$CONTROL_IP`
- extra SANs include `$CONTROL_IP`
- pod CIDR = `$POD_CIDR`
- service CIDR = `$SERVICE_CIDR`
- node name = hostname

### 8.3 Kubeconfig setup

Copies `/etc/kubernetes/admin.conf` to:

- `$HOME/.kube/config` (for the user running the provisioning)

### 8.4 Shared artifacts in `/vagrant/configs`

Ensures `/vagrant/configs` exists and then writes:

- `config` — kubeconfig used by workers and host
- `join.sh` — generated join command (`kubeadm token create --print-join-command`)

Purpose:
- `/vagrant` is a shared mount to the host repo directory, allowing the host and other VMs to access these artifacts.

### 8.5 Install Calico

Downloads and applies the Calico manifest using the chosen version.

Purpose: provides the pod network so pods can communicate across nodes.

### 8.6 Configure kubectl for the `vagrant` user

Copies kubeconfig to `/home/vagrant/.kube/config`.

Purpose: lets you SSH into the VM as `vagrant` and run `kubectl` easily.

### 8.7 Install metrics-server

Applies a metrics-server manifest.

Purpose: enables resource metrics (CPU/memory) used by `kubectl top` and by dashboard readiness checks.

---

## 9. Worker node join: `scripts/node.sh`

Runs on each worker.

### 9.1 Join the cluster

Executes the shared `/vagrant/configs/join.sh` command (generated on the control plane).

### 9.2 Configure kubectl for `vagrant`

Copies shared kubeconfig to `/home/vagrant/.kube/config`.

### 9.3 Label worker nodes

Adds a worker role label:

- `node-role.kubernetes.io/worker=worker`

Purpose: makes node roles clear and can be used by scheduling/selection conventions.

---

## 10. Optional dashboard: `scripts/dashboard.sh`

Runs only if `software.dashboard` is set, and only from the last worker provisioning step.

### 10.1 Read dashboard version

Reads the `dashboard:` value from `/vagrant/settings.yaml`.

If empty: does nothing.

### 10.2 Wait for metrics-server

Loops until metrics-server pods are ready.

Purpose: dashboard depends on metrics-server for full functionality.

### 10.3 Deploy dashboard + admin user

- Creates namespace `kubernetes-dashboard`
- Creates `admin-user` ServiceAccount
- Creates a token Secret for that ServiceAccount
- Grants cluster-admin via ClusterRoleBinding
- Applies dashboard manifest for the specified version

### 10.4 Persist login token

Extracts the ServiceAccount token and writes it to:

- `/vagrant/configs/token` (host sees it as `configs/token`)

---

## 11. Outputs you should expect

After a successful `vagrant up`:

- `configs/config` exists (kubeconfig)
- `configs/join.sh` exists (join command, mostly for internal provisioning)
- `configs/token` exists if dashboard enabled

Validate:

- `kubectl get nodes`
- `kubectl get pods -A`

---

## 12. Troubleshooting (common)

### 12.1 Nodes show NotReady

Typical causes:

- CNI not applied or failed (Calico pods not ready)
- Sysctl/modules missing (check `common.sh` ran successfully)

Check:

- `kubectl -n kube-system get pods -o wide`

### 12.2 DNS/apt failures in VMs

- Verify `network.dns_servers` in `settings.yaml`.
- The script writes systemd-resolved drop-in; check inside VM:
  - `/etc/systemd/resolved.conf.d/dns_servers.conf`

### 12.3 Wrong node IP

This repo forces kubelet to use `eth1`.

If your private interface name differs (not `eth1`), kubelet may get the wrong IP.

---

## 13. Lifecycle commands

- Stop VMs: `vagrant halt`
- Start again: `vagrant up`
- Destroy everything: `vagrant destroy -f`

---

## 14. File ignore rules

- `.gitignore` ignores:
  - `.vagrant/` (local Vagrant state)
  - `configs/` (generated kubeconfig/token artifacts)

Purpose: avoid committing machine-specific and sensitive/generated files.
