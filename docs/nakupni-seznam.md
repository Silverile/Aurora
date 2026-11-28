# Nákupní seznam

Datum: 2026-11-28. Stav: zrevidováno Codexem (ccbridge #2).
**Ceny jsou odhady, neověřené.** Hledej nejlevnější nabídku. Motor a řadič mi před nákupem pošli na kontrolu (odkaz nebo parametry).

Nakupuje se po etapách. Etapa 2–3 až potom, co zkušební stojan projde.

## Cílové ceny (aby se pes vešel do rozpočtu)

| Položka | Cíl za kus | × ks | Celkem |
|---|---|---|---|
| Motor 80–110 KV | **≤ 900 Kč** | 12 | 10 800 |
| Řadič XDrive 3.6 56V (2 osy) | **≤ 1 400 Kč** | 6 | 8 400 |
| Enkodér AS5047P | **≤ 150 Kč** | 12 | 1 800 |
| Všechno ostatní | | | ≤ 10 500 |
| **Celkem včetně dopravy a daní** | | | **≤ 31 500** (rezerva 3 500 do 35 000) |

Motory, řadiče a enkodéry jsou ~70 % ceny. Když je najdeš za cílovou cenu, rozpočet vyjde.

## Etapa 1 — zkušební stojan jednoho kloubu (koupit teď)

| # | Položka | Ks | Parametry / co hledat | Odhad Kč |
|---|---|---|---|---|
| 1 | BLDC motor s nízkým KV | 1 | 80–110 KV, stator ≥ Ø50 mm, 6–12S, ≤ 350 g. Hledat: „Eaglepower LA8308 KV90“, „8308 90KV“, „5010 110KV“, „6010 100KV“. Cíl ≤ 900 Kč | 900–1 600 |
| 2 | Řadič Makerbase MKS XDrive 3.6 56V (dvoukanálový, klon ODrive 3.6) | 1 | Ověřit: brzdný rezistor v balení; SPI piny pro enkodér | 1 400–2 000 |
| 3 | Brzdný rezistor 2 Ω, 50 W (hliníkové pouzdro) | 1 | jen pokud chybí u řadiče | 60–150 |
| 4 | Modul magnetického enkodéru AS5047P (SPI) | 2 | jeden do zálohy | 300–600 |
| 5 | Neodymový magnet diametrálně magnetizovaný 6 × 2,5 mm | 5 | „diametrálně magnetizovaný“, ne axiálně! | 80–200 |
| 6 | Termistor NTC 10k (teplota motoru) | 5 | malý, skleněný nebo epoxidový | 50–100 |
| 7 | Kalibrovaná ocelová tyč Ø10 h6 | 0,5 m | buben kapstanu | 150–300 |
| 8 | Ložiska 6800-2RS (10×19×5) | 4 | buben; balení 10 ks bývá levnější | 100–250 |
| 9 | Ložiska 6802-2RS (15×24×5) | 4 | osa sektoru; rozměr upřesní CAD | 100–250 |
| 10 | Lanko s jádrem Dyneema 1–1,2 mm, pevnost **≥ 120 kg** | 10 m | **Liros Optisail 1,2 mm** (Allegro) nebo Mastrant-M DM20. **Ne** obyčejná PE / rybářská šňůra: víc teče pod zatížením | 150–400 |
| 11 | Pojistné kroužky, podložky, distanční trubičky (Ø10, Ø15) | sada | | 100–200 |
| 12 | Zalisovací matice M3 (do 3D tisku) | 100 | | 100–200 |
| 13 | Konektory XT60 (páry) + silikonový kabel 14 AWG | 5 párů + 2 m | | 150–250 |
| 14 | Ventilátor 40 mm (12 V nebo 24 V) na chlazení řadiče | 1 | volitelné, podle teploty řadiče na stojanu | 50–150 |
| 15 | Digitální závěsná váha do 50 kg | 1 | měření momentu na páce (máš-li, vynech) | 150–250 |

**Etapa 1 celkem: cca 3 800–6 900 Kč** (bez věcí, které už máš).

Už máš (nekupovat): laboratorní zdroj Wanptek 60 V / 5 A, šrouby M3/M4, PETG, ESP32, Raspberry Pi 4. Laser třídy 2 asi zbyl z 3DHand.

## Etapa 2 — jedna noha 3 DOF (po úspěšném stojanu)

| Položka | Ks | Odhad Kč |
|---|---|---|
| Motor (stejný jako v etapě 1) | +2 | 1 800–3 200 |
| Řadič XDrive 3.6 56V | +1 | 1 400–2 000 |
| Brzdný rezistor 2 Ω 50 W (pokud není v balení) | +1 | 60–150 |
| Enkodér AS5047P | +2 | 300–600 |
| Ložiska, tyč, lanko — doplnit podle CAD | — | 300–600 |
| Lineární vedení pro svislou zkoušku (2 tyče Ø12 + LM12UU, nebo profil 2040 + vozík) | 1 sada | 500–1 000 |
| Akumulátor **Li-ion 6S3P z článků Molicel P45B** (21700, 4,5 Ah; ~292 Wh) **s BMS**: 6S, špička ≥ 60–80 A (uvedená doba trvání), hlídání každé skupiny + balancování, ideálně UART/Bluetooth. Hotový na zakázku (CZ „akumulátor na zakázku“), nebo 18 článků + BMS + bodová svářečka. Články nepájet! O 2P vs 3P rozhodneme po měření nohy. Viz `power-and-docking.md` | 1 | 2 500–4 500 |
| Nabíječka **pro 6S Li-ion** (25,2 V, 3–5 A) **s ukončením nabíjení** a ochranami. Ne jen regulovatelný zdroj 25,2 V! | 1 | 400–800 |
| Bočník 100 A / 75 mV + modul INA226 (nebo „chytrá“ BMS s měřením proudu) | 1 | 200–450 |
| Výkonový spínač řadičů (MOSFET modul nebo relé 60–80 A): vypnout řadiče, když pes leží | 1 | 150–400 |
| Teplotní čidlo baterie, pojistka u baterie, ideální dioda na nabíjecí vstup | 1 sada | 150–350 |
| Nouzový vypínač (kill switch) 100 A DC + pojistka + XT90-S | 1 | 300–600 |

Nabíjí se zatím ručně, přes stejný konektor, který později použije dok.

**Etapa 2 celkem: cca 8 100–14 700 Kč**

## Etapa 3 — celý pes, 12 kloubů

| Položka | Ks | Odhad Kč |
|---|---|---|
| Motor | +9 | 8 100–14 400 |
| Řadič XDrive 3.6 56V | +4 | 5 600–8 000 |
| Brzdný rezistor (pokud nejsou v balení) | +4 | 240–600 |
| Enkodér AS5047P + magnety | +8 / +10 | 1 400–2 600 |
| Termistory NTC 10k | +10 | 50–100 |
| Ventilátory 40 mm na řadiče (volitelné) | +5 | 250–750 |
| Ložiska, tyče, lanko (zbytek) | — | 800–1 500 |
| Teensy 4.1 | 1 | 800–1 000 |
| CAN transceiver SN65HVD230 (moduly) + rezistory 120 Ω (2 na sběrnici) | 3 + 6 | 100–200 |
| IMU BNO085 / BNO086 (modul) | 1 | 500–900 |
| Step-down měnič na 5 V / 3 A (napájení Teensy) | 1 | 50–150 |
| Kabely, konektory JST, kroucená dvojlinka na CAN, silnější přívod od baterie | — | 300–500 |
| Filament PLA/PETG (~4–5 kg) | 4–5 cívek | 1 600–2 500 |
| Bluetooth gamepad (máš-li PS4/Xbox ovladač, vynech) | 1 | 0–800 |

**Etapa 3 celkem: cca 19 800–34 000 Kč**

## Souhrn

| Etapa | Odhad Kč |
|---|---|
| 1 — stojan | 3 800–6 900 |
| 2 — noha | 8 100–14 700 |
| 3 — pes | 19 800–34 000 |
| 5 — dok + kamera (po chůzi) | 900–1 800 |
| **Celkem** | **32 600–57 400** |

Rozpočet 35 000 Kč vyjde jen při cílových cenách výše, a i pak je rezerva malá (~1 000 Kč při dražší baterii, přepočet Codexu). Kde ušetřit:

- hlavně motor za ≤ 900 Kč a řadič za ≤ 1 400 Kč. Rozdíl proti horní hranici je ~15 000 Kč;
- AliExpress akce: Black Friday / Cyber Monday probíhá právě teď (konec listopadu), další velká akce 11.11;
- filament v akci / větší balení;
- volitelné položky (ventilátory, gamepad, váha) jen když jsou opravdu potřeba;
- počet motorů pro etapu 2–3 kupovat až po výsledku stojanu (teplota, proud). Ukáže se, jestli nestačí menší a levnější motor.
