# Chytré spínací moduly Shelly vs. Sonoff a čidla teploty

> Sources: Rozbor Claude Opus 5.5 (kontext Míra), 2026-11-19; GrokBot (chat s Mírou), 2026-10-18
> Raw: [Chytré spínací moduly Shelly vs Sonoff, termostat a kotel](../../raw/homelab/2026-11-19-shelly-vs-sonoff-termostat-kotel.md); [Doporučení termostatů a ovládání kotle (GrokBot)](../../raw/homelab/2026-10-18-grokbot-termostaty-zigbee-kotel.md)
> Updated: 2026-11-19

## Přehled

Srovnání chytrých spínacích modulů Shelly a Sonoff a Zigbee teploměrů řady SNZB-02 pro instalaci s Home Assistantem a Zigbee2MQTT (všude k dispozici nulový vodič). Sonoff vyhrává poměrem cena/výkon u běžných Zigbee spínačů, zatímco Shelly je silnější u bezpotenciálového kontaktu na 230 V, rolet a vestavěných ochran.

## Rozdíly značek

| Oblast | Shelly | Sonoff |
|---|---|---|
| Protokoly | Gen4: Wi-Fi + BT + Zigbee **nebo** Matter v jednom kusu | Každý model jen jeden protokol (Zigbee / Matter přes Wi-Fi / Wi-Fi eWeLink) |
| Lokální ovládání | Webové rozhraní v zařízení, HTTP API, MQTT, skripty, KNX | Zigbee lokálně (Z2M/ZHA), Wi-Fi verze přes eWeLink |
| Měření | Řada PM | Jen vybrané modely (MINI-ZB1GSP, stmívače, DIN) |
| Ochrany | Přehřátí, u PM i přepětí, nadproud, přetížení | U běžných MINI výrobce neuvádí |
| Bezpotenciálový kontakt | Shelly 1 / 1 Mini – i 230 V, až 16 A | MINI-D / MINI-ZBD jen 12–24 V DC, 2 A |
| Cena | Vyšší | Nižší |

- **Shelly Gen4 a Zigbee:** Moduly se dodávají v režimu Matter; pro Z2M je potřeba přepnout na Zigbee (ve webovém rozhraní „Switch to Zigbee“ nebo 5× stisk tlačítka). Wi-Fi může běžet souběžně, Bluetooth se musí vypnout. Zpočátku byl Zigbee režim hlášen jako zabugovaný (před větším nákupem ověřit aktuální stav; alternativou je nativní lokální Wi-Fi integrace v HA).
- **Sonoff v Z2M:** Všechny moduly jsou plně podporované bez externích převodníků (v ZHA potřebují MINI-ZB1GSP a MINI-ZB2GS vlastní quirk).
- **Instalace Shelly:** Moduly nestohovat na sebe, mezi nimi nechávat min. 1 cm kvůli teplu.

## Klíčové modely

### Shelly

- **1 Mini Gen4** – 8 A, bezpotenciálový kontakt, bez měření
- **1PM Mini Gen4** – 8 A, měření, není bezpotenciálový
- **1 Gen4** – 16 A AC / 10 A DC, bezpotenciálový kontakt, napájení 230 V AC / 24–48 V DC / 12 V DC (univerzální pro kotel, bránu, stykače)
- **1PM Gen4** – 16 A s měřením
- **2PM Gen4** – 2× 10 A (16 A celkem), měření po kanálech, rolety a žaluzie s lamelami, detekce překážky
- **1L / 2L Gen3** – bez nuláku (Gen4 verze představeny na L+B 2026)
- **Dimmer Gen3** – stmívač, i bez nuláku
- **i4 Gen3** – 4 vstupy, vícenásobné stisky pro scény
- **Pro 1PM / 2PM / 4PM / Pro 3** – DIN lišta, LAN

### Sonoff

- **ZBMINIR2** – Zigbee router, 10 A, detach relay, levný „tahoun“
- **ZBMINIL2** – bez nuláku, 6 A, end device (neposiluje síť)
- **MINIR4 / MINIR4M** – Wi-Fi / Matter, 10 A
- **MINI-ZB2GS / MINI-2GS** – 2 kanály, 10 A/kanál, 16 A celkem
- **MINI-ZB2GS-L** – 2 kanály bez nuláku
- **MINI-ZB1GSP** – 16 A s měřením, router
- **MINI-ZBRBS / MINI-RBS** – rolety, motor do 1 A
- **MINI-ZBD / MINI-D** – bezpotenciálový NO/NC, jen 12–24 V DC, 2 A
- **MINI-ZBDIM / MINI-DIM** – stmívač 400 W, potřebuje nulák
- **BASIC-1GSP / BASIC-ZB1GSP** – DIN, 32 A, měření

