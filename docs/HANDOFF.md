# Project Aegis — Infrastructure & Failover Handoff (Source of Truth)

**Last Updated:** December 19, 2026  
**Status:** Phase 1 Complete (`<K3S_NODE>` + Scoped Proxmox API Token Ready)  
**Next Action:** Snapshot/backup VMIDs `103` and `104` on `<PVE_PRIMARY_NODE>`, transfer to `<PVE_SECONDARY_NODE>`, and restore as cold-standby VMs `203` and `204`.

---

## 1. Architecture & Network Inventory

Project Aegis is a self-healing AIOps failover system orchestrated from `<ORCHESTRATOR_HOST>` using a Python `recovery-webhook` and Ansible, with containerized workloads hosted on a secondary `k3s` node (`<K3S_NODE>`) on `<PVE_SECONDARY_NODE>`.

| Component | Role | Host / VMID | IP Address | Gateway / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`<ORCHESTRATOR_HOST>`** | Failover orchestrator (`recovery-webhook` + Ansible) | — | `<JUMPBOX_IP>` | Triggers Proxmox API / Ansible playbooks |
| **`<PVE_SECONDARY_NODE>`** | Secondary Proxmox hypervisor | Host | `<PVE_SECONDARY_IP>` | Default GW: `<LAN_GATEWAY_IP>` on `vmbr0` |
| **`<K3S_NODE>`** | Single-node `k3s` management cluster | VM `210` on `<PVE_SECONDARY_NODE>` | `<K3S_NODE_IP>/24` | Ubuntu 24.04.5 LTS; GW: `<LAN_GATEWAY_IP>`; DNS: `1.1.1.1 8.8.8.8` |
| **Primary Workloads** | Active production VMs | VMIDs `103`, `104` on `<PVE_PRIMARY_NODE>` | — | Live; will be backed up in snapshot mode |
| **Cold-Standby VMs** | Failover target VMs (stopped, `--onboot 0`) | VMIDs `203`, `204` on `<PVE_SECONDARY_NODE>` | — | **Pending restore** from `103`/`104` |

### Key Host Details (`<K3S_NODE>` / VM `210`)
- **OS:** Ubuntu 24.04.5 LTS (`6.8.0-155-generic x86_64`)
- **NIC:** `net0: virtio=<REDACTED_MAC>,bridge=vmbr0` (no `firewall=1`)
- **Proxmox Firewall (`<PVE_SECONDARY_NODE>`):** `disabled/running`; `iptables` `FORWARD` policy is `ACCEPT`
- **SSH User:** `<ADMIN_USER>@<K3S_NODE_IP>`
- **ED25519 Host Key Fingerprint:** `<REDACTED_HOST_KEY>`

---

## 2. `<K3S_NODE>` Cluster State (GitOps Ready)

- **Version:** `v1.37.4+k3s1`
- **Install Flags:** `--write-kubeconfig-mode 644`
- **Node Status:** `<K3S_NODE>` — `Ready` (`control-plane`)
- **Ingress & LB (Built-in):**
  - **Traefik** is installed and `Running` out of the box (no separate `ingress-nginx` needed).
  - **ServiceLB (Klipper)** (`svclb-traefik`) is `Running` and exposes ports `80`/`443` on `<K3S_NODE_IP>`.
  - Standard Kubernetes `Ingress` manifests are automatically picked up by Traefik.

### Verified `kube-system` Pods
- `coredns-b665f9f77-d425g` (`1/1 Running`)
- `local-path-provisioner-6bdf7ff66-plxdv` (`1/1 Running`)
- `metrics-server-7ff696777f-2rgfm` (`1/1 Running`)
- `svclb-traefik-d6328748-zsbxf` (`2/2 Running`)
- `traefik-7496c46d56-6wrn9` (`1/1 Running`)
- `helm-install-gateway-api-crd`, `helm-install-traefik-crd`, `helm-install-traefik` (`Completed` — expected)

---

## 3. Proxmox API Token (`<PVE_SECONDARY_NODE>` — Least Privilege)

Created specifically for the `recovery-webhook` and Ansible failover automation on `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`).

