# Goals: Potato-Growing Service as Action Project

**Project:** Educating children about food security and sustainable farming through a semester-long potato-growing project.
**Version:** 1.3, 18 Nov 2026. Read it together with `requirements.md`, `action-architecture.md`, `workshop-plan.md`, `research-guide.md`, **`cost-sheet.md`** (hardware and prices) and **`funding-propositions.md`** (fundraising).

### Change Log v1.2 → v1.3
- **Aim** wording: children choose, plant, care for and harvest; the IB group chits.
- **O-2 *(revised)*:** **two 3-pot builds + a separate robot pot**, each setup with its own 12 V LED lamp (about 14 W per pot), on 14 h/day (06:00–20:00).
- **O-5 *(revised)*:** the robot also **switches its own lamp** (DS3231), and its body is **3D-printed in PETG** and finished by 18 Feb.
- **O-11 *(revised)*:** fundraising target **about 800 PLN** (cap 800 pending approval). Plan = `funding-propositions.md`. Scale-down per `cost-sheet.md` §5.
- **New O-12:** equal, reliable lighting (3 lamps, 2 light controllers, schedule, lux, heat).
- Metrics, SA mapping (electronics, programming, 3D printing), global context, SDG 12 (energy) and checkpoints updated.

### Change Log v1.1 → v1.2
- **O-1 *(revised)*:** exactly **two 2-hour workshops per class**, **W1 "Theory and planting day"** (Mar) and **W2 "Harvest and results"** (Jun), so **4 of 4 sessions**. W3–W6 are removed. *(An interim 3-session version was replaced in the same revision.)*
- **O-2 *(revised)*:** **7 pots** (A1–A3, R, B1–B3). Yield target ≥ 2.1 kg (expected about 2–3.5 kg).
- **O-3 *(revised)*:** the baseline quiz moves from December to **the start of W1 (March)**. **Chitting is now done by the IB group** (21 tubers, early February).
- **O-4 *(revised)*:** harvest in **W2**, with **group presentations** and an **award for every group**.
- **O-5 *(revised)*:** **fixed robot**, pot R only, ready by 26 Feb. Comparison of R against the **mean and range of the 6 children's pots**. **n = 1 is a demonstration**.
- **O-9 *(revised)*:** **group pot ownership + pair turns + logbooks + weekly IB check** replaces the monthly team rotation.
- **O-10 *(revised, Could)*:** take-home is now optional, for spare tubers only.
- **O-11 *(new)*:** **fundraising**. Its SA mapping covers initiative and planning.
- Metrics, SA mapping and reflection checkpoints are updated. December and January are IB-group-only time.

---

## 1. Aim

> **By mid-June 2027, two MYP 1–2 classes, in six groups that each own a potato pot, will have chosen (from tubers the IB group chitted), planted, cared for and harvested their own potatoes indoors, under equal LED light in two class builds. They will be able to explain how a potato grows and why growing food matters for food security. They will also have compared their care with a simple watering robot on its own station. The IB student group will have designed, printed and built the robot and the lighting, and raised the materials needed to make this happen.**

In the students' words (Action Proposal): *"The goal is to have more children learn about how potatoes or similar crops are grown, how to grow such plants and how to harvest them,"* and *"figure out a way to acquire the materials required for the workshops and the robot."*

---

## 2. SMART Objectives

Each objective has a **target** and a **minimum**. The minimum is the lowest result that still counts as success.

