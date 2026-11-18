# Action Architecture: Potato-Growing Service as Action Project

**Purpose:** this document explains *how* the project is organised: its building blocks, who does what, how sessions and care visits flow, the timeline, the evidence, the funding, and what happens when things go wrong. Every part traces back to `requirements.md`.
**Version:** 1.3, 18 Nov 2026. It covers **two 3-pot builds + a separate robot station**, a 12 V LED lamp per setup with clock-based controllers, a 3D-printed PETG robot, two classes with 6 groups, and the budget and funding plan. **Hardware spec and prices: `cost-sheet.md`** (source of truth). **Fundraising detail: `funding-propositions.md`.**
**Where the detail lives:** session plans are in **`workshop-plan.md`**. Research topics and sources are in **`research-guide.md`**.

### Change Log v1.2 → v1.3
- **Layout:** the 7-pot row is replaced by **Build A (A1–A3, about 1 m)**, **Build B (B1–B3, about 1 m)** and a **separate robot station R** (about 40 × 40 cm + tank). All three are in one room, ≥ 1 m from radiators and windows (§2.2). "R in the middle" is removed.
- **Lighting:** "2 LED bars + 1 timer" is replaced by **one 12 V LED strip lamp per setup**: 3 × 1 m per build (about 42 W), about 1 m for R (about 14 W). That is **about 14 W per pot**, **on 06:00–20:00**. **New C-12: light controllers × 2** (Pico + DS3231 + MOSFET + buck + fuse). The robot also switches its own lamp (§2.1, §2.3).
- **Robot (C-03):** micro:bit V2 + breakout, pump MOSFET + diode, lamp MOSFET + DS3231, 5 L jug, common ground. **Body 3D-printed in PETG and post-processed** (§2.4).
- 6 × 1 L measuring jugs for the groups (C-09).
- **Budget/funding (C-11):** `cost-sheet.md` totals. Cap 800 PLN pending approval. `funding-propositions.md` plan. Target about 800 PLN.
- RACI (printing, controllers, lamps), routines (daily lamp check, weekly clock check, monthly heat check), timeline (printing before the 1–14 Feb break), evidence, failure handling (controller/RTC failure → BR-17, lamp heat, printer access, print leaks) and traceability (F-41, F-42, NF-15, NF-16) are updated.
- *Kept from the coordinator's edits:* the Mazowieckie winter break (1–14 Feb) and chitting from 25–29 Jan.

### Change Log v1.1 → v1.2
- **Setup:** the 100 × 70 cm table (6 pots) is replaced by **7 pots in one row along a wall**, A1 A2 A3 **R** B1 B2 B3, under **2 LED bars on 1 timer** (§2, §2.2).
- **Robot:** the servo arm is **removed**. It is now a **fixed design** watering pot R only. The fallback is algorithm-manual (§2.1).
- **C-09 revised:** the monthly care-team rotation and handover sheets are replaced by **group pot ownership + pair turns + pot logbook + weekly IB leader check**.
- **C-10 revised:** take-home is now optional, for spare chitted tubers only.
- **New C-11: Budget and funding.** Funding gate **GF on 15 Jan 2027** added to the timeline (§5).
- **Workshops:** cut to **two 2-hour workshops**: **W1 "Theory and planting day"** (1–12 Mar) and **W2 "Harvest and results"** (1–11 Jun). Each runs once per class, giving **4 sessions**. **W3–W6 are removed.** **The IB group chits the 21 tubers in early February.** Dec–Feb is IB-group-only time. Between the workshops come pair care visits, supervised earthing up, Monday heights on a wall chart and the weekly IB check (§4, §5). *(An interim 3-session version was replaced in the same revision.)*
- RACI, failure handling, evidence flow and traceability are updated.
- *Kept from the coordinator's edits:* 12–14 h light per day, and the robot prototype demo with predictions (now in W1).

---

## 1. Big Picture

```
 INVESTIGATION (Nov–Jan, IB group only)   research (research-guide.md), quiz, robot design, FUNDING PLAN
          |
 PREPARATION (Dec–Feb, IB group only)     asks + deposit drive + bake sale + grow kits (GF 15 Jan) → purchases
                                          3D PRINTING (by 29 Jan) + finishing (by 18 Feb), lamps + 2 light controllers
                                          CHITTING 21 tubers (from 25–29 Jan), workshop plans, robot bench test (G1 26 Feb)
          |
  +-------+-------------------------+------------------------------+
  |                                 |                              |
 2 × 2-h WORKSHOPS × 2 classes  BUILD A (A1–A3) | BUILD B (B1–B3)    ROBOT STATION (pot R)
 (W1 Mar, W2 Jun = 4 sessions)   each ~1 m, own 3 m LED lamp       printed PETG body, own ~1 m lamp
  |                              + own Pico/RTC light controller   micro:bit waters R + switches lamp, 7 days a week
  |                              ~14 W per pot everywhere, 06:00–20:00, 15–20 °C
  |                                 |                              |
 6 GROUPS each own one pot → pairs take turns → POT LOGBOOK
  |                                 |      (weekly IB leader check)
  +-----> COMPARISON: R vs the 6 children's pots (mean, range)  +  Class A vs B  +  group vs group
                                    |
         ASSESSMENT (quiz, survey, feedback)     optional take-home of spare tubers
                                    |
          INTERVIEW (stretch)   HARVEST + AWARDS + PRESENTATION (Jun)
                                    |
     EVIDENCE / JOURNAL + REFLECTION + THANK-YOU LIST + SPENDING REPORT + HANDOVER PACK
```

---

## 2. Components

