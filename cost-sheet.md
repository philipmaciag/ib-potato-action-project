# Specification and Price Sheet

**Project:** Educating children about food security and sustainable farming through a semester-long potato-growing project
**Version:** 7-pot design (two 3-pot builds and a separate robot pot), November 2026
**Prices:** estimates in PLN (gross) from Polish and EU web listings checked in November 2026. Prices from foreign shops are converted. **The students must check every price before ordering.**

Related documents: `requirements.md` (budget), `funding-propositions.md` (how to raise the money), `action-architecture.md` (components)

---

## 1. What we are building

| Part | Specification |
|---|---|
| **Pots** | 7 identical 10 L buckets with drainage holes and drip saucers. One certified seed potato each ('Vineta' or 'Impresja'). Compost mix about 70% potting compost, 20% perlite, plus slow-release fertiliser |
| **Build A (Class A)** | 3 pots (A1–A3) in a row about 1 m long. A lamp of **3 × 1 m** 12 V full-spectrum LED strip in aluminium profiles, hung 40–60 cm above the leaves |
| **Build B (Class B)** | Same as Build A (pots B1–B3) |
| **Robot pot (R)** | 1 pot, separate from the builds, in the same room. A lamp of the **same LED strip, about 1 m in total** (for example 3 × 33 cm), so **each pot gets about the same light** (~14 W per pot) |
| **Light controllers (×2)** | One per build: **Raspberry Pi Pico + DS3231 real-time clock + logic-level MOSFET**, switching the 12 V lamp **on for 14 hours a day** (for example 06:00–20:00). The clock keeps time through power cuts |
| **Watering robot** | **micro:bit V2** (borrowed) on a breakout board, a capacitive soil-moisture sensor, a 5 V submersible pump in a 5 L water jug, and silicone tubing to a nozzle just above the soil. It also switches **its own lamp** for 14 h a day, using a second MOSFET and its own clock |
| **Robot body** | **Fully 3D-printed in PETG** (base with pot ring, tank cradle, electronics box, sensor guard, nozzle arm, lamp frame), plus **printed boxes for the 2 light controllers**. Post-processed: sanded, primed, painted, clear-coated, and the parts near water sealed |
| **Children's tools** | One 1 L measuring jug per group (6) for hand watering, gloves, logbooks |
| **Safety** | Only certified (CE) plug-in power supplies. Everything students build runs on **12 V or 5 V**, with no mains wiring. An inline fuse on every 12 V line. LED strips mounted on aluminium to carry heat away |

**Why each controller needs a clock module:** neither the Pico nor the micro:bit keeps the time after a power cut. Without a clock module, a short power cut would shift the 14-hour schedule, and the three setups would no longer get the same light.

**Why logic-level MOSFETs:** the Pico and micro:bit output 3.3 V. Common IRF520 modules don't switch fully at 3.3 V and get hot. Choose a module sold as logic-level or "3.3 V compatible" (for example one with a D4184/AOD4184 or IRLZ44N chip).

---

## 2. Bill of materials and prices

**Two price columns**
- **Full price:** everything bought new.
- **Lean price:** borrowed or reused items count as 0 (micro:bit, buckets, saucers, jugs, frames, phone charger, printing at school).

The figures are the lowest and highest prices found.

### A. Growing (all 7 pots)

| Item | Qty | Unit (PLN) | Full price (PLN) | Lean price (PLN) | Note |
|---|---|---|---|---|---|
| 10 L plastic bucket (drill drainage holes) | 7 | 10–15 | 70–105 | 0–70 | Reuse food-grade buckets |
| Drip saucer or tray | 7 | 5–8 | 35–56 | 0–35 | Reuse lids or trays |
| Plastic floor mat or sheet | 1 | 10–20 | 10–20 | 0–10 | |
| Universal potting compost 50 L | 2 | 15–25 | 30–50 | 30 | ~15 PLN per 50 L bag at DIY stores |
| Perlite 10–15 L | 1 | 20–30 | 20–30 | 20 | |
| Slow-release fertiliser | 1 | 10–20 | 10–20 | 10 | |
| Certified seed potatoes ~2 kg (21 tubers) | 1 | 15–30 | 15–30 | 15 | Ask a garden centre to donate them |
| 1 L measuring jug (one per group) | 6 | 5–10 | 30–60 | 0–30 | Reuse kitchen jugs |
| Gloves (pack) | 1 | 15–25 | 15–25 | 15 | |
| Printing: logbooks, labels, certificates | 1 | 20 | 20 | 0–20 | School printer |
| **Subtotal A** | | | **255–416** | **90–255** | |

### B. Lighting (2 builds + robot pot, all the same spec)

