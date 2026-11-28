---
typ: projekt
status: aktivni
dalsi_krok: Změřit napětí na svorkách 6–9 kotle Immergas Zeus Mini (bez propojky P1, za provozu)
---

# Chytrý termostat a ovládání kotle

> Sources: Rozbor Claude Opus 5.5 (kontext Míra), 2026-11-19; GrokBot (chat s Mírou), 2026-10-18
> Raw: [Chytré spínací moduly Shelly vs Sonoff, termostat a kotel](../../raw/homelab/2026-11-19-shelly-vs-sonoff-termostat-kotel.md); [Doporučení termostatů a ovládání kotle (GrokBot)](../../raw/homelab/2026-10-18-grokbot-termostaty-zigbee-kotel.md)
> Updated: 2026-11-19

## Přehled

Zprovoznit chytré řízení topení v Home Assistantu: nejprve pro stávající kotel Immergas Zeus Mini (bezpotenciálové spínání přes Shelly 1 Gen4, čidlo SNZB-02D a paralelní záloha Salus 093) a následně po výměně kotle přejít na modulaci přes OpenTherm (ESPHome).

## Soubory

Pracovní soubory (firmware, STL, CAD, fotky): `~/Data/Mira/Projekty/2026-termostat/`

## Postup a poznámky

### Fáze 1 – stávající kotel (Immergas Zeus Mini)

- [ ] Změřit napětí na svorkách 6–9 kotle (bez propojky P1, za provozu)
- [ ] Rozhodnout režim Shelly Gen4 (Zigbee vs. Wi-Fi) a zda použít hlavice na radiátory (Sonoff TRVZB)
- [ ] Zapojit Shelly 1 Gen4 (kontakt I–O na svorky 6–9 místo P1), Salus 093 ponechat paralelně na stejných dvou vodičích a nastavit na 15–16 °C jako zálohu
- [ ] Umístit SNZB-02D do referenční místnosti (+ volitelně SNZB-02P do dalších) a zkalibrovat offset v Z2M
- [ ] Nastavit v HA `generic_thermostat` (nebo `Versatile Thermostat`) + plán (Scheduler card / automatizace), `min_cycle_duration` 5–10 min, chování po výpadku proudu a bezpečnostní automatizaci pro vypnutí topení, když teploměr přestane hlásit

### Fáze 2 – budoucí kondenzační kotel s OpenThermem / eBUS

- [ ] Vybrat nový kondenzační kotel s ověřenou nativní podporou OpenThermu (logo OT v instalačním návodu; např. Baxi, Viessmann, novější Immergas) — u značek Vaillant a Protherm počítat s jejich sběrnicí eBUS
- [ ] Nasadit ESPHome (komponenta OpenTherm, režim master) + adaptér DIYLESS nebo Ihor Melnyk + lokální zálohovací čidlo DS18B20 (alternativně OpenTherm Gateway za 29,50 €, případně pro eBUS adaptér za 26,50 USD)

## Nákup a materiál

- **Shelly 1 Gen4** (1–2 ks, referenční cena 18,50 €) – spínání kotle bezpotenciálovým kontaktem (alternativa se suchým kontaktem v Z2M: **Aqara Dual Relay Module T2**, 739 Kč)
- **Sonoff SNZB-02D** (~14–16 €; Alza 399 Kč, s kódem ALZADNY15 za 339 Kč) – teploměr s displejem do referenční místnosti
- **Sonoff SNZB-02P** (~12 €, volitelně) – doplňková čidla bez displeje do dalších místností
- Volitelně: **SNZB-01P** (Zigbee tlačítko pro ovládání), **Sonoff TRVZB** (hlavice na radiátory)
- Pro fázi 2: OpenTherm adaptér (DIYLESS / Ihor Melnyk) + ESP + DS18B20

## Po dokončení

- [ ] provozní karta v tématu (odkaz):
- [ ] `status: hotovo`

## Související

- [Ovládání kotle a vytápění přes Home Assistant](../homelab/ovladani-kotle-home-assistant.md)
- [Chytré spínací moduly Shelly vs. Sonoff a čidla teploty](../nakupy/shelly-vs-sonoff.md)
