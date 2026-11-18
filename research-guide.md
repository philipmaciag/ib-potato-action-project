# Research Guide

**Project:** Educating children about food security and sustainable farming through a semester-long potato-growing project

This guide follows the **Research** section of the Action Proposal. For each topic it gives:
- the questions the group must answer
- a short starting summary to check against the sources (not to copy)
- the sources to use
- what to produce for the process journal

Related documents: `requirements.md`, `action-architecture.md`, `goals.md`, `workshop-plan.md`

**How to use it**
1. Divide the topics between the group members. Suggested split: one person each for Topics 1, 2, 3 and 4. Topics 5–8 are shared.
2. For every source you use, write the full reference (section 8 shows the format), the date you read it, and 3–5 key facts **in your own words**.
3. Check each source with the CRAAP test (section 9) before you rely on it.
4. Deadline: research for Topics 1–4 finished by **mid-January 2027**, before the robot build and the IB group's chitting in early February. Topic 8 (money) should be started **first**, in December, because funding must be secured by 15 January 2027.

---

## Topic 1 – How to plant, grow and harvest potatoes

*From the AP: "How to grow potatoes, harvest them and plant them respectively"*

**Questions to answer**
1. What is a seed potato, and why should we not plant supermarket potatoes?
2. What is chitting, how long does it take, and where should it happen?
3. How deep should a seed potato be planted, and how full should the pot be at the start?
4. What is earthing up (hilling), and when is it done?
5. How do we know the potatoes are ready to harvest? How do we harvest from a pot?
6. Which **early varieties** are available in Poland and suit containers?

**Starting summary (check it against the sources)**
- **Chitting:** chit for about 4–6 weeks before planting, in a cool, bright place. Egg boxes work well (Thrive).
- **Container growing:** early varieties are the best for containers because the plants are smaller and mature faster. Start with the pot half full and add compost as the stems grow (RHS, *How to grow potatoes*).
- **Indoor timing:** the RHS suggests planting chitted early potatoes in containers at the start of March in a frost-free place with good light, for a crop around mid-May. That means the project's early-June harvest has a buffer.
- **Varieties:** 'Vineta' (early) and 'Impresja' (very early) are listed in the official Polish variety descriptions (COBORU).
- **Pot size:** our 10 L pots are smaller than the "large containers" the RHS recommends, so expect a smaller harvest per pot.

**Sources**
- RHS – How to grow potatoes: https://www.rhs.org.uk/vegetables/potatoes/grow-your-own
- RHS School Gardening – How to grow potatoes in containers (includes learning objectives for children): https://rhs.org.uk/education-learning/school-gardening/resources/food-growing/how-to-grow-potatoes-in-containers
- Thrive – Chitting potatoes: https://www.thrive.org.uk/get-gardening/chitting-potatoes
- COBORU – Lista opisowa odmian 2026: ziemniak (official Polish variety list; see 'Vineta' and 'Impresja'): https://coboru.gov.pl/PlikiWynikow/39_2026_LZO_4_.pdf
- Grow Your Own Potatoes – UK school potato programme (a useful model for our project): https://foodafactoflife.org.uk/news/grow-your-own-potatoes/

**Output for the process journal:** a one-page "How to grow a potato in a pot" guide with pictures. It becomes the take-home sheet for parents in W1 (planting day).

---

## Topic 2 – What matters for sustaining potato growth

*From the AP: "What is important in sustaining potato growth"*

**Questions to answer**
1. How much water does a potato plant need, and at which stage is water most critical?
2. What temperature is best for potatoes to form? What happens if the room is too warm?
3. How much light do potatoes need indoors? How many hours a day should the grow light run, and can too many hours delay tuber formation?
4. What soil or compost and fertiliser should we use?
5. Which pests or diseases might appear indoors (aphids, fungus gnats, rot), and how do we prevent them?
6. Why do potatoes turn green, and why is that dangerous?

