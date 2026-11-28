# Knowledge Base Index

## homelab

Domácí síť, zařízení, služby na Proxmoxu, NAS a zálohy.

| Article | Summary | Updated |
|---------|---------|---------|
| [pve](homelab/pve.md) | Karta: Proxmox VE 9.3.1 (i5-6200U, 7.7 GB RAM, 256 GB SSD), hostí VM 100 HomeAssistant a 4 LXC | 2026-11-28 |
| [home-assistant](homelab/home-assistant.md) | Karta: služba Home Assistant (VM 100 na `pve`, 4 jádra, 4.0 GB RAM, Zigbee2MQTT) | 2026-11-28 |
| [nas](homelab/nas.md) | Karta: QNAP TS-421, 10.0.0.20, sdílená složka Zaloha | 2026-11-02 |
| [offsite-4tb](homelab/offsite-4tb.md) | Karta: nešifrovaný 4TB Seagate M3 Portable s NTFS (`offsite-4TB`) a repozitářem resticu, uložený v Mírově práci | 2026-11-10 |
| [Připojení QNAP NAS: SMB vs. NFS](homelab/qnap-smb-vs-nfs.md) | Proč je SMB na QNAPu rychlejší, zápisy do fstabu, vrstvené připojení | 2026-11-02 |
| [Přenos dat na NAS nástrojem rsync](homelab/prenos-dat-na-nas-rsync.md) | rsync se systemd-inhibit, parametry na CIFS, exit status 23, ověření úplnosti | 2026-11-02 |
| [Šifrovaný offsite disk: LUKS2 a restic](homelab/offsite-disk-luks-restic.md) | Původní postup s LUKS2 (disk je teď NTFS); restic backup, check a obnova platí dál | 2026-11-10 |
| [Přidání spouštěče aplikace na panel v Cinnamonu (.desktop)](homelab/cinnamon-spoustec-desktop.md) | Ruční přidání přes Editor nabídek i vytvoření `.desktop` souboru v `~/.local/share/applications/` | 2026-11-19 |
| [Ovládání kotle a vytápění přes Home Assistant](homelab/ovladani-kotle-home-assistant.md) | Immergas Zeus Mini přes Shelly 1 Gen4 (alt. Aqara T2) + SNZB-02D + záloha Salus 093; budoucí OpenTherm/eBUS; srovnání s tado X | 2026-11-19 |
| [tmux](homelab/tmux.md) | Relace, klávesové zkratky, myš a sdílená historie bashe | 2026-11-02 |

## dum-a-zahrada

Kůlna, zahrada, sud, nářadí a další provozní karty kolem domu.

| Article | Summary | Updated |
|---------|---------|---------|

## projekty

Projekty s konkrétním cílem. Pracovní soubory leží v `~/Data/Mira/Projekty/`.

| Article | Summary | Updated |
|---------|---------|---------|
| [Chytrý termostat a ovládání kotle](projekty/2026-termostat.md) | Aktivní projekt: spínání Immergas Zeus Mini přes Shelly 1 Gen4 + SNZB-02D v HA, později OpenTherm přes ESPHome | 2026-11-19 |

## kontakty

Lidé a firmy: kontaktní údaje, kdo je kdo, co je domluveno a co pro nás kdo dělal.

| Article | Summary | Updated |
|---------|---------|---------|

## rozhodnuti

Záznamy rozhodnutí: co platí, proč, a čím bylo nahrazeno.

| Article | Summary | Updated |
|---------|---------|---------|
| [Pro přístup k NAS používat SMB místo NFS](rozhodnuti/2026-11-02-smb-pro-pristup-k-nas.md) | SMB je rychlejší a univerzálnější kvůli notebookům s Windows | 2026-11-02 |
| [Offsite disk formátovat na NTFS bez šifrování](rozhodnuti/2026-11-10-offsite-disk-ntfs.md) | Kvůli pracovním notebookům s Windows 11, na kterých nejde připojit VeraCrypt ani LUKS | 2026-11-10 |

## zdravi

Suplementace 50+, výživa, spánek a trénink.

| Article | Summary | Updated |
|---------|---------|---------|
| [Základní suplementace 50+](zdravi/zakladni-stack-50-plus.md) | Stack D, omega-3, hořčík, kolagen; B12 spíš jako B-komplex; probiotika sporná | 2026-08-30 |
| [Hořčík (bisglycinát) na spánek a křeče](zdravi/horcik.md) | Na spánek a křeče bisglycinát; citrát spíš energizuje | 2026-08-30 |
| [Vápník, D3 a K2 při osteoporóze](zdravi/vapnik-d3-k2.md) | Citrát, 800–1000 mg, D3+K2 a silový trénink; ne uhličitan | 2026-10-20 |
| [Kreatin po 60](zdravi/kreatin.md) | Ano po 60; ~3 g denní obrat, 5 g při sportu, +2–3 g na mozek | 2026-10-20 |
| [Koenzym Q10 při statinech](zdravi/koenzym-q10.md) | Statiny snižují Q10; aspoň 100 mg; ne jako lék na únavu | 2026-10-20 |
| [Kolagen a kloubní výživa](zdravi/kolagen.md) | Prevence, ne dorůstání chrupavky; kurkumin/boswellie při zánětu | 2026-08-30 |
| [Probiotika a prebiotika](zdravi/probiotika.md) | Individuální; prebiotika a strava; opatrně u SIBO | 2026-10-20 |
| [Adaptogeny (ashwagandha) po 50](zdravi/adaptogeny.md) | Zklidnění u přechodu/stresu, ne zázrak; ashwagandha | 2026-10-20 |
| [Vitamin D po 50](zdravi/vitamin-d.md) | Všeobecný souhlas, zvlášť od podzimu do jara; D3+K2 k vápníku; prevence | 2026-10-20 |
| [B12 a B-komplex](zdravi/b12-b-komplex.md) | Samotné B12 „proč ne“, ale riziko hypervitaminózy; lepší komplex béček | 2026-09-29 |
| [Protein po tréninku](zdravi/protein-po-treninku.md) | Večer syrovátka + sacharidy (i ovoce); ne velká pozdní večeře | 2026-08-30 |
| [Regenerace: bílkoviny a spánek](zdravi/regenerace-bilkoviny-spanek.md) | Po 50 bolest svalů spíš ze spánku a mála jídla než z věku | 2026-08-30 |
| [Spánek po 50: únava, regenerace a doplňky](zdravi/spanek.md) | Odpolední únava a regenerace: nejdřív spánek; pozdní večeře; hořčík, adaptogeny jako nadstavba | 2026-09-29 |
| [Silový trénink 50+](zdravi/silovy-trenink-50-plus.md) | Kolena před špičky OK; stroje; chůze po jídle u cukru; sarkopenie po 65 | 2026-10-20 |

## psi

Péče, krmení, očkování a veterina, vybavení, výcvik.

| Article | Summary | Updated |
|---------|---------|---------|

## vylety

Tipy kam vyrazit, zápisky z proběhlých výletů, trasy a oblíbená místa.

| Article | Summary | Updated |
|---------|---------|---------|

## nakupy

Srovnání produktů, co se osvědčilo a co už nekupovat.

| Article | Summary | Updated |
|---------|---------|---------|
| [Chytré spínací moduly Shelly vs. Sonoff a čidla teploty](nakupy/shelly-vs-sonoff.md) | Srovnání Shelly Gen4 vs. Sonoff Zigbee, bezpotenciálový kontakt, čidla SNZB-02 a nákup na Black Friday | 2026-11-19 |
