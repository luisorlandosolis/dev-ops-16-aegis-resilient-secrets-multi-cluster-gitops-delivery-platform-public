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
- **Primary Cluster (`<PRIMARY_CLUSTER>-k8s-control-01` / `<PRIMARY_K8S_IP>`) Ingress Audit:** `ingress-nginx-controller` (`LoadBalancer`, `80:30577/TCP, 443:32099/TCP`) serves 6 active routes:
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
    server <PRIMARY_K8S_IP>:80 max_fails=2 fail_timeout=10s;
    server <K3S_NODE_IP>:80 backup;
}

```

- Verified with `sudo nginx -t`, `sudo systemctl reload nginx`, and `curl -I -H "Host: argocd.<INTERNAL_DOMAIN>" http://127.0.0.1/` -> `HTTP/1.1 200 OK`.

### Remaining Work (~40%)
1. Build Python `recovery-webhook`, `.env` template, and Ansible playbook on `<ORCHESTRATOR_HOST>` to trigger Proxmox API power-on for VMs `203` & `204` on `<PVE_SECONDARY_NODE>`.
2. Rotate the `aegis@pve!failover` API token secret before deploying `.env`.
3. Extend `/etc/nginx/sites-available/aegis-failover.conf` for HTTPS/TLS (port `443`).
4. Create matching `traefik` `Ingress` manifests on `<K3S_NODE>` for all 6 hostnames.
5. Run end-to-end simulated outage test (`<PRIMARY_K8S_IP>` down -> verify failover to `<K3S_NODE_IP>` + VM `203`/`204` boot).

---

## Dual-Site Observability & ArgoCD Separation Runbook (Verified 2026-12-20)

### 1. Inventory & Addressing
| Layer | Site A (Primary) | Site B (DR) | Shared (`<ORCHESTRATOR_HOST>`) |
| :--- | :--- | :--- | :--- |
| **Proxmox VE** | `<PVE_PRIMARY_IP>` (`node/pve`, `site="a"`, `role="primary"`, `target_name="proxmox-a-<PRIMARY_PVE_OCTET>"`) | `<PVE_SECONDARY_IP>` (`node/<PVE_SECONDARY_NODE>`, `default` module) | N/A |
| **Proxmox API** | `https://<PVE_PRIMARY_IP>:8006/api2/json` | `https://<PVE_SECONDARY_IP>:8006/api2/json` | N/A |
| **Argo CD FQDN** | `https://argocd.<INTERNAL_DOMAIN>/` (legacy `<PRIMARY_K8S_OCTET>` probe retired) | `https://argocd-b.<INTERNAL_DOMAIN>/` (local admin only, no OIDC/SSO) | N/A |
| **PVE Exporter** | Module `site_a` (`/etc/aegis/pve.yml`, `<ADMIN_USER>@pam!monitoring`) | Module `default` (`/etc/aegis/pve.yml`, pending rotation) | `pve-exporter` (`127.0.0.1:9221/pve`) |
| **Blackbox Job** | `blackbox_http_a` (`target_name="argocd-a-188"`) | `blackbox_http` | Queried by Prometheus |
| **TSDB & UI** | N/A | N/A | Prometheus (`127.0.0.1:9090`), Grafana (`aegis-dual-site`) |

### 2. Security Controls & Routing Notes
- **POSIX ACL:** `/etc/aegis/pve.yml` uses `setfacl -m u:101:r /etc/aegis/pve.yml` so non-root UID 101 in `pve-exporter` can read tokens without world-readable permissions.
- **Immutability Lock:** `/home/<ADMIN_USER>/docker/monitoring/prometheus.yml` is protected with `chattr +i` (unlock with `sudo chattr -i`, validate with `promtool check config`, re-lock with `sudo chattr +i`).
- **Argo CD Separation:** `argocd.<INTERNAL_DOMAIN>` (`<PRIMARY_K8S_OCTET>`) stays untouched; `argocd-b.<INTERNAL_DOMAIN>` (`<K3S_NODE_OCTET>`) uses Traefik (`argocd-b-traefik`, `argocd-b-tls`) and local admin auth only. Both are probed synthetically via Blackbox (`up`, `probe_duration_seconds`).

