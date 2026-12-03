# Homelab Infrastructure & Architecture

A self-hosted, containerized home lab running on **Proxmox VE** and **Ubuntu Server**, engineered for zero-trust remote access, defense-in-depth network isolation, hardware-accelerated media streaming, and automated disaster recovery.

## Architecture Overview

```mermaid
graph TD
    Client["Remote / Local Client"] -->|Encrypted WireGuard| TS["Tailscale VPN (tailscale0)"]
    Client -->|Home LAN| FW["UFW Host Firewall"]
    TS --> FW
    FW --> Docker["Docker Engine (systemd-ordered)"]
    
    subgraph Proxmox ["Proxmox VE Hypervisor"]
        subgraph Ubuntu ["Ubuntu Server VM"]
            Docker --> Portainer["Portainer (:9443)"]
            Docker --> Homarr["Homarr (:7575)"]
            Docker --> Kuma["Uptime Kuma (:3001)"]
            Docker --> Jellyfin["Jellyfin (:8096)"]
            Docker --> Pihole["Pi-hole DNS (:53 / :8080)"]
        end
        iGPU["Intel Integrated Graphics"] -->|PCIe Passthrough /dev/dri| Jellyfin
        Backup["VZDump Snapshots (ZSTD)"] -->|Weekly Retention| Storage["Secondary Storage Pool"]
    end
```

## Key Engineering Highlights

* **Defense-in-Depth Networking:**
  * Host-level `ufw` configured with default-deny incoming policies, restricting SSH and management ports strictly to the local LAN subnet and `tailscale0` VPN interface.
  * Mitigated Docker's automatic `iptables` firewall bypass by explicitly binding admin container ports (`Portainer`, `Homarr`, `Uptime Kuma`) to specific LAN and Tailscale interfaces rather than `0.0.0.0`.
  * Configured a `systemd` unit override (`After=tailscaled.service`) so Docker daemon startup waits for VPN interface initialization on reboot.
* **Hardware-Accelerated Media Pipeline (Intel QSV):**
  * Enabled `intel_iommu=on` and VFIO kernel modules on Proxmox to pass the host Intel iGPU directly into the Ubuntu VM (`/dev/dri`).
  * Isolated Jellyfin's transcode scratch directory onto secondary high-capacity storage to protect the root OS volume from I/O saturation and disk exhaustion.
* **Automated Backups & High Availability:**
  * Configured scheduled Proxmox `VZDump` ZSTD snapshots with rolling retention (`Keep Last: 1`), excluding bulk media virtual disks to keep recovery snapshots compact and fast.
  * Masked `systemd` sleep, suspend, and hibernation targets across hypervisor and guest OS layers for 24/7 remote availability.
  * Enforced Docker JSON log rotation (`10m` max size, 3-file cap) to prevent unbounded log growth.

## Repository Structure

```text
homelab-infrastructure/
├── .gitignore                 # Excludes local .env secrets and persistent data
├── .env.example               # Environment variable template
├── README.md                  # Architecture and design documentation
└── stacks/
    ├── homarr/
    │   └── docker-compose.yml # Centralized service dashboard
    ├── jellyfin/
    │   └── docker-compose.yml # Media server with Intel Quick Sync (/dev/dri)
    ├── pihole/
    │   └── docker-compose.yml # Network-wide DNS sinkhole
    └── uptime-kuma/
        └── docker-compose.yml # Self-hosted uptime monitoring
```

## Quick Deployment

1. Clone this repository to your Docker host:
   ```bash
   git clone https://github.com<YOUR_GITHUB_USERNAME>/homelab-infrastructure.git
   cd homelab-infrastructure
   ```
2. Copy `.env.example` to `.env` and populate your environment-specific values:
   ```bash
   cp .env.example .env
   nano .env
   ```
3. Deploy any stack via Docker Compose or Portainer Stacks:
   ```bash
   docker compose --env-file .env -f stacks/jellyfin/docker-compose.yml up -d
   ```
