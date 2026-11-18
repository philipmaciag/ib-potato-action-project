# Requirements: Potato-Growing Service as Action Project

**Project title (from the Action Proposal):** Educating children about food security and sustainable farming through a semester-long potato-growing project.
**Type:** IB MYP Service as Action (SA), planned by students and supervised by a teacher.
**Location / setup:** **indoors**, in a classroom of about 15 m² at a school in Poland (Europe/Warsaw). 6 pots on one table or wheeled trolley, under an LED grow light.
**Period:** December 2026 to June 2027 (7 months).
**Version:** 1.1, 18 Nov 2026 (revised after the teacher's decisions; see the Change Log).
**Related documents:** `action-architecture.md` (how the project is organised), `goals.md` (aims, SMART objectives, IB mapping), `workshop-plan.md` (detailed session plans, written separately), `research-guide.md` (research topics and sources, written separately).

> **How to read this document.** Every requirement has an ID (for example `REQ-F-09`) and an **acceptance criterion**, which is the check that proves it was met. "Must" = required for success. "Should" = strongly wanted. "Could" = stretch or optional. IDs marked *(retired)* are kept so the numbering stays stable.

### Change Log v1.0 → v1.1
| Change | Affected IDs |
|---|---|
| Moved from outdoor grow bags (10–12) to **6 indoor 10 L pots** on one table (3 robot, 3 children) | REQ-F-09, F-10, F-14, F-20, CON-05, A-04, A-09 |
| **Frost protection** replaced by **indoor environment** (LED grow light, temperature). Frost rule BR-02 becomes a temperature rule. | REQ-F-13, BR-02, RSK-03 |
| Robot redesigned: **servo arm sweeping 180°** over 3 pots in an arc. Waters the soil, never the leaves. Covers weekends and holidays. | REQ-F-15…18 |
| Robot deadline moved from 31 Mar to **26 Feb 2027**. Planting moved to **1–12 Mar 2027**. Harvest moved to **1–11 Jun 2027** (buffer to 18 Jun). | REQ-F-14, F-16, F-09, BR-03 |
| A **stage-based watering schedule** is now shared by children and robot | REQ-F-11, F-17, BR-09 (new) |
| New: **monthly care-team rotation** with one-page **handover sheets** | REQ-F-32 (new), BR-11 (new) |
| New: **every child chits a tuber**. The best 6 go into the class pots and the rest go home. | REQ-F-07, F-33 (new) |
| New: **plant-health care** (aphids, fungus gnats, overwatering) and **peek windows** | REQ-F-31 (new), BR-12 (new) |
| New: **classroom space and housekeeping** NFR. Electrical rule updated for the mains-powered grow light. | REQ-NF-13 (new), REQ-NF-03 |
| Budget recalculated (fewer pots, plus light, timer and servo) | §8, CON-04, A-05 |
| Rain, frost and covered-spot assumptions removed. Holiday watering is now decided by a rule. | old OQ-01 and OQ-06 resolved, RSK-06 repurposed |
| Workshop detail moved to `workshop-plan.md`. Research detail moved to `research-guide.md`. | §1, action-architecture §4 |

---

## 1. Problem Statement

MYP 1–2 students (ages 11–13) mostly see food as something that comes from a shop. Few have planted, cared for and harvested a crop. They also don't know how a staple crop like the potato connects to **food security**, meaning whether people can reliably get enough food. The students' Action Proposal states the need as *"practical knowledge regarding the growth of potatoes, how to grow your own food"*, because *"in the near future growing our own food could be useful."*

The project's answer is a series of workshops from December to June. In them, the children grow potatoes **indoors in clear-sided pots**, so they can actually see the tubers form. They **compare their own care with a watering robot** built by the student group. That comparison is the *Scientific and Technical Innovation* element. Children care for the plants in rotating monthly teams. Every child also chits their own seed potato, and those not chosen for the class pots go home to be planted with family.

**Why it matters:** the potato is one of the world's most important food crops and a traditional staple in Poland. The students check the exact facts and sources in `research-guide.md` (A-10). Growing it teaches food security, sustainability and the scientific method in a concrete way that children can see and touch.

---

## 2. Stakeholders and Actors

| ID | Actor | Role / goals | Interest |
|----|-------|--------------|----------|
| ACT-01 | **Student group** (project owners; assumed 4 students, A-01) | Plan and run the workshops, build the robot, coordinate care teams, collect data, keep the process journal, present | Meet the SA learning outcomes and deliver real benefit |
| ACT-02 | **Supervising teacher** (SA supervisor) | Approve plans, budget and safety. Be present at sessions. Sign off consent and publication. | Safety, quality, IB compliance |
| ACT-03 | **MYP 1–2 students** (beneficiaries; 20–25 children in **care teams of 4–5**) | Take part in workshops. Chit their own tuber. Care for group C pots in their team's month. Log and hand over. Do the quizzes. Give feedback. | Learn how to grow food, have fun, see results |
| ACT-04 | **MYP 1–2 teachers** | Give lesson time. Supervise the care team's 5–10 min visits. Give feedback on sessions. | Lesson time used well, children safe and engaged |
| ACT-05 | **Specialist** (optional) | Recorded interview. Optionally review the growing plan. | Share expertise |
| ACT-06 | **Parents / guardians** | Give or refuse photo and publication consent. Plant the take-home tuber with their child (optional). Receive the safety note. | Child safety, privacy, family involvement |
| ACT-07 | **School leadership / MYP coordinator / caretaker** | Approve budget, classroom space and use of the mains socket. Approve online publication. | Reputation, safety, curriculum fit |
| ACT-08 | **Next year's SA group** | Receive the handover pack | Continuity |

---

## 3. Scope

### 3.1 In Scope
1. Six workshops (30–40 min each) for MYP 1–2 students, December 2026 to June 2027. Session detail is in `workshop-plan.md`.
2. An **indoor growing system**: 6 clear 10 L pots wrapped in removable black paper, 1 certified seed tuber each, on one table of about 100 × 70 cm (or a wheeled trolley), with drip trays, a plastic mat and one LED grow light bar on a timer.
3. A sprouting experiment (January). **Every child chits a seed tuber** (February) and keeps a weekly sprout log. The best 6 tubers are planted in class. **The others go home** with a parent planting and safety guide.
4. A low-voltage **watering robot** with a servo-driven arm sweeping 180° over the 3 robot pots (group R).
5. **Monthly rotating care teams** of 4–5 children for the 3 children's pots (group C), with a one-page **handover sheet** between teams. If there are 24 or more children, a separate data team (Team 6) works all season.
6. A **comparison experiment**: children's care vs robot care, measuring plant height, soil moisture, water used, tubers seen through the peek windows, and harvest mass.
7. Assessment tools: an 8-question pre/post quiz, a pre/post survey and session feedback.
8. A **specialist interview** (stretch goal), published only with consent and approval.
9. A harvest event (June), the student group's final SA presentation, a process journal, reflections, and a handover pack for next year.

### 3.2 Out of Scope
- Outdoor growing at school (beds, grow bags, polytunnel). Weather, rain and frost management at school.
- Cooking or eating the harvest at school. Taking it home is allowed only if the school approves (OQ-04).
- More than 6 class pots, or crops other than potatoes (a possible extension for next year).
- Robot internet or Wi-Fi connection. Any robot part running on mains voltage.
- Planting the take-home tubers *at* school, and checking or supervising home growing. Families report back only if they want to.
- Statistically conclusive claims. With 3 pots per group this is a **teaching experiment**.
- Care during the summer holidays. Everything ends by 25 June 2027.

### 3.3 Glossary (unified terms)
| Term | Meaning |
|---|---|
| **Group R** | The 3 pots watered only by the robot (R1–R3) |
| **Group C** | The 3 pots watered only by the children's care teams (C1–C3) |
| **Care team** | 4–5 MYP 1–2 children responsible for group C during one calendar month (Team 1 = Feb … Team 5 = Jun) |
| **Data team** | Team 6, only if the cohort has 24 or more children. Records the weekly comparison data for all 6 pots. |
| **Handover sheet** | One-page sheet passed from one care team to the next (watering log summary, heights, problems, tips) |
| **Handover pack** | The end-of-project folder passed to *next year's* SA group (REQ-F-30). Not the same as a handover sheet. |
| **Stage volume** | The amount of water per pot per watering for the current growth stage (BR-09 table) |
| **Dry test** | Children: finger 2–3 cm into the soil feels dry. Robot: sensor reading below the calibrated threshold. Same rule, different "sensor". |
| **Peek window** | The clear pot wall, shown by briefly removing the black paper wrap |
| **W1–W6** | The six workshops |
| **G0–G4** | Project gates (milestones), see `action-architecture.md` §5 |

---

## 4. Functional Requirements

### 4.1 Workshops and Learning Activities

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-01 | Must | The student group delivers **6 workshops** of **30–40 minutes** each to the same MYP 1–2 cohort: W1 Dec, W2 Jan, W3 Feb (chitting), W4 early Mar (planting), W5 May (care, earthing up, measuring, peek), W6 Jun (harvest). Topics and timings are in `workshop-plan.md`. | Attendance register for 6 dated sessions. Each lasted 30–40 min (start and end recorded). |
| REQ-F-02 | Must | Each workshop has a written lesson plan (objective, timings, materials, safety notes, roles), approved by the supervising teacher **at least 5 school days** before the session. | 6 lesson plans with approval dates at least 5 school days before each session |
| REQ-F-03 | Must | Each workshop is **interactive**: at least 1 hands-on or game activity, and active time of at least 50% of the session. | The lesson plan's timed blocks show at least 50% active time. The teacher's session check confirms it. |
| REQ-F-04 | Must | A **knowledge quiz** of exactly **8 questions** (1 point each, max 8) is given at the start of W1 (pre) and in W6 (post), with identical questions. Children use personal codes, not names. | Pre and post data exist. A matched-pairs table is produced (REQ-NF-11). |
| REQ-F-05 | Should | A **pre-survey** (W1) and **post-survey** (W6), each with at most 5 questions on a 1–5 smiley scale, on interest in and confidence about growing food | Both collected. Mean per question reported. |
| REQ-F-06 | Must | **Sprouting experiment** (W2, January) with at least 2 conditions (for example light vs dark). Children predict, then observe for at least 3 weeks. | Set up in W2. At least 3 dated observations per condition. Discussed in W3. |
| REQ-F-07 | Must | **Chitting** (W3, starting 1–12 Feb 2027): **every child present gets 1 labelled certified seed tuber** and chits it in an egg box in a light, cool place (about 10–15 °C) for **4–6 weeks**. Care Team 1 keeps the **weekly sprout log** for all tubers (number of sprouts, longest sprout in mm). There are **at least 4 weekly entries** before planting. | At least 90% of children present at W3 have a labelled tuber. Sprout log has 4 or more weekly entries. |
| REQ-F-08 | Must | **Two-way learning**: every workshop ends with a 2–3 min feedback activity. There are **at least 2 documented changes** to later sessions or care routines that came from children's feedback, questions or handover sheets. | Feedback collected in 6 of 6 sessions. The change log shows 2 or more changes, each with its trigger. |

### 4.2 Indoor Growing System

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-09 | Must | **Exactly 6 pots** of **10 L** (about 25 cm diameter × 25 cm tall) made of **clear plastic with drainage holes**, each wrapped in removable black paper. Each pot stands in its own drip tray, on a plastic mat on one table of about 100 × 70 cm (or a wheeled trolley). The **soil mix** is about 70% universal potting compost, about 20% perlite or coarse sand, and about 10% organic compost or slow-release fertiliser. All pots use the same mix from one batch. Each pot is first filled to about 12–15 cm, then **1 chitted tuber** is planted about 10 cm deep, sprouts up. Children plant during **W4, 1–12 March 2027**. | Planting record: pot ID, group (R/C), tuber code, tuber mass (g), date, planting team. All 6 pots planted between 1 and 12 Mar 2027. |
| REQ-F-10 | Must | Seed tubers are **certified seed potatoes** of **one** early or very early variety (**'Vineta' or 'Impresja'**, both in the COBORU variety list; one variety only, so variety is not an extra variable), bought **by 29 Jan 2027**. Quantity: 1 per child + at least 6 spares (about 30 tubers, about 1.5–2 kg). Supermarket potatoes are allowed **only** in the sprouting experiment. | Receipt or label showing the variety and certification, dated on or before 29 Jan 2027. Count ≥ cohort size + 6. |
| REQ-F-11 | Must | Group C is watered **only** by the month's **care team**. The team makes **2–3 visits per school week** of **5–10 min** each. At each visit they do the dry test, and if it is dry they give the **stage volume** (BR-09) to the soil, never the leaves. They empty the drip trays 30 min later (a team member or MYP 1–2 teacher does this). Every visit is logged: date, pot, dry yes/no, ml given, initials or code. | The watering log covers at least 80% of the planned visits from planting until watering stops. Every entry has a date and ml (0 if not dry). |
| REQ-F-12 | Must | **Earthing up** (adding compost mix around the stems so only the top leaves show) happens **2–3 times**, each time when the stems have grown about **15 cm** above the soil, until the pot is full to about 2 cm below the rim. The first earthing up is done by Team 3 in April. | Earthing-up log shows 2 or more entries per pot. No tuber visible at the soil surface at harvest without a logged action. |
| REQ-F-13 | Must | **Indoor environment** (replaces frost protection). (a) **One LED grow light bar**, full-spectrum white, long enough to cover all 6 pots (bar about 90–120 cm, or as the light check in (d) allows). It hangs **40–60 cm above the plant tops** and is raised as the plants grow (plants reach about 80–100 cm including the pot). (b) A **plug-in timer** runs it **12–14 h/day** (not longer: in LED studies long days delayed tuber formation in some potato types; see research-guide.md, Topic 2). (c) The table is **at least 1 m from radiators** and kept at **15–20 °C**. Room temperature is read and logged on **every care visit** with a min/max thermometer. (d) **Light check** at planting and monthly: phone lux reading at each pot's soil level. The weakest pot reaches **at least 70% of the strongest**; if not, the light is adjusted. | Timer setting photo. Light height log (weekly). Temperature log. Monthly light check sheet with all pots within 70%. |
| REQ-F-14 | Must | **Harvest** in **W6, 1–11 June 2027**, with a buffer to 18 June. Watering stops **10–14 days before** the harvest date (BR-09). For each pot, record the total tuber mass (g, scale with 5 g resolution or better), the number of tubers, and the number of green or damaged tubers. Green tubers are thrown away (REQ-NF-01). Expected yield is about **0.3–0.5 kg per pot**. | Harvest table complete for 6 of 6 pots, including any 0 g pot. Harvest date between 1 and 18 June 2027. |
| REQ-F-31 | Must | **Plant-health care** on every care visit: check for aphids (undersides of leaves) at least **weekly**. Let the topsoil dry 2–3 cm between waterings to avoid fungus gnats. Water never left standing in trays for more than 30 min. Yellow sticky traps may be used. No chemical pesticides. Any problem is written on the handover sheet. | The care log has a weekly "pest check: yes/no + notes" entry. Any pest found has a logged action (wipe or rinse leaves, trap). |
| REQ-F-32 | Must | **Care-team rotation**: children are split into **teams of 4–5** (Team 1–5; Team 6 = data team if the cohort has 24 or more children). Each team owns one month: **Feb Team 1** (chitting + sprout log), **Mar Team 2** (planting + first watering), **Apr Team 3** (watering + first earthing up), **May Team 4** (earthing up + height measuring), **Jun Team 5** (harvest, weighing, presenting). At the end of its month, each team fills a **one-page handover sheet** (water given, heights, problems, tips) and hands it to the next team in a 5 min handover meeting. Every child belongs to exactly one team. | Team list covering 100% of the cohort. **4 handover sheets** (Feb→Mar, Mar→Apr, Apr→May, May→Jun), each dated within 3 school days of the month change. |
| REQ-F-33 | Should | **Take-home tubers**: at W4 the **best 6** chitted tubers are chosen for the class pots, using the published rule in BR-13. **All other children's tubers go home** in a labelled paper bag with a **one-page parent guide**. The guide says: keep chitting in a light, cool place; plant in a pot indoors or outside **after mid-April**; follow the solanine safety rules (REQ-NF-01); optionally send a photo or drawing of the harvest by 25 June 2027 (consent applies). Each child whose tuber was chosen may take a spare tuber home instead. | Take-home list: number of tubers sent home (≥ cohort − 6) and number of guides handed out. Count of families who report back. |

### 4.3 Watering Robot

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-15 | Must | The group builds a **watering robot**: a **fixed column** with a **servo-driven arm** that **sweeps 180°** over the **3 group R pots arranged in an arc** (arm reach about 30 cm). It uses a micro:bit or Arduino-compatible controller, at least 1 **capacitive soil-moisture sensor** (target: 1 per R pot), a **5 V mini submersible pump** in a **5–10 L lidded reservoir**, and **silicone tubing** to a **nozzle just above the pot rim**, pointing at the soil. **Control rule:** at least every 60 min, read moisture. If a pot is "dry", move the arm to that pot and pump that pot's stage volume. Each pot is watered at most once per 24 h. With only 1 sensor, the sensor pot's reading decides for all 3 pots, and the design must declare this. The robot uses **at most 85 × 45 cm** of the table. | Wiring diagram, code listing and photo are in the journal. Demo: a dry test pot triggers arm movement and pumping, and a wet pot does not. Footprint measured at 85 × 45 cm or less. |
| REQ-F-16 | Must | **"Working" by 26 Feb 2027** (end of February) means it passes a **bench test of at least 7 consecutive days** on 3 test pots. That requires: (a) **at least 3 correct triggers**; (b) **0 false triggers**; (c) the arm reaches each pot position with water landing **inside the pot rim in 10 of 10 test runs**; (d) **0 drops on leaves** (tested with a leafy test plant or paper "leaves" at 10 cm above the soil); (e) no leaks onto the electronics; (f) the power source lasts at least 7 days, or a swap routine is defined. | Bench-test log signed by the supervising teacher on or before 26 Feb 2027 |
| REQ-F-17 | Must | The robot's watering is **recorded**: the code counts runs per pot. A student reads the counter **every school day**, and also on the first school day after any weekend or holiday. Water volume = runs × calibrated ml per run per pot. The **stage volume setting** is updated on the same day the stage changes (BR-09), and this is logged. | Robot log covers at least 90% of school days from planting to the watering stop. Calibration (3 runs per pot, mean ml) in the journal. Stage changes logged. |
| REQ-F-18 | Must | Accuracy: each R pot gets within **±20%** of its target stage volume per run (measured with a jug, 3 runs per pot). **0 ml lands outside the pots or trays** (checked with a dry paper towel on the table during the test). | Distribution and spill test recorded before planting (by 26 Feb), and re-checked after any hardware change |
| REQ-F-19 | Should | In W4 the robot is **explained to the children** as an "if–then" rule card (sensor → decision → arm → pump), compared with the children's own dry test. Children predict which group will grow better. | W4 plan includes an explainer of at least 5 min. Predictions tally recorded. |
| REQ-F-34 | Must | **Holiday and weekend cover**: the robot runs continuously, including weekends and breaks (for example Easter 25–30 Mar 2027). On the last school day before any break of 2 or more days, the reservoir is filled to full. The reservoir must hold at least **1.5 × the expected robot water use** for that break. | Reservoir log shows a "filled before break" entry for every break of 2 days or more. The first-day-back reading shows no empty-reservoir event. |

### 4.4 Comparison Experiment (Children vs Robot)

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-20 | Must | **Fair test design:** the 6 chosen tubers (all one variety, 40–60 g) are sorted by mass into **3 pairs** of similar mass. In each pair, a **coin toss** decides which tuber goes to group R and which to group C. Both groups have the same pot type, soil batch, planting depth, stage volumes (BR-09), dry-test logic and light (REQ-F-13 d). **Differences on purpose:** who checks and how often (robot: at least hourly, all week; children: 2–3 times per school week), and who the carer is (robot: always the same; children: a different team each month). | Assignment record with pair masses and coin-toss results. Light check sheet. |
| REQ-F-21 | Must | **Weekly measurements** from emergence to harvest, for every pot: height of the tallest stem (cm), soil moisture (same sensor model or handheld meter, same depth), water given that week (ml, from the logs), and room temperature (min/max). In addition, **monthly from May**: tubers visible through the peek window (count), with a peek of 2 min or less (BR-12). Recorded by the data team (Team 6) or, if there is no Team 6, by the current care team with the data lead. | Data sheet with a reading for every pot for every week from emergence until harvest, with "missing" written where there is none. At least 1 peek count per pot in May. |
| REQ-F-22 | Must | **Analysis:** for each group, mean height per week, total water used (L), mean yield per pot (g), and **water productivity (g of potatoes per L of water)**. A note on how each care team followed the schedule (percentage of planned visits done). At least 2 charts. A conclusion naming at least 2 limitations (for example 3 pots per group, team changes, position differences). | Analysis and charts in the journal. Conclusion lists 2 or more limitations. |
| REQ-F-23 | Must | Results are **presented to the children** in W6 by Team 5 with the student group, in a child-friendly way. At least 1 discussion question is used, for example "Is the robot a better gardener? What happened when the team changed?" | W6 slides or poster include the results. Discussion question recorded. |

### 4.5 Specialist Interview (Stretch)

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-24 | Could | Record a **10–20 min interview** with a specialist, using at least 6 prepared questions, at least 2 of them from the MYP 1–2 children | Question list (children's questions marked) + recording |
| REQ-F-25 | Could | **Publish** it online by **31 May 2027**, only with the specialist's signed consent, approval from the teacher and school, and subtitles or a transcript. No minors appear without publication consent. | Consent + approval + URL + subtitle or transcript file |

### 4.6 Presentation, Evidence and Handover

| ID | Priority | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-F-26 | Must | **Harvest celebration** (part of W6): Team 5 weighs the harvest live and records it on a results poster. Every child gets a "potato grower" certificate. | Poster or photo (consent rules apply). Certificates for all W6 attendees. |
| REQ-F-27 | Must | **Final SA presentation** by the student group by **25 June 2027** (or the school's earlier SA deadline): need, actions, data (quiz, harvest, robot comparison, team rotation), reflection, SA outcomes | Delivered on a recorded date. Deck stored. |
| REQ-F-28 | Must | **Process journal / evidence log**: at least 1 entry per month per member (Dec–Jun), plus all plans, logs, handover sheets, data, photos (consent rules apply) and receipts | 7 or more monthly entries per member. Evidence index complete (`action-architecture.md` §6). |
| REQ-F-29 | Must | **Group reflection after each session**, written within **3 school days** | 6 or more dated reflections, each on time |
| REQ-F-30 | Should | **Handover pack** for next year's group by 25 June 2027: lesson plans, quiz with key, robot code, wiring and parts list, data and handover-sheet templates, lessons learned. The robot, light and pots are stored labelled. | Pack in a shared school folder. Inventory of stored equipment. |

---

## 5. Non-Functional Requirements

| ID | Category | Requirement | Acceptance criterion |
|----|----------|-------------|----------------------|
| REQ-NF-01 | **Safety: solanine / food** | Potato **leaves, stems, flowers, berries and green tubers contain solanine and must never be eaten**. This is briefed at W2, W3, W4, W5 and W6, shown on a poster at the table, and printed in the take-home parent guide. Nothing from the plants is eaten at school. | Briefing in each relevant lesson plan. Poster photo. Parent guide approved. 0 incidents. |
| REQ-NF-02 | **Safety: hygiene** | Nitrile (latex-free) gloves are offered for all soil work. **Handwashing with soap** happens after touching soil, fertiliser or plants. Fertiliser is mixed into the soil only by the student group or adults, before children handle the mix. | Handwashing step in plans and care-visit card. Teacher check. |
| REQ-NF-03 | **Safety: electrical** | **Robot:** at most 6 V DC (5 V pump, 5 V servo, controller) from a USB power bank or a certified (CE) 5 V USB adapter. Electronics in a closed, splash-proof box **above the reservoir water level**, with a drip loop on every cable. **Grow light:** the **only mains (230 V) device**. It must be CE-marked, plugged via a CE plug-in timer into a wall socket (RCD-protected if available) **at least 1 m from the reservoir and trays, or above them**. No extension leads on the floor. The supervising teacher or caretaker inspects everything before first use and after any change. Children never handle powered electronics or plugs. | Signed inspection checklist before W4. Photos of the enclosure, cable routing and socket. 0 incidents. |
| REQ-NF-04 | **Safety: supervision, handling, load** | An adult is present for **100%** of workshops and care visits. During workshops there is **at least 1 helper per 6 children**. Only child-safe tools are used. A full pot (about 7–8 kg) is **not lifted by children**, and pots are moved only by adults or by 2 group members together. The table or trolley must be rated for **at least 80 kg** (6 pots at about 45–50 kg + reservoir up to 10 kg + robot + trays). Trolley wheels are locked while in use. | Register. Helper ratio in the plans. Table or trolley load rating recorded. |
| REQ-NF-05 | **Age-appropriateness (11–13)** | Short sentences, pictures, and a glossary (tuber, chitting, solanine, sensor, servo, fair test, earthing up). Activity blocks of **at most 10 min**. Care-visit card with **at most 5 picture steps**. Quiz checked by an MYP 1–2 teacher. | Teacher sign-off on the quiz, the care card and 1 worksheet |
| REQ-NF-06 | **Time** | Workshops of 30–40 min, on dates agreed at least 2 weeks in advance. Care visits of **5–10 min, 2–3 times per school week**, done only by the month's care team. Each child is busy with care for about one month. Student group workload is about 2 h per member per week on average. | Calendar agreed by 4 Dec 2026. Visit durations checked in March. Hours tally in the journal. |
| REQ-NF-07 | **Budget** | Total spending at most **800 PLN** (A-05 updated; see §8), approved before any purchase. Every purchase has a receipt. Borrow or reuse before buying. | Budget sheet + receipts. Total ≤ approved amount. |
| REQ-NF-08 | **Consent and data protection (GDPR / RODO)** | Photos and video only of children with image consent. Publication needs explicit publication consent. Quiz data uses codes and is stored only in the school account. The code list is handed to the teacher at the end. Photos sent from home by families are used only with consent. | Consent list checked before each session with photos. 0 breaches. |
| REQ-NF-09 | **Inclusion** | Every child is in exactly one care team and has a hands-on role in every workshop (rotating roles: waterer, measurer, recorder, pest checker). Key sheets, the care card and the parent guide are in **English and Polish**. Allergy and needs check with the MYP 1–2 teachers before W1. Table-height work for children with mobility needs. Children whose tuber is not chosen still get the take-home pack (REQ-F-33). | Team list, role rota, bilingual sheets, needs check record |
| REQ-NF-10 | **Sustainability of the project itself** | Peat-free or low-peat compost where it costs at most 1.5 × standard compost. Pots, trays, light, timer and robot are reused next year. Leftover compost goes to earthing up, then to families or the school garden. Spent soil is composted. Water use is measured (REQ-F-22). LED (not other lamp types) and a timer limit energy use. | Purchase list with reasons. End-of-project inventory. |
| REQ-NF-11 | **Data quality** | Same instrument, method and depth every week (height: soil surface to the tip of the tallest stem; moisture: same depth). Quiz analysis uses **matched pairs only**. Missing data is written as "missing", never guessed. Every handover sheet uses the same template. | Protocol card. No blank cells. Same handover template used 4 of 4 times. |
| REQ-NF-12 | **Accessibility of outputs** | Video subtitles or a transcript. Slides with at least 24 pt text and colour-blind-safe charts. | Checked before publication or presentation |
| REQ-NF-13 | **Classroom space and housekeeping** *(new)* | The whole setup stays on **one table of about 100 × 70 cm** (or a trolley of the same size), plus the light stand or hanger. The reservoir may sit on a lower trolley shelf or under the table. Nothing blocks doors, escape routes or walkways (at least 80 cm clear). Cables run off the floor. Drip tray under every pot, and a plastic mat under all of them. A spill cloth is kept by the table. The grow light is mounted or shielded so it does not shine into seated pupils' eyes. Plants are supported with stakes or rings so foliage (40–50 cm spread) stays out of the robot arm's path and the walkway. | Photo of the setup with the clear route marked. Weekly care card has "floor dry / cables off floor / arm path clear" ticks. |

---

## 6. Business Rules (project rules)

- **BR-01:** Leaves, stems, flowers, berries and green tubers are never eaten, tasted, or taken home as food.
- **BR-02 (revised, temperature):** If the logged room temperature is above 25 °C on 2 or more consecutive care visits, then the setup is moved away from the heat source or sunny window, or the room is ventilated, and the action is logged. Above about 25 °C few tubers form. If it is below 12 °C, the teacher is told and the setup is moved to a warmer spot.
- **BR-03:** If the robot is not "working" (REQ-F-16) by **26 Feb 2027**, these fallbacks are used in order. (1) **Static fallback:** the same controller, sensor and pump, but fixed tubes from a T-manifold to each R pot, with no arm. It is still automatic and must pass REQ-F-16 tests (a, b, d, e, f) within 5 school days. (2) **Algorithm-manual:** a group member applies the robot's exact rule by hand every school day, logged as "algorithm-manual". The weekend and holiday cover is then lost, and this is reported as a limitation. The comparison continues, and the change is reported honestly.
- **BR-04:** If the robot fails after planting, group R is watered by algorithm-manual **on the same school day it is noticed**. Downtime days are recorded.
- **BR-05:** A child without image consent is not photographed but takes full part.
- **BR-06:** If the pre-quiz mean is above 6.15 / 8, the quiz target becomes "post mean ≥ 7.0 / 8".
- **BR-07:** A cancelled workshop is rescheduled within 10 school days, or merged into the next one, and the change is logged.
- **BR-08:** Nothing is published online without the teacher's written approval and the consent required by REQ-NF-08.
- **BR-09 (new, watering schedule; same for children and robot; per 10 L pot; only if the dry test says "dry"; soil only):**

  | Stage | Approx. period | Stage volume | Max. frequency |
  |---|---|---|---|
  | Just planted (weeks 1–2) | early–mid March | 0.3 L | once per week |
  | Leaf growth | late March–April | 0.5 L | every 2–3 days |
  | Flowering / tuber formation (**most critical**) | May | 0.5–0.75 L (0.75 L if dry within 2 days) | every 2 days |
  | Leaves yellowing | late May–early June | reduce to 0.3 L, once per week | then **stop 10–14 days before harvest** |

  Expected use: about 1–2 L per pot per week at peak, about 20–25 L per pot per season (about 150 L for 6 pots). **The stage changes for both groups on the same day.** The data lead decides it from the plants (first flower buds = flowering stage; more than 50% of the leaves yellow = yellowing stage) and logs it. **Harvest date = the watering stop + 10–14 days.** If the leaves are still green on 28 May 2027, watering stops on 28 May anyway, so that harvest happens by 11 June (latest 18 June).
- **BR-10 (new, breaks for group C):** On the last school day before a break of 3 or more days, the care team does a visit and gives the full stage volume if the dry test says dry. If a break is longer than the stage's maximum interval **plus 2 days** during the leaf-growth or flowering stages (for example the Corpus Christi long weekend, 27–30 May 2027), a group member or the teacher does **one bridging visit** on a day the school is open, if there is one, using the same rule and logged as "adult". If no such day exists, the gap is logged as a known limitation. Robot pots are covered by REQ-F-34.
- **BR-11 (new):** A new care team starts only after it has received the handover sheet. If a sheet is missing, the data lead writes it from the logs within 2 school days, and the gap is logged as a finding of the experiment.
- **BR-12 (new, peek windows):** The black paper is removed **only** during an observed peek of **2 minutes or less**, **at most once per week per pot**, and is put back straight away. Light turns tubers green, which produces solanine.
- **BR-13 (new, choosing the best 6):** At W4 the chitted tubers are ranked by a published rule: (1) firm, no rot or mould; (2) 40–60 g; (3) 2–5 strong, short (5–25 mm) dark sprouts; (4) if still tied, draw lots. The rule is shown to the children **before** selection, at W3. Selection is anonymous (by tuber code).

---

## 7. Constraints

| ID | Constraint |
|----|-----------|
| CON-01 | **Indoor conditions:** short winter daylight means the LED grow light is required. Classroom heating and radiators can push temperatures above 25 °C, and sunny windows in May–June can too. Ideal is 15–20 °C. |
| CON-02 | **School calendar:** Christmas break (about 23 Dec–1 Jan). **Winter holidays (2 weeks, mid-January to end of February, depending on the voivodeship)** may overlap with W2, W3, chitting and the robot gate. Easter break (about 25–30 Mar 2027). 1 and 3 May. Corpus Christi (27 May 2027). Last school day **25 June 2027**. |
| CON-03 | **Crop biology:** very early varieties need about 10–12 weeks (indoors, allow up to about 14) from planting to an early harvest. Planting 1–12 Mar gives harvest 1–11 Jun. Chitting takes 4–6 weeks before that. Plants reach about 80–100 cm including the pot, with a 40–50 cm leaf spread. The 3 main failure causes are too little light, overwatering, and drying out during tuber formation. |
| CON-04 | **Budget:** at most 800 PLN (A-05). |
| CON-05 | **Space:** classroom about 15 m². One table about 100 × 70 cm (or a trolley), of which the robot zone is at most 85 × 45 cm. The load is about 60–70 kg when everything is full. A wall socket for the light. Water from a tap in or near the classroom (about 150 L over the season, carried in 5 L bottles or cans). |
| CON-06 | **Time:** 6 workshops of 30–40 min. Care visits of 5–10 min, 2–3 times a week, for the current team only. |
| CON-07 | **IB:** the project must be student-initiated and show the IPARD stages (Investigation, Preparation, Action, Reflection, Demonstration) and the SA learning outcomes. |
| CON-08 | **Law and policy:** GDPR / RODO, the school image policy, and school health and safety rules for electrical equipment in classrooms. |

---

## 8. Indicative Budget (to be confirmed, see OQ-02)

| Item | Qty | Est. cost (PLN) |
|------|-----|-----------------|
| Clear plastic 10 L pots or containers (drilled for drainage) | 6 | 70 |
| Black paper or card for the wraps + clips | — | 10 |
| Drip trays (about 28 cm) | 6 | 35 |
| Plastic table mat | 1 | 25 |
| Universal potting compost, 50 L (peat-free if within REQ-NF-10) | 2 | 70 |
| Perlite (10 L) or coarse sand | 1 | 25 |
| Organic or slow-release potato fertiliser | 1 | 20 |
| Certified seed potatoes, one variety (about 2 kg, about 30 tubers) | — | 35 |
| **LED grow light bar** (full-spectrum, 90–120 cm, with adjustable hangers) | 1 | 140 |
| **Plug-in timer** (CE) | 1 | 25 |
| Light stand or hanging frame (or borrow a lab stand / use a shelf) | 1 | 0–50 |
| Microcontroller (micro:bit or Arduino; **borrow** from school) | 1 | 0 (100 if bought) |
| **Servo** (metal gear, 5 V, for a 30 cm arm) | 1 (+1 spare) | 50 |
| Capacitive soil-moisture sensors | 3 (+1 spare) | 40 |
| 5 V mini submersible pump (+1 spare) + MOSFET/relay module + silicone tubing + nozzle | 1 set | 60 |
| Column and arm material (wood, aluminium strip, or 3D-printed at school) | — | 30 |
| Splash-proof electronics box | 1 | 25 |
| Power bank or CE 5 V adapter (**borrow** if possible) | 1 | 0–30 |
| Lidded 5–10 L water reservoir | 1 | 20 |
| Min/max thermometer, ruler, measuring jug, labels (scale **borrowed**) | — | 40 |
| Gloves, printing (care cards, handover sheets, parent guides, certificates), paper bags, stakes or rings, sticky traps | — | 55 |
| **Total** | | **≈ 775 if the controller, scale, lab stand and power bank are borrowed (≈ 855 if the stand and power bank are bought) → cap 800; ≈ 730 without spares** |

**Descope order if over budget:** spare servo/pump/sensor (about −45) → peat-free to standard compost (about −15) → cheaper light bar of the same length (about −40) → interview costs (stretch).

---

## 9. Dependencies

| ID | Depends on | Needed by | What "delivered" means (contract) | If it fails |
|----|-----------|-----------|-----------------------------|-------------|
| DEP-01 | Supervising teacher approves the plan, budget and safety | 4 Dec 2026 | Signed approval | W1 slips to January; W1 and W2 merged |
| DEP-02 | MYP 1–2 teachers give 6 slots + care-visit time | 4 Dec 2026 | Dates in the shared calendar, and teams formed by W2 | Lunchtime club slot |
| DEP-03 | School approves the classroom spot, the table or trolley (rated ≥ 80 kg), and use of the wall socket for the light | 12 Feb 2027 | Named room and spot. Caretaker OK for the socket. | Another room with a socket. A borrowed lab trolley. |
| DEP-04 | Funding available | 15 Jan 2027 | Amount confirmed | Descope order (§8) |
| DEP-05 | Certified seed potatoes on sale | 29 Jan 2027 | About 30 tubers bought and stored cool (4–8 °C), dark | Order online. Any certified very early variety. If late, chitting starts by 12 Feb at the latest (still 4 weeks before planting on 12 Mar). |
| DEP-06 | Robot parts delivered | 15 Jan 2027 (order by 8 Jan) | All items on the parts list received | Second supplier. School stock. Static fallback design (BR-03). |
| DEP-07 | Parental consent forms | Before W1 | Consent list from the MYP 1–2 teacher | Hands and plants only in photos |
| DEP-08 | Specialist available | 30 Apr 2027 | Date confirmed | Stretch goal dropped |
| DEP-09 | Stable room temperature (heating, sun) | Mar–Jun 2027 | 15–20 °C at the table | BR-02 |
| DEP-10 | Water access | Mar–Jun 2027 | Tap in or near the classroom | Group members bring water in 5 L bottles |
| DEP-11 *(new)* | Cohort split into care teams | W2 (Jan 2027) | Team list (Team 1–5, plus Team 6 if 24+ children) agreed with the MYP 1–2 teacher | Group forms the teams at W3 |
| DEP-12 *(new)* | LED light and timer bought and inspected | 26 Feb 2027 | Light working on its timer before planting | Borrow a lab grow light. Delay planting to 12 Mar at the latest. |

---

## 10. Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|----|------|-----------|--------|-----------|-------|
| RSK-01 | Robot not working by 26 Feb (the servo arm is harder and the time is shorter) | Medium–High | High | Order parts by 8 Jan. Build a static version first, then add the arm. Weekly progress check. Fallbacks in BR-03. | Robot lead |
| RSK-02 | Robot fails during growing (battery, servo, pump clog, sensor) | Medium | Medium | Daily check. Spare servo, pump and sensor. Inline filter. BR-04. | Robot lead |
| RSK-03 *(revised)* | **Too little light**: leggy, weak plants and few tubers | Medium | High | Grow light 12–14 h on a timer. Raised weekly to stay 40–60 cm above the plant tops. Monthly light check (REQ-F-13 d). | Growing lead |
| RSK-04 | Harvest not ready by 11 June | Medium | Medium | Very early variety, chitting, March planting, fixed watering stop (BR-09). Buffer to 18 June. A small yield is still a valid result. | Growing lead |
| RSK-05 | Care visits missed, or handover between teams lost | High | Medium | Visit rota with named back-ups. Group checks twice a week. BR-11. Gaps are a finding of the experiment, not a failure. | Workshop lead |
| RSK-06 *(revised)* | **Unequal conditions across the table** (light, heat, position: R pots in an arc vs C pots in a row) hide the care effect | Medium | Medium | Monthly light check, with the weakest pot at least 70% of the strongest. Temperature log. Positions recorded, and discussed as a limitation. | Data lead |
| RSK-07 | Pests and disease: aphids, fungus gnats, blight (wet leaves) | Medium | Medium | REQ-F-31. Nozzle waters soil only (REQ-F-16 d). Let the top 2–3 cm dry. No standing water. | Growing lead |
| RSK-08 | Electrical or water incident (mains light near water, wet robot) | Low | High | REQ-NF-03. Inspection. Socket away from or above the water. Spill test REQ-F-18. | Supervising teacher |
| RSK-09 | Child eats plant parts, at school or at home | Low | High | REQ-NF-01 briefings, poster, parent guide | Supervising teacher |
| RSK-10 | Sessions cancelled, or winter holidays clash with W2/W3 | Medium | Medium | BR-07. Calendar checked against the voivodeship winter holiday dates by 4 Dec. | Workshop lead |
| RSK-11 | Group member unavailable | Medium | Medium | Back-up roles. Shared files. | Whole group |
| RSK-12 | Quiz ceiling effect | Low–Medium | Low | Pilot the quiz. BR-06. | Data lead |
| RSK-13 | Budget overrun | Medium | Medium | Borrow first. Approval before buying. Descope order (§8). | Treasurer role |
| RSK-14 *(new)* | **Overwatering**: root or tuber rot, fungus gnats | Medium | High | Dry test before every watering. Stage volumes. Trays emptied after 30 min. Drainage holes checked at set-up. | Growing lead |
| RSK-15 *(new)* | **Drying out during tuber formation** (May, especially group C over long weekends) | Medium | High | 3 visits a week in May. BR-10 bridging visit. The robot covers group R. | Workshop lead |
| RSK-16 *(new)* | **Overheating above 25 °C** (radiator, sunny window in May–June) | Medium | High | At least 1 m from radiators. BR-02. Blind or shade in June. | Growing lead |
| RSK-17 *(new)* | **Space, mess and trip hazards** in a 15 m² room (spills, overhanging leaves, cables, overloaded table) | Medium | Medium | REQ-NF-13, REQ-NF-04 (load ≥ 80 kg). Stakes and rings. Spill cloth. Weekly housekeeping tick. | Supervising teacher |
| RSK-18 *(new)* | **Robot arm snags leaves or stems** as plants grow, so it waters the wrong spot or damages plants | Medium | Medium | Plant supports. Slow servo speed. Weekly arm-path check. Nozzle aimed at the rim side, away from the stems. | Robot lead |
| RSK-19 *(new)* | Children whose tuber is not chosen are disappointed | Medium | Low | Fair, published rule (BR-13). Every child takes a tuber home. Credit on the class poster for all tubers. | Workshop lead |

---

## 11. Assumptions and Open Questions

### Assumptions
- **A-01:** The student group has 4 members (MYP 4/5), each spending about 2 h a week on average.
- **A-02:** One cohort of 20–25 MYP 1–2 children takes part in all workshops, split into teams of 4–5. With 24 or more children, Team 6 is the data team.
- **A-03:** The Polish state school calendar applies. The last school day is 25 June 2027. The voivodeship winter holiday dates are confirmed by 4 Dec 2026.
- **A-04 (revised):** The classroom (about 15 m²) has a spot for the table that is at least 1 m from radiators, has at least 80 cm of free walkway, has a wall socket within cable reach, and has a water tap nearby.
- **A-05 (revised):** The budget is at most 800 PLN (raised from 600 because of the grow light, timer and servo). The school lends the micro:bit or Arduino and the kitchen scale, and ideally a lab stand and a power bank.
- **A-06:** The school has a GDPR / RODO-compliant consent form, and the MYP 1–2 teachers know each child's status.
- **A-07:** English is the language of instruction. Polish versions support children and parents.
- **A-08:** The caretaker or a physics, design or IT teacher can inspect the electrics.
- **A-09 (revised):** All 6 class pots use **one** variety ('Vineta' or 'Impresja', whichever certified seed is available first). Take-home tubers are the same variety.
- **A-10:** The workshop facts (Andean origin, global importance, history) are checked against at least 2 reliable sources listed in `research-guide.md`.
- **A-11 (new):** Watering volumes and frequencies in BR-09 are starting values from the teacher. They may be adjusted once in agreement with the teacher, if a dry test repeatedly disagrees. Any change applies to **both** groups on the same day.
- **A-12 (new):** The robot zone (85 × 45 cm) and the 3 group C pots fit on the 100 × 70 cm table, with the drip trays possibly overhanging slightly. Otherwise the C pots go on a second shelf or trolley of the same height under the same light (see OQ-07).

### Resolved since v1.0
- ~~OQ-01 covered spot / rain~~: **resolved.** The setup is indoors, so there is no rain or frost.
- ~~OQ-06 holiday watering~~: **resolved.** The robot covers group R at weekends and in holidays (REQ-F-34). Group C follows BR-10.

### Open Questions (for the supervising teacher)
- **OQ-02:** What is the exact budget and its source? Is 800 PLN acceptable? Can the school lend a controller, scale, lab stand and power bank?
- **OQ-03:** Who is the specialist?
- **OQ-04:** May the class harvest go home (with the safety note), or is it composted?
- **OQ-05:** Is the SA deadline earlier than 25 June?
- **OQ-07 (new):** Does the 100 × 70 cm table really fit robot zone + 3 C pots + 6 trays (C trays may overhang by about 3 cm), or should a two-level trolley be used?
- **OQ-08 (new):** When are the winter holidays for this voivodeship in 2027? This affects W2, W3, chitting start and the robot gate on 26 Feb.
- **OQ-09 (new):** Does school health and safety policy allow a mains grow light on a timer to run unattended overnight and at weekends? If not, the timer window must fit school hours plus a CE "smart" timer, and the light hours are reduced; this changes REQ-F-13.
- **OQ-10 (new):** Is the school open (staff present) on Friday 28 May 2027, for the BR-10 bridging visit?

---

## 12. Validation Status (6 quality checks, re-run for v1.1)

| Check | Result | Issues found in this revision → how they were resolved |
|-------|--------|-----------------------------|
| **Completeness** | PASS | Added the missing flows for the new setup: team rotation and handovers (F-32), take-home tubers (F-33), holiday cover (F-34), plant health (F-31), light and temperature (F-13), housekeeping (NF-13), the watering-stop → harvest rule (BR-09). Every AP action still maps to at least 1 requirement. Every new failure mode has a risk entry (RSK-14…19). |
| **Consistency** | PASS | All "grow bag / 10–12 bags / frost / rain / 31 Mar / 6–16 Apr / 14–18 Jun" references removed. Unified terms in §3.3. "Handover sheet" (team → team) is kept separate from "handover pack" (to next year). Dates match across all three documents: robot 26 Feb, planting 1–12 Mar, harvest 1–11 Jun (buffer to 18 Jun). |
| **Clarity** | PASS | New items are quantified: 10 L pots, 70/20/10 mix, 12–14 h light at 40–60 cm, 15–20 °C, more than 25 °C rule, stage volumes, 5–10 min × 2–3 per week, ±20%, 0 drops on leaves, 70% light uniformity, 80 kg load, peek ≤ 2 min. |
| **Conflicts** | PASS (resolved) | (1) **No-mains rule vs mains grow light**: NF-03 now limits the *robot* to ≤ 6 V DC and allows exactly one inspected, CE-marked mains device away from water. (2) **Watering stop 2 weeks before harvest vs May being the critical stage**: the stop is triggered by yellowing, with a hard stop on 28 May (BR-09). (3) **3 pots per group vs 2 varieties**: one variety only (F-10, A-09). (4) **Peek windows vs green tubers**: BR-12. (5) **Take-home planting in March vs Polish frost**: the guide says plant outdoors after mid-April (F-33). (6) **One light bar vs equal light**: the 70% uniformity check (F-13 d). (7) **Budget 600 vs new light and servo**: cap raised to 800 with a descope order (open for confirmation, OQ-02). (8) **Table size vs plant spread and arm path**: NF-13 supports, A-12 and OQ-07. |
| **Dependencies** | PASS | DEP-03, 05, 06 re-dated. DEP-11 (teams) and DEP-12 (light) added. Each has a deadline, a contract and a fallback. |
| **Testability** | PASS | Every REQ-F and REQ-NF, including the new ones, has an observable acceptance criterion linked to evidence in `action-architecture.md` §6 and §8. |