| ID | Component | What it is | Inputs | Outputs | Requirements |
|----|-----------|-----------|--------|---------|--------------|
| C-01 *(revised)* | **Workshops** | 2 two-hour workshops: W1 (about 50 min theory + break + about 60 min with 3 planting stations) and W2 (3 stations + results), run per class, giving 4 sessions. Plans are in `workshop-plan.md`. | 2 plans, station materials, 4 double-lesson slots | Registers, worksheets, feedback | REQ-F-01…08, NF-04…06, NF-09 |
| C-02 *(revised v1.3)* | **Indoor growing system** | 7 identical 10 L pots with drip saucers: **Build A** (A1–A3) and **Build B** (B1–B3), each about 1 m on a mat or low bench, plus pot R on the robot station. About 70 L of soil (2 × 50 L compost + perlite + slow-release fertiliser). Min/max thermometer per setup. Stakes. Lamps from C-12. | Certified seed tubers, soil, lamps, water | Plants, light, temperature and pest logs, harvest | REQ-F-09…14, F-31, NF-01…04, NF-10, NF-13 |
| C-03 *(revised v1.3)* | **Fixed watering robot + robot station** | **micro:bit V2 (borrowed) + breakout board**, capacitive sensor in R, 5 V pump in a **5 L jug** (not printed), MOSFET + diode for the pump, **second MOSFET + own DS3231 for R's about 1 m lamp**, CE 5 V and 12 V supplies with a common ground, and a silicone-tube nozzle above the soil. **Fully 3D-printed PETG body** (base with pot ring, tank cradle, electronics box, sensor guard, nozzle arm, lamp frame), post-processed and sealed. **No moving parts.** About 40 × 40 cm + tank. | Parts (cost-sheet §2 D), PETG, printer, code, calibration, stage volumes | Automatic watering of R and its lamp schedule (including weekends and holidays), run counter in R's logbook | REQ-F-15…19, F-34, F-42, NF-03, NF-15, NF-16 |
| C-04 *(revised)* | **Comparison and competition** | R vs the 6 children's pots (mean and range). Class A vs Class B. Group ranking with awards for all. | Selection sheet (7 matched masses), weekly data, logbooks, harvest table | Charts, water productivity, conclusion (n = 1 demonstration), awards | REQ-F-20…23, F-35, NF-11 |
| C-05 | **Assessment tools** | 8-question pre/post quiz, survey, exit feedback (per class) | Quiz + key, codes | Matched-pairs tables (per class and pooled), change log | REQ-F-04, F-05, F-08, NF-05, NF-08 |
| C-06 | **Specialist interview** (stretch) | 10–20 min, subtitled, consented | Contact, questions | Recording, URL | REQ-F-24, F-25, NF-12 |
| C-07 | **Presentation** | W2 harvest celebration (awards, certificates) and the final SA presentation (including funding) | Harvest data, analysis, thank-you list | Poster, certificates, deck | REQ-F-26, F-27 |
| C-08 | **Evidence / process journal** | Shared folder, journals, evidence index, handover pack | Everything | Journal, reflections, handover pack | REQ-F-28…30 |
| C-09 *(revised: was care-team rotation)* | **Group pot ownership and pot logbooks** | 6 groups (A1–A3, B1–B3) of 5–8 children. Each group owns 1 pot all season. **Pairs take turns** (2–3 visits per week, 5–10 min). **One logbook per pot** (7 in total, R's kept by the robot lead). **Weekly IB leader check.** | Group and pair list, logbook template, care card, BR-09 | Visit logs, sprout logs, heights, problems, IB check signatures | REQ-F-07, F-11, F-12, F-31, F-32, BR-10, BR-11 |
| C-10 *(revised, optional)* | **Take-home spare tubers** | Spare chitted tubers go home with a bilingual parent guide, if children want them | Spares, guide | Take-home list | REQ-F-33, NF-01 |
| C-11 *(revised v1.3)* | **Budget and funding** | Budget from **`cost-sheet.md`** (cap 800 PLN pending approval). Funding plan = **`funding-propositions.md`**: asks (parents' council, loans, in-kind) → deposit drive, bake sale + swap, grow kits (with permission) → zrzutka.pl if needed → **GF gate (about 800 PLN)** → purchases → thank-you list → spending report. Bonus: "Być jak Ignacy". | cost-sheet, funding-propositions, letters, permissions, money log | Secured funds ≥ planned spend, receipts, thank-you list, spending report | REQ-F-36…40, NF-07, NF-14, BR-14, BR-15 |
| C-12 *(new)* | **Lamps and light controllers** | **3 lamps** of the same 12 V full-spectrum LED strip in aluminium profiles: 3 × 1 m per build, about 1 m for R (**about 14 W per pot**), hung 40–60 cm above the leaves on hangers or frames. **2 light controllers** (one per build): Raspberry Pi Pico + DS3231 + logic-level MOSFET + 12→5 V buck + inline fuse, on a CE 12 V / 5 A supply, in printed boxes. **On 06:00–20:00.** R's lamp is switched by the robot (C-03). | Strip, profiles, supplies, Pico, RTC, MOSFET, buck, fuses, printed boxes | 14 h/day schedule on all 3 setups, schedule log, clock checks, heat checks, lux checks | REQ-F-13, F-41, NF-03, NF-15, BR-17 |

### 2.1 Robot design (fixed; reference design; parts in `cost-sheet.md` §2 D)

```
 CE 5 V / 2 A USB supply ──► [micro:bit V2 on breakout board] ── in printed electronics box, ABOVE the jug's water level
                                 │ P0 reads           │ P1 gate                 │ P2 gate          │ I2C
                    [capacitive sensor in R]   [MOSFET 1] → 5 V pump      [MOSFET 2] → R lamp  [DS3231 clock]
                     (in printed sensor guard)   (+ diode across pump)     (12 V, ~1 m strip)
                                                      │                          ▲
                              silicone tube along the printed nozzle arm         │
                              → outlet 2–3 cm above the soil, ≥ 5 cm from stem   CE 12 V / 2 A supply + inline fuse
 COMMON GROUND: 5 V GND ═══ 12 V GND (on the breakout board)
 Pump sits in a bought or reused 5 L jug in the printed tank cradle (the tank itself is NOT printed).
```

- **Control rule** (the same logic as the children's finger test): at least every 60 min, read the sensor. If the reading is below `THRESHOLD` and R has not been watered for 24 h, run the pump for `T_stage` seconds and add 1 to the counter. The counter is shown on the micro:bit LEDs when button A is pressed. **Lamp rule:** read the DS3231. If the time is between 06:00 and 20:00, MOSFET 2 is ON, otherwise OFF.
- **Calibration:** `THRESHOLD` is the sensor value in soil whose top 2–3 cm feels "just dry". `T_stage` is measured with a jug (3 runs, mean) for each BR-09 stage volume.
- **Bench test** by 26 Feb 2027 (REQ-F-16 a–h), starting by 19 Feb after the winter break, on the finished printed station with a test pot.
- **Placement:** the robot station stands **on its own** (about 40 × 40 cm + tank), separate from both builds, in the same room (REQ-F-09).
- **Fallbacks:** watering uses algorithm-manual (BR-03, BR-04). The lamp uses manual switching at fixed times (BR-17).
- **Removed in v1.2:** the servo, the 180° sweep, the arc layout and arm-positioning tests.

### 2.2 Layout (example; 3 separate zones in one room)

```
  ┌──────── BUILD A (Class A) ────────┐        ┌──────── BUILD B (Class B) ────────┐
  │  lamp: 3 × 1 m strip, 40–60 cm up │        │  lamp: 3 × 1 m strip, 40–60 cm up │
  │   ( A1 )    ( A2 )    ( A3 )      │        │   ( B1 )    ( B2 )    ( B3 )      │
  │  ◄──────── about 1 m ──────────►  │        │  ◄──────── about 1 m ──────────►  │
  │  controller A (printed box)       │        │  controller B (printed box)       │
  └───────────────────────────────────┘        └───────────────────────────────────┘
                       ┌─ ROBOT STATION (pot R) ─┐
                       │ lamp ~1 m (3 × 33 cm)   │   ≈ 40 × 40 cm + 5 L jug in the printed cradle
                       │ (  R  ) + robot box     │
                       └─────────────────────────┘
  All zones: ≥ 1 m from radiators and windows · ≥ 80 cm walkways · mat under each zone · CE supplies off the floor
```

- **Equal light per pot, not by position:** the same strip product, about 14 W per pot, the same height (40–60 cm) and the same 06:00–20:00 schedule. The monthly lux check at all 7 pots uses the ≥ 70% rule and is fixed by adjusting lamp height (REQ-F-13 d).
- Class A's pots are under lamp A and controller A, and Class B's under lamp B and controller B. The class comparison is therefore mixed with "which lamp/controller". This is named as a limitation (REQ-F-22, RSK-06).
- Stakes or rings keep the foliage (40–50 cm spread) inside each zone and out of the walkways (REQ-NF-13).

### 2.3 Light controller design (×2, one per build; parts in `cost-sheet.md` §2 C)

```
 CE 12 V / 5 A supply ──► inline fuse ──┬──► 12→5 V buck ──► Raspberry Pi Pico ◄─I2C─► DS3231 (+ CR2032)
                                        │                        │ GPIO (3.3 V)
                                        └──► + LED lamp (3 × 1 m strip in aluminium profiles, ~42 W)
                                                   − ◄── logic-level MOSFET module (not IRF520) ◄── gate
 All in a printed PETG box, mounted above water level; no mains wiring (the CE supply plugs into the socket).
```

- **Rule:** every minute, read the DS3231. Between 06:00 and 20:00 the MOSFET is ON, otherwise OFF. All 3 clocks are set from the same phone time (±1 min) and checked weekly.
- **Power-cut behaviour:** the DS3231 keeps time on its CR2032. After power returns, the controller reads the clock and sets the lamp correctly.
- **Scale-down option (BR-14 step 6):** one controller switches both build lamps through 2 MOSFETs, only if the builds stand side by side.

### 2.4 Printed parts and finishing (REQ-F-42, NF-16; steps in `cost-sheet.md` §6)

| Part | Function | Sealed? |
|---|---|---|
| Base with pot ring | Holds pot R and saucer | — |
| Tank cradle | Holds the bought or reused 5 L jug | **Yes** |
| Electronics box | micro:bit + breakout + MOSFETs + DS3231, above water level | Gasket / cable glands |
| Sensor guard | Protects the sensor's electronics at the top | **Yes** |
| Nozzle arm | Holds the tube outlet 2–3 cm above the soil | **Yes** |
| Lamp frame | Holds R's about 1 m strip (e.g. 3 × 33 cm) at 40–60 cm, adjustable | — |
| 2 controller boxes | Pico + DS3231 + MOSFET + buck for each build | Cable glands |

Finishing: deburr (adult) → wet-sand P120 → P240 → P400 → filler primer → P600 → colour → clear coat → seal the water-facing parts → 30-min water test. Spraying happens outdoors or in a ventilated room, with a mask and gloves and an adult present.

---

## 3. Roles and RACI

### 3.1 IB student group roles (4 assumed; each role has a back-up)

| Role | Main tasks | Back-up |
|------|-----------|---------|
| **Workshop lead** | 2 workshop plans × 2 runs, booking 4 double-lesson slots, station rotation and turn rotas for W1/W2, children's feedback, competition awards | Data & funding lead |
| **Robot lead** | Robot electronics and code (micro:bit + Pico controllers), **3D printing and finishing**, bench test, calibration, daily check of R, keeps R's logbook, jug refills | Growing & care lead |
| **Growing & care lead** (the "IB student leader") | Seed tubers, **chitting the 21 tubers + sprout log**, soil, **lamps (hanging, height, heat and lux checks)**, temperature, **weekly check of all 7 logbooks and pots**, back-up visits, housekeeping | Robot lead |
| **Data & funding lead** (also treasurer) | Quiz, survey, weekly data, stage changes (BR-09), analysis. **Funding plan, tracker, receipts, thank-you list, spending report.** Consent list. | Workshop lead |

Fundraising activities (the sale, the parents' council presentation, letters) involve **all** members. **At every 2-hour session, each IB member runs one station** (3 stations + 1 floater or build helper). In W1 Part 1, the theory is shared between all 4 members.

### 3.2 RACI matrix

R = Responsible, A = Accountable (one per row), C = Consulted, I = Informed.

| Activity | IB group | Supervising teacher | Class A/B teachers | MYP 1–2 groups | Headteacher / IT / caretaker | Parents / parents' council / donors | Specialist |
|---|---|---|---|---|---|---|---|
| Research & requirements | **R** | **A** | C | — | — | — | C |
| **Funding plan & tracker** | **R** | **A** | I | — | I | I | — |
| **Request to parents' council** | **R** | **A** | — | — | I | C (decides) | — |
| **micro:bit V2 loan** | **R** | **A** | — | — | C (IT lends) | — | — |
| **Garden centre / seed supplier ask** | **R** | **A** | — | — | — | C (donor) | — |
| **School sale** (permission, running it, cash) | **R** (running it) | **A** (money, with 2-adult count) | I | I (may buy) | C (written permission) | I | — |
| **Crowdfunding (zrzutka.pl)** | **R** (texts, updates) | **A** (owner, or council owner) | — | — | I | C (donors) | — |
| "Być jak Ignacy" registration | C | **A** / R | — | — | I | — | — |
| **Thank-you list & spending report** | **R** | **A** | — | — | I | I | — |
| Session calendar (4 two-hour slots) | **R** | **A** | C | I | — | — | — |
| Workshop plans W1, W2 | **R** | **A** | C | — | — | — | — |
| Running sessions (both classes) | **R** | **A** (present) | C (present) | participants (feedback = C) | — | — | — |
| Groups & pairs (6 groups) | C | I | **A** / R | I | — | — | — |
| Consent forms & list | C | **A** | **R** | — | — | **R** (sign) | — |
| Chitting the 21 tubers + sprout log (Feb) | **R** | **A** | I | I | — | — | — |
| Tuber choice at W1 (BR-13) | **R** (robot's 3, rule) | **A** | C | **R** (choose the best of their 3) | — | — | — |
| **3D printing + finishing** (robot body, 2 controller boxes) | **R** | **A** (adult present for spraying) | — | — | C (printer owner / IT) | C (home printer, if used) | — |
| **Lamps + 2 light controllers** (build, code, schedule test) | **R** | **A** | — | — | C (caretaker / physics teacher inspects) | — | — |
| Set-up of 3 zones, lamps hung, electrics inspection | **R** | **A** | I | — | C (caretaker checks sockets and supplies) | — | — |
| Earthing up during care visits (Apr–May) | **R** (IB leader supervises) | **A** | C | **R** (pairs) | — | — | — |
| Care visits (own pot) | **R** (back-up, bridging) | I | **A** (supervises) | **R** (pairs) | — | — | — |
| Weekly IB leader check of logbooks | **R** | **A** | I | I | — | — | — |
| Robot daily check, R's logbook, refills | **R** | **A** | — | I | — | — | — |
| Stage changes (BR-09) | **R** (data lead) | **A** | I | I | — | — | — |
| Weekly measurements | **R** | **A** | I | **R** (pair on duty) | — | — | — |
| Harvest & weighing (in turns) | **R** | **A** | C | **R** (own pot) | — | I | — |
| Analysis & competition results | **R** | **A** | — | C (W2 discussion) | — | — | — |
| Interview (stretch) | **R** | **A** | — | C (questions) | — | — | **R** |
| Harvest celebration & awards | **R** | **A** | C | participants | — | I (donors thanked) | I |
| Final SA presentation | **R** | **A** | I | I | I | I | I |
| Journal, reflections, handover pack | **R** | **A** | — | — | — | — | — |

---

## 4. Workshop and Care Flow (summary; full plans in `workshop-plan.md`)

Both workshops are **120 min** double lessons. Each runs **for Class A and for Class B in the same week** where possible (joint only in a large room, OQ-17). At each build, **1 group at a time** (REQ-NF-04). Each IB member runs one station. The group reflection is due within 3 school days of each run.

**December–February: IB-group-only time.** No sessions with children. This time covers research (`research-guide.md`), funding (GF 15 Jan), **chitting the 21 labelled tubers from 25–29 Jan** with a weekly sprout log, the robot build and bench test (G1 26 Feb), workshop plans, logbooks, and group lists agreed with the class teachers.

### 4.1 Workshops (2 per class = 4 sessions)

| # | Window (both runs) | Content | Key inputs | Key outputs | Reqs |
|---|---|---|---|---|---|
| **W1-A / W1-B** "Theory and planting day" | **1–12 Mar 2027**, 120 min | **Part 1 (about 50 min, theory):** groups formed and pots assigned. **First survey + 8-question baseline quiz** (before teaching). Where potatoes come from, and food security (SDG 2). Inside a potato (tuber, eyes, chitting), shown with **the potatoes the IB group chitted** (light vs dark). What a potato needs (water, light 12–14 h, 15–20 °C, soil). **Solanine safety rule.** The robot and the big question. Fair test. **Children's written predictions.** **Break.** **Part 2 (about 60 min, 3 rotating stations):** (1) **plant your pot**: choose the best of 3 chitted tubers (BR-13), weigh it (40–60 g), plant it; (2) **care routine + logbook + pair rota**; (3) **robot at pot R**: finger test vs sensor, unplugged "robot rules". The **IB group plants and calibrates R the same day.** The award list is announced. Spare tubers go home with the parent guide. Interview questions are collected. | Quiz, survey, codes, group list, 7 logbooks, 21 chitted tubers, 7 pots, soil, inspected lights and robot, care cards, parent guides | Baseline, predictions, selection sheet (7 masses), planting record, pair rotas, take-home list | F-01…09, F-11, F-15…20, F-24, F-32, F-33, F-35, NF-01, NF-03, NF-04 |
| **W2-A / W2-B** "Harvest and results" | **1–11 Jun 2027** (buffer to 18 Jun), 120 min | **3 rotating stations:** (1) **harvest your own pot** (weigh, count, sort out green tubers); (2) **data**: water total and g per L from the logbook; (3) **specialist interview + food security**. **Pot R revealed and harvested** in front of the class. **Results table.** **Final quiz + survey.** **Group presentations** (≤ 3 min) + awards + certificates. | Scale, harvest table, logbooks, interview video (or alternative), quiz, certificates | Harvest table (7 of 7), post-quiz, presentations, awards | F-04, F-05, F-14, F-22, F-23, F-24, F-26, F-35 |
| ~~W3–W6~~ | — | **Removed in v1.2.** Theory moved into W1 Part 1. Chitting is done by the IB group. Mid-season work happens in care visits. | — | — | — |

**If a workshop is cancelled (BR-07):** W1 is rescheduled, but **must happen by 19 Mar**. Otherwise the IB group plants that class's pots by 19 Mar with one pair per group, and the theory is given as two short lessons. If W2 cannot happen by 18 Jun, groups harvest during care-visit slots, and the results are given in one lesson by 25 Jun.

**Between W1 and W2 (March–June):** pairs do care visits 2–3 times a week. **Earthing up (April–May) is done during care visits, supervised by an IB leader.** **Every Monday, heights go on the wall progress chart.** The IB leader does a weekly check.

### 4.2 Care flow (C-09)

```
 Pair rota (logbook cover) → pair on duty visits its pot (5–10 min, 2–3× per school week)
   → read the last logbook entry → dry test → if dry: stage volume (BR-09) on the soil → aphid check
   → write the entry (date, pair, dry y/n, ml, notes) → empty the tray after ~30 min (adult or pair) → wash hands
 Weekly (≤ 15 min): IB leader checks all 7 pots and logbooks → signs each → flags missed visits (BR-11) → back-up visit if needed
```

**Care card (≤ 5 picture steps, EN/PL):** (1) Wash hands. Read the last logbook entry. (2) Finger test 2–3 cm deep. (3) If dry, pour the stage volume onto the soil, not the leaves. (4) Look under 3 leaves for aphids, and check the floor and tray. (5) Write in the logbook, then wash hands.

**Pot logbook template (same for all 7):** cover with group, pair rota and stage-volume table → sprout log (Feb) → planting record → visit log (date, pair, dry y/n, ml, notes) → weekly height → earthing up → problems → IB check signatures → harvest box.

### 4.3 IB group routines

| Routine | Frequency | Who | Output |
|---|---|---|---|
| Robot check (counter, jug level, tube position, leaks, electronics box dry) | every school day + first day after a break | Robot lead | R logbook |
| **Lamp check**: all 3 lamps ON at arrival | every school day | Robot lead / back-up | Lamp log (BR-17 if not) |
| **Clock check**: 3 clocks vs phone (±5 min) | weekly | Robot lead | Clock log |
| **Heat check**: profile temperature ≤ 45 °C | at commissioning + monthly | Growing & care lead | Heat log (NF-15) |
| Bottle fill before breaks of ≥ 2 days | before each break | Robot lead | R logbook (F-34) |
| **IB leader check** of 7 pots and logbooks, plus temperature and housekeeping ticks | weekly | Growing & care lead | Signatures, notes |
| Lamp-height adjust (3 lamps, 40–60 cm above the leaves) | weekly | Growing & care lead | Light log |
| Lux check at all 7 pots (70% rule) | at planting + monthly | Growing & care + data lead | Light-check sheet |
| Stage-change decision | when triggered (BR-09) | Data lead | Stage log, robot `T_stage` update |
| Weekly measurements | weekly from emergence | Data lead + pair on duty | Data sheet |
| Supervised earthing up | when stems are about 15 cm (Apr–May), 2–3× per pot | Growing & care lead with the pair on duty | Logbook entries |
| Monday heights on the wall progress chart | every Monday from emergence | Data lead + pair on duty | Chart photo |
| Funding tracker update | weekly in Nov–Jan, then monthly | Data & funding lead | Tracker |
| Thank-you notes | within 10 school days of each donation | Data & funding lead | Sent-notes log |
| Chitting + sprout log | weekly, 25–29 Jan → W1 | Growing & care lead | Sprout log in 7 logbooks |
| Group reflection | ≤ 3 school days after each session run, plus monthly in Dec, Jan, Feb, Apr, May | Whole group | Reflection |

---

## 5. Timeline, December 2026 – June 2027

| Month | IB group | Children | Gates / milestones |
|---|---|---|---|
| **Nov 2026** | Requirements. Research plan. **Budget + funding plan.** Quiz pilot. Check winter-holiday dates. **Book 4 double-lesson slots.** Draft request letters. | — | — |
| **Dec 2026** *(IB only)* | **By 4 Dec:** `funding-propositions.md` approved; letters to the parents' council and businesses; loan requests (micro:bit V2, buckets, jugs, frames, **3D printer**); **headteacher permission requests** (bake sale, swap, deposit drive, grow kits). **7 Dec – 15 Jan:** deposit drive. **Mid-Dec:** bake sale + swap table (after permission). **zrzutka.pl** by an adult if needed. Research. Robot and controller design. **CAD of the printed parts.** **Order electronics and lighting by 8 Jan** (from confirmed funds). | — | **G0:** plan, budget (cap 800 pending), funding plan and slot calendar approved **by 4 Dec** |
| **Jan 2027** *(IB only)* | micro:bit V2 loan and **printer access confirmed (8 Jan)**. Grow-kit pre-orders (4–15 Jan). **Funding gate on 15 Jan** (about 800 PLN). Parts delivered (22 Jan). **3D printing 11–29 Jan** (robot body + 2 controller boxes). Breadboard tests of the robot and both controllers. **Seed tubers by 22 Jan.** Logbooks printed. Thank-you notes. | — | **GF: funding ≥ planned spend by 15 Jan** (or BR-14) |
| **Late Jan – Feb 2027** *(IB only)* | **Chit 21 labelled tubers from 25–29 Jan** (3 per group + 3 for R; light vs dark demo tubers), before the **winter break on 1–14 Feb**. Weekly sprout log. Room zones and sockets approved by 29 Jan. *Break (at home, if possible):* finishing the printed parts (outdoors or ventilated, adult present), coding. **15–18 Feb:** assemble the robot station, lamps and controllers; electrical inspection; 30-min water test. **By 19 Feb:** start the 7-day bench test and the controller schedule tests. Buy or borrow pots, soil and jugs. Mix soil. Group and pair lists agreed (26 Feb). W1 plan approved. "Być jak Ignacy" registration (optional). | — | **G1 (26 Feb): robot "working"** (or BR-03) **and 3 lamps + 2 controllers passing REQ-F-41** (or BR-17) (DEP-12) |
| **Mar 2027** | **Run W1** (both classes). 3 zones set up. R planted and calibrated the same day. Lamps start their 06:00–20:00 schedule at planting. Light and temperature logs. Weekly IB checks start. Bottle filled before Easter (about 25–30 Mar). | **W1-A / W1-B "Theory and planting day"** (1–12 Mar, 2 h). Pairs start care visits. | **G2: 7 pots planted by 12 Mar** (by 19 Mar at the latest, BR-07) |
| **Apr 2027** | Daily robot check. Weekly data and IB checks. Stage → leaf growth. **Supervised earthing up** in care visits. **Monday heights on the wall chart.** Specialist interview recorded (stretch). | Pair care visits + earthing up (no workshop) | — |
| **May 2027** | Stage → flowering. Earthing up 2–3. Wall chart. Bridging-visit plan for 27–30 May. Interview by 31 May (stretch). **Watering stop by 28 May at the latest.** "Być jak Ignacy" documentation in before the 7 May evaluation closes (optional). W2 plan approved. | Pair care visits (critical stage), no workshop | Interview (stretch) |
| **Jun 2027** | **Run W2.** Final analysis. Awards. **Spending report.** Thank-you list on the poster. Slides. Handover pack (including the EkoCzynni note). Store equipment. | **W2-A / W2-B "Harvest and results"** (1–11 Jun, buffer to 18 Jun, 2 h) | **G3:** harvest data complete **by 18 Jun**. **G4:** presentation, spending report and handover pack **by 25 Jun**. |

**Critical paths:**
- (1) **Funding (asks in Dec → GF 15 Jan) → purchases (lights, soil, parts) → G1 / G2**
- (2) **Parts (order 8 Jan, delivered 22 Jan) + printing (11–29 Jan) → finishing (break) → assembly (15–18 Feb) → bench and schedule tests (from 19 Feb) → G1 26 Feb → planting**
- (3) **Seed tubers (by 22 Jan) → IB chitting (from 25–29 Jan, 4–6 weeks) → W1 planting by 12 Mar**

**Confirmed for Warsaw (Mazowieckie): the winter break is 1–14 Feb 2027.** That's why chitting starts on 25–29 Jan, in the last school week before the break. Chitting needs no care beyond a cool, bright windowsill, so the tubers can stay at school over the break, or one IB member can take the egg boxes home. Robot work during the break (finishing, coding) is done at home if possible. **Printing must be finished by 29 Jan** in case the school printer is not available during the break (DEP-16). After the break there are two school weeks (15–26 Feb) before the bench-test deadline G1 on 26 Feb.

---

## 6. Evidence Flow

```
 Source                          -->  Record                                   -->  Folder               -->  Used for
 -------------------------------------------------------------------------------------------------------------------------
 Workshops W1–W2 × 2            -->  registers, timings, station plans        -->  /01_sessions/Wn-A|B/ -->  F-01…03, O-1
 Quiz / survey                   -->  coded sheets per class                   -->  /02_assessment/      -->  O-3
 Feedback, logbook notes         -->  change log                               -->  /01_sessions/        -->  F-08, O-8
 Chitting & selection (BR-13)    -->  sprout logs, selection sheet (7 masses)  -->  /03_growing/         -->  F-07, F-20
 Set-up                          -->  inspection, room plan (3 zones), lamp photos  -->  /03_growing/    -->  NF-03, NF-04, NF-13
 Lamps & controllers             -->  schedule logs, clock checks, heat log, power-cut test -->  /13_lighting/ -->  F-13, F-41, NF-15, BR-17
 3D printing & finishing         -->  print log, finishing log (adult named), water test -->  /04_robot/print/ -->  F-42, NF-16
 Pot logbooks (7)                -->  scans monthly + originals at each setup     -->  /11_logbooks/A1…B3,R/ -->  F-11, F-12, F-31, F-32, O-9
 Environment                     -->  light height, light check, temperature   -->  /03_growing/         -->  F-13, BR-02
 Robot                           -->  bench test, calibration, R logbook       -->  /04_robot/           -->  F-15…18, F-34, O-5
 Weekly data, peeks              -->  data sheet                               -->  /05_experiment/      -->  F-21, F-22
 Harvest & awards                -->  harvest table, league table, award list  -->  /05_experiment/      -->  F-14, F-35, O-4
 Interview                       -->  consent, recording, transcript, URL      -->  /06_interview/       -->  O-6
 Media                           -->  files + consent check                    -->  /07_media/           -->  presentation
 Journal & reflections           -->  dated entries                            -->  /08_journal/         -->  O-7
 Receipts & budget               -->  budget sheet                             -->  /09_budget/          -->  NF-07
 Funding                         -->  plan, letters, permission, tracker, cash counts, thank-you list, spending report
                                                                               -->  /12_funding/         -->  F-36…40, NF-14, O-11
 All                             -->  handover pack                            -->  /10_handover/        -->  F-30
```

**Rules:** files are named with a `YYYY-MM-DD` prefix. Children are identified by codes only. Media is filed only after a consent check. Donor names appear only with consent. The evidence index is updated monthly.

---

## 7. Failure Handling

| Failure | How we notice | Immediate action | Fallback / recovery | Reqs / rules |
|---|---|---|---|---|
| **Funding below planned spend at GF** | Tracker on 15 Jan | Scale down (BR-14 steps 1–4) | Second ask (sale, zrzutka.pl). Prize money is a bonus only. | F-37, BR-14, RSK-20 |
| **Headteacher refuses the sale** | Permission reply | No sale | Rely on the council, donations and crowdfunding | F-38, DEP-13 |
| **micro:bit V2 loan refused** | 8 Jan | Buy one (64–90 PLN) from council or zrzutka funds | BR-14 to rebalance | DEP-15 |
| **No 3D-printer access / prints fail** | 8 Jan check; print log | Print at a member's home; reprint with spare PETG | Print-service quote (approved cost), or a simpler body from a reused box and tray, logged | DEP-16, RSK-26 |
| **Water inside a printed part or the electronics box** | Daily check; 30-min water test | Unplug, dry, re-seal | Move the electronics higher; add a gasket or cable glands | F-42, NF-03 |
| **Light controller / RTC failure** (lamp off when it should be on, or drift over 5 min) | Daily lamp check; weekly clock check | **IB leader switches the lamp manually at fixed, logged times** the same day | Reset the clock or swap a spare DS3231, MOSFET or Pico within 2 school days. CE plug-in timer only if approved (OQ-20). Lost hours logged. | BR-17, RSK-27 |
| **Lamp or profile too hot** (above 45 °C) | Monthly heat check | Switch the lamp off; check the mounting | Re-mount on the aluminium profile, raise the lamp, check the strip W/m | NF-15, RSK-25 |
| Robot not working by 26 Feb | Bench test at G1 | Declare algorithm-manual | Re-test later and switch back after 7 days | BR-03, F-16 |
| Robot stops after planting | Counter flat while soil is dry; jug level unchanged | Algorithm-manual the same day | Spare pump. Fix and re-test. Record downtime. | BR-04 |
| Tube slips (waters the leaves or misses the pot) | Daily check; wet floor or leaves | Re-clip the tube, dry the area | Repeat the spill test (F-18) | F-15, F-18 |
| Bottle empty after a break | First-day reading | Refill. Water R by the rule if it is dry. | Bridging refill next time | F-34 |
| Water near the electronics or socket | Daily check | Unplug the lights, disconnect the robot | Re-inspect before restarting | NF-03 |
| Leggy plants / one setup darker | Height and colour notes; lux check < 70% at any pot | Lower that lamp toward 40 cm above the leaves; check that its controller runs 06:00–20:00 | Check for a failed strip segment; adjust heights so all setups match. Limitation noted. | F-13, RSK-03, RSK-06 |
| A setup above 25 °C | Weekly check, 2 readings | Raise its lamp, ventilate or shade | Move that zone (if allowed) | BR-02, NF-15 |
| Overwatering or fungus gnats | Dry test; gnats seen | Skip watering, empty trays | Sticky trap, check drainage holes | RSK-14 |
| **Pair misses visits / group loses interest** | Logbook gap at the IB check | Next pair on the rota does the visit; IB back-up if beyond the interval + 1 day | Class teacher reminder. Visit completion reported. | BR-11, RSK-05 |
| **Other class can't access the room** | Visits missing for that class's pots | Agree fixed visit slots with the room's teacher | Move the setups to a shared room | OQ-13 |
| Drying out in May | Wilting, logbook gap | Back-up visit at once | Bridging visit (BR-10) | RSK-15 |
| Aphids | Weekly check | Wipe or rinse leaves (gloves) | Recheck every 3 days | F-31 |
| Workshop cancelled (either class) | Calendar | Reschedule within 10 school days | W1: planting by 19 Mar with one pair per group, theory as 2 short lessons. W2: harvest in care-visit slots, results lesson by 25 Jun. | BR-07 |
| 2-hour session loses attention | Children restless; teacher feedback | Take the movement break early, shorten the station | Adjust station lengths for the other class's run | NF-05, RSK-24 |
| W1/W2 overcrowded at a build | Too many children at a build | Strictly 1 group at a time; stations for the others | Split over 2 lessons | NF-04 |
| Competition upsets a group | Feedback, teacher | Highlight the group's award and its learning | Review the award list | F-35, RSK-19 |
| Seed tubers late | 29 Jan check | Order online | Chitting starts by 12 Feb at the latest | DEP-05 |
| Very small or zero yield | Harvest | Record it honestly | Explain in the analysis | F-14, F-22 |
| Specialist unavailable | 30 Apr | Drop the stretch goal | Answer the children's questions in W2 | DEP-08 |
| Consent missing | Consent list | No photos of that child | Hands and plants only | BR-05 |

---

## 8. Traceability Matrix

| Requirement | Component | When | Evidence |
|---|---|---|---|
| REQ-F-01…03 | C-01 | W1, W2 × 2 classes (4 sessions) | Registers, timings, 2 approved plans |
| REQ-F-04, F-05 | C-05 | Start of W1; W2 | Coded sheets |
| REQ-F-06 | C-01, C-02 | Feb (IB chitting) → W1 Part 1 | Light vs dark demo tubers, photos |
| REQ-F-07 | C-02, C-09 | 25–29 Jan → W1 (IB group) | 21 labelled tubers, sprout logs in 7 logbooks |
| REQ-F-08 | C-01, C-05, C-09 | All sessions | Feedback, change log |
| REQ-F-09, F-10 | C-02 | W1; tubers by 22 Jan | Planting record, setup photos (3 zones), receipt |
| REQ-F-11 | C-02, C-09 | Mar–Jun | Visit logs per pot (ml from the 1 L jug) |
| REQ-F-12 | C-02, C-09 | Apr–May, during supervised care visits | Logbook earthing-up entries |
| REQ-F-13 | C-02, C-12 | From W1, weekly/monthly | Lamp photos, schedule log, lamp heights, temperature logs, lux check (7 pots) |
| REQ-F-14 | C-02, C-04 | W2 | Harvest table (7 pots) |
| REQ-F-15, F-16 | C-03 | Jan–26 Feb (bench test from 19 Feb) | Diagram (common ground), code, bench-test sign-off (a–h) |
| REQ-F-17, F-18 | C-03 | Feb, then Mar–Jun | Calibration, spill test, R logbook |
| REQ-F-19 | C-03, C-01 | W1 Part 1 (big question, predictions), Part 2 (robot station) | Prediction sheets, rule card |
| REQ-F-20 | C-04, C-12 | W1 | Selection sheet (7 masses, spread), lux sheet, setup photos |
| REQ-F-21 | C-04, C-09 | Weekly (Monday heights) | Data sheet, wall-chart photos |
| REQ-F-22, F-23 | C-04, C-07 | June; W2 (R reveal, results table, group presentations) | Analysis (R vs mean and range, class, group, g/L, n = 1 statement), slides |
| REQ-F-24, F-25 | C-06 | Questions at W1; by 31 May; shown at W2 | Consent, recording, URL |
| REQ-F-26, F-27 | C-07 | W2; by 25 Jun | Poster, certificates, deck |
| REQ-F-28, F-29 | C-08 | Monthly; after each session run | Journal, reflections |
| REQ-F-30 | C-08 | By 25 Jun | Handover pack (including funding contacts and the EkoCzynni note) |
| REQ-F-31 | C-02, C-09 | Weekly | Pest-check entries |
| REQ-F-32 | C-09 | W1–W2 | Group and pair list, rotas, IB check signatures |
| REQ-F-33 | C-10 | W1 | Take-home list, guides |
| REQ-F-34 | C-03 | Each break of ≥ 2 days | R logbook fill entries, lamp schedule log |
| REQ-F-41 | C-12 | Built and tested by 26 Feb | 7-day schedule logs, power-cut test, weekly clock checks |
| REQ-F-42 | C-03, C-12 | Printing by 29 Jan; finished by 18 Feb | Print log, finishing log, 30-min water test, assembly photo |
| REQ-F-35 | C-04, C-07 | Award list at W1; awards at W2 | Award list, league table |
| REQ-F-36 | C-11 | By 4 Dec 2026 | Approved `funding-propositions.md` |
| REQ-F-37 | C-11 | GF 15 Jan 2027 | Money log + donor/lender list + confirmations |
| REQ-F-38 | C-11 | Before each activity | Permissions, cash counts |
| REQ-F-39 | C-11, C-07 | Within 10 school days of each donation; 25 Jun | Thank-you list, notes log, spending report |
| REQ-F-40 | C-11 | Dec–May | zrzutka URL, proposal, registration, deposit and grow-kit money-log entries |
| REQ-NF-01, NF-02 | C-01, C-02, C-09, C-10 | W1, W2, every visit | Plans, poster, care card, guide |
| REQ-NF-03 | C-03, C-12 | Before W1 | Inspection checklist (2 controllers + robot), fuse and wiring photos |
| REQ-NF-04 | C-01, C-02 | All sessions; W1/W2 turn rota | Registers, turn rota, bench ratings, frame stability |
| REQ-NF-05 | C-01, C-05, C-09 | Before W1 | Teacher sign-off |
| REQ-NF-06 | C-01, C-09 | By 4 Dec | Calendar (4 double-lesson slots), visit timings |
| REQ-NF-07 | C-11, C-08 | Ongoing | Budget sheet + receipts (≤ approved cap, 800 PLN pending) |
| REQ-NF-08 | C-05, C-06, C-08, C-11 | Ongoing | Consent list, donor consents |
| REQ-NF-09 | C-01, C-09 | Before W1 | Group list, bilingual sheets |
| REQ-NF-10 | C-02, C-03 | Purchasing; June | Purchase list, inventory |
| REQ-NF-11 | C-04, C-05, C-09 | Ongoing | Protocol card, 7 identical logbooks |
| REQ-NF-12 | C-06, C-07, C-11 | Before publication | Subtitles, slides, zrzutka text |
| REQ-NF-13 | C-02 | Set-up; weekly | Room plan (3 zones), weekly ticks |
| REQ-NF-14 | C-11 | Every fundraising activity | Permission, cash counts, allergen labels, spending report |
| REQ-NF-15 | C-12, C-03 | Commissioning + monthly | Heat log (≤ 45 °C) |
| REQ-NF-16 | C-03 | Printing and finishing (Jan–Feb) | Finishing log with the adult named |

---

## 9. Assumptions and Open Questions

- **A-AR-01:** The 4 roles in §3.1 fit 4 members. With 5, add a "class B liaison" or "media & interview lead".
- **A-AR-02 *(revised)*:** The class teachers supervise care visits during break or class time. The pots are in one room, and the other class can reach it (OQ-13).
- **A-AR-03 *(revised)*:** The robot has 1 sensor and waters only R. No arm.
- **A-AR-04:** The session windows are targets. Exact dates for both classes are fixed by 4 Dec 2026.
- **A-AR-05:** The evidence folder sits in the school's cloud account. Logbook originals stay at each setup and are scanned monthly.
- **A-AR-06 *(revised v1.3)*:** The robot station (about 40 × 40 cm) holds pot R, the 5 L jug in its printed cradle, and the electronics box, which is mounted higher than the jug's water level.
- **A-AR-07 *(revised)*:** W1 and W2 are 120 min per class. In the "at the pots" station, 3 groups take about 8–10 min each at their build while the others rotate through the other stations. Joint A+B sessions happen only in a large room (OQ-17).
- **A-AR-08 *(new)*:** Each class can be released for one double lesson (2 × 45 min + break) in March and one in June.
- **A-AR-09 *(new)*:** A 3D printer that can print PETG is available at school or at a member's home in January (DEP-16, OQ-19). The robot lead has basic CAD and slicing skills, or learns them in December.
- **A-AR-10 *(new)*:** The three lamp schedules are identical (06:00–20:00). One controller per build is used unless BR-14 step 6 is chosen.
- **Open questions** are listed once, in `requirements.md` §11 (OQ-02, 02b, 03, 04, 05, 09, 10, 12–20). OQ-07 (table fit) is closed. OQ-11 (open celebration) is in `goals.md`.

---

## 10. Validation Status (re-run for v1.3)

| Check | Result | Notes |
|---|---|---|
| Completeness | PASS | 12 components, each with inputs, outputs and an owner. Added: C-12 lamps + light controllers, robot lamp switching, the printed body and finishing (§2.4), the 3-zone layout, daily, weekly and monthly lamp, clock and heat routines, and failure paths for controller/RTC, heat, printer access and leaks. |
| Consistency | PASS | Matches `requirements.md` v1.3 and `cost-sheet.md`: two 1 m builds + robot station, about 14 W per pot, 06:00–20:00, 2 Pico/DS3231 controllers, micro:bit V2 + DS3231 for R, PETG body, 5 L jug, cap 800 pending, GF 15 Jan (about 800 PLN), printing by 29 Jan, winter break 1–14 Feb, G1 26 Feb, G2 12 Mar, G3 18 Jun, G4 25 Jun. Terms no longer used outside the change logs: "row", "R in the middle", "LED bars + timer". |
| Clarity | PASS | Zone sizes, lamp lengths and wattages, heights, schedule times and tolerances (±5 min, ±1 min), heat limit (45 °C), print, finishing and test dates are all numbers. |
| Conflicts | PASS | One "A" per RACI row. Spraying always has an adult. Mains is only reached through CE supplies, and students build only 12 V / 5 V. "Class = build = lamp" is flagged as a limitation. Printing is scheduled before the winter break. |
| Dependencies | PASS | 3 critical paths (§5) tie DEP-04, 05, 06, 12, 13–16 to GF, G1 and G2. |
| Testability | PASS | §8 maps every requirement, including F-41, F-42, NF-15 and NF-16, to evidence. |
