# Workshop Plan

**Project:** Educating children about food security and sustainable farming through a semester-long potato-growing project
**Community:** two MYP 1–2 classes (Class A and Class B). Each class is split into 3 groups of 5–8 children, so there are 6 groups and about 30–48 children.
**Leaders:** the IB student group (about 4 students)
**Period:** December 2026 – June 2027

**Setting:** indoors, in one classroom of about 15 m².
- **Build A and Build B:** two separate builds, each with 3 pots of 10 L in a row about 1 m long. One build is for Class A (A1–A3), the other for Class B (B1–B3).
- **Robot station:** pot R stands on its own, with the robot your IB group built.
- **Same light for every pot:** each build and the robot pot have their own 12 V LED lamp of the same type, about 14 W per pot. Microcontrollers switch the lamps on for **14 hours a day**.

```
   Build A (Class A)            Robot station              Build B (Class B)
 ┌─────── lamp ───────┐         ┌── lamp ──┐            ┌─────── lamp ───────┐
  [A1]   [A2]   [A3]               [ R ]                 [B1]   [B2]   [B3]
  group  group  group        robot + water jug           group  group  group
 └── Pico controller ─┘      └─ micro:bit ─┘           └── Pico controller ─┘
```

Hardware and prices: see `cost-sheet.md`.

Related documents: `requirements.md`, `action-architecture.md`, `goals.md`, `research-guide.md`, `cost-sheet.md`

---

## 1. Overview

**Who looks after which pot**
- **The children:** each group adopts **one pot for the whole season** and waters it **themselves**, using the finger test and the watering table (section 3). This is how they learn.
- **The robot:** the IB student group designs and builds it to water **pot R** automatically, with a moisture sensor and a small pump. It gives the children something to compare themselves with.
- **The big question:** *Who grows potatoes better: us or the robot?* It comes with a friendly competition: Class A against Class B, and group against group.

**Two 2-hour workshops.** The project has just two workshops, at the two key moments in the potato's life: **planting** and **harvest**. Everything in between happens in short care visits.

| Workshop | When | Title | What happens |
|---|---|---|---|
| **W1** | 1–12 Mar 2027 | Theory and planting day | **Part 1, theory (about 50 min):** the first quiz, the basics of potatoes and food security, the robot, the fair test and predictions. **Part 2, planting (about 60 min):** three rotating stations where groups plant their pot, learn the care routine and see the robot in pot R |
| **W2** | 1–11 Jun 2027 (buffer to 18 Jun) | Harvest and results | Three rotating stations: harvest your pot, crunch the data, and the specialist. Then the robot pot reveal, results, the final quiz and presentations |

**Delivery**
- **Per class:** each workshop runs **once per class**, so there are **4 two-hour sessions** for the IB group, 8 hours in total. Each class's teacher only needs to give up **2 double lessons**. If a large room such as the hall or library is free, both classes can join one session. In that case each station needs 2 leaders, and the pot station runs as a queue.
- **The IB group's preparation (no children involved):**
  - **December–February:** research, funding (secured by 15 January) and the robot build (bench test passed by 26 February).
  - **Chitting, 25–29 January:** **21 certified seed potatoes**, 3 per group labelled A1–A3 and B1–B3, plus 3 for pot R.
- **Between W1 and W2:**
  - **Care visits:** pairs from each group visit their pot 2–3 times a week for 5–10 minutes (section 3).
  - **Earthing up:** in April and May, an IB leader joins the care visits to supervise it.
  - **Progress chart:** a chart on the wall next to the pots is updated every Monday.

**How each workshop is built.** Both workshops follow the experiential learning cycle (Kolb): *do* something hands-on, *notice* what happened, *understand* the idea behind it, and *try* it again. Reviews of school-garden research found positive effects on science learning, especially when children use what they learn in a real task (Blair, 2009; Williams & Dixon, 2013). The theory in W1 is kept short on purpose: the children learn most from the pot they look after for three months.

**Stations.** In the hands-on parts, the 3 groups of a class rotate through **3 stations**, one leader per station plus a floating leader. This keeps 5–8 children per activity, which suits a small room. Only the "pots" station needs to be next to the wall with the pots; the other two can be at desks in the same room or next door.

**Roles for the IB leaders (4 students)**

| Role | Job |
|---|---|
| Presenter (W1 Part 1) | One leader presents the theory, and the others help with the quiz and questions |
| Station leaders (3) | Each runs one station and repeats it for each group |
| Floater / recorder (1) | Keeps time and rings the bell for each station change. Helps where needed, takes photos (consent only) and collects exit tickets |

---

## 2. Workshops in detail

### 2.1 W1 – Theory and planting day (1–12 Mar, 120 min, once per class)

