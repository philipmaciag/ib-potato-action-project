# Action Architecture: Potato-Growing Service as Action Project

**Purpose:** this document shows *how* the project is organised: its building blocks, who does what, how sessions and care teams flow, the timeline, how evidence is collected, and what happens when things go wrong. Every part traces back to `requirements.md`.
**Version:** 1.1, 18 Nov 2026 (indoor setup, servo-arm robot, care-team rotation).
**Detail lives elsewhere:** full session plans are in **`workshop-plan.md`**, and research topics and sources are in **`research-guide.md`**. Both are written separately and this document refers to them at summary level only.

### Change Log v1.0 → v1.1
- Growing system: 12 outdoor grow bags → **6 indoor clear 10 L pots** on one 100 × 70 cm table under an LED grow light (§2, §2.2).
- Robot: manifold design → **fixed column + servo arm sweeping 180°** over 3 pots in an arc (§2.1). Gate G1 moved to **26 Feb 2027**.
- New components: **C-09 care-team rotation and handover sheets** and **C-10 take-home tubers**.
- Session flow cut to summary level (§4), with details in `workshop-plan.md`. Team rotation added (§4.2).
- Timeline re-planned: planting **1–12 Mar**, harvest **1–11 Jun** (buffer to 18 Jun) (§5).
- Failure handling updated for indoor risks (light, overwatering, heat, spills, arm snagging) (§7). Frost and rain removed.

---

## 1. Big Picture

```
  INVESTIGATION (Nov–Dec)  research (research-guide.md), quiz design, robot design
            |
  PREPARATION (Dec–Feb)    lesson plans (workshop-plan.md), materials, robot build + bench test (G1: 26 Feb)
            |
  +---------+-------------------+-----------------------------+
  |                             |                             |
 WORKSHOPS W1–W6        INDOOR GROWING SYSTEM            WATERING ROBOT (servo arm)
 (whole cohort)         6 clear pots: C1–C3 + R1–R3      waters R1–R3, 7 days a week
  |                     LED light 12–14 h, 15–20 °C            |
  |                             |                             |
  |             CARE TEAMS (Team 1–5, monthly) --handover sheets--> next team
  |                             |                             |
  +------------> COMPARISON EXPERIMENT (weekly data; Team 6 / data lead) <--+
                                |
        ASSESSMENT (quiz, surveys, feedback)   TAKE-HOME TUBERS (families)
                                |
          INTERVIEW (stretch)   HARVEST + PRESENTATION (Jun)
                                |
      EVIDENCE / PROCESS JOURNAL + REFLECTION + HANDOVER PACK (next year)
```

The five IB service-learning stages (IPARD) run through the whole project. Reflection happens after every session and at every gate.

---

## 2. Components

