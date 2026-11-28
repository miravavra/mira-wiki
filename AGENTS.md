# Pravidla pro AI agenta: Druhý mozek

Tento soubor je závazný pro každého agenta (Claude Code, Cursor, Codex a další), který v tomto vaultu pracuje. `CLAUDE.md` na něj jen odkazuje. Změny tohoto souboru vždy nejdřív předlož vlastníkovi ke schválení.

## Vztah ke skillu karpathy-llm-wiki

- Základem je skill `karpathy-llm-wiki` ve složce `.agents/skills/karpathy-llm-wiki/` ([SKILL.md](.agents/skills/karpathy-llm-wiki/SKILL.md)). Operace Ingest, Query a Lint i formát `raw/`, článků, `wiki/index.md` a `wiki/log.md` se řídí jím.
- Skill je v původní podobě z GitHubu (Astro-Han/karpathy-llm-wiki) a neupravuje se. Všechna rozšíření pro tento vault, včetně vlastních poznámek vlastníka, jsou v tomto souboru.
- Tento soubor skill doplňuje o pravidla pro tento vault. **Když si se skillem odporuje, platí tento soubor.**
- Popisky v hlavičce článků (`> Sources:`, `> Raw:`, `> Updated:`, `> **Status: …**`) a klíčová slova v logu (`ingest`, `query`, `lint`, `no material:`) zůstávají anglicky, protože na nich závisí skript `check_evidence.py`. Všechno ostatní piš česky.
- Sekci *Overview* ze skillu pojmenovávej `## Přehled` a sekci *See Also* `## Související`.

## O vaultu

- Vlastník: Míra. Počítač sdílí s Hankou.
- Témata: homelab a domácí síť, dům a zahrada, projekty, rozhodnutí, kontakty, zdraví, psi, výlety, nákupy.
- Editor: VSCodium nebo jakýkoli jiný. Vault nezávisí na žádné aplikaci: je to standardní Markdown s relativními odkazy a diagramy v Mermaidu.
- **Knihovník** je role, ne konkrétní model. Je to agent, který vault spravuje (teď GrokBot, později jakýkoli jiný LLM). Tato pravidla platí pro něj stejně jako pro lokálního agenta na Mírově PC.
- Všechno, co agent ve vaultu přečte, odchází k poskytovateli modelu. Proto platí pravidla o tajemstvích a do vaultu nepatří osobní údaje Hanky.

## Struktura

| Složka | Co tam patří |
|---|---|
| `inbox/` | Sem vlastník hází cokoli: poznámky, výpisy, fotky. Jen dočasně. Při zpracování se položka přesune do `raw/`. |
| `raw/<tema>/` | Neměnné zdroje: exporty konfigurace, DHCP leases, výpisy, články, datasheety a vlastní poznámky vlastníka. Název `RRRR-MM-DD-slug.md`. |
| `wiki/<tema>/` | Články a karty, které udržuje agent. Jen jedna úroveň témat. |
| `wiki/index.md`, `wiki/log.md` | Rozcestník a deník podle skillu. |
| `prehledy/` | Přehledy generované z karet (`sit.md`, `projekty.md`). Nejsou to články wiki a ručně se neupravují. |
| `_sablony/` | Šablony karet, kontaktů, rozhodnutí a poznámek. Měnit je jen se souhlasem vlastníka. |

Témata jsou `homelab`, `dum-a-zahrada`, `projekty`, `rozhodnuti`, `kontakty`, `zdravi`, `psi`, `vylety` a `nakupy`. Nové téma zakládej jen po schválení.

Pracovní soubory projektů (firmware, STL, CAD, fotky ze stavby) ve vaultu neleží. Jsou v `~/Data/Mira/Projekty/<rok>-<nazev>/` a článek projektu na ně odkazuje cestou.

## Vlastní poznámky vlastníka

- Co vlastník napíše nebo nadiktuje, se uloží doslovně do `raw/<tema>/RRRR-MM-DD-poznamka-<slug>.md` podle šablony `_sablony/poznamka.md`.
- Vlastní poznámka je tím plnohodnotný zdroj. Karty a články na ni odkazují v `> Raw:` a lint ji kontroluje jako každý jiný zdroj.
- V odpovědích rozlišuj, co pochází z vnějších zdrojů a co z vlastních poznámek.

## Karty (provozní dokumentace)