**Learning goals.** By the end, children can:
- say where potatoes come from and what "food security" means
- explain what a potato plant needs (water, light, warmth, soil)
- state the safety rule "green = don't eat"
- explain how the robot decides to water, and why the comparison must be fair
- plant a potato correctly and carry out a care visit on their own

#### Part 1 – Theory (0–50 min, whole class)

| Time | Part | What happens |
|---|---|---|
| 0–8 | Welcome and groups | Introduce the project and the big question: *Who grows potatoes better, us or the robot?* Split the class into 3 groups. Each group chooses a name, and its pot is announced (A1–A3 or B1–B3) |
| 8–20 | First quiz and survey | Individual and anonymous, using numbers instead of names (Appendices A and B). Collect them and do not mark them in class |
| 20–27 | Where potatoes come from | Mystery bag (potato, sweet potato, carrot): "Which is a stem, which is a root, which isn't related to the potato at all?" Then a short map story: Andes → Spain (16th century) → Europe → Poland. Potatoes are among the world's most important food crops, and over a billion people eat them (CIP; FAO). Link to UN Sustainable Development Goal 2: Zero Hunger |
| 27–35 | Inside a potato | Pass round the potatoes the IB group chitted. A tuber is a swollen underground stem; a new plant grows from an eye, and one plant can make many new potatoes (CIP). Chitting means letting the potato sprout in a cool, bright place before planting (Thrive; RHS) |
| 35–40 | What a potato needs, and safety | Water (most while the potatoes are forming), light (12–14 h under our lamp), warmth (15–20 °C) and soil. **Safety rule:** green potatoes, leaves, stems and berries contain glycoalkaloids (solanine), so they must never be eaten (BfR). Children repeat: **"Green = don't eat."** |
| 40–47 | The robot and the fair test | The robot prototype is shown next to a dry pot: sensor → decision → pump. It never forgets, but it can't see pests; a human can, but might forget. Groups list what must be **the same** for every pot (soil, pot, light, potato size) and the **one difference** (who waters) |
| 47–50 | Predictions | Each child writes on a card: "I think ___ will grow more potatoes, because…" The cards are kept for W2 |

#### Break (50–60 min)

#### Part 2 – Planting (60–120 min, three rotating stations)

| Time | Part |
|---|---|
| 60–78 | Station round 1 (18 min) |
| 78–96 | Station round 2 (18 min) |
| 96–114 | Station round 3 (18 min) |
| 114–120 | Exit ticket: "On my care visit I will…", plus a reminder of the pair rota |

**Station 1 – Plant your pot (at the wall)**
1. Look at the group's 3 chitted potatoes and pick the best one using the rule: firm and healthy, 40–60 g, 2–5 short strong sprouts, then draw lots. Weigh it.
2. Mix about 70% compost and 20% perlite, plus slow-release fertiliser. Fill the pot to about 10 cm.
3. Place the potato sprouts up and cover it with about 10 cm of soil. The pot is now about half full; more soil is added later as the stems grow (RHS).
4. Put the black paper sleeve on, set the pot on its tray in its place in the group's build, and take a group photo (consent only).

**Station 2 – Learn the care routine**
- **Practise:** the finger test (2–3 cm deep) on a dry pot and a wet pot, plus measuring water with a jug, using the watering table (section 3).
- **Logbook:** fill in the group's pot logbook for the first time (Appendix C).
- **Pair rota:** agree the pair rota, deciding which two children come on which days, and write it on the logbook cover.
- **Role-play:** a 2-minute care visit from start to finish.

**Station 3 – The robot and pot R**
- **Compare:** do the finger test on a pot, then compare it with the robot's sensor reading on the micro:bit display. Did you and the robot agree?
- **Unplugged "robot rules":** put cards in order (*read sensor → is it dry? → yes: pump 5 seconds → wait 1 hour → repeat*). Then spot the bug in a wrong version, for example "pump forever".
- **Discuss:** "What would the robot do on a weekend? What would you do?"

**At the end of the day:** the IB group plants pot R by the same method, calibrates the sensor and switches the robot on. Each group's 2 spare chitted potatoes can go home with a one-page planting guide for parents (optional).

**Materials**
- **Theory:** quizzes and surveys, mystery bag, world map and picture cards, the 21 chitted potatoes (in labelled egg boxes), the robot prototype, a dry pot and a wet pot, prediction cards.
- **Planting:**
  - 7 clear 10 L pots with black sleeves
  - 7 trays and a long mat
  - 2 × 50 L bags of compost
  - Perlite
  - Slow-release fertiliser
  - Gloves
  - Scale and ruler
  - Measuring jugs
  - 7 pot logbooks
  - Robot cards
  - Parent guides

