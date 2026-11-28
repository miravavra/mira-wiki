# Chytré spínací moduly Shelly vs Sonoff, termostat a kotel

> Source: Rozbor Claude Opus 5.5 (kontext Míra)
> Collected: 2026-11-19
> Published: 2026-11-19

## Kontext (moje situace)

- Home Assistant + Zigbee2MQTT → preferuji Zigbee
- Mám elektrikářskou kvalifikaci
- Nulový vodič všude k dispozici (moduly bez nuláku jen pro informaci)
- Kotel: Immergas Zeus Mini (~20 let, plyn, integrovaný zásobník ~50 l)
- Termostat: Salus Euro Thermo 093 (bateriový 2× AA, omezený plánovač)
- Plán: v blízké době výměna kotle za kondenzační plynový s OpenThermem (typ zatím nevybrán)

## 1. Shelly vs Sonoff – rozdíly značek

| | Shelly | Sonoff |
|---|---|---|
| Protokoly | Gen4: Wi-Fi + BT + Zigbee **nebo** Matter v jednom kusu | Každý model jen jeden protokol (Zigbee / Matter přes Wi-Fi / Wi-Fi eWeLink) |
| Lokální ovládání | Webové rozhraní v zařízení, HTTP API, MQTT, skripty, KNX | Zigbee lokálně (Z2M/ZHA), Wi-Fi verze přes eWeLink |
| Měření | Řada PM | Jen vybrané modely (MINI-ZB1GSP, stmívače, DIN) |
| Ochrany | Přehřátí, u PM i přepětí, nadproud, přetížení | U běžných MINI výrobce neuvádí |
| Bezpot. kontakt | Shelly 1 / 1 Mini – i 230 V, až 16 A | MINI-D / MINI-ZBD jen 12–24 V DC, 2 A |
| Cena | Vyšší | Nižší |

**Shelly Gen4 a Zigbee:** dodávají se v režimu Matter → pro Z2M přepnout na Zigbee (webové rozhraní: „Switch to Zigbee“, nebo 5× stisk tlačítka). Wi-Fi může běžet souběžně, Bluetooth se musí vypnout. Zpočátku byl Zigbee režim hlášen jako zabugovaný, před větším nákupem ověřit stav. Alternativa: nechat Shelly na Wi-Fi (nativní lokální integrace v HA).

**Sonoff v Z2M:** všechny moduly plně podporované bez externích převodníků. V ZHA potřebují MINI-ZB1GSP a MINI-ZB2GS vlastní quirk.

Instalace Shelly: nestohovat na sebe, mezi moduly min. 1 cm kvůli teplu.

## 2. Klíčové modely

### Shelly

- **1 Mini Gen4** – 8 A, bezpot. kontakt, bez měření
- **1PM Mini Gen4** – 8 A, měření, NE bezpot.
- **1 Gen4** – 16 A AC / 10 A DC, bezpot. kontakt, napájení 230 V AC / 24–48 V DC / 12 V DC → univerzální (kotel, brána, stykače)
- **1PM Gen4** – 16 A s měřením
- **2PM Gen4** – 2× 10 A (16 A celkem), měření po kanálech, rolety a žaluzie s lamelami, detekce překážky
- **1L / 2L Gen3** – bez nuláku (Gen4 verze představeny na L+B 2026)
- **Dimmer Gen3** – stmívač, i bez nuláku
- **i4 Gen3** – 4 vstupy, vícenásobné stisky → scény
- **Pro 1PM / 2PM / 4PM / Pro 3** – DIN lišta, LAN

### Sonoff

- **ZBMINIR2** – Zigbee router, 10 A, detach relay, levný „tahoun“
- **ZBMINIL2** – bez nuláku, 6 A, end device (neposiluje síť)
- **MINIR4 / MINIR4M** – Wi-Fi / Matter, 10 A
- **MINI-ZB2GS / MINI-2GS** – 2 kanály, 10 A/kanál, 16 A celkem
- **MINI-ZB2GS-L** – 2 kanály bez nuláku
- **MINI-ZB1GSP** – 16 A s měřením, router
- **MINI-ZBRBS / MINI-RBS** – rolety, motor do 1 A
- **MINI-ZBD / MINI-D** – bezpot. NO/NC, jen 12–24 V DC, 2 A
- **MINI-ZBDIM / MINI-DIM** – stmívač 400 W, potřebuje nulák
- **BASIC-1GSP / BASIC-ZB1GSP** – DIN, 32 A, měření

