---
typ: sluzba
platforma: vm
bezi_na: pve
vmid: 100
url:
stav: provoz
---

# home-assistant

> Sources: Proxmox MCP API, 2026-11-28; Míra (vlastní poznámka), 2026-11-19
> Raw: [Výpis stavu Proxmoxu (pve) přes MCP API](../../raw/homelab/2026-11-28-proxmox-mcp-stav.md); [Shelly vs. Sonoff a ovládání kotle](../../raw/homelab/2026-11-19-shelly-vs-sonoff-termostat-kotel.md)
> Updated: 2026-11-28

## Přehled

Systém chytré domácnosti běžící jako QEMU VM 100 (`HomeAssistant`) na serveru [pve](pve.md). Používá Zigbee2MQTT.

## Technické parametry

- Hostitel: [pve](pve.md), VMID 100 (`HomeAssistant`)
- Prostředky: 4 jádra CPU, 4.0 GB RAM
- QEMU Guest Agent: povolen (`enabled`)

## Přístup

- URL: (ověřit)
- Hesla: KeePassXC: (ověřit)

## Data a záloha

- Kde leží data: virtuální disk na úložišti `local-lvm` na [pve](pve.md) (ověřit)
- Co se zálohuje, kam a jak často: v Proxmoxu nejsou podle výpisu z MCP API žádné `vzdump` úlohy ani snapshoty VM 100 (ověřit interní zálohy Home Assistantu)
- Klíč k záloze (pokud je): KeePassXC: (ověřit)

## Závislosti

- Závisí na: [pve](pve.md)
- Závisí na ní: automatizace domácnosti, [ovládání kotle a vytápění](ovladani-kotle-home-assistant.md)

## Obnova

Zatím nezdokumentováno.

## Související

- [pve](pve.md)
- [Ovládání kotle a vytápění přes Home Assistant](ovladani-kotle-home-assistant.md)
- [Chytrý termostat a ovládání kotle](../projekty/2026-termostat.md)