**Evidence collected:** first quizzes and surveys (kept separately for each class), prediction cards, planting photos, the weights of the 7 potatoes, the first logbook entries, and exit tickets.

---

### 2.2 W2 – Harvest and results (1–11 Jun, 120 min, once per class)

**Learning goals.** By the end, children can:
- harvest carefully
- weigh and count potatoes
- work out grams of potato per litre of water
- compare the result with their prediction
- present one finding

| Time | Part | What happens |
|---|---|---|
| 0–10 | Recap | The progress chart from the wall: heights of all 7 plants since March. Read out a few predictions from W1. "What do you expect?" |
| 10–35 | **Station round 1** (25 min) | |
| 35–60 | **Station round 2** (25 min) | |
| 60–70 | Break | |
| 70–95 | **Station round 3** (25 min) | |
| 95–100 | **Robot reveal** | The IB group tips out pot R in front of the class. Pot R is harvested only once, so the first class to finish films it for the other class |
| 100–110 | Results and final quiz | The full results table for all 7 pots. Then the same 8 questions as in W1 and a short survey |
| 110–120 | Presentations and certificates | Each group gives one finding in 1 minute. Certificates for every group: "Biggest harvest", "Best logbook", "Most water-efficient"… |

**Station 1 – Harvest your pot (at the wall)**
- Tip the pot onto a tarpaulin and find every potato. Set aside any green potatoes: they are not to be eaten.
- Count and weigh them, and note the biggest one. Write the results in the results table (Appendix D).

**Station 2 – Crunch the data**
- From the group's logbook, add up the total water given and count any missed visits.
- Calculate **grams of potato per litre of water** (use a calculator).
- Compare with the robot (pot R data provided by the IB group) and with the other class's average.
- **Discuss:** "Was the test fair? There is only one robot pot, so could the result be luck?"

**Station 3 – The specialist and food security**
- Watch a 5–8 minute extract of the specialist interview (if recorded).
- Each group writes one question for the specialist and one idea for "How could our families grow food at home?"
- Link back to W1: why potatoes matter for food security.

**After the workshop**
- **Washing and storage:** clean potatoes are washed and stored in a cool, dark place.
- **Who gets the harvest:** the teacher decides whether it goes home or is cooked by adults in the school kitchen, following school food hygiene rules.
- **Data:** the IB group analyses the first and final quizzes (per class and overall) and the comparison data for its final presentation.

**Materials**
- Tarpaulin or trays
- Kitchen scale
- Gloves
- Calculators
- Results tables
- Laptop or projector for the interview
- Final quizzes and surveys
- Certificates

**Evidence collected:** the results table, the data sheets, the final quizzes and surveys, presentation notes and photos.

---

## 3. Care routine for each group

| | |
|---|---|
| How often | 2–3 times a week, 5–10 minutes (for example at a set break) |
| Who | **A pair from the group**, taking turns following the group's own rota. With 5–8 children, each pair comes about once a week |
| Which pot | **Only the group's own pot.** Nobody waters pot R; the robot does that |
| Supervision | An IB student leader checks all 7 pots and logbooks once a week (for example every Monday) |

**Each visit**
1. Finger test, 2–3 cm deep. Dry → water. Damp → don't water.
2. Water using the measuring jug according to the table below, and record the amount in the pot's logbook.
3. Look under the leaves for aphids. Remove any yellow or dead leaves.
4. Mondays only: measure the plant's height, record it, and update the progress chart on the wall. The leader also records pot R.
5. **April–May, with an IB leader:** when the stems are about 15 cm above the soil, add soil around them until only the top leaves show (earthing up). This keeps the new potatoes covered so they don't turn green. Repeat 2–3 times. Once a week, the pair may lift the black paper for up to 2 minutes to look for baby potatoes.

**How much water per 10 L pot**

| Stage | Period | Amount | How often |
|---|---|---|---|
| Just planted | March, weeks 1–2 | about 0.3 L | Once a week |
| Leaves growing | March–April | about 0.5 L | Every 2–3 days |
| Flowering and potatoes forming | May | about 0.5–0.75 L | Every 2 days |
| Leaves turning yellow | Late May | Less, then stop | Stop when leaves yellow, and by 28 May at the latest |

**Holidays and long weekends** (Warsaw, 2026/27 school year)

| Break | Dates | What to do |
|---|---|---|
| Spring (Easter) break | 25–30 Mar 2027 | Plants are small and need little water. Water well on Wed 24 Mar |
| May long weekend | 1–3 May 2027 | Water well on Fri 30 Apr |
| Corpus Christi | Thu 27 May 2027 (often off until Sun 30 May) | Water well on Wed 26 May. A bridging visit on Fri 28 May if the school is open |