## 3. Doporučení podle účelu (zkráceně)

- Světlo s nulákem v Zigbee síti → **Sonoff ZBMINIR2**
- Dva okruhy → **MINI-ZB2GS** (nebo Shelly 2PM Gen4, pokud chci měření)
- Rolety, žaluzie → **Shelly 2PM Gen4** (jednoznačně lepší)
- Brána, garáž, kotel (bezpot. kontakt) → **Shelly 1 Gen4** (zvládne i 230 V)
- Spotřebič s měřením do 16 A → **MINI-ZB1GSP** nebo Shelly 1PM Gen4
- Rozvaděč → Shelly Pro / Sonoff BASIC-ZB1GSP
- Stmívání bez nuláku → jen Shelly Dimmer

## 4. Bezpotenciálový kontakt – princip

- Kontakt relé je galvanicky oddělený od napájení modulu, jen spojí dvě svorky jako tlačítko. Napětí v obvodu dodává připojené zařízení.
- Opak: potenciálový (mokrý) výstup → na výstupu je přímo napájecí fáze (230 V).
- Použití: vstupy pohonů bran, termostatové svorky kotle, cívky stykačů na jiné napětí, vstupy rekuperace a alarmu, nízkonapěťové obvody.
- Shelly 1 jde použít i „mokře“ (propojit L → I). Modul s měřením (PM) bezpotenciálový být nemůže.
- Pro bránu nastavit impulsní režim (auto-off / inching, 0,5–1 s).
- NO = při aktivaci spojí, NC = při aktivaci rozpojí.
- Vždy hlídat zatížitelnost kontaktu (Sonoff MINI-D jen 24 V DC / 2 A).

## 5. Nákup na Black Friday (univerzální)

- **Sonoff ZBMINIR2** – víc kusů (světla, posílení Zigbee sítě)
- **Sonoff MINI-ZB2GS** – dvojité vypínače
- **Sonoff MINI-ZB1GSP** – spotřebiče s měřením
- **Shelly 1 Gen4** – 1–2 ks (kotel, brána)
- **Shelly 2PM Gen4** – jen pokud rolety
- Referenční ceny: Shelly 1 Gen4 při uvedení 18,50 €, 1PM 21 €, 1 Mini 15,50 €, 1PM Mini 17,50 €; ZBMINIR2 ~12,90 USD

## 6. Kotel Immergas Zeus Mini – připojení

- Pouze vstup **On/Off** (žádný OpenTherm, žádná modulace z termostatu)
- Manuál: jeden prvek (termostat nebo časovač) → **svorky 6 a 9**, odstranit **propojku P1**. Termostat i časovač → termostat 8–9, časovač 6–7.
- **TODO: změřit napětí na svorkách 6–9** (u starých kotlů může být 230 V → Sonoff MINI-ZBD nevhodný, Shelly 1 Gen4 OK vždy)
- Vstup termostatu ovládá jen topení; ohřev zásobníku si kotel řídí sám.

## 7. Teploměry (čidla pro termostat v HA)

SNZB-02 = teploměr a vlhkoměr, NE termostat (logika běží v HA).

| Model | Popis | Cena |
|---|---|---|
| SNZB-02D | 2,5" LCD, ±0,2 °C, CR2450 ~2 roky | ~14–16 € |
| SNZB-02P | bez displeje, ±0,2 °C, baterie až 4 roky | ~12 € |
| SNZB-02WD | LCD, IP65 – koupelna, venku | ~20–24 € |
| SNZB-02LD | LCD, IP65, sonda 1,5 m | ~18–20 € |

- Kalibrovat offset v Z2M.
- Konkurence: Aqara T1 (malý, měří i tlak, dražší); levné Tuya/Moes (kolísavá kvalita); **Moes BHT-002-GCLZB** = skutečný Zigbee nástěnný termostat s bezpot. kontaktem 3 A, ale **potřebuje 230 V na zdi** a má přesnost jen ±0,5 °C.
- **Volba: SNZB-02D** (Salus je bateriový → u termostatu jsou jen 2 vodiče, bez napájení).

## 8. Plánovaná architektura TEĎ (starý kotel)