| ID | Objective (Specific) | Measurable target / minimum | Measurement method | Achievable because… | Relevant to | Time-bound | Reqs |
|----|----|----|----|----|----|----|----|
| **O-1** *(revised)* | Deliver interactive 2-hour workshops to both MYP 1–2 classes | **Target and minimum:** **4 of 4 two-hour sessions** (W1 and W2 × Class A and Class B; or 2 of 2 if joint in a large room). Each lasts 110–130 min: W1 has about 50 min theory + break + 3 planting stations, W2 has 3 stations + results. Average attendance ≥ 80% (minimum ≥ 65%). If a workshop is cancelled, BR-07 applies (W1 planting by 19 Mar at the latest). | Registers + timings | Only 2 slots are asked of each class teacher. Slots booked by 4 Dec. One plan reused for both classes. 4 IB members cover 3 stations + 1 floater. | Need: practical knowledge | W1 1–12 Mar, W2 1–11 Jun 2027 (buffer to 18 Jun) | F-01…03, NF-06 |
| **O-2** *(revised)* | Children grow potatoes indoors, from seed tuber to harvest | **Target:** 7 of 7 pots planted 1–12 Mar 2027. 7 of 7 pots yield more than 0 g. **Total harvest ≥ 2.1 kg** (0.3 kg × 7; expected about 2–3.5 kg). **Minimum:** 7 pots planted, ≥ 6 of 7 pots yield more than 0 g, and every pot is weighed. | Planting record + harvest table | Early variety, chitting, a 12 V LED lamp per setup (about 14 W per pot, 14 h/day), stage watering, weekly IB check | Need: how to grow your own food | Planting by 12 Mar. Harvest by 18 Jun 2027. | F-09…14, F-31 |
| **O-3** *(revised)* | Increase children's knowledge of potato growing and food security | **Target:** the mean post-quiz score is **≥ 30% higher** than the mean pre-quiz score (relative gain, 8-question quiz, matched pairs, pooled across both classes, also reported per class). If the pre-quiz mean is above 6.15/8, the target becomes a post-quiz mean of at least 7.0/8 (BR-06). **Minimum:** ≥ 70% of matched children improve by ≥ 1 point. | Coded pre-quiz (**start of W1**, before teaching) and post-quiz (**W2**) | Quiz checked by an MYP 1–2 teacher. Every item is covered at a station. | Goal: more children learn | Mar 2027 → Jun 2027 | F-04, NF-11 |
| **O-4** *(revised)* | Hold a harvest and results session with weighed, recorded and presented yields | **Target and minimum:** 7 of 7 pots harvested and weighed (g, tuber count, green count). Pot R harvested in front of each class. **6 of 6 group presentations.** **Every group receives ≥ 1 award.** | Harvest table, W2 plan, award list | Templates and the logbook data are ready beforehand | Demonstration stage | W2, 1–11 Jun 2027 (buffer to 18 Jun) | F-14, F-23, F-26, F-35 |
| **O-5** *(revised)* | Build a working fixed watering robot and compare it with children's care | **Target:** the robot, on its **3D-printed PETG station** (sealed parts pass the 30-min water test), passes the 7-day bench test (REQ-F-16 a–h) by **26 Feb 2027**, **including its own lamp switching 06:00–20:00 (±5 min)**. It waters R automatically on ≥ 90% of days from planting to the watering stop, **including weekends and Easter**. R is compared with the **mean and range of the 6 children's pots** for height, water (L), yield (g), tubers and **water productivity (g/L)**. The conclusion states **"n = 1: demonstration, not proof"**. **Minimum:** bench test passed, **or** BR-03 declared by 26 Feb, **and** the comparison done with the n = 1 statement plus ≥ 2 other limitations. | Bench-test log, R logbook, data sheet, analysis | Simple design with no moving parts. Borrowed micro:bit V2. Body printed by 29 Jan and finished by 18 Feb. Bench test (a–h, including the lamp schedule) complete before W1, so the robot is live at W1. | Global context: Scientific & Technical Innovation | Robot by 26 Feb. Comparison by 18 Jun 2027. | F-15…23, F-34, F-42 |
| **O-6** *(stretch)* | Record a specialist interview and show it to the children | **Target:** a 10–20 min interview with ≥ 6 questions (≥ 2 from children), subtitled, **shown at the W2 station**, and published if consent allows. **Minimum:** may be dropped. If so, W2 uses alternative material. | Consent, recording, W2 plan, URL | Several possible specialists (OQ-03) | AP action | Recorded and published by 31 May 2027 | F-24, F-25 |
| **O-7** *(revised)* | Reflect, document and hand over | **Target:** 4 session reflections (one per run) + 5 monthly reflections (Dec, Jan, Feb, Apr, May), all on time. ≥ 7 monthly journal entries per member. Final SA presentation given. Handover pack complete. **Minimum:** the same, with the handover pack allowed as a draft. | Journal, deck, folder | Fixed reflection routine | IB SA requirements | By 25 Jun 2027 | F-27…30 |
| **O-8** | Learning goes both ways | **Target:** feedback in 4 of 4 sessions. **≥ 2 documented changes** from children's feedback or logbook notes. Post-survey "I would like to grow food again" mean ≥ 4.0/5. **Minimum:** ≥ 2 changes. | Feedback, logbooks, change log, survey | 5-min feedback at each workshop session. Logbook "notes" box. | Two-way learning (LO-5) | Mar–Jun 2027 | F-05, F-08 |
| **O-9** *(revised: was team rotation)* | Every group takes real responsibility for its own pot | **Target:** **100%** of children in both classes are in a group and a pair. **6 of 6 groups** log ≥ 80% of their planned care visits. ≥ 2 supervised earthing-up entries per pot. **IB weekly check signed for ≥ 90% of weeks** in all 7 logbooks. **Minimum:** 100% assigned, ≥ 70% of visits logged per group, and every missed-visit gap handled under BR-11. | Group and pair list, logbooks, IB signatures | Short visits (5–10 min) in pairs. Picture care card. Weekly IB check and back-up. | Need: practical skills. Experiment variable (rotating pairs vs a consistent robot). | Mar–Jun 2027 | F-11, F-12, F-32, NF-06 |
| **O-10** *(revised, Could)* | Extend learning into homes | **Target:** every spare tuber that goes home (at W1) comes with a bilingual parent guide. ≥ 25% of the families who took one report back by 25 Jun. **Minimum:** 100% of take-home tubers come with a guide. | Take-home list, report-back count (with consent) | Spare tubers are a by-product of choosing the best tuber | Community reach, SDG 2/12 | W1 → 25 Jun 2027 | F-33, NF-01 |
| **O-11** *(new)* | **Acquire the materials**: plan and run fundraising that covers the budget, ethically and legally | **Target:** funding plan approved **by 4 Dec 2026**. **Secured cash + in-kind ≥ planned spend (target about 800 PLN in money, at most the approved cap; `cost-sheet.md` lean + savings about 500–800) by 15 Jan 2027 (GF)**, from **≥ 2 different source types** (for example the parents' council + a donation, or a sale). **100% of purchases have receipts.** **100% of donors thanked within 10 school days.** **Spending report by 25 Jun 2027.** **0 fundraising rule breaches** (permission, adults handle money, no pressure). **Minimum:** if short at GF, the BR-14 scale-down plan (`cost-sheet.md` §5 savings) is fully funded by 15 Jan (fully funded ≥ scaled-down spend), with the same receipt, thanks and report rules. | Money log + donor/lender list (`funding-propositions.md` App. A/B), confirmations, permissions, receipts, thank-you log, spending report | Ask early (December). 9 propositions to choose from (parents' council, loans, in-kind, deposit drive, bake sale + swap, grow kits, zrzutka). Borrow and reuse first. A clear scale-down plan. | AP action: *"figure out a way to acquire the materials"*. LO-2, LO-3, LO-7. | 4 Dec 2026 → 15 Jan 2027 → 25 Jun 2027 | F-36…40, NF-07, NF-14 |
| **O-12** *(new)* | Give all 7 pots **equal, reliable light** | **Target:** 3 lamps (same strip product, about 14 W per pot) and **2 light controllers + the robot lamp clock pass REQ-F-41 / F-16 g–h by 26 Feb 2027**. From planting to harvest, **every lamp is on 06:00–20:00 (±5 min) on ≥ 95% of days**. **Monthly lux check: weakest pot ≥ 70% of strongest** (7 pots). **Profile temperature ≤ 45 °C** at every heat check. **0 electrical incidents.** **Minimum:** every deviation is handled under BR-17 (manual switching the same day, repair within 2 school days) and the lost hours are logged. | Schedule logs, daily lamp check, weekly clock check, lux sheet, heat log, inspection checklist | DS3231 clocks survive power cuts. Spare RTC and MOSFET. Same strip bought together. | Fair test (equal light). Global context: Scientific & Technical Innovation (controlled-environment growing). | Tested by 26 Feb. Running 1–12 Mar → harvest. | F-13, F-16, F-41, NF-03, NF-15, BR-17 |

