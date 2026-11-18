# Requirements: Potato-Growing Service as Action Project

**Project title (from the Action Proposal):** Educating children about food security and sustainable farming through a semester-long potato-growing project.
**Type:** IB MYP Service as Action (SA). The project is student-planned and teacher-supervised.
**Workshops:** **two 2-hour workshops** per class: **W1 "Theory and planting day"** (Mar) and **W2 "Harvest and results"** (Jun). That is 4 sessions in total.
**Location / setup:** **indoors**, in a classroom of about 15 m² at a school in Warsaw, Poland (Europe/Warsaw). There are **two 3-pot builds** (Build A: A1–A3, Build B: B1–B3, each about 1 m long) and a **separate robot station** (pot R). Each setup has **its own 12 V LED lamp** (about 14 W per pot), switched on for 14 h/day by a clock-based controller. The hardware spec and prices are in **`cost-sheet.md`**.
**Community:** **two MYP 1–2 classes** (Class A and Class B), split into **6 groups**. Each group owns one pot.
**Period:** December 2026 – June 2027 (7 months).
**Version:** 1.3, 18 Nov 2026. This version was revised after the teacher's design decisions on layout, lighting, controllers, the printed robot and the budget (see the Change Log).
**Related documents:** `action-architecture.md` (how the project is organised), `goals.md` (aims, SMART objectives, IB mapping), `workshop-plan.md` (session plans), `research-guide.md` (research topics and sources), **`cost-sheet.md` (hardware specification and prices: source of truth)**, `funding-propositions.md` (how to raise the money).

> **How to read this document.** Every requirement has an ID (e.g. `REQ-F-09`) and an **acceptance criterion**, which is the check that proves it was met. "Must" = required for success. "Should" = strongly wanted. "Could" = stretch or optional. IDs marked *(removed)* are kept so that numbering stays stable. IDs marked *(revised)* changed in meaning in this version.

### Change Log v1.2 → v1.3
| Change | Affected IDs |
|---|---|
| **Layout:** the 2.1 m row is replaced by **two separate 3-pot builds** (Build A: A1–A3, Build B: B1–B3, each about 1 m long) plus a **separate robot station** for pot R (about 40 × 40 cm + tank). All three are in the same room, away from radiators and windows. "R in the middle of the row" and the 2.1 m wall requirement are **removed**. | REQ-F-09, F-20, F-22, NF-04, NF-13, CON-05, A-04, RSK-06, RSK-17, DEP-03, OQ-14 *(revised)* |
| **Lighting:** "2 LED bars + 1 plug-in timer" is **replaced** by a **12 V full-spectrum LED strip lamp per setup** in aluminium profiles. Each build has 3 × 1 m (about 42 W). The robot pot has about 1 m (e.g. 3 × 33 cm, about 14 W), so there is **about 14 W per pot everywhere**. The lamps are hung 40–60 cm above the leaves and are **on 14 h/day (06:00–20:00)**. This is within the 12–14 h rule; the Plantenga rationale is kept. Monthly lux check at all 7 pots with the 70% rule. | REQ-F-13 *(revised)*, NF-03, NF-10, NF-15 *(new)* |
| **Controllers:** **2 light controllers** (Raspberry Pi Pico + DS3231 RTC + logic-level MOSFET + 12→5 V buck + inline fuse). The robot also switches **its own lamp** (second MOSFET + its own DS3231). CE plug-in power supplies only. Students build only 12 V / 5 V circuits, with no mains wiring. The robot has a common ground. | REQ-F-41 *(new)*, F-15, F-16, F-34, NF-03, BR-17 *(new)* |
| **Robot body:** **fully 3D-printed in PETG** (base with pot ring, tank cradle, electronics box, sensor guard, nozzle arm, lamp frame) + printed boxes for both light controllers. Post-processed (sand P120→P600, filler primer, colour, clear coat, sealing). The reservoir is a bought or reused **5 L jug**, not printed. The robot uses a **micro:bit V2** with a breakout board. | REQ-F-15, F-16, F-42 *(new)*, NF-16 *(new)*, DEP-16 *(new)*, RSK-26 *(new)*, OQ-19 *(new)* |
| **Children:** **6 × 1 L measuring jugs** (one per group) for hand watering | REQ-F-11 |
| **Budget:** `cost-sheet.md` is the source of truth. Full price 1,120–2,111 PLN, lean 771–1,322, lean + savings about 500–800. **Cap raised to 800 PLN (pending teacher approval, OQ-02).** BR-14 scale-down is replaced by the cost-sheet §5 savings. Funding target is about 800 PLN. Electricity is about 137 kWh, about 140–165 PLN (the school pays; OQ-18). | §8 *(rewritten)*, REQ-NF-07, F-36, F-37, F-38, F-40, CON-04, A-05, BR-14 *(revised)*, OQ-02, OQ-18 *(new)* |
| **New risks:** lamp/LED heat, 3D-printer access, controller/RTC failure, light inequality between separate lamps (RSK-06 revised). Electrical-build and funding risks updated. | RSK-06, 08, 13, 20 *(revised)*; RSK-25…27 *(new)* |
| *Kept from the coordinator's edits:* the Mazowieckie calendar (winter break 1–14 Feb 2027, chitting 25–29 Jan, OQ-08 closed), the OQ-10 wording, and the `cost-sheet.md` / `funding-propositions.md` pointers in §8 (now integrated) | CON-02, REQ-F-07, §8 |