1. SNZB-02D v referenční místnosti (+ volitelně SNZB-02P jinde)
2. Shelly 1 Gen4 u kotle, kontakt I–O na svorky 6–9 místo P1
3. HA `generic_thermostat` + plán (Scheduler card / automatizace), `min_cycle_duration` 5–10 min
4. **Záloha:** Salus 093 paralelně na stejné dva vodiče, nastavit 15–16 °C (logické NEBO)
5. Stav po výpadku proudu: vypnuto, nebo obnovit předchozí
6. Ovládání pro domácnost: tablet s dashboardem / Zigbee tlačítko (SNZB-01P)
7. Volitelně Zigbee hlavice (Sonoff TRVZB) + Better Thermostat (HACS). V referenční místnosti nechat aspoň jeden radiátor bez hlavice.

## 9. Budoucnost – nový kotel s OpenThermem

- Hlavní cesta: **ESPHome (oficiální komponenta OpenTherm, režim master) + adaptér DIYLESS nebo Ihor Melnyk** → modulace výkonu, do HA telemetrie (plamen, modulace, výstup/zpátečka, teplá voda, tlak, poruchy)
- Alternativa: **OpenTherm Gateway** (pokud zůstane fyzický OT termostat)
- Zigbee OpenTherm termostat bez cloudu prakticky neexistuje → kotel přes ESPHome (Wi-Fi, lokálně), čidla zůstanou Zigbee
- Přidat lokální čidlo k ESP (DS18B20) jako zálohu pro výpadek HA
- **Při výběru kotle ověřit skutečnou podporu OpenThermu** v instalačním návodu (logo OT). Některé značky mají proprietární sběrnici a OT jen přes modul. Adaptér nikdy nepřipojovat na proprietární sběrnici.
- Co se přenese: čidla SNZB + logika v HA. Shelly 1 Gen4 se uvolní na jiné použití (cirkulační čerpadlo, brána).

## TODO

- [ ] Změřit napětí na svorkách 6–9 kotle (bez propojky P1, za provozu)
- [ ] Black Friday: ZBMINIR2 (×N), MINI-ZB2GS, MINI-ZB1GSP, Shelly 1 Gen4 (×1–2), SNZB-02D (+ SNZB-02P)
- [ ] Zapojit Shelly 1 Gen4 ke kotli, Salus paralelně jako zálohu
- [ ] Nastavit `generic_thermostat` + plán v HA
- [ ] Vybrat nový kondenzační kotel s nativním OpenThermem
- [ ] Po výměně kotle: ESPHome + OpenTherm adaptér

## Otevřené otázky

- Jaké napětí je na termostatové smyčce Zeus Mini?
- Shelly Gen4 v Zigbee režimu, nebo raději na Wi-Fi?
- Hlavice na radiátory (zónování) ano / ne?
- Konkrétní model nového kotle?

## Zdroje

- SmartHomeScene – přehled modulů Sonoff: https://smarthomescene.com/top-picks/sonoff-switch-modules-explained-specs-prices-and-buying-guide/
- Shelly 2PM Gen4: https://www.shelly.com/products/shelly-2pm-gen4
- Shelly 1 Gen4 (specifikace): https://shellystore.co.uk/?p=137679
- Shelly Gen4 launch a ceny (CNX): https://www.cnx-software.com/2025/03/24/shelly-launches-gen4-multi-protocol-smart-switch-family-with-wi-fi-bluetooth-zigbee-and-matter/
- Shelly Gen4 Zigbee režim (HA komunita): https://community.home-assistant.io/t/shelly-gen4-zigbee-mode/888242
- Z2M – Shelly 2PM Gen4: https://www.zigbee2mqtt.io/devices/S4SW-002P16EU-SWITCH.html
- Immergas Zeus Mini – manuál (str. 79): https://www.manualslib.es/manual/309898/Immergas-Zeus-Mini.html?page=79
- Sonoff – výběr teploměrů: https://sonoff.tech/blogs/news/home-assistant-temperature-humidity-sensor-setup-and-automation-guide
- Recenze SNZB-02D/02WD: https://raspberry.tips/en/smart-home/sonoff-snzb-02d-snzb-02wd-review-home-assistant
- Moes BHT-002-GCLZB: https://www.domadoo.fr/en/smart-home-thermostat/5781-moes-white-zigbee-smart-thermostat-for-3a-watergaz-boiler-bht-002-gclzb.html
- OpenTherm + ESP32 + HA: https://esp32.co.uk/opentherm-gateway-esp32-home-assistant/
- ESPHome OpenTherm (FreeBear-nc): https://github.com/FreeBear-nc/esphome-opentherm
- Zigbee + OpenTherm (HA komunita): https://community.home-assistant.io/t/thermostat-with-opentherm-and-zigbee/494213