| Item | Qty | Unit (PLN) | Full price (PLN) | Lean price (PLN) | Note |
|---|---|---|---|---|---|
| 12 V full-spectrum plant LED strip, 5 m roll | 2 | 80–150 | 160–300 | 160–240 | ~7 m needed (3 + 3 + 1 m). Buy the **same product** for all three setups |
| Aluminium LED profile 1 m (heat sink) | 7 | 10–15 | 70–105 | 70–84 | |
| 12 V / 5 A power supply (one per build) | 2 | 30–50 | 60–100 | 60–80 | 3 m strip ≈ 42 W, so 60 W gives a safety margin |
| 12 V / 2 A power supply (robot lamp) | 1 | 15–25 | 15–25 | 15–20 | |
| Rope ratchet hanger, pair | 3 | 15–25 | 45–75 | 0–45 | Or string and 3D-printed clips |
| Frame or support (shelving or wooden battens) | 2 | 30–100 | 60–200 | 0–60 | Borrow shelving or use scrap wood |
| **Subtotal B** | | | **410–805** | **305–529** | |

### C. Light controllers ×2 (14 h a day, one per build)

| Item | Qty | Unit (PLN) | Full price (PLN) | Lean price (PLN) | Note |
|---|---|---|---|---|---|
| Raspberry Pi Pico | 2 | 20–25 | 40–50 | 40–50 | |
| DS3231 clock module + CR2032 battery | 2 | 8–28 | 16–56 | 16–30 | Keeps time through power cuts |
| Logic-level MOSFET module (3.3 V gate) | 2 | 5–15 | 10–30 | 10–20 | Not IRF520 |
| 12 V → 5 V buck converter (powers the Pico) | 2 | 5–10 | 10–20 | 10–20 | One power supply per build |
| Wiring: DC jacks, connectors, inline fuse | 2 | 10–20 | 20–40 | 20–30 | |
| **Subtotal C** | | | **96–196** | **96–150** | |

### D. Watering robot (fully 3D-printed PETG, post-processed)

| Item | Qty | Unit (PLN) | Full price (PLN) | Lean price (PLN) | Note |
|---|---|---|---|---|---|
| BBC micro:bit V2 | 1 | 64–90 | 64–90 | 0 | Borrow from the IT department |
| micro:bit breakout / edge-connector board | 1 | 25–45 | 25–45 | 25–35 | Needed to reach the pins |
| Capacitive soil-moisture sensor | 1 | 10–25 | 10–25 | 10–22 | |
| 5 V mini submersible pump | 1 | 16–25 | 16–25 | 16–20 | |
| Silicone tubing ~1 m | 1 | 5–10 | 5–10 | 5–10 | |
| Logic-level MOSFET module (pump + robot lamp) | 2 | 5–15 | 10–30 | 10–20 | Plus a diode across the pump motor, to protect the electronics when the pump switches off |
| DS3231 clock module (robot lamp timing) | 1 | 8–28 | 8–28 | 8–15 | |
| 5 V / 2 A USB power supply | 1 | 15–25 | 15–25 | 0–15 | Reuse a phone charger |
| 5 L water jug or canister (reservoir) | 1 | 0–20 | 0–20 | 0 | Reuse a 5 L water bottle. **Don't print the tank**, because printed parts aren't watertight |
| PETG filament 1 kg (robot + 3 boxes) | 2 | 50–100 | 100–200 | 100–140 | ~1–1.5 kg including misprints. PETG handles water and lamp heat better than PLA |
| Sandpaper set P120–P600 | 1 | 15–25 | 15–25 | 15 | |
| Filler primer spray 400 ml | 1 | 13–40 | 13–40 | 13 | |
| Colour spray paint 400 ml | 1 | 13–31 | 13–31 | 13 | |
| Clear coat spray 400 ml | 1 | 25–30 | 25–30 | 25 | |
| Silicone or epoxy sealant (parts near water) | 1 | 20–30 | 20–30 | 20 | |
| M3 screws, heat-set inserts, zip ties, cable glands | 1 | 20–40 | 20–40 | 20–25 | |
| **Subtotal D** | | | **359–694** | **280–388** | |

*This assumes a 3D printer at school or at a group member's home. A paid printing service would add a lot; get a quote first.*

---

## 3. Totals

| Section | Full price (PLN) | Lean price (PLN) |
|---|---|---|
| A. Growing | 255–416 | 90–255 |
| B. Lighting | 410–805 | 305–529 |
| C. Light controllers ×2 | 96–196 | 96–150 |
| D. Watering robot | 359–694 | 280–388 |
| **Total** | **1,120–2,111** | **771–1,322** |
| *Current budget cap in `requirements.md`* | *450* | *450* |

**This design costs much more than the 450 PLN cap.** Even the lean version is about **770–1,320 PLN**. The biggest items are the lighting (B) and the printed robot (D). See section 5 for ways to cut the cost.

---

## 4. Electricity (usually paid by the school)

| | Value |
|---|---|
| Total lamp power | ~98 W (2 builds × ~42 W + robot ~14 W) |
| Per day (14 h) | ~1.4 kWh |
| Season (about 100 days, March to early June) | ~137 kWh |
| Approximate cost | **~140–165 PLN** (at about 1.0–1.2 PLN/kWh; ask the school for its real price) |

