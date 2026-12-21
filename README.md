# DevOps-16: Aegis - Resilient Secrets & Multi-Cluster GitOps Delivery Platform

**Automated observability, edge failover, and cold-standby DR control plane extending existing CI/CD, GitOps (`ArgoCD`), and secrets delivery (`Vault`) - reusing the bare-metal monitoring host (`<ORCHESTRATOR_HOST>`) with zero duplicated Prometheus infrastructure.**

---

![System Architecture Diagram](diagrams/Aiops_Proxmox.jpeg)

![Status](https://img.shields.io/badge/Status-Complete_%26_Verified-brightgreen?style=flat)
![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat&logo=proxmox&logoColor=white)
![Kubernetes](https://img.shields.io/badge/k3s-326CE5?style=flat&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-000000?style=flat&logo=vault&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat&logo=nginx&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)

## 1. Overview & Executive Summary

**DevOps-16: Aegis** extends the existing `CI/CD`, `GitOps`, and `Vault` delivery pipeline with:
- **Edge HTTP Failover (`<ORCHESTRATOR_HOST>` / `<JUMPBOX_IP>`):** NGINX `1.24.0` sits in front of the primary cluster (`<PRIMARY_CLUSTER>-k8s-control-01` / `<PRIMARY_K8S_IP>`, `ingress-nginx`) and standby cluster (`<K3S_NODE>` / `<K3S_NODE_IP>`, `traefik`) via `/etc/nginx/sites-available/aegis-failover.conf`.
- **Cold-Standby DR Compute (`<PVE_SECONDARY_NODE>` / `<PVE_SECONDARY_IP>`):** Recovery VMs `203` (`<STANDBY_VPN_VM>`) and `204` (`<STANDBY_BASTION_VM>`) on `local-lvm`, powered on via least-privilege RBAC (`aegis@pve!failover` / `AegisPower` scoped to `/vms/203` and `/vms/204`).
- **Out-of-Band Monitoring Reuse:** Reuses bare-metal `<ORCHESTRATOR_HOST>` (`systemd-detect-virt`: `none`) for Prometheus, Grafana, and `ansible-webhook` - zero duplicated Prometheus infrastructure.

> **Security & Sanitization:** The `-public` mirror is scrubbed of RFC1918 IPs, hostnames, and internal DNS (`*.<INTERNAL_DOMAIN>`, `*.<LAB_DOMAIN>`, DDNS) via `scripts/sync-public.sh`.

### Architectural Design Principles
- **Zero Duplicate Telemetry Stacks:** Reuses Prometheus, Grafana, and `ansible-webhook` on `<ORCHESTRATOR_HOST>`.
- **Dual-Controller Separation:** `<PRIMARY_CLUSTER>-k8s-control-01` keeps `ingress-nginx`; `<K3S_NODE>` keeps `traefik`. Failover happens at the edge.
- **Least-Privilege Cold-Standby:** VMs `203` and `204` stay off until triggered via `aegis@pve!failover`.

---

## 2. Architecture & Control Flow

### Existing CI/CD, GitOps & Secrets Pipeline (Unchanged)
    [ GitHub ] -> [ Actions ] -> [ k3s Runners ] -> [ Registry / Vault ] -> [ ArgoCD ] -> [ k8s & <K3S_NODE> ]

### Edge Failover, Telemetry & Automated DR Topology
    [ <ORCHESTRATOR_HOST> (<JUMPBOX_IP>) - Bare Metal ]       [ K8s Primary / Standby ]
    +--------------------------------------+       +----------------------------------+
    | NGINX 1.24.0 (aegis-failover.conf)   |------>| <PRIMARY_CLUSTER>-k8s-control-01            |
    |  - primary: max_fails=2 timeout=10s  |       | <PRIMARY_K8S_IP> (ingress-nginx)    |
    |  - backup:  automatic failover       |       +----------------------------------+
    |                                      |       +----------------------------------+
    | Prometheus & Grafana (existing)      |------>| <K3S_NODE>                            |
    | ansible-webhook / recovery-webhook   |       | <K3S_NODE_IP> (traefik, default) |
    +------------------+-------------------+       +----------------------------------+
                       | Proxmox API: aegis@pve!failover (AegisPower)
                       v
            +---------------------------------+
            | <PVE_SECONDARY_NODE> (<PVE_SECONDARY_IP>) local-lvm |
            |  - VM 203 (<STANDBY_VPN_VM>)  |
            |  - VM 204 (<STANDBY_BASTION_VM>)         |
            +---------------------------------+

---

## 3. Technology Stack & Infrastructure Inventory

| Layer | Component | Host / Address | Status |
| :--- | :--- | :--- | :--- |
| **CI/CD** | GitHub Actions | `k3s` runners | Existing |
| **Registry & Secrets** | Container Registry / Vault | Cluster / Vault | Existing |
| **GitOps** | ArgoCD | `<PRIMARY_CLUSTER>-k8s-control-01` & `<K3S_NODE>` | Existing |
| **Monitoring & Edge Proxy** | Bare-metal, NGINX `1.24.0`, Prometheus, Grafana, `ansible-webhook` | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`) | **Live & Verified** |
| **Primary Cluster** | Kubernetes (`ingress-nginx`, `LoadBalancer`) | `<PRIMARY_CLUSTER>-k8s-control-01` (`<PRIMARY_K8S_IP>`) | **Audited (6 Routes)** |
| **Standby Cluster** | K3s (`traefik`, default `IngressClass`) | `<K3S_NODE>` (`<K3S_NODE_IP>`) | **Warm Standby** |
| **Hypervisor (DR)** | Proxmox VE (`local-lvm`) | `<PVE_SECONDARY_NODE>` (`<PVE_SECONDARY_IP>`) | **Verified** |
| **Cold-Standby VPN** | `<STANDBY_VPN_VM>` (`aegis@pve!failover`) | `<PVE_SECONDARY_NODE>` (VM `203`) | **Restored & Scoped** |
| **Cold-Standby Bastion** | `<STANDBY_BASTION_VM>` (`aegis@pve!failover`) | `<PVE_SECONDARY_NODE>` (VM `204`) | **Restored & Scoped** |
| **Exporters** | `blackbox_exporter`, `pve-exporter` | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`) | **Live & Verified** |
| **Failover Automation** | `aegis-relay.service`, `relay.env` (`0600`), Ansible | `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`) | **Live & Verified (`DRY_RUN_ONLY`)** |

