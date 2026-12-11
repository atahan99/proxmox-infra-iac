# Homelab platform as code

[![ci](https://github.com/atahan99/proxmox-infra-iac/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/atahan99/proxmox-infra-iac/actions/workflows/ci.yml)

My homelab, built from this repo with OpenTofu, Ansible and Docker Compose. One Intel N150 mini PC runs
Proxmox VE with 10 LXCs, a Home Assistant VM and 36 Compose stacks. A rebuild from a blank NVMe takes
about 3 hours, most of it unattended, with the data reattached from a separate USB disk or restored from PBS.

## What to look at

- OpenTofu never gets root. It plans with a read-only token and applies with one that can't touch users,
  ACLs, storage or node settings. The root-only steps go through Ansible over SSH
  ([security.md](docs/security.md#privileges), [ADR 3](docs/adr/3-root-only-steps-in-ansible.md)).
- Plex on TCP 32400 is the one port open to the internet. Everything else is LAN or Tailscale only, behind
  Authelia SSO with 2FA. Apps that trust Authelia's identity headers get their own network that only
  Traefik joins ([security.md](docs/security.md#access), [ADR 6](docs/adr/6-private-access-and-sso.md)).
- GitHub holds no credentials for the server. The `deploy` branch moves only after CI passed on that exact
  commit on `main`, and Dockhand on the server pulls it
  ([ADR 4](docs/adr/4-pull-based-deploys.md), [release.yml](.github/workflows/release.yml)).
- CI renders every Compose stack and fails on an image without a digest, `privileged`, host network or
  PID, `SYS_ADMIN`-class capabilities, or a Docker socket mount outside an allowlist
  ([stacks/check.sh](stacks/check.sh)).
- Images are pinned by digest and actions by SHA, and CI checks the gitleaks and Trivy downloads against
  their checksums. Renovate auto-merges green updates, except for the images that can take over a host:
  Traefik, Authelia, Dockhand, Hawser, the socket proxy, code-server and everything on the privileged
  docker-hw ([ADR 11](docs/adr/11-auto-merge-boundary.md), [renovate.json5](.github/renovate.json5)).
- No secret is in the repo. `homelab.env` holds `pass://` references that resolve from a Proton Pass vault
  for one command at a time. OpenTofu state is committed encrypted, `make lint` fails on a plaintext one,
  and gitleaks scans the full history ([ADR 1](docs/adr/1-opentofu-encrypted-state.md),
  [ADR 2](docs/adr/2-secrets-and-site-values.md), [providers.tf](tofu/providers.tf)).
- DNS fails over from an LXC to a Raspberry Pi through a keepalived VIP. Gatus on that Pi alerts through
  ntfy.sh when the server itself is down ([services.md](docs/services.md),
  [architecture.md](docs/architecture.md#logs-and-alerts)).

## How it works

```mermaid
flowchart TB
  subgraph Cloud["Internet: the server only connects out"]
    GH["GitHub<br/>repo, CI, Renovate"]
    PP["Proton Pass<br/>Homelab vault"]
  end
  Mac["Mac<br/>make host / guests / config / apps / release"]
  Phone["Phone or laptop away"]
  subgraph LAN["LAN"]
    Router["OpenWrt<br/>DHCP reservations"]
    RPi["RPi3<br/>AdGuard replica, Gatus"]
    subgraph PVE["Proxmox host .107"]
      HW["CT 104 docker-hw<br/>Frigate, Immich"]
      APPS["CT 109 docker-apps<br/>Traefik, Authelia, Dockhand, apps"]
      OTHER["nas, plex, kasm, tailscale,<br/>adguard-primary, pbs, security, meshmon"]
      HAOS["VM 102 HAOS"]
    end
  end
  Mac -- "git push" --> GH
  Mac -- "secrets at deploy time" --> PP
  Mac -- "SSH + Proxmox API" --> PVE
  APPS -- "Dockhand pulls the deploy branch" --> GH
  APPS -- "Hawser agent" --> HW
  Phone -- "Tailscale" --> OTHER
```

OpenTofu creates the guests through the Proxmox API. Ansible configures the host and every guest: SSH,
updates, storage mounts, passthrough, Docker, and the services that run outside Docker (AdGuard Home,
Tailscale, Samba, Plex, PBS, Kasm, ClamAV, MeshMonitor). Traefik routes the apps under one wildcard
Let's Encrypt certificate (Cloudflare DNS-01).

Apps ship like this:

1. Renovate opens a PR for an update. Images are pinned by digest.
2. CI lints everything, validates OpenTofu and the Home Assistant config, scans for secrets and
   misconfigurations, and runs the Compose checks.
3. When CI passes on a commit on `main`, the release workflow fast-forwards `deploy` to it. Its deploy key
   is readable only by jobs on `main`. `make release` does the same by hand.
4. Dockhand checks `deploy` every 5 minutes and deploys the stacks that changed, on docker-apps directly
   and on docker-hw through Hawser over TLS.

Prometheus, Grafana, Loki and Alloy collect metrics and logs, and alerts go to ntfy. PBS backs up the
guests. Photos, recordings, media and Forgejo repos live on the USB disk and survive an NVMe reinstall.
All backups are local: there is no off-site copy, and the recovery point is up to 3 days.

| Hardware | What it does |
|---|---|
| GMKtec NucBox G3 Plus: Intel N150, 32 GB RAM | The Proxmox VE host |
| Samsung 980 1 TB NVMe | Proxmox, the guests' disks, app data |
| Seagate Expansion 5 TB USB HDD | Photos, camera recordings, media, Forgejo repositories, PBS datastore |
| Google Coral USB Accelerator (Edge TPU) | Frigate's object detection |
| Logitech C920 HD Pro webcam | A Frigate camera, with its audio through MediaMTX |

| Guests | Docker | Exposed to the internet | Rebuild |
|---|---|---|---|
| 10 LXCs, 1 VM | 36 stacks | Plex only | ~3 h |

## Getting started

First the tools (Homebrew, `pip install -r requirements-ci.txt`, the Ansible collections), the vault token
and the SSH key from [workstation.md](docs/runbooks/workstation.md). Then:

```bash
cp homelab.env.example homelab.env   # fill in your values
make init ENV=lab && make lint
```

A full rebuild is in [install.md](docs/runbooks/install.md).

## Commands

| Command | What |
|---|---|
| `make lint` | Everything CI runs, plus the leak check against your `homelab.env` |
| `make init ENV=...` | `tofu init` and workspace |
| `make plan ENV=...` | `tofu plan` with the read-only token |
| `make guests ENV=...` | `tofu apply`, then the root-only container config |
| `make apply` / `make destroy ENV=...` | OpenTofu only |
| `make host-check` / `make host CONFIRM=yes` | Host baseline: dry run / apply |
| `make devices-check ENV=...` | Dry run of the root-only container config |
| `make config-check` / `make config ENV=...` | Guest roles: dry run / apply |
| `make apps ENV=...` | Docker engines, stack secrets, core stacks, Dockhand setup |
| `make release` | Move `deploy` to `origin/main`, only if CI on that commit is green |
| `make ha-check` / `make ha-deploy` | Home Assistant config: check / check, deploy and restart |
| `make gatus-deploy` | Gatus config to the RPi3 (it alerts through ntfy.sh when the server is down) |
| `make leak-check` | No LAN address, and no plain `homelab.env` value, in a tracked file (part of `make lint`) |
| `make login` | Log `pass-cli` in again from the macOS Keychain (other targets do it themselves) |
| `make pin-kernel VERSION=...` / `make unpin-kernel` | When a new kernel breaks passthrough |

`ENV` defaults to `lab` (`ENV ?= lab`): the throwaway CT 990, plus the real Proxmox host, since there is
only one. So `make host` needs `CONFIRM=yes` whatever `ENV` is. Real runs need `ENV=prod`; `apply`,
`guests` and `destroy` with it also need `CONFIRM=yes`.

## Documentation

| Doc | Covers |
|---|---|
| [Architecture](docs/architecture.md) | Guests, layers, config flow, requests, deploys, schedules, logs and alerts |
| [Security](docs/security.md) | Access and privilege model, secrets, credentials, scanning, accepted trade-offs |
| [Services](docs/services.md) | Docker stacks per host, Dockhand, stack conventions, DNS |
| [Host baseline](docs/host-baseline.md) | What `pve_host` does to Proxmox, and why |
| [Home Assistant](docs/home-assistant-as-code.md) | The HA VM as code, secrets, backups, updates |
| [Decision records](docs/adr/README.md) | Why it's built this way, and what each choice costs |
| [Workstation](docs/runbooks/workstation.md) | Setting up the Mac that runs everything |
| [Credentials](docs/runbooks/credentials.md) | Every vault item and field, creating and rotating them |
| [Lab testing](docs/runbooks/lab-testing.md) | Dry runs against the server and the throwaway CT 990 |
| [Release](docs/runbooks/release.md) | Shipping a change, checks, rollback |
| [Install](docs/runbooks/install.md) | Full rebuild, first logins, verification, restore from PBS |

## Trade-offs

One node, one flat LAN, no off-site backup, a privileged container for the Coral and webcam, the vault needed for a
rebuild, self-signed Proxmox certificates not verified. Reasons in
[security.md](docs/security.md#accepted-trade-offs).

## Tech stack

Proxmox VE, OpenTofu, Ansible, Docker Compose with Dockhand, GitHub Actions, Renovate, Proton Pass,
Traefik, Authelia, Tailscale, AdGuard Home, and Prometheus, Grafana and Loki for monitoring.

<details>
<summary>Every tool and app</summary>

<table>
<tr><th colspan="6" align="left">Platform and IaC</th></tr>
<tr><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proxmox-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proxmox.svg" alt="Proxmox VE" width="32" height="32"></picture><br><a href="https://www.proxmox.com/en/products/proxmox-virtual-environment/overview">Proxmox VE</a><br><sub>Type-1 Hypervisor</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/opentofu.svg" alt="OpenTofu" width="32" height="32"><br><a href="https://opentofu.org">OpenTofu</a><br><sub>Infrastructure as Code (Guests)</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/ansible-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/ansible.svg" alt="Ansible" width="32" height="32"></picture><br><a href="https://www.ansible.com">Ansible</a><br><sub>Configuration Management</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/debian-linux.svg" alt="Debian" width="32" height="32"><br><a href="https://www.debian.org">Debian</a><br><sub>Linux Distribution (LXCs)</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/ubuntu.svg" alt="Ubuntu" width="32" height="32"><br><a href="https://ubuntu.com">Ubuntu</a><br><sub>Linux Distribution (Plex LXC)</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/docker.svg" alt="Docker" width="32" height="32"><br><a href="https://www.docker.com">Docker</a><br><sub>Container Runtime</sub></td></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/dockhand.png" alt="Dockhand" width="32" height="32"><br><a href="https://dockhand.pro">Dockhand</a><br><sub>Docker Manager, GitOps</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/dockhand.png" alt="Hawser" width="32" height="32"><br><a href="https://github.com/Finsys/hawser">Hawser</a><br><sub>Remote Docker Agent (Dockhand)</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/home-assistant.svg" alt="Home Assistant" width="32" height="32"><br><a href="https://www.home-assistant.io">Home Assistant</a><br><sub>Home Automation Platform</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proxmox-backup-server-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proxmox-backup-server.svg" alt="Proxmox Backup Server" width="32" height="32"></picture><br><a href="https://www.proxmox.com/en/products/proxmox-backup-server/overview">Proxmox Backup Server</a><br><sub>Backup Server (Guests)</sub></td></tr>
<tr><th colspan="6" align="left">CI, Updates and Secrets</th></tr>
<tr><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://svgl.app/library/github_dark.svg"><img src="https://svgl.app/library/github_light.svg" alt="GitHub" width="32" height="32"></picture><br><a href="https://github.com">GitHub</a><br><sub>Git Hosting</sub></td><td align="center" width="16%"><img src="https://cdn.simpleicons.org/githubactions" alt="GitHub Actions" width="32" height="32"><br><a href="https://github.com/features/actions">GitHub Actions</a><br><sub>CI Pipelines (Checks Only)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/renovate.svg" alt="Renovate" width="32" height="32"><br><a href="https://docs.renovatebot.com">Renovate</a><br><sub>Automated Dependency Updates</sub></td><td align="center" width="16%"><img src="https://github.com/gitleaks.png?size=40" alt="Gitleaks" width="32" height="32"><br><a href="https://gitleaks.io">Gitleaks</a><br><sub>Secret Scanner</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/trivy.png" alt="Trivy" width="32" height="32"><br><a href="https://github.com/aquasecurity/trivy">Trivy</a><br><sub>Security Scanner (Misconfigurations)</sub></td><td align="center" width="16%"><img src="https://cdn.simpleicons.org/yaml" alt="yamllint" width="32" height="32"><br><a href="https://github.com/adrienverge/yamllint">yamllint</a><br><sub>YAML Linter</sub></td></tr>
<tr><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/ansible-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/ansible.svg" alt="ansible-lint" width="32" height="32"></picture><br><a href="https://ansible.readthedocs.io/projects/lint/">ansible-lint</a><br><sub>Ansible Linter</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proton-pass.svg" alt="Proton Pass" width="32" height="32"><br><a href="https://proton.me/pass">Proton Pass</a><br><sub>Password Manager (Secrets Vault)</sub></td></tr>
<tr><th colspan="6" align="left">Network and Security</th></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/traefik.svg" alt="Traefik" width="32" height="32"><br><a href="https://traefik.io/traefik">Traefik</a><br><sub>Reverse Proxy (TLS)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/authelia.svg" alt="Authelia" width="32" height="32"><br><a href="https://www.authelia.com">Authelia</a><br><sub>Identity Provider, SSO (2FA)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/lets-encrypt.svg" alt="Let's Encrypt" width="32" height="32"><br><a href="https://letsencrypt.org">Let's Encrypt</a><br><sub>Certificate Authority (Wildcard)</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/cloudflare.svg" alt="Cloudflare" width="32" height="32"><br><a href="https://www.cloudflare.com">Cloudflare</a><br><sub>DNS Provider (ACME Challenge)</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/tailscale-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/tailscale.svg" alt="Tailscale" width="32" height="32"></picture><br><a href="https://tailscale.com">Tailscale</a><br><sub>Zero-Trust Mesh VPN</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/adguard-home.svg" alt="AdGuard Home" width="32" height="32"><br><a href="https://adguard.com/en/adguard-home/overview.html">AdGuard Home</a><br><sub>DNS Server, Ad Blocker</sub></td></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/keepalived.png" alt="keepalived" width="32" height="32"><br><a href="https://www.keepalived.org">keepalived</a><br><sub>High Availability (DNS VIP)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/gluetun.svg" alt="Gluetun" width="32" height="32"><br><a href="https://github.com/qdm12/gluetun">Gluetun</a><br><sub>VPN Client Container</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/docker.svg" alt="Socket Proxy" width="32" height="32"><br><a href="https://github.com/wollomatic/socket-proxy">Socket Proxy</a><br><sub>Docker API Proxy (Read-Only)</sub></td><td align="center" width="16%"><img src="https://github.com/Cisco-Talos.png?size=40" alt="ClamAV" width="32" height="32"><br><a href="https://www.clamav.net">ClamAV</a><br><sub>Antivirus Engine (USB Disk)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/samba-server.svg" alt="Samba" width="32" height="32"><br><a href="https://www.samba.org">Samba</a><br><sub>SMB File Server</sub></td></tr>
<tr><th colspan="6" align="left">Monitoring and Alerts</th></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/prometheus.svg" alt="Prometheus" width="32" height="32"><br><a href="https://prometheus.io">Prometheus</a><br><sub>Metrics Database</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/grafana.svg" alt="Grafana" width="32" height="32"><br><a href="https://grafana.com/oss/grafana/">Grafana</a><br><sub>Observability Dashboards, Alerts</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/loki.svg" alt="Loki" width="32" height="32"><br><a href="https://grafana.com/oss/loki/">Loki</a><br><sub>Log Aggregation (30 Days)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/alloy.svg" alt="Alloy" width="32" height="32"><br><a href="https://grafana.com/oss/alloy-opentelemetry-collector/">Alloy</a><br><sub>Telemetry Collector</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/beszel-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/beszel.svg" alt="Beszel" width="32" height="32"></picture><br><a href="https://beszel.dev">Beszel</a><br><sub>Server Monitoring</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/dozzle.svg" alt="Dozzle" width="32" height="32"><br><a href="https://dozzle.dev">Dozzle</a><br><sub>Container Log Viewer</sub></td></tr>
<tr><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/scrutiny-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/scrutiny.svg" alt="Scrutiny" width="32" height="32"></picture><br><a href="https://github.com/AnalogJ/scrutiny">Scrutiny</a><br><sub>S.M.A.R.T. Disk Monitoring</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/speedtest-tracker.png" alt="Speedtest Tracker" width="32" height="32"><br><a href="https://github.com/alexjustesen/speedtest-tracker">Speedtest Tracker</a><br><sub>Internet Speed Monitoring (ISP and VPN)</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/librespeed-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/librespeed.svg" alt="LibreSpeed" width="32" height="32"></picture><br><a href="https://github.com/librespeed/speedtest">LibreSpeed</a><br><sub>Self-Hosted Speed Test (LAN)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/changedetection.svg" alt="changedetection.io" width="32" height="32"><br><a href="https://changedetection.io">changedetection.io</a><br><sub>Website Change Monitoring</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/ntfy.svg" alt="ntfy" width="32" height="32"><br><a href="https://ntfy.sh">ntfy</a><br><sub>Push Notification Server</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/homepage.png" alt="Homepage" width="32" height="32"><br><a href="https://gethomepage.dev">Homepage</a><br><sub>Service Dashboard</sub></td></tr>
<tr><th colspan="6" align="left">Media and Home</th></tr>
<tr><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/plex-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/plex.svg" alt="Plex" width="32" height="32"></picture><br><a href="https://www.plex.tv">Plex</a><br><sub>Media Server</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/tautulli.svg" alt="Tautulli" width="32" height="32"><br><a href="https://tautulli.com">Tautulli</a><br><sub>Plex Monitoring</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/calibre-web.svg" alt="Calibre-Web Automated" width="32" height="32"><br><a href="https://github.com/crocodilestick/Calibre-Web-Automated">Calibre-Web Automated</a><br><sub>E-Book Library</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/metube.svg" alt="MeTube" width="32" height="32"><br><a href="https://github.com/alexta69/metube">MeTube</a><br><sub>yt-dlp Web UI</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/qbittorrent.svg" alt="qBittorrent" width="32" height="32"><br><a href="https://www.qbittorrent.org">qBittorrent</a><br><sub>BitTorrent Client</sub></td><td align="center" width="16%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/frigate-light.svg"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/frigate.svg" alt="Frigate" width="32" height="32"></picture><br><a href="https://frigate.video">Frigate</a><br><sub>AI Camera NVR</sub></td></tr>
<tr><td align="center" width="16%"><img src="https://github.com/bluenviron.png?size=40" alt="MediaMTX" width="32" height="32"><br><a href="https://github.com/bluenviron/mediamtx">MediaMTX</a><br><sub>Media Streaming Server (Frigate Audio)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/immich.svg" alt="Immich" width="32" height="32"><br><a href="https://immich.app">Immich</a><br><sub>Photo and Video Library</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/kasm-workspaces.svg" alt="Kasm Workspaces" width="32" height="32"><br><a href="https://kasm.com">Kasm Workspaces</a><br><sub>Containerized Desktops (VDI)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/meshtastic.png" alt="MeshMonitor" width="32" height="32"><br><a href="https://meshmonitor.org">MeshMonitor</a><br><sub>Meshtastic Monitor + MQTT Broker (433/868 MHz)</sub></td></tr>
<tr><th colspan="6" align="left">Productivity and Tools</th></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/mealie.svg" alt="Mealie" width="32" height="32"><br><a href="https://mealie.io">Mealie</a><br><sub>Recipe Manager</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/freshrss.svg" alt="FreshRSS" width="32" height="32"><br><a href="https://freshrss.org">FreshRSS</a><br><sub>RSS Reader</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/wallos.png" alt="Wallos" width="32" height="32"><br><a href="https://wallosapp.com">Wallos</a><br><sub>Subscription Tracker</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/vikunja.svg" alt="Vikunja" width="32" height="32"><br><a href="https://vikunja.io">Vikunja</a><br><sub>Task Manager</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/memos.svg" alt="Memos" width="32" height="32"><br><a href="https://usememos.com">Memos</a><br><sub>Note-Taking</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/linkding.svg" alt="linkding" width="32" height="32"><br><a href="https://linkding.link">linkding</a><br><sub>Bookmark Manager</sub></td></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/convertx.png" alt="ConvertX" width="32" height="32"><br><a href="https://github.com/C4illin/ConvertX">ConvertX</a><br><sub>File Converter</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/stirling-pdf.svg" alt="Stirling-PDF" width="32" height="32"><br><a href="https://www.stirlingpdf.com">Stirling-PDF</a><br><sub>PDF Toolkit</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/excalidraw.svg" alt="Excalidraw" width="32" height="32"><br><a href="https://excalidraw.com">Excalidraw</a><br><sub>Whiteboard</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/searxng.svg" alt="SearXNG" width="32" height="32"><br><a href="https://docs.searxng.org">SearXNG</a><br><sub>Private Metasearch Engine</sub></td><td align="center" width="16%"><img src="https://svgl.app/library/vscode.svg" alt="code-server" width="32" height="32"><br><a href="https://github.com/coder/code-server">code-server</a><br><sub>Web IDE (VS Code)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/forgejo.svg" alt="Forgejo" width="32" height="32"><br><a href="https://forgejo.org">Forgejo</a><br><sub>Git Forge (GitHub Mirror)</sub></td></tr>
<tr><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/filebrowser-quantum.svg" alt="File Browser Quantum" width="32" height="32"><br><a href="https://github.com/gtsteffaniak/filebrowser">File Browser Quantum</a><br><sub>Web File Manager</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/syncthing.svg" alt="Syncthing" width="32" height="32"><br><a href="https://syncthing.net">Syncthing</a><br><sub>P2P File Sync</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/rustdesk.svg" alt="RustDesk" width="32" height="32"><br><a href="https://rustdesk.com">RustDesk</a><br><sub>Remote Desktop Relay</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/gitea-mirror.png" alt="Gitea Mirror" width="32" height="32"><br><a href="https://github.com/RayLabsHQ/gitea-mirror">Gitea Mirror</a><br><sub>Repository Mirroring (GitHub to Forgejo)</sub></td></tr>
<tr><th colspan="6" align="left">Databases</th></tr>
<tr><td align="center" width="16%"><img src="https://svgl.app/library/postgresql.svg" alt="PostgreSQL" width="32" height="32"><br><a href="https://www.postgresql.org">PostgreSQL</a><br><sub>Relational Database (Immich)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/valkey.svg" alt="Valkey" width="32" height="32"><br><a href="https://valkey.io">Valkey</a><br><sub>In-Memory Data Store (Immich)</sub></td><td align="center" width="16%"><img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/influxdb.svg" alt="InfluxDB" width="32" height="32"><br><a href="https://www.influxdata.com">InfluxDB</a><br><sub>Time-Series Database (Scrutiny)</sub></td></tr>
</table>

</details>

## License

MIT, see [LICENSE](LICENSE).
