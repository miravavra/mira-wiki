---
typ: rozhodnuti
tema: homelab
stav: platne
---

# Pro přístup k NAS používat SMB místo NFS

> Sources: Míra (vlastní poznámka), 2026-11-02; Míra (vlastní poznámka), 2026-11-01
> Raw: [Rozhodnutí: SMB pro přístup k NAS](../../raw/rozhodnuti/2026-11-02-poznamka-smb-pro-nas.md); [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md)
> Updated: 2026-11-02

## Kontext

Při přenosu ~780 GB fotek a starých záloh na [NAS](../homelab/nas.md) se porovnávalo připojení přes NFS a SMB (CIFS). U tisíců malých souborů dosáhlo NFS jen ~20 MB/s, SMB stabilních ~30 MB/s.

## Rozhodnutí

Sdílené složky NAS se připojují přes SMB. Podle zkušenosti vlastníka je SMB rychlejší a navíc univerzálnější, protože v domácnosti jsou i pracovní notebooky s Windows.

## Zvažované možnosti

- NFSv3 s fyzickou cestou pole: u mnoha malých souborů pomalejší kvůli synchronnímu potvrzování metadat a režii RAID 5, pro notebooky s Windows méně univerzální.
- NFSv4: stejné nevýhody a navíc často vyjedná jen `wsize=32768`.

## Důsledky

- V `/etc/fstab` platí zápis typu `cifs` (varianta A v článku [Připojení QNAP NAS: SMB vs. NFS](../homelab/qnap-smb-vs-nfs.md)). Přihlášení přes `credentials=` je bezpečnější než `guest`, protože s `guest` se do složky dostane kdokoli v domácí síti.
- CIFS neukládá práva ani vlastníka. Symlinky umí jen s volbou `mfsymlinks`, jinak rsync skončí s `exit status 23`. Pro rsync na CIFS stačí `-rltD`.
- SMB a NFS se nesmí připojit do stejné složky současně (vrstvené připojení).

## Související

- [nas](../homelab/nas.md)
- [Připojení QNAP NAS: SMB vs. NFS](../homelab/qnap-smb-vs-nfs.md)
- [Přenos dat na NAS nástrojem rsync](../homelab/prenos-dat-na-nas-rsync.md)