The strip's real wattage per metre (W/m) is printed on the product. Recalculate once the strip is chosen.

---

## 5. Ways to bring the cost down

| Change | Saves about (PLN) | Trade-off |
|---|---|---|
| Borrow or reuse everything marked "lean" (micro:bit, buckets, saucers, jugs, frames, charger, printing) | ~350–790 | Needs asking early (December) |
| **One light controller for both builds** (if they stand next to each other), switching both lamps with two MOSFETs | ~45–85 | Both builds depend on one controller. The schedule is still identical |
| 2 rows of strip per build instead of 3 (2 m per build, ~0.7 m robot); one 5 m roll is then enough | ~100–180 + ~45–55 electricity | Less light, so smaller potatoes. Still fair, if all three setups shrink by the same amount |
| String and printed clips instead of ratchet hangers; school furniture instead of frames | ~105–275 | Harder to adjust the lamp height |
| Primer and colour only, no clear coat; sealant only on the parts near water | ~25–30 | Less durable finish |
| One spool of PETG (print carefully, small infill) | ~50–100 | Little room for misprints |
| Donated compost, perlite and seed potatoes (garden centre) | ~65–110 | Depends on a sponsor |

**Realistic target with the lean prices plus these changes: roughly 500–800 PLN**, depending on what can be borrowed and donated. The group should either raise the funding target in `funding-propositions.md` to about **800 PLN**, or ask the supervising teacher to approve a higher cap.

---

## 6. Post-processing steps for the printed robot

1. Remove the supports and brim, and clean the edges with a deburring tool or craft knife (adult supervision).
2. Sand with P120, then P240, then P400 (wet-sanding PETG works well).
3. Spray filler primer in thin coats, let it dry, then sand with P600.
4. Spray the colour coat (2–3 thin coats), then the clear coat.
5. Seal the seams of any part near water (tank cradle, nozzle arm, sensor guard) with silicone or epoxy.
6. Spray **outdoors or in a ventilated room**, with a mask and gloves, and an adult present. Aerosols are flammable.

---

## 7. Price sources (November 2026; check before ordering)

- Potting compost 50 L: Castorama (14.98 PLN) https://www.castorama.pl/ziemia-uniwersalna-50-l/5908305642893_CAPL.prd and OBI (14.99 PLN) https://www.obi.pl/p/7299241/sobex-podloze-uniwersalne-50-l
- 10 L buckets: Leroy Merlin (14.99 PLN) https://www.leroymerlin.pl/produkty/wiadro-na-farbe-10-l-okragle-leroy-merlin-44618700.html; budget 10 L buckets from about 10 PLN on Kaufland marketplace listings
- micro:bit V2: EU listings ~64–86 PLN (elecena.pl price comparison) https://elecena.pl/product/29668859/bbc-micro-bit-v2-board-only
- Raspberry Pi Pico: Botland (€4.90) https://botland.store/18767-raspberry-pi-pico-rp2040-arm-cortex-m0.html; ~19–21 PLN at EU shops (elecena.pl)
- DS3231 clock module: gotronik.pl (23.59 PLN) https://www.gotronik.pl/modul-zegara-ds3231-rtc-wysokiej-precyzji-kartapdf-2320.html; cheaper clone modules from ~3 PLN (elecena.pl)
- Capacitive soil-moisture sensors: ~21–23 PLN at Kamami (elecena.pl search) https://elecena.pl/search?p=5&q=soil
- 5 V mini pump: ~16 PLN (elecena.pl) https://elecena.pl/product/25317015/mini-water-pump; 6 V pump at Botland (€5.90) https://botland.store/pumps/14164-water-pump-6v-5904422342401.html
- 12 V / 3 A power supply: Botland (€7.90) https://botland.store/socket-power-supply/8851-switching-mode-power-supply-12v-3a-dc-55-25mm-connector-5904422312299.html
- 12 V full-spectrum plant LED strip, 5 m: listed at Kamami (price not checked) https://kamami.pl/en/LED-diodes-strips/1189800-tasma-led-z-pelnym-spektrum-do-doswietlania-roslin-5m-60ledm-4ir-1uv-ip65-5902186302518.html
- PETG filament 1 kg: ~€10.79–25.90 at EU shops (Alza) https://www.alza.at/EN/cheap-petg-filaments/18872450.htm
- Primer spray 400 ml: Action (12.90 PLN) https://www.action.com/pl-pl/p/3012023/farba-podkladowa-w-sprayu-spectrum-matowa-szara/; clear coat: Castorama (Dupli Color, 400 ml) https://www.castorama.pl/spray-dupli-color-colors-bezbarwny-polysk-400-ml/8008747408907_CAPL.prd

Items without a source in this list (aluminium profiles, hangers, logic-level MOSFET modules, buck converters, breakout board, fittings) are **estimates** and need checking.