### 3. Completed & Verified Changes
1. Verified Site A API token (`<ADMIN_USER>@pam!monitoring=<SITE_A_PVE_TOKEN_SECRET>`) returning HTTP 200 on `/api2/json/version`.
2. Added `site_a` module to `/etc/aegis/pve.yml`, preserved `default`, re-applied `u:101:r` ACL, restarted `pve-exporter` (HTTP 200 on both targets).
3. Switched `pve_a` in `prometheus.yml` to `module: site_a`, validated with `promtool check config`, re-locked with `chattr +i`, restarted Prometheus.
4. Verified `up == 1` across `pve`, `pve_a`, `blackbox_http`, and `blackbox_http_a`; confirmed `pve_up` series for Site A (`qemu/100-110`, `lxc/111`, `proxmox-backup`) and Site B (`qemu/203, 204, 210`). Zero `401`/error lines in `pve-exporter` logs.
5. Updated Grafana dashboard `aegis-dual-site` Blackbox Probe Duration query to `probe_duration_seconds{job=~"blackbox_http|blackbox_http_a"}` (~0.012-0.013s live).

### 4. Next Handover Queue
- Rotate exposed Site B `default` token on `<PVE_SECONDARY_IP>` (and keep `u:101:r` on `/etc/aegis/pve.yml`).
- Tighten `<ADMIN_USER>@pam!monitoring` on Site A to least-privilege `PVEAuditor`.
- Wire two-webhook failover correlation: Alertmanager (`SiteADown`) -> `/hooks/failover-node-b` + Argo CD Notifications (`OutOfSync`) -> `/hooks/argo-drift` with cooldown/lockfile.
- Run Ansible with `dry_run: true` before live DR drills.

---

## Relay Service, Dry-Run Failover Gate & GitOps Handoff (Verified 2026-12-20)

### 1. Hosts, Endpoints & Repository Reference
| Component | Host / Endpoint | Role & Notes |
| :--- | :--- | :--- |
| **Jumpbox / Relay Host** | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`, user `<ADMIN_USER>`) | Hosts `aegis-relay`, Ansible playbook, GitHub SSH auth, temp GitOps clone |
| **Relay Listener** | `<JUMPBOX_IP>:9000` | Python HTTP relay (`/opt/aegis-relay/relay.py`); `HOLD` / `waiting_for_correlation` verified (`200 OK` on manual POST) |
| **Proxmox B Target** | `<PVE_SECONDARY_NODE>` (`<PVE_SECONDARY_IP>`) | Target node for cold-standby VMs `203` and `204` in dry-run recap |
| **K8s Control Node** | `<PRIMARY_CLUSTER>-k8s-control-01` (user `<ADMIN_USER>`) | Hosts Argo CD (`argocd` ns) and `argocd-notifications-cm` |
| **GitOps Repository** | `dev-ops-13-platform-resilience-recovery-orchestration-platform` | Branch `main`, synced at `d891a4b8744e3721fe2914fdb7cb01f709b68efe` (`2026-12-21T05:28:35Z`) |

### 2. Service & File Inventory (`<ORCHESTRATOR_HOST>` / `<JUMPBOX_IP>`)
- **Systemd Unit:** `/etc/systemd/system/aegis-relay.service` (`enabled`, `active (running)`, `Main PID 935975`, `Restart=always`, `RestartSec=3`, `RuntimeDirectory=aegis-relay`, `EnvironmentFile=/etc/aegis/relay.env`).
- **Drop-In Override:** `/etc/systemd/system/aegis-relay.service.d/bind.conf` (`Environment=AEGIS_BIND_HOST=<JUMPBOX_IP>`).
- **Runtime Dir:** `/run/aegis-relay` (clean; stale `/tmp/aegis-dryrun.cfg` removed).
- **Relay & Playbook Dir:** `/opt/aegis-relay` (`relay.py`, `relay.py.bak.2026-12-20-194819`, `failover_site_b.yml`, `failover_site_b.yml.bak.2026-12-20-192200`).
- **Temp GitOps Checkout:** `/tmp/aegis-gitops` (`main...origin/main`; `argocd/applications/recovery-readiness-dev-ops-08.yaml` with `prune: true`, `selfHeal: false`).

### 3. Verified Behavior & Open Gaps
- **Dry-run failover gate (verified):** `19:55:40` journal logged `mode=DRY_RUN_ONLY`, `drift_app=smoke-test`, `site_a_reachable=True`, `action=SKIP_LIVE_WAKE_DRY_RUN`, `target_node=<PVE_SECONDARY_IP>`, Ansible recap `ok=3 changed=0 unreachable=0 failed=0 skipped=2` (skipping Proxmox API token assertion and powering on VMs `203`/`204`).
- **Argo CD Notifications state:** `argocd-notifications-cm` has empty context and only `dev-ops-14` subscribed to `on-sync-succeeded` (posting to `http://<JUMPBOX_IP>:8000/webhook/argocd`). `Trigger 'on-drift-site-a' FAILED` previously observed on `recovery-readiness-dev-ops-08`; no SMTP/email service configured.
- **Persistence gap:** `aegis.io/site: a` and `notifications.argoproj.io/subscribe.on-drift-site-a.aegis-relay` are not yet committed to `argocd/applications/recovery-readiness-dev-ops-08.yaml` in Git.
- **Remaining hardening:** Argo CD-B mirroring, `nftables` allowlist on `<JUMPBOX_IP>:9000`, `SiteADown` Prometheus emitter timer, `/status` endpoint, and Python SMTP alert hookup.