**Starting summary (check it against the sources)**
- **Water:** potatoes are most sensitive to lack of water during **tuber initiation**, when the new potatoes start forming. Water stress at that stage clearly reduces yield (University of Idaho Extension). Agricultural advice is to give light, frequent watering at this stage (Alberta Agriculture).
- **Soil:** potatoes need a well-drained, airy soil with a pH of about 5–6.
- **Temperature:** the best soil temperature for tuber growth is about 15–18 °C. Tuber growth is sharply reduced below 10 °C and above 30 °C (FAO). Keep the pots away from radiators.
- **Light:** this is the biggest open question indoors. Many guides say 6–8 hours of strong light or more. Research on potatoes under LED lights shows that both the day length and the colour of the light affect when tubers form. In that study, long days delayed tuber formation in two of the three potato types tested (Plantenga et al., 2016). This is why the plan uses **12–14 hours a day on a timer** rather than 16 or more. Find out what day length suits our variety.
- **Disease:** the RHS notes that potatoes grown in containers indoors are not usually at risk of potato blight, but they can still get rots.
- **Green potatoes:** potatoes turn green when light reaches them, and green parts contain more glycoalkaloids such as solanine. Keep the potatoes covered with soil, and black paper on the clear pots.

**Sources**
- FAO Land & Water – Potato: crop information (water, soil, temperature): https://www.fao.org/land-water/databases-and-software/crop-information/potato/es (page text is in English)
- University of Idaho Extension – *Potato Irrigation Management* (BUL 789), King & Stark: https://objects.lib.uidaho.edu/uiext/uiext24576.pdf
- Alberta Agriculture – *Irrigation Scheduling for Potato in Southern Alberta* (Agdex 258/561-1): https://www1.agriculture.alberta.ca/$department/deptdocs.nsf/all/agdex13571/$file/258_561-1.pdf
- University of Maine Extension – Bulletin #2439, *Irrigating Potatoes in Maine*: https://extension.umaine.edu/publications/2439e/
- RHS – Potatoes: growing for the festive season (growing in containers indoors): https://www.rhs.org.uk/vegetables/potatoes/growing-for-festive-season
- BBCH scale for potato growth stages (overview; follow its reference to Hack et al. / BBCH Monograph): https://en.wikipedia.org/wiki/BBCH-scale_(potato)
- Plantenga et al. – light spectrum and photoperiod effects on potato tuber formation (ISHS, *Acta Horticulturae* 1134): https://ishs.org/ishs-article/1134_36/

**Output for the process journal:**
- **Care card:** a "potato care card" (water table, temperature, light and warning signs) to laminate and keep next to the pots.
- **Growth-stage timeline:** a short timeline of the growth stages (sprouting, leaf growth, tuber formation, bulking, maturing) with dates for our project.

---

## Topic 3 – How to build a robot that can water plants

*From the AP: "How to construct such robot, that could water plants"*

**Questions to answer**
1. How does a **capacitive** soil-moisture sensor work, and why is it better than a resistive one?
2. How does a microcontroller (micro:bit or Arduino) switch a pump on and off safely, using a relay or transistor?
3. Our robot waters **one pot (R)** with a fixed tube. How do we place the outlet so water lands on the soil, spreads evenly, and doesn't hit the sensor? (Optional extra: a servo that "points" or waves a flag when it waters, to make the robot more visible to the children.)
4. What moisture threshold should trigger watering, and what is **hysteresis**? (It stops the pump switching on and off too often.)
5. How do we calibrate the sensor in *our* compost, using one dry and one wet reading?
6. How do we keep it safe: low voltage, electronics above the water, a closed box?
7. How do we switch a **12 V LED lamp** on for 14 hours a day with a Raspberry Pi Pico (or the micro:bit), a **DS3231 real-time clock** and a **logic-level MOSFET**? Why do we need a clock module, and why does an IRF520 module work badly at 3.3 V?
8. How do we design, print and **post-process PETG parts** (sanding, primer, paint, sealing) so they survive water and lamp heat?
9. Optional: how could the robot send its data online so the data team can see it?

