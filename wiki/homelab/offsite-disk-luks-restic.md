# Šifrovaný offsite disk: LUKS2 a restic

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md); [NAS a offsite disk](../../raw/homelab/2026-11-02-poznamka-nas-a-offsite-disk.md); [Offsite disk naformátován na NTFS](../../raw/rozhodnuti/2026-11-10-poznamka-offsite-disk-ntfs.md); [Offsite disk: šifrování, restic, popis disku](../../raw/homelab/2026-11-10-poznamka-offsite-disk-ntfs-podrobnosti.md)
> Updated: 2026-11-10

## Přehled

Postup pro 4TB offsite disk [offsite-4tb](offsite-4tb.md): oddíl GPT, šifrování LUKS2, souborový systém EXT4 s popiskem `OFFSITE_BACKUP` a na něm repozitář resticu. Disk se připojuje do `/run/media/mira/OFFSITE_BACKUP`, repozitář leží v `restic-repo`. Heslo k LUKS se nikam neukládá.

> **Status: Outdated** (2026-11-10)
> Disk byl nakonec naformátován na NTFS bez šifrování, aby šel připojit k pracovním notebookům s Windows 11 (Míra, 2026-11-10; viz [rozhodnutí](../rozhodnuti/2026-11-10-offsite-disk-ntfs.md)). Má popisek `offsite-4TB` a na Linuxu se připojuje do `/mnt/offsite-Seagate-4TB`. Části 2–4 a 7 (LUKS2, EXT4, hlavička LUKS, `udisksctl` a cesty `/run/media/mira/OFFSITE_BACKUP`) pro současný disk neplatí. Příkazy resticu v částech 5 a 6 platí dál, jen s jinou cestou k repozitáři.

## 1. Identifikace disku

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```

Označení `/dev/sdX` je potřeba pečlivě ověřit, aby nedošlo k záměně s interním diskem PC.

## 2. Oddíl, LUKS2 a EXT4

**Varianta A (preferovaná): aplikace Disky** (`gnome-disks`, v Cinnamonu funguje, případně `sudo dnf install gnome-disk-utility`):

1. Vybrat 4TB disk a odpojit případný připojený oddíl (**■**).
2. **⋮** → **Formátovat disk…** → **GPT**.
3. **+** (Vytvořit oddíl) přes celý disk, název svazku `OFFSITE_BACKUP`, typ Ext4 pro Linux, zaškrtnout **Svazek chráněný heslem (LUKS)**, zadat heslo a **Vytvořit**.

Kořenový adresář pak patří přihlášenému uživateli, takže `chown` není potřeba.

**Varianta B: terminál**

```bash
sudo parted /dev/sdX --script mklabel gpt mkpart primary ext4 1MiB 100%
sudo cryptsetup luksFormat --type luks2 /dev/sdX1
sudo cryptsetup open /dev/sdX1 offsite-disk
sudo mkfs.ext4 -m 0 -L OFFSITE_BACKUP -E root_owner=$(id -u):$(id -g) /dev/mapper/offsite-disk
sudo cryptsetup close offsite-disk
```

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) vytvářela EXT4 bez `-m 0` a `root_owner`, připojovala svazek ručně do `/mnt/offsite` a vlastníka nastavovala přes `chown -R`. Novější verze (2026-11-02) připojuje disk přes `udisksctl` nebo grafické prostředí do `/run/media/mira/OFFSITE_BACKUP`.

## 3. Doplňkové kroky

- **Verze LUKS:** `sudo cryptsetup luksDump /dev/sdX1 | head -n 5` má ukázat `Version: 2`.
- **Bez rezervy pro roota** (jen varianta A, svazek odemčený): `sudo tune2fs -m 0 /dev/disk/by-label/OFFSITE_BACKUP`. Výchozích 5 % pro roota by na datovém disku zbytečně blokovalo zhruba 200 GB ze 4 TB.
- **Záloha hlavičky LUKS:**

  ```bash
  sudo cryptsetup luksHeaderBackup /dev/sdX1 --header-backup-file ~/luks-header-OFFSITE_BACKUP.img
  sudo chown $USER:$USER ~/luks-header-OFFSITE_BACKUP.img
  # obnova jen při poškození hlavičky:
  sudo cryptsetup luksHeaderRestore /dev/sdX1 --header-backup-file ~/luks-header-OFFSITE_BACKUP.img
  ```

  Hlavička (u LUKS2 cca 16 MiB) obsahuje zašifrovaný hlavní klíč a sloty hesel. Když se poškodí, data jsou ztracená i se správným heslem. Záloha proto patří **mimo tento disk** (například na NAS). Se zálohou hlavičky a starým heslem jde disk odemknout i po změně hesla, takže po změně hesla je potřeba zálohu vytvořit znovu a starou smazat.

## 4. Připojení (při každém použití)

Cinnamon po zapojení disk rozpozná, vyžádá si heslo a připojí ho. Jinak jde použít Nemo, Disky nebo terminál (`udisksctl` nepotřebuje `sudo` a připojuje na stejné místo jako grafické prostředí):

```bash
udisksctl unlock -b /dev/sdX1
udisksctl mount -b /dev/disk/by-label/OFFSITE_BACKUP
export RESTIC_REPOSITORY=/run/media/mira/OFFSITE_BACKUP/restic-repo
```

`RESTIC_REPOSITORY` platí jen v aktuálním terminálu. Heslo k repozitáři si restic vyžádá při každém příkazu.

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) ukládala heslo k repozitáři do souboru `~/.restic_password` (práva 600) a předávala ho přes `--password-file`. Novější verze (2026-11-02) heslo zadává interaktivně.

## 5. Restic: inicializace, záloha, kontrola

```bash
restic init                                # heslo se zadává dvakrát
restic backup ~/Dokumenty ~/Obrázky
restic snapshots
restic check                               # jen struktura repozitáře, rychlé
restic check --read-data-subset=5%         # navíc ověří náhodný vzorek dat
restic check --read-data                   # přečte všechna data, trvá dlouho
```

`restic backup` zapsaná data zpětně nečte, chyby disku se projeví až při čtení. Při každém připojení je proto vhodné spustit aspoň kontrolu vzorku a občas úplnou kontrolu.

## 6. Zkušební obnova

```bash
restic restore latest --target ~/test-restore --include /home/mira/Dokumenty/test.pdf
sha256sum ~/Dokumenty/test.pdf ~/test-restore/home/mira/Dokumenty/test.pdf
rm -rf ~/test-restore
```

Restic obnovuje celou absolutní cestu pod cílovou složkou. Cíl je v domovském adresáři, protože `/tmp` je na Fedoře v RAM (tmpfs) a větší obnova by ji zaplnila.

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) obnovovala do `/tmp/test-restore` a porovnávala soubor bez absolutní cesty. Novější verze (2026-11-02) obnovuje do `~/test-restore` z důvodů uvedených výše.

## 7. Odpojení před odvozem

V Nemu ikona vysunutí (**⏏**), disk vytáhnout až po zmizení z panelu. V terminálu:

```bash
udisksctl unmount -b /dev/disk/by-label/OFFSITE_BACKUP
udisksctl lock -b /dev/sdX1
udisksctl power-off -b /dev/sdX
```

## Související

- [offsite-4tb](offsite-4tb.md)
- [Rozhodnutí: offsite disk na NTFS](../rozhodnuti/2026-11-10-offsite-disk-ntfs.md)
- [Přenos dat na NAS nástrojem rsync](prenos-dat-na-nas-rsync.md)
- [nas](nas.md)

