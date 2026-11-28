# Připojení QNAP NAS: SMB vs. NFS

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md)
> Updated: 2026-11-02

## Přehled

Sdílenou složku `Zaloha` na [NAS](nas.md) jde na Linuxu připojit přes SMB (CIFS) i NFS. Při přenosu tisíců fotek dosáhlo NFS jen ~20 MB/s, SMB stabilních ~30 MB/s. Proto platí [rozhodnutí používat SMB](../rozhodnuti/2026-11-02-smb-pro-pristup-k-nas.md). Přípojný bod na klientském PC je `/mnt/NAS_Qnap/Zaloha`.

## Syntaxe cest

- SMB: dvě úvodní lomítka, `//10.0.0.20/Zaloha`.
- NFS: dvojtečka mezi hostitelem a cestou, `10.0.0.20:/Zaloha` (NFSv4) nebo `10.0.0.20:/share/MD0_DATA/Zaloha` (fyzická cesta pole, NFSv3).

## Proč je NFS na QNAPu pomalejší

- NFSv4 používá virtuální kořen (pseudo-root `fsid=0`) pod cestou `/share/NFSv=4`.
- QNAP omezuje `max_block_size` na 131072 B (128 KB). NFSv4 s RPC Compound zprávami často vyjedná s klientem jen 32 KB (`wsize=32768`).
- Každý malý soubor vyžaduje synchronní potvrzení metadat a k tomu se přidává režie parity RAID 5.
- SMB díky mechanismu Oplocks a klientské write-cache agreguje zápisy v RAM.

Diagnostika:

```bash
showmount -e 10.0.0.20                                     # exporty z pohledu klienta
ssh admin@10.0.0.20 "cat /etc/exports"                     # skutečná konfigurace na QNAPu
ssh admin@10.0.0.20 "cat /proc/fs/nfsd/max_block_size"     # limit bloku nfsd
nfsstat -m                                                 # skutečně vyjednané parametry na klientovi
```

## Zápisy do `/etc/fstab`

**A. SMB (doporučeno pro malé soubory a fotky):**

```text
//10.0.0.20/Zaloha  /mnt/NAS_Qnap/Zaloha  cifs  _netdev,nofail,credentials=/home/mira/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,vers=3.0  0  0
```

Varianta jako host: místo `credentials=…` volba `guest`. Funguje jen tehdy, když má složka na QNAPu povolený přístup pro hosta. Do složky se pak ale dostane kdokoli v domácí síti. Kterou variantu systém skutečně používá, ukáže `grep cifs /etc/fstab`.

**B. NFSv3 s fyzickou cestou pole:**

```text
10.0.0.20:/share/MD0_DATA/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs  _netdev,nofail,vers=3,proto=tcp,noatime,rsize=131072,wsize=131072  0  0
```

**C. NFSv4:**

```text
10.0.0.20:/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs4  _netdev,nofail,noatime,rsize=1048576,wsize=1048576  0  0
```

K volbám: `noatime` zahrnuje i `nodiratime`, volbu `intr` jádro od verze 2.6.25 ignoruje a `timeo` je pro TCP lepší nechat výchozí (600 = 60 s). Krátký timeout z doby UDP vede u TCP ke zbytečnému opakování požadavků.

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) uváděla u obou NFS zápisů navíc `nodiratime,timeo=14,intr`. Novější verze (2026-11-02) je odstranila z důvodů uvedených výše.

Použití bez restartu: `sudo systemctl daemon-reload` a `sudo mount -a`.

## Vrstvené připojení (stacked mounts)

Když se do stejné složky připojí SMB i NFS zároveň, horní vrstva překryje spodní. Stav ukáže `findmnt -t cifs,nfs,nfs4`. Odpojit se musí obě vrstvy, takže `sudo umount /mnt/NAS_Qnap/Zaloha` se zadá dvakrát.

## Související

- [nas](nas.md)
- [Přenos dat na NAS nástrojem rsync](prenos-dat-na-nas-rsync.md)
- [Rozhodnutí: SMB pro přístup k NAS](../rozhodnuti/2026-11-02-smb-pro-pristup-k-nas.md)

