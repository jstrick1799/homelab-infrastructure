# Homelab Infrastructure & Architecture

A self-hosted, containerized home lab running on **Proxmox VE** and **Ubuntu Server**, engineered for zero-trust remote access, defense-in-depth network isolation, hardware-accelerated media streaming, automated monitoring/alerting, and disaster recovery.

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
            Docker --> Homarr["Homarr 1.0+ (:7575)"]
            Docker --> Beszel["Beszel Hub & Agent (:8090)"]
            Docker --> Kuma["Uptime Kuma (:3001)"]
            Docker --> Watchtower["Watchtower (Monitor-Only)"]
            Docker --> Jellyfin["Jellyfin (:8096)"]
            Docker --> Pihole["Pi-hole DNS (:53 / :8080)"]
        end
        iGPU["Intel Integrated Graphics"] -->|PCIe Passthrough /dev/dri| Jellyfin
        Backup["VZDump Snapshots (ZSTD)"] -->|Weekly Retention| Storage["Secondary Storage Pool"]
    end

    Beszel -->|Resource & Disk Alerts| Discord["Discord Push Webhooks"]
    Kuma -->|Downtime Alerts| Discord
    Watchtower -->|Image Update Alerts| Discord
```

## Key Engineering Highlights

* **Defense-in-Depth Networking:**
  * Host-level `ufw` configured with default-deny incoming policies, restricting SSH and management ports strictly to the local LAN subnet and `tailscale0` VPN interface.
  * Mitigated Docker's automatic `iptables` firewall bypass by explicitly binding admin container ports (`Portainer`, `Homarr`, `Beszel`, `Uptime Kuma`) to specific LAN and Tailscale interfaces rather than `0.0.0.0`.
  * Configured a `systemd` unit override (`After=tailscaled.service`) so Docker daemon startup waits for VPN interface initialization on reboot.
* **Hardware-Accelerated Media Pipeline (Intel QSV):**
  * Enabled `intel_iommu=on` and VFIO kernel modules on Proxmox to pass the host Intel iGPU directly into the Ubuntu VM (`/dev/dri`).
  * Isolated Jellyfin's transcode scratch directory onto secondary high-capacity storage to protect the root OS volume from I/O saturation and disk exhaustion.
* **Observability, Alerting & Lifecycle Automation:**
  * Deployed **Uptime Kuma** for endpoint availability checks and **Beszel** for real-time host and per-container CPU, RAM, and disk utilization metrics, feeding real-time push alerts into **Discord** via webhooks.
  * Configured **Watchtower** in monitor-only mode (`WATCHTOWER_MONITOR_ONLY=true`) alongside Ubuntu `unattended-upgrades` to automate OS security patching while keeping container updates controlled.
  * Configured scheduled Proxmox `VZDump` ZSTD snapshots with rolling retention (`Keep Last: 1`), excluding bulk media virtual disks to keep recovery snapshots compact and fast.

## Repository Structure

```text
homelab-infrastructure/
├── .gitignore                 # Excludes local .env secrets and persistent data
├── .env.example               # Environment variable template
├── README.md                  # Architecture and design documentation
└── stacks/
    ├── beszel/
    │   └── docker-compose.yml # Lightweight resource & container telemetry
    ├── homarr/
    │   └── docker-compose.yml # Centralized service dashboard (v1.0+)
    ├── jellyfin/
    │   └── docker-compose.yml # Media server with Intel Quick Sync (/dev/dri)
    ├── pihole/
    │   └── docker-compose.yml # Network-wide DNS sinkhole
    ├── uptime-kuma/
    │   └── docker-compose.yml # Self-hosted uptime monitoring
    └── watchtower/
        └── docker-compose.yml # Monitor-only Docker image update notifier
```
