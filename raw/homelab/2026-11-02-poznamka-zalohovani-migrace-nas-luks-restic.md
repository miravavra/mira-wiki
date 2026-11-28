# Zálohování a migrace dat: Rsync, QNAP NAS, LUKS2 a Restic

> Source: Míra (vlastní poznámka)
> Collected: 2026-11-02
> Published: 2026-11-02

Tento dokument slouží jako referenční manuál a znalostní báze pro proces migrace velkých objemů dat (~780 GB fotografií a záloh) z externího disku na QNAP NAS, řešení problémů síťových protokolů (NFSv4 vs. SMB/CIFS) a následnou inicializaci šifrovaného 4TB offsite disku pomocí LUKS2 a nástroje Restic.

---

## 1. Příprava běhového prostředí (Tmux a historie příkazů)

Pro dlouhotrvající síťové přenosy je nezbytné zajistit běh i po zavření terminálu. Ochrana PC proti uspání během přenosu je popsána v oddílu 3.

### Ovládání Tmux relace
```bash
# Vytvoření nové pojmenované relace
tmux new -s prenos

# Připojení k existující relaci
tmux attach -t prenos

# Připojení k relaci, a pokud neexistuje, její vytvoření (vhodné „naslepo“)
tmux new -A -s prenos

# Seznam běžících relací
tmux ls

# Ukončení relace
tmux kill-session -t prenos
```

Všechny klávesové zkratky začínají prefixem `Ctrl + B` – stisknout, uvolnit klávesy a teprve pak stisknout uvedenou klávesu.

**Relace**

| Klávesa | Akce |
|---|---|
| `d` | Detach – odpojení s ponecháním běhu procesu na pozadí |
| `s` | Interaktivní přehled relací a přepnutí mezi nimi |
| `$` | Přejmenování aktuální relace |

**Okna (obdoba záložek)**

| Klávesa | Akce |
|---|---|
| `c` | Nové okno |
| `n` / `p` | Další / předchozí okno |
| `0`–`9` | Skok na okno podle čísla |
| `w` | Interaktivní seznam oken (a relací) |
| `,` | Přejmenování okna |
| `&` | Zavření okna (s potvrzením) |

**Panely (dělení okna)**

| Klávesa | Akce |
|---|---|
| `%` | Rozdělení vedle sebe (levý / pravý panel) |
| `"` | Rozdělení pod sebe (horní / dolní panel) |
| `šipky` | Přechod do sousedního panelu |
| `o` | Cyklický přechod na další panel |
| `q` | Zobrazení čísel panelů (stiskem čísla se na panel přejde) |
| `z` | Zoom – roztažení panelu na celé okno a zpět |
| `Ctrl + šipka` | Změna velikosti panelu o 1 buňku (`Ctrl` držet, lze opakovat) |
| `Alt + šipka` | Změna velikosti panelu o 5 buněk |
| `Mezerník` | Přepínání předdefinovaných rozložení panelů |
| `{` / `}` | Prohození panelu s předchozím / následujícím |
| `!` | Vytažení panelu do samostatného okna |
| `x` | Zavření panelu (s potvrzením) |

**Ostatní**

| Klávesa | Akce |
|---|---|
| `[` | Copy-mode – procházení historie (`PgUp`/`PgDn`, šipky), opuštění klávesou `q` |
| `]` | Vložení textu zkopírovaného v copy-mode |
| `:` | Příkazový řádek tmuxu |
| `?` | Nápověda – seznam všech klávesových zkratek |

* **Povolení rolování myší:**
  * *jednorázově* (platí do ukončení tmux serveru): `Ctrl + B`, stisknout `:` a zadat `set -g mouse on`
  * *trvale* – zápisem do konfiguračního souboru `~/.tmux.conf` (novější verze tmuxu čtou i `~/.config/tmux/tmux.conf`):

```bash
# Zápis volby do konfiguračního souboru (soubor se vytvoří, pokud neexistuje)
echo 'set -g mouse on' >> ~/.tmux.conf

# Načtení konfigurace do již běžícího tmuxu bez restartu (nové relace ji načtou samy)
tmux source-file ~/.tmux.conf
```

> **Tip:** Se zapnutou myší kolečko rovnou přepíná do copy-mode, kliknutím se vybírá panel a tažením okraje se mění jeho velikost. Pro klasické označení textu myší do schránky terminálu je nutné držet `Shift`.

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

