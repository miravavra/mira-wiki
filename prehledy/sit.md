# Přehled sítě

> Generuje agent z karet ve `wiki/homelab/`. Ručně neupravovat, změny patří do karet.

## Topologie

Žádná karta zatím neuvádí, kam je zařízení připojené (pole `pripojeni`), proto diagram nemá spojnice mezi síťovými prvky. Disk `offsite-4tb` není síťové zařízení a v diagramu chybí.

```mermaid
flowchart LR
    nas["nas<br/>QNAP TS-421<br/>10.0.0.20"]
    pve["pve<br/>Proxmox VE 9.3.1"]
    ha["home-assistant<br/>VM 100"]
    pve --> ha
```

## Zařízení

| Název | Druh | IP | MAC | Umístění | Připojení | Port |
|-------|------|----|-----|----------|-----------|------|
| [nas](../wiki/homelab/nas.md) | nas | 10.0.0.20 | | | | |
| [offsite-4tb](../wiki/homelab/offsite-4tb.md) | jine | | | Mírova práce | | |
| [pve](../wiki/homelab/pve.md) | server | | | | | |

## Služby

| Název | Platforma | Běží na | VMID | URL |
|-------|-----------|---------|------|-----|
| [home-assistant](../wiki/homelab/home-assistant.md) | vm | [pve](../wiki/homelab/pve.md) | 100 | |

## Vyřazené

| Název | Druh | Nahrazeno |
|-------|------|-----------|
