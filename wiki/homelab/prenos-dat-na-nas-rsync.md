# Přenos dat na NAS nástrojem rsync

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md)
> Updated: 2026-11-02

## Přehled

Postup, kterým se ~780 GB fotografií a starých záloh přeneslo z externího disku na [NAS](nas.md) přes SMB do složky `/mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/`. Přenos běží v [tmuxu](tmux.md), `systemd-inhibit` brání uspání PC a úplnost se nakonec ověří zkušebním během rsync.

## Hlavní příkaz

```bash
systemd-inhibit --what=sleep:idle --why="Kopirovani na NAS pres SMB" \
  rsync -ah --info=progress2 --partial --log-file=/home/mira/prenos_nas.log \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

**systemd-inhibit** drží po dobu běhu rsync zámek v `systemd-logind`. Po skončení se zámek sám uvolní.

- `--what=sleep` blokuje uspání a hibernaci, tudy vede i automatické uspání z nastavení napájení v Cinnamonu.
- `idle` zajistí, že se systém nepovažuje za nečinný (pojistka pro `IdleAction` v `systemd-logind`).
- Aktivní zámky ukáže `systemd-inhibit --list`.

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) používala jen `--what=sleep`. Novější verze přidala `idle`.

**rsync:**

- `-a` je zkratka pro `-rlptgoD` a nezahrnuje `-H` (hardlinky), `-A` (ACL) ani `-X` (rozšířené atributy).
- `-h` zobrazuje čitelné jednotky, `--info=progress2` jeden řádek s celkovým průběhem, `--partial` po přerušení naváže na rozpracovaný soubor a `--log-file` zapisuje průběh včetně chyb.

Na cíli SMB (CIFS) mají části `-a` omezený účinek:

| Parametr | Na CIFS |
|---|---|
| `-l` (symlinky) | Bez volby `mfsymlinks` je CIFS vytvořit neumí, výsledek je chyba a `exit status 23` |
| `-p`, `-g`, `-o` (práva, skupina, vlastník) | Neukládají se, řídí je `uid`/`gid`/`file_mode` z fstabu |
| `-t` (čas změny) | Důležitý, bez něj by opakovaný běh kopíroval všechno znovu |
| `-D` (zařízení, FIFO, sockety) | Nejde vytvořit |

## Chyba `exit status 23`

Kód 23 (`Partial transfer due to error`) obvykle znamená soubory, které rsync pod uživatelem `mira` nemohl otevřít kvůli právům jiného uživatele (`Permission denied (13)`, například `keyring` nebo mezipaměť).

```bash
# Skutečné chyby v logu
grep -iE "failed to open|permission denied" /home/mira/prenos_nas.log

# Doplňovací běh pod sudo; -rltD = -a bez -p, -g, -o (na CIFS je stejně nejde zachovat)
sudo rsync -rltDh --info=progress2 \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

Jde i cíleně dotáhnout jen složku s restriktivními právy (`sudo rsync -a` na podsložku `zaloha-home-2024.07.09/<uzivatel>/`).

## Ověření úplnosti

`du -sh` se pro porovnání nehodí: NAS má jinou velikost bloku a čísla se liší i u úplné kopie. Spolehlivější je zkušební běh, který nic nekopíruje a jen vypíše rozdíly:

```bash
sudo rsync -rlt --dry-run --itemize-changes \
  /run/media/mira/e5966a2f-40b7-4ac3-82b8-169de4aa5bc6/ \
  /mnt/NAS_Qnap/Zaloha/2026-10-31_stare-zalohy/
```

Prázdný výstup znamená, že v cíli nic nechybí ani se neliší. Jinak:

| Kód | Význam |
|---|---|
| `>f+++++++++` | Soubor v cíli chybí |
| `cd+++++++++` | Adresář v cíli chybí |
| `cL+++++++++` | Symlink v cíli chybí (typické pro CIFS bez `mfsymlinks`) |
| `>f.st......` | Soubor se liší velikostí (`s`) a časem změny (`t`) |
| `.d..t......` | Adresář se liší jen časem změny, neškodné |

Přidáním `-c` (`--checksum`) se porovnává obsah. U ~780 GB přes síť to ale trvá hodiny, protože rsync musí přečíst všechna data na obou stranách.

> **Status: Outdated** (2026-11-02)
> Starší verze poznámky (2026-11-01) ověřovala úplnost porovnáním `du -sh` zdroje a cíle. Novější verze (2026-11-02) tento postup označuje za nespolehlivý a nahrazuje ho zkušebním během rsync.

## Související

- [tmux](tmux.md)
- [Připojení QNAP NAS: SMB vs. NFS](qnap-smb-vs-nfs.md)
- [nas](nas.md)
- [Šifrovaný offsite disk: LUKS2 a restic](offsite-disk-luks-restic.md)