- Each group waters its pot well on the last school day before the break.
- The robot covers pot R. For breaks longer than 4 days, an IB leader or the teacher visits once and records what they did in the logbooks.

**Fair-play rules**
- A forgotten visit is part of the result: write it in the logbook, don't hide it.
- Leaders don't water a group's pot except on holiday visits.

---

## 4. Safety (applies in every session and care visit)

- **Eating:** nothing from the potato plant is eaten during sessions. Green potatoes, leaves, stems and berries are never eaten.
- **Hygiene:** children wear gloves when handling soil and compost, and everyone washes their hands afterwards.
- **Sharp tools:** only the demonstrator uses knives or scissors.
- **Robot:** low voltage only (5 V or batteries). The electronics stay in a closed box above the water level. Children don't touch the wiring.
- **The setups:** cables run along the wall, never across the floor. The pots sit on trays on a mat, and the builds and robot station must not block doors or walkways. Only the IB group and adults touch the lamps, power supplies and controllers. The children never adjust them.
- **Photos and video:** only of children whose parents have given written consent. Children are not identified by name in anything published, including the interview video.
- **Allergies:** check for allergies to soil, mould or latex before the gloves are chosen.

---

## 5. Including every child

- **Picture-based materials:** worksheets use pictures and few words.
- **Jobs within each group:** measurer, waterer, logbook writer, reporter. The jobs rotate, so every child does each one at least once.
- **Bilingual key words:** key vocabulary is shown in English and Polish, for example *bulwa* (tuber), *kiełek* (sprout), *podlewanie* (watering) and *obsypywanie* (earthing up).
- **Mobility:** children with limited mobility can do the logbook and measuring at a desk.

---

## Appendix A – First and final quiz (8 questions)

The same quiz is used at the start of W1 and at the end of W2. Score 1 point per correct answer, 8 in total.

1. **Which part of the potato plant do we eat?**
   a) root  b) **tuber (swollen underground stem)**  c) fruit  d) leaf
2. **Where do potatoes originally come from?**
   a) Poland  b) China  c) **the Andes in South America**  d) Ireland
3. **What do farmers plant to grow new potatoes?**
   a) potato flowers  b) **a seed potato or a piece with "eyes"**  c) leaves  d) roots
4. **What is "chitting"?**
   a) cutting potatoes  b) **letting seed potatoes sprout in a cool, bright place before planting**  c) cooking potatoes  d) watering every day
5. **Why do we add soil around the stems (earthing up)?**
   a) to kill weeds  b) **to keep the new potatoes covered so they don't turn green**  c) to make the plant shorter  d) for decoration
6. **Which of these must you never eat?**
   a) peeled, cooked potato  b) **green potatoes and potato leaves or berries**  c) potato soup  d) mashed potato
7. **When does a potato plant need water most?**
   a) before it sprouts  b) **while the new potatoes are forming (around flowering)**  c) after harvest  d) never
8. **Why are potatoes important for food security?**
   a) they are only eaten in Poland  b) **they are one of the world's most important food crops and grow with relatively few resources**  c) they are expensive  d) they don't need soil

## Appendix B – First and final survey (example questions)

- **Rating questions:** each is answered from 1 (not at all) to 5 (very much).
  - "I know how potatoes grow."
  - "I would like to grow my own food."
  - "I think robots can help farmers."
- **Yes / no:** "Have you ever grown food yourself?"
- **Open question:** "Where does the food in your fridge come from?"

## Appendix C – Pot logbook (one per pot; one line per visit)

**Pot:** ____ (A1–A3, B1–B3, or R) **Group name:** ________ **Pair rota:** ________

| Date | Who (pair) | Soil dry? (Y/N) | Water given (L) | Height (cm, Mondays) | Pests / yellow leaves? | Notes |
|---|---|---|---|---|---|---|
| | | | | | | |

*Pot R's logbook is kept by the IB group: robot watering events (from the micro:bit log or tank level), heights and any robot faults.*

## Appendix D – Harvest results table

| Pot | Class | Potatoes (count) | Total weight (g) | Biggest (g) | Total water (L) | g per L | Visits missed |
|---|---|---|---|---|---|---|---|
| A1 | A | | | | | | |
| A2 | A | | | | | | |
| A3 | A | | | | | | |
| **R** | robot | | | | | | – |
| B1 | B | | | | | | |
| B2 | B | | | | | | |
| B3 | B | | | | | | |
| **Class A average** | | | | | | | |
| **Class B average** | | | | | | | |

---

**Sources referred to:** see `research-guide.md`, section 9 (full reference list).