# Ověření skutečně vyjednaných parametrů připojeného svazku na klientovi
# (verze protokolu, rsize/wsize – mohou být nižší, než požaduje fstab)
nfsstat -m
```

> **Poznatek o architektuře QNAP NFS:**
> * NFSv4 na QNAPu používá virtuální kořen (*pseudo-root* `fsid=0`) pod cestou `/share/NFSv=4`.
> * QNAP limituje parametr `max_block_size` na **131072 B (128 KB)**, přičemž NFSv4 s RPC Compound zprávami často vyjedná s klientem pouze **32 KB (`wsize=32768`)** – ověřitelné příkazem `nfsstat -m`.
> * Kvůli nutnosti synchronního potvrzování metadat pro každý malý soubor (tisíce fotek) a režii RAID 5 parity dosahuje NFS rychlosti pouze ~20 MB/s.
> * **SMB (CIFS)** díky mechanismu **Oplocks** a klientské write-cache agreguje zápisy v RAM a dosahuje stabilních **~30 MB/s**.

---

### Konfigurace trvalého připojení v `/etc/fstab`

#### A. Zápis pro SMB (CIFS) – doporučeno pro malé soubory/fotky
```text
//10.0.0.20/Zaloha  /mnt/NAS_Qnap/Zaloha  cifs  _netdev,nofail,credentials=/home/mira/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,vers=3.0  0  0
```

Varianta pro přístup jako host (bez jména a hesla, soubor `.smbcredentials` není potřeba):
```text
//10.0.0.20/Zaloha  /mnt/NAS_Qnap/Zaloha  cifs  _netdev,nofail,guest,uid=1000,gid=1000,iocharset=utf8,vers=3.0  0  0
```

> **Přihlášení vs. host:** Volba `credentials=` odkazuje na soubor se jménem a heslem uživatele QNAPu. Volba `guest` se k NAS připojí bez přihlášení. To funguje jen tehdy, když má sdílená složka na QNAPu povolený přístup pro hosta (oprávnění pro hosta *čtení/zápis*). Přístup jako host je jednodušší, ale do složky se pak dostane kdokoli v domácí síti.
>
> Která varianta je skutečně použitá, ukáže aktuální zápis ve fstabu: `grep cifs /etc/fstab`.

#### B. Zápis pro NFSv3 s fyzickou cestou pole
```text
10.0.0.20:/share/MD0_DATA/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs  _netdev,nofail,vers=3,proto=tcp,noatime,rsize=131072,wsize=131072  0  0
```

#### C. Zápis pro NFSv4
```text
10.0.0.20:/Zaloha  /mnt/NAS_Qnap/Zaloha  nfs4  _netdev,nofail,noatime,rsize=1048576,wsize=1048576  0  0
```

> **Poznámka k volbám:** `noatime` zahrnuje i `nodiratime`, volba `intr` je od jádra 2.6.25 ignorována a `timeo` je pro TCP vhodné ponechat výchozí (600 = 60 s). Krátký timeout (např. `timeo=14` z doby UDP) vede u TCP ke zbytečnému opakování požadavků.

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
systemd-inhibit --what=sleep:idle --why="Kopirovani na NAS pres SMB" \
  rsync -ah --info=progress2 --partial --log-file=/home/mira/prenos_nas.log \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

### Rozpis použitých parametrů

**Ochrana proti uspání (`systemd-inhibit`)**

`systemd-inhibit` spustí zadaný příkaz a po dobu jeho běhu drží v `systemd-logind` blokující zámek (*inhibitor*). Po skončení rsync se zámek sám uvolní.

| Parametr | Význam |
|---|---|
| `--what=sleep` | Zablokuje uspání a hibernaci přes `systemd-logind`. Tudy vede i automatické uspání z nastavení napájení prostředí Cinnamon. |
| `--what=…:idle` | Systém se po dobu běhu nepovažuje za nečinný. Jde o pojistku pro akce při nečinnosti řízené přímo `systemd-logind` (`IdleAction`). |
| `--why=` | Popis důvodu, zobrazí se ve výpisu aktivních zámků |

Aktivní zámky lze ověřit v jiném terminálu příkazem `systemd-inhibit --list`.

**Rsync**

Parametr `-a` (`--archive`) je zkratka pro skupinu `-rlptgoD`:

| Parametr | Dlouhý tvar | Význam | Poznámka pro cíl na SMB (CIFS) |
|---|---|---|---|
| `-r` | `--recursive` | Rekurzivní procházení podadresářů | – |
| `-l` | `--links` | Symbolické odkazy kopíruje jako odkazy (ne obsah, na který ukazují) | CIFS bez volby `mfsymlinks` symlinky vytvořit neumí → chyba a `exit status 23` |
| `-p` | `--perms` | Zachování přístupových práv | Na CIFS se práva neukládají, řídí je `uid`/`gid`/`file_mode` z fstabu |
| `-t` | `--times` | Zachování času poslední změny | Důležité – bez něj by rsync při opakovaném běhu kopíroval vše znovu |
| `-g` | `--group` | Zachování skupiny | Bez sudo jen u skupin, jichž je uživatel členem; na CIFS bez účinku |
| `-o` | `--owner` | Zachování vlastníka | Funguje jen pod rootem (`sudo`); na CIFS bez účinku |
| `-D` | `--devices --specials` | Kopírování zařízení a speciálních souborů (FIFO, sockety) | Na CIFS je nelze vytvořit |

Parametr `-a` **nezahrnuje** `-H` (hardlinky), `-A` (ACL) a `-X` (rozšířené atributy) – pokud jsou potřeba, je nutné je přidat ručně.

Ostatní parametry hlavního příkazu:

| Parametr | Význam |
|---|---|
| `-h` (`--human-readable`) | Velikosti a rychlosti v čitelných jednotkách (K, M, G) |
| `--info=progress2` | Jeden řádek s celkovým průběhem přenosu (přenesený objem, %, rychlost, odhad zbývajícího času) místo výpisu po souborech |
| `--partial` | Po přerušení ponechá částečně přenesený soubor, další běh na něj naváže |
| `--log-file=` | Zápis průběhu včetně chyb do souboru pro pozdější kontrolu |

### Řešení chybového kódu `exit status 23`
Kód 23 (`Partial transfer due to error`) typicky značí soubory, které rsync běžící pod uživatelem `mira` nemohl otevřít kvůli striktním právům jiného uživatele (`Permission denied (13)` např. u souborů `keyring` nebo mezipaměti).

```bash
# 1. Filtrování reálných chyb v logu (odfiltrování souborů se slovem error v názvu)
grep -iE "failed to open|permission denied" /home/mira/prenos_nas.log

