# Kompaktní stolní meteostanice s Arduino Uno R4 WiFi

Ročníkový projekt (doplň název předmětu), školní rok 2026/2027.
Autor: **(doplň jméno)**

▶️ **Simulátor zapojení (minihra):** https://TVOJE-JMENO.github.io/NAZEV-REPOZITARE/

---

## Cíl projektu

Navrhnout, zapojit a naprogramovat stolní meteostanici, která měří teplotu, vlhkost a tlak vzduchu a výsledky ukazuje na OLED displeji.

Displej zobrazuje najednou:

- aktuální teplotu a **trend za poslední hodinu** (otepluje se / ochlazuje se / stabilní),
- relativní vlhkost a **rosný bod**,
- tlak naměřený na stanici a **tlak přepočtený na hladinu moře**,
- **minimální a maximální teplotu** od spuštění.

## Hardware

| Součástka | Poznámka |
|---|---|
| Arduino Uno R4 WiFi | Renesas RA4M1, 48 MHz, logika 5 V |
| LaskaKit BME280 | teplota, vlhkost, tlak, I2C, napájení 3,3 V |
| OLED 0,96″ 128×64 | řadič SSD1306, I2C |
| Síťový zdroj 230 V → 9 V | kulatý konektor 5,5/2,1 mm, plus uprostřed |
| Nepájivé pole, vodiče DuPont | |

## Zapojení

| Modul | Pin modulu | Pin Arduina |
|---|---|---|
| BME280 | VCC | 3V3 |
| BME280 | GND | GND |
| BME280 | SDA | SDA |
| BME280 | SCL | SCL |
| OLED | VCC | 5V |
| OLED | GND | GND |
| OLED | SDA | A4 |
| OLED | SCL | A5 |

- Na Uno R4 WiFi jsou A4 a A5 stejné piny jako SDA a SCL, takže obě zařízení sdílejí jednu sběrnici I2C.
- Adresy na sběrnici: OLED `0x3C`, BME280 `0x76` (po přepájení jumperu `0x77`).
- ⚠️ BME280 se **nesmí** připojit na 5 V.
- Arduino je napájeno ze zdroje 9 V přes konektor. Regulátor na desce se zahřívá a může zkreslit teplotu, proto má být senzor dál od desky.

### Blokové schéma

```text
Zdroj 230 V -> 9 V --> [ Arduino Uno R4 WiFi ] --3V3,GND,SDA,SCL--> [ BME280 ]
                              |
                              +----5V,GND,A4,A5--> [ OLED SSD1306 128x64 ]
```

## Výpočty

- **Tlak na hladinu moře:** `P0 = P / (1 - h / 44330)^5,255` (h = nadmořská výška v metrech)
- **Rosný bod (Magnus):** `g = ln(RH/100) + 17,62·T / (243,12 + T)`, `Td = 243,12·g / (17,62 - g)`
- **Trend teploty:** rozdíl teploty teď a před hodinou. Pod ±0,5 °C se bere jako stabilní.

## Simulátor

Minihra `index.html` je interaktivní simulátor zapojení. Hráč přetahuje vodiče mezi piny a hra kontroluje správnost, měří čas a chyby. Po správném zapojení se na simulovaném displeji zobrazí všechny údaje. Spustíš ji otevřením `index.html` v prohlížeči.

## Struktura repozitáře

```text
index.html     simulátor zapojení (minihra)
README.md      popis projektu
src/           program pro Arduino (doplnit)
docs/          fotky, schémata, dokumentace (doplnit)
```

## Plán

- [ ] **1. pololetí (do 18. 12. 2026):** prototyp na nepájivém poli, čtení BME280 přes I2C, výpis na OLED, trend teploty, dokumentace
- [ ] **2. pololetí (do 14. 5. 2027):** Wi-Fi a webové rozhraní s grafy, krabička s oddělením senzoru od tepla desky, bateriové napájení s měřením spotřeby, vysvětlující video

## Použité knihovny

- Adafruit BME280 Library
- Adafruit SSD1306 a Adafruit GFX Library
