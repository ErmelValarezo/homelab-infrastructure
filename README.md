# Homelab Infrastructure

Documentation and sanitized configuration files for a self-hosted **Proxmox VE** bare-metal homelab designed to practice Linux administration, container orchestration, Active Directory, and secure remote networking.

## Architecture Overview

The hypervisor runs on dedicated bare-metal hardware with a static LAN reservation and segments workloads across isolated virtual machines:

| VM ID | Hostname | OS | Role & Core Services |
| :--- | :--- | :--- | :--- |
| 100 | `docker-cloud` | Ubuntu Server 24.04 LTS | Docker Compose (Nextcloud, MariaDB, Redis), AdGuard Home DNS, Tailscale |
| 101 | `mc-server` | Ubuntu Server 24.04 LTS | Modded Fabric game server, JVM memory tuning, Spark profiling, Playit.gg tunnel |
| 102 | `windows-server` | Windows Server | Active Directory Domain Services (AD DS), DNS, OUs, GPO lab |

## Networking & Remote Access

- **Zero-Trust Remote Access:** Remote administration and private cloud sync run over a **Tailscale** mesh VPN rather than exposing SSH (`22`) or management web UIs directly to the public internet.
- **Local DNS Filtering:** **AdGuard Home** handles internal DNS resolution and network-wide ad/tracker filtering.
- **Isolated Public Tunnels:** Publicly reachable game traffic is isolated on `mc-server` using reverse tunneling instead of opening router ports directly to the LAN.

## Repository Structure

- `docker/cloud-stack/` — Sanitized Docker Compose definition and `.env.example` template for Nextcloud + MariaDB + Redis.
- `docs/host-tuning.md` — Kernel, GRUB, and `systemd-logind` tuning notes for headless bare-metal Proxmox stability.

## Deployment (Cloud Stack)

On an Ubuntu Server host with Docker and Docker Compose v2 installed:

```bash
cd docker/cloud-stack
cp .env.example .env
nano .env   # Replace all CHANGE_ME placeholders with strong credentials
docker compose up -d