# Zálohování a migrace dat: Rsync, QNAP NAS, LUKS2 a Restic

> Source: Míra (vlastní poznámka)
> Collected: 2026-11-02
> Published: 2026-11-01

Tento dokument slouží jako referenční manuál a znalostní báze pro proces migrace velkých objemů dat (~780 GB fotografií a záloh) z externího disku na QNAP NAS, řešení problémů síťových protokolů (NFSv4 vs. SMB/CIFS) a následnou inicializaci šifrovaného 4TB offsite disku pomocí LUKS2 a nástroje Restic.

---

## 1. Příprava běhového prostředí (Tmux a ochrana proti spánku)

Pro dlouhotrvající síťové přenosy je nezbytné zajistit běh i po zavření terminálu a zabránit přechodu klientského PC do režimu spánku.

### Ovládání Tmux relace
```bash
# Vytvoření nové pojmenované relace
tmux new -s prenos

# Připojení k existující relaci
tmux attach -t prenos

# Seznam běžících relací
tmux ls

# Ukončení relace
tmux kill-session -t prenos
```

* **Detach (odpojení s ponecháním běhu procesu na pozadí):** `Ctrl + B`, uvolnit klávesy a stisknout `d`
* **Copy-mode (režim procházení historie/rolování):** `Ctrl + B`, uvolnit klávesy a stisknout `[` (opuštění režimu klávesou `q`)
* **Povolení rolování myší (jednorázově uvnitř Tmuxu):** `Ctrl + B`, stisknout `:` a zadat `set -g mouse on`

### Zajištění okamžitého zápisu historie z Tmuxu do `~/.bash_history`
```bash
# Úprava na konec ~/.bashrc pro zamezení přepisování historie paralelními okny
echo 'PROMPT_COMMAND="history -a; history -n; $PROMPT_COMMAND"' >> ~/.bashrc
echo 'shopt -s histappend' >> ~/.bashrc
source ~/.bashrc
```

---

## 2. Připojení QNAP NAS svazku (SMB vs. NFS)

### Syntaxe síťových cest
* **SMB (CIFS):** Používá Windows UNC konvenci otočenou pro Linux se dvěma úvodními lomítky: `//10.0.0.20/Zaloha`
* **NFS:** Používá tradiční unixovou syntaxi, kde dvojtečka odděluje IP/hostitele od cesty: `10.0.0.20:/Zaloha` (respektive `10.0.0.20:/share/MD0_DATA/Zaloha`)

---

### Diagnostika NFS exportů na QNAP NAS
```bash
# Zjištění exportovaných složek z pohledu klienta
showmount -e 10.0.0.20

# Zjištění reálné konfigurace přímo na QNAPu přes SSH
ssh admin@10.0.0.20 "cat /etc/exports"

# Zjištění maximální velikosti bloku nfsd jádra na QNAPu
ssh admin@10.0.0.20 "cat /proc/fs/nfsd/max_block_size"
```

> **Poznatek o architektuře QNAP NFS:**
> * NFSv4 na QNAPu používá virtuální kořen (*pseudo-root* `fsid=0`) pod cestou `/share/NFSv=4`.
> * QNAP limituje parametr `max_block_size` na **131072 B (128 KB)**, přičemž NFSv4 s RPC Compound zprávami často vyjedná s klientem pouze **32 KB (`wsize=32768`)**.
> * Kvůli nutnosti synchronního potvrzování metadat pro každý malý soubor (tisíce fotek) a režii RAID 5 parity dosahuje NFS rychlosti pouze ~20 MB/s.
> * **SMB (CIFS)** díky mechanismu **Oplocks** a klientské write-cache agreguje zápisy v RAM a dosahuje stabilních **~30 MB/s**.

---

### Konfigurace trvalého připojení v `/etc/fstab`

#### A. Zápis pro SMB (CIFS) – doporučeno pro malé soubory/fotky
```text
//10.0.0.20/Zaloha  /mnt/NAS_Qnap/Zaloha  cifs  _netdev,nofail,credentials=/home/mira/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,vers=3.0  0  0
```

#### B. Zápis pro NFSv3 s fyzickou cestou pole
```text
10.0.0.20:/share/MD0_DATA/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs  _netdev,nofail,vers=3,proto=tcp,noatime,nodiratime,rsize=131072,wsize=131072,timeo=14,intr  0  0
```

#### C. Zápis pro NFSv4
```text
10.0.0.20:/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs4  _netdev,nofail,noatime,nodiratime,rsize=1048576,wsize=1048576,timeo=14,intr  0  0
```

### Aplikace a testování fstabu bez restartu
```bash
sudo systemctl daemon-reload
sudo mount -a
```

---