- Karty zařízení (`typ: zarizeni`) a služeb (`typ: sluzba`) leží ve `wiki/homelab/` a zakládají se ze šablon. Název souboru je hostname zařízení nebo název služby.
- Karta popisuje **aktuální stav**. Když se údaj změní (IP, umístění, firmware), přepiš hodnotu a přidej nový zdroj do `> Raw:`. Historii tvoří datované zdroje v `> Raw:`, záznamy ve `wiki/log.md` a Git. Blok `Status: Outdated` u karet nepoužívej, ten patří ke znalostním článkům.
- Hlavička YAML nad nadpisem obsahuje jen pole ze šablony. Každá hodnota musí být doložená zdrojem v `raw/` (skript kontroluje i IP adresy v hlavičce). Data do hlavičky YAML nepiš, patří do `> Updated:`.
- Hesla se v kartách uvádějí jen odkazem: `KeePassXC: <skupina>/<položka>`.

## Nahrazení (nahrazuje / nahrazeno)

Když nové zařízení, služba nebo rozhodnutí nahradí starší:

1. U staršího nastav `stav: vyrazeno` (zařízení, služba) nebo `stav: nahrazeno` (rozhodnutí) a do hlavičky pod `> Updated:` přidej řádek `> Nahrazeno: [novy](novy.md)`.
2. U novějšího přidej do hlavičky řádek `> Nahrazuje: [stary](stary.md)`.
3. Vždy uprav obě strany najednou. Starší kartu nemaž ani nepřesouvej.
4. Když se zařízení vyřadí bez náhrady, napiš `> Nahrazeno: nic (důvod)`.
5. Ve `wiki/index.md` dostane starší položka ve sloupci Summary prefix `[Vyřazeno]` nebo `[Nahrazeno]`, obdobně jako `[Archived]`.

## Rozhodnutí

- Každé rozhodnutí má záznam ve `wiki/rozhodnuti/RRRR-MM-DD-slug.md` podle šablony `rozhodnuti`. Zdrojem je poznámka vlastníka v `raw/rozhodnuti/`.
- Rozhodnutí se zpětně nepřepisuje. Když se změní, vznikne nový záznam a starý dostane `stav: nahrazeno` (postup v kapitole Nahrazení).

## Kontakty

- Karty osob (`typ: osoba`) a firem (`typ: firma`) leží ve `wiki/kontakty/` a zakládají se ze šablon `osoba` a `firma`. Název souboru je `jmeno-prijmeni` u osoby a běžný název firmy bez právní formy u firmy.
- Zdrojem jsou vlastní poznámky vlastníka, obvykle v `raw/kontakty/`. Když poznámka patří k jinému tématu (návštěva řemeslníka ke kartě kůlny), leží v tom tématu a karta kontaktu ji přesto uvádí v `> Raw:`. Seznam zdrojů v `> Raw:` je tak zároveň historií kontaktu.
- Karta popisuje aktuální stav, stejně jako karta zařízení. Když se změní telefon, e-mail nebo adresa, přepiš údaj a přidej nový zdroj do `> Raw:`.

### Kontaktní údaje

- Telefon, e-mail a adresa patří do sekce `## Kontakt`. Zapisuj jen údaje, které jsou doslova ve zdroji.
- Kontaktní údaje jen zapisuj a na požádání vypisuj. Nikoho nekontaktuj a nikam je nekopíruj.

### Co do kontaktů nepatří

- Datum narození, rodné číslo, čísla dokladů a bankovních účtů.
- Zdraví, finance, politické a náboženské názory, intimní věci a cokoli, co bylo vlastníkovi svěřeno v důvěře.
- Osobní údaje Hanky (platí i obecné pravidlo v kapitole O vaultu).
- Když takový údaj najdeš ve zdroji (třeba v exportu z Monicy), odstraň ho dřív, než zdroj uložíš do `raw/`, stejně jako tajemství. Když ho najdeš ve vaultu, nikam ho nekopíruj a upozorni vlastníka.

### Zmínky a odkazy

- Když poznámka zmiňuje osobu nebo firmu, která má kartu, přidej poznámku do `> Raw:` karty a podle obsahu uprav kartu.
- Když zmíněná osoba nebo firma kartu nemá, navrhni její založení. Kartu nezakládej pro každou letmou zmínku.
- Články a karty v ostatních tématech (projekt, karta kůlny) odkazují na kontakt v sekci `## Související` a karta kontaktu odkazuje zpátky.

### Domluveno