---

## 3. Mapping to IB MYP Service as Action Learning Outcomes

| # | SA learning outcome | How this project shows it | Objectives | Evidence |
|---|---|---|---|---|
| LO-1 | **Become more aware of their own strengths and areas for growth** | Reflecting on roles: running a station, coding, leading weekly checks, asking adults for money | O-7, O-11 | Reflections, self-assessment at G0 and G4 |
| LO-2 | **Undertake challenges that develop new skills** | Building and coding a robot (micro:bit) and **2 light controllers (Raspberry Pi Pico in MicroPython, real-time clocks, MOSFETs, safe 12 V / 5 V wiring)**. **3D design, printing and finishing the PETG robot body.** Indoor growing. Teaching 11–13 year olds in 2-hour workshops with stations. Chitting and keeping a sprout log. **Budgeting, writing request letters, presenting to the parents' council, running a sale.** | O-1, O-2, O-5, O-11, O-12 | Robot log, **print and finishing logs, wiring diagrams, schedule logs**, plans, **funding letters, budget sheet** |
| LO-3 | **Discuss, evaluate and plan student-initiated activities** | The students wrote the AP. **The funding plan is student-initiated** (sources, order, deadlines, scale-down). Session plans and stations are adjusted after each run. | O-1, O-7, O-8, **O-11** | AP, **funding plan + tracker**, change log |
| LO-4 | **Persevere in action** | A 7-month project with a tight robot gate, a funding gate, possible "no" answers from sponsors, the fallbacks, and plant problems | O-2, O-5, O-7, O-11 | Failure log, funding tracker (asks vs answers), bench-test retries |
| LO-5 | **Work collaboratively with others** | Group roles. Coordinating 6 groups across 2 classes. Working with class teachers, the IT department, the parents' council, a garden centre and the specialist. Two-way learning. | O-8, O-9, O-11 | RACI, logbooks, meeting notes, thank-you list |
| LO-6 | **Develop international-mindedness through global engagement, multilingualism and intercultural understanding** | The potato's journey (Andes → Europe → Poland). Food security and SDG 2. Bilingual EN/PL materials, guide and crowdfunding text. | O-1, O-3, O-10 | W1 Part 1 materials, quiz items, bilingual sheets |
| LO-7 | **Consider the ethical implications of their actions** | Child safety. Consent. Fair tuber selection. **Equal light for every pot.** **Electrical and spray-finishing safety.** **Honest n = 1 reporting.** Kind competition. **Fundraising ethics:** voluntary giving, no public collection, adults handle money, transparent spending report. | O-4, O-5, O-6, **O-11** | Safety and consent records, conclusion, award list, **permission letter, spending report** |

