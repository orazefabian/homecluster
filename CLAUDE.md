# homecluster-helm

GitOps repository for a k3s home cluster managed via ArgoCD. All workloads live in the `halo` namespace unless otherwise noted.

## Repository Structure

```
apps/          # Application manifests (Deployments, Services, Ingresses, PVCs)
infrastructure/ # Cluster infrastructure (ArgoCD, MetalLB, Longhorn, cert-manager, ingress-nginx, ...)
helper/        # Utility scripts (e.g. restore-manifests)
```

ArgoCD watches this repo and auto-syncs everything. Two ApplicationSets:
- **manifest-based** (`argocd-manifests-applicationset.yaml`): plain YAML apps and infra
- **Helm-based** (`argocd-helm-applicationset.yaml`): cert-manager, ingress-nginx, longhorn, metallb, monitoring, external-secrets

Traefik is its own Application (`argocd-traefik-helm.yaml`) because it needs `skipCrds`.

ServerSideApply is enabled cluster-wide to handle oversized CRD annotations (kube-prometheus-stack hits the 262 KB annotation limit without it). Prune is disabled to prevent accidental deletions.

---

## Network & IP Layout

| IP | Role |
|----|------|
| `192.168.8.1` | FritzBox router / DHCP / DNS relay |
| `192.168.8.30` | Traefik LoadBalancer (all HTTP/HTTPS ingress) |
| `192.168.8.39` | ingress-nginx LoadBalancer (standby for rollback until it is removed, see #175) |
| `192.168.8.36` | Home Assistant direct LoadBalancer (port 8123) |
| `192.168.8.51` | WireGuard VPN (UDP 51820) |
| `192.168.8.53` | Pi-hole DNS (TCP/UDP 53) |
| `192.168.8.98` | NFS backup server (HDD + SSD targets) |

MetalLB pool: `192.168.8.30–192.168.8.80` (Layer 2 / ARP).

With `externalTrafficPolicy: Cluster` (the default) MetalLB may announce a VIP from any node, which then forwards to the pod — an extra hop on every packet. Pi-hole, Samba and WireGuard therefore use `Local`, so the VIP follows the pod (and client IPs are preserved).

---

## DNS Architecture

`fabseit.net` is a public domain managed on Cloudflare. Internal services resolve to private IPs — this requires the FritzBox DNS rebind protection exception described below.

### Resolution chain (LAN clients)

```
Client → FritzBox (192.168.8.1) → Pi-hole (192.168.8.53) → Cloudflare / upstream
```

- FritzBox DHCP advertises **itself** (`192.168.8.1`) as the DNS server for all clients.
- FritzBox upstream DNS is set to Pi-hole (`192.168.8.53`) with `9.9.9.9` as fallback.
- **DNS rebind protection exception**: `fabseit.net` must be whitelisted in FritzBox (Heimnetz → Netzwerk → DNS-Rebind-Schutz). Without it, FritzBox blocks responses where a public domain resolves to a private IP.

### Resolution chain (pods)

CoreDNS (shipped and owned by k3s) sends `fabseit.net` to Pi-hole, with the FritzBox as fallback, through the ConfigMap in `infrastructure/coredns/`. Everything else goes to the node's resolvers in random order. One of them is `1.1.1.1`, which doesn't know the internal names. cert-manager bypasses CoreDNS and uses public resolvers for DNS-01.

### Headscale (Tailscale-compatible VPN)

Configured at `apps/headscale/server/manifests/configmap.yaml`:
- `override_local_dns: true` — Tailscale takes over DNS on clients (required; with `false` the split DNS rules are silently ignored on many OSes)
- Global fallback: `9.9.9.9`
- Split DNS: `fabseit.net → 192.168.8.53`, `data.home → 192.168.8.53`
- Subnet router pod advertises `192.168.8.0/24` so Tailscale clients can reach `192.168.8.53` remotely

### WireGuard VPN

DNS queries from WireGuard peers are DNAT'd to `192.168.8.53:53` by PostUp rules in the server template (`apps/wireguard/manifests/server-template.yaml`, ConfigMap). The init container copies it to `/config/templates/server.conf` on every start, so the rules survive the image regenerating `wg_confs/wg0.conf` when `PEERS` changes. Changing the template alone doesn't re-render; it's picked up at the next `PEERS` change, or force it by deleting `/config/wg_confs/wg0.conf` and restarting the pod. Peers use `ALLOWEDIPS=0.0.0.0/0` (full tunnel).

Peers are managed only by the `PEERS` env var of `apps/wireguard/manifests/deployment.yaml` (linuxserver image, keys on PVC `wireguard-data`). Add or remove a name and merge; the pod restarts, which briefly drops the VPN for everyone. Removing a name revokes the peer. Its keys stay on the PVC, though, so re-adding the same name brings them back. For a lost device, also delete `/config/peer_<name>`. `LOG_CONFS=false` keeps QR codes, which contain private keys, out of the pod log. Show a peer's QR code with:
`kubectl -n halo exec deploy/wireguard -c wireguard -- qrencode -t ansiutf8 -r /config/peer_<name>/peer_<name>.conf`

---

## TLS / Certificates

cert-manager with two ClusterIssuers (prod + staging), both using Cloudflare DNS-01 challenge.

Every app has its own certificate, created and renewed by cert-manager from the Ingress: annotation `cert-manager.io/cluster-issuer: cloudflare-clusterissuer-prod` plus `tls.secretName: <host>-fabseit-net-prod-tls`. No `certificate.yaml` needed. Don't share certificates or use a wildcard across apps: browsers then reuse one HTTP/2 connection for several hosts, which Traefik answers with 421 (traefik/traefik#14394). Headplane has one per hostname because it redirects between them.

Declared as explicit `Certificate` resources (the `halo` wildcard is only kept until the Traefik migration, #175, is done):
- `halo` namespace: `*.halo.fabseit.net` + `*.fabseit.net` → secret `local-fabseit-net-prod-tls`
- `argocd` namespace: `argocd.halo.fabseit.net` → secret `local-fabseit-net-argocd-prod-tls`
- `longhorn-system`: `longhorn.halo.fabseit.net` → its own secret

---

## Storage (Longhorn)

All PVCs use `storageClassName: longhorn` and `accessModes: ReadWriteOnce`.

**Important**: Because PVCs are RWO, all Deployments that have persistent storage use `strategy: Recreate` (not RollingUpdate). A rolling update would try to schedule a new pod before the old one releases the volume.

**Replica placement**: only halo-1 and halo-2 have a schedulable Longhorn disk (NVMe at `/mnt/nvme-storage`), so with 2 replicas every volume has exactly one replica on each. A pod on halo-0 or halo-8 has no local replica and does all I/O over 1 GbE (writes leave the node twice). The v1 engine round-robins reads across replicas, so `dataLocality` changes nothing here — node placement is the lever. Storage-heavy workloads (Immich, Paperless, Samba) therefore carry a required `nodeAffinity` on `kubernetes.io/hostname` in `[halo-1, halo-2]`. Prometheus and Alertmanager instead must avoid halo-0 (control plane, no fan) and only *prefer* halo-1/halo-2, so halo-8 remains a fallback. Longhorn volume metrics are scraped by Prometheus; see the "Longhorn / Volumes" Grafana dashboard. Longhorn's API has no auth, so `networkpolicy-api.yaml` limits `longhorn-manager:9500` to `longhorn-system` + Prometheus and `longhorn-ui` to ingress-nginx; the UI ingress requires a login through oauth2-proxy (`infrastructure/oauth2-proxy/`, cookie session; plain basic auth broke on iOS Safari, which never sends it on the UI's WebSockets).

### Backup schedule

PVCs opt into backup groups via labels:

| Label | Schedule | Retain |
|-------|----------|--------|
| `recurring-job-group.longhorn.io/default` | Every Tuesday 01:00 | 2 |
| `recurring-job-group.longhorn.io/main` | Every Saturday 01:00 | 2 |
| `recurring-job.longhorn.io/s3-monthly-backup` | 1st of month 02:00 | 2 |

Backup targets:
- NFS HDD: `nfs://192.168.8.98:/mnt/backup-data`
- NFS SSD: `nfs://192.168.8.98:/mnt/ssd-data/longhorn-backups`

The NFS server is halo-8 itself (host config, not in this repo). Its `/etc/exports` must allow the pod CIDR `10.42.0.0/16` in addition to the node IPs: pods on other nodes reach it SNAT'd to their node IP, but halo-8's own longhorn-manager connects from its pod IP and otherwise gets `access denied` — backup records it owns never sync and deletions it owns hang forever.

The Prometheus, Alertmanager and `claude-auth` (Claude sessions) PVCs are deliberately **not** backed up (regenerable, or just a new login) and are excluded from the backup-age panels and alert; they sit in the `trim` group (`metrics-trim`, weekly `filesystem-trim`), which also keeps Longhorn from auto-adding them to the `default` backup group.
- S3: Hetzner Object Storage `eu-central` (bucket `backup-halo-store`)

---

## Applications

All in namespace `halo`.

| App | Ingress | Notes |
|-----|---------|-------|
| Home Assistant | `homeassistant.halo.fabseit.net`, `homeassistant.fabseit.net` | Also direct on `192.168.8.36:8123`. Runs on halo-1/halo-2 (storage affinity). The ConBee II stick (`/dev/ttyACM0` on the node labelled `homeassistant=true`) is served over TCP by the `zigbee-bridge` pod (socat, pinned to that node, NetworkPolicy: HA only); ZHA uses `socket://zigbee-bridge.halo.svc.cluster.local:20108`. Co-located Postgres 15. |
| Pi-hole | `pihole.halo.fabseit.net` | DNS at `192.168.8.53`. Two PVCs: `pihole-config` (6 Gi) and `pihole-dnsmasq` (1 Gi). |
| Immich | `immich.halo.fabseit.net` | Photo management. Separate Postgres + Redis deployments. |
| Paperless-ngx | `paperless.halo.fabseit.net` | Document management. Separate Postgres + Redis deployments. |
| n8n | `n8n.halo.fabseit.net`, `n8n.fabseit.net` | Workflow automation. Separate Postgres deployment. |
| Bitwarden | `bitwarden.halo.fabseit.net`, `bitwarden.fabseit.net` | Password manager. |
| Homepage | `dashboard.halo.fabseit.net`, `dashboard.fabseit.net` | App dashboard. |
| Headscale | `vpn.fabseit.net` | Self-hosted Tailscale control plane. TLS handled directly by headscale (Let's Encrypt HTTP-01), not via ingress-nginx. |
| Headplane | `headplane.halo.fabseit.net` | Headscale web UI. |
| WireGuard | `192.168.8.51:51820` (UDP) | VPN. Pinned away from `halo-8` node. Peers declared in deployment env `PEERS` (see WireGuard VPN above). |
| Filebrowser | `filebrowser.halo.fabseit.net` | Web file manager. |
| Pingvin Share | `pingvin.halo.fabseit.net` | File sharing. |
| Uptime Kuma | `uptime.halo.fabseit.net` | Uptime monitoring. |
| Speedtest | `speedtest.halo.fabseit.net` | Network speed testing. |
| Monitoring | `monitoring.halo.fabseit.net` | Prometheus + Grafana (kube-prometheus-stack). `smartctl-exporter` DaemonSet adds SMART metrics for the physical disks (Longhorn iSCSI devices filtered out; halo-8's WD HDD is only read around real I/O so it can spin down) — see the header of `infrastructure/monitoring/manifests/smartctl-exporter.yaml`. Grafana dashboards "Disks / S.M.A.R.T." (`grafana-dashboard-smart.yaml`) and "Nodes / Health" (`grafana-dashboard-node-health.yaml`: SoC/NVMe/RP1 temps, fans, Pi undervoltage flag, uptime/reboots, CPU clock, PSI, filesystems, eth0, NTP). Alerts → Discord (only actionable ones) + healthchecks.io dead-man's switch; rules in `manifests/prometheusrule-homelab.yaml`, routing in `manifests/alertmanager-config.yaml` (an `AlertmanagerConfig` CR, not `alertmanager.config` — AM 0.27 can't read the Discord URL from a file). See the "Alerting" section in `infrastructure/monitoring/README.md`. |
| Samba Share | — | SMB file share, no ingress. |
| DDClient | — | Dynamic DNS updater, no ingress. |
| Claude sessions | — | **On-demand**, namespace `claude-sessions` (exception to halo). n8n form (`/form/claude-session`, Homepage link) creates a Job that clones an allowlisted repo onto a fresh `claude/session-*` branch (never `main`; no branch field in the form) and runs `claude remote-control --spawn session`; the pod disappears when the session ends. Modes: standard (read-only, no Secrets) / privileged (writes + exec in halo, alerting in monitoring; RBAC + ValidatingAdmissionPolicies keep it away from Longhorn backups). Both push as a private GitHub App; `main` rulesets (1 approval, admin bypass for PRs only) let it open but never merge PRs. See `apps/claude-remote/README.md`. |
| Architecture | `architecture.halo.fabseit.net` | Static cluster diagrams (nginx + one ConfigMap per page). Sources and update steps in `apps/architecture/README.md`. |

---

## Secrets

**Source of truth is Vaultwarden.** External Secrets Operator syncs items from the org/collection `homecluster` into ordinary k8s Secrets via a `bw serve` bridge (`infrastructure/external-secrets/`; setup, conventions, migration and DR runbook in its `README.md`). Never commit secret values; create the item in Vaultwarden and commit an `ExternalSecret` next to the app instead (template in the README). Every ExternalSecret uses `creationPolicy: CreateOrMerge`, so ESO never deletes a Secret. Every ExternalSecret must also set `target.template.metadata` with the annotations `argocd.argoproj.io/sync-options: Prune=false` and `argocd.argoproj.io/compare-options: IgnoreExtraneous`. Otherwise ESO copies ArgoCD's `app.kubernetes.io/instance` label onto the Secret, and auto-prune deletes it.

- Only hand-applied Secret: `external-secrets/bitwarden-cli` (API key + master password of the read-only `k8s` Vaultwarden account).
- The bridge needs HTTPS: it reaches Vaultwarden at `https://bitwarden.halo.fabseit.net`, pinned to `192.168.8.30` via `hostAliases` (no DNS dependency — Pi-hole's own secret comes from ESO).
- `bw serve` has no auth; the NetworkPolicy allowing only ESO pods is load-bearing.
- DR order: Longhorn → hand-apply `cloudflare-api-token-secret` (+ `hetzner-s3-credentials` if restoring from S3) → restore `bitwarden-pvc` → apply bootstrap Secret → ESO fills the rest.
- Controller-generated secrets (cert-manager TLS + ACME key, webhook certs, Helm/Prometheus/ArgoCD internals) are deliberately not in Vaultwarden.

| Secret | Namespace | Purpose |
|--------|-----------|---------|
| `bitwarden-cli` | `external-secrets` | Bootstrap: Vaultwarden login for the ESO bridge (hand-applied) |
| `regcred` | `halo` | Image pull secret |
| `local-fabseit-net-prod-tls` | `halo` | Wildcard TLS cert (cert-manager) |
| `cloudflare-api-token-secret` | `cert-manager` | Cloudflare DNS-01 token |
| `hetzner-s3-credentials` | `longhorn-system` | S3 backup credentials |
| `alertmanager-notifications` | `monitoring` | Discord webhook + healthchecks.io ping URL for Alertmanager |
| `claude-session` | `claude-sessions` | GitHub App ID, installation ID and private key (base64) for Claude sessions |
| `oauth2-proxy-htpasswd` | `oauth2-proxy` | htpasswd for the oauth2-proxy login (Longhorn UI); Vaultwarden item `longhorn-system/longhorn-ui-auth` |
| `oauth2-proxy-cookie-secret` | `oauth2-proxy` | Session cookie key, generated once by an ESO `Password` generator (not in Vaultwarden; losing it only forces a new login) |
| `tailscale-auth` | `halo` | Headscale subnet router auth key (`TS_AUTHKEY` from Vaultwarden; tailscale writes its state keys into the same Secret) |

---

## Notable Design Decisions

- **Recreate strategy everywhere**: Forced by RWO Longhorn PVCs. Expect a brief downtime on redeploy.
- **Zigbee over TCP**: The ConBee II USB stick is physically attached to one node (label `homeassistant=true`). Only the tiny `zigbee-bridge` pod (`apps/homeassistant/manifests/zigbee-bridge.yaml`) is pinned there; HA itself can move. The bridge serves one client at a time and has no TCP probes, since a probe would take the stick away from ZHA. Zigbee still goes down when that node is down.
- **FritzBox as DNS relay (not direct Pi-hole)**: Allows transparent fallback to public DNS if Pi-hole is unreachable, without requiring clients to be reconfigured. Rebind protection exception for `fabseit.net` is required.
- **Headscale `override_local_dns: true`**: With `false`, split DNS rules are silently ignored on most client OSes. The global `9.9.9.9` fallback ensures public DNS still works when away from home.
- **Two VPN options**: WireGuard (full tunnel, routes DNS to Pi-hole via DNAT) and Headscale/Tailscale (overlay, uses split DNS + subnet routing). WireGuard is the simpler/more reliable option for full tunnel access; Headscale is preferred for selective routing.
- **ArgoCD prune disabled**: Prevents accidental deletion of resources when manifests are temporarily removed or reorganised.

---

## Keeping the Architecture Diagrams Current

`apps/architecture/` serves the cluster diagrams at `architecture.halo.fabseit.net`. **Whenever a change affects topology, update the diagrams in the same change** — adding/removing/renaming an app, a new database/Redis/sidecar, ingress hosts, LoadBalancer IPs, DNS/VPN/TLS setup, storage or backup targets, or ArgoCD/infra components. Version bumps and resource tweaks do not need an update.

Both the JSON source and the rendered HTML are committed (ArgoCD serves the HTML via ConfigMaps; the JSON is what gets edited):

| Change area | Source (`apps/architecture/source/`) | Rendered page (`apps/architecture/manifests/site/`) |
|---|---|---|
| App added/removed, high-level flow | `homecluster.architecture.json` (incl. the "Apps" card) | `homecluster-architecture.html` |
| HA, Immich, Paperless, Vaultwarden, Samba | `apps-home-media.architecture.json` | `apps-home-media.html` |
| n8n, Dober dan, Homepage, Uptime Kuma, Speedtest | `apps-tools.architecture.json` | `apps-tools.html` |
| DNS, VPN, IPs, certs, DDClient | `network.architecture.json` | `network.html` |
| ArgoCD, Longhorn, backups, monitoring | `platform.architecture.json` | `platform.html` |

Steps:
1. Edit the affected JSON. Keep external things (FritzBox, Cloudflare, GitHub, NFS, S3, clients) outside the `k3s cluster` boundary — boundaries are bounding boxes, so place external nodes so the box does not cover them.
2. Re-render with the Archify skill (`~/.claude/skills/archify`); it must pass `--quality showcase`:
   `~/.nvm/versions/node/v24.22.2/bin/node bin/archify.mjs deliver architecture <source>.json <page>.html --quality showcase`
   (The user's zsh `node` is a broken nvm lazy-load function — call the binary by full path.) A failed delivery leaves the old HTML untouched; fix the diagnosed node/label and rerun.
3. Commit JSON and HTML together. Kustomize hashes the ConfigMap names, so the pod rolls automatically.

Adding a new page/tab also requires: a link + `pages` entry in `manifests/site/index.html`, a `configMapGenerator` entry in `manifests/kustomization.yaml`, and a matching `projected.sources` entry in `manifests/deployment.yaml`. Each page must stay under 1 MiB (ConfigMap limit). Details in `apps/architecture/README.md`.