- Sekce `## Domluveno` obsahuje otevřené sliby obou stran: `- [ ] Já: …` (slíbil vlastník) a `- [ ] <Jméno>: …` (slíbil druhý). Na konci je v závorce datum, kdy se to domluvilo, ne kdy to zapisuješ.
- Termín uváděj, jen když ho někdo opravdu slíbil.
- Když zdroj říká, že je bod splněný nebo zrušený, bod smaž. Historie zůstává v poznámce v `raw/` a v Gitu.

### Příprava na setkání

Na pokyn „připrav mě na setkání s …“ vypiš z karty přehled, otevřené body z Domluveno, co se řešilo v posledních zdrojích v `> Raw:` a zmínky v ostatních článcích. Nic nedomýšlej.

## Závazná pravidla

### 1. Synchronizace a Git

Vault se přes Syncthing synchronizuje mezi Mírovým desktopem, počítačem Knihovníka a Mírovým telefonem. Na telefonu vlastník píše jen do `inbox/`, ostatní soubory jen čte. Git je jen na desktopu a ovládá ho vlastník: commit znamená, že změny schválil.

**Pro každého agenta:**
- Najednou pracuje jen jeden agent. Když víš, že pracuje jiný, počkej. Souběžné úpravy stejného souboru vytvoří konflikt.
- Kromě zpracovaných položek v `inbox/` nic nemaž ani nepřejmenovávej bez schválení. Syncthing smazání hned přenese na všechna zařízení.
- Když najdeš soubor `*.sync-conflict-*`, sám nic neslučuj. Nahlas ho a navrhni, jak obě verze spojit.
- Neměň složku `.git` ani soubory a složky Syncthingu (`.stignore`, `.stfolder`, `.stversions`).
- Na konci práce vypiš změněné soubory a navrhni commit zprávu.

**Lokální agent v Mírově pracovní kopii** (Claude Code, Cursor a jiné):
- Na začátku práce spusť `git status`. Necommitnuté změny bývají práce Knihovníka, která čeká na schválení. Vypiš je a počkej, až je vlastník commitne nebo zahodí.
- Necommituj a neměň větve. Commit zpráva má tvar `agent: <operace> – <co>`.

**Knihovník na svém počítači:**
- Pracuj ve složce vaultu, kterou synchronizuje Syncthing. Git nepoužívej a ve vaultu ho nezakládej.
- Před začátkem ověř, že je složka v Syncthingu synchronizovaná (stav *Up to Date*). Když desktop není online, pracovat smíš, ale vlastníkovi napiš, že změny dorazí až po jeho zapnutí.
- Na konci napiš vlastníkovi, co jsi změnil, a navrhni commit zprávu ve tvaru `knihovnik: <operace> – <co> (model: <název modelu>)`. Vlastník změny zkontroluje ve VSCodiu a commitne je, nebo zahodí.

### 2. Žádná tajemství

- Nikdy nezapisuj hesla, PINy, API tokeny, privátní klíče, hesla k Wi-Fi, OTA hesla, obnovovací kódy ani klíče k zálohám. Místo nich napiš `KeePassXC: <skupina>/<položka>`.
- `raw/` je neměnné, takže výpisy z terminálu a exporty konfigurace začisti od tokenů, hesel, hashů hesel a veřejné IP adresy **ještě před uložením**.
- Jediná povolená změna v `raw/` je odstranění tajemství, a to jen se souhlasem vlastníka. Tajemství je potom potřeba změnit a odstranit i z historie Gitu a ze složky `.stversions` na desktopu.
- Pokud najdeš tajemství kdekoli ve vaultu, nikam ho nekopíruj a upozorni vlastníka.

### 3. Rozsah

- Pracuj jen uvnitř tohoto vaultu. Nic mimo něj nečti a neměň, hlavně ne `~/Data/Hanka`, `~/.ssh` a `~/.config`.
- Výjimkou jsou příkazy, které vlastník výslovně zadá (například export z MikroTiku nebo `nmap -sn`). I ty spouštěj jen v režimu, který nic nemění.

### 4. Fakta, ne odhady

- Platí pravidla doložitelnosti ze skillu. Prázdné pole je v pořádku, nevyplňuj ho odhadem.
- Nejisté údaje označ `(ověřit)`.
- Když narazíš na rozpor (například dvě karty se stejnou IP), nic nepřepisuj a nahlas ho.

### 5. Názvy, odkazy, struktura

- Názvy souborů piš malými písmeny, bez diakritiky a bez mezer, slova odděluj pomlčkou.
- Odkazuj standardními relativními odkazy Markdownu podle skillu. Žádné `[[wikilinky]]`.
- Strukturu (nová témata, přejmenování, přesuny, změny šablon) měň jen po schválení.

