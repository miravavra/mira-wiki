---
typ: zarizeni
druh: nas
ip: 10.0.0.20
mac:
umisteni:
pripojeni:
port:
stav: provoz
---

# nas

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md); [NAS a offsite disk](../../raw/homelab/2026-11-02-poznamka-nas-a-offsite-disk.md)
> Updated: 2026-11-02

## Přehled

Síťové úložiště QNAP. Slouží jako cíl záloh: ve sdílené složce `Zaloha` leží stará záloha přenesená z externího disku (`2026-10-31_stare-zalohy`).

## Základní údaje

- Výrobce a model: QNAP TS-421
- OS / firmware:
- Diskové pole: RAID 5, data na `/share/MD0_DATA`
- Sériové číslo:
- Záruka do:

## Přístup

- Hostname: `nas.lan` (ověřit)
- Web:
- SSH: `ssh admin@10.0.0.20`
- Hesla: KeePassXC: (ověřit)

Sdílené složky:

| Složka | SMB | NFS | Přípojný bod na PC |
|---|---|---|---|
| `Zaloha` | `//10.0.0.20/Zaloha` | `10.0.0.20:/share/MD0_DATA/Zaloha` (v3), `10.0.0.20:/Zaloha` (v4) | `/mnt/NAS_Qnap/Zaloha` |

Připojuje se přes SMB podle [rozhodnutí](../rozhodnuti/2026-11-02-smb-pro-pristup-k-nas.md). Přihlašovací údaje pro SMB jsou na PC v souboru `/home/mira/.smbcredentials`, nebo se používá přístup jako host. Kterou variantu systém skutečně používá, ukáže `grep cifs /etc/fstab`. Podrobnosti jsou v článku [Připojení QNAP NAS: SMB vs. NFS](qnap-smb-vs-nfs.md).

## Záloha

Zdroje neuvádějí, jestli a kam se obsah NAS zálohuje (ověřit). Offsite disk [offsite-4tb](offsite-4tb.md) zálohuje složky z PC, ne NAS.

## Obnova

Zatím nezdokumentováno.

## Související

- [Připojení QNAP NAS: SMB vs. NFS](qnap-smb-vs-nfs.md)
- [Přenos dat na NAS nástrojem rsync](prenos-dat-na-nas-rsync.md)
- [Rozhodnutí: SMB pro přístup k NAS](../rozhodnuti/2026-11-02-smb-pro-pristup-k-nas.md)
- [offsite-4tb](offsite-4tb.md)