| ID | Component | What it is | Inputs | Outputs | Requirements |
|----|-----------|-----------|--------|---------|--------------|
| C-01 | **Workshops** | 6 interactive sessions (W1–W6), 30–40 min each. Detail in `workshop-plan.md`. | Lesson plans, materials, time slots | Attendance, worksheets, feedback | REQ-F-01…08, NF-04…06, NF-09 |
| C-02 | **Indoor growing system** | 6 clear 10 L pots in black paper wraps, drip trays, mat, 60 L soil mix (70/20/10), LED grow light bar on a 12–14 h timer, min/max thermometer, plant supports, on a 100 × 70 cm table or trolley | Certified seed tubers, compost, perlite, fertiliser, light, water | Plants, planting/earthing-up/light/temperature/pest logs, harvest | REQ-F-09…14, F-31, NF-01…04, NF-10, NF-13 |
| C-03 | **Watering robot** | Fixed column + servo arm (180°, reach about 30 cm) + capacitive sensor(s) + 5 V pump in a 5–10 L reservoir + silicone tubing + rim-level nozzle. Controller is a micro:bit or Arduino. Electronics boxed above the water level. | Parts, code, calibration, stage volumes | Automatic watering of R1–R3, run counter, bench-test log | REQ-F-15…19, F-34, NF-03 |
| C-04 | **Comparison experiment** | Fair test, group C vs group R, with tubers paired by mass and assigned by coin toss | Assignment, protocol card, weekly readings, logs | Data sheet, charts, water productivity, conclusion with limitations | REQ-F-20…23, NF-11 |
| C-05 | **Assessment tools** | 8-question pre/post quiz, 5-question smiley survey, exit feedback | Quiz + key, child codes | Matched-pairs table, survey means, change log | REQ-F-04, F-05, F-08, NF-05, NF-08 |
| C-06 | **Specialist interview** (stretch) | 10–20 min recorded, subtitled, published only with consent | Contact, questions (2 or more from children), consent | Recording, transcript, URL | REQ-F-24, F-25, NF-12 |
| C-07 | **Presentation** | (a) W6 harvest celebration, led by Team 5. (b) The group's final SA presentation. | Harvest data, analysis, reflections | Results poster, certificates, slide deck | REQ-F-26, F-27 |
| C-08 | **Evidence / process journal** | Shared folder, journals, evidence index, handover pack for next year | Everything | Journal, reflections, handover pack | REQ-F-28…30 |
| C-09 | **Care-team rotation** *(new)* | Teams of 4–5 children, one per month (Team 1 Feb … Team 5 Jun; Team 6 = data team if 24+ children). A visit card, a visit rota and a one-page **handover sheet** template. | Team list, visit rota, BR-09 schedule, care card | Watering/pest logs, 4 handover sheets, notes on how well each team followed the schedule | REQ-F-11, F-12, F-31, F-32, BR-10, BR-11 |
| C-10 | **Take-home tubers** *(new)* | Every child chits a tuber. The best 6 go into class pots (BR-13), and the rest go home with a bilingual parent guide. | About 30 certified tubers, egg boxes, labels, parent guide | Take-home list, family report-backs (optional, with consent) | REQ-F-07, F-33, NF-01, NF-09 |

### 2.1 Robot Design (reference; students may improve it)

```
   [Power bank / CE 5 V adapter] ──> [micro:bit/Arduino in splash-proof box, mounted on the column, ABOVE the water level]
                                         │                │                        │
                                   reads sensors     drives servo            switches pump (MOSFET/relay)
                                         │                │                        │
                 [cap. sensor in R1/R2/R3]   [servo at top of column → 30 cm arm]   [5 V pump in 5–10 L lidded reservoir
                                                          │                          (lower trolley shelf / under table)]
                                                          └── silicone tube along the arm ──> nozzle at rim height, aimed at the soil
```