**IPARD:** Investigation (Nov–Jan, IB only: research, needs, funding sources) → Preparation (Dec–Feb, IB only: funding, chitting, robot, materials, plans) → Action (W1 in March, pair care visits Mar–Jun, W2 in June) → Reflection (after every session, monthly in months without sessions, and at gates G0, GF, G1–G4) → Demonstration (W2 results and group presentations, final presentation, spending report, interview).

---

## 4. Global Context Justification

### 4.1 Globalisation and Sustainability
- **Exploration:** *How do people grow and get food, and how can it be done sustainably?*
- **Why it fits:**
  - The potato is a **globalised crop**. It came from the Andes and is now a staple in Poland. This is covered in W1 Part 1 (where potatoes come from, and food security) (facts are in `research-guide.md`).
  - **Food security:** relying on one crop is risky (for example the Irish famine of the 1840s). Growing your own food builds resilience. The AP says *"growing our own food could be useful"*.
  - **Sustainability:** reused food-grade buckets, borrowed equipment, measured **water productivity (g/L)**, **estimated energy use (about 137 kWh per season)**, composted soil, and equipment (lamps, controllers, printed parts) kept for next year. The funding plan puts **reuse and borrowing before buying**.

### 4.2 Scientific and Technical Innovation
- **Exploration:** *Can technology help people grow food, and what are its limits?*
- **Why it fits:**
  - **Controlled-environment growing:** clock-controlled LED lighting (Raspberry Pi Pico + DS3231 switching 12 V full-spectrum strips 06:00–20:00), the same idea as vertical farms, at classroom scale. The day length is chosen from research (Plantenga et al., 2016).
  - **Digital fabrication:** the robot body is designed and 3D-printed by the students, and finished to survive water and lamp heat.
  - A **sensor-based watering robot** is a model of "smart irrigation". It uses the same dry-test rule as the children, but never forgets and works at weekends.
  - A **fair comparison** with an honest **n = 1** caveat, and the discussion "What can people notice that the robot can't?" These teach the strengths and limits of the scientific method.

**How they connect:** sustainability asks *what* we need: secure food grown with little waste. Innovation asks *how* technology can help, and where humans are still needed.

---

## 5. Links to the UN Sustainable Development Goals

| SDG | Relevant target | Contribution | Objectives |
|---|---|---|---|
| **SDG 2 Zero Hunger** | 2.4 sustainable food production | Full growing cycle of a staple crop. Food-security station. Home growing. | O-2, O-3, O-4, O-10 |
| **SDG 4 Quality Education** | 4.7 education for sustainable development | Hands-on, peer-led station learning. Measured knowledge gain. | O-1, O-3, O-8, O-9 |
| **SDG 9 Industry, Innovation and Infrastructure** | 9.5 science and technology capability | A student-built robot and light controllers, 3D printing, controlled-environment growing, a fair test | O-5, O-7, O-12 |
| **SDG 12 Responsible Consumption and Production** | 12.8 awareness. 12.3 less food waste. | Water productivity. **Energy use estimated (about 137 kWh) and reported.** Reuse before buying. Respect for food that took months to grow. | O-2, O-5, O-11, O-12 |

---

## 6. Success Metrics (dashboard)

| Metric | Target | Minimum | Source | When |
|---|---|---|---|---|
| **Sessions delivered** | **4 of 4 two-hour sessions** (or 2 of 2 joint) | 4 of 4 (W1 rescheduled by 19 Mar under BR-07 if needed) | Registers | After each session |
| Session length | 110–130 min, ≥ 3 stations | same | Timings | Each session |
| Average attendance | ≥ 80% | ≥ 65% | Registers | After W2 |
| Children in a group and a pair | 100% | 100% | Group list | W1 |
| Tubers chitted and labelled | 21 (6 × 3 + 3), by the IB group | 21 | Sprout logs (≥ 4 entries) | 25–29 Jan → W1 |
| Pots planted | 7 by 12 Mar | 7 | Planting record | W1 |
| Pots with harvest > 0 g | 7 of 7 | 6 of 7 | Harvest table | W2 |
| Total harvest | ≥ 2.1 kg (expected 2–3.5 kg) | all 7 pots weighed | Harvest table | W2 |
| Quiz gain (matched) | ≥ 30% relative (or post-quiz ≥ 7.0/8) | ≥ 70% of children improve by 1 point | Quiz | W1 / W2 |
| Robot ready | Bench test (a–h) passed by 26 Feb | BR-03 declared by 26 Feb | Bench-test log | G1 |
| **Printed parts** | printed by 29 Jan, finished by 18 Feb, water test passed | water test passed before bench test | Print and finishing logs | Jan–Feb |
| **Light controllers** | 2 of 2 pass REQ-F-41 by 26 Feb | BR-17 in place | Schedule logs, power-cut test | G1 |
| **Lamp schedule kept** (3 lamps) | ≥ 95% of days ±5 min | every miss handled under BR-17 | Daily lamp log | Mar–Jun |
| **Lamp heat** | profile ≤ 45 °C | lamp off until fixed if above | Heat log | Monthly |
| **Energy use** | estimated and reported (about 137 kWh) | estimated | Calculation from the strip W/m | June |
| Robot uptime (all days) | ≥ 90% | downtime logged | R logbook | Weekly |
| Water productivity | g/L for R and each children's pot | calculated | Analysis | June |
| Care-visit completion per group | ≥ 80% | ≥ 70% | Logbooks | Monthly |
| IB weekly check | ≥ 90% of weeks, 7 logbooks | gaps handled (BR-11) | Signatures | Weekly |
| Supervised earthing up | ≥ 2 per pot | ≥ 2 per pot | Logbooks | Apr–May |
| Monday heights on the wall progress chart | every Monday from emergence | ≥ 80% of Mondays | Photos | Mar–Jun |
| Light uniformity (7 pots, 3 lamps) | weakest pot ≥ 70% of strongest | adjusted by lamp height when below | Lux check | Monthly |
| Temperature in range | ≥ 90% of readings 15–25 °C | every reading above 25 °C has an action | Log | Weekly |
| Group presentations | 6 of 6 | 6 of 6 | W2 plan | W2 |
| Awards | every group ≥ 1 | every group ≥ 1 | Award list | W2 |
| **Funding secured by GF** | ≥ planned spend (target about 800 PLN), ≥ 2 source types | ≥ scaled-down spend (BR-14) | Funding tracker | 15 Jan 2027 |
| **Spend within cap** | ≤ 800 PLN (pending approval) | ≤ approved cap | Budget + receipts | Monthly |
| **Donors thanked** | 100% within 10 school days | 100% | Thank-you log | Ongoing |
| **Spending report** | shared by 25 Jun | shared by 25 Jun | Report | G4 |
| **Fundraising rule breaches** | 0 | 0 | Permission, cash counts | Ongoing |
| Safety incidents / consent breaches | 0 / 0 | 0 / 0 | Checks | Ongoing |
| Changes from children's input | ≥ 2 | 2 | Change log | Ongoing |
| Family report-backs *(Could)* | ≥ 25% of take-home families | — | Count | 25 Jun |
| "I would like to grow food again" | mean ≥ 4.0/5 | ≥ 3.5/5 | Survey | W2 |
| MYP 1–2 teacher feedback | "good" or better on ≥ 4 of 5 questions | ≥ 3 of 5 | Feedback form | After W1 and W2 |
| Reflections on time | 4 session + 5 monthly | 4 session + 5 monthly | Journal | Ongoing |
| Interview *(stretch)* | shown at W2 and published by 31 May | — | URL / plan | W2 |

---

## 7. Reflection Checkpoints

| Checkpoint | Date | Guiding questions | Output |
|---|---|---|---|
| **R0: Start (G0)** | by 4 Dec 2026 | What do we know? Which skills do we need: coding, teaching, **budgeting, asking for support**? What worries us? | Starting-point entry + self-assessment (LO-1) |
| **RF: Funding gate (GF)** *(new)* | 15 Jan 2027 | Did our asks work? What did we learn from any "no"? Were we fair and transparent? Is about 800 PLN realistic? Which `cost-sheet.md` savings do we choose? Do we need the scale-down? | Funding reflection (LO-3, LO-4, LO-7) |
| **Monthly (Dec, Jan, Feb, Apr, May)** | end of each month | What did we achieve without the children present? What's next? | Monthly reflection |
| **After each session run** | ≤ 3 school days | How did the theory part and the stations work? Was 2 hours too long? What did the children teach us? | Session reflection + change log (LO-3, LO-5) |
| **R1: Robot and lighting gate (G1)** | 26 Feb 2027 | Do the robot, the printed parts, the 3 lamps and the 2 controllers work? What went wrong in printing, finishing or wiring, and what did we learn? | Robot reflection (LO-2, LO-4) |
| **R2: Planting (G2)** | by 12 Mar 2027 | Was the selection fair and the tubers matched? Are the safety measures and electrics in order? | Experiment-design reflection (LO-7) |
| **R3: Mid-point** | 30 Apr 2027 (wall progress chart) | How are the pairs and logbooks working? Which pots lag behind, and why? Robot vs children so far? | Interim review + adjustments |
| **R4: Critical stage** | end of May 2027 | Did any pots dry out in May? When do we stop watering (BR-09)? | Stage decision + reflection (LO-4) |
| **R5: Harvest (G3)** | by 18 Jun 2027 | Did we meet the objectives? What does n = 1 allow us to say, and what not? | Results reflection with limitations (LO-7) |
| **R6: Final (G4)** | by 25 Jun 2027 | How did we grow? What was our impact? Was the money well used? What should next year change (including the funding calendar, e.g. EkoCzynni)? | Final reflection + spending report + lessons learned (LO-1, LO-6) |

---

## 8. Assumptions and Open Questions

- **A-G-01:** "≥ 30% improvement" means a relative gain in the matched-pairs mean (for example 4.0 → ≥ 5.2). The alternative would be ≥ +2.4 points (OQ-G-01).
- **A-G-02 *(revised)*:** Two classes of about 15–24 children each (about 30–48 in total). Percentages are based on the W1 group lists.
- **A-G-03 *(revised)*:** The yield target (≥ 2.1 kg) uses the low end of 0.3–0.5 kg per pot × 7. Indoor yields vary, so the minimum focuses on honest, complete recording.
- **A-G-04:** The MYP 1–2 teacher feedback form (5 questions, rated poor / fair / good / very good) is ready before W1.
- **A-G-05:** SDG targets come from the UN 2030 Agenda. The SA outcomes are the seven in *MYP: From principles into practice*. Check the wording in the school's MYP guide.
- **A-G-06:** Family report-backs are voluntary.
- **A-G-07 *(new)*:** "Source types" means distinct kinds of support: parents' council, loan, in-kind donation, school sale, crowdfunding, participatory budget, programme prize. Prize money that arrives after 15 Jan does not count for GF.
- **A-G-08 *(new)*:** The lighting objective (O-12) is about equal and reliable light, not maximum light. A smaller lamp (BR-14 step 7) still meets O-12 if all setups shrink equally.
- **OQ-G-01:** Should the quiz target be a relative gain or percentage points?
- **OQ-G-02:** Should there be a public Demonstration (newsletter, exhibition table)?
- **OQ-11:** Can W2 be open to parents or donors (to thank them), given the 15 m² room? A joint session would need the large room (OQ-17).
- The shared open questions (OQ-02, 02b, 03, 04, 05, 09, 10, 12–20) are in `requirements.md` §11.

---

## 9. Validation Status (re-run for v1.3)

| Check | Result | Notes |
|---|---|---|
| Completeness | PASS | Every AP goal and action has an objective. New design elements are covered: lighting and controllers (O-12), the printed robot and robot lamp (O-5), the cost-sheet budget and the about 800 PLN funding target (O-11). The SA mapping includes electronics, programming and 3D printing. Both global contexts and SDGs 2/4/9/12 are mapped. |
| Consistency | PASS | Matches `requirements.md` and `action-architecture.md` v1.3 and `cost-sheet.md`: two builds + robot station, about 14 W per pot, 06:00–20:00, 2 controllers, cap 800 pending, target about 800, about 137 kWh, printing by 29 Jan, G1 26 Feb (robot + lighting), W1/W2 as in v1.2. |
| Clarity | PASS | Every objective has a number, a minimum, a method and a date (O-12: ≥ 95% of days ±5 min, ≥ 70% lux, ≤ 45 °C). |
| Conflicts | PASS | O-12's "equal light" is consistent with BR-14 step 7 (proportional shrink, A-G-08). The 800 PLN target is pending approval, and the O-11 minimum covers a refusal. Late prize money is excluded from GF. The n = 1 robot is a demonstration. |
| Dependencies | PASS | O-1 → DEP-02. O-11 → DEP-04, 13, 14, 15. O-2/O-5/O-12 → G1, G2, DEP-05, 06, 12, 16. O-9 → DEP-11. |
| Testability | PASS | Every metric in §6 has a source and a time, including the new lighting, printing and energy metrics. |