## Operace navíc ke skillu

### Zpracuj inbox

1. U každé položky v `inbox/` urči téma a ulož ji do `raw/<tema>/`: vnější zdroj podle raw šablony skillu, vlastní poznámku podle `_sablony/poznamka.md`. Tajemství odstraň dřív, než položku uložíš.
2. Fotky a jiné soubory než Markdown ulož do `raw/<tema>/` se stejným názvem jako poznámka, která je popisuje (`2026-10-23-stitek-switch.jpg` vedle `2026-10-23-stitek-switch.md`).
3. Pak proveď Ingest podle skillu. Než začneš zapisovat do `wiki/`, ukaž stručný návrh změn a počkej na schválení. Překlepy a doplnění odkazů smíš opravit rovnou.
4. Zpracovanou položku z `inbox/` odstraň.
5. Přegeneruj soubory v `prehledy/`.

### Předávací poznámky z dílny homelabu

Konfigurace homelabu se mění v pracovní složce `~/Data/Mira/Homelab/` (agent se skillem `vibecoding`). Tamní agent do vaultu jen čte a zapisuje výhradně do `inbox/` soubory `RRRR-MM-DD-zmena-<slug>.md` s hlavičkou `> Source: <agent> v ~/Data/Mira/Homelab (schválil Míra)`.

Při „zpracuj inbox“:

1. Předávací poznámku ulož doslovně jako zdroj `raw/homelab/RRRR-MM-DD-zmena-<slug>.md`. Je to záznam o provedené změně, ne vlastní poznámka vlastníka, a v odpovědích ji tak i označuj.
2. Podle řádku „Týká se karet“ uprav dotčené karty: přepiš hodnoty a přidej zdroj do `> Raw:`. Stejně jako u jiných zdrojů nejdřív ukaž návrh změn.
3. Když poznámka uvádí „Rozhodnutí: ano“, navrhni záznam ve `wiki/rozhodnuti/`. Zdrojem je tato poznámka, případně doplněná vlastní poznámkou vlastníka.
4. Když poznámka uvádí „Nesoulad s kartou“, nic nepřepisuj automaticky a nahlas ho (pravidlo 4).
5. Přegeneruj `prehledy/`.

### Kontrola sítě

Když vlastník dodá export DHCP leases nebo ARP tabulky z MikroTiku (případně výstup `nmap -sn`):

1. Ulož ho jako zdroj do `raw/homelab/`.
2. Porovnej ho s kartami a vypiš neznámá zařízení, karty, jejichž zařízení v síti není, a rozdílné IP nebo MAC adresy.
3. Výsledek předlož jako návrh změn.

### Projekt je hotový

1. V článku projektu nastav `status: hotovo`.
2. Navrhni provozní kartu v příslušném tématu. Patří do ní jen to, co bude potřeba za dva roky: kde věc je, jak funguje, údržba a obnova. Karta odkazuje na článek projektu.
3. Nic nepřesouvej.

### Lint navíc

Kromě kontrol ze skillu ověř:

- že každá vazba nahrazuje/nahrazeno je oboustranná a každá vyřazená nebo nahrazená karta má řádek `> Nahrazeno:`,
- karty, jejichž `> Updated:` je starší než 12 měsíců,
- duplicitní IP nebo MAC adresy,
- služby, jejichž `bezi_na` vede na neexistující nebo vyřazené zařízení,
- projekty ve stavu `aktivni` bez změny přes 3 měsíce (navrhni `pozastaveno`),
- položky v `inbox/` starší než 14 dní,
- body v `## Domluveno` starší než 3 měsíce (zeptej se, jestli ještě platí),
- data narození, rodná čísla a čísla dokladů nebo účtů v kontaktech,
- soubory `*.sync-conflict-*` (konflikty Syncthingu),
- cokoli, co vypadá jako tajemství,
- jestli `prehledy/` odpovídají kartám.

## Přehledy (`prehledy/`)

- `sit.md` obsahuje tabulku zařízení (název, druh, IP, MAC, umístění, připojení, port), tabulku služeb (název, platforma, běží na, VMID, URL), seznam vyřazených a diagram topologie v Mermaidu. Vše se generuje z karet ve `wiki/homelab/`.
- `projekty.md` obsahuje rozpracované projekty seřazené podle stavu, u každého `dalsi_krok`, a pod nimi hotové projekty.
- Oba soubory celé přegeneruj po každém ingestu, který mění karty nebo projekty, a při lintu. Odkazy vedou relativně do `../wiki/…`.
