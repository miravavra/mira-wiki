# tmux

> Sources: Míra (vlastní poznámka), 2026-11-01; Míra (vlastní poznámka), 2026-11-02
> Raw: [Zálohování a migrace dat (starší verze)](../../raw/homelab/2026-11-01-poznamka-zalohovani-migrace-nas-luks-restic.md); [Zálohování a migrace dat](../../raw/homelab/2026-11-02-poznamka-zalohovani-migrace-nas-luks-restic.md)
> Updated: 2026-11-02

## Přehled

tmux drží příkazy v běhu i po zavření terminálu, proto se používá pro dlouhé síťové přenosy (například [přenos dat na NAS](prenos-dat-na-nas-rsync.md)). Relace se pojmenuje, odpojí a později se k ní jde znovu připojit. Ochranu PC proti uspání tmux neřeší, na to slouží `systemd-inhibit`.

## Relace

```bash
tmux new -s prenos        # nová pojmenovaná relace
tmux attach -t prenos     # připojení k existující relaci
tmux new -A -s prenos     # připojit, a když relace neexistuje, vytvořit
tmux ls                   # seznam relací
tmux kill-session -t prenos
```

## Klávesové zkratky

Všechny zkratky začínají prefixem `Ctrl + B`: stisknout, pustit a teprve pak stisknout klávesu.

| Oblast | Klávesa | Akce |
|---|---|---|
| Relace | `d` | Odpojení (detach), proces běží dál |
| Relace | `s` | Přehled relací a přepnutí |
| Relace | `$` | Přejmenování relace |
| Okna | `c` / `n` / `p` | Nové / další / předchozí okno |
| Okna | `0`–`9`, `w` | Skok na okno podle čísla, seznam oken |
| Okna | `,` / `&` | Přejmenování / zavření okna |
| Panely | `%` / `"` | Rozdělení vedle sebe / pod sebe |
| Panely | `šipky`, `o`, `q` | Přechod mezi panely, čísla panelů |
| Panely | `z` | Zoom panelu na celé okno a zpět |
| Panely | `Ctrl + šipka` / `Alt + šipka` | Změna velikosti o 1 / 5 buněk |
| Panely | `Mezerník`, `{` / `}`, `!`, `x` | Rozložení, prohození, vytažení do okna, zavření |
| Ostatní | `[` / `]` | Copy-mode (procházení historie, konec `q`) / vložení |
| Ostatní | `:` / `?` | Příkazový řádek tmuxu / nápověda |

## Myš

- Jednorázově: `Ctrl + B`, `:` a `set -g mouse on` (platí do ukončení tmux serveru).
- Trvale: řádek `set -g mouse on` do `~/.tmux.conf` (novější verze čtou i `~/.config/tmux/tmux.conf`), načtení bez restartu přes `tmux source-file ~/.tmux.conf`.
- S myší kolečko přepíná do copy-mode, kliknutím se vybírá panel a tažením okraje se mění velikost. Klasické označení textu do schránky terminálu funguje se stisknutým `Shift`.

## Historie příkazů z více oken

Aby si paralelní okna nepřepisovala `~/.bash_history`, přidají se na konec `~/.bashrc` dva řádky:

```bash
PROMPT_COMMAND="history -a; history -n; $PROMPT_COMMAND"
shopt -s histappend
```

## Související

- [Přenos dat na NAS nástrojem rsync](prenos-dat-na-nas-rsync.md)