# 2. Doplňovací běh pod sudo (root přečte i soubory s restriktivními právy)
#    -rltD = -a bez -p, -g, -o (práva a vlastníka na CIFS stejně nelze zachovat)
#    -h    = čitelné jednotky; místo -v (výpis každého souboru) se zobrazuje
#            jen celkový průběh díky --info=progress2
sudo rsync -rltDh --info=progress2 \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/

# 3. Alternativa: cílené dotažení pouze složky s restriktivními právy
sudo rsync -a --info=progress2 \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/zaloha-home-2024.07.09/<uzivatel>/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/zaloha-home-2024.07.09/<uzivatel>/
```

### Finální verifikace úplnosti dat
Porovnání pomocí `du -sh` není spolehlivé, protože NAS používá jinou velikost bloku a čísla se liší i při úplné kopii. Místo toho se použije zkušební běh rsync, který nic nekopíruje, jen vypíše rozdíly mezi zdrojem a cílem:

```bash
sudo rsync -rlt --dry-run --itemize-changes \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

| Parametr | Význam |
|---|---|
| `sudo` | Root přečte i adresáře s restriktivními právy, jinak by je rsync hlásil jako chybu |
| `-r` | Rekurzivní procházení podadresářů |
| `-l` | Porovnávají se i symbolické odkazy |
| `-t` | Porovnává se čas změny. Soubory se stejnou velikostí a časem změny rsync považuje za shodné. |
| `--dry-run` (`-n`) | Zkušební běh – nic se nekopíruje ani nemění |
| `--itemize-changes` (`-i`) | Pro každý rozdílný soubor vypíše řádek s kódem rozdílu |

**Vyhodnocení výstupu** – prázdný výstup znamená, že v cíli nic nechybí ani se neliší. Jinak:

| Kód | Význam |
|---|---|
| `>f+++++++++ cesta` | Soubor v cíli chybí |
| `cd+++++++++ cesta/` | Adresář v cíli chybí |
| `cL+++++++++ odkaz -> cíl` | Symbolický odkaz v cíli chybí (typické pro CIFS bez `mfsymlinks`) |
| `>f.st...... cesta` | Soubor se liší velikostí (`s`) a časem změny (`t`) |
| `.d..t...... cesta/` | Adresář se liší jen časem změny – neškodné |

> **Důkladnější varianta:** přidáním `-c` (`--checksum`) se soubory porovnávají podle kontrolního součtu obsahu. Rsync ale musí přečíst všechna data na obou stranách, u ~780 GB přes síť to trvá hodiny.

---

