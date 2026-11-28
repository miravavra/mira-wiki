# Ovládání kotle a vytápění přes Home Assistant

> Sources: Rozbor Claude Opus 5.5 (kontext Míra), 2026-11-19; GrokBot (chat s Mírou), 2026-10-18
> Raw: [Chytré spínací moduly Shelly vs Sonoff, termostat a kotel](../../raw/homelab/2026-11-19-shelly-vs-sonoff-termostat-kotel.md); [Doporučení termostatů a ovládání kotle (GrokBot)](../../raw/homelab/2026-10-18-grokbot-termostaty-zigbee-kotel.md)
> Updated: 2026-11-19

## Přehled

Plán chytrého řízení vytápění v Home Assistantu ve dvou fázích: nejprve spínání stávajícího plynového kotle Immergas Zeus Mini pomocí bezpotenciálového kontaktu Shelly 1 Gen4 s paralelní zálohou stávajícího termostatu Salus Euro Thermo 093, a po budoucí výměně kotle přechod na modulaci výkonu přes OpenTherm pomocí ESPHome.

## Stávající stav

- **Kotel:** Immergas Zeus Mini (~20 let, plyn, integrovaný zásobník ~50 l)
- **Termostat:** Salus Euro Thermo 093 (bateriový 2× AA, omezený plánovač; u termostatu jsou jen 2 vodiče bez napájení)
- **Řídicí prostředí:** Home Assistant + Zigbee2MQTT (preference Zigbee)

## Připojení kotle Immergas Zeus Mini

- Kotel má pouze vstup **On/Off** (žádný OpenTherm ani modulace z termostatu).
- Podle manuálu (str. 79):
  - jeden prvek (termostat nebo časovač) se připojuje na **svorky 6 a 9** po odstranění **propojky P1**,
  - při kombinaci obou prvků jde termostat na **8–9** a časovač na **6–7**.
- Vstup termostatu ovládá jen topení; ohřev zásobníku si kotel řídí sám.
- **Před zapojením změřit napětí na svorkách 6–9** (bez propojky P1, za provozu) — u starších kotlů může být na smyčce 230 V, takže Sonoff MINI-ZBD je nevhodný, zatímco Shelly 1 Gen4 vyhoví vždy.

## Plánovaná architektura pro stávající kotel

1. **Čidlo teploty:** [Sonoff SNZB-02D](https://www.alza.cz/sonoff-zb-snzb-02d-smart-temperature-humidity-sensor-d7792041.htm) (399 Kč, s kódem ALZADNY15 za 339 Kč) v referenční místnosti (dá se pověsit místo starého termostatu; volitelně SNZB-02P v dalších místnostech), zkalibrovat offset v Z2M.
2. **Spínání kotle:** Shelly 1 Gen4 u kotle, bezpotenciálový kontakt I–O na svorky 6–9 místo P1. Jako Zigbee alternativa se suchým kontaktem pro Zigbee2MQTT připadá v úvahu [Aqara Dual Relay Module T2](https://www.chytrobot.cz/aqara-dual-relay-module-t2/) (739 Kč; potřebuje napájení 230 V v krabici u kotle — celá sada s SNZB-02D vyjde zhruba na 1 080 Kč).
3. **Logika v HA:** `generic_thermostat` nebo **Versatile Thermostat** + časový plán (Scheduler card / automatizace), `min_cycle_duration` 5–10 min. Doporučená bezpečnostní automatizace: vypnout topení, když teploměr přestane hlásit.
4. **Hardwarová záloha:** Stávající Salus 093 ponechat paralelně na stejných dvou vodičích a nastavit na 15–16 °C (logické NEBO).
5. **Chování po výpadku proudu:** Nastavit vypnuto, nebo obnovit předchozí stav.
6. **Ovládání v domácnosti:** Tablet s dashboardem nebo Zigbee tlačítko (SNZB-01P).
7. **Zónování (volitelně):** Zigbee hlavice (Sonoff TRVZB) + Better Thermostat (HACS); v referenční místnosti nechat alespoň jeden radiátor bez hlavice.

## Budoucí přechod na nový kondenzační kotel (OpenTherm / eBUS)

- **Hlavní cesta (OpenTherm):** ESPHome (oficiální komponenta OpenTherm, režim master) + adaptér DIYLESS nebo Ihor Melnyk → modulace výkonu a telemetrie do HA (plamen, modulace, výstup/zpátečka, teplá voda, tlak, poruchy). OpenTherm používají např. Baxi, Viessmann a novější Immergas.
- **Alternativa pro OpenTherm:** [OpenTherm Gateway](https://www.nodo-shop.nl/en/our-products/326-opentherm-gateway-builder.html) (29,50 €) pro plynulé řízení výkonu z HA (případně při zachování fyzického OT termostatu).
- **Sběrnice eBUS (Vaillant, Protherm):** Tyto značky místo OpenThermu používají vlastní sběrnici eBUS; pro připojení k HA existuje [eBUS adaptér](https://www.elecrow.com/ebus-adapter-shield-c6.html) za 26,50 USD.
- **Protokoly:** Zigbee OpenTherm termostat bez cloudu prakticky neexistuje — kotel poběží lokálně přes ESPHome (Wi-Fi), pokojová čidla zůstanou Zigbee.
- **Záloha při výpadku HA:** Přidat k ESP lokální čidlo DS18B20.
- **Výběr kotle:** V instalačním návodu ověřit skutečnou podporu OpenThermu (logo OT). Některé značky používají proprietární sběrnici a OT jen přes modul; adaptér nikdy nepřipojovat na proprietární sběrnici.
- **Přenositelnost:** Čidla SNZB a logika v HA zůstanou; uvolněný Shelly 1 Gen4 lze využít jinde (cirkulační čerpadlo, brána).

## Zvažované alternativy: hotové nástěnné termostaty

- **[tado X kabelový termostat Starter Kit](https://www.alza.cz/tado-chytry-kabelovy-termostat-x-starter-kit-2-gen-d13532120.htm)** (4 799 Kč) – stačí mu stávající dva vodiče a umí OpenTherm, ale není na Zigbee; do HA se lokálně připojí jen omezeně přes Matter a bez internetu přestává spolehlivě fungovat.
- **Zigbee nástěnné termostaty** (např. MOES) – potřebují napájení 230 V přímo u termostatu, které na zdi není.

## TODO a otevřené otázky

- [ ] Změřit napětí na svorkách 6–9 kotle (bez propojky P1, za provozu)
- [ ] Nakoupit moduly a čidla na Black Friday (viz související přehled)
- [ ] Zapojit Shelly 1 Gen4 ke kotli se Salusem paralelně jako zálohou
- [ ] Nastavit `generic_thermostat` a plán v HA
- [ ] Vybrat nový kondenzační kotel s nativním OpenThermem a po výměně nasadit ESPHome + OpenTherm adaptér

Otevřené otázky:
- Jaké napětí je na termostatové smyčce Zeus Mini?
- Provozovat Shelly Gen4 v Zigbee režimu, nebo na Wi-Fi?
- Použít hlavice na radiátory (zónování) ano / ne?
- Jaký konkrétní model nového kotle vybrat?

## Související

- [Chytré spínací moduly Shelly vs. Sonoff a čidla teploty](../nakupy/shelly-vs-sonoff.md)
- [Chytrý termostat a ovládání kotle (projekt)](../projekty/2026-termostat.md)
