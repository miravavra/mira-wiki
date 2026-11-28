# Výpis stavu Proxmoxu (pve) přes MCP API

> Source: Proxmox MCP API (read-only výpis uzlu pve)
> Collected: 2026-11-28
> Published: 2026-11-28

## Health overview — `pve`

- **Node**: uptime 2d 4h 36m, CPU 3%, Mem 6.4 GB/7.7 GB, RootFS 25.5 GB/67.8 GB, load 0.03, 0.11, 0.09
- **Guests**: 5 running, 0 stopped
- **Storage**: local 38% | local-lvm 35%
- **ZFS**: no pools

## Node `pve` Status

- **Uptime**: 2d 4h 49m
- **Kernel**: Linux 7.0.14-30-pve #1 SMP PREEMPT_DYNAMIC PMX 7.0.14-30 (2026-11-16T21:55Z)
- **PVE version**: pve-manager/9.3.1/4cbab754a7da645d
- **CPU**: Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz — 4 cores @ 2700.001 MHz
- **CPU usage**: 2.6%
- **Memory**: 6.4 GB / 7.7 GB
- **Swap**: 1.6 MB / 7.6 GB
- **Root FS**: 25.5 GB / 67.8 GB
- **Load avg**: 0.12, 0.11, 0.09

## Storage on `pve`

- **local-lvm** (lvmthin) — 49.6 GB/141.5 GB (35%) — content: images,rootdir
- **local** (dir) — 25.5 GB/67.8 GB (38%) — content: vztmpl,iso,backup

## Disks on `pve`

| Device | Type | Size | Model | Serial | Used | Health |
| --- | --- | --- | --- | --- | --- | --- |
| `/dev/sda` | SSD | 238.5 GB | Micron_1100_SATA_256GB | 1703157289D6 | bios boot | PASSED |

## Virtual Machines and Containers

- VM **100** `HomeAssistant` on `pve` — running — uptime: 2d 4h 36m, CPU: 1.3%, Mem: 2.6 GB/4.0 GB
- LXC **101** `nginxproxymanager` on `pve` — running — uptime: 2d 4h 36m, CPU: 0.1%, Mem: 129.8 MB/1.0 GB
- LXC **102** `Tailscale` on `pve` — running — uptime: 2d 4h 35m, CPU: 0.0%, Mem: 19.9 MB/128.0 MB
- LXC **103** `crm` on `pve` — running — uptime: 2d 4h 35m, CPU: 1.5%, Mem: 157.3 MB/768.0 MB
- LXC **105** `frigate` on `pve` — running — uptime: 2d 4h 35m, CPU: 1.2%, Mem: 1.3 GB/4.0 GB

## QEMU VM 100 `HomeAssistant`

- **Node**: `pve`
- **Status**: running
- **Uptime**: 2d 4h 50m
- **CPU**: 0.0% of 4 cores
- **Memory**: 2.6 GB / 4.0 GB
- **Disk read**: 1.2 GB
- **Disk write**: 1.7 GB
- **Network in**: 353.2 MB
- **Network out**: 136.2 MB
- **Guest agent**: enabled

## Snapshots for VM 100

- **current** — you are here (žádné další snapshoty)

## Backup jobs (`vzdump`) a zálohy na `local`

- No backup jobs configured.
- No backups on `local`.