## 4. Příprava šifrovaného 4TB disku (LUKS2 + EXT4 + Restic)

Po dokončení migrace následuje inicializace záložního offsite disku.

### 4.1 Identifikace nového 4TB disku
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```
*(Pozor: pečlivě ověřit označení disku `/dev/sdX`, nezaměnit s interními disky PC).*

### 4.2 Vytvoření GPT oddílu, šifrování LUKS2 a EXT4

#### Varianta A (preferovaná): aplikace Disky
Aplikace Disky (`gnome-disks`) funguje i v prostředí Cinnamon. Pokud chybí, nainstaluje se příkazem `sudo dnf install gnome-disk-utility`.

1. Spustit **Disky** a v levém panelu vybrat 4TB disk (ověřit velikost a model podle výpisu z 4.1).
2. Pokud je na disku připojený oddíl, odpojit ho tlačítkem **■** pod grafem oddílů.
3. Menu **⋮** (vpravo nahoře) → **Formátovat disk…** → rozdělení **GPT** → **Formátovat…** a potvrdit.
4. Pod grafem oddílů kliknout na **+** (Vytvořit oddíl), ponechat celou velikost disku → **Další**.
5. Vyplnit:
   * **Název svazku:** `OFFSITE_BACKUP` (podle něj se disk později připojí do `/run/media/mira/OFFSITE_BACKUP`)
   * **Typ:** Interní disk pouze pro systémy Linux (Ext4)
   * zaškrtnout **Svazek chráněný heslem (LUKS)**
6. **Další** → zadat a potvrdit heslo → **Vytvořit**.

Výsledkem je oddíl LUKS2 se souborovým systémem EXT4. Jeho kořenový adresář patří přihlášenému uživateli, takže `chown` není potřeba. Svazek zůstane po vytvoření odemčený. *(Přesné popisky se mohou podle verze aplikace mírně lišit.)*

#### Varianta B: celý postup v terminálu
```bash
# Vytvoření nové GPT tabulky a primárního oddílu
sudo parted /dev/sdX --script mklabel gpt mkpart primary ext4 1MiB 100%

# Formátování oddílu do šifrovaného LUKS2 kontejneru
sudo cryptsetup luksFormat --type luks2 /dev/sdX1

# Dočasné odemčení šifrovaného oddílu pod názvem offsite-disk
sudo cryptsetup open /dev/sdX1 offsite-disk

# Vytvoření EXT4 s popiskem, bez rezervy pro roota (-m 0, vysvětlení viz 4.3)
# a s kořenovým adresářem patřícím aktuálnímu uživateli (místo dodatečného chown)
sudo mkfs.ext4 -m 0 -L OFFSITE_BACKUP -E root_owner=$(id -u):$(id -g) /dev/mapper/offsite-disk

# Zamčení oddílu – další postup je společný s variantou A
sudo cryptsetup close offsite-disk
```

### 4.3 Doplňkové kroky v terminálu
V příkazech je `/dev/sdX1` šifrovaný oddíl na 4TB disku (podle výpisu z 4.1).

**Ověření verze LUKS** – Disky použijí výchozí nastavení systému, na aktuální Fedoře je to LUKS2:
```bash
sudo cryptsetup luksDump /dev/sdX1 | head -n 5
# očekávaný řádek: Version: 2
```

**Zrušení rezervy pro roota** – jen u varianty A, ve variantě B je to už součástí `mkfs.ext4`. Svazek musí být odemčený.
```bash
sudo tune2fs -m 0 /dev/disk/by-label/OFFSITE_BACKUP
```
> EXT4 ve výchozím stavu rezervuje 5 % kapacity pouze pro roota. Na systémovém disku tak i po zaplnění daty uživatelů zůstane místo pro systémové služby a logy a omezí se fragmentace. Na čistě datový záložní disk žádné systémové služby nezapisují a rezerva by zbytečně blokovala zhruba 200 GB ze 4 TB.

**Záloha hlavičky LUKS**
```bash
# Uložení hlavičky do souboru (vytvoří ho root, proto následuje změna vlastníka)
sudo cryptsetup luksHeaderBackup /dev/sdX1 --header-backup-file ~/luks-header-OFFSITE_BACKUP.img
sudo chown $USER:$USER ~/luks-header-OFFSITE_BACKUP.img

