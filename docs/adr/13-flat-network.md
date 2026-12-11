# 13: One flat LAN, no VLANs or per-guest firewall

**Status.** Accepted (2026-12-11).

**Decision.** The host and every guest sit on one bridge in the home LAN. No VLANs, and no guest NIC has
the Proxmox firewall on.

**Why.** The switch and the access points can't carry VLAN tags, so segmenting the LAN means new hardware.
A per-guest firewall on the host needs none, but it was weighed and left out for now: nothing but Plex's
port is reachable from the internet ([ADR 6](6-private-access-and-sso.md)), the host firewall already
limits the Proxmox UI and SSH to the LAN and Tailscale, SSH is key-only everywhere, and the ports that
matter most (Hawser on docker-hw and kasm) want a token over TLS with a pinned certificate.

**Cost.** Any device on the LAN or the tailnet, and any container that gets taken over, can reach every
guest's ports. The one that matters is Hawser on the privileged docker-hw: its token is then all that
stands between that device and root on the host. The first step, if this changes, is the firewall on
docker-hw's NIC with Hawser and the agent ports open to docker-apps only.
