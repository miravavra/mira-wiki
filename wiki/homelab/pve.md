---
typ: zarizeni
druh: server
ip:
mac:
umisteni:
pripojeni:
port:
stav: provoz
---

# pve

> Sources: Proxmox MCP API, 2026-11-28
> Raw: [Výpis stavu Proxmoxu (pve) přes MCP API](../../raw/homelab/2026-11-28-proxmox-mcp-stav.md)
> Updated: 2026-11-28

## Přehled

Hlavní virtualizační server homelabu s Proxmox VE. Hostí Home Assistant (VM) a čtyři LXC kontejnery (`nginxproxymanager`, `Tailscale`, `crm`, `frigate`).

## Základní údaje

- Výrobce a model: (ověřit)
- CPU: `Intel(R) Core(TM) i5-6200U CPU @ 2.30GHz` (4 jádra)
- RAM: 7.7 GB (swap 7.6 GB)
- Disk: `/dev/sda` — SSD `Micron_1100_SATA_256GB`, 238.5 GB, S/N `1703157289D6`, SMART `PASSED`
- OS / firmware: `pve-manager/9.3.1/4cbab754a7da645d`, kernel `Linux 7.0.14-30-pve`
- Úložiště: `local` (`dir`, 67.8 GB — `vztmpl,iso,backup`), `local-lvm` (`lvmthin`, 141.5 GB — `images,rootdir`), bez ZFS poolů
- Sériové číslo:
- Záruka do:

## Běžící hosté

| VMID | Typ | Název | RAM | Karta |
|---|---|---|---|---|
| 100 | VM | `HomeAssistant` | 4.0 GB | [home-assistant](home-assistant.md) |
| 101 | LXC | `nginxproxymanager` | 1.0 GB | |
| 102 | LXC | `Tailscale` | 128.0 MB | |
| 103 | LXC | `crm` | 768.0 MB | |
| 105 | LXC | `frigate` | 4.0 GB | |

## Přístup

- Web: (ověřit)
- SSH: (ověřit)
- MCP: dostupné read-only API nástroje serveru `proxmox`
- Hesla: KeePassXC: (ověřit)

## Záloha

Podle výpisu z Proxmox MCP API nejsou v Proxmoxu nastavené žádné `vzdump` úlohy a na úložišti `local` neleží žádné zálohy (ověřit, jestli zálohování neběží jinudy).

## Obnova

Zatím nezdokumentováno.

## Související

- [home-assistant](home-assistant.md)
- [nas](nas.md)