### Change Log v1.1 → v1.2
| Change | Affected IDs |
|---|---|
| Setup changed from 6 pots on a 100 × 70 cm table to **7 pots in one row along a wall**: A1 A2 A3 **R** B1 B2 B3, spacing about 30 cm, on a low bench/shelf or on a mat on the floor | REQ-F-09, F-13, NF-04, NF-13, CON-05, A-04; A-12 removed; OQ-07 closed |
| Community grew from 1 cohort in monthly care teams to **2 classes × 3 groups** (5–8 children each). **Each group owns one pot all season.** | ACT-03, REQ-F-11, F-32 *(revised)*, BR-11 *(revised)*, DEP-11 *(revised)*, A-02 |
| **Monthly team rotation and handover sheets removed.** They are replaced by **pairs taking turns** inside each group, a **pot logbook**, and a **weekly IB leader check**. | REQ-F-32 *(revised)*, BR-11 *(revised)*, NF-11, glossary |
| Robot simplified to a **fixed design** (no servo arm, no 180° sweep) that waters **one pot, R**. The old static fallback is now the main design. The fallback is now algorithm-manual only. | REQ-F-15 *(revised)*, F-16 *(revised)*, F-18, BR-03 *(revised)*; RSK-18 removed |
| The comparison is now **R vs the 6 children's pots** (mean and range), plus **class vs class and group vs group** as a friendly competition. **n = 1 robot is a demonstration.** | REQ-F-20…23 *(revised)*, F-35 *(new)* |
| Chitting: **the IB group chits 21 labelled tubers in early February** (3 per group + 3 for R). **At W1, each group picks its best one** using BR-13. The robot's tuber is picked by the same rule. **All 7 chosen tubers are 40–60 g and matched by mass.** Take-home is now optional. | REQ-F-07 *(revised)*, F-10, F-33 *(revised, now Could)*, BR-13 *(revised)* |
| **Workshops cut from 6 × 40 min to TWO 2-hour workshops**: **W1 "Theory and planting day"** (1–12 Mar 2027) and **W2 "Harvest and results"** (1–11 Jun 2027, buffer to 18 Jun). **W3–W6 are removed.** Each runs once per class, giving **4 two-hour sessions** (2 if a joint A+B session is possible in a large room). The **baseline quiz and survey move to the start of W1**. **The IB group does the chitting before W1.** Dec–Feb is IB-group-only time. Between W1 and W2 there are pair care visits, earthing up supervised by an IB leader, and Monday heights on a wall progress chart. *(An interim 3-session version was replaced in the same revision.)* | REQ-F-01…08, F-12, F-14, F-19, F-21, F-23, F-24, F-29, F-33, F-35, NF-01, NF-04…06, BR-07, BR-13, BR-16 *(created and removed within v1.2)*, DEP-02, DEP-07, DEP-11, RSK-10, RSK-21, RSK-24 *(new)* |
| Light: **two LED bars of about 100–120 cm each on one timer**, 12–14 h/day (unchanged from the coordinator's edit). A light check is done at every pot. | REQ-F-13 |
| Soil changed to 70 L (2 × 50 L compost + perlite + slow-release fertiliser). Expected harvest is about 2–3.5 kg in total. | REQ-F-09, F-14 |
| **New budget (cap 450 PLN) and a funding plan** | §8, REQ-NF-07, CON-04, A-05, REQ-F-36…40 *(new)*, REQ-NF-14 *(new)*, BR-14, BR-15 *(new)*, DEP-04, DEP-13…15 *(new)*, RSK-20, RSK-23 *(new)* |
| Risks and open questions updated | RSK-05, 06, 17, 19 *(revised)*; RSK-21, 22 *(new)*; OQ-12…16 *(new)* |
| *Kept from the coordinator's v1.1 edits:* light 12–14 h/day (Plantenga et al., 2016; research-guide.md Topic 2); variety 'Vineta' or 'Impresja'; robot demo + predictions (now at W1) | REQ-F-10, F-13, F-19 |

<details><summary>Earlier history (v1.0 → v1.1)</summary>

v1.1 moved the project from outdoor grow bags to an indoor 6-pot table. It introduced a servo-arm robot, the 26 Feb robot gate, planting on 1–12 Mar and harvest on 1–11 Jun, the stage watering schedule (BR-09), monthly care teams, take-home tubers, plant-health care (F-31), the housekeeping NFR (NF-13), and the frost rule being replaced by a temperature rule (BR-02).
</details>

---

## 1. Problem Statement

MYP 1–2 students (ages 11–13) mostly see food as something that comes from a shop. Few have planted, cared for and harvested a crop. They also don't know how a staple crop like the potato connects to **food security**, meaning whether people can reliably get enough food. The students' Action Proposal states the need as *"practical knowledge regarding the growth of potatoes, how to grow your own food"*, because *"in the near future growing our own food could be useful."*

The project's response is a series of workshops from December to June for **two MYP 1–2 classes**. **Each group of 5–8 children owns one potato pot** for the whole season. They choose, plant, water, earth up and harvest it themselves (the IB group chits the tubers beforehand). The IB student group builds a **simple watering robot** that cares for a seventh pot on its own robot station. Children compare their care with the robot's, and the groups and classes compete in a friendly way. This is the *Scientific and Technical Innovation* element. As the AP asks, the group also **finds a way to get the materials**, through a funding plan with the parents' council, donations and a school sale.

**Why it matters:** the potato is one of the world's most important food crops and a traditional staple in Poland. The students check the exact facts and sources in `research-guide.md` (A-10). Growing it teaches food security, sustainability and the scientific method in a way children can see and touch.

---

## 2. Stakeholders and Actors

| ID | Actor | Role / goals | Interest |
|----|-------|--------------|----------|
| ACT-01 | **Student group** (project owners; 4 students assumed, A-01) | Plan and run 4 two-hour sessions (2 workshops × 2 classes), chit the tubers, raise funds, build the robot, check group logbooks weekly, collect data, keep the process journal, present | Meet the SA learning outcomes and deliver real benefit |
| ACT-02 | **Supervising teacher** (SA supervisor) | Approve plans, budget, funding requests and safety. Be present at sessions. Sign off consent and publication. Handle money with the parents' council. | Safety, quality, IB compliance |
| ACT-03 *(revised)* | **MYP 1–2 students**: **Class A and Class B**, each split into **3 groups of 5–8** (6 groups, about 30–48 children) | Take part in 2 two-hour workshops. Each group picks its best tuber from the 3 the IB group chitted for it, then plants and cares for **its own pot** (A1–A3, B1–B3). Pairs take turns on care visits and write in the pot logbook. Do the quizzes and give feedback. | Learn to grow food, have fun, see results, win the friendly competition |
| ACT-04 | **MYP 1–2 teachers** (Class A and Class B) | Give lesson time (2 two-hour slots per class). Supervise care visits. Give feedback. | Lesson time used well, children safe |
| ACT-05 | **Specialist** (optional) | Recorded interview | Share expertise |
| ACT-06 | **Parents / guardians** | Photo and publication consent. Optional: plant a spare tuber at home, donate to the crowdfunding, buy at the school sale. | Safety, privacy, involvement |
| ACT-07 | **Headteacher / MYP coordinator / caretaker / IT department** | Approve the space, wall and sockets, online publication and **written permission for any school sale**. The IT department **lends the micro:bit V2**. The school or a member's family provides **3D-printer access**. | Reputation, safety, legality |
| ACT-08 | **Next year's SA group** | Receive the handover pack | Continuity |
| ACT-09 *(new)* | **Parents' council (Rada Rodziców)** | Decides on a funding request. May hold the funds or the crowdfunding money. | Supports school projects |
| ACT-10 *(new)* | **Donors and sponsors**: local garden centre or seed supplier, crowdfunding donors, programme funders (e.g. Fundacja ORLEN) | Give money or materials in exchange for thanks on the poster | Community goodwill, visibility |

---

## 3. Scope

### 3.1 In Scope
1. **Two 2-hour workshops** per class: **W1 "Theory and planting day"** (1–12 Mar 2027: about 50 min theory, a break, then about 60 min of planting in 3 rotating stations) and **W2 "Harvest and results"** (1–11 Jun 2027: rotating stations, results, presentations). Each runs once for Class A and once for Class B (or jointly in a large room), giving **4 sessions**. Detail is in `workshop-plan.md`. **December–February is IB-group-only time** (research, funding, chitting, robot).
2. An **indoor growing system**: **7 identical 10 L pots**, arranged as **two 3-pot builds** (Build A: A1–A3, Build B: B1–B3, each about 1 m long, on a mat or low bench) and a **separate robot station** (pot R, about 40 × 40 cm + 5 L tank). Each pot has a drip saucer. **Each setup has its own 12 V full-spectrum LED strip lamp** (about 14 W per pot) on a 14 h/day schedule.
3. **Chitting by the IB group** in early February: 21 labelled tubers (3 per group, A1–A3 / B1–B3, + 3 for R), with a weekly sprout log in each pot logbook. These are shown at W1 ("inside a potato"). **At W1, each group picks its best tuber** (BR-13). Spare chitted tubers may go home (optional).
4. A **fixed, low-voltage watering robot** for **pot R**: a borrowed micro:bit V2 on a breakout board, a capacitive moisture sensor, a 5 V pump in a 5 L jug, a MOSFET-switched pump, and a silicone-tube nozzle above the soil. It also switches its own lamp via a second MOSFET and its own DS3231 clock. Its body is **fully 3D-printed in PETG** and post-processed. It covers weekends and holidays.
4a. **Two light controllers** (one per build): Raspberry Pi Pico + DS3231 clock + logic-level MOSFET, switching each build's 12 V lamp 06:00–20:00, in printed boxes.
5. **Group care**: each group owns its pot all season. **Pairs take turns** on 2–3 care visits per week and record everything in the **pot logbook**. An IB student leader does a **weekly check**.
6. A **comparison and friendly competition**: R vs the 6 children's pots (mean and range), Class A vs Class B, and group vs group. Measures are height, water given, harvest mass, tuber count and water productivity.
7. A **funding plan and budget** (cap **800 PLN**, pending teacher approval; see `cost-sheet.md` and `funding-propositions.md`), including permission, donation thanks and transparent records.
8. Assessment (8-question pre/post quiz, survey, feedback), an optional specialist interview, the harvest event, the final SA presentation, a process journal, reflections and a handover pack.

### 3.2 Out of Scope
- Outdoor growing at school. Weather or frost management at school.
- Cooking or eating the harvest at school. Taking the harvest home only with school approval (OQ-04).
- A servo arm or any moving robot parts (removed in v1.2). A robot that waters more than pot R. Wi-Fi or internet. **Any mains (230 V) wiring built by students**: only CE plug-in power supplies are plugged into the mains. A 3D-printed water tank (printed parts are not watertight).
- Monthly care-team rotation and team-to-team handover sheets (removed in v1.2).
- Any workshop other than W1 (Mar) and W2 (Jun). The former W3–W6 are removed in v1.2. Earthing up and mid-season measuring happen during care visits.
- Children chitting tubers in class (the IB group chits them before W1).
- Statistical claims about robot vs children. **n = 1 robot pot is a demonstration**, not proof.
- Supervising or checking home growing of spare tubers.
- **Public collections** (street, door-to-door, or outside school grounds). Children handling money. Children owning the crowdfunding account (BR-15).
- Care during the summer holidays. Everything ends by 25 June 2027.

### 3.3 Glossary (unified terms)
| Term | Meaning |
|---|---|
| **Class A / Class B** | The two participating MYP 1–2 classes, taught separately |
| **Group** | 5–8 children from one class who **own one pot** all season (Groups A1–A3, B1–B3) |
| **Pair** | 2 children (or 3 if the group size is odd) from one group who do one care visit together. Pairs take turns. |
| **Children's pots** | A1, A2, A3, B1, B2, B3, each cared for only by its own group |
| **Pot R / robot station** | The single pot watered only by the robot. It stands on its own **robot station** (printed base, tank cradle, electronics box, lamp frame), separate from both builds. |
| **Build A / Build B** | A 3-pot set-up (A1–A3 or B1–B3, about 1 m long) with its own 3 × 1 m LED lamp and its own light controller. Build A belongs to Class A, Build B to Class B. |
| **Light controller** | Raspberry Pi Pico + DS3231 real-time clock (RTC) + logic-level MOSFET + 12→5 V buck converter + inline fuse, in a printed box. It switches one build's 12 V lamp on 06:00–20:00. |
| **Lamp** | 12 V full-spectrum LED strip in aluminium profiles (the same product for all 3 setups). About 14 W per pot. |
| **Pot logbook** | One booklet per pot, kept next to it: sprout log, every care visit (date, pair, dry yes/no, ml, notes), heights, earthing up, problems. **It is the handover tool between pairs.** |
| **IB leader check** | A weekly check of all 7 logbooks and pots by an IB student (growing & care lead), signed in each logbook |
| **Stage volume** | Water per pot per watering for the current growth stage (BR-09) |
| **Dry test** | For children: a finger 2–3 cm into the soil feels dry. For the robot: the sensor reading is below the calibrated threshold. |
| **Peek window** | The clear pot wall, uncovered by briefly removing the black paper (only if clear pots are used, see REQ-F-09) |
| **W1, W2 / W1-A, W1-B** | The two 2-hour workshops. **W1** = theory and planting day (Mar). **W2** = harvest and results (Jun). The suffix shows the class run. W3–W6 are removed. |
| **G0, GF, G1–G4** | Project gates. GF is the funding gate (see `action-architecture.md` §5). |
| **Handover pack** | The end-of-project folder for *next year's* SA group (REQ-F-30) |

---

## 4. Functional Requirements

### 4.1 Workshops and Learning Activities

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-01 *(revised v1.2)* | Must | The IB group delivers **exactly 2 workshops of 120 min each** (including a break). **W1 "Theory and planting day", 1–12 Mar 2027**: Part 1 is about 50 min of theory, then a break, then Part 2 is about 60 min of planting in **3 rotating stations**. **W2 "Harvest and results", 1–11 Jun 2027** (buffer to 18 Jun), uses **3 rotating stations** plus a whole-class results part. Each workshop runs **once per class**, giving **4 two-hour sessions**. A joint A+B run is allowed only in a large room (OQ-17). At each build, groups come **in turns** (REQ-NF-04). *(W3–W6 are removed.)* Detail is in `workshop-plan.md`. | Attendance registers for 4 dated sessions (or 2 if joint). Each lasted 110–130 min. |
| REQ-F-02 *(revised)* | Must | **One lesson plan per workshop** (2 plans), used for both classes. Each plan is approved by the supervising teacher **≥ 5 school days before its first run**. | 2 approved plans with dates |
| REQ-F-03 *(revised)* | Must | Each workshop is **interactive**, with **3 rotating stations** (W1 Part 2, W2), each with ≥ 1 hands-on activity. W1 Part 1 theory includes ≥ 3 interactive elements (for example showing chitted potatoes, a question game, written predictions). **Active time ≥ 60%** of each session. | Timed plan blocks. Teacher's check. |
| REQ-F-04 *(revised)* | Must | **8-question quiz** (max 8). **Pre** at the **start of W1, before any teaching**. **Post** in **W2**. Identical items, personal codes. | Matched-pairs table per class and pooled (REQ-NF-11) |
| REQ-F-05 *(revised)* | Should | Pre-survey (start of W1) and post-survey (W2), ≤ 5 questions each, 1–5 smiley scale | Both collected. Means per question per class. |
| REQ-F-06 *(revised: was sprouting experiment)* | Should | **Chitting demonstration** in W1 Part 1 ("inside a potato": tuber, eyes, chitting). The IB group shows tubers it chitted in **light vs dark** (≥ 2 tubers per condition, chitted from early February), plus 1 un-chitted tuber, so the children can see the difference. | Demo tubers and photos of both conditions in the W1 plan |
| REQ-F-07 *(revised: chitting owner = IB group)* | Must | **Chitting by the IB group, starting 25–29 Jan 2027 (the last school week before the Mazowieckie winter break)**: **21 certified seed tubers** (40–60 g), 3 per group, **labelled A1–A3 / B1–B3**, plus 3 labelled R. They sit in egg boxes in a light, cool place (about 10–15 °C) for 4–6 weeks until W1. The IB group writes a **weekly sprout log** (number of sprouts, longest sprout in mm) in each pot logbook, with **≥ 4 weekly entries** before W1. *(Children no longer chit in class.)* | 21 labelled tubers. ≥ 4 sprout-log entries in 7 of 7 logbooks by W1. |
| REQ-F-08 *(revised)* | Must | **Two-way learning**: every workshop session ends with 5 min of feedback, and children's logbook notes count as feedback too. **≥ 2 documented changes** come from children's feedback, questions or logbook notes. | Feedback in 4 of 4 sessions. Change log ≥ 2. |

### 4.2 Indoor Growing System

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-09 *(revised v1.3)* | Must | **Exactly 7 pots of 10 L** (about 25 cm diameter × 25 cm), **all of the same type**, with drainage holes and a drip saucer each. **Layout:** **Build A** = A1–A3 in a row of about **1 m** (about 33 cm between pot centres). **Build B** = B1–B3, the same. A **robot station** for **pot R** (footprint about **40 × 40 cm** plus the 5 L tank) stands **separately from both builds**. All three are **in the same room**, **≥ 1 m from radiators and windows**, each on a plastic mat or low bench. *Preferred pot:* clear plastic wrapped in removable black paper (peek windows). *Allowed:* reused food-grade buckets, but only if **all 7 are the same type**. If the buckets are opaque, peek counts (REQ-F-21) and BR-12 are dropped. **Soil:** one batch from 2 × 50 L universal potting compost, plus perlite (about 20%) and slow-release fertiliser per the label. About 70 L is needed. Each pot is filled to about 12–15 cm, then **1 chitted tuber** is planted about 10 cm deep. Planting is in **W1 Part 2, 1–12 Mar 2027**. Each group plants its own pot, and **the IB group plants and calibrates R the same day**. | Planting record: pot ID, group, tuber code, mass (g), date. 7 pots planted 1–12 Mar 2027. Photo of both builds and the robot station, with distances to radiators and windows marked. |
| REQ-F-10 *(revised)* | Must | **Certified seed potatoes** of **one** early or very early variety (**'Vineta' or 'Impresja'**, both in the COBORU variety list; one variety only, so variety is not an extra variable). Buy **about 2 kg** (≥ 21 tubers of 40–60 g, plus a few spares; `cost-sheet.md` §2 A) **by 22 Jan 2027**, before chitting starts on 25–29 Jan. Extra tubers for grow-kit pre-orders (`funding-propositions.md` P4) are bought from the kit income. Supermarket potatoes are allowed **only** in the sprouting experiment. | Receipt or label with variety and certification, dated ≤ 22 Jan 2027. ≥ 21 tubers of 40–60 g. |
| REQ-F-11 *(revised)* | Must | **Each group waters only its own pot.** **Pairs take turns** on **2–3 care visits per school week** of **5–10 min**. On each visit, the pair reads the logbook, does the dry test, and **if dry** measures the **stage volume** (BR-09) with **its group's 1 L measuring jug** (6 jugs, one per group) and pours it onto the soil, never the leaves. They empty the tray after about 30 min (or an adult does) and **write the visit in the pot logbook** (date, pair, dry yes/no, ml, notes). | Per pot: logbook covers ≥ 80% of planned visits from planting until watering stops. Each entry has a date, the pair and ml (0 if not dry). |
| REQ-F-12 *(revised)* | Must | **Earthing up** 2–3 times (April–May), each time when the stems are about **15 cm** above the soil, until the pot is full to about 2 cm below the rim. It is done **during the pair's care visit, supervised by an IB leader** (no separate May workshop). Each group earths up its own pot. The IB group earths up R on the **same day** as the children's pots. | Each logbook shows ≥ 2 earthing-up entries |
| REQ-F-13 *(revised v1.3)* | Must | **Indoor environment.** (a) **One lamp per setup**, all made from **the same 12 V full-spectrum LED strip product** mounted in **aluminium profiles**: **Build A and Build B** each get **3 × 1 m** (about 42 W per build). **Pot R** gets about **1 m in total** (e.g. 3 × 33 cm, about 14 W). That gives **about 14 W per pot everywhere**. Each lamp hangs **40–60 cm above the leaves** (rope ratchet hangers, or string + printed clips, on a frame or shelving) and is raised as the plants grow (to about 80–100 cm including the pot). (b) **Light on 14 h/day, 06:00–20:00**, switched by the build's light controller (REQ-F-41) or by the robot (REQ-F-15). 14 h is within the **12–14 h rule**: not longer, because in LED studies long days delayed tuber formation in some potato types (Plantenga et al., 2016; see research-guide.md, Topic 2). (c) All setups are **≥ 1 m from radiators and windows** and kept at **15–20 °C**. A min/max thermometer per setup is read at every IB leader check and logged. (d) **Light check at all 7 pots** at planting and monthly, with a phone lux reading at soil level, the same phone and the same app. The **weakest pot must be ≥ 70% of the strongest.** Because the lamps are separate, a low reading is fixed by **adjusting that lamp's height** (all lamps aim for the same lux), not by moving pots between setups. | Photos of the 3 lamps. Controller schedule log. Weekly lamp-height entries. Temperature log. Monthly light-check sheet with 7 readings within the 70% rule. |
| REQ-F-14 *(revised)* | Must | **Harvest** in **W2, 1–11 June 2027** (buffer to 18 June), with each group harvesting its own pot in turns. Watering stops **10–14 days before** harvest (BR-09). **Per pot**: total tuber mass (g, scale ≤ 5 g resolution), tuber count, and green or damaged count. Green tubers are discarded (REQ-NF-01). Expected yield is about **0.3–0.5 kg per pot** (about 2–3.5 kg total). | Harvest table complete for 7 of 7 pots, including any 0 g pot. Date between 1 and 18 June 2027. |
| REQ-F-31 | Must | **Plant-health care**: an aphid check (undersides of leaves) on ≥ 1 visit per week per pot. Let the topsoil dry 2–3 cm between waterings (to avoid fungus gnats). No standing water in trays for more than 30 min. Sticky traps allowed. No chemical pesticides. Problems are written in the logbook. | Weekly "pest check" entry in each logbook. Every pest finding has a logged action. |
| REQ-F-32 *(revised: was monthly team rotation)* | Must | **Pot ownership and pair turns.** Each class is split into **3 groups of 5–8** (6 groups in total), agreed with the class teacher. Every child is in exactly one group, and **every child is in a pair**. Each group **owns one pot** (A1–A3, B1–B3) from W1 (choosing and planting) to W2 (harvest). Group and pot assignment is announced at the start of W1. Inside the group, **pairs take turns** on care visits following a **pair rota** written on the logbook cover. **The pot logbook is the handover tool:** before acting, each pair reads the last entry. An **IB student leader checks all 7 logbooks and pots weekly** (≤ 15 min), signs each logbook, and notes missed visits or problems. | Group and pair list covering 100% of children in both classes. Pair rota in 6 of 6 logbooks. IB leader signature in each logbook for ≥ 90% of weeks from planting to harvest. |
| REQ-F-33 *(revised, now Could)* | Could | **Spare chitted tubers** (the 2 not chosen per group, plus leftover spares) may go home at **W1** with children who want them. Each comes with a **bilingual one-page parent guide**: keep chitting in light and cool; plant in a pot indoors or outdoors **after mid-April**; follow the solanine rules (REQ-NF-01); optionally send a photo by 25 June (consent applies). | Take-home list. Guides handed out, 1 per tuber sent home. |

### 4.3 Watering Robot

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-15 *(revised v1.3)* | Must | **Fixed watering robot for pot R** (spec in `cost-sheet.md` §1 and §2 D). **Electronics:** a **borrowed micro:bit V2** on a **breakout / edge-connector board**, **1 capacitive soil-moisture sensor** in R, a **5 V mini submersible pump** in a **bought or reused 5 L jug** (never printed), **silicone tubing** to a nozzle held about 2–3 cm above the soil and **≥ 5 cm from the stem** (soil only, never leaves), and a **logic-level MOSFET** for the pump with a **diode across the pump motor**. **Own lamp:** a **second logic-level MOSFET** and its **own DS3231 clock** switch R's about 1 m LED lamp 06:00–20:00. **Power:** a CE 5 V / 2 A USB supply (micro:bit, pump) and a CE 12 V / 2 A supply (lamp), with a **common ground** between the 12 V and 5 V circuits and an inline fuse on the 12 V line. **Control rule:** at least every 60 min, read the sensor. If it reads "dry" and R has not been watered in the last 24 h, pump R's stage volume. **No moving parts.** **Body:** 3D-printed PETG (REQ-F-42). **Footprint:** about 40 × 40 cm plus the tank. | Wiring diagram (both circuits, common ground marked), code and photo in the journal. Demo: dry soil triggers pumping, wet soil does not, and the lamp switches at the set times. |
| REQ-F-16 *(revised v1.3)* | Must | **"Working" by 26 Feb 2027** = passes a **bench test of ≥ 7 consecutive days** (start by 19 Feb, after the 1–14 Feb winter break) on the printed robot station with a test pot: (a) ≥ 3 correct triggers; (b) 0 false triggers; (c) water lands inside the pot in **10 of 10** runs; (d) **0 drops on leaves** (leafy test plant or paper "leaves" 10 cm above the soil); (e) **no water inside the printed electronics box**, checked daily; (f) the power supply works for 7 days; (g) **the robot lamp switches on and off within ±5 min of 06:00 / 20:00 every day**; (h) **power-cut test**: unplug for 5 min, and the clock and schedule are still correct afterwards. | Bench-test log signed by the supervising teacher ≤ 26 Feb 2027 |
| REQ-F-17 | Must | **Robot watering record**: the code counts pump runs. A student reads the counter **every school day** and on the first school day after any break. Water = runs × calibrated ml per run. The stage volume setting is updated on the stage-change day (BR-09) and logged. All of this goes in **R's logbook**. | R logbook covers ≥ 90% of school days from planting to watering stop. Calibration (3 runs, mean) recorded. |
| REQ-F-18 | Must | **Accuracy**: each run delivers within **±20%** of the stage volume (jug, 3 runs). **0 ml outside the pot or tray** (paper-towel test). | Test recorded by 26 Feb and repeated at each stage change |
| REQ-F-19 *(revised)* | Should | **Robot explained to the children in W1**. Part 1 covers "the robot and the big question" and the fair test, and children write their **predictions** ("Who will grow bigger potatoes: the robot or us?"). In Part 2, the **robot station at pot R** does the finger test vs the sensor reading on the micro:bit, and an **unplugged "robot rules" activity** (children act out the if–then rule). A rule card is posted at R. Detail is in `workshop-plan.md`. | W1 plan includes both parts. Prediction sheets collected (both classes). Rule card at R. |
| REQ-F-34 | Must | **Holiday and weekend cover for R**: the robot (watering **and its own lamp**) runs continuously, including weekends and breaks (e.g. Easter, 25–30 Mar 2027). Both build lamps also keep running on their controllers. The 5 L reservoir is **filled on the last school day before any break of ≥ 2 days**. It must hold **≥ 1.5 × the expected use** for that break (at peak, about 0.4 L/day, so 5 L covers about 12 days). | "Filled before break" entry in R's logbook for every break of ≥ 2 days. No empty-reservoir event. |
| REQ-F-41 *(new)* | Must | **Two light controllers** (one per build): **Raspberry Pi Pico + DS3231 RTC (with CR2032 battery) + logic-level MOSFET module** (3.3 V gate; **not IRF520**), switching the build's 12 V lamp **on 06:00–20:00**. A **12→5 V buck converter** powers the Pico from the build's **CE 12 V / 5 A** supply. **Inline fuse** on the 12 V line. Each controller sits in a **printed box** (REQ-F-42) above water level. All 3 clocks (2 controllers + robot) are **set to the same time (±1 min)** at installation and checked weekly. | 7-day schedule log per controller (on/off times within ±5 min). Power-cut test passed (time kept). Clock-check entries weekly. Both done by 26 Feb 2027. |
| REQ-F-42 *(new)* | Must | **3D-printed robot body and boxes in PETG**: base with pot ring, tank cradle, electronics box, sensor guard, nozzle arm, lamp frame, plus **2 light-controller boxes**. About 1–1.5 kg of PETG including misprints. **Post-processing** (cost-sheet §6): remove supports and deburr (adult supervision); sand P120 → P240 → P400 (wet); filler primer, then P600; colour (2–3 thin coats); clear coat; **seal the seams of the water-facing parts** (tank cradle, nozzle arm, sensor guard) with silicone or epoxy. Printed **by 29 Jan 2027** (before the winter break). Finished and assembled **by 18 Feb 2027**. | Print log (part, date, mass of filament). Finishing log (step, date, adult present). **30-min water test** of the sealed parts with no water reaching the electronics box. Assembly photo by 18 Feb. |

### 4.4 Comparison Experiment and Friendly Competition

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-20 *(revised)* | Must | **Fair set-up**: all 7 chosen tubers are 40–60 g and **matched by mass** (target: heaviest minus lightest ≤ 15 g). All 7 pots use the same pot type, soil batch, planting depth, stage volumes (BR-09) and dry-test logic, and pass the light check (REQ-F-13 d). **Light is equal per pot, not by position:** every setup uses the same strip product at about 14 W per pot, the same height above the leaves (40–60 cm) and the same 06:00–20:00 schedule, and all 7 pots meet the 70% lux rule. All three setups are in the same room under the same temperature rule. **Intended differences:** R is checked by the robot at least hourly, 7 days a week, by one consistent "carer". Children's pots are checked 2–3 times per school week by rotating pairs. | Selection sheet with 7 masses (spread recorded). Light-check sheet (7 pots). Setup photo. |
| REQ-F-21 *(revised)* | Must | **Weekly measurements** (during care visits and the IB leader check, since there are no sessions between W1 and W2) from emergence to harvest for **all 7 pots**: tallest-stem height (cm), water given that week (ml, from logbooks), and temperature per setup (min/max). Optional: soil moisture. **Monthly from May**, if clear pots are used: tubers visible through the peek window (BR-12). Done by the IB data lead with the pair on duty. **Heights are measured every Monday** (or the first school day of the week) and added to a **wall progress chart** (height per pot, plus water so far), starting the first Monday after emergence. | Data sheet with a reading for every pot every week ("missing" if not taken). Weekly chart photos. |
| REQ-F-22 *(revised)* | Must | **Analysis**: (1) **R vs the children's pots**, comparing R's value with the **mean and range (min–max) of the 6 children's pots** for height, total water (L), harvest mass (g), tuber count and **water productivity (g per L)**. (2) **Class A vs Class B** (means of 3 pots each). (3) **Group vs group** ranking. (4) Each group's **visit completion** (% of planned visits). (5) A conclusion stating that **R is n = 1, a demonstration and not proof**, and naming ≥ 2 further limitations (e.g. pair changes, **separate lamps and controllers per setup**, so that "class" = "build" = "lamp"). | Analysis sheet, ≥ 2 charts, conclusion with the n = 1 statement and ≥ 2 other limitations |
| REQ-F-23 *(revised)* | Must | **Results reveal in W2** (each class, or jointly). **Pot R is revealed and harvested in front of the class.** A data station has children calculate **total water and g per L** from their own logbook, followed by a **results table**. **Each group gives a short presentation** (≤ 3 min) of its pot's story. ≥ 1 discussion question (e.g. "Is the robot a better gardener? What did people notice that the robot couldn't?") | W2 slides or results table. 6 of 6 group presentations. Discussion question recorded. |
| REQ-F-35 *(new)* | Should | **Friendly competition**: a results table ranks the 6 groups and the 2 classes on **harvest mass** and **water productivity**, with R shown as "robot benchmark". **Every group receives at least one award** from a published list (e.g. biggest harvest, most water-efficient, best logbook, best teamwork, closest prediction). Awards are announced kindly, and no group is labelled as "last". | Award list published at W1. Every group receives ≥ 1 award at W2. |

### 4.5 Specialist Interview (Stretch)

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-24 *(revised)* | Could | A **10–20 min interview** with ≥ 6 questions, ≥ 2 of them from children (collected at W1 or via the class teachers). The video is shown at the **W2 "specialist interview + food security" station**. If there is no interview, that station uses other approved material from `research-guide.md`. | Question list + recording. W2 station plan. |
| REQ-F-25 | Could | **Publish** it by **31 May 2027**, only with the specialist's consent, teacher/school approval and subtitles or a transcript | Consent + approval + URL + transcript |

### 4.6 Presentation, Evidence and Handover

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-26 *(revised)* | Must | **Harvest celebration** (W2): live weighing per pot, group presentations, results poster, competition awards (F-35), certificates for every child | Poster or photo (with consent). Certificates for all attendees of both classes. |
| REQ-F-27 | Must | **Final SA presentation** by **25 June 2027** (or the earlier SA deadline), covering need, actions, **funding**, data, reflection and SA outcomes | Date recorded. Slide deck stored. |
| REQ-F-28 | Must | **Process journal**: ≥ 1 entry per month per member (Dec–Jun), plus plans, logbook scans, data, photos (with consent), receipts and funding records | ≥ 7 monthly entries per member. Evidence index complete. |
| REQ-F-29 *(revised)* | Must | **Group reflection after each session run** within **3 school days**, plus a **monthly reflection** in each month with no session (Dec, Jan, Feb, Apr, May) | 4 session reflections + 5 monthly reflections, each on time |
| REQ-F-30 | Should | **Handover pack** by 25 June 2027, including the **funding contacts and lessons learned** (including a note to check the next EkoCzynni round, BR-14). Equipment is stored labelled. | Pack in a shared folder. Inventory. |

### 4.7 Budget and Funding *(new section; the AP action "figure out a way to acquire the materials")*

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-36 *(revised v1.3)* | Must | **Funding plan** = **`funding-propositions.md`**, approved by the supervising teacher **by 4 Dec 2026**. It lists each source (§8.2), the amount or items, the owner, the deadline and the status. Order: **ask first** (parents' council, loans, in-kind donations), then the deposit drive, sale and grow kits, then crowdfunding or a participatory budget as needed. | Teacher's approval of `funding-propositions.md` by 4 Dec 2026 |
| REQ-F-37 *(revised v1.3)* | Must | **Funding secured**: cash plus in-kind items (valued at the `cost-sheet.md` price) **≥ the planned spend** (target **about 800 PLN**, at most the approved cap) **by 15 Jan 2027** (gate GF). Prize money that could arrive later (e.g. "Być jak Ignacy") **does not count**. If short, BR-14 applies. | Money log and donor/lender list on 15 Jan 2027 showing secured ≥ planned spend, with written confirmations |
| REQ-F-38 *(revised v1.3)* | Must | **Permission for every fundraising activity** (bake sale, swap table, deposit drive, grow-kit pre-orders): held **only in a form the headteacher approves in writing** before any advertising. If selling to parents or staff would be a public collection, the sale is **among students only**, or organised in another permitted way (e.g. by the parents' council). Food follows the school food rules, with allergen labels. Money is held by an adult, never by MYP 1–2 children. | Signed or emailed permission per activity, dated before it. Cash count signed by 2 adults. |
| REQ-F-39 *(new)* | Must | **Thanks and transparency**: every donor or sponsor appears on a **thank-you list**, with consent for their name to be shown, on the results poster and in the final presentation. Each gets a thank-you note or email **within 10 school days** of the donation. A **spending report** (income, spend, balance) is shared with the parents' council and the crowdfunding donors by **25 June 2027**. Any surplus use is agreed with the funder. | Thank-you list. Sent-notes log. Spending report. |
| REQ-F-40 *(revised v1.3)* | Could | **Extra funding**: (a) an **online crowdfunding page on zrzutka.pl** (free), owned and run by an **adult**, with a clear goal, no children's personal data or photos without consent, and a spending update. (b) A **school participatory budget** proposal, if a round is open. (c) **"Być jak Ignacy"** (prizes up to 8,000 zł; joining is possible at any time; evaluation until 7 May 2027; verify the rules). (d) **Deposit drive** and (e) **grow-kit pre-orders**, as in `funding-propositions.md`, subject to REQ-F-38. | For each option used: URL, proposal, registration, or money-log entries |

---

## 5. Non-Functional Requirements

| ID | Category | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-NF-01 | **Safety: solanine** | Leaves, stems, flowers, berries and green tubers **must never be eaten**. This is briefed in W1 Part 1 and in W2 in both classes, and at the first care visit of each pair, shown on a poster at each setup, written in each logbook and in the parent guide. Nothing from the plants is eaten at school. Bake-sale food is kept completely separate from the plants (REQ-NF-14). | Briefings in plans. Poster photo. 0 incidents. |
| REQ-NF-02 | **Safety: hygiene** | Nitrile gloves offered for soil work. Handwashing with soap after every soil, fertiliser or plant contact (this is step 1 and the last step on the care card). Fertiliser is handled only by the IB group or adults. | Care card. Teacher's check. |
| REQ-NF-03 *(revised v1.3)* | **Safety: electrical** | **Only CE-marked plug-in power supplies** touch the mains: 2 × 12 V / 5 A (builds), 1 × 12 V / 2 A (robot lamp), 1 × 5 V / 2 A USB (robot). **Students build only 12 V and 5 V circuits. No mains wiring of any kind.** An **inline fuse on every 12 V line**. **Logic-level MOSFET modules** only (not IRF520, which overheats at 3.3 V). A **diode across the pump**. A **common ground** between the 12 V and 5 V circuits on the robot. LED strips **mounted only on aluminium profiles**. All electronics are in closed printed boxes **above water level**, with drip loops. Power supplies and plugs are **≥ 1 m from water or above it**. Any power strip is CE-marked and mounted off the floor. No cables across walkways. The teacher or caretaker inspects every circuit before first use and after changes. Children never handle plugs or powered electronics. | Signed inspection checklist for the 3 circuits (2 controllers + robot) before W1. Wiring photos with fuses marked. 0 incidents. |
| REQ-NF-04 *(revised)* | **Safety: supervision, handling, room capacity** | An adult is present at **100%** of the sessions and of all care visits. During hands-on work, ≥ 1 helper per 6 children. **At each build (15 m² room) at most 1 group plus 1 IB helper at a time** during W1 Part 2 and W2. The other groups are at the other stations. Full pots (about 7–8 kg) are **not lifted by children**. A bench, if used, is rated **≥ 40 kg per build** (3 pots of about 8 kg + saucers). The robot station stands on the floor or on a surface rated ≥ 20 kg (pot + 5 L tank). **Lamp frames are stable and cannot tip** (frames fixed or weighted). Floor-level setups are in marked zones. | Registers. Rota for groups coming in turns. Bench ratings or photos of the floor zones. Frame stability check. |
| REQ-NF-05 | **Age-appropriateness (11–13)** | Short sentences, pictures, a glossary. In the 2-hour workshops: the **W1 Part 1 theory (about 50 min) is split into blocks of ≤ 15 min**, each with an interactive element (for example handling the chitted tubers, a quiz game, writing predictions). **Each station is ≤ 30 min** with **≥ 2 activity types**. There is **a 10-min break** with movement in the middle. Care card with ≤ 5 picture steps. Quiz checked by an MYP 1–2 teacher. | Teacher sign-off on the quiz, care card, W1 Part 1 timing and 1 station plan |
| REQ-NF-06 *(revised)* | **Time** | **4 two-hour sessions** (2 per class), in **double-lesson slots** agreed with **both** class teachers by 4 Dec 2026 and confirmed ≥ 2 weeks ahead. This keeps the load on the class teachers to 2 slots each. **Care visits of 5–10 min, 2–3 per school week per pot.** With 3–4 pairs per group, each child does about **1 visit every 1–2 weeks**. IB group workload is about 2–2.5 h per member per week on average (4 sessions, chitting, weekly checks, robot, funding; Dec–Feb and Apr–May have no sessions). | Calendar with 4 two-hour slots agreed by 4 Dec 2026. Visit durations checked in March. Hours tally. |
| REQ-NF-07 *(revised v1.3)* | **Budget** | Total spending **≤ 800 PLN** (cap raised from 450, **pending the supervising teacher's approval**, OQ-02), following the **lean prices plus savings in `cost-sheet.md`** (target about 500–800 PLN). Every purchase is approved beforehand and has a receipt. **Borrow and reuse first** (micro:bit, buckets, saucers, jugs, frames, phone charger, school 3D printer). **Electricity** (about 137 kWh, about 140–165 PLN) is **outside the cap**, paid by the school if confirmed (OQ-18). | Budget sheet and receipts. Total ≤ approved cap. |
| REQ-NF-08 | **Consent and data protection (GDPR / RODO)** | Photos only with image consent. Publication needs publication consent. Quiz data is coded. **No children's names or photos on crowdfunding or donor materials without publication consent.** Donor names are shown only with the donor's consent. | Consent list checked. 0 breaches. |
| REQ-NF-09 *(revised)* | **Inclusion** | Every child is in one group and one pair. Groups are mixed by the class teacher (not self-picked), so no child is left out. Rotating roles within the pair (waterer or recorder). Bilingual EN/PL care card, logbook template and parent guide. Allergy and needs check (including **food allergens for any bake sale**). Table-height or floor-zone access adapted for mobility needs. | Group list. Bilingual sheets. Needs check record. |
| REQ-NF-10 | **Sustainability** | Reused food-grade buckets or pots where possible. Peat-free compost if it costs ≤ 1.5 × standard. Pots, lamps, controllers, printed parts and robot reused next year. Spent soil composted. Water productivity measured. LED lamps on a 14 h schedule. **Energy use estimated** (about 98 W total, about 1.4 kWh/day, about 137 kWh/season) and reported. PETG misprints collected for recycling where possible. | Purchase list. Inventory. |
| REQ-NF-11 *(revised)* | **Data quality** | Same method every week. Quiz analysed as matched pairs only. Missing data marked "missing". **All 7 logbooks use the same template.** | Protocol card. Template used 7 of 7 times. |
| REQ-NF-12 | **Accessibility of outputs** | Subtitles or transcript for video. Slides ≥ 24 pt with colour-blind-safe charts. Crowdfunding text in Polish (and English). | Check before publication |
| REQ-NF-13 *(revised v1.3)* | **Classroom space and housekeeping** | Space for **two builds of about 1 m × 35 cm each** (with lamp frames) plus **one robot station of about 40 × 40 cm + tank**. These are 3 separate zones in one room, **≥ 1 m from radiators and windows**, and **not blocking doors, escape routes or windows that must open**, with **≥ 80 cm clear walkway** around them. A mat under each zone. A drip saucer under every pot. A spill cloth at each zone. Cables off the floor. Lamps mounted or shielded so they don't shine into seated pupils' eyes. Stakes or rings keep the foliage (40–50 cm spread) in its zone. | Room plan with the 3 zones and walkways measured. Weekly "floor dry / cables up / walkway clear" tick in the IB leader check. |
| REQ-NF-14 *(new)* | **Fundraising ethics and legality** | Participation and donation are **voluntary**. There is no pressure on families, and no child is named as a donor or non-donor. Only **non-public collections** are held: a sale among students on school grounds with the headteacher's permission. Nothing on the street, door to door, or outside school without the legally required procedure. Money is handled by adults with a **2-person cash count**. Bake-sale food is labelled for allergens and follows school food rules. **The crowdfunding account belongs to an adult.** | Permission letter. Cash-count sheets. Allergen labels. Spending report. 0 complaints. |
| REQ-NF-15 *(new)* | **Lamp heat** | LED strips are only mounted in aluminium profiles. **Profile temperature ≤ 45 °C** after 2 h on (thermometer or IR check at commissioning, then monthly). Lamps ≥ 40 cm above the leaves. Nothing flammable touches a strip. PETG lamp frames are not in direct contact with the strip. If a profile exceeds 45 °C, the lamp is switched off until it is fixed. | Heat-check log (commissioning + monthly, 3 lamps) |
| REQ-NF-16 *(new)* | **3D printing and finishing safety** | Printing follows school (or home) printer rules, with an adult responsible. Supports are removed and parts deburred under adult supervision. **Wet sanding** keeps dust down. **Spraying (primer, colour, clear coat) only outdoors or in a ventilated room, with a mask and gloves and an adult present.** Aerosols are stored away from heat. Sealant is used with gloves. | Finishing log with the adult named for each spray session. 0 incidents. |

---

## 6. Business Rules (project rules)

- **BR-01:** Leaves, stems, flowers, berries and green tubers are never eaten, tasted or taken home as food.
- **BR-02:** If a setup's temperature is above 25 °C at 2 consecutive checks, move the lights up, ventilate or shade, and log it. Below 12 °C, tell the teacher.
- **BR-03 *(revised)*:** If the robot is not "working" (REQ-F-16) by **26 Feb 2027**, the fallback is **algorithm-manual**: an IB group member waters R by the robot's exact rule (read the sensor value, and if it is below the threshold give the stage volume, at most once every 24 h) on every school day, logging it as "algorithm-manual" in R's logbook. Weekend and holiday cover is then lost and is reported as a limitation. The robot may be switched back in after it passes a new 7-day test. *(The former static-manifold fallback is now the main design.)*
- **BR-04:** If the robot fails after planting, water R by algorithm-manual **the same school day** and record the downtime.
- **BR-05:** A child without image consent is not photographed but takes full part.
- **BR-06:** If the pooled pre-quiz mean is > 6.15/8, the quiz target becomes post-quiz mean ≥ 7.0/8.
- **BR-07 *(revised)*:** A cancelled workshop is rescheduled within 10 school days. **W1 must still happen by 19 Mar 2027.** If that is impossible for a class, the IB group plants that class's 3 pots by 19 Mar, with one pair per group present during a care-visit slot. The W1 theory is then delivered as two short blocks (≤ 45 min each) in normal lessons, and this is logged. If **W2** cannot be rescheduled by 18 Jun, the groups harvest during care-visit slots, and the results and presentations are given in a single lesson by 25 Jun.
- ~~**BR-16**~~ *(removed in v1.2)*: the interim "S1 merged into S2" 2-session fallback is superseded, because the 2-workshop plan *is* that merge. Cancellation is covered by BR-07.
- **BR-13 *(revised)*:** At W1 (Part 2, "plant your pot" station), **each group picks its best tuber from its own 3**, and the IB group picks R's tuber from its 3, **using the same rule**: (1) firm, no rot or mould; (2) 40–60 g; (3) 2–5 strong, short (5–25 mm) dark sprouts; (4) if still tied, draw lots. **Mass matching:** if the 7 chosen tubers spread by more than 15 g, the group whose tuber is furthest from the median may swap to its next-best tuber if that passes (1)–(3). The rule is explained in W1 Part 1.
- **BR-14 *(revised v1.3, funding shortfall)*:** If secured funding is less than the planned spend on 15 Jan 2027 (gate GF), apply the **savings in `cost-sheet.md` §5** in this order until the plan fits: (1) **borrow or reuse every "lean" item** (micro:bit, buckets, saucers, jugs, frames, charger, printing at school; about 350–790 PLN); (2) **donated compost, perlite and seed potatoes** (about 65–110); (3) **string + printed clips instead of ratchet hangers, school furniture instead of frames** (about 105–275); (4) **one PETG spool** (about 50–100); (5) **primer and colour only, sealant only near water** (about 25–30); (6) **one light controller for both builds**, only if the builds stand next to each other, switching both lamps with two MOSFETs (about 45–85); (7) **2 rows of strip per build instead of 3** (2 m per build, about 0.7 m for R; about 100–180 + about 45–55 electricity). Step 7 is allowed **only if all three setups shrink by the same proportion**, so the light per pot stays equal (REQ-F-13 d). Then make a second ask (`funding-propositions.md`). *(The v1.2 step "one LED bar + window wall" is removed. It conflicts with the ≥ 1 m from windows rule.)* EkoCzynni (up to 10,000 zł) closed on 23 Oct 2026. It is noted in the handover pack for next year.
- **BR-17 *(new, light-controller failure)*:** At the daily check (on arrival), each lamp should be ON. Weekly, the clock times are compared with a phone (±5 min). If a controller or RTC fails (lamp off when it should be on, or time drift over 5 min), then: (1) **the same day**, the IB leader **switches that lamp manually** at fixed, logged times (ON at the first daily check, OFF at a fixed time agreed with the teacher). **The same fixed times are used every day** until the repair, and the hours lost are logged. (2) **Repair within 2 school days**: reset the clock, or swap in a spare DS3231, MOSFET or Pico. (3) If the repair takes longer, use a CE plug-in mechanical timer on that lamp's power supply as a temporary switch, but only if the teacher approves (OQ-20). Every affected day is a recorded limitation. The same rule applies to the robot's lamp clock.
- **BR-15 *(new)*:** No child under 18 holds, counts alone, or transports money. Crowdfunding and any account are owned by an adult. Every request letter is checked by the supervising teacher before it is sent.

---

## 7. Constraints

| ID | Constraint |
|----|-----------|
| CON-01 | **Indoor conditions:** short daylight in winter means LED lights are needed. Heating, radiators and sunny windows can push temperature above 25 °C. 15–20 °C is ideal. |
| CON-02 | **School calendar 2026/27 (Mazowieckie, confirmed):** Christmas break 23–31 Dec 2026; **winter break 1–14 Feb 2027**; spring (Easter) break 25–30 Mar 2027; 1 and 3 May; Corpus Christi Thu 27 May 2027 (often a long weekend to 30 May); last school day 25 Jun 2027. Source: MEN school-year calendar 2026/27. |
| CON-03 | **Crop biology:** very early varieties need about 10–12 weeks (indoors, allow about 14) from planting to an early harvest. Chitting takes 4–6 weeks. Plants grow to about 80–100 cm including the pot, with a 40–50 cm leaf spread. The main causes of failure are too little light, overwatering, and drying out during tuber formation. |
| CON-04 *(revised v1.3)* | **Budget:** ≤ 800 PLN, pending approval (§8). Electricity is outside the cap. |
| CON-05 *(revised v1.3)* | **Space:** a classroom of about 15 m² with **3 zones** (2 builds of about 1 m × 35 cm + lamp frame; 1 robot station of about 40 × 40 cm + tank), each ≥ 1 m from radiators and windows, with ≥ 80 cm walkways. **Sockets for 4 CE plug-in supplies** (via a mounted CE power strip if needed). Water from a tap nearby (about 150–175 L over the season). |
| CON-06 *(revised)* | **Time:** 4 two-hour sessions (double lessons) for the IB group, 2 per class teacher. There are no sessions in Dec–Feb or Apr–May. Care visits of 5–10 min, 2–3 per school week per pot. Class B (or whichever class is not in the room) needs access to the room for its visits (OQ-13). |
| CON-07 | **IB:** student-initiated, IPARD stages, SA learning outcomes. |
| CON-08 | **Law and policy:** GDPR / RODO, the school image policy, health and safety rules for electrical equipment. |
| CON-10 *(new)* | **3D printing:** needs access to a school or home 3D printer that can print PETG, plus about 1–1.5 kg of filament. A paid print service would add a lot of cost (DEP-16). |
| CON-09 *(new)* | **Fundraising rules:** public collections need a legal procedure, so the project uses only non-public options (a sale among students on school grounds with the headteacher's permission), donations, crowdfunding run by an adult, and programmes. School rules on food sales apply. *(The teacher or headteacher confirms the current rules; A-13.)* |

---

## 8. Budget and Funding *(rewritten in v1.3)*

### 8.1 Budget (source of truth: `cost-sheet.md`)

**The itemised specification and prices are in `cost-sheet.md`** (November 2026 estimates; the students check every price before ordering). This table summarises it:

| Section (cost-sheet §2) | Full price (PLN) | Lean price (PLN) |
|---|---|---|
| A. Growing (7 pots, soil, seed, 6 × 1 L jugs, gloves, printing) | 255–416 | 90–255 |
| B. Lighting (2 × 3 m + 1 m LED strip, 7 aluminium profiles, 3 power supplies, hangers, frames) | 410–805 | 305–529 |
| C. Light controllers × 2 (Pico, DS3231, MOSFET, buck, fuse, connectors) | 96–196 | 96–150 |
| D. Watering robot (micro:bit V2, breakout, sensor, pump, MOSFETs, DS3231, PSU, PETG, finishing materials) | 359–694 | 280–388 |
| **Total** | **1,120–2,111** | **771–1,322** |
| **Lean + savings (cost-sheet §5)** | | **about 500–800** |

- **Budget cap: 800 PLN** (REQ-NF-07), raised from 450 PLN and **pending the supervising teacher's approval (OQ-02)**. If the cap is not approved, BR-14 applies until the plan fits the approved amount.
- **Electricity (cost-sheet §4):** about 98 W total, about 1.4 kWh/day, **about 137 kWh** over about 100 days, **about 140–165 PLN** at 1.0–1.2 PLN/kWh. **It is outside the cap, and the school is assumed to pay** (OQ-18). Recalculate once the strip's real W/m is known.
- **Biggest costs:** lighting (B) and the printed robot (D). The savings in BR-14 follow cost-sheet §5.
- **Assumption:** a school or home 3D printer is available (DEP-16, OQ-19). A paid service needs a quote first.

### 8.2 Funding plan (detail in `funding-propositions.md`)

> The detailed propositions, the school rules to check, the recommended timeline and the money log are in **`funding-propositions.md`**. That document **is** the funding-plan deliverable of REQ-F-36 once the supervising teacher approves it. **Fundraising target: about 800 PLN in money**, plus as many items donated or lent as possible (every donated item lowers the target). **Two compliance points to clear with the headteacher before any sale:** whether selling to parents or staff counts as a public collection, and whether the new school food regulation (in force from 1 Sep 2026) applies to a one-off bake sale. To be safe, the bake sale uses no-added-sugar recipes.

| # | Source (proposition in `funding-propositions.md`) | Ask / timing | Expected | Owner |
|---|---|---|---|---|
| 1 | **Parents' council** (P2) | Letter by 4 Dec 2026, decision by 15 Jan | 100–450 PLN | Data & funding lead + supervising teacher |
| 2 | **Loans:** micro:bit V2 from IT, buckets, jugs, frames or shelving, phone charger, school 3D printer | Ask by 4 Dec, confirmed by 8 Jan | saves about 350–790 PLN (lean column) | Robot lead / growing & care lead |
| 3 | **In-kind from local businesses** (P5): garden centre / seed supplier (compost, perlite, seed potatoes, pots) | Letters by 4–11 Dec | about 70–185 PLN in kind | Growing & care lead |
| 4 | **Bottle and can deposit drive** (P3) in both classes | 7 Dec – 15 Jan | about 150 PLN | 1 member + an adult for returns |
| 5 | **No-added-sugar bake sale + swap table** (P1 + P7) | Mid-Dec, after written permission | about 200–450 PLN | Whole group |
| 6 | **Grow-kit pre-orders** (P4) | 4–15 Jan, kits handed out at W1 | about 180 PLN profit | 1 member |
| 7 | **Crowdfunding on zrzutka.pl** (P6), backup | 7 Dec – 15 Jan, adult-owned | about 100–250 PLN | Supervising teacher |
| 8 | **School participatory budget** (P8), if a round is open | Per the round | — (often next year) | Data & funding lead |
| 9 | **Bonus: "Być jak Ignacy"** (P9) | Join any time; evaluation until 7 May 2027 | **Not counted for GF** | Supervising teacher |
| — | *EkoCzynni* (up to 10,000 zł) | Closed 23 Oct 2026 | Note for next year | — |

The money log (funding-propositions.md Appendix A) and the donor/lender list (Appendix B) are the funding tracker for REQ-F-37 and REQ-F-39.

---

## 9. Dependencies

| ID | Depends on | Needed by | What "delivered" means | If it fails |
|----|-----------|-----------|-----------|-------------|
| DEP-01 | Supervising teacher approves the plan, budget and funding plan | 4 Dec 2026 | Signed approval | Planning continues; W1 is not until March |
| DEP-02 *(revised)* | **Both** class teachers give **3 double-lesson (2 h) slots each**, plus room access for care visits | 4 Dec 2026 | Shared calendar with 4 two-hour slots | BR-07 (rescheduling, planting by 19 Mar) |
| DEP-03 *(revised v1.3)* | School approves **3 zones** (2 builds + robot station), ≥ 1 m from radiators and windows, and **sockets for 4 CE plug-in supplies** | 29 Jan 2027 (before the 1–14 Feb winter break) | Room plan signed off against REQ-NF-13 | Another room. Builds placed side by side (allows BR-14 step 6). |
| DEP-04 *(revised)* | **Funding secured ≥ planned spend** | 15 Jan 2027 (GF) | Funding tracker plus written confirmations | BR-14 scale-down, then a second ask |
| DEP-05 *(revised v1.3)* | Certified seed potatoes on sale | 22 Jan 2027 | About 2 kg (≥ 21 tubers of 40–60 g) bought and stored cool and dark | Order online. If late, an IB member chits at home during the break, starting by 5 Feb at the latest (≥ 4 weeks before 12 Mar). |
| DEP-06 *(revised v1.3)* | **Electronics and lighting parts** delivered: LED strip (same product × 2 rolls), 7 profiles, 4 power supplies, 3 DS3231, 2 Picos, 4 MOSFET modules, 2 buck converters, fuses, breakout, sensor, pump, tubing | Order by 8 Jan 2027, from confirmed funds. Delivered by 22 Jan. | All items on the cost-sheet list received | Second supplier. Order the strip early (both rolls from the same batch). |
| DEP-07 | Parental consent forms (both classes) | Before W1 | Consent list | Hands and plants only in photos |
| DEP-08 | Specialist available | 30 Apr 2027 | Date confirmed | Drop the stretch goal |
| DEP-09 | Stable room temperature | Mar–Jun 2027 | 15–20 °C at every setup | BR-02 |
| DEP-10 | Water access | Mar–Jun 2027 | Tap nearby | 5 L bottles carried in |
| DEP-11 *(revised)* | **Both classes split into 3 groups each, with pairs**, agreed with the class teachers | 26 Feb 2027 (before W1) | Group and pair list, with pot assignment | Groups formed at the start of W1 with the teacher |
| DEP-12 *(revised v1.3)* | **3 lamps + 2 light controllers** built, inspected and tested (7-day schedule log, power-cut test) | 26 Feb 2027 | REQ-F-41 acceptance met | Manual switching under BR-17 until fixed. Delay planting to 12 Mar at the latest. |
| DEP-13 *(new)* | **Headteacher's written permission** for the school sale | Before advertising the sale (≤ 11 Dec 2026) | Signed or emailed permission | No sale. Rely on sources 1, 3 and 4. |
| DEP-14 *(new)* | **Parents' council decision** | 15 Jan 2027 | Minutes or a letter with the amount | Crowdfunding top-up. BR-14. |
| DEP-15 *(revised)* | **micro:bit V2 loan from IT** | 8 Jan 2027 | micro:bit V2 handed over, loan noted | Buy one (64–90 PLN, cost-sheet), funded under BR-14 |
| DEP-16 *(new)* | **3D printer access** (school or a member's home) that can print PETG, plus a responsible adult | Confirmed by 8 Jan 2027. Printing 11–29 Jan (before the winter break). | Named printer, owner's OK, a test print done | Print at home over the break, or get a print-service quote (cost to be approved). Last resort: a simpler body from a food box and a reused tray, logged as a change. |

---

## 10. Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|----|------|-----------|--------|-----------|-------|
| RSK-01 *(revised)* | Robot not working by 26 Feb | **Low–Medium** (simple fixed design) | Medium | Order parts by 8 Jan. Build and test on a test pot in January. BR-03. | Robot lead |
| RSK-02 | Robot fails during growing (power supply, pump clog, sensor, tube slips, a printed part cracks) | Medium | Medium | Daily check. Spare pump. Tube clipped in place. BR-04. | Robot lead |
| RSK-03 | Too little light (leggy plants, few tubers) | Medium | High | 3 lamps of about 14 W per pot, 14 h/day on clock controllers, 40–60 cm above the leaves, monthly light check at 7 pots | Growing & care lead |
| RSK-04 | Harvest not ready by 11 June | Medium | Medium | Early variety, chitting, March planting, fixed watering stop. Buffer to 18 June. | Growing & care lead |
| RSK-05 *(revised)* | **Pairs forget visits**, or a group stops caring for its pot | High | Medium | Pair rota on the logbook cover. Class teacher reminder. Weekly IB leader check. BR-11 back-up. Visit completion is reported as a finding. | Growing & care lead |
| RSK-06 *(revised v1.3)* | **Light inequality between the separate lamps** (strip batch, height, ageing, a failed segment) and other differences between setups (temperature, draughts). This mixes "class/build" with "lamp". | Medium | Medium | Same strip product (both rolls together), about 14 W per pot, same height rule, monthly lux check at all 7 pots (70% rule, fixed by lamp height), temperature log per setup. Named as a limitation. | Data lead |
| RSK-07 | Pests and disease (aphids, fungus gnats, blight) | Medium | Medium | REQ-F-31. Tube waters soil only. Let topsoil dry. | Growing & care lead |
| RSK-08 *(revised v1.3)* | Electrical or water incident (DIY 12 V / 5 V circuits, wrong polarity, MOSFET overheating, water near a power supply) | Low–Medium | High | REQ-NF-03 (CE supplies only, no mains wiring, fuses, logic-level MOSFETs, diode, common ground, boxes above water). Inspection before use. | Supervising teacher |
| RSK-09 | Child eats plant parts | Low | High | REQ-NF-01 | Supervising teacher |
| RSK-10 *(revised)* | A workshop is cancelled (× 2 classes). With only 2 workshops, the impact is high, especially for W1 (planting). | Medium | High | Slots booked by 4 Dec. BR-07 (W1 by 19 Mar, planting not delayed). | Workshop lead |
| RSK-11 | IB group member unavailable | Medium | Medium | Back-ups. Shared files. | Whole group |
| RSK-12 | Quiz ceiling effect | Low–Medium | Low | Pilot. BR-06. | Data lead |
| RSK-13 *(revised v1.3)* | Budget overrun (cost-sheet totals are estimates; strip and PETG prices vary) | Medium–High | Medium | Check prices before ordering. Approval before each purchase. Lean items first. BR-14. | Data & funding lead |
| RSK-14 | Overwatering (rot, gnats) | Medium | High | Dry test. Stage volumes. Empty trays. Drainage holes. | Growing & care lead |
| RSK-15 | Drying out in May (children's pots) | Medium | High | 2–3 visits per week. BR-10 bridging visit. BR-11 back-up. | Growing & care lead |
| RSK-16 | Overheating > 25 °C | Medium | High | ≥ 1 m from radiators. BR-02. Shade in June. | Growing & care lead |
| RSK-17 *(revised v1.3)* | **Space and trip hazards**: 3 zones with lamp frames in a 15 m² room, spills, overhanging leaves, cables, 6 groups visiting | Medium | Medium | REQ-NF-13 (walkway ≥ 80 cm, mat, no floor cables). REQ-NF-04 (1 group per build at a time, stable frames). Weekly tick. | Supervising teacher |
| ~~RSK-18~~ *(removed)* | ~~Robot arm snags leaves~~: there is no arm in v1.2 | — | — | — | — |
| RSK-19 *(revised)* | **Competition becomes unkind**, or a group with a poor harvest is upset | Medium | Low–Medium | Awards for every group (F-35). Focus on learning. Harvest results framed as "what we learned". | Workshop lead |
| RSK-20 *(revised v1.3)* | **Funding shortfall** at GF (15 Jan), with a target now about 800 PLN | **Medium–High** | High | Ask early (Dec). Several sources (`funding-propositions.md`). Loans and in-kind first. BR-14 savings (steps 1–7). Second ask. | Data & funding lead |
| RSK-21 *(new)* | **Finding 4 double-lesson (2 h) slots** across 2 class timetables, plus IB group workload | Medium | Medium | Book the slots early. One plan per session reused for both classes. All 4 IB members at every session (one per station). BR-07. | Workshop lead |
| RSK-24 *(new)* | **2-hour sessions are too long** for 11–13 year olds, so attention drops | Medium | Medium | Theory blocks of ≤ 15 min, rotating stations of ≤ 30 min, a 10-min movement break, hands-on activities at every station (NF-05) | Workshop lead |
| RSK-22 *(new)* | **n = 1 robot over-interpreted** ("robots are better or worse") | High | Low | Analysis shows R against the range of the 6 children's pots and states "demonstration, not proof" (F-22). W2 discussion. | Data lead |
| RSK-25 *(new)* | **Lamp / LED heat**: hot strips or profiles, warmer air around the leaves (above 25 °C means fewer tubers), PETG frame softening | Low–Medium | Medium | Aluminium profiles only. 40–60 cm height. Heat check ≤ 45 °C (REQ-NF-15). BR-02 temperature rule. Frame not touching the strip. | Growing & care lead |
| RSK-26 *(new)* | **3D-printer access or print failure** (no printer, failed prints, delays around the winter break) | Medium | High | Confirm the printer by 8 Jan (DEP-16). Print in January. Spare filament for misprints. Fallbacks in DEP-16. | Robot lead |
| RSK-27 *(new)* | **Controller / RTC failure** (Pico crash, flat CR2032, MOSFET fault), so a lamp is not on 14 h | Medium | Medium | DS3231 with battery. Power-cut test. Daily lamp check, weekly time check. Spare DS3231 and MOSFET. **BR-17** (manual switch at fixed times by the IB leader, repair within 2 school days). | Robot lead |
| RSK-23 *(new)* | **Fundraising issue**: an unauthorised collection, pressure on families, children handling money, or a food-safety problem at the bake sale | Low | High | REQ-F-38, NF-14, BR-15. Headteacher permission. Adults handle money. Allergen labels. | Supervising teacher |

---

## 11. Assumptions and Open Questions

### Assumptions
- **A-01:** The IB student group has 4 members (MYP 4/5), each spending about 2–2.5 h per week.
- **A-02 *(revised)*:** Class A and Class B have about 15–24 children each (about 30–48 in total), so each class makes 3 groups of 5–8.
- **A-03:** Polish state school calendar. The last school day is 25 June 2027.
- **A-04 *(revised v1.3)*:** All 7 pots are in **one** classroom of about 15 m², with room for **3 zones** (2 builds of about 1 m + 1 robot station) ≥ 1 m from radiators and windows, sockets for 4 plug-in supplies, and a tap nearby. The class that doesn't use this room can visit it for care visits.
- **A-05 *(revised v1.3)*:** The budget cap is **800 PLN** (pending approval). The micro:bit V2 is borrowed from IT. Buckets, saucers, jugs, frames and a phone charger are reused or borrowed. The scale and thermometers are borrowed. The school 3D printer (or a member's home printer) is free to use. Electricity is paid by the school.
- **A-06:** The school has a GDPR / RODO consent form, and the class teachers know each child's consent status.
- **A-07:** English is the language of instruction, with Polish support.
- **A-08:** The caretaker or a teacher can inspect the electrics.
- **A-09 *(revised)*:** All 7 pots use one variety ('Vineta' or 'Impresja').
- **A-10:** Workshop facts are checked against ≥ 2 sources in `research-guide.md`.
- **A-11:** The BR-09 volumes are starting values. Any change applies to **all 7 pots** on the same day.
- ~~**A-12** (table fit)~~: *removed*, because there is no table in v1.2.
- **A-14 *(new)*:** `cost-sheet.md` prices (Nov 2026) are estimates; items without a listed source (profiles, hangers, MOSFET modules, buck converters, breakout, fittings) need checking.
- **A-15 *(new)*:** Students can solder or connect 12 V / 5 V modules safely with supervision. The Pico is programmed in MicroPython, the micro:bit in MakeCode or MicroPython.
- **A-13 *(new)*:** The fundraising facts as given by the teacher are correct, but must be verified before use: zrzutka.pl is free; a sale among students on school grounds needs only the headteacher's permission and is not a public collection; "Być jak Ignacy" (prizes up to 8,000 zł, open entry, evaluation until 7 May 2027); EkoCzynni closed on 23 Oct 2026.

### Resolved
- ~~OQ-01 covered spot~~: resolved in v1.1 (indoors).
- ~~OQ-06 holiday watering~~: resolved in v1.1 (REQ-F-34 for R, BR-10 for the children's pots).
- ~~OQ-07 table fit~~: **closed in v1.2**. The row along a wall replaces the table.
- ~~OQ-02 budget amount (cap 450)~~: superseded in v1.3. **Reopened** as OQ-02 in the open list below.

### Open questions (for the supervising teacher)
- **OQ-02 *(reopened in v1.3)*:** Will the supervising teacher **approve an 800 PLN cap**? If not, which `cost-sheet.md` §5 savings (BR-14 steps) should be applied?
- **OQ-02b:** Can you verify the `cost-sheet.md` prices (especially the LED strip W/m and price)? Is the micro:bit V2 loan from IT confirmed?
- **OQ-03:** Who is the specialist?
- **OQ-04:** May the harvest go home?
- **OQ-05:** Is the SA deadline earlier than 25 June?
- **OQ-08:** ~~Winter-holiday dates~~ **Closed:** Mazowieckie winter break is 1–14 Feb 2027 (MEN calendar). Chitting moved to 25–29 Jan; GF (15 Jan) unaffected; G1 (26 Feb) leaves two school weeks after the break.
- **OQ-09 *(revised)*:** May the **CE plug-in 12 V supplies** for the lamps and controllers stay plugged in unattended overnight and at weekends (the lamps run 06:00–20:00, including weekends)?
- **OQ-10:** Is the school open on Fri 28 May 2027 (the day after Corpus Christi, often a day off) for a bridging visit? If not, the bridging visit moves to Wed 26 May and pots are watered well before the long weekend.
- **OQ-12 *(new)*:** **Exactly how many children are in Class A and in Class B?** This sets the group sizes, the number of pairs and the attendance base.
- **OQ-13 *(new)*:** **Can the two classes come to the pots in turns?** In which room are the pots, and how does the other class get access for its 2–3 weekly care visits and for W1 and W2?
- **OQ-14 *(revised v1.3)*:** **Where do the 3 zones go, and which sockets?** We need room for 2 builds of about 1 m + lamp frames, and the robot station of about 40 × 40 cm + tank, each ≥ 1 m from radiators and windows, plus sockets for 4 plug-in supplies (or a mounted CE power strip). Are shelving or battens available for the lamp frames?
- **OQ-15 *(new)*:** Who holds the money: the parents' council account or the school? Who owns the zrzutka.pl page?
- **OQ-18 *(new)*:** Will the **school pay the electricity** (about 137 kWh, about 140–165 PLN)? What is the school's real price per kWh?
- **OQ-19 *(new)*:** **Which 3D printer** (school or a member's home)? Can it print PETG? Who is the responsible adult? Is spraying allowed on school grounds (outdoors or a ventilated room)?
- **OQ-20 *(new)*:** If a light controller can't be repaired within 2 school days, may a CE plug-in mechanical timer be used as a temporary switch on a 12 V supply (BR-17 step 3)? Which fixed manual ON/OFF times are acceptable?
- **OQ-17 *(new)*:** Is there a large room (for example the hall or library) for **joint A+B sessions**? That would reduce 4 sessions to 2.
- **OQ-16 *(new)*:** Does the school want to join "Być jak Ignacy" (the teacher registers)? Is a participatory-budget round open in 2026/27?

---

## 12. Validation Status (6 quality checks, re-run for v1.3)

| Check | Result | Issues found in this revision → how they were resolved |
|-------|--------|-----------------------------|
| **Completeness** | PASS | New parts now have requirements: two builds + robot station (F-09), a lamp per setup (F-13), **2 light controllers (F-41)**, robot lamp switching and power (F-15, F-16 g/h), **printed body + finishing (F-42, NF-16)**, lamp heat (NF-15), measuring jugs (F-11), controller-failure path (BR-17), printer dependency (DEP-16), electricity (§8.1, OQ-18). Every AP action is still covered, including "acquire the materials" (F-36…40, now pointing to `funding-propositions.md`). |
| **Consistency** | PASS | Terms removed outside the change logs: "row along a wall", "R in the middle", "2.1 m", "2 LED bars + timer", "450 PLN cap". New unified terms: Build A/B, robot station, lamp, light controller (§3.3). The cost-sheet figures (1,120–2,111 / 771–1,322 / about 500–800 PLN, 137 kWh, about 14 W per pot, 06:00–20:00) match across §8, NF-07, BR-14 and `goals.md` O-11. The coordinator's calendar edits are kept (winter break 1–14 Feb, chitting 25–29 Jan). The printing deadline (29 Jan) and finishing deadline (18 Feb) fit around the break, and the bench test (start ≤ 19 Feb, pass ≤ 26 Feb) fits after it. |
| **Clarity** | PASS | Quantified: 2 × 1 m builds + 40 × 40 cm station, ≥ 1 m from radiators and windows, 3 × 1 m / about 1 m strip, about 14 W per pot, 40–60 cm, 06:00–20:00 (±5 min), clocks ±1 min, profile ≤ 45 °C, 12 V / 5 V only, fuse on every 12 V line, 30-min water test, 1 L jugs, 800 PLN cap, about 137 kWh. |
| **Conflicts** | PASS (resolved) | (1) **14 h/day vs the 12–14 h rule:** 14 h is the upper bound, so it is allowed, and the Plantenga rationale is kept. (2) **Separate lamps vs fair light:** equal W per pot, same product and height, and the 70% lux rule fixed by lamp height (F-13 d, F-20). The remaining confounding of class, build and lamp is named as a limitation (F-22, RSK-06). (3) **v1.2 scale-down "one LED bar + window wall" vs the ≥ 1 m from windows rule:** that step is removed, and BR-14 now follows cost-sheet §5. (4) **BR-14 step 6 "one controller for both builds" vs the decision for 2 controllers:** allowed only as a funding scale-down and only if the builds are side by side. (5) **BR-14 step 7 (less strip) vs equal light:** all three setups shrink proportionally. (6) **Manual lamp switching (BR-17) vs a 14 h schedule outside school hours:** fixed daily times plus logged lost hours, a repair within 2 days, and an optional CE timer (OQ-20). (7) **Mains devices vs the no-mains rule:** only CE plug-in supplies, and no student mains wiring (NF-03). (8) **Budget 800 vs approved 450:** pending approval (OQ-02), and BR-14 applies if it is refused. (9) **Printing vs the winter break:** printing is scheduled before 29 Jan, with a home-printer fallback (DEP-16). |
| **Dependencies** | PASS | DEP-03, 06, 12, 15 revised. **DEP-16 (3D printer)** added. Each has a deadline, a definition of "delivered" and a fallback. |
| **Testability** | PASS | New or revised items have observable criteria: schedule logs (±5 min), power-cut test, clock checks, heat log (≤ 45 °C), print and finishing logs, 30-min water test, wiring and fuse photos, room plan, lux sheet (7 pots). |