---

## 4. Audited Primary Ingress Routes (`ingress-nginx`)

| Hostname | Namespace / Ingress | Ports | Standby (`traefik`) |
| :--- | :--- | :--- | :--- |
| `argocd.<INTERNAL_DOMAIN>` | `argocd/argocd-ingress` | `80, 443` | Pending (Phase 4) |
| `jenkins.<INTERNAL_DOMAIN>` | `cicd/jenkins-ingress` | `80, 443` | Pending (Phase 4) |
| `nginx.<LAB_DOMAIN>` | `default/nginx-ingress` | `80` | Pending (Phase 4) |
| `jenkins-lab.<INTERNAL_DOMAIN>` | `identity-lab/jenkins-sso-lab` | `80` | Pending (Phase 4) |
| `keycloak.<INTERNAL_DOMAIN>` | `identity/keycloak` | `80` | Pending (Phase 4) |
| `otel.<LAB_DOMAIN>` | `observability/otel-gateway-otlp` | `80` | Pending (Phase 4) |

---

## 5. Key Capabilities & Engineering Standards

1. **Out-of-Band Monitoring & Edge Failover:** Runs on bare-metal `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>`), independent of cluster control-plane state.
2. **Scoped Proxmox API RBAC:** `AegisPower` limits `aegis@pve!failover` strictly to `/vms/203` and `/vms/204`.
3. **Zero-Disruption Coexistence:** `aegis-failover.conf` runs alongside existing `<ORCHESTRATOR_HOST>` SSL sites (`<PUBLIC_DDNS_HOST>`, `grafana.<INTERNAL_DOMAIN>`).
4. **Automated Sanitized Mirroring:** `scripts/sync-public.sh` scrubs IPs, hostnames, internal domains, and usernames, exiting non-zero on any leak.

---

## 6. Validation & Behavioral Proof

