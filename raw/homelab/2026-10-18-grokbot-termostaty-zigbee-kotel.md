# Doporučení termostatů a ovládání kotle (GrokBot)

> Source: GrokBot (chat s Mírou)
> Collected: 2026-11-19
> Published: 2026-10-18

Zapamatoval jsem si, že máš Zigbee bránu a dáváš mu přednost před Wi-Fi. Termostaty už podle toho hledám hlavně se Zigbee, výsledky pošlu, jakmile je budu mít.

Doporučuju nekupovat klasický termostat, ale vzít Zigbee relé ke kotli a k němu Zigbee teploměr. Termostat pak poběží přímo v Home Assistantu, plně lokálně, bez cloudu a předplatného, s neomezenými rozvrhy. Vyjde to zhruba na 1 080 Kč. Mimochodem, Zeus Mini je kotel od Immergasu. Umí jen jednoduché zapínání a vypínání přes dva vodiče, takže relé místo starého termostatu bude fungovat hned.

[Aqara Dual Relay Module T2](https://www.chytrobot.cz/aqara-dual-relay-module-t2/), 739 Kč. Je to Zigbee relé, které umí suchý kontakt pro kotel, a funguje v Zigbee2MQTT.

[Sonoff SNZB-02D](https://www.alza.cz/sonoff-zb-snzb-02d-smart-temperature-humidity-sensor-d7792041.htm), 399 Kč (s kódem ALZADNY15 za 339 Kč). Je to Zigbee teploměr s displejem a dá se pověsit místo starého termostatu.

V Home Assistantu k tomu stačí termostat typu generic_thermostat nebo Versatile Thermostat a plánovač. Relé potřebuje napájení 230 V, takže patří do krabice u kotle, a zapojení by měl udělat elektrikář. Vyplatí se ještě automatizace, která topení vypne, když teploměr přestane hlásit.

Na nový kondenzační kotel se nic nevyhazuje. Pokud bude mít OpenTherm (Baxi, Viessmann, novější Immergas), přidáš [OpenTherm Gateway](https://www.nodo-shop.nl/en/our-products/326-opentherm-gateway-builder.html) za 29,50 € a Home Assistant bude výkon kotle řídit plynule. Pokud to bude Vaillant nebo Protherm, ty místo OpenThermu používají vlastní sběrnici eBUS, a na tu je [eBUS adaptér](https://www.elecrow.com/ebus-adapter-shield-c6.html) za 26,50 USD.

Kdybys radši chtěl hotový termostat s ovladačem na zdi, nejlíp vychází [tado X kabelový termostat Starter Kit](https://www.alza.cz/tado-chytry-kabelovy-termostat-x-starter-kit-2-gen-d13532120.htm) za 4 799 Kč. Stačí mu dnešní dva vodiče a OpenTherm umí sám, jenže není na Zigbee. Do Home Assistanta se lokálně připojí jen omezeně přes Matter a bez internetu přestává spolehlivě fungovat. Zigbee termostaty na zeď, třeba od MOES, potřebují 230 V přímo u termostatu, a to tam teď nemáš.
