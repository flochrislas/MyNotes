---
aliases:
  - Summer
  - Été
  - Summer heat Tokyo vs Montpellier
---

# Notes

Comparison of summer heat stress in **Montpellier (South of France)**, **Paris (Northern France)** and **Tokyo (Japan)** using **WBGT** (Wet Bulb Globe Temperature), the composite heat-stress index that combines air temperature, humidity, wind and (outdoors) solar radiation. Three cities that look broadly similar on a plain thermometer feel radically different once humidity is taken into account. Paris also happens to have one of the longest continuous urban climate records in the world (Paris–Montsouris, daily since **1872**), which makes long-term trends easy to see.

## What WBGT is (and isn't)

- **WBGT ≠ air temperature.** It's an index (in °C) designed to reflect physiological heat stress on the human body.
- Standard interpretation thresholds used by Japan's Ministry of the Environment / [[JSA]] and by ISO 7243:
	- < 21 °C — almost no risk
	- 21–25 °C — **Caution** (注意)
	- 25–28 °C — **Warning** (警戒) — limit intense exertion
	- 28–31 °C — **Severe warning** (厳重警戒) — avoid strenuous exercise
	- ≥ 31 °C — **Danger** (危険) — cancel outdoor activity
	- ≥ 33 °C — **Heatstroke alert** (熱中症警戒アラート) trigger since 2021
- Two flavors:
	- **Indoor / shaded WBGT** ≈ 0.7·Tw + 0.3·T (no solar term).
	- **Outdoor WBGT** ≈ 0.7·Tw + 0.2·Tg + 0.1·T (adds a globe-temperature term for sun).
- The values below use the **Australian BoM approximation** for shaded WBGT from monthly mean T and RH:
  `WBGT ≈ 0.567·T + 0.393·e + 3.94`, with `e = RH/100 · 6.105 · exp(17.27·T/(237.7+T))` (hPa).
  Real outdoor midday WBGT in direct sun is typically **+2 to +4 °C** higher than these shade values.

## Climate normals (1991–2020)

> **What "normal" means here.** In climatology, a **normal** is not "typical" in the everyday sense — it's a formally defined **30-year average** of a variable at a given station, computed by the WMO methodology. Normals are refreshed every decade; the current official reference period is **1991–2020** (used by JMA and Météo-France alike). It's the baseline against which any given summer, heatwave, or "hot day" count is judged anomalous. So "9 hot days per normal year in Paris" means "the average count over the 30 years 1991–2020 was 9" — not "9 is what you should expect this year". Given the ongoing warming trend, actual counts in the last decade are already well above the 1991–2020 normals for all three cities (see the trend section below).

Central-city reference stations: **Tokyo — Ōtemachi / Kitanomaru** (JMA); **Paris — Montsouris** (Météo-France); **Montpellier — Fréjorgues** (Météo-France).

| Month | City | T mean (°C) | Tmax (°C) | Tmin (°C) | RH (%) | Derived WBGT shade (°C) |
|---|---|---:|---:|---:|---:|---:|
| **June** | Tokyo | 21.9 | 26.1 | 18.5 | 77 | **~24.3** |
| June | Montpellier | 21.5 | 26.0 | 16.7 | 58 | **~22.0** |
| June | Paris | 18.8 | 23.4 | 14.2 | 68 | **~20.4** |
| **July** | Tokyo | 25.7 | 29.9 | 22.4 | 76 | **~28.4** |
| July | Montpellier | 23.9 | 28.6 | 19.2 | 54 | **~23.8** |
| July | Paris | 20.9 | 25.7 | 16.2 | 66 | **~22.2** |
| **August** | Tokyo | 26.9 | 31.3 | 23.5 | 73 | **~29.3** |
| August | Montpellier | 23.6 | 28.3 | 19.1 | 57 | **~23.8** |
| August | Paris | 20.8 | 25.6 | 16.0 | 69 | **~22.4** |
| **September** | Tokyo | 23.3 | 27.2 | 20.3 | 77 | **~25.8** |
| September | Montpellier | 19.9 | 24.1 | 15.9 | 64 | **~21.1** |
| September | Paris | 17.2 | 21.5 | 13.0 | 74 | **~19.4** |

## Absolute record high (last 40 years, official city station)