- **[Phase 1 - Standby DR & RBAC (Verified)]:** VMs `203` and `204` restored on `<PVE_SECONDARY_NODE>` (`local-lvm`); `aegis@pve!failover` scoped strictly to `/vms/203` and `/vms/204`.
- **[Phase 2 - Edge HTTP Failover (Verified)]:** Audited all 6 `ingress-nginx` routes, verified `traefik` on `<K3S_NODE>`, deployed `aegis-failover.conf`, confirmed `HTTP/1.1 200 OK`.
- **[Phase 3 - Webhook & Exporters (Verified)]:** Rotate token secret into `.env`, build Python `recovery-webhook` + Ansible playbook, add `blackbox_exporter` / `pve-exporter`.
- **[Phase 4 - HTTPS & Route Parity (Planned)]:** Extend `aegis-failover.conf` to port `443` and author matching `traefik` Ingresses on `<K3S_NODE>`.
- **[Phase 5 - Failover Drill (Planned)]:** Simulate `<PRIMARY_K8S_IP>` outage, verify failover to `<K3S_NODE_IP>` and VM `203`/`204` boot.

### Live Verification Commands
    sudo nginx -t && sudo systemctl reload nginx
    curl -I -H "Host: argocd.<INTERNAL_DOMAIN>" http://127.0.0.1/
    ./scripts/sync-public.sh

---

## 7. Documentation
- [`docs/HANDOFF.md`](docs/HANDOFF.md) - Full Phase 1 & 2 implementation log, network inventory, RBAC details, and troubleshooting notes.

---

## 8. Dual-Site Observability & ArgoCD Separation (Verified)

Both clusters now have isolated GitOps control planes (`argocd.<INTERNAL_DOMAIN>` on `<PRIMARY_K8S_OCTET>` vs. local-only `argocd-b.<INTERNAL_DOMAIN>` on `<K3S_NODE_OCTET>` via Traefik TLS) and live dual-site Prometheus/Grafana monitoring (`aegis-dual-site`) on `<ORCHESTRATOR_HOST>`:

| Job / Component | Target | Status |
| :--- | :--- | :--- |
| `pve_a` (`module: site_a`) | `<PVE_PRIMARY_IP>` (`node/pve`) | **Live (`up == 1`, zero 401s)** |
| `pve` (`module: default`) | `<PVE_SECONDARY_IP>` (`node/<PVE_SECONDARY_NODE>`) | **Live (`up == 1`, token rotation pending)** |
| `blackbox_http_a` | `https://argocd.<INTERNAL_DOMAIN>/` | **Live (`up == 1`, ~12ms)** |
| `blackbox_http` | `https://argocd-b.<INTERNAL_DOMAIN>/` | **Live (`up == 1`, ~13ms)** |

**Hardening & Next Steps:** Rotate Site B default token (keeping `setfacl u:101:r` on `/etc/aegis/pve.yml`), scope Site A token to `PVEAuditor`, and wire two-webhook failover correlation (`SiteADown` + Argo CD `OutOfSync`) with `dry_run: true` Ansible validation.

---

## 9. Failover Relay & Dry-Run Gate (Verified)

The Aegis failover relay (`aegis-relay.service`) is active on `<ORCHESTRATOR_HOST>` (`<JUMPBOX_IP>:9000`) and gated behind `DRY_RUN_ONLY`:

| Component | Endpoint / Path | Status |
| :--- | :--- | :--- |
| **`aegis-relay.service`** | `<JUMPBOX_IP>:9000` (`/opt/aegis-relay/relay.py`) | **Active (`HOLD` / `200 OK` verified)** |
| **Failover Playbook** | `/opt/aegis-relay/failover_site_b.yml` | **Dry-run verified (`ok=3 changed=0 skipped=2`)** |
| **Argo CD Notifications** | `argocd-notifications-cm` (`<PRIMARY_CLUSTER>-k8s-control-01`) | **Pending `on-drift-site-a` fix & Git persistence** |

**Status:** Safe to pause—`DRY_RUN_ONLY` and Proxmox API-token gates remain intact so Site A outages will not auto-wake VMs `203`/`204` on `<PVE_SECONDARY_NODE>` (`<PVE_SECONDARY_IP>`).

---

## 10. Site B GitOps Reconciliation & AIOps Cooldown Relay (Verified)

The end-to-end `SiteADown` alert correlation path (`aegis-relay` -> `dev-ops-14-aiops`) and Site B Argo CD placeholder app are now live and verified in `DRY_RUN_ONLY` mode:

| Component | Endpoint / App | Status |
| :--- | :--- | :--- |
| **`aegis-relay` Cooldown** | `<JUMPBOX_IP>:9000` (`/run/aegis-relay/site_a_down_email.json`) | **Verified (`PACKET_RECORDED` -> `SUPPRESSED`, 15m TTL)** |
| **`dev-ops-14-aiops` Forward** | `127.0.0.1:8000/webhook/grafana` | **Verified (`200 OK`)** |
| **Site B Argo CD App** | `recovery-readiness-dev-ops-08-site-b` (`aegis-dr-site-b` ns) | **`Synced / Healthy` @ `cde1014` (`DRY_RUN_ONLY`, `Prune=false`)** |

**Status:** `AEGIS_SMTP_*` live delivery and cooldown verified (see Section 11). Remaining repo hygiene: resolve the 11 telemetry drift files in `dev-ops-13`.

---

## 11. Final Closeout Status (Complete & Verified)

Aegis multi-site DR readiness, AIOps webhook triage, and live SMTP alerting are **complete and verified** in **Human-in-the-Loop / Manual Cutover** mode:

| Layer | Target / Service | Verified State |
| :--- | :--- | :--- |
| **Alerting & Relay** | `aegis-relay.service` (`<JUMPBOX_IP>:9000`) | **Live SMTP delivered; 900s cooldown verified (`SUPPRESSED`); `relay.env` `0600`** |
| **AIOps Triage** | `dev-ops-14-aiops.service` (`127.0.0.1:8000/webhook/grafana`) | **Active; receives forwarded `SiteADown` packets** |
| **GitOps Target** | `recovery-readiness-dev-ops-08-site-b` (`<K3S_NODE>`) | **`Synced / Healthy` @ `cde1014` (`DRY_RUN_ONLY`, `Prune=false`, manual sync)** |
| **Remote Drift** | `dev-ops-13` `HEAD` | **Matches synced Argo CD revision (`cde1014`)** |

---

> **Public Mirror Notice:** This is a **sanitized version** of the private `dev-ops-16` repository. All RFC1918 IP addresses, internal DNS hostnames, personal identifiers, and credentials have been scrubbed via `scripts/sync-public.sh` prior to publication.

---

## 12. Architectural Decision: Human-in-the-Loop vs. Full Automation

Although the Aegis pipeline was built to support **fully automated** failover, we deliberately chose **Human-in-the-Loop / Manual Cutover (`DRY_RUN_ONLY`)** for production safety:

* **Why Manual Won:** Fully automated failover on a single-site outage signal introduces high **split-brain and false-positive risks** (e.g., transient network blips powering on cold-standby VMs, conflicting ingress routes, or unreviewed state drift). Gating execution behind `DRY_RUN_ONLY`, live SMTP alerts, and AIOps triage keeps a human in control of the actual cutover.
* **How to Enable Full Automation Against Git (If Desired):**
  1. **Disable the dry-run gate:** Switch `DRY_RUN_ONLY` off in `aegis-relay` so correlated `SiteADown` + Argo CD drift events invoke the failover playbook live against the standby hypervisor.
  2. **Require multi-signal quorum:** Keep the 900s cooldown active and require both HTTP probe failure and hypervisor node unreachable (plus `OutOfSync` from Git) before triggering power-on.
  3. **Promote Site B Argo CD to automated sync:** In the Site B Application manifest in Git, enable `syncPolicy.automated` (`selfHeal: true`, keeping `prune: false` initially) and merge via PR so Git remains the single source of truth for cutover state.
  4. **Automate edge failover:** Pair automated DNS/NGINX upstream health checks with verified `traefik` route parity on the standby cluster.

## Screenshots & Verification

### Dual-Site Observability (Grafana)
![Aegis Dual-Site Observability](screenshots/grafana-dual-site-observability.png)
![Aegis Jumpbox, Proxmox & ArgoCD Status](screenshots/grafana-jumpbox-status.png)

### GitOps Health (Argo CD)
![Argo CD Applications Healthy & Synced](screenshots/argocd-applications-healthy.png)

### Proxmox Dual-Site Architecture (Primary vs. Cold Standby)
| Site A — Primary (`pve`, active) | Site B — Standby (`pve-b`, cold failover ready) |
| :---: | :---: |
| ![Proxmox Site A Primary](screenshots/proxmox-site-a-primary.png) | ![Proxmox Site B Standby](screenshots/proxmox-site-b-standby.png) |

### Aegis Relay Service Logs
![Aegis Relay Service Logs](screenshots/aegis-relay-logs.png)