# Obnova hlavičky – jen v případě jejího poškození
sudo cryptsetup luksHeaderRestore /dev/sdX1 --header-backup-file ~/luks-header-OFFSITE_BACKUP.img
```
> Hlavička LUKS na začátku oddílu (u LUKS2 cca 16 MiB) obsahuje zašifrovaný hlavní klíč a sloty hesel. Při jejím poškození (vadný sektor, omylem přepsaný začátek disku) jsou data nenávratně ztracena i se správným heslem. Záloha se proto ukládá **mimo tento disk** (např. na NAS). Kdo má zálohu hlavičky a heslo platné v době jejího vytvoření, odemkne disk i po pozdější změně hesla. Po změně hesla je proto nutné zálohu vytvořit znovu a starou smazat.

### 4.4 Připojení disku (při každém použití)
Cinnamon šifrovaný disk po zapojení do USB rozpozná, vyžádá si heslo a připojí ho do `/run/media/mira/OFFSITE_BACKUP` (název podle popisku svazku). Pokud se dialog neobjeví, stačí kliknout na disk v postranním panelu správce souborů Nemo, případně v aplikaci Disky svazek odemknout (ikona zámku) a připojit (**▶**).

Totéž v terminálu:
```bash
# Odemčení LUKS oddílu (vyžádá heslo)
udisksctl unlock -b /dev/sdX1

# Připojení souborového systému do /run/media/mira/OFFSITE_BACKUP
udisksctl mount -b /dev/disk/by-label/OFFSITE_BACKUP
```
> `udisksctl` na rozdíl od `cryptsetup` a `mount` nepotřebuje `sudo` a připojuje disk na stejné místo jako grafické prostředí. Cesta k repozitáři je tak vždy stejná.

Nastavení cesty k repozitáři pro následující příkazy restic:
```bash
export RESTIC_REPOSITORY=/run/media/mira/OFFSITE_BACKUP/restic-repo
```
> Díky proměnné `RESTIC_REPOSITORY` není nutné u každého příkazu zadávat `-r <cesta>`. Proměnná platí jen v aktuálním terminálu (záložce, panelu tmuxu), v novém je nutné ji zadat znovu. Heslo k repozitáři si restic vyžádá interaktivně při každém příkazu.

### 4.5 Inicializace repozitáře Restic a první záloha
```bash
# Inicializace repozitáře (heslo se zadává dvakrát)
restic init

# První záloha
restic backup ~/Dokumenty ~/Obrázky

# Kontrola vytvořených snapshotů
restic snapshots
```

### 4.6 Kontrola integrity repozitáře
```bash
# Kontrola struktury repozitáře (indexy, snapshoty, metadata) – rychlá
restic check

# Navíc přečte a ověří kontrolní součty náhodně vybraných 5 % dat
restic check --read-data-subset=5%

# Úplná kontrola – přečte všechna data v repozitáři (trvá dlouho)
restic check --read-data
```
> `restic backup` zapsaná data zpětným čtením neověřuje. Chyby disku (vadné sektory, poškozená data) se projeví až při čtení, v nejhorším případě až při obnově. `restic check` bez parametrů ověří jen strukturu repozitáře, `--read-data-subset` a `--read-data` skutečně čtou datové bloky a ověřují jejich kontrolní součty. Vhodné je při každém připojení disku spustit alespoň `--read-data-subset` a občas úplnou kontrolu.

### 4.7 Zkušební obnova dat
```bash
# Obnova jednoho souboru z posledního snapshotu do ~/test-restore
restic restore latest --target ~/test-restore --include /home/mira/Dokumenty/test.pdf

# Kontrola shody kontrolních součtů SHA-256 (obě hodnoty musí být stejné)
sha256sum ~/Dokumenty/test.pdf ~/test-restore/home/mira/Dokumenty/test.pdf

# Úklid testovací složky
rm -rf ~/test-restore
```
> Restic ukládá soubory s absolutní cestou (`/home/mira/Dokumenty/…`) a při obnově ji celou vytvoří pod cílovou složkou, proto `~/test-restore/home/mira/…`. Cíl je v domovském adresáři, protože `/tmp` je na Fedoře v RAM (tmpfs) a větší obnova by ji zaplnila.

### 4.8 Bezpečné odpojení disku před odvozem
V Nemo v postranním panelu kliknout u disku na ikonu vysunutí (**⏏**). Svazek se odpojí, zamkne a disk se vypne. Z USB ho vytáhnout až poté, co z panelu zmizí.

Totéž v terminálu:
```bash
# Odpojení souborového systému
udisksctl unmount -b /dev/disk/by-label/OFFSITE_BACKUP

# Zamčení LUKS oddílu
udisksctl lock -b /dev/sdX1

# Vypnutí disku – poté lze bezpečně vytáhnout z USB
udisksctl power-off -b /dev/sdX
```
