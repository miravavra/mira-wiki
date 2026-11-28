---
typ: zarizeni
druh: jine
ip:
mac:
umisteni: Mírova práce
pripojeni:
port:
stav: provoz
---

# offsite-4tb

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02; Míra (vlastní poznámka), 2026-11-10
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md); [NAS a offsite disk](../../raw/homelab/2026-11-02-poznamka-nas-a-offsite-disk.md); [Offsite disk naformátován na NTFS](../../raw/rozhodnuti/2026-11-10-poznamka-offsite-disk-ntfs.md); [Offsite disk: šifrování, restic, popis disku](../../raw/homelab/2026-11-10-poznamka-offsite-disk-ntfs-podrobnosti.md); [Offsite disk: umístění, model, heslo k resticu](../../raw/homelab/2026-11-10-poznamka-offsite-disk-umisteni-model.md)
> Updated: 2026-11-10

## Přehled

Externí 4TB disk pro offsite zálohy resticem. Po záloze se odpojí a odveze k Mírovi do práce. Disk má NTFS, aby šel připojit i k pracovním notebookům s Windows 11 ([rozhodnutí](../rozhodnuti/2026-11-10-offsite-disk-ntfs.md)).

## Základní údaje

- Výrobce a model: Seagate M3 Portable
- Kapacita: 4TB (`lsblk` hlásí `3,6T`)
- Oddíly: jeden oddíl NTFS, popisek `offsite-4TB`, UUID `61A52EF033E127FF`
- Šifrování: žádné
- Sériové číslo:
- Záruka do:

## Přístup

- Připojení: přes USB, na Linuxu přípojný bod `/mnt/offsite-Seagate-4TB`
- Repozitář resticu: `restic-repo` na disku
- Heslo k repozitáři resticu: KeePassXC: homelab/restic-offsite

## Záloha

Na disk se zálohuje restic z PC: `~/Dokumenty` a `~/Obrázky`. Jak často, zdroje neuvádějí. Při každém připojení spustit aspoň `restic check --read-data-subset=5%`.

## Obnova

1. Připojit disk.
2. `export RESTIC_REPOSITORY=/mnt/offsite-Seagate-4TB/restic-repo` (ověřit cestu)
3. `restic snapshots` a `restic restore latest --target <cil>`. Restic obnovuje celou absolutní cestu pod cílovou složkou.

Příkazy resticu jsou v článku [Šifrovaný offsite disk: LUKS2 a restic](offsite-disk-luks-restic.md), části 5 a 6.

## Související

- [Rozhodnutí: offsite disk na NTFS](../rozhodnuti/2026-11-10-offsite-disk-ntfs.md)
- [Šifrovaný offsite disk: LUKS2 a restic](offsite-disk-luks-restic.md)
- [nas](nas.md)