## Doporučení podle účelu

- Světlo s nulákem v Zigbee síti → **Sonoff ZBMINIR2**
- Dva okruhy → **MINI-ZB2GS** (nebo **Shelly 2PM Gen4**, pokud je potřeba měření)
- Rolety a žaluzie → **Shelly 2PM Gen4**
- Brána, garáž, kotel (bezpotenciálový kontakt) → **Shelly 1 Gen4** (zvládne i 230 V); pro kotel je Zigbee alternativou se suchým kontaktem také **[Aqara Dual Relay Module T2](https://www.chytrobot.cz/aqara-dual-relay-module-t2/)** (739 Kč, funguje v Zigbee2MQTT, vyžaduje napájení 230 V)
- Spotřebič s měřením do 16 A → **MINI-ZB1GSP** nebo **Shelly 1PM Gen4**
- Rozvaděč → **Shelly Pro** / **Sonoff BASIC-ZB1GSP**
- Stmívání bez nuláku → jen **Shelly Dimmer**

## Bezpotenciálový kontakt – princip

- Kontakt relé je galvanicky oddělený od napájení modulu a pouze spojuje dvě svorky jako tlačítko; napětí v obvodu dodává připojené zařízení. Opakem je potenciálový (mokrý) výstup s napájecí fází 230 V přímo na výstupu.
- Použití: vstupy pohonů bran, termostatové svorky kotle, cívky stykačů na jiné napětí, vstupy rekuperace a alarmu, nízkonapěťové obvody.
- Shelly 1 lze použít i „mokře“ (propojit L → I). Modul s měřením (PM) bezpotenciálový být nemůže.
- Pro bránu nastavit impulsní režim (auto-off / inching, 0,5–1 s).
- NO při aktivaci spojí, NC při aktivaci rozpojí. Vždy hlídat zatížitelnost kontaktu (Sonoff MINI-D zvládne jen 24 V DC / 2 A).

## Teploměry Sonoff SNZB-02 (čidla pro termostat v HA)

Řada SNZB-02 jsou teploměry a vlhkoměry, nikoli termostaty (řídicí logika běží v HA). Offset je vhodné zkalibrovat v Z2M.

| Model | Popis | Referenční cena |
|---|---|---|
| SNZB-02D | 2,5" LCD, ±0,2 °C, CR2450 ~2 roky | ~14–16 € (Alza 399 Kč; s kódem ALZADNY15 za 339 Kč) |
| SNZB-02P | bez displeje, ±0,2 °C, baterie až 4 roky | ~12 € |
| SNZB-02WD | LCD, IP65 – koupelna, venku | ~20–24 € |
| SNZB-02LD | LCD, IP65, sonda 1,5 m | ~18–20 € |

- Konkurence: Aqara T1 (malý, měří i tlak, dražší), levné Tuya/Moes (kolísavá kvalita), **Moes BHT-002-GCLZB** (skutečný Zigbee nástěnný termostat s bezpotenciálovým kontaktem 3 A, ale potřebuje 230 V na zdi a má přesnost jen ±0,5 °C), **[tado X kabelový termostat Starter Kit](https://www.alza.cz/tado-chytry-kabelovy-termostat-x-starter-kit-2-gen-d13532120.htm)** (4 799 Kč – stačí 2 vodiče a umí OpenTherm, ale bez Zigbee, jen omezený Matter a bez internetu přestává spolehlivě fungovat).
- Pro stávající rozvod bez napájení na zdi vychází jako vhodná volba **SNZB-02D** (+ případně **SNZB-02P** do dalších místností).

## Nákupní seznam na Black Friday

- **Sonoff ZBMINIR2** – více kusů (světla, posílení Zigbee sítě); referenční cena ~12,90 USD
- **Sonoff MINI-ZB2GS** – dvojité vypínače
- **Sonoff MINI-ZB1GSP** – spotřebiče s měřením
- **Shelly 1 Gen4** – 1–2 ks (kotel, brána); referenční cena při uvedení 18,50 € (pro srovnání: 1PM 21 €, 1 Mini 15,50 €, 1PM Mini 17,50 €)
- **Shelly 2PM Gen4** – jen v případě rolet
- **SNZB-02D** (+ případně **SNZB-02P**)

## Související

- [Ovládání kotle a vytápění přes Home Assistant](../homelab/ovladani-kotle-home-assistant.md)
