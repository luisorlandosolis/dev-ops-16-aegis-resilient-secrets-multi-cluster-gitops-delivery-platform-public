# DevOps-16: Project Aegis — Resilient Multi-Cluster GitOps Failover Platform

**Status:** ~60% Complete (Phase 1 & 2 Integration Verified)  
**Focus:** Automated multi-cluster ingress failover and cold-standby VM promotion on Proxmox VE.

## Overview
Project Aegis is a self-healing homelab failover architecture designed to maintain service availability across two independent Kubernetes clusters without running duplicate ingress controllers inside the same cluster:

- **Primary Cluster (`<PRIMARY_CLUSTER>-k8s-control-01` / `<LEGACY_GATEWAY_IP>88`):** Runs `ingress-nginx` (`LoadBalancer`) serving 6 active CI/CD, GitOps, identity, and observability routes (`*.<INTERNAL_DOMAIN>`, `*.<LAB_DOMAIN>`).
- **Standby Cluster (`<K3S_NODE>` / `<K3S_NODE_IP>`):** Runs `traefik` (`LoadBalancer`, default `IngressClass`) as a warm/standby ingress target.
- **Edge Failover Proxy (`<ORCHESTRATOR_HOST>` / `<JUMPBOX_IP>`):** NGINX `1.24.0` sits in front of both clusters via `/etc/nginx/sites-available/aegis-failover.conf`, forwarding `Host` headers to the primary cluster and automatically failing over to the standby cluster (`max_fails=2 fail_timeout=10s`, `backup`).
- **Cold-Standby Compute (`<PVE_SECONDARY_NODE>` / `<PVE_SECONDARY_IP>`):** Recovery VMs `203` (`<STANDBY_VPN_VM>`) and `204` (`<STANDBY_BASTION_VM>`) are restored on `local-lvm` with least-privilege API RBAC (`aegis@pve!failover` / `AegisPower`) scoped strictly to `/vms/203` and `/vms/204`.

## Milestones Completed (~60%)
- **Standby Infrastructure Restored:** VMs `203` and `204` restored to `<PVE_SECONDARY_NODE>` (`local-lvm`) and validated.
- **Least-Privilege Proxmox API RBAC:** Scoped `aegis@pve!failover` token and `AegisPower` role verified against both standby VMs.
- **Dual-Cluster Ingress Discovery:** Audited all 6 active `ingress-nginx` routes on `k8s` and verified `traefik` as the default `LoadBalancer` IngressClass on `<K3S_NODE>`.
- **Edge HTTP Failover Deployed:** Added `/etc/nginx/sites-available/aegis-failover.conf` alongside existing `<ORCHESTRATOR_HOST>` sites (`<PUBLIC_DDNS_HOST>`, `grafana.<INTERNAL_DOMAIN>`) with zero downtime or conflicts.
- **Smoke Testing Verified:** `sudo nginx -t`, clean reload, and `curl -I -H "Host: argocd.<INTERNAL_DOMAIN>" http://127.0.0.1/` returned `HTTP/1.1 200 OK`.
- **Automated Sanitized Mirroring:** `scripts/sync-public.sh` mirrors and sanitizes both `README.md` and `docs/HANDOFF.md` into `-public` with automated leak checking.

## Next Steps (~40% Remaining)
1. Build Python `recovery-webhook`, `.env` template, and Ansible playbook on `<ORCHESTRATOR_HOST>` to trigger Proxmox API power-on for VMs `203` & `204` on `<PVE_SECONDARY_NODE>`.
2. Rotate the `aegis@pve!failover` API token secret before storing it in `.env`.
3. Extend `/etc/nginx/sites-available/aegis-failover.conf` for HTTPS/TLS (port `443`).
4. Author matching `traefik` `Ingress` manifests on `<K3S_NODE>` for all 6 hostnames.
5. Execute an end-to-end simulated outage test (`<LEGACY_GATEWAY_IP>88` down -> verify failover to `<K3S_NODE_IP>` + VM `203`/`204` boot).

## Documentation
- [`docs/HANDOFF.md`](docs/HANDOFF.md) — Full implementation log, network inventory, troubleshooting notes, and Phase 2 handoff.