### 4. Resume Checklist & Watchouts
1. Verify `systemctl is-active aegis-relay`, `ss -tlnp | grep 9000`, and `ls -la /etc/aegis/relay.env` (`root:root`, `0600`).
2. Check `git status -sb` in `/tmp/aegis-gitops` before committing `aegis.io/site: a` and subscription annotations (`prune: true` can drop uncommitted live annotations during syncs).
3. Pick one narrow objective: (a) wire Python SMTP alerts, (b) resolve `on-drift-site-a` on `<PRIMARY_CLUSTER>-k8s-control-01`, or (c) run a `k3s` + Argo CD drill before touching live Proxmox B wake gates.
- **Watchout:** Safe to pause. `DRY_RUN_ONLY` and Proxmox API-token gates remain intact; Site A outages will not auto-wake VMs `203`/`204` or send drift emails.

---

## Multi-Site DR, Cooldown Relay & Site B Argo CD Reconciliation (Verified 2026-12-21)

### 1. Architecture & Endpoints
| Layer | Component / Service | Host / Endpoint | Role & Guardrails |
| :--- | :--- | :--- | :--- |
| **Webhook Relay** | `aegis-relay.service` | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>:9000`) | 15-min cooldown state at `/run/aegis-relay/site_a_down_email.json` |
| **AIOps Triage** | `dev-ops-14-aiops.service` | `127.0.0.1:8000/webhook/grafana` | Incident triage / RAG ingestion; receives forwarded `SiteADown` webhooks |
| **GitOps Repo** | `dev-ops-13` | `main` @ `cde1014` | Local path on `<ORCHESTRATOR_HOST>`: `dev-ops-13-platform-resilience-recovery-orchestration-platform` |
| **Argo CD App** | `recovery-readiness-dev-ops-08-site-b` | `argocd` ns -> `aegis-dr-site-b` | Manual sync, `CreateNamespace=true`, `Prune=false`, `DRY_RUN_ONLY` |

### 2. Git & GitOps Changes Completed
- **`dev-ops-14` (`30d677c`):** Updated `.gitignore` to ignore generated verification/incident artifacts (`remediation/verification/*.{json,md}` / `INC-*.{json,md}`).
- **`dev-ops-13` (`4cebd99` -> `2c2e4fb` -> `cde1014`):**
  - Added `gitops/applications/recovery-readiness-dev-ops-08-site-b.yaml` (`DRY_RUN_ONLY`, `Prune=false`, `CreateNamespace=true`, `targetRevision: HEAD`).
  - Added `gitops/site-b/dev-ops-08/kustomization.yaml` placeholder (`resources: []`, `commonAnnotations: { aegis.dr/mode: DRY_RUN_ONLY }`).
  - Pushed `d891a4b..cde1014` (`main -> main`).

### 3. Verified Live State (`2026-12-21T15:32:53Z`)
- **Relay Cooldown (`aegis-relay` -> `:8000/webhook/grafana`):** Back-to-back `SiteADown` calls verified `PACKET_RECORDED` -> `SUPPRESSED` (`899s` remaining) and `200 OK` on `POST /webhook/grafana`.
- **Argo CD Reconciliation:** `recovery-readiness-dev-ops-08-site-b` applied cleanly via `kubectl apply --dry-run=server` and `kubectl apply`, reporting **`Synced / Healthy`** at revision `cde1014357c2f87685e85a5c79863f58a2796911` with zero conditions/errors.

### 4. Remaining Guardrails & Final Items
- **Safety brakes active:** `DRY_RUN_ONLY`, `Prune=false`, and manual Argo CD sync prevent autonomous cutover.
- **SMTP disabled:** `AEGIS_SMTP_*` is unconfigured in `/etc/aegis/relay.env` (`skipped_no_smtp_env`).
- **Unpushed telemetry drift in `dev-ops-13`:** 11 local files remain modified (`gitops/readiness/*-stages.yaml` and `recovery-engine/results/*`).

---

## DR Readiness & AIOps Closeout (Verified 2026-12-21)

**Status:** Complete & Verified (Human-in-the-Loop / Manual Cutover)  
**Target Revision:** `cde1014357c2f87685e85a5c79863f58a2796911`  
**Repository:** `dev-ops-13-platform-resilience-recovery-orchestration-platform` (`gitops/site-b/dev-ops-08`, `targetRevision: HEAD`)

### 1. Executive Summary
Multi-site DR readiness between Proxmox Site A and the `<K3S_NODE>` GitOps target is verified for alerting, drift visibility, and controlled manual promotion. Automated failover remains intentionally disabled to prevent split-brain writes, false-positive flapping, and unintended resource pruning.

### 2. Infrastructure & Governance Matrix
| Component | Host / Endpoint | Key State / Config | Guardrails & Notes |
| :--- | :--- | :--- | :--- |
| **Webhook Relay** | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>:9000`) | `aegis-relay` active; `/etc/aegis/relay.env` (`0600`) | `AEGIS_SMTP_*` verified; 900s cooldown at `/run/aegis-relay/site_a_down_email.json` |
| **AIOps Receiver** | `127.0.0.1:8000/webhook/grafana` | `dev-ops-14-aiops.service` | Receives forwarded packets; supports `SiteADown` triage flow |
| **Argo CD App** | `<K3S_NODE>` (`<PRIMARY_CLUSTER>-k8s-control-01`) | `recovery-readiness-dev-ops-08-site-b` | `Synced / Healthy`, zero conditions, manual sync, `CreateNamespace=true`, `Prune=false` |
| **Source Repo** | GitHub (`dev-ops-13`) | `gitops/site-b/dev-ops-08` @ `HEAD` | Matches `cde1014357c2f87685e85a5c79863f58a2796911`; remains `DRY_RUN_ONLY` |

### 3. Verified Closeout Evidence
1. **Cooldown Guard:** Second `POST /hooks/site-a-down` returned `{"ok": true, "decision": "SUPPRESSED", "reason": "site_a_cooldown_active", "remaining_sec": 718, "cooldown_file": "/run/aegis-relay/site_a_down_email.json"}`.
2. **Env Hygiene:** Duplicate unprefixed `SMTP_*` keys and `/etc/aegis/relay.env.bak` removed; permissions set to `0600`; `systemctl is-active aegis-relay` returned `active`; live `[AEGIS DR] SiteADown` email delivered.
3. **Cluster Sync & Conditions:** `recovery-readiness-dev-ops-08-site-b` reported `Synced / Healthy` at `cde1014357c2f87685e85a5c79863f58a2796911` with empty `.status.conditions`.
4. **Sync Policy:** `.spec.syncPolicy` confirmed as `{"syncOptions":["CreateNamespace=true","Prune=false"]}` (no automated or `selfHeal` block).
5. **Remote HEAD Check:** `git ls-remote` confirmed `cde1014357c2f87685e85a5c79863f58a2796911` `HEAD`.

### 4. Operational Runbooks
- **Failover Flow (Manual / Human-in-the-Loop):**
  1. Receive `[AEGIS DR] SiteADown` email and rule out transient ISP/network blips or scheduled reboots (Argo CD default repo polling is 3 min).
  2. Fence Site A workloads/storage writers to prevent split-brain writes.
  3. Verify `<K3S_NODE>` reports `Synced / Healthy` and zero conditions on `<PRIMARY_CLUSTER>-k8s-control-01`.
  4. Promote out of `DRY_RUN_ONLY` in Git only when intentionally cutting over, then run manual Argo CD sync.
  5. Shift DNS/ingress to Site B and validate service health/logs.
- **Failback Flow (Site A Restored):**
  1. Stabilize Site A Proxmox hosts, storage, and baseline services.
  2. Reconcile any state/write deltas from Site B during the outage.
  3. Drain Site B and return DNS/ingress to Site A.
  4. Return Site B manifest to `DRY_RUN_ONLY` / standby and sync (mind `Prune=false` for leftover live objects).

### 5. Deferred Security & Hygiene Items
- **Gmail App Password:** Revoke the previously exposed test App Password in Google Account settings.
- **Webhook Token Rotation:** Rotate `AEGIS_WEBHOOK_TOKEN` in `/etc/aegis/relay.env` during a future credential cycle and update callers together.
- **Automation Gate (Future Only):** Before enabling automated failover, add multi-signal quorum, dwell timers, storage/host fencing, capacity checks, and tested failback rollback.