### Diagnostika a řešení „Stacked Mounts“ (Vrstvené připojení)
Pokud se do stejné složky připojí SMB i NFS současně, vrchní vrstva překryje spodní.

```bash
# Zobrazení stromu připojených síťových svazků
findmnt -t cifs,nfs,nfs4

# Čisté odpojení obou vrstev po dokončení úlohy (nutno zadat dvakrát)
sudo umount /mnt/NAS_Qnap/Zaloha
sudo umount /mnt/NAS_Qnap/Zaloha
```

---

## 3. Přenos dat nástrojem Rsync

### Hlavní produkční příkaz (chráněný proti uspání PC)
```bash
systemd-inhibit --what=sleep --why="Kopirovani na NAS pres SMB" \
  rsync -ah --info=progress2 --partial --log-file=/home/mira/prenos_nas.log \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

### Řešení chybového kódu `exit status 23`
Kód 23 (`Partial transfer due to error`) typicky značí soubory, které rsync běžící pod uživatelem `mira` nemohl otevřít kvůli striktním právům jiného uživatele (`Permission denied (13)` např. u souborů `keyring` nebo mezipaměti).

```bash
# 1. Filtrování reálných chyb v logu (odfiltrování souborů se slovem error v názvu)
grep -iE "failed to open|permission denied" /home/mira/prenos_nas.log

# 2. Doplňovací běh pod sudo bez zbytečného chrlení výpisu (-v nahrazeno -h s ukazatelem)
sudo rsync -rltDh --info=progress2 \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/

# 3. Alternativa: cílené dotažení pouze složky s restriktivními právy
sudo rsync -a --info=progress2 \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/zaloha-home-2024.07.09/<uzivatel>/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/zaloha-home-2024.07.09/<uzivatel>/
```

### Finální verifikace objemu dat
```bash
du -sh /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/
du -sh /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

---

## 4. Příprava šifrovaného 4TB disku (LUKS2 + EXT4 + Restic)

Po dokončení migrace a odpojení původních disků následuje inicializace záložního offsite disku.

### 1. Bezpečné odpojení starých svazků
```bash
sudo umount /mnt/NAS_Qnap/Zaloha
sudo umount /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6
```

### 2. Identifikace nového 4TB disku
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```
*(Pozor: pečlivě ověřit označení disku `/dev/sdX`, nezaměnit s interními disky PC).*

### 3. Vytvoření GPT oddílu, šifrování LUKS2 a EXT4
```bash
# Vytvoření nové GPT tabulky a primárního oddílu
sudo parted /dev/sdX --script mklabel gpt mkpart primary ext4 1MiB 100%

# Formátování oddílu do šifrovaného LUKS2 kontejneru
sudo cryptsetup luksFormat --type luks2 /dev/sdX1

# Odemčení šifrovaného oddílu pod názvem offsite-disk
sudo cryptsetup open /dev/sdX1 offsite-disk

# Vytvoření souborového systému EXT4 s popiskem
sudo mkfs.ext4 -L OFFSITE_BACKUP /dev/mapper/offsite-disk

# Vytvoření přípojného bodu a nastavení vlastnictví
sudo mkdir -p /mnt/offsite
sudo mount /dev/mapper/offsite-disk /mnt/offsite
sudo chown -R $USER:$USER /mnt/offsite
```

### 4. Inicializace repozitáře Restic a první záloha
```bash
# Vytvoření souboru s heslem s restriktivními právy (600) — heslo viz KeePassXC: homelab/restic-offsite
echo "<KeePassXC: homelab/restic-offsite>" > ~/.restic_password
chmod 600 ~/.restic_password

# Inicializace repozitáře
restic init --repo /mnt/offsite/restic-repo --password-file ~/.restic_password

# Spuštění první zálohy z domovského adresáře
restic -r /mnt/offsite/restic-repo --password-file ~/.restic_password backup \
  ~/Dokumenty ~/Obrázky

# Kontrola vytvořených snapshotů
restic -r /mnt/offsite/restic-repo --password-file ~/.restic_password snapshots
```

### 5. Zkušební obnova dat (Verifikace integrity)
```bash
mkdir -p /tmp/test-restore
restic -r /mnt/offsite/restic-repo --password-file ~/.restic_password restore latest \
  --target /tmp/test-restore --include "*/Dokumenty/*"

# Kontrola shody kontrolních součtů SHA-256
sha256sum ~/Dokumenty/test.pdf /tmp/test-restore/Dokumenty/test.pdf

# Úklid testovací složky
rm -rf /tmp/test-restore
```

### 6. Bezpečné uzavření a odpojení disku před odvozem
```bash
sudo umount /mnt/offsite
sudo cryptsetup close offsite-disk
```

