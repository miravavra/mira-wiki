---
typ: rozhodnuti
tema: homelab
stav: platne
---

# Offsite disk formátovat na NTFS bez šifrování

> Sources: Míra (vlastní poznámka), 2026-11-10
> Raw: [Offsite disk naformátován na NTFS](../../raw/rozhodnuti/2026-11-10-poznamka-offsite-disk-ntfs.md); [Offsite disk: šifrování, restic, popis disku](../../raw/homelab/2026-11-10-poznamka-offsite-disk-ntfs-podrobnosti.md)
> Updated: 2026-11-10

## Kontext

Externí disk [offsite-4tb](../homelab/offsite-4tb.md) byl původně připravený jako LUKS2 s EXT4 (postup v článku [Šifrovaný offsite disk: LUKS2 a restic](../homelab/offsite-disk-luks-restic.md)). Disk je ale potřeba připojovat i k pracovním notebookům s Windows 11.

## Rozhodnutí

Disk je naformátovaný na NTFS a není šifrovaný. Zálohy na něj dál ukládá restic.

## Zvažované možnosti

- LUKS2 s EXT4: k pracovním notebookům s Windows 11 ho připojit nejde.
- VeraCrypt (vlastník ho jinak běžně používá): na pracovním notebooku chybí administrátorská práva, takže kontejner VeraCryptu nejde připojit jako další disk.

## Důsledky

- Disk není šifrovaný. Co na něm leží mimo repozitář resticu, přečte každý, kdo disk najde.
- Heslo k LUKS ani záloha hlavičky LUKS už nejsou potřeba.
- Postup v článku [Šifrovaný offsite disk: LUKS2 a restic](../homelab/offsite-disk-luks-restic.md) pro současný disk neplatí, kromě části o resticu.

## Související

- [offsite-4tb](../homelab/offsite-4tb.md)
- [Šifrovaný offsite disk: LUKS2 a restic](../homelab/offsite-disk-luks-restic.md)
- [Pro přístup k NAS používat SMB místo NFS](2026-11-02-smb-pro-pristup-k-nas.md) (stejný důvod: notebooky s Windows)

