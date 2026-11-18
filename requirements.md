# Requirements: Potato-Growing Service as Action Project

**Project title (from the Action Proposal):** Educating children about food security and sustainable farming through a semester-long potato-growing project.
**Type:** IB MYP Service as Action (SA). The project is student-planned and teacher-supervised.
**Workshops:** **two 2-hour workshops** per class: **W1 "Theory and planting day"** (Mar) and **W2 "Harvest and results"** (Jun). That is 4 sessions in total.
**Location / setup:** **indoors**, in a classroom of about 15 m² at a school in Poland (Europe/Warsaw). There are **7 pots in one row along a wall** (about 2.1 m × 35 cm), under two LED grow light bars.
**Community:** **two MYP 1–2 classes** (Class A and Class B), split into **6 groups**. Each group owns one pot.
**Period:** December 2026 – June 2027 (7 months).
**Version:** 1.2, 18 Nov 2026. This version was revised after the teacher's second set of decisions (see the Change Log).
**Related documents:** `action-architecture.md` (how the project is organised), `goals.md` (aims, SMART objectives, IB mapping), `workshop-plan.md` (session plans), `research-guide.md` (research topics and sources).

> **How to read this document.** Every requirement has an ID (e.g. `REQ-F-09`) and an **acceptance criterion**, which is the check that proves it was met. "Must" = required for success. "Should" = strongly wanted. "Could" = stretch or optional. IDs marked *(removed)* are kept so that numbering stays stable. IDs marked *(revised)* changed in meaning in this version.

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

The project's response is a series of workshops from December to June for **two MYP 1–2 classes**. **Each group of 5–8 children owns one potato pot** for the whole season. They choose, plant, water, earth up and harvest it themselves (the IB group chits the tubers beforehand). The IB student group builds a **simple watering robot** that cares for a seventh pot in the middle of the row. Children compare their care with the robot's, and the groups and classes compete in a friendly way. This is the *Scientific and Technical Innovation* element. As the AP asks, the group also **finds a way to get the materials**, through a funding plan with the parents' council, donations and a school sale.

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
| ACT-07 | **Headteacher / MYP coordinator / caretaker / IT department** | Approve the space, wall and sockets, online publication and **written permission for any school sale**. The IT department **lends the micro:bit**. | Reputation, safety, legality |
| ACT-08 | **Next year's SA group** | Receive the handover pack | Continuity |
| ACT-09 *(new)* | **Parents' council (Rada Rodziców)** | Decides on a funding request. May hold the funds or the crowdfunding money. | Supports school projects |
| ACT-10 *(new)* | **Donors and sponsors**: local garden centre or seed supplier, crowdfunding donors, programme funders (e.g. Fundacja ORLEN) | Give money or materials in exchange for thanks on the poster | Community goodwill, visibility |

---

## 3. Scope

### 3.1 In Scope
1. **Two 2-hour workshops** per class: **W1 "Theory and planting day"** (1–12 Mar 2027: about 50 min theory, a break, then about 60 min of planting in 3 rotating stations) and **W2 "Harvest and results"** (1–11 Jun 2027: rotating stations, results, presentations). Each runs once for Class A and once for Class B (or jointly in a large room), giving **4 sessions**. Detail is in `workshop-plan.md`. **December–February is IB-group-only time** (research, funding, chitting, robot).
2. An **indoor growing system**: **7 identical 10 L pots** in one row along a classroom wall (A1 A2 A3 R B1 B2 B3; about 2.1 m × 35 cm including trays). The pots stand on a low bench/shelf or on a mat on the floor, with drip trays, and have two LED grow light bars on one timer.
3. **Chitting by the IB group** in early February: 21 labelled tubers (3 per group, A1–A3 / B1–B3, + 3 for R), with a weekly sprout log in each pot logbook. These are shown at W1 ("inside a potato"). **At W1, each group picks its best tuber** (BR-13). Spare chitted tubers may go home (optional).
4. A **fixed, low-voltage watering robot** (borrowed micro:bit, moisture sensor, 5 V pump, switch module, fixed tubing, 5 L bottle reservoir) that waters **pot R**, including weekends and holidays.
5. **Group care**: each group owns its pot all season. **Pairs take turns** on 2–3 care visits per week and record everything in the **pot logbook**. An IB student leader does a **weekly check**.
6. A **comparison and friendly competition**: R vs the 6 children's pots (mean and range), Class A vs Class B, and group vs group. Measures are height, water given, harvest mass, tuber count and water productivity.
7. A **funding plan and budget** (cap 450 PLN), including permission, donation thanks and transparent records.
8. Assessment (8-question pre/post quiz, survey, feedback), an optional specialist interview, the harvest event, the final SA presentation, a process journal, reflections and a handover pack.

### 3.2 Out of Scope
- Outdoor growing at school. Weather or frost management at school.
- Cooking or eating the harvest at school. Taking the harvest home only with school approval (OQ-04).
- A servo arm or any moving robot parts (removed in v1.2). A robot that waters more than pot R. Wi-Fi or internet. Robot parts on mains voltage.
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
| **Pot R** | The single pot watered only by the robot, placed in the middle of the row |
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
| REQ-F-01 *(revised v1.2)* | Must | The IB group delivers **exactly 2 workshops of 120 min each** (including a break). **W1 "Theory and planting day", 1–12 Mar 2027**: Part 1 is about 50 min of theory, then a break, then Part 2 is about 60 min of planting in **3 rotating stations**. **W2 "Harvest and results", 1–11 Jun 2027** (buffer to 18 Jun), uses **3 rotating stations** plus a whole-class results part. Each workshop runs **once per class**, giving **4 two-hour sessions**. A joint A+B run is allowed only in a large room (OQ-17). At the pot row, groups come **in turns** (REQ-NF-04). *(W3–W6 are removed.)* Detail is in `workshop-plan.md`. | Attendance registers for 4 dated sessions (or 2 if joint). Each lasted 110–130 min. |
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
| REQ-F-09 *(revised)* | Must | **Exactly 7 pots of 10 L** (about 25 cm diameter × 25 cm), **all of the same type**, with drainage holes. Each pot has a drip tray. They stand in **one row along a classroom wall, in the order A1 A2 A3 R B1 B2 B3**, with **about 30 cm between pot centres**. The row is about **2.1 m long × about 35 cm deep** including trays, on a **low bench/shelf or on a plastic mat on the floor**. *Preferred pot:* clear plastic wrapped in removable black paper (peek windows). *Allowed:* reused food-grade buckets, but only if **all 7 are the same type**. If the buckets are opaque, peek counts (REQ-F-21) and BR-12 are dropped. **Soil:** one batch from 2 × 50 L universal potting compost, plus perlite (about 20%) and slow-release fertiliser per the label. About 70 L is needed. Each pot is filled to about 12–15 cm, then **1 chitted tuber** is planted about 10 cm deep. Planting is in **W1 Part 2, 1–12 Mar 2027**. Each group plants its own pot, and **the IB group plants and calibrates R the same day**. | Planting record: pot ID, group, tuber code, mass (g), date. 7 pots planted 1–12 Mar 2027 in the specified order. Photo of the row. |
| REQ-F-10 *(revised)* | Must | **Certified seed potatoes** of **one** early or very early variety (**'Vineta' or 'Impresja'**, both in the COBORU variety list; one variety only, so variety is not an extra variable). Buy **about 3 kg** (≥ 30 tubers of 40–60 g: 21 for chitting + spares) **by 29 Jan 2027**. Supermarket potatoes are allowed **only** in the sprouting experiment. | Receipt or label with variety and certification, dated ≤ 29 Jan 2027. ≥ 21 tubers of 40–60 g. |
| REQ-F-11 *(revised)* | Must | **Each group waters only its own pot.** **Pairs take turns** on **2–3 care visits per school week** of **5–10 min**. On each visit, the pair reads the logbook, does the dry test, and **if dry** gives the **stage volume** (BR-09) to the soil, never the leaves. They empty the tray after about 30 min (or an adult does) and **write the visit in the pot logbook** (date, pair, dry yes/no, ml, notes). | Per pot: logbook covers ≥ 80% of planned visits from planting until watering stops. Each entry has a date, the pair and ml (0 if not dry). |
| REQ-F-12 *(revised)* | Must | **Earthing up** 2–3 times (April–May), each time when the stems are about **15 cm** above the soil, until the pot is full to about 2 cm below the rim. It is done **during the pair's care visit, supervised by an IB leader** (no separate May workshop). Each group earths up its own pot. The IB group earths up R on the **same day** as the children's pots. | Each logbook shows ≥ 2 earthing-up entries |
| REQ-F-13 *(revised)* | Must | **Indoor environment.** (a) **Two LED grow light bars** (full-spectrum white, about **100–120 cm each**) mounted end to end above the 2.1 m row, at **40–60 cm above the plant tops**, and raised as the plants grow (up to about 80–100 cm including the pot). (b) **One plug-in timer** runs both bars at **12–14 h/day**. Not longer, because in LED studies long days delayed tuber formation in some potato types (see research-guide.md, Topic 2). (c) The row is **≥ 1 m from radiators** and kept at **15–20 °C**. A min/max thermometer at the row is read at every IB leader check and logged. (d) **Light check at each pot** at planting and monthly, with a phone lux reading at soil level. The **weakest pot must be ≥ 70% of the strongest.** If not, the bars are adjusted, or reflective card is added at the row ends. | Timer photo. Weekly light-height entries. Temperature log. Monthly light-check sheet with 7 readings within the 70% rule. |
| REQ-F-14 *(revised)* | Must | **Harvest** in **W2, 1–11 June 2027** (buffer to 18 June), with each group harvesting its own pot in turns. Watering stops **10–14 days before** harvest (BR-09). **Per pot**: total tuber mass (g, scale ≤ 5 g resolution), tuber count, and green or damaged count. Green tubers are discarded (REQ-NF-01). Expected yield is about **0.3–0.5 kg per pot** (about 2–3.5 kg total). | Harvest table complete for 7 of 7 pots, including any 0 g pot. Date between 1 and 18 June 2027. |
| REQ-F-31 | Must | **Plant-health care**: an aphid check (undersides of leaves) on ≥ 1 visit per week per pot. Let the topsoil dry 2–3 cm between waterings (to avoid fungus gnats). No standing water in trays for more than 30 min. Sticky traps allowed. No chemical pesticides. Problems are written in the logbook. | Weekly "pest check" entry in each logbook. Every pest finding has a logged action. |
| REQ-F-32 *(revised: was monthly team rotation)* | Must | **Pot ownership and pair turns.** Each class is split into **3 groups of 5–8** (6 groups in total), agreed with the class teacher. Every child is in exactly one group, and **every child is in a pair**. Each group **owns one pot** (A1–A3, B1–B3) from W1 (choosing and planting) to W2 (harvest). Group and pot assignment is announced at the start of W1. Inside the group, **pairs take turns** on care visits following a **pair rota** written on the logbook cover. **The pot logbook is the handover tool:** before acting, each pair reads the last entry. An **IB student leader checks all 7 logbooks and pots weekly** (≤ 15 min), signs each logbook, and notes missed visits or problems. | Group and pair list covering 100% of children in both classes. Pair rota in 6 of 6 logbooks. IB leader signature in each logbook for ≥ 90% of weeks from planting to harvest. |
| REQ-F-33 *(revised, now Could)* | Could | **Spare chitted tubers** (the 2 not chosen per group, plus leftover spares) may go home at **W1** with children who want them. Each comes with a **bilingual one-page parent guide**: keep chitting in light and cool; plant in a pot indoors or outdoors **after mid-April**; follow the solanine rules (REQ-NF-01); optionally send a photo by 25 June (consent applies). | Take-home list. Guides handed out, 1 per tuber sent home. |

### 4.3 Watering Robot

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-15 *(revised: servo arm removed)* | Must | **Fixed watering robot for pot R**: a **borrowed micro:bit**, **1 capacitive soil-moisture sensor** in pot R, a **5 V mini submersible pump** in a **5 L bottle reservoir**, a **switch module (MOSFET or relay)** and **silicone tubing fixed above the soil**. The tube outlet is held about 2–3 cm above the soil surface and **≥ 5 cm from the stem**, so it waters the soil and never the leaves. **Control rule:** at least every 60 min, read the sensor. If it reads "dry" and R has not been watered in the last 24 h, pump R's stage volume. **No moving parts** (no servo or arm). The reservoir and electronics stay within pot R's place in the row and the space directly under or behind it. | Wiring diagram, code and photo in the journal. Demo: dry soil triggers pumping, wet soil does not. |
| REQ-F-16 *(revised)* | Must | **"Working" by 26 Feb 2027** = passes a **bench test of ≥ 7 consecutive days** on a test pot: (a) ≥ 3 correct triggers; (b) 0 false triggers; (c) water lands inside the pot in **10 of 10** runs; (d) **0 drops on leaves** (leafy test plant or paper "leaves" 10 cm above the soil); (e) no leaks onto the electronics; (f) power lasts ≥ 7 days, or a swap routine is defined. *(The former arm-positioning test has been removed.)* | Bench-test log signed by the supervising teacher ≤ 26 Feb 2027 |
| REQ-F-17 | Must | **Robot watering record**: the code counts pump runs. A student reads the counter **every school day** and on the first school day after any break. Water = runs × calibrated ml per run. The stage volume setting is updated on the stage-change day (BR-09) and logged. All of this goes in **R's logbook**. | R logbook covers ≥ 90% of school days from planting to watering stop. Calibration (3 runs, mean) recorded. |
| REQ-F-18 | Must | **Accuracy**: each run delivers within **±20%** of the stage volume (jug, 3 runs). **0 ml outside the pot or tray** (paper-towel test). | Test recorded by 26 Feb and repeated at each stage change |
| REQ-F-19 *(revised)* | Should | **Robot explained to the children in W1**. Part 1 covers "the robot and the big question" and the fair test, and children write their **predictions** ("Who will grow bigger potatoes: the robot or us?"). In Part 2, the **robot station at pot R** does the finger test vs the sensor reading on the micro:bit, and an **unplugged "robot rules" activity** (children act out the if–then rule). A rule card is posted at R. Detail is in `workshop-plan.md`. | W1 plan includes both parts. Prediction sheets collected (both classes). Rule card at R. |
| REQ-F-34 | Must | **Holiday and weekend cover for R**: the robot runs continuously, including weekends and breaks (e.g. Easter, about 25–30 Mar 2027). The 5 L reservoir is **filled on the last school day before any break of ≥ 2 days**. It must hold **≥ 1.5 × the expected use** for that break (at peak, about 0.4 L/day, so 5 L covers about 12 days). | "Filled before break" entry in R's logbook for every break of ≥ 2 days. No empty-reservoir event. |

### 4.4 Comparison Experiment and Friendly Competition

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-20 *(revised)* | Must | **Fair set-up**: all 7 chosen tubers are 40–60 g and **matched by mass** (target: heaviest minus lightest ≤ 15 g). All 7 pots use the same pot type, soil batch, planting depth, stage volumes (BR-09) and dry-test logic, and pass the light check (REQ-F-13 d). **R sits in the middle of the row** so its light is comparable. **Intended differences:** R is checked by the robot at least hourly, 7 days a week, by one consistent "carer". Children's pots are checked 2–3 times per school week by rotating pairs. | Selection sheet with 7 masses (spread recorded). Light-check sheet. Row-order photo. |
| REQ-F-21 *(revised)* | Must | **Weekly measurements** (during care visits and the IB leader check, since there are no sessions between W1 and W2) from emergence to harvest for **all 7 pots**: tallest-stem height (cm), water given that week (ml, from logbooks), and row temperature (min/max). Optional: soil moisture. **Monthly from May**, if clear pots are used: tubers visible through the peek window (BR-12). Done by the IB data lead with the pair on duty. **Heights are measured every Monday** (or the first school day of the week) and added to a **wall progress chart** (height per pot, plus water so far), starting the first Monday after emergence. | Data sheet with a reading for every pot every week ("missing" if not taken). Weekly chart photos. |
| REQ-F-22 *(revised)* | Must | **Analysis**: (1) **R vs the children's pots**, comparing R's value with the **mean and range (min–max) of the 6 children's pots** for height, total water (L), harvest mass (g), tuber count and **water productivity (g per L)**. (2) **Class A vs Class B** (means of 3 pots each). (3) **Group vs group** ranking. (4) Each group's **visit completion** (% of planned visits). (5) A conclusion stating that **R is n = 1, a demonstration and not proof**, and naming ≥ 2 further limitations (e.g. pair changes, position along the row). | Analysis sheet, ≥ 2 charts, conclusion with the n = 1 statement and ≥ 2 other limitations |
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
| REQ-F-36 *(new)* | Must | **Funding plan**: by **4 Dec 2026** the group writes a one-page funding plan listing each source (§8.2), the amount or items requested, the owner, the deadline and the status. It follows the **"ask first"** order: parents' council, IT department loan, garden centre or seed supplier donation. Then a school sale, then crowdfunding or a participatory budget as needed. | Funding plan approved by the supervising teacher by 4 Dec 2026 |
| REQ-F-37 *(new)* | Must | **Funding secured**: cash plus in-kind items (valued at the §8.1 estimate) **≥ the 450 PLN cap**, or ≥ the actual planned spend if lower, **by 15 Jan 2027** (gate GF). Prize money that could arrive later (e.g. "Być jak Ignacy") **does not count** toward this gate. | Funding tracker on 15 Jan 2027 showing secured ≥ planned spend, with written confirmations (email, letter or minutes) |
| REQ-F-38 *(new)* | Must | **Permission for any sale**: a bake sale or seedling sale is held **only on school grounds, only among the school community**, and **only with the headteacher's written permission** obtained before any advertising. Money is collected and held by an adult (teacher or parents' council), never by MYP 1–2 children. | Signed or emailed permission dated before the sale. Cash count signed by 2 adults. |
| REQ-F-39 *(new)* | Must | **Thanks and transparency**: every donor or sponsor appears on a **thank-you list**, with consent for their name to be shown, on the results poster and in the final presentation. Each gets a thank-you note or email **within 10 school days** of the donation. A **spending report** (income, spend, balance) is shared with the parents' council and the crowdfunding donors by **25 June 2027**. Any surplus use is agreed with the funder. | Thank-you list. Sent-notes log. Spending report. |
| REQ-F-40 *(new)* | Could | **Extra funding**: (a) an **online crowdfunding page on zrzutka.pl** (free), owned and run by an **adult** (teacher or parents' council), with a clear goal, project description, no children's personal data or photos without consent, and a spending update. (b) A **school or city participatory budget** (Szkolny/Uczniowski Budżet Obywatelski) proposal, if a round is open. (c) Joining the **Fundacja ORLEN "Być jak Ignacy"** programme (cash prizes for schools up to 8,000 zł; joining is possible at any time; evaluation runs until 7 May 2027; the teacher must verify the current rules), with documentation submitted in time for that evaluation. | For each option used: page URL or proposal or registration confirmation, plus status in the funding tracker |

---

## 5. Non-Functional Requirements

| ID | Category | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-NF-01 | **Safety: solanine** | Leaves, stems, flowers, berries and green tubers **must never be eaten**. This is briefed in W1 Part 1 and in W2 in both classes, and at the first care visit of each pair, shown on a poster at the row, written in each logbook and in the parent guide. Nothing from the plants is eaten at school. Bake-sale food is kept completely separate from the plants (REQ-NF-14). | Briefings in plans. Poster photo. 0 incidents. |
| REQ-NF-02 | **Safety: hygiene** | Nitrile gloves offered for soil work. Handwashing with soap after every soil, fertiliser or plant contact (this is step 1 and the last step on the care card). Fertiliser is handled only by the IB group or adults. | Care card. Teacher's check. |
| REQ-NF-03 *(revised)* | **Safety: electrical** | **Robot:** ≤ 6 V DC (micro:bit + 5 V pump) from batteries, a power bank or a CE 5 V USB adapter. Electronics in a closed, splash-proof box **above the reservoir water level**, with drip loops. **Grow lights:** the **two CE-marked LED bars and one CE timer are the only mains (230 V) devices**. They plug into **one wall socket** (RCD-protected if available) located **≥ 1 m from the pots and reservoir, or above them**. No cables or extension leads on the floor along the row. The teacher or caretaker inspects everything before first use and after changes. Children never handle plugs or powered electronics. | Inspection checklist signed before W1 (planting). Photos of the socket and cable routing. 0 incidents. |
| REQ-NF-04 *(revised)* | **Safety: supervision, handling, room capacity** | An adult is present at **100%** of the sessions and of all care visits. During hands-on work, ≥ 1 helper per 6 children. **At the pot row (15 m² room) at most 1 group plus 1 IB helper at a time** during W1 Part 2 and W2. The other groups are at the other stations. Full pots (about 7–8 kg) are **not lifted by children**. A bench or shelf, if used, is rated **≥ 70 kg** (7 pots of about 8 kg + reservoir). Floor-level pots are in a marked zone. | Registers. Rota for groups coming in turns. Bench rating, or a photo of the floor zone. |
| REQ-NF-05 | **Age-appropriateness (11–13)** | Short sentences, pictures, a glossary. In the 2-hour workshops: the **W1 Part 1 theory (about 50 min) is split into blocks of ≤ 15 min**, each with an interactive element (for example handling the chitted tubers, a quiz game, writing predictions). **Each station is ≤ 30 min** with **≥ 2 activity types**. There is **a 10-min break** with movement in the middle. Care card with ≤ 5 picture steps. Quiz checked by an MYP 1–2 teacher. | Teacher sign-off on the quiz, care card, W1 Part 1 timing and 1 station plan |
| REQ-NF-06 *(revised)* | **Time** | **4 two-hour sessions** (2 per class), in **double-lesson slots** agreed with **both** class teachers by 4 Dec 2026 and confirmed ≥ 2 weeks ahead. This keeps the load on the class teachers to 2 slots each. **Care visits of 5–10 min, 2–3 per school week per pot.** With 3–4 pairs per group, each child does about **1 visit every 1–2 weeks**. IB group workload is about 2–2.5 h per member per week on average (4 sessions, chitting, weekly checks, robot, funding; Dec–Feb and Apr–May have no sessions). | Calendar with 4 two-hour slots agreed by 4 Dec 2026. Visit durations checked in March. Hours tally. |
| REQ-NF-07 *(revised)* | **Budget** | Total spending **≤ 450 PLN** (§8.1), approved before each purchase. Every purchase has a receipt. **Reuse and borrow first** (micro:bit, food-grade buckets, trays, scale, thermometer, jug). | Budget sheet and receipts. Total ≤ 450 PLN. |
| REQ-NF-08 | **Consent and data protection (GDPR / RODO)** | Photos only with image consent. Publication needs publication consent. Quiz data is coded. **No children's names or photos on crowdfunding or donor materials without publication consent.** Donor names are shown only with the donor's consent. | Consent list checked. 0 breaches. |
| REQ-NF-09 *(revised)* | **Inclusion** | Every child is in one group and one pair. Groups are mixed by the class teacher (not self-picked), so no child is left out. Rotating roles within the pair (waterer or recorder). Bilingual EN/PL care card, logbook template and parent guide. Allergy and needs check (including **food allergens for any bake sale**). Table-height or floor-zone access adapted for mobility needs. | Group list. Bilingual sheets. Needs check record. |
| REQ-NF-10 | **Sustainability** | Reused food-grade buckets or pots where possible. Peat-free compost if it costs ≤ 1.5 × standard. Pots, lights, timer and robot reused next year. Spent soil composted. Water productivity measured. LED lights on a timer. | Purchase list. Inventory. |
| REQ-NF-11 *(revised)* | **Data quality** | Same method every week. Quiz analysed as matched pairs only. Missing data marked "missing". **All 7 logbooks use the same template.** | Protocol card. Template used 7 of 7 times. |
| REQ-NF-12 | **Accessibility of outputs** | Subtitles or transcript for video. Slides ≥ 24 pt with colour-blind-safe charts. Crowdfunding text in Polish (and English). | Check before publication |
| REQ-NF-13 *(revised)* | **Classroom space and housekeeping** | The row occupies **about 2.1 m × 35 cm along one wall**, plus the light mounting. It must **not block doors, escape routes, windows that must open, or radiators**, and must leave **≥ 80 cm clear walkway** in front. Mat under the whole row. Drip tray under every pot. Spill cloth at the row. Cables off the floor. Lights mounted or shielded so they don't shine into seated pupils' eyes. Stakes or rings keep the foliage (40–50 cm spread) from crossing into the walkway. | Photo with the walkway measured. Weekly "floor dry / cables up / walkway clear" tick in the IB leader check. |
| REQ-NF-14 *(new)* | **Fundraising ethics and legality** | Participation and donation are **voluntary**. There is no pressure on families, and no child is named as a donor or non-donor. Only **non-public collections** are held: a sale among students on school grounds with the headteacher's permission. Nothing on the street, door to door, or outside school without the legally required procedure. Money is handled by adults with a **2-person cash count**. Bake-sale food is labelled for allergens and follows school food rules. **The crowdfunding account belongs to an adult.** | Permission letter. Cash-count sheets. Allergen labels. Spending report. 0 complaints. |

---

## 6. Business Rules (project rules)

- **BR-01:** Leaves, stems, flowers, berries and green tubers are never eaten, tasted or taken home as food.
- **BR-02:** If the row temperature is above 25 °C at 2 consecutive checks, move the lights up, ventilate or shade, and log it. Below 12 °C, tell the teacher.
- **BR-03 *(revised)*:** If the robot is not "working" (REQ-F-16) by **26 Feb 2027**, the fallback is **algorithm-manual**: an IB group member waters R by the robot's exact rule (read the sensor value, and if it is below the threshold give the stage volume, at most once every 24 h) on every school day, logging it as "algorithm-manual" in R's logbook. Weekend and holiday cover is then lost and is reported as a limitation. The robot may be switched back in after it passes a new 7-day test. *(The former static-manifold fallback is now the main design.)*
- **BR-04:** If the robot fails after planting, water R by algorithm-manual **the same school day** and record the downtime.
- **BR-05:** A child without image consent is not photographed but takes full part.
- **BR-06:** If the pooled pre-quiz mean is > 6.15/8, the quiz target becomes post-quiz mean ≥ 7.0/8.
- **BR-07 *(revised)*:** A cancelled workshop is rescheduled within 10 school days. **W1 must still happen by 19 Mar 2027.** If that is impossible for a class, the IB group plants that class's 3 pots by 19 Mar, with one pair per group present during a care-visit slot. The W1 theory is then delivered as two short blocks (≤ 45 min each) in normal lessons, and this is logged. If **W2** cannot be rescheduled by 18 Jun, the groups harvest during care-visit slots, and the results and presentations are given in a single lesson by 25 Jun.
- ~~**BR-16**~~ *(removed in v1.2)*: the interim "S1 merged into S2" 2-session fallback is superseded, because the 2-workshop plan *is* that merge. Cancellation is covered by BR-07.
- **BR-13 *(revised)*:** At W1 (Part 2, "plant your pot" station), **each group picks its best tuber from its own 3**, and the IB group picks R's tuber from its 3, **using the same rule**: (1) firm, no rot or mould; (2) 40–60 g; (3) 2–5 strong, short (5–25 mm) dark sprouts; (4) if still tied, draw lots. **Mass matching:** if the 7 chosen tubers spread by more than 15 g, the group whose tuber is furthest from the median may swap to its next-best tuber if that passes (1)–(3). The rule is explained in W1 Part 1.
- **BR-14 *(new, funding shortfall)*:** If secured funding is less than the planned spend on 15 Jan 2027 (gate GF), apply these steps in order until the plan fits: (1) reuse free food-grade buckets (all 7 the same, REQ-F-09) and free trays; (2) borrow every tool (scale, thermometer, jug); (3) cheaper compost; (4) **one LED bar instead of two**, with the row moved to a bright **window wall**. This last step is allowed only if the window wall meets REQ-NF-13, the light check (REQ-F-13 d) still passes, and the BR-02 temperature rule is followed. Then go back to a second ask (school sale, zrzutka.pl). EkoCzynni (up to 10,000 zł) closed on 23 Oct 2026. It is noted in the handover pack for next year.
- **BR-15 *(new)*:** No child under 18 holds, counts alone, or transports money. Crowdfunding and any account are owned by an adult. Every request letter is checked by the supervising teacher before it is sent.

---

## 7. Constraints

| ID | Constraint |
|----|-----------|
| CON-01 | **Indoor conditions:** short daylight in winter means LED lights are needed. Heating, radiators and sunny windows can push temperature above 25 °C. 15–20 °C is ideal. |
| CON-02 | **School calendar 2026/27 (Mazowieckie, confirmed):** Christmas break 23–31 Dec 2026; **winter break 1–14 Feb 2027**; spring (Easter) break 25–30 Mar 2027; 1 and 3 May; Corpus Christi Thu 27 May 2027 (often a long weekend to 30 May); last school day 25 Jun 2027. Source: MEN school-year calendar 2026/27. |
| CON-03 | **Crop biology:** very early varieties need about 10–12 weeks (indoors, allow about 14) from planting to an early harvest. Chitting takes 4–6 weeks. Plants grow to about 80–100 cm including the pot, with a 40–50 cm leaf spread. The main causes of failure are too little light, overwatering, and drying out during tuber formation. |
| CON-04 *(revised)* | **Budget:** ≤ 450 PLN (§8.1). |
| CON-05 *(revised)* | **Space:** a classroom of about 15 m². **One wall section ≥ 2.1 m long** with ≥ 80 cm free in front of it, ≥ 1 m from radiators, and a wall socket for the lights. Water from a tap nearby (about 150–175 L over the season). |
| CON-06 *(revised)* | **Time:** 4 two-hour sessions (double lessons) for the IB group, 2 per class teacher. There are no sessions in Dec–Feb or Apr–May. Care visits of 5–10 min, 2–3 per school week per pot. Class B (or whichever class is not in the room) needs access to the room for its visits (OQ-13). |
| CON-07 | **IB:** student-initiated, IPARD stages, SA learning outcomes. |
| CON-08 | **Law and policy:** GDPR / RODO, the school image policy, health and safety rules for electrical equipment. |
| CON-09 *(new)* | **Fundraising rules:** public collections need a legal procedure, so the project uses only non-public options (a sale among students on school grounds with the headteacher's permission), donations, crowdfunding run by an adult, and programmes. School rules on food sales apply. *(The teacher or headteacher confirms the current rules; A-13.)* |

---

## 8. Budget and Funding *(new structure)*

> **Update (Nov 2026):** the itemised price list for the current design is in **`cost-sheet.md`**. That design is 7 pots, 12 V LED lighting for all three setups, 2 Pico light controllers on a 14 h/day schedule, and a fully 3D-printed PETG robot. It totals ~1,120–2,111 PLN bought new, ~771–1,322 PLN lean, and about **500–800 PLN** with the savings listed there. **The 450 PLN cap below is exceeded.** The supervising teacher must either approve a cap of about 800 PLN or choose savings from `cost-sheet.md` §5 (open question OQ-02).

### 8.1 Budget estimate (the teacher will verify prices)

| Item | Qty | Est. cost (PLN) | Save money by |
|------|-----|-----------------|-----------|
| Certified seed potatoes 'Vineta' or 'Impresja' | about 3 kg | 20–40 | Ask a seed supplier or garden centre to donate |
| Universal potting compost | 2 × 50 L | 30–50 | Donation |
| Perlite | 1 bag | 10–15 | — |
| Slow-release fertiliser | 1 | about 10 | — |
| Pots / food-grade buckets, 10 L (all 7 the same; drill drainage holes) | 7 | 0–70 | **Reuse free food-grade buckets** (canteen, bakery) |
| Drip trays | 7 | 0–30 | Bucket lids or old saucers |
| **2 LED grow light bars (about 100–120 cm) + 1 timer** | 2 + 1 | 120–240 | Borrow from the biology department. Step 4 of BR-14. |
| Robot parts: sensor, 5 V pump, MOSFET/relay, tubing, box, battery holder (**micro:bit borrowed** from IT; if bought, +100–130) | 1 set | 40–70 | Borrow the micro:bit |
| Printing (logbooks, care cards, certificates, parent guides, posters) | — | about 20 | School printer |
| Small items (black paper, gloves, labels, stakes): school stock assumed; thermometer, jug and scale borrowed | — | 0 (assumed) | — |
| **Total** | | **about 250–450 PLN in the teacher's estimate.** The sum of all upper ends is 545, so **≥ 95 PLN must be saved by reusing or borrowing** (e.g. free buckets and trays) to stay **≤ 450**. | |

**Budget cap: 450 PLN** (REQ-NF-07). If the micro:bit cannot be borrowed (+100–130), a funding top-up or BR-14 step 4 is needed.

### 8.2 Funding plan (in order)

> The detailed propositions, the school rules to check, the recommended timeline and the money log are in **`funding-propositions.md`**. That document satisfies the funding-plan deliverable of REQ-F-36 once the supervising teacher approves it. **Two compliance points to clear with the headteacher before any sale:** whether selling to parents or staff counts as a public collection, and whether the new school food regulation (in force from 1 Sep 2026) applies to a one-off bake sale. To be safe, the bake sale uses no-added-sugar recipes.

| # | Source | What we ask for | Owner | Ask by | Decision needed by | Notes |
|---|---|---|---|---|---|---|
| 1a | **Parents' council (Rada Rodziców)** | Cash, e.g. 200–300 PLN, for the lights and soil | Data & funding lead + supervising teacher | 4 Dec 2026 (letter) | 15 Jan 2027 | Present the project at a council meeting |
| 1b | **IT department** | Loan of a micro:bit (+ USB cable, battery pack) | Robot lead | 4 Dec 2026 | 8 Jan 2027 | Saves 100–130 PLN |
| 1c | **Local garden centre or seed supplier** | Seed potatoes, compost, perlite, trays (in kind) | Growing & care lead | 11 Dec 2026 | 15 Jan 2027 | **Thank-you on the results poster** (REQ-F-39) |
| 2 | **School sale** (bake sale, or seedlings later in spring) | About 100–200 PLN | Whole group | Permission requested by 4 Dec 2026 | Sale held before 15 Jan 2027 (e.g. a Christmas fair) | Among students, on school grounds, with **written headteacher permission** (REQ-F-38). Not a public collection. |
| 3 | **Crowdfunding on zrzutka.pl** (free, no fee) | Top-up for families and the community | Adult page owner (teacher or council) | Launch by 14 Dec 2026, if needed after 1–2 | 15 Jan 2027 | REQ-F-40 (a), NF-08, NF-14 |
| 4 | **School or city participatory budget** (Szkolny/Uczniowski Budżet Obywatelski) | Only if a round is open | Data & funding lead | Per the round's calendar | Per the round | Often too slow for 15 Jan, so it may fund next year |
| 5 | **Bonus: Fundacja ORLEN "Być jak Ignacy"** | Prize (up to 8,000 zł for schools) | Supervising teacher (registers the school) | Join any time, ideally by March 2027 | Evaluation until 7 May 2027 | **Not counted for GF.** Prize could fund next year. Verify the rules. |
| — | *EkoCzynni* (up to 10,000 zł) | — | — | Closed 23 Oct 2026 | — | **Note for next year** in the handover pack |

The funding tracker (one sheet) lists, per source: requested, promised, received (cash or in-kind value), date, thank-you sent (yes/no).

---

## 9. Dependencies

| ID | Depends on | Needed by | What "delivered" means | If it fails |
|----|-----------|-----------|-----------|-------------|
| DEP-01 | Supervising teacher approves the plan, budget and funding plan | 4 Dec 2026 | Signed approval | Planning continues; W1 is not until March |
| DEP-02 *(revised)* | **Both** class teachers give **3 double-lesson (2 h) slots each**, plus room access for care visits | 4 Dec 2026 | Shared calendar with 4 two-hour slots | BR-07 (rescheduling, planting by 19 Mar) |
| DEP-03 *(revised)* | School approves the **wall section, the bench or floor zone, and a socket** for the 2 lights | 12 Feb 2027 | Named wall, checked against REQ-NF-13 | Another wall or room |
| DEP-04 *(revised)* | **Funding secured ≥ planned spend** | 15 Jan 2027 (GF) | Funding tracker plus written confirmations | BR-14 scale-down, then a second ask |
| DEP-05 | Certified seed potatoes on sale | 29 Jan 2027 | About 3 kg bought and stored cool and dark | Order online. Chitting starts by 12 Feb at the latest. |
| DEP-06 | Robot parts delivered | 15 Jan 2027 (order by 8 Jan) | Parts list complete | Second supplier. School stock. |
| DEP-07 | Parental consent forms (both classes) | Before W1 | Consent list | Hands and plants only in photos |
| DEP-08 | Specialist available | 30 Apr 2027 | Date confirmed | Drop the stretch goal |
| DEP-09 | Stable room temperature | Mar–Jun 2027 | 15–20 °C at the row | BR-02 |
| DEP-10 | Water access | Mar–Jun 2027 | Tap nearby | 5 L bottles carried in |
| DEP-11 *(revised)* | **Both classes split into 3 groups each, with pairs**, agreed with the class teachers | 26 Feb 2027 (before W1) | Group and pair list, with pot assignment | Groups formed at the start of W1 with the teacher |
| DEP-12 *(revised)* | **2 LED bars + 1 timer** bought or borrowed and inspected | 26 Feb 2027 | Lights working on the timer | Borrow lab lights. BR-14 step 4. |
| DEP-13 *(new)* | **Headteacher's written permission** for the school sale | Before advertising the sale (≤ 11 Dec 2026) | Signed or emailed permission | No sale. Rely on sources 1, 3 and 4. |
| DEP-14 *(new)* | **Parents' council decision** | 15 Jan 2027 | Minutes or a letter with the amount | Crowdfunding top-up. BR-14. |
| DEP-15 *(new)* | **micro:bit loan from IT** | 8 Jan 2027 | micro:bit handed over, loan noted | Buy one (+100–130 PLN), funded by the council or zrzutka |

---

## 10. Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|----|------|-----------|--------|-----------|-------|
| RSK-01 *(revised)* | Robot not working by 26 Feb | **Low–Medium** (simple fixed design) | Medium | Order parts by 8 Jan. Build and test on a test pot in January. BR-03. | Robot lead |
| RSK-02 | Robot fails during growing (battery, pump clog, sensor, tube slips) | Medium | Medium | Daily check. Spare pump. Tube clipped in place. BR-04. | Robot lead |
| RSK-03 | Too little light (leggy plants, few tubers) | Medium | High | 2 bars, 12–14 h on a timer, 40–60 cm above the tops, monthly light check | Growing & care lead |
| RSK-04 | Harvest not ready by 11 June | Medium | Medium | Early variety, chitting, March planting, fixed watering stop. Buffer to 18 June. | Growing & care lead |
| RSK-05 *(revised)* | **Pairs forget visits**, or a group stops caring for its pot | High | Medium | Pair rota on the logbook cover. Class teacher reminder. Weekly IB leader check. BR-11 back-up. Visit completion is reported as a finding. | Growing & care lead |
| RSK-06 *(revised)* | **Unequal conditions along the 2.1 m row** (ends darker, one end near a window or door draught) | Medium | Medium | R in the middle. Light check at each pot. Reflective card at the ends. Position named as a limitation. | Data lead |
| RSK-07 | Pests and disease (aphids, fungus gnats, blight) | Medium | Medium | REQ-F-31. Tube waters soil only. Let topsoil dry. | Growing & care lead |
| RSK-08 | Electrical or water incident | Low | High | REQ-NF-03. One socket away from the water. No floor cables. | Supervising teacher |
| RSK-09 | Child eats plant parts | Low | High | REQ-NF-01 | Supervising teacher |
| RSK-10 *(revised)* | A workshop is cancelled (× 2 classes). With only 2 workshops, the impact is high, especially for W1 (planting). | Medium | High | Slots booked by 4 Dec. BR-07 (W1 by 19 Mar, planting not delayed). | Workshop lead |
| RSK-11 | IB group member unavailable | Medium | Medium | Back-ups. Shared files. | Whole group |
| RSK-12 | Quiz ceiling effect | Low–Medium | Low | Pilot. BR-06. | Data lead |
| RSK-13 | Budget overrun | Medium | Medium | Approval before buying. Reuse and borrow. §8.1 savings. | Data & funding lead |
| RSK-14 | Overwatering (rot, gnats) | Medium | High | Dry test. Stage volumes. Empty trays. Drainage holes. | Growing & care lead |
| RSK-15 | Drying out in May (children's pots) | Medium | High | 2–3 visits per week. BR-10 bridging visit. BR-11 back-up. | Growing & care lead |
| RSK-16 | Overheating > 25 °C | Medium | High | ≥ 1 m from radiators. BR-02. Shade in June. | Growing & care lead |
| RSK-17 *(revised)* | **Space and trip hazards**: a floor-level row along the wall, spills, overhanging leaves, 7 groups visiting a 15 m² room | Medium | Medium | REQ-NF-13 (walkway ≥ 80 cm, mat, no floor cables). REQ-NF-04 (1 group at the row at a time). Weekly tick. | Supervising teacher |
| ~~RSK-18~~ *(removed)* | ~~Robot arm snags leaves~~: there is no arm in v1.2 | — | — | — | — |
| RSK-19 *(revised)* | **Competition becomes unkind**, or a group with a poor harvest is upset | Medium | Low–Medium | Awards for every group (F-35). Focus on learning. Harvest results framed as "what we learned". | Workshop lead |
| RSK-20 *(new)* | **Funding shortfall** at GF (15 Jan) | Medium | High | Ask early (Dec). Several sources. BR-14 scale-down (reuse buckets, borrow, 1 LED bar + window position). Second ask. | Data & funding lead |
| RSK-21 *(new)* | **Finding 4 double-lesson (2 h) slots** across 2 class timetables, plus IB group workload | Medium | Medium | Book the slots early. One plan per session reused for both classes. All 4 IB members at every session (one per station). BR-07. | Workshop lead |
| RSK-24 *(new)* | **2-hour sessions are too long** for 11–13 year olds, so attention drops | Medium | Medium | Theory blocks of ≤ 15 min, rotating stations of ≤ 30 min, a 10-min movement break, hands-on activities at every station (NF-05) | Workshop lead |
| RSK-22 *(new)* | **n = 1 robot over-interpreted** ("robots are better or worse") | High | Low | Analysis shows R against the range of the 6 children's pots and states "demonstration, not proof" (F-22). W2 discussion. | Data lead |
| RSK-23 *(new)* | **Fundraising issue**: an unauthorised collection, pressure on families, children handling money, or a food-safety problem at the bake sale | Low | High | REQ-F-38, NF-14, BR-15. Headteacher permission. Adults handle money. Allergen labels. | Supervising teacher |

---

## 11. Assumptions and Open Questions

### Assumptions
- **A-01:** The IB student group has 4 members (MYP 4/5), each spending about 2–2.5 h per week.
- **A-02 *(revised)*:** Class A and Class B have about 15–24 children each (about 30–48 in total), so each class makes 3 groups of 5–8.
- **A-03:** Polish state school calendar. The last school day is 25 June 2027.
- **A-04 *(revised)*:** The pots are in **one** classroom of about 15 m², with a free wall section of ≥ 2.1 m that is ≥ 1 m from radiators, has a socket within reach, and has a tap nearby. The class that doesn't use this room can visit it for care visits.
- **A-05 *(revised)*:** The budget cap is 450 PLN. The micro:bit is borrowed from IT. The scale, thermometer and jug are borrowed. Small stationery comes from school stock.
- **A-06:** The school has a GDPR / RODO consent form, and the class teachers know each child's consent status.
- **A-07:** English is the language of instruction, with Polish support.
- **A-08:** The caretaker or a teacher can inspect the electrics.
- **A-09 *(revised)*:** All 7 pots use one variety ('Vineta' or 'Impresja').
- **A-10:** Workshop facts are checked against ≥ 2 sources in `research-guide.md`.
- **A-11:** The BR-09 volumes are starting values. Any change applies to **all 7 pots** on the same day.
- ~~**A-12** (table fit)~~: *removed*, because there is no table in v1.2.
- **A-13 *(new)*:** The fundraising facts as given by the teacher are correct, but must be verified before use: zrzutka.pl is free; a sale among students on school grounds needs only the headteacher's permission and is not a public collection; "Być jak Ignacy" (prizes up to 8,000 zł, open entry, evaluation until 7 May 2027); EkoCzynni closed on 23 Oct 2026.

### Resolved
- ~~OQ-01 covered spot~~: resolved in v1.1 (indoors).
- ~~OQ-06 holiday watering~~: resolved in v1.1 (REQ-F-34 for R, BR-10 for the children's pots).
- ~~OQ-07 table fit~~: **closed in v1.2**. The row along a wall replaces the table.
- ~~OQ-02 budget amount~~: **partly resolved**. The cap is 450 PLN. The teacher still needs to verify prices (see OQ-02b).

### Open questions (for the supervising teacher)
- **OQ-02b:** Can you verify the §8.1 prices? Is the micro:bit loan from IT confirmed?
- **OQ-03:** Who is the specialist?
- **OQ-04:** May the harvest go home?
- **OQ-05:** Is the SA deadline earlier than 25 June?
- **OQ-08:** ~~Winter-holiday dates~~ **Closed:** Mazowieckie winter break is 1–14 Feb 2027 (MEN calendar). Chitting moved to 25–29 Jan; GF (15 Jan) unaffected; G1 (26 Feb) leaves two school weeks after the break.
- **OQ-09:** May the mains lights run unattended overnight and at weekends on the timer?
- **OQ-10:** Is the school open on Fri 28 May 2027 (the day after Corpus Christi, often a day off) for a bridging visit? If not, the bridging visit moves to Wed 26 May and pots are watered well before the long weekend.
- **OQ-12 *(new)*:** **Exactly how many children are in Class A and in Class B?** This sets the group sizes, the number of pairs and the attendance base.
- **OQ-13 *(new)*:** **Can the two classes come to the pots in turns?** In which room are the pots, and how does the other class get access for its 2–3 weekly care visits and for W1 and W2?
- **OQ-14 *(new)*:** **Which wall, and which sockets?** We need its length (≥ 2.1 m), its distance to radiators and windows, the socket position (≥ 1 m from the water or above it), and whether a low bench or shelf is available or the floor is used.
- **OQ-15 *(new)*:** Who holds the money: the parents' council account or the school? Who owns the zrzutka.pl page?
- **OQ-17 *(new)*:** Is there a large room (for example the hall or library) for **joint A+B sessions**? That would reduce 4 sessions to 2.
- **OQ-16 *(new)*:** Does the school want to join "Być jak Ignacy" (the teacher registers)? Is a participatory-budget round open in 2026/27?

---

## 12. Validation Status (6 quality checks, re-run for v1.2)

| Check | Result | Issues found in this revision → how they were resolved |
|-------|--------|-----------------------------|
| **Completeness** | PASS | New flows added: group pot ownership and pair turns (F-32), logbook as the handover tool (BR-11), **2 two-hour workshops per class, W1 and W2** (F-01, cancellation rule BR-07), robot for pot R only (F-15), comparison and competition (F-22, F-35), and the **full funding chain** from plan → asks → permission → secured → thanks → report (F-36…40, NF-14, BR-14/15, DEP-13…15, RSK-20/23). Every AP action, including "acquire the materials", maps to ≥ 1 requirement. |
| **Consistency** | PASS | Removed terms: "care team", "Team 1–6", "handover sheet", "group C", "servo arm", "100 × 70 table", "6 pots". New unified terms are in §3.3 (group, pair, pot logbook, pot R, children's pots). The coordinator's edits are kept (12–14 h, Vineta/Impresja, robot demo, now in W1). Workshop IDs are W1–W2; W3–W6 are marked removed. The interim S1–S3 labels are gone. The baseline is at the start of W1 (Mar). Chitting is done by the IB group. The dates are the same in all three documents (GF 15 Jan, G1 26 Feb, planting 1–12 Mar, harvest 1–11 Jun, buffer 18 Jun). |
| **Clarity** | PASS | Everything is quantified: 7 × 10 L, 30 cm spacing, 2.1 m × 35 cm, 2 × 100–120 cm bars, 12–14 h, 40–60 cm, 70% light rule, tuber spread ≤ 15 g, 2–3 visits of 5–10 min, ≥ 80% visits, ≥ 90% IB checks, 450 PLN, GF 15 Jan, thank-you within 10 school days, 1 group at the row at a time. |
| **Conflicts** | PASS (resolved) | (1) **The teacher's 250–450 PLN estimate vs the sum of upper ends (545 PLN)**: the cap stays at 450, and ≥ 95 PLN must be saved through reuse or borrowing (§8.1). (2) **Reused opaque buckets vs peek windows**: all 7 pots must be the same type, and peeks are dropped if they are opaque (F-09, F-21, BR-12). (3) **Window-wall scale-down vs the temperature and light rules**: allowed only if NF-13, F-13 d and BR-02 are met (BR-14). (4) **n = 1 robot vs drawing conclusions**: framed as a demonstration, compared against the range of the children's pots (F-22). (5) **A 15 m² room vs 7 groups at W1/W2**: groups come in turns, 1 at a time, while others are at stations (NF-04). (5b) **2-hour sessions vs the attention span of 11–13 year olds**: stations ≤ 30 min plus a break (NF-05, RSK-24). (5c) **No workshops between March and June vs earthing up and measuring**: these move into supervised care visits and Monday heights (F-12, F-21). (5d) **Baseline at W1 vs the theory delivered in W1**: the quiz is taken first, before any teaching (F-04). (6) **A prize that arrives late (7 May) vs needing money by 15 Jan**: it is excluded from GF (F-37). (7) **Bake sale food vs the plant safety rule**: kept separate and labelled for allergens (NF-01, NF-14). |
| **Dependencies** | PASS | DEP-02, 03, 04, 11, 12 revised. DEP-13 (permission), DEP-14 (council) and DEP-15 (micro:bit) added. Each has a deadline, a "delivered" definition and a fallback. |
| **Testability** | PASS | Every new or revised requirement has an observable criterion with evidence (logbooks, funding tracker, permission letter, thank-you list, spending report, selection sheet, light-check sheet). |