- **User:** `aegis@pve` (`"Project Aegis failover automation"`)
- **Custom Role:** `AegisPower` (`VM.Audit`, `VM.PowerMgmt`)
- **ACL Scope:** Strictly limited to `/vms/203` and `/vms/204`
- **Token ID:** `aegis@pve!failover`
- **Privilege Separation:** `privsep: 1` (enforces only the scoped ACLs)
- **Token Secret:** `<STORED_IN_SECRETS_DO_NOT_COMMIT>` *(generated on `<PVE_SECONDARY_NODE>`; store in vault/env on `<ORCHESTRATOR_HOST>`, not in Git)*

### Commands Executed on `<PVE_SECONDARY_NODE>`
```bash
pveum user add aegis@pve --comment "Project Aegis failover automation"
pveum role add AegisPower --privs "VM.Audit VM.PowerMgmt"
pveum aclmod /vms/203 -user aegis@pve -role AegisPower
pveum aclmod /vms/204 -user aegis@pve -role AegisPower
pveum user token add aegis@pve failover --privsep 1

```

---

## 4. Issues Encountered & Resolutions (Troubleshooting Log)

1. **`k3s` install failed (`curl: (7) Failed to connect to update.k3s.io:443`) & `ping 1.1.1.1` returned `Destination Host Unreachable`**
   - **Root Cause:** Cloud-init on VM `210` had the wrong default gateway (`<LEGACY_GATEWAY_IP>`). The actual LAN gateway on `<PVE_SECONDARY_NODE>` (`vmbr0`) is `<LAN_GATEWAY_IP>`.
   - **Confirmed Not Firewall:** `pve-firewall status` was `disabled/running`, `iptables` `FORWARD` policy was `ACCEPT`, and `net0` did not have `firewall=1`.
   - **Fix (on `<PVE_SECONDARY_NODE>`):**
     ```bash
     qm set 210 --ipconfig0 ip=<K3S_NODE_IP>/24,gw=<LAN_GATEWAY_IP> --nameserver "1.1.1.1 8.8.8.8"
     qm reboot 210
     ```

2. **Proxmox CLI commands (`pve-firewall`, `qm`) returned `command not found`**
   - **Root Cause:** Commands were accidentally executed inside the guest VM (`<ADMIN_USER>@<K3S_NODE>`) instead of the Proxmox host (`root@<PVE_SECONDARY_NODE>`).
   - **Fix:** Exited back to `[PVE-B] root@<PVE_SECONDARY_NODE>` to run host-level commands.

3. **SSH `REMOTE HOST IDENTIFICATION HAS CHANGED!` after rebooting VM `210`**
   - **Root Cause:** Updating cloud-init and rebooting regenerated `<K3S_NODE>`'s SSH host keys.
   - **Fix (on `<PVE_SECONDARY_NODE>`):**
     ```bash
     ssh-keygen -f '/root/.ssh/known_hosts' -R '<K3S_NODE_IP>'
     ssh <ADMIN_USER>@<K3S_NODE_IP>
     ```

4. **`kubectl get nodes` returned `No resources found` immediately after `k3s` install**
   - **Root Cause:** Ran ~1 second before the node finished registering with the API server.
   - **Fix:** Waited ~40 seconds; node transitioned cleanly to `Ready`.

---

## 5. Next Steps (Pick Up Here)

1. **Snapshot backup VMIDs `103` and `104` on `<PVE_PRIMARY_NODE>`:**
   ```bash
   vzdump 103 104 --dumpdir /tmp --mode snapshot --compress zstd
   ```

2. **Copy backup archives to `<PVE_SECONDARY_NODE>`:**
   ```bash
   scp /tmp/vzdump-qemu-103-*.vma.zst /tmp/vzdump-qemu-104-*.vma.zst root@<PVE_SECONDARY_IP>:/tmp/
   ```

3. **Restore on `<PVE_SECONDARY_NODE>` as stopped cold-standby VMs `203` and `204` (adjust `local-lvm` if needed via `pvesm status`):**
   ```bash
   qmrestore /tmp/vzdump-qemu-103-*.vma.zst 203 --storage local-lvm --unique true
   qmrestore /tmp/vzdump-qemu-104-*.vma.zst 204 --storage local-lvm --unique true
   qm set 203 --onboot 0
   qm set 204 --onboot 0
   ```