- **Arm positions:** 3 fixed angles (for example 30°, 90°, 150°), each calibrated so the nozzle sits **just above the pot rim on the column side**, about 5 cm or more from the stems. The servo moves slowly (about 2 s per sweep) to avoid snagging leaves.
- **Control rule** (the same logic as the children's finger test): at least every 60 min → read each R pot's sensor → if below `THRESHOLD` and that pot has not been watered in the last 24 h → move the arm → pump `T_stage` seconds → add 1 to that pot's counter → move the arm to the park position (0°).
- **Stage volumes** come from BR-09 (0.3 / 0.5 / 0.5–0.75 L, then reduce and stop). `T_stage` is recalibrated with a jug at each stage change (3 runs per pot, mean recorded) (REQ-F-17, F-18).
- **Calibration of `THRESHOLD`:** sensor reading in a pot whose top 2–3 cm feels just dry by the finger test. This makes the robot and the children use the **same definition of "dry"**.
- **Safety:** ≤ 6 V DC only. Electronics box above the water. Drip loops. No mains on the robot side. Inspected before W4 (REQ-NF-03).
- **Fallbacks:** static T-manifold (no arm) → algorithm-manual (BR-03, BR-04).

### 2.2 Table Layout (100 × 70 cm; example)

```
        ◄──────────────────────── 100 cm ────────────────────────►
   ▲   ┌───────────────────────────────────────────────┬─────────┐
   │   │                  [R2]                           │ light   │
   │   │        [R1]       │        [R3]                 │ stand / │
 45 cm │            \      │      /      ROBOT ZONE      │ cable   │
   │   │              ( column + servo )  ≤ 85 × 45 cm   │ side    │
   ▼   │  (back edge)    box on column                   │ (15 cm) │
       ├─────────────────────────────────────────────────┴─────────┤
 25 cm │      [C1]              [C2]              [C3]              │  ◄ children side (front, faces the room)
       └───────────────────────────────────────────────────────────┘
        Reservoir: lower trolley shelf / under the table (pump lifts about 0.5–1 m).
        LED bar (90–120 cm) hangs centrally along the long axis, 40–60 cm above the plant tops.
```

- The R pots sit in an arc of about 30 cm radius around the column, and the C pots in a row on the front strip. **Positions are fixed by the robot design.** The difference is checked by the monthly light check (REQ-F-13 d) and listed as a limitation.
- The C trays (about 28 cm) may overhang the 25 cm strip by about 3 cm. If the teacher prefers, the C pots go on a second trolley of the same height under the same light (A-12, OQ-07).
- Stakes or rings keep the leaves (40–50 cm spread) out of the arm path and the walkway (REQ-NF-13).

---

## 3. Roles and RACI

### 3.1 Student group roles (assumed 4; each has a back-up)

| Role | Main tasks | Back-up |
|------|-----------|---------|
| **Workshop & team lead** | Lesson plans with `workshop-plan.md`, sessions, care-team rota, handover meetings, children's feedback, parent guide | Data lead |
| **Robot lead** | Robot design, build, code, bench test, calibration, daily robot check, reservoir | Growing lead |
| **Growing lead** | Seed tubers, soil mix, light and timer, temperature, earthing up, pests, plant supports, housekeeping | Robot lead |
| **Data & evidence lead** (also treasurer) | Quiz, surveys, weekly data (with Team 6), stage-change decisions (BR-09), analysis, budget, evidence index, consent list | Workshop & team lead |

### 3.2 RACI matrix

R = Responsible, A = Accountable (exactly one per row), C = Consulted, I = Informed.

| Activity | Student group | Supervising teacher | MYP 1–2 teachers | MYP 1–2 students | Specialist | Parents |
|---|---|---|---|---|---|---|
| Research & requirements | **R** | **A** | C | — | C | — |
| Session calendar & team list | **R** | **A** | C | I | — | — |
| Lesson plans W1–W6 | **R** | **A** | C | — | — | — |
| Running workshops | **R** | **A** (present) | C | participants (feedback = C) | — | — |
| Quiz & survey design | **R** | **A** | C (age check) | — | — | — |
| Budget & purchasing | **R** | **A** | — | — | — | — |
| Consent forms & list | C | **A** | **R** | — | — | **R** (sign) |
| Chitting & sprout log (Feb) | C (set up, check) | I | **A** | **R** (all chit; Team 1 logs) | — | — |
| Choosing the best 6 (BR-13) | **R** | **A** | C | C (see the rule, draw lots) | — | — |
| Take-home tubers & parent guide | **R** | **A** (approves guide) | C (hands out) | **R** (take home) | — | **R** (optional planting) / I |
| Set-up: table, light, timer, electrics inspection | **R** | **A** | I | — | — | — |
| Group C care visits (Mar–Jun) | **R** (rota, back-up, bridging visits) | I | **A** (supervises) | **R** (care team of the month) | — | — |
| Handover sheets & meetings | **R** (organise) | I | **A** | **R** (outgoing → incoming team) | — | — |
| Robot build & bench test | **R** | **A** (safety sign-off) | — | I | — | — |
| Robot daily check & reservoir | **R** | **A** | — | I | — | — |
| Stage changes (BR-09) | **R** (data lead) | **A** | I | I (on the care card) | — | — |
| Weekly measurements | **R** | **A** | I | **R** (Team 6 or the month's team) | — | — |
| Harvest & weighing | **R** | **A** | C | **R** (Team 5 leads, all attend) | — | I |
| Data analysis & conclusion | **R** | **A** | — | C (W6 discussion) | — | — |
| Specialist interview | **R** | **A** (publication) | — | C (questions) | **R** (interviewee) | — |
| Harvest celebration | **R** | **A** | C | **R** (Team 5 presents) | I | I |
| Final SA presentation | **R** | **A** | I | I | I | — |
| Process journal & reflections | **R** | **A** (reviews) | — | — | — | — |
| Handover pack (next year) | **R** | **A** | I | — | — | — |

---

## 4. Session and Care Flow (summary; full plans in `workshop-plan.md`)

Every workshop follows the same pattern: safety briefing (2 min) → hook → hands-on blocks (≤ 10 min each) → exit feedback (2–3 min) → handwashing. A group reflection follows within 3 school days.

### 4.1 Workshops

| # | Target window | Theme | Key inputs | Key outputs | Reqs |
|---|---|---|---|---|---|
| **W1** | 7–18 Dec 2026 | Where does food come from? Food security. Potato origins. | Quiz, survey, codes, map game | Baseline quiz and survey, feedback | F-01…05, F-08 |
| **W2** | 11–22 Jan 2027 (outside winter holidays) | Inside a potato. Tubers vs seeds. Solanine. Sprouting experiment. **Teams formed.** | Potatoes, egg boxes, observation sheets, team list | Experiment running, predictions, teams | F-06, F-32, NF-01 |
| **W3** | 1–12 Feb 2027 | Waking up the potatoes: **every child chits a labelled tuber**. Sprout-log demo. Selection rule shown (BR-13). Robot prototype demo, finger test vs sensor, and children's predictions (details in workshop-plan.md). | About 30 certified tubers, egg boxes, labels, scale | All tubers chitting. Team 1 starts the sprout log. | F-07, F-10, F-33 |
| **W4** | 1–12 Mar 2027 | **Planting day**: choose the best 6, mass-pairing + coin toss, plant, robot explainer, predictions. Take-home packs handed out. | Chitted tubers, pots, soil mix, inspected light and robot, parent guide | Planting and assignment record, predictions, take-home list. Team 2 starts. | F-09, F-15…20, F-33, NF-03 |
| **W5** | 10–21 May 2027 | Caring and earthing up: earth up, measuring station, **peek window** tuber count, mid-point chart, pest hunt, interview questions | Soil mix, rulers, sensor or meter, data sheet | Earthing-up log, data rows, peek counts, interim chart | F-12, F-21, F-24, F-31 |
| **W6** | 1–11 Jun 2027 (buffer to 18 Jun) | **Harvest and celebration**, led by Team 5: weigh and count, results "who won and why", post-quiz and survey, certificates | Scale, harvest table, poster, post-quiz, certificates | Harvest table (6 of 6 pots), post-quiz, discussion notes | F-04, F-05, F-14, F-22, F-23, F-26 |

### 4.2 Care-team rotation (C-09)

| Month | Team | Main jobs | Visits | Ends with |
|---|---|---|---|---|
| **Feb** | Team 1 | Weekly sprout log for all tubers. Check the egg boxes are in light and cool (10–15 °C). | 1–2 per week | Handover sheet 1 (sprout data, problems) → Team 2 |
| **Mar** | Team 2 | Plant (W4) and first watering (0.3 L once a week, then 0.5 L from leaf growth). Light-height and temperature log. Pre-Easter visit (BR-10). | 2–3 per school week | Handover sheet 2 → Team 3 |
| **Apr** | Team 3 | Watering (0.5 L every 2–3 days if dry). **First earthing up** at about 15 cm. Aphid check. | 2–3 per school week | Handover sheet 3 → Team 4 |
| **May** | Team 4 | Watering at the **critical stage** (0.5–0.75 L every 2 days if dry). Earthing up 2–3. **Height measuring.** Visit before the long weekend (BR-10). | 3 per school week | Handover sheet 4 → Team 5 |
| **Jun** | Team 5 | Watering reduced or stopped (BR-09). **Harvest, weighing, presenting** in W6. | as needed (1–2 per week) | Results poster |
| **Feb–Jun** | Team 6 (if 24+ children) | Weekly comparison data for all 6 pots, read from the robot counter and the C logs | 1 per week | Data sheet for W6 |

**Care-visit card (≤ 5 picture steps):** (1) Wash hands. Read and write down the thermometer. (2) Finger test on each C pot, 2–3 cm deep. (3) If dry, pour the stage volume onto the soil (not the leaves). Write it in the log. (4) Look under 3 leaves for aphids. Check the floor is dry and the cables are off the floor. (5) Empty the trays 30 min later (teacher or a team member). Wash hands.

**Handover sheet template (1 page):** team #, month, dates of visits, total water per pot (L), latest height per pot (cm), problems seen (pests, yellow leaves, dry soil, missed visits), "one tip for the next team", signatures or codes. Every team uses the same template (REQ-NF-11).

### 4.3 Daily and weekly routines (student group)

| Routine | Frequency | Who | Output |
|---|---|---|---|
| Robot check (counters, reservoir, arm path, leaks) | every school day + first day after a break | Robot lead / back-up | Robot log |
| Reservoir fill before breaks of 2+ days | before each break | Robot lead | Reservoir log (REQ-F-34) |
| Light height adjust (40–60 cm above the tops) | weekly | Growing lead | Light log |
| Light uniformity check | at planting + monthly | Growing lead + data lead | Light check sheet |
| Back-up check on the C care log | 2 times a week | Workshop & team lead | Notes, back-up visits |
| Stage-change decision | when a trigger is seen (BR-09) | Data lead | Stage log, robot `T_stage` updated |
| Weekly measurements | weekly from emergence | Team 6 or the month's team + data lead | Data sheet |
| Group reflection | ≤ 3 school days after each workshop | Whole group | Reflection |

---

## 5. Timeline, December 2026 to June 2027

| Month | Student group | Children | Gates / milestones |
|---|---|---|---|
| **Nov 2026** | Requirements. Research plan (`research-guide.md`). Budget. Consent check. Quiz pilot. Winter-holiday dates checked. | — | **G0:** plan + budget approved **by 4 Dec** |
| **Dec 2026** | W1 plan. Robot design (column, servo, sensors). Parts list. **Order parts by 8 Jan.** | **W1** (7–18 Dec) | Baseline collected |
| **Jan 2027** | Parts arrive (15 Jan). **Build the static version first, then add the arm.** Funding confirmed (15 Jan). **Seed tubers bought by 29 Jan.** W2 and W3 plans. | **W2** (11–22 Jan). Teams formed. Sprouting experiment. | Static robot running on a test pot |
| **Feb 2027** | Arm + calibration. **7-day bench test.** Buy pots, soil, light and timer. Mix the soil (adults/group). Space approval (12 Feb). Electrical inspection. W4 plan. | **W3** (1–12 Feb): everyone chits. Team 1 sprout log. | **G1: robot "working" by 26 Feb** (or BR-03 fallback declared). Light working (DEP-12). |
| **Mar 2027** | Set-up finished. Robot on R1–R3. Light and temperature logs. Reservoir filled before Easter (about 25–30 Mar). | **W4 planting** (1–12 Mar). Team 2 care. Take-home tubers go home. | **G2:** 6 pots planted **by 12 Mar** |
| **Apr 2027** | Daily robot check. Weekly data. Stage change → leaf growth. Specialist contact (stretch). | Team 3 care + 1st earthing up | — |
| **May 2027** | Stage change → flowering. Interim analysis. Bridging visit plan for 27–30 May (BR-10). Interview published by 31 May (stretch). **Watering stop decision by 28 May at the latest.** | **W5** (10–21 May). Team 4 care, earthing up, measuring. | Interview (stretch) |
| **Jun 2027** | Final analysis (water productivity, team adherence). Slides. Handover pack. Final SA presentation. Equipment stored. | **W6 harvest** (1–11 Jun, buffer to 18 Jun). Team 5 presents. | **G3:** harvest data complete **by 18 Jun**. **G4:** presentation + handover pack **by 25 Jun**. |

Critical path: **parts (8 Jan) → static robot (Jan) → arm + bench test (G1 26 Feb) → planting (G2 12 Mar)**, in parallel with **seed tubers (29 Jan) → chitting (from 1–12 Feb, 4–6 weeks) → planting**. If the winter holidays fall in late February, the bench test runs during the holiday at school (with teacher agreement), or G1 moves to the last school day before the holiday (OQ-08).

---

## 6. Evidence Flow

```
 Source                         -->  Record                                  -->  Folder              -->  Used for
 ------------------------------------------------------------------------------------------------------------------------
 Workshops W1–W6                -->  attendance, timings, plans              -->  /01_sessions/Wn/    -->  F-01…03, O-1
 Quiz / survey                  -->  coded sheets                            -->  /02_assessment/     -->  O-3
 Exit feedback, handover sheets -->  notes, change log                       -->  /01_sessions/ + /11_teams/ --> F-08, O-8
 Chitting / sprout log / BR-13  -->  sprout log, selection sheet, take-home list --> /03_growing/     -->  F-07, F-33, O-10
 Set-up                         -->  inspection checklist, light/timer photos, load rating --> /03_growing/ --> NF-03, NF-04, NF-13
 Care visits                    -->  watering log, pest check, temperature   -->  /11_teams/Team n/   -->  F-11, F-31, O-9
 Environment                    -->  light height, light check, temperature  -->  /03_growing/        -->  F-13, BR-02
 Robot                          -->  bench test, calibration, daily counter, reservoir log --> /04_robot/ --> F-15…18, F-34, O-5
 Weekly measurements, peeks     -->  data sheet                              -->  /05_experiment/     -->  F-21, F-22
 Harvest                        -->  harvest table                           -->  /05_experiment/     -->  F-14, O-4
 Interview                      -->  consent, recording, subtitles, URL      -->  /06_interview/      -->  O-6
 Photos / video, family photos  -->  media + consent check                   -->  /07_media/          -->  presentation
 Reflections & journal          -->  dated entries                           -->  /08_journal/        -->  O-7
 Receipts                       -->  budget sheet                            -->  /09_budget/         -->  NF-07
 All                            -->  handover pack                           -->  /10_handover/       -->  F-30
```

**Rules:** file names start with a date in `YYYY-MM-DD` format. Children are identified by codes only. Media are stored only after a consent check. The data lead updates the evidence index monthly.

---

## 7. Failure Handling

| Failure | How we detect it | Immediate action | Fallback / recovery | Reqs / rules |
|---|---|---|---|---|
| Robot not working by 26 Feb | Bench-test log at G1 | Declare the fallback | Static manifold (5 school days) → algorithm-manual. Keep improving the arm, and switch back only after a new 7-day test. | BR-03, F-16 |
| Robot stops after planting | Counter unchanged while soil is dry. Reservoir level unchanged. | Algorithm-manual watering the same day | Swap the spare servo, pump or sensor. Re-test on a test pot. Record downtime. | BR-04, F-17 |
| Arm snags leaves or misses the pot | Daily check. Wet table or paper towel. | Park the arm and water by hand (algorithm-manual) | Tie back the leaves. Re-calibrate the angles. Repeat spill test F-18. | RSK-18, NF-13 |
| Reservoir empty after a break | First-day-back reading | Refill. Water dry R pots by the rule. | Bigger reservoir, or a bridging refill next time | F-34 |
| Leak or water near electronics or socket | Daily check | Unplug the light, disconnect the robot, dry everything | Re-inspect before restarting | NF-03 |
| Leggy, pale plants (too little light) | Weekly height/colour notes. Light check below 70%. | Lower the light to 40 cm above the tops. Check the timer runs 12–14 h. | Re-centre the bar or add reflective card. Log it as a limitation. | F-13, RSK-03 |
| Room above 25 °C | Temperature log (2 visits) | Move away from the heat or sun, ventilate | Blind or shade in June | BR-02, RSK-16 |
| Overwatering (soggy soil, gnats, wilting with wet soil) | Dry test, gnats seen | Skip watering until the top 2–3 cm is dry. Empty trays. | Yellow sticky trap. Check the drainage holes. | RSK-14, F-31 |
| Drying out in May (C pots) | Care log gap, wilting | Water the stage volume at once (back-up) | 3 visits a week. BR-10 bridging visit. | RSK-15 |
| Aphids | Weekly check | Wipe or rinse the leaves (gloves). Log it. | Repeat checks every 3 days until clear | F-31 |
| Care visit or handover missed | Log vs rota. Missing sheet. | Group back-up visit | BR-11. The data lead writes the sheet from the logs. Logged as a finding. | RSK-05 |
| Session cancelled / winter holiday clash | Calendar | Reschedule within 10 school days | Merge into the next session | BR-07 |
| Seed tubers late | 29 Jan check | Order online | Start chitting by 12 Feb at the latest | DEP-05 |
| Very small / zero yield | Harvest | Record honestly | Analysis explains why | F-14, F-22 |
| Specialist unavailable | By 30 Apr | Drop the stretch goal | Children's questions answered in W6 | DEP-08 |
| Group member unavailable | Absence | Back-up role takes over | Shared files | RSK-11 |
| No consent for a child | Consent list | Do not photograph them | Hands and plants only | BR-05 |

---

## 8. Traceability Matrix

| Requirement | Component | When | Evidence |
|---|---|---|---|
| REQ-F-01…03 | C-01 | W1–W6 | Register, timings, approved plans (`workshop-plan.md`) |
| REQ-F-04, F-05 | C-05 | W1, W6 | Coded sheets |
| REQ-F-06 | C-01, C-02 | W2→W3 | Observation sheets |
| REQ-F-07 | C-02, C-09, C-10 | W3 → planting | Tuber list, sprout log |
| REQ-F-08 | C-01, C-05, C-09 | W1–W6 | Feedback, handover sheets, change log |
| REQ-F-09, F-10 | C-02 | W4; tubers by 29 Jan | Planting record, receipt |
| REQ-F-11 | C-02, C-09 | Mar–Jun | Rota, watering log |
| REQ-F-12 | C-02, C-09 | Apr–May (W5) | Earthing-up log |
| REQ-F-13 | C-02 | Weekly / monthly from W4 | Timer photo, light and temperature logs, light check |
| REQ-F-14 | C-02, C-04 | W6 | Harvest table |
| REQ-F-15, F-16 | C-03 | Dec–26 Feb | Diagram, code, bench test, sign-off |
| REQ-F-17, F-18 | C-03 | Feb (calibration), Mar–Jun | Calibration, spill test, robot log |
| REQ-F-19 | C-03, C-01 | W4 | Predictions tally |
| REQ-F-20 | C-04 | W4 | Pair masses + coin tosses |
| REQ-F-21 | C-04, C-09 | Weekly; peeks from May | Data sheet |
| REQ-F-22, F-23 | C-04, C-07 | June; W6 | Analysis, charts, slides |
| REQ-F-24, F-25 | C-06 | By 31 May | Consent, recording, URL |
| REQ-F-26, F-27 | C-07 | W6; by 25 Jun | Poster, certificates, deck |
| REQ-F-28, F-29 | C-08 | Monthly; after each session | Journal, reflections |
| REQ-F-30 | C-08 | By 25 Jun | Handover pack, inventory |
| REQ-F-31 | C-02, C-09 | Every visit | Pest checks in the care log |
| REQ-F-32 | C-09 | Feb–Jun | Team list, 4 handover sheets |
| REQ-F-33 | C-10 | W3–W4 | Take-home list, parent guide |
| REQ-F-34 | C-03 | Every break of 2+ days | Reservoir log |
| REQ-NF-01, NF-02 | C-01, C-02, C-10 | W2–W6, every visit | Plans, poster, care card, parent guide |
| REQ-NF-03 | C-02, C-03 | Before W4 | Inspection checklist |
| REQ-NF-04 | C-01, C-02 | All sessions; set-up | Register, load rating |
| REQ-NF-05 | C-01, C-05, C-09 | Before W1 / W3 | Sign-off on quiz, care card |
| REQ-NF-06 | C-01, C-09 | Calendar by 4 Dec | Calendar, visit timings |
| REQ-NF-07 | C-08 | Ongoing | Budget + receipts |
| REQ-NF-08 | C-05, C-06, C-08, C-10 | Ongoing | Consent list |
| REQ-NF-09 | C-01, C-09, C-10 | Before W1; ongoing | Team list, bilingual sheets |
| REQ-NF-10 | C-02, C-03 | Purchasing; June | Purchase list, inventory |
| REQ-NF-11 | C-04, C-05, C-09 | Ongoing | Protocol card, templates |
| REQ-NF-12 | C-06, C-07 | Before publication | Subtitles, slide check |
| REQ-NF-13 | C-02 | Set-up; weekly | Set-up photo, weekly housekeeping ticks |

---

## 9. Assumptions and Open Questions

- **A-AR-01:** The 4 group roles in §3.1 fit 4 members. With 3, the data lead's tasks are split. With 5, add a "media & interview lead".
- **A-AR-02:** The MYP 1–2 teachers supervise the care visits (5–10 min) during class or break time.
- **A-AR-03 (revised):** The robot uses 1 sensor per R pot (target). With only 1 sensor (minimum), all 3 R pots are watered together when the reference pot is dry, and this is declared as a limitation.
- **A-AR-04:** The session windows in §4.1 are targets. Exact dates are fixed with the MYP 1–2 teachers by 4 Dec 2026, avoiding the voivodeship winter holidays.
- **A-AR-05:** The evidence folder sits in the school's own cloud account (GDPR / RODO).
- **A-AR-06 (new):** The table or trolley has a lower shelf or space under it for the reservoir, so the electronics box on the column is always above the water level.
- Open questions are kept in one list in `requirements.md` §11: OQ-02, 03, 04, 05, 07, 08, 09, 10. Former OQ-AR-01 (polytunnel) and OQ-AR-02 (holiday watering) are **resolved**: the setup is indoors, and BR-10 plus REQ-F-34 cover holidays. Former OQ-AR-03 (open celebration) is kept as OQ-11 in `goals.md`.

---

## 10. Validation Status (re-run for v1.1)

| Check | Result | Notes |
|---|---|---|
| Completeness | PASS | 10 components, each with inputs, outputs and an owner. Care rotation and take-home flows added. Every failure in §7 has a recovery. |
| Consistency | PASS | IDs, dates and terms match `requirements.md` v1.1 (group C/R, care team vs data team, handover sheet vs handover pack, G1 26 Feb, G2 12 Mar, G3 18 Jun). |
| Clarity | PASS | Visit lengths and frequencies, stage volumes, arm geometry, footprint and light distance are all given as numbers. |
| Conflicts | PASS | Exactly one "A" per RACI row. The reservoir below and electronics above keep water and power separate. The C-pot overhang on the table is flagged (OQ-07). |
| Dependencies | PASS | The critical path (§5) links DEP-05, 06, 12 to gates G1 and G2. |
| Testability | PASS | §8 maps every requirement, including F-31…34 and NF-13, to evidence. |