| City | Station | Record | Date | Notes |
|---|---|---:|---|---|
| **Montpellier** | Fréjorgues (Montpellier-Aéroport, WMO 07643) | **43.5 °C** | 28 June 2019 | Beat the previous station record (37.7 °C, Aug 2017) by 5.8 °C — one of the largest all-time-record margins ever documented worldwide. Same day, the French national all-time record of 46.0 °C was set at Vérargues, ~30 km NE. |
| **Paris** | Paris-Montsouris (WMO 07156) | **42.6 °C** | 25 July 2019 | Smashed the previous 1947 record of 40.4 °C. Record for the whole Paris urban area under a station in continuous operation since 1872. |
| **Tokyo** | 東京 — Ōtemachi (until Dec 2014) / Kitanomaru since | **39.5 °C** | 20 July 2004 | Still the JMA-official all-time record for "Tokyo". Since the 2014 move to Kitanomaru the highest reading is 38.7 °C (23 July 2018). Suburban Kantō stations have exceeded 41 °C (Kumagaya 41.1 °C, 23 July 2018 — Japan's national all-time record until 2025). |

## Absolute record high WBGT (last ~20 years)

Very different data quality between cities:

- **Tokyo** has real WBGT observations from Japan's **Ministry of the Environment** heat-illness monitoring network since 2006. Values below are *measured*.
- **Paris & Montpellier** have no operational WBGT network. Values below are *derived* from observed hourly T + relative humidity (Météo-France) via the standard psychrometric wet-bulb formula, then combined as shade WBGT (`0.7·Tw + 0.3·T`). Add ~+2 to +4 °C for outdoor midday sun.
- Also — for dry-heat regimes (Southern France), **the day of highest air temperature is usually not the day of highest WBGT.** On 28 June 2019 Montpellier hit 43.5 °C but relative humidity crashed to ~13 % under Saharan advection, so its WBGT that afternoon was actually below that of a typical humid August day.

| City | Peak WBGT (shade) | Approx. day / regime | Conditions |
|---|---:|---|---|
| **Tokyo** | **~33 °C** (measured) | Repeatedly in Aug 2018, Jul–Aug 2023, Aug 2024 | T ≈ 37–38 °C, RH ≈ 55–65 %, Tw ≈ 28–29 °C. 33 °C is the government "Heatstroke alert" trigger — reached routinely at 東京 station in the last decade. |
| **Montpellier** | **~30–31 °C** (derived) | Humid August heatwaves with Marin (E/SE) flow, e.g. Aug 2022, Aug 2023 | T ≈ 37–38 °C, RH ≈ 45–55 %, Tw ≈ 27–28 °C. On the record-Tmax day (28 Jun 2019, 43.5 °C), WBGT was lower (~27 °C) because RH crashed to ~13 %. |
| **Paris** | **~29–30 °C** (derived) | 25 July 2019 heatwave (day of the 42.6 °C record) | T = 42.6 °C, RH ≈ 20 %, Tw ≈ 24 °C. Also approached during Aug 2003 (T ~ 39 °C, more humid). |

**Reading it.** Even at its 43.5 °C air-temperature peak, Montpellier's WBGT stayed *below* what Tokyo's central station reaches on an ordinary August afternoon. Paris's record-heatwave WBGT is roughly the level Tokyo posts on ~10 days per summer. The gap between "the day it felt unlivable in Paris" and "the day it feels unlivable in Tokyo" is real, but smaller than the gap suggested by air temperature alone — because dry heat dampens WBGT, and humid heat amplifies it.

## Read the table this way

- **Air temperatures rank as: Tokyo > Montpellier > Paris.** July/August Tmax is ~29–31 °C in Tokyo, ~28 °C in Montpellier, ~26 °C in Paris. Both French cities regularly beat Tokyo on peak dry-bulb temperature during heat waves (Paris 42.6 °C on 25 July 2019, Montpellier 40.4 °C on 18 June 2022), but the *average* summer day is coolest in Paris.
- **WBGT diverges dramatically because of humidity.** Tokyo runs at **73–78 % RH** all summer; Paris at **66–74 %**; Montpellier at **54–64 %**. Paris is nearly as humid as Tokyo relatively, but its air is much cooler, so its absolute water content is much lower.
- **Category jump.** With this proxy, average July/August days sit in the **"Severe warning"** band in Tokyo (28–29 °C WBGT), in low **"Caution"** in Montpellier (~24 °C) and **below "Caution"** in Paris (~22 °C). Tokyo is ~6 °C WBGT above Paris in August on average.
- **Real outdoor midday** WBGT in Tokyo in July–August routinely reaches **30–33 °C**, i.e., the Japanese "Heatstroke alert" threshold. The same solar correction gives Montpellier ~26–28 °C on a typical July afternoon and Paris ~24–26 °C — hot, but a full category lower.
- **September** is the sharpest contrast: Tokyo's autumn is delayed by the Pacific moisture, so mean WBGT stays above 25 °C, while both French cities have already dropped below the Caution threshold.
- **Heat waves are the exception.** During the July 2019 European heatwave, midday WBGT in Paris briefly reached ~30 °C — i.e., Paris can *touch* a typical Tokyo August afternoon, but only for a few hours a year, not for two months straight.

## How long is the "heart of summer"?

**Definition.** For each city, count a day as "summer heat" when the daily maximum air temperature reaches **≥ 30 °C** (Japan's 真夏日 / "manatsubi" definition, also a natural threshold in French climatology). The "heart of summer" is then bracketed by the **first** and **last** ≥ 30 °C day of the year.

Based on 1991–2020 normals (JMA for Tokyo, Météo-France for Paris & Montpellier):

| City | Avg first 30 °C day | Avg last 30 °C day | Bracket length | Days ≥ 30 °C in a normal year |
|---|---|---|---:|---:|
| **Tokyo** (Kitanomaru) | ~9 June | ~23 September | **~107 days** (≈ 15 weeks) | ~49 days |
| **Montpellier** (Fréjorgues) | early-mid June | mid–late September | **~100 days** (≈ 14 weeks) | ~29 days (Jun 4.1 + Jul 11.8 + Aug 10.6 + Sep 2.7) |
| **Paris** (Montsouris) | late June | mid–late August | **~60 days** (≈ 8–9 weeks) | ~9 days (Jun 0.4 + Jul 2.5 + Aug 5.5 + Sep 0.6) |

Reading the numbers:

- **The bracket length and the density inside it are two different things.** Tokyo and Montpellier have brackets of nearly identical *length* (~100 days), but Tokyo fills its bracket with **~50 hot days** — one every second day — while Montpellier only manages **~29** and Paris only **~9**.
- **Tokyo has a genuinely continuous heat season.** From the end of the *tsuyu* rainy season (usually ~18–20 July) through early September, ≥ 30 °C is the *default*, not the exception. Cool days in that window are the anomaly.
- **Montpellier has an intermittent heat season.** July and August average ~10–12 hot days each (i.e., roughly every third day), with the rest sitting in the pleasant 25–29 °C range thanks to the tramontane and sea-breeze effects.
- **Paris has no real "heart" of summer.** Its ~9 hot days per normal year are scattered — mostly clustered in short heat waves of 3–5 consecutive days. Outside those episodes, July–August Tmax averages ~26 °C.
- **Recent decade is dramatically warmer.** Since 2015 the actual counts are running well above the 1991–2020 normal:
	- Tokyo: **90 hot days in 2023** (all-time record), regularly 60–70 in recent years, last 30 °C day now often in early October.
	- Montpellier: 40–50 hot days in the hot summers 2019, 2022, 2023.
	- Paris: 24 hot days in 2018, 33 days in 2022 (a stunning ~3.5× the 1991–2020 normal).

**Bottom line.** On the "when should I flee the city" question:

- **Tokyo:** the hostile window is essentially **mid-June to late September**, ~3.5 months of near-uninterrupted heat and humidity.
- **Montpellier:** ~3 months (mid-June to mid-September) of *variable* heat, punctuated by hot spells rather than a continuous plateau.
- **Paris:** ~2 months (early July to end of August) of *possible* heat, with maybe two or three ~1-week canicules in a bad year and long stretches of pleasant weather in between.

## Last ~10 years (2015–2024) — trend

Both cities are warming, but from very different baselines:

- **Tokyo.** JMA August means moved from ~26–27 °C in the 2010–2020 normal to **28.9 °C (2023)** and **29.2 °C (2024)** — Tokyo's hottest August on record. Ministry of Environment WBGT stations recorded daily-max WBGT ≥ 31 °C on **dozens of days each summer**, and Japan issued a record **1,000+ heatstroke alerts nationwide in 2023**. Nights are warming faster than days ("熱帯夜", Tmin ≥ 25 °C), which keeps night-time WBGT ≥ 24 °C in central Tokyo — cardiovascular risk driver.
- **Paris.** Paris-Montsouris has the longest useful record here (since 1872) and it shows the trend unambiguously: the **10 hottest summers on record for Paris all occur after 2003**, and 6 of them after 2015. Notable events:
	- **All-time record 42.6 °C** on 25 July 2019 (previous record 40.4 °C dated back to 1947).
	- **Summer 2022** was the second-hottest summer on record for France as a whole; three heatwaves hit Paris (June, July, August).
	- **August 2023** briefly exceeded 40 °C in the Paris region.
	- **June 2025** had an early and severe heatwave: **>38 °C in Paris**, first-ever "red" heat alert for the Paris department in June.
	Overall Paris summer mean has risen roughly **+2 °C vs the early-20th-century baseline**. Tropical nights (Tmin ≥ 20 °C) have become common in July–August, whereas they were almost unheard of before 1990.
- **Montpellier.** The Occitanie region warmed ~+2 °C on summer mean since the mid-1980s. **June and July 2022** was one of the hottest ever recorded in southern France, with a peak of **40.4 °C at Montpellier–Fréjorgues on 18 June 2022**. Nights are also warming, but RH is dropping, so WBGT rises less than air T — heat is more "dry-oven" than "steam-room". Wildfire risk and drought are the more visible impacts.

## The key comparative story

- **What kills you in Tokyo is humidity.** With dew points routinely > 24 °C in July–August, the body's evaporative cooling stalls. Air-conditioning is not optional; convenience stores, trains and shops are held at 25–27 °C by law (クールビズ).
- **What burns you in Montpellier is the sun and the extremes.** Absolute Tmax is higher and heat waves are more violent, but relative humidity of 40–55 % keeps sweating effective; sombra + eau + siesta is a viable strategy in a way it just isn't in Tokyo.
- **What kills you in Paris is the building stock.** Paris summers are, on average, mild — but the city was built for winter: dense zinc-roofed Haussmannian buildings, no air conditioning, few trees, huge night-time UHI (up to +8 °C vs surrounding countryside). The 2003 heatwave killed ~15,000 people in France with peak Paris WBGTs still lower than an average Tokyo August day.
- **Practical takeaway.** For an equal air temperature of 30 °C:
	- Tokyo (RH 75 %) → shaded WBGT ≈ 28 °C (Severe warning).
	- Paris (RH 60 %) → shaded WBGT ≈ 26 °C (Warning).
	- Montpellier (RH 50 %) → shaded WBGT ≈ 25 °C (Warning).
	- The same thermometer reading is a different disease.

## Sources & how to pull the raw data

- **Tokyo air temperature & humidity normals:** JMA — <https://www.data.jma.go.jp/stats/data/en/normal/normal.html> (station 東京 / Tokyo).
- **Tokyo WBGT observations & forecasts** (hourly, since 2006, archived): Ministry of the Environment — <https://www.wbgt.env.go.jp/> (English: <https://www.wbgt.env.go.jp/en/>). CSV downloads per station.
- **Montpellier normals & monthly series:** Météo-France public data — <https://donneespubliques.meteofrance.fr/?fond=rubrique&id_rubrique=29> ; monthly CSVs on <https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-mensuelles/> (file `MENS_departement_34_periode_1950-2024.csv`, station **MONTPELLIER-AEROPORT (34154001)**, columns `TMM`, `TXM`, `TNM`, `UMM`).
- **Paris normals & monthly series (since 1872):** same data.gouv.fr dataset — file `MENS_departement_75_periode_1872-2024.csv`, station **PARIS-MONTSOURIS (75114001)**. Records and homogenised series also on Infoclimat: <https://www.infoclimat.fr/climatologie/normales-records/1991-2020/-/valeurs/07156.html>. Meteociel monthly climatology: <https://www.meteociel.fr/climatologie/obs_villes.php?code=75114001>.
- **Global gridded WBGT climatology (comparable across both cities):** NOAA PSL — <https://psl.noaa.gov/data/gridded/data.wbgt.html> (ERA5-based, monthly, 1979→).
- **Python computation of WBGT from ERA5:** `pywbgt` — <https://pypi.org/project/pywbgt/>.
- **Reference paper on Tokyo WBGT extremes:** Sato, Horinouchi & Kawatani (2025), *Recent extreme heat events with high wet-bulb temperature in Tokyo exacerbated by moisture supply from the ocean* — <https://doi.org/10.1007/s44394-025-00010-3>.

Related notes in this vault: [[Heat waves]], [[Canicule]], [[Temperatures]].

# Search for more
- Togoda: https://togoda.com/search?query=Summer%20WBGT%20Tokyo%20Paris%20Montpellier
- Google: https://www.google.com/search?q=WBGT+Tokyo+Paris+Montpellier+summer
- Google FR: https://www.google.fr/search?q=WBGT+Tokyo+Paris+Montpellier+%C3%A9t%C3%A9
- Yahoo Japan: https://search.yahoo.co.jp/search?p=WBGT+%E6%9D%B1%E4%BA%AC+%E3%83%91%E3%83%AA+%E5%A4%8F
- Brave: https://search.brave.com/search?q=WBGT+Tokyo+Paris+Montpellier+summer
- DuckDuckGo: https://duckduckgo.com/?q=WBGT+Tokyo+Paris+Montpellier+summer
- Yandex: https://yandex.com/search/?text=WBGT+Tokyo+Paris+Montpellier+summer
- Bing: https://www.bing.com/search?q=WBGT+Tokyo+Paris+Montpellier+summer

- Reddit: https://www.reddit.com/search/?q=WBGT+Tokyo+Paris+Montpellier
- Quora: https://www.quora.com/search?q=WBGT%20Tokyo%20Paris%20Montpellier
- Wikipedia: https://en.wikipedia.org/wiki/Wet-bulb_globe_temperature
- Internet Archive: https://archive.org/search?query=WBGT+summer
- Anna's Archive: https://annas-archive.se/search?q=WBGT+climatology

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: #climate #japan #france