4. **Verify `aegis@pve!failover` API token from `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`):**
   Check against `https://<PVE_SECONDARY_IP>:8006/api2/json/nodes/<PVE_SECONDARY_NODE>/qemu/203/status/current`.

5. **Wire `recovery-webhook` (Python) + Ansible on `<ORCHESTRATOR_HOST>`:**
   Trigger cold-standby VM power-on on failover and validate Traefik `Ingress` routing on `<K3S_NODE>`.

---

## 6. Phase 2 Progress (~60% Complete — 2026-12-19)

- **Cold-Standby VMs Restored & ACL-Verified:** VMs `203` (`<STANDBY_VPN_VM>`) and `204` (`<STANDBY_BASTION_VM>`) restored to `<PVE_SECONDARY_NODE>` (`local-lvm`); `aegis@pve!failover` (`AegisPower`) verified against `/vms/203` and `/vms/204`. *(Rotate token secret before storing in `.env` on `<ORCHESTRATOR_HOST>`.)*
- **Primary Cluster (`<PRIMARY_CLUSTER>-k8s-control-01` / `<LEGACY_GATEWAY_IP>88`) Ingress Audit:** `ingress-nginx-controller` (`LoadBalancer`, `80:30577/TCP, 443:32099/TCP`) serves 6 active routes:
  - `argocd.<INTERNAL_DOMAIN>` (`argocd/argocd-ingress`) — `80, 443`
  - `jenkins.<INTERNAL_DOMAIN>` (`cicd/jenkins-ingress`) — `80, 443`
  - `nginx.<LAB_DOMAIN>` (`default/nginx-ingress`) — `80`
  - `jenkins-lab.<INTERNAL_DOMAIN>` (`identity-lab/jenkins-sso-lab`) — `80`
  - `keycloak.<INTERNAL_DOMAIN>` (`identity/keycloak`) — `80`
  - `otel.<LAB_DOMAIN>` (`observability/otel-gateway-otlp`) — `80`
- **Standby Cluster (`<K3S_NODE>` / `<K3S_NODE_IP>`) Ingress Verification:** Confirmed `traefik` is default `IngressClass` (`LoadBalancer`, `80:32376/TCP, 443:31286/TCP`, `ClusterIP: <K3S_TRAEFIK_CLUSTER_IP>`).
- **Dual-Controller Separation:** Each cluster runs only its native Ingress controller (`ingress-nginx` on `k8s`, `traefik` on `<K3S_NODE>`). `<ORCHESTRATOR_HOST>` routes between them via `Host`-header forwarding and `backup` upstream logic.

### Edge HTTP Failover Deployed (`<ORCHESTRATOR_HOST>` — `<JUMPBOX_IP>`)
- Audited existing `nginx.service` (`1.24.0`, `sites-enabled/default` serves `<PUBLIC_DDNS_HOST>` and `grafana.<INTERNAL_DOMAIN>` — no conflicts).
- Added `/etc/nginx/sites-available/aegis-failover.conf` (enabled via symlink in `sites-enabled/`):

```nginx
upstream aegis_http {
    server <LEGACY_GATEWAY_IP>88:80 max_fails=2 fail_timeout=10s;
    server <K3S_NODE_IP>:80 backup;
}

```

- Verified with `sudo nginx -t`, `sudo systemctl reload nginx`, and `curl -I -H "Host: argocd.<INTERNAL_DOMAIN>" http://127.0.0.1/` -> `HTTP/1.1 200 OK`.

### Remaining Work (~40%)
1. Build Python `recovery-webhook`, `.env` template, and Ansible playbook on `<ORCHESTRATOR_HOST>` to trigger Proxmox API power-on for VMs `203` & `204` on `<PVE_SECONDARY_NODE>`.
2. Rotate the `aegis@pve!failover` API token secret before deploying `.env`.
3. Extend `/etc/nginx/sites-available/aegis-failover.conf` for HTTPS/TLS (port `443`).
4. Create matching `traefik` `Ingress` manifests on `<K3S_NODE>` for all 6 hostnames.
5. Run end-to-end simulated outage test (`<LEGACY_GATEWAY_IP>88` down -> verify failover to `<K3S_NODE_IP>` + VM `203`/`204` boot).