**Starting summary (check it against the sources)**
- **Basic logic:** the micro:bit reads a soil-moisture sensor and switches on a small pump when the soil is too dry. This is a common, well-documented beginner build (Instructables; Brown Dog Gadgets).
- **Sensor choice:** capacitive sensors are recommended over resistive ones because they corrode less (Luis Llamas; Makerguides).
- **Hysteresis:** water when the reading falls below a low threshold, and stop only when it rises above a high threshold. This gives stable watering cycles (Luis Llamas).
- **Polish teachers' guide:** the **IoT4Schools** project (Erasmus+, led from Poland) has a free guide for teachers. Students in groups of 3–4 build a micro:bit irrigation prototype with a pump and relay over about 6–8 lessons. It also explains how to send data online.
- **Water placement:** point the water outlet at the soil, **not** directly at the sensor (AutoWater project notes).
- **Our design:** one pot, one sensor, one pump, one fixed tube. This is the simplest version in the guides above, so the group can spend its time on calibration, testing and logging rather than mechanics.

**Sources**
- IoT4Schools – *Using IoT Devices for Water Conservation and Preservation of School Gardens* (teachers' guide, Kofteros & Tsaliki, Erasmus+ project 2023-1-PL01-KA220-SCH-000154043): https://www.iot.fizyka.pw.edu.pl/wp-content/uploads/2026/04/gardening-system-guidelines.pdf
- Microsoft MakeCode for micro:bit – Plant watering project (uses a servo): https://makecode.microbit.org/projects/plant-watering/make
- Instructables – Automatic Plant Watering System Using a Micro:bit: https://www.instructables.com/Automatic-Plant-Watering-System-Using-a-Microbit
- Brown Dog Gadgets – Plant Watering System (Capacitive), micro:bit: https://learn.browndoggadgets.com/Guide/Plant+Watering+System+(Capacitive)/647
- ELECFREAKS – Classroom science pack, automatic watering case (includes an experiment design): https://wiki.elecfreaks.com/en/microbit/wisdom-life/classroom-science-pack/cases-libraries/case04
- ArduinoGetStarted – Arduino automatic irrigation system (if you use Arduino instead): https://arduinogetstarted.com/tutorials/arduino-automatic-irrigation-system
- Makerguides – How to use a capacitive soil moisture sensor with Arduino: https://www.makerguides.com/capacitive-soil-moisture-sensor-with-arduino/
- Luis Llamas – Automatic watering system with Arduino (hysteresis explained): https://www.luisllamas.es/en/arduino-automatic-watering-system/

**Output for the process journal:**
- **Drawing:** a labelled diagram of the robot and of one light controller (see the parts list in `cost-sheet.md`).
- **Parts list:** a parts list with prices.
- **Code:** the code (screenshot or file) with comments.
- **Calibration table:** sensor readings in dry compost, damp compost and wet compost.
- **Test log:** at least 5 test runs before the robot demo in W1 (and the bench test by 26 February).

---

## Topic 4 – How to teach children interactively

*From the AP: "How to interactively teach children about topics like potato growth"*

**Questions to answer**
1. What is experiential learning (learning by doing), and how do we build a lesson around it?
2. What does research say about school gardens and children's learning?
3. How do we keep 11–13 year olds engaged for 40 minutes? (Short steps, teams, jobs, competition, predictions.)
4. How do we check what they learned? (First and final quiz, exit tickets, surveys.)
5. How do we include children who need extra support, or who speak another language at home?

**Starting summary (check it against the sources)**
- **Kolb's cycle:** learning moves through four stages: concrete experience, reflective observation, abstract conceptualisation and active experimentation (Kolb, 1984). Every workshop in `workshop-plan.md` uses this cycle.
- **School gardens and science:** Blair's (2009) review found positive outcomes for science achievement and food behaviour in most of the quantitative studies.
- **Hands-on learning:** Williams & Dixon (2013) found that positive academic results were often linked to students seeing and using what they learned.
- **Ready-made ideas:** the RHS school resource links potato growing to maths (measuring, container volume), art (observing changes) and teamwork.

**Sources**
- Blair, D. (2009). The child in the garden: An evaluative review of the benefits of school gardening. *Journal of Environmental Education, 40*(2), 15–38. https://doi.org/10.3200/JOEE.40.2.15-38
- Williams, D. R., & Dixon, P. S. (2013). Impact of garden-based learning on academic outcomes in schools: Synthesis of research between 1990 and 2010. *Review of Educational Research, 83*(2), 211–235. https://doi.org/10.3102/0034654313475824
- Structural Learning – Kolb's learning cycle explained: https://structural-learning.com/post/kolbs-learning-cycle
- RHS School Gardening – potatoes in containers (learning objectives): https://rhs.org.uk/education-learning/school-gardening/resources/food-growing/how-to-grow-potatoes-in-containers

**Output for the process journal:**
- **Lesson plans:** a one-page lesson plan for each workshop (based on `workshop-plan.md`).
- **Reflection:** a short reflection after each workshop on what worked and what to change.

---

## Topic 5 – Food security and the global context (shared)

**Questions to answer**
1. What does "food security" mean? What is UN Sustainable Development Goal 2 (Zero Hunger), and which of its targets relate to our project?
2. Why is the potato important for food security worldwide?
3. Where does the potato come from, and how did it reach Europe and Poland?
4. How do our two global contexts fit?
   - *Globalisation and sustainability:* growing your own food, the history of a global crop.
   - *Scientific and technical innovation:* the watering robot, automation in farming.

**Starting summary (check it against the sources)**
- **SDG 2:** "End hunger, achieve food security and improved nutrition and promote sustainable agriculture." Target 2.4 is about sustainable food production and resilient farming.
- **Potato's importance:** potatoes are the world's third most important food crop. They have relatively low resource needs, which makes them important in famine and disaster relief (FAO Director-General, 2022). More than a billion people eat potatoes (CIP).
- **Origin:** the potato originated in the Andes of South America. Genetic studies point to southern Peru and north-western Bolivia, where it was domesticated thousands of years ago. Check the exact dates in the CIP source.

**Sources**
- International Potato Center (CIP) – *Facts and figures about the potato*: https://cipotato.org/wp-content/uploads/2017/04/Facts-and-Figures-Potato-Eng-2017.pdf
- FAO – "Doubling global potato production in 10 years is possible" (Director-General's speech, 30 May 2022): https://sfcs.fao.org/newsroom/detail/doubling-global-potato-production-in-10-years-is-possible/en
- UN – SDG 2 Zero Hunger (targets): https://unric.org/en/17goals/sdg-2/
- Our World in Data – SDG 2 tracker (data and charts for W1): https://ourworldindata.org/sdgs/zero-hunger

**Output for the process journal:** a one-paragraph justification for each global context, and the picture cards and map for W1.

---

## Topic 6 – Safety (shared, must be done before W1)

**Questions to answer**
1. Which parts of the potato plant are toxic, and why? (Glycoalkaloids: solanine and chaconine.)
2. What should we teach children as one simple rule?
3. What are the electrical safety rules for a water-and-electronics project in a classroom?
4. What consent do we need from parents for photos, video and publishing the specialist interview online?

**Starting summary (check it against the sources)**
- **What is toxic:** potato glycoalkaloids are mostly in the peel, sprouts and "eyes". Green parts show a higher content, and eating green, sprouting or damaged potatoes can cause poisoning (BfR).
- **The rule for children:** "Green = don't eat", and never eat leaves, stems or berries.
- **Electrical safety:** use 5 V or battery power only, keep the electronics in a closed box above the water level, and keep cables off the floor.
- **Consent:** check the school's own rules on consent and data protection (in Poland and the EU this means RODO / GDPR).

**Sources**
- German Federal Institute for Risk Assessment (BfR) – FAQ on solanine (glycoalkaloids) in potatoes: https://www.bfr.bund.de/en/service/frequently-asked-questions/topic/frequently-asked-questions-about-solanine-glycoalkaloids-in-potatoes/
- Poison Control (US National Capital Poison Center) – Are green potatoes safe to eat?: https://poison.org/articles/are-green-potatoes-safe-to-eat-191
- Your school's health and safety policy and its photo/video consent form (ask the supervising teacher)

**Output for the process journal:** a one-page risk assessment that the supervising teacher signs.

---

## Topic 7 – Service as Action requirements (shared)

**Questions to answer**
1. What are the MYP Service as Action learning outcomes, and which 2–4 will our project focus on?
2. What evidence does our school expect (plans, photos, reflections), and how many reflections are needed?
3. What are the stages of the project (investigate, plan, act, reflect, demonstrate), and what do we produce at each one?

**Sources**
- IB – *MYP: From principles into practice* (official guide, Service as Action chapter). Ask the MYP coordinator for the school's copy.
- Structural Learning – IB Service as Action: a practical MYP guide (secondary summary of the outcomes and expectations): https://www.structural-learning.com/post/ib-service-as-action
- The school's own MYP Service as Action handbook

**Output for the process journal:** a list of the chosen learning outcomes, with planned evidence for each (see `goals.md`).

---

## Topic 8 – Getting the money (shared, start in December)

*The full funding plan, with nine propositions, is in `funding-propositions.md`. This topic covers the research behind it.*

*From the AP actions: "Figure out a way to acquire the materials required for the workshops and the robot"*

**Questions to answer**
1. What exactly do we need, and what does it cost? Make a priced shopping list from real shops (soil, perlite, 7 pots or buckets, trays, 12 V LED strips and power supplies, microcontrollers + timer, robot parts, certified seed potatoes).
2. What can we **borrow or get free**? Examples: a micro:bit from the IT department, a kitchen scale, buckets from the school kitchen or a bakery, a donation of soil or seed potatoes from a local garden centre.
3. Who in the school can fund small projects? Examples: the parents' council (Rada Rodziców), a school or city participatory budget.
4. What fundraising is allowed at school, and what permission do we need?
5. Are there competitions or grants open now that fit the project?

**What we found so far (check the details)**
- **Collections at school:** a collection held only among students on school grounds needs the headteacher's permission and is then not a public collection under the law on public collections (Portal Oświatowy). Ask for **written** permission before any bake sale or collection.
- **Online crowdfunding:** zrzutka.pl is a free Polish platform with no fee, for raising money for a chosen cause. It suits family and community support.
- **Participatory budgets:** the Ministry of Education has promoted student participatory budgets, where students propose projects and vote on them (MEN/GovTech campaign). Some Polish school budgets fund very small projects; Kraków's included one for 405 zł.
- **Competition prize:** Fundacja ORLEN's programme "Być jak Ignacy" (2026/27 edition) can be joined at any time and offers cash prizes of up to 8,000 zł for schools. Evaluation runs until 7 May 2027. It's a prize, not money up front.
- **Closed for this year:** EkoCzynni (Fundacja ORLEN, up to 10,000 zł for an eco-project) closed on 23 October 2026. Note it for next year's group.

**Sources**
- Portal Oświatowy – Czy dyrektor może prowadzić zbiórkę pieniężną wśród uczniów…: https://www.portaloswiatowy.pl/analizy-i-interpretacje/czy-dyrektor-moze-prowadzic-zbiorke-pieniezna-wsrod-uczniow-aby-wspomoc-uchodzcow-21309.html
- Zrzutka.pl (crowdfunding platform): https://zrzutka.pl
- MEN / GovTech – Kampania edukacyjna dotycząca budżetów partycypacyjnych (Uczniowski budżet partycypacyjny): https://www.gov.pl/attachment/881a5e22-490c-443c-9f21-91badeb1b889
- Kraków – accepted school participatory budget projects (example of small projects): https://mlodziez.krakow.pl/wp-content/uploads/2025/02/Projekty-zaakceptowane-SZBO-ZSPM.pdf
- Warto Wiedzieć – "Do 8 tys. zł dla szkół – konkurs dla młodych naukowców" (Być jak Ignacy): https://wartowiedziec.pl/edukacja-kultura-i-sport/81887-do-8-tys-zl-dla-szkol-konkurs-dla-mlodych-naukowcow
- Warto Wiedzieć – "Ruszyła trzecia edycja programu EkoCzynni": https://wartowiedziec.pl/rozwoj-i-fundusze/82008-ruszyla-trzecia-edycja-programu-ekoczynni

**Output for the process journal:**
- **Budget:** a priced budget table (planned vs. actual).
- **Funding plan:** who to ask, when, and what we offer in return (a thank-you on the poster, an invitation to the harvest).
- **Permissions:** copies of permission letters.
- **Thank-you list:** a list of everyone who donated or lent something.

---

## 9. Reference list (APA 7 style)

Use your school's citation style if it's different. APA is shown here.

- Alberta Agriculture and Rural Development. (2011). *Irrigation scheduling for potato in southern Alberta* (Agdex 258/561-1). https://www1.agriculture.alberta.ca/$department/deptdocs.nsf/all/agdex13571/$file/258_561-1.pdf
- Blair, D. (2009). The child in the garden: An evaluative review of the benefits of school gardening. *Journal of Environmental Education, 40*(2), 15–38. https://doi.org/10.3200/JOEE.40.2.15-38
- Brown Dog Gadgets. (n.d.). *Plant watering system (capacitive)*. https://learn.browndoggadgets.com/Guide/Plant+Watering+System+(Capacitive)/647
- Bundesinstitut für Risikobewertung [BfR]. (n.d.). *Frequently asked questions about solanine (glycoalkaloids) in potatoes*. https://www.bfr.bund.de/en/service/frequently-asked-questions/topic/frequently-asked-questions-about-solanine-glycoalkaloids-in-potatoes/
- COBORU. (2026). *Lista opisowa odmian roślin rolniczych: Ziemniak*. https://coboru.gov.pl/PlikiWynikow/39_2026_LZO_4_.pdf
- ELECFREAKS. (n.d.). *Classroom science pack – Case 04: Automatic watering*. https://wiki.elecfreaks.com/en/microbit/wisdom-life/classroom-science-pack/cases-libraries/case04
- FAO. (n.d.). *Potato: Crop information*. Land & Water. https://www.fao.org/land-water/databases-and-software/crop-information/potato/es
- FAO. (2022, May 30). *Doubling global potato production in 10 years is possible*. https://sfcs.fao.org/newsroom/detail/doubling-global-potato-production-in-10-years-is-possible/en
- Food – a fact of life. (n.d.). *Grow Your Own Potatoes*. https://foodafactoflife.org.uk/news/grow-your-own-potatoes/
- International Potato Center [CIP]. (2017). *Facts and figures about the potato*. https://cipotato.org/wp-content/uploads/2017/04/Facts-and-Figures-Potato-Eng-2017.pdf
- King, B. A., & Stark, J. C. (n.d.). *Potato irrigation management* (BUL 789). University of Idaho Cooperative Extension System. https://objects.lib.uidaho.edu/uiext/uiext24576.pdf
- Kofteros, A., & Tsaliki, F. (n.d.). *Using IoT devices for water conservation and preservation of school gardens* (IoT4Schools teachers' guide). https://www.iot.fizyka.pw.edu.pl/wp-content/uploads/2026/04/gardening-system-guidelines.pdf
- Kolb, D. A. (1984). *Experiential learning: Experience as the source of learning and development*. Prentice Hall.
- Fundacja ORLEN / Warto Wiedzieć. (2026, September 17). *Do 8 tys. zł dla szkół – konkurs dla młodych naukowców*. https://wartowiedziec.pl/edukacja-kultura-i-sport/81887-do-8-tys-zl-dla-szkol-konkurs-dla-mlodych-naukowcow
- Llamas, L. (n.d.). *Automatic watering system with Arduino*. https://www.luisllamas.es/en/arduino-automatic-watering-system/
- Ministerstwo Edukacji i Nauki & GovTech Polska. (n.d.). *Kampania edukacyjna dotycząca budżetów partycypacyjnych*. https://www.gov.pl/attachment/881a5e22-490c-443c-9f21-91badeb1b889
- Makerguides. (n.d.). *How to use a capacitive soil moisture sensor with Arduino*. https://www.makerguides.com/capacitive-soil-moisture-sensor-with-arduino/
- Microsoft MakeCode. (n.d.). *Plant watering: Make*. https://makecode.microbit.org/projects/plant-watering/make
- National Capital Poison Center. (n.d.). *Are green potatoes safe to eat?* https://poison.org/articles/are-green-potatoes-safe-to-eat-191
- Portal Oświatowy. (n.d.). *Czy dyrektor może prowadzić zbiórkę pieniężną wśród uczniów, aby wspomóc uchodźców*. https://www.portaloswiatowy.pl/analizy-i-interpretacje/czy-dyrektor-moze-prowadzic-zbiorke-pieniezna-wsrod-uczniow-aby-wspomoc-uchodzcow-21309.html
- Plantenga, F. D. M., Siakou, M., Bergonzi, S., Heuvelink, E., Bachem, C. W. B., Visser, R. G. F., & Marcelis, L. F. M. (2016). Regulating flower and tuber formation in potato with light spectrum and day length. *Acta Horticulturae, 1134*, 267–276. https://doi.org/10.17660/ActaHortic.2016.1134.36
- Royal Horticultural Society [RHS]. (n.d.). *How to grow potatoes*. https://www.rhs.org.uk/vegetables/potatoes/grow-your-own
- RHS. (n.d.). *How to grow potatoes in containers* (School Gardening). https://rhs.org.uk/education-learning/school-gardening/resources/food-growing/how-to-grow-potatoes-in-containers
- RHS. (n.d.). *Potatoes: Growing for the festive season*. https://www.rhs.org.uk/vegetables/potatoes/growing-for-festive-season
- Thrive. (n.d.). *Chitting potatoes*. https://www.thrive.org.uk/get-gardening/chitting-potatoes
- United Nations Regional Information Centre. (n.d.). *Goal 2: Zero hunger*. https://unric.org/en/17goals/sdg-2/
- Williams, D. R., & Dixon, P. S. (2013). Impact of garden-based learning on academic outcomes in schools: Synthesis of research between 1990 and 2010. *Review of Educational Research, 83*(2), 211–235. https://doi.org/10.3102/0034654313475824
- Zrzutka.pl. (n.d.). *Zrzutka.pl – free online fundraising*. https://zrzutka.pl

*Students should open each link, confirm the details (author, year, title) and add the date they accessed it. Some pages may have moved or changed.*

---

## 10. Checking a source: the CRAAP test

| Letter | Question | Good sign |
|---|---|---|
| **C**urrency | Is it recent enough? | Updated within about 10 years (older is fine for history or theory) |
| **R**elevance | Does it answer *our* question? | It's about potatoes, containers, schools or micro:bit |
| **A**uthority | Who wrote it? | A university, government agency, FAO, CIP, the RHS, or a peer-reviewed journal |
| **A**ccuracy | Can you check it elsewhere? | Two independent sources agree |
| **P**urpose | Why was it written? | To inform or teach, not mainly to sell products |

Shop blogs and product pages are fine for ideas and prices. Facts in the final presentation should come from sources that pass the test.
