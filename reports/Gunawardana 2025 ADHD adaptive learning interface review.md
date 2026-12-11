# Gunawardana et al. 2025: GenAI-built vs hand-designed learning platforms for adults with ADHD

> ## ⚡ 30-second version
> - **22 young adults with ADHD (ages 18–30)** each tried **3 learning platforms (LMS)**: a plain **Base** LMS, a **Manual** ADHD-friendly LMS, and an **AI-generated** LMS (pp. 131, 137).
> - **Usability (SUS) mean:** **Base 57.95**, **Manual 73.75**, **AI 80.11**. 68 is the usual "acceptable" line (p. 138).
> - **The overall test was NOT significant** (Friedman SUS **p = 0.149**; UEQ **p = 0.538**). Only **Base vs AI** SUS was significant in a follow-up test (**adjusted p = 0.009**) (p. 139).
> - **User experience (UEQ) barely moved:** means **3.89 / 3.91 / 4.00**, all around the neutral 4.0 (p. 138).
> - **Manual LMS had the best engagement:** **40% active time, 0% rage clicks**, vs **21.6% active time** for the AI LMS (p. 140).
> - **Split reactions:** animations, focus mode and the study timer felt "amazing" to some and **"too distracting"** to others (pp. 140–141).
> - **Authors' verdict:** AI LMS = **most usable**; Manual LMS = **most effective**. GenAI needed **heavy human oversight** (pp. 140–141).

**Paper:** R. Gunawardana, M. Perera, R. Lakshika, C. Ranasinghe and K. Karunanayaka, "Enhancing Adaptive Personalized Learning Interfaces with Generative AI for Individuals with ADHD," in *IndiaHCI 2025 – The 16th International Conference of Human-Computer Interaction (HCI) Design & Research (IndiaHCI '25)*, Delhi, India, Nov. 07–09, 2025. New York, NY, USA: ACM, pp. 131–143. https://doi.org/10.1145/3768633.3770138
**Affiliations:** all five authors: **University of Colombo School of Computing, Colombo, Sri Lanka** (p. 131).
**Venue:** ACM conference proceedings, IndiaHCI '25. ACM ISBN **979-8-4007-1848-9/25/11**. 13 pages (p. 131).
**Licence:** **Creative Commons Attribution 4.0 (CC BY 4.0)**. © 2025 held by the owner/author(s) (p. 131).
**Funding:** **not stated** anywhere in the PDF. **Competing interests:** not stated. **Acknowledgements:** none printed.
**Ethics:** one short line only: "ethical standards" followed, **informed consent** obtained, data **anonymised** (p. 137). **No ethics committee or approval number is named.**
**Data/materials:** a GitHub repository is listed in the Appendix (p. 143).
**Type:** **design science (DSRM) prototype study** with a **within-subjects user evaluation** (everyone tried all 3 systems). Mixed methods: SUS, UEQ, quiz scores, Microsoft Clarity analytics, interviews/comments (pp. 135, 137).
**Page numbers below** are the printed proceedings pages (**PDF page 1 = p. 131**, PDF page 13 = p. 143).

---

## 🎯 Why it matters for the ADHD Study Buddy

- It is one of very few studies that **tests learning-platform designs with university-age adults with ADHD**: **20 of 22 were undergraduates** (p. 143, Table 5). That is your exact user group.
- It gives a **concrete feature list** for an ADHD-friendly study UI: **simpler navigation, less visual clutter, focus mode, study timer, progressive disclosure, customisable themes, high-contrast navigation** (p. 136).
- The **"Focus vs. Distraction" split** (p. 140) supports making focus tools **optional and adjustable**, like your **optional distraction blocker**.
- It warns that **high usability scores ≠ high engagement** (p. 141). Your evaluation should measure **both** (e.g. SUS plus behaviour data).
- **Gap it leaves for you:** the "AI" here **generated the UI at design time**. Nothing adapted **in real time** to attention or knowledge gaps. The authors list that as **future work** (pp. 140–141).

---

## 🧩 Jargon in one line

| Term | Plain meaning |
|---|---|
| **LMS** (learning management system) | A study website: courses, lessons, quizzes, calendar (e.g. Moodle). |
| **GenAI / LLM** | Generative AI / large language model, e.g. ChatGPT, Claude. Here used to **write the UI code**. |
| **Vercel V0** | An AI tool that generates web interface code from a prompt (printed as "Vercel VO"). |
| **DSRM** (Design Science Research Methodology) | A research recipe: find a problem, build an artefact, demonstrate it, evaluate it (p. 135). |
| **SUS** (System Usability Scale) | 10-question usability score from 0–100. **68 = average/acceptable**; the paper treats **>80.3 as "excellent"** (pp. 137–138). |
| **UEQ** (User Experience Questionnaire) | Rates UX on **6 scales**: Attractiveness, Perspicuity (clarity), Efficiency, Dependability, Stimulation, Novelty (p. 137). The paper uses **4.0 as the neutral line**. |
| **ASRS v1.1** | Adult ADHD Self-Report Scale, a WHO-linked symptom checklist. Used here to sort people by severity (p. 132). |
| **Within-subjects / counterbalanced** | Same people try every version; the order is shuffled to limit order effects. |
| **Shapiro-Wilk** | Checks if data look "normal" (bell-shaped). |
| **Friedman test** | Non-parametric test: "do 3+ related conditions differ at all?" |
| **Wilcoxon signed-rank** | Non-parametric test comparing **two** related conditions. |
| **Bonferroni correction** | Makes the significance bar stricter when you run several tests (0.05 / 3 = **0.0167**). |
| **Spearman's ρ** | Rank correlation: do two scores go up together? |
| **Microsoft Clarity** | Free web analytics: session recordings, heatmaps, scroll depth, rage clicks. |
| **Rage click / dead click / quick back** | Repeated angry clicking / clicking something that does nothing / leaving a page almost at once. Signs of frustration. |
| **LCP / INP / CLS** | Web speed metrics: load time of main content / delay after a click / how much the layout jumps. |
| **Progressive disclosure** | Showing content **in stages**, not all at once. |

---

## 1. One-paragraph summary

- **Problem:** most learning platforms ignore ADHD needs. Research on ADHD learning tools mostly targets **children**. **GenAI for building ADHD-friendly LMS interfaces is unexplored** (pp. 133, 135).
- **What they did:** built **3 LMS prototypes** on the same content (**"Philosophy of Science"**): Base, Manual (designer-made, ADHD-friendly) and AI-generated (ChatGPT-4, Claude, Vercel V0). **22 ADHD adults** tested all three (pp. 136–137).
- **Measures:** SUS, UEQ, 10-question quizzes, Microsoft Clarity behaviour data, and comments (p. 137).
- **Key findings:**
  - **Usability:** AI > Manual > Base on SUS means, but the **overall Friedman test was not significant** (p. 139).
  - **UX (UEQ):** all three **near neutral**; no significant differences (pp. 138–139).
  - **Learning/engagement:** Manual LMS best (quiz mean **6.5** vs AI **5.9**; best Clarity metrics) (pp. 138, 140).
  - **GenAI problems:** LLMs **did not understand system architecture**, used **too much colour**, and produced **irrelevant images**. Heavy human oversight was needed (pp. 136, 140).
- **Conclusion:** AI LMS **most usable**, Manual LMS **most effective**. Recommend **hybrid** AI + human design (pp. 131, 141).

---

## 2. Background and motivation (pp. 131–135)

### ADHD and learning
- ADHD: a common **neurodevelopmental disorder**; persistent **inattention, hyperactivity, impulsivity** (pp. 131–132).
- **30–50%** of children with ADHD have a co-occurring mental health disorder, e.g. depression (p. 132, citing Barua et al.).
- Three forms (citing Ibrahim et al., ages 6–18): **inattentive**, **hyperactive-impulsive**, **combined** (p. 132).
- Students with ADHD: **short attention spans**, easily distracted, struggle with **task organisation and time management** (p. 133).
- **University students with ADHD** (citing Ferguson et al.): often uninformed, hesitant to seek help, **lower GPAs**, higher **dropout** (p. 133).

### Severity screening: ASRS v1.1 (p. 132)
| ASRS score | Range label | Meaning in the paper |
|---|---|---|
| 0–9 | Low negative | Minimal symptoms |
| 10–13 | High negative | Noticeable but manageable |
| 14–17 | Low positive | More prominent; needs targeted support |
| 18–24 | High positive | Severe; likely co-occurring conditions → **excluded** |

- Reason for excluding high-positive people: **to avoid risk** to high-risk individuals in evaluations (p. 132).

### Related work (pp. 133–135)
- **Personalised learning** for neurotypical students: Gardner's multiple intelligences, Dreyfus proficiency stages, adaptive UIs (Bagustari and Santoso), personality-based GUI (Alves et al.) (pp. 133–134).
- **ADHD learning tools reviewed:** AHA (AR for reading/spelling), aTenDerAH (videogame), **FOCUS** wristwatch (discreet vibration/light reminders, randomised to avoid habituation), X5Learn, a therapy app for adolescents, ECHO ADHD (training for physicians) (pp. 134–135).
- **Data visualisation for ADHD** (Tran et al., n = 70): chart embellishments change accuracy and response time for people with ADHD (p. 134).
- **GenAI in education:** e.g. Pesovski et al. (LLM-generated course materials), Logacheva et al. (GPT-4 exercises raised engagement) (p. 135).
- **Gap the authors claim:** GenAI has been used for **content**, but **not for personalised learning interfaces** (p. 133).

### Research questions (p. 133)
- **Primary:** How can AI-driven customisation improve the **effectiveness and usability** of an LMS for people with ADHD, compared with conventional and manually optimised LMSs?
- **Secondary:**
  1. How can user data evaluate a conventional LMS's usability?
  2. What improvements do ADHD students need?
  3. How can GenAI **prompting** be optimised for engaging, usable UIs?
  4. How can the impact of GenAI interfaces on performance and usability be assessed?

---

## 3. Method (pp. 135–137)

### Design: 6-phase DSRM (p. 135)
1. **Problem identification:** surveys and interviews with medically and self-diagnosed adults **18–30** confirmed the need. **No numbers are given for this phase.**
2. **Solution objectives:** pick the best GenAI tools on adaptability, accuracy, usability and integration.
3. **Design and development** of 3 prototypes.
4. **Demonstration** with 22 participants.
5. **Evaluation.**
6. (Communication, implied by DSRM; not described separately.)

### Choosing the AI tools (p. 135)
- **Seven** AI models were tried for UI generation, e.g. **DALL·E, Flux AI, Vercel V0, Claude AI, ChatGPT 4.0**, using three custom prompts.
- **25 UI/UX specialists and non-experts** rated each on **accuracy, detail, artistic quality, relevance, creativity**.
- **Vercel V0 scored highest**; ChatGPT and Claude also did well.
- Final strategy: **Vercel V0 for creativity, Claude for long-term reasoning, ChatGPT for structured output.**

### Design principles used (p. 136)
- **McKnight's 15 design principles** for ADHD (main source).
- **Neuro-Inclusive UX Design Principles** (UXmatters) and **Phalke and Shrivastava's** visual design classification for health apps.
- **Nielsen's 10 usability heuristics**, error-message guidelines, accessibility, visual design, colour schemes.
- **WCAG 2.1.**
- Course content: **"Philosophy of Science"**, chosen to **reduce bias from prior knowledge** (p. 136).

### The 3 prototypes (pp. 136–137, Figs 2, 3, 12)
| | **P1: Base LMS** | **P2: Manual LMS** | **P3: AI-generated LMS** |
|---|---|---|---|
| Built by | Developers (React + Tailwind CSS) | Designers, **no AI** (React + Tailwind) | ChatGPT-4, Claude AI, Vercel V0 + a custom ChatGPT-4 plugin |
| Role | **Control** (typical LMS) | Hand-made ADHD-friendly version | AI-made ADHD-friendly version |
| Features | Login, course list, calendar, assignment tracking | **Simpler navigation, less visual clutter, micro-interactions, focus mode tools, better typography** | **High-contrast navigation, customisable themes, progressive disclosure, accessibility controls** |
| ADHD features | **None** | Based on McKnight, Nielsen, WCAG 2.1, ADHD user input | Based on heuristics, HCI principles, WCAG 2.1 via prompts |
| Problems noted | No cognitive-load reduction, no user feedback | – | LLMs **didn't understand system architecture**, **excessive colour**, **uneven API mapping**; feedback loops helped |

- The Manual LMS **used design changes from Experiment 1** (the Base LMS test) (p. 138).

### Structured prompting pipeline (p. 136; Table 4, p. 143)
Based on an **NIH Stage Model + co-design framework**.

| Stage | Input → output | Example prompt (Table 4) |
|---|---|---|
| **0: Exploratory zero-shot** | Behavioural goals, user needs → page/flow skeletons | Generate a course page for the LMS. |
| **1A: Constraint prompts** | Functional + visual requirements → testable UI variants | Profile page with editable fields, full-width layout, editable picture, save action. |
| **1B: Accessibility & persona prompts** | "ADHD-friendly", contrast/focus, progressive disclosure; persona = ADHD student → neurodiversity-aware output | ADHD-friendly profile page with explicit focus states, accessible colours, a way to save feedback. |
| **3: Deployment templates** | Frozen prompt schema + logging of model/temperature/top-p → reproducibility | – |

- **Standard template (p. 136), paraphrased:** design an [ADHD-friendly] [component] with [accessibility features] and [interaction flow]; optimise for [behavioural objective]; return [output format].

### Participants (p. 137; Table 5 and Fig. 13, p. 143)
| Characteristic | Value |
|---|---|
| **n** | **22** |
| Age | **18–30** (no mean or SD given) |
| Gender | **10 female (45.5%), 12 male (54.5%)** |
| Diagnosis | Table 5: **7 medically diagnosed (31.8%)**, **15 self-diagnosed (68.2%)** via the Mental Health America screening tool |
| ASRS severity (Table 5) | Low negative **3**; high negative **4**; low positive **15**; high positive **0 (excluded)** |
| Education | High school **1**; **undergraduate 20 (90.9%)**; Master's **1** |
| LMS experience | **All** had prior online learning experience |
| Country | **Not stated** (authors are in Sri Lanka) |
| Medication, ADHD subtype | **Not reported** |

### Procedure (p. 137)
- **Everyone started with the Base LMS** (baseline). The order of Manual and AI LMS was **counterbalanced**.
- After each system: **SUS, UEQ, a 10-question quiz** (multiple choice, fill-in-the-blank, true/false), plus **follow-up interviews**.
- **Random attention-check questions** were added to catch careless answers (p. 137).
- **Microsoft Clarity** logged recordings, heatmaps, clicks and scroll depth (p. 137).
- **Session length, quiz difficulty and quiz scoring rules are not reported.**

---

## 4. Results

### 4.1 Usability: SUS (pp. 137–138; Fig. 4)
| | **Base** | **Manual** | **AI** |
|---|---|---|---|
| Median | **56.2** | **75** | **83.8** |
| Mean | **57.95** (also "58") | **73.75** (also "73.8") | **80.11** (also "80.1") |
| SD | **23.35** (highest) | not given | **17.16** (lowest) |
| Range | 20–97.5 | – | 45–100 |
| % rated "excellent" (>80.3) | 22.7% | 36.4% | **63.6%** |
| Other | **40.9% rated it below 51 ("poor")** | Left-skewed: most rated it well | – |
| Above 68 threshold? | **No** | Yes | Yes |

### 4.2 User experience: UEQ (pp. 137–138; Fig. 5)
| | **Base** | **Manual** | **AI** |
|---|---|---|---|
| Mean (neutral = 4.0) | **3.89** | **3.91** | **4.00** |
| Median vs 4.0 | Below | Below | **"Slightly below"** |
| Scales above 4.0 | Dependability **4.19**, Perspicuity **4.07** | Dependability **4.07**, Perspicuity **4.09** | Dependability **4.31**, Novelty **4.07** |
| Lowest scale | Stimulation **3.60**, Novelty **3.58** | Novelty **3.76** | Attractiveness **3.80** |

- **Plain reading:** all three systems gave a **neutral** user experience. The AI LMS was the most **consistent** (narrowest spread) (p. 138).

### 4.3 Statistical tests (p. 139)
**Normality (Shapiro-Wilk, Fig. 7):**
| Measure | Base | Manual | AI |
|---|---|---|---|
| SUS | W 0.939, p 0.185 → normal | W 0.916, p 0.064 → normal | W 0.915, p 0.060 → normal |
| UEQ | W 0.903, p 0.034 → **non-normal** | W 0.953, p 0.362 → normal | W 0.778, p 0.0002 → **non-normal** |

**Friedman test (overall difference across 3 systems, Fig. 6):**
| Measure | χ² | p | Result |
|---|---|---|---|
| SUS | 3.805 | **0.1492** | **Not significant** |
| UEQ | 1.238 | **0.5385** | **Not significant** |

**Post-hoc Wilcoxon signed-rank with Bonferroni (Table 2)** — run "despite non-significant results" because of the small sample:
| SUS pair | W | p | d | adj. p |
|---|---|---|---|---|
| Base vs Manual | 69.5 | 0.0634 | −0.576 | 0.190 |
| **Base vs AI** | 38.5 | **0.0029** | **−0.808** | **0.009** |
| Manual vs AI | 33.5 | 0.0734 | −0.403 | 0.220 |

| UEQ pair | W | p | d | adj. p |
|---|---|---|---|---|
| Base vs Manual | 120 | 0.849 | −0.051 | 1 |
| Base vs AI | 72.5 | 0.225 | −0.274 | 0.675 |
| Manual vs AI | 98.5 | 0.808 | −0.245 | 1 |

- **Only Base vs AI on SUS** was significant, with a **large effect (d ≈ −0.81)** (p. 139).
- **Manual vs Base was NOT significant** on SUS or UEQ.

**Spearman correlation SUS vs UEQ (Table 3):**
| System | ρ | p |
|---|---|---|
| Base | 0.373 | 0.0870 |
| Manual | 0.263 | 0.2365 |
| AI | −0.158 | 0.4836 |
- **No significant correlations.** Usability and UX scores did not move together (p. 139).

### 4.4 Learning outcomes: quiz scores (pp. 137–138; Fig. 11, p. 143)
- Quiz: **10 questions** per system (p. 137).
- **Base:** "high variability"; **no mean or median given in the text** (p. 137).
- **Manual:** **mean 6.5**, higher median and lower variance than Base (p. 138).
- **AI:** **median 6.0, mean 5.9**; more uniform than Base, "comparable" to Manual (p. 138).
- **No statistical test was run on quiz scores.**

**Quiz means by ADHD level (Fig. 11, read from the chart):**
| ASRS group | Base | Manual | AI |
|---|---|---|---|
| High negative | 5.0 | 6.2 | 5.2 |
| Low negative | 6.0 | **7.5** | **7.5** |
| Low positive | 5.5 | 6.5 | 5.9 |
- **Low-negative** (mildest) people scored highest everywhere; **high-negative** scored lowest (p. 140). The authors conclude quiz performance "has not been much positively supported" for the ADHD population (p. 140).

### 4.5 Scores by ADHD severity (p. 140; Figs 8–9)
**SUS mean by group (Fig. 8, read from the chart):**
| ASRS group | Base | Manual | AI |
|---|---|---|---|
| High negative | 52.5 | **87.0** | **91.5** |
| Low negative | ≈77 (label hidden by legend) | 70.0 | 73.8 |
| Low positive | 57.2 | 69.8 | 77.2 |
- People with **milder traits (low negative) gave Base the highest SUS**. The authors say Base suits the **general population** (p. 140).
- **Manual and AI were rated higher by the high-negative group** (p. 140).
- **UEQ by group (Fig. 9):** all bars ≈ **23–24 out of 25**; **no significant differences** (p. 140).
- ⚠️ Groups are tiny (**3–5 people** in the two "negative" groups), so treat this as a hint only.

### 4.6 Behaviour: Microsoft Clarity (p. 140)
| Metric | **P1 Base** | **P2 Manual** | **P3 AI** |
|---|---|---|---|
| Pages per session | 6.7 | **8.62** | 8.52 |
| Scroll depth | 90.4% | – | **94.54%** (highest) |
| **Active time** | 28% | **40% (≈ 4.5 min)** | **21.6%** |
| Rage clicks | – | **0%** | 4% |
| Dead clicks | 26.85% | **11.76%** | **32%** |
| Quick backs | 36.11% | **23.53%** | **56%** |
| Performance score | 77/100 | **82/100** | 80/100 |
| LCP (load) | 7.6 s (slowest) | **4.5 s** | 6.5 s |
| INP (click delay) | 250 ms | 190 ms | **150 ms** |
| CLS (layout jumps) | – | **0** | 0.001 |
| Authors' reading | Attention stuck at **top of pages** → "cognitive fatigue"; frustration | **Attention spread evenly**; best balance | **High exploration but low active engagement**; likely **overwhelming or inconsistent AI content** |

- **Authors' verdict:** **Prototype 2 (Manual) was the most effective LMS** overall (p. 140).

### 4.7 Thematic analysis of comments (p. 140)
A short inductive analysis found **4 themes**:
1. **Orientation & Feedback:** users wanted **clearer navigation** and **transparent results**, e.g. a **back button** and showing **which quiz answers were right or wrong**.
2. **Focus vs. Distraction:** **split reactions** to **animations, focus mode and the study timer**. Some loved them; others found them **"too distracting"**.
3. **Progressive Disclosure:** staged content was liked, because it avoided **showing everything at once** → less overload.
4. **Content Fidelity & Oversight:** AI images and interactive parts were **sometimes irrelevant** and needed **human correction**.

---

## 5. Discussion (pp. 140–141)

### Why did high usability not mean high engagement? (p. 141)
The AI LMS was rated **most usable** but got **less engagement** than the Manual LMS. Three reasons from participant feedback:
1. **Hedonic stimulation vs clarity:** the Manual LMS's **animations, focus mode and timer** were **motivating**. The AI UI was calm and clear (**good for learnability**) but gave **fewer rewarding cues**.
2. **Attention scaffolding:** timers, focus mode and **progressive pacing** helped some, but were "too distracting" for others. → a **trade-off between arousal and cognitive load**.
3. **Content fidelity:** irrelevant AI-generated images and elements **needed human oversight**, which reduced enthusiasm.

### Other discussion points
- The **Base LMS** showed clear problems with **navigation and feedback**. These guided the later designs (p. 141).
- **Prompt engineering** produced user-centred interfaces; **progressive disclosure** and **interactive quiz reviews** were well received (p. 141).
- **Manual LMS slightly outperformed AI on learning outcomes**; AI won on usability (p. 141).

### Recommendations (p. 140)
- Building the AI LMS was **hard**: LLMs have **limited ability to understand a web app's system architecture**.
- This caused **architectural inconsistencies, error propagation and lower reliability**, and needed **substantial human supervision**.
- Use an **AI model that is aware of the web system's architecture**, and test with a **larger, more diverse ADHD cohort**.

### Future work (pp. 140–141)
- **Eye tracking and clickstream analysis** to find design elements that help attention.
- **Longitudinal studies** on knowledge retention and academic performance.
- **Wearable biometric sensors** (EEG, heart rate, galvanic skin response) for **real-time feedback** to adjust attention-retention strategies.
- Interfaces **personalised in real time** from behaviour, matched to each person's **neurocognitive profile**.
- **Specialised AI models** for ADHD learners.
- **Larger studies with medically diagnosed** ADHD students.

### Conclusion (p. 141)
- AI LMS: **highest usability** (SUS and UEQ), "particularly excelling in novelty and engagement".
- Manual LMS: moderate usability, **best effectiveness** (quiz and Clarity).
- Base LMS: **lowest**; preferred only by people with **fewer ADHD symptoms**.
- Authors say **both tailored systems "significantly outperformed" Base** (see inconsistencies below).

---

## 6. Author-stated limitations

There is **no separate limitations section**. Limits are scattered:
- **Small sample (n = 22)** → why post-hoc tests were run despite non-significant Friedman results (p. 139), and why correlations may not reach significance (p. 139).
- **High variability** in ADHD responses (p. 139).
- **LLMs can't grasp system architecture** → inconsistencies, errors, reliability problems; needs human supervision (pp. 136, 140).
- AI-generated **images/interactive elements lacked contextual relevance** (pp. 140–141).
- Calls for **larger, more diverse** cohorts and **medically diagnosed** participants (p. 140), implying the current sample is limited on both.
- Future **longitudinal** work needed (p. 140), implying no long-term data now.

---

## 🚫 What it does NOT show

- **Not real-time adaptivity.** Despite the title, the **"AI" built the interface once, at design time**. Nothing adapted live to a user's attention, behaviour or knowledge. Real-time personalisation is **only future work** (pp. 140–141).
- **Not a large or diagnosed sample.** **n = 22**, and **68.2% were self-diagnosed** with an online screening tool (p. 143).
- **Not people with severe ADHD.** The **high-positive ASRS group was excluded** (p. 132); 15 of 22 were "low positive".
- **Not adolescents.** Participants were **adults 18–30**, mostly **undergraduates (20/22)** (p. 143). ✅ Good match for your users. But **mean age, country, field of study, medication and ADHD subtype are not reported**.
- **Not a proven usability win.** The **overall Friedman test was not significant**. Only one pairwise test (Base vs AI) was significant (p. 139).
- **Not a learning gain.** Quiz scores had **no statistical test**, a single short session, and **no pre-test** (pp. 137–138).
- **Not long-term.** One session per system; **no follow-up** (p. 140).
- **Not independent of order effects.** **Base was always first**, so Manual and AI always came later with familiar content. *(My observation; the authors only say the other two were counterbalanced, p. 137.)*
- **Not which feature mattered.** Manual and AI LMS differ in many features at once, so you **can't attribute effects to any single feature** (e.g. focus mode). *(My observation.)*
- **Not a distraction-blocker study.** No blocking of apps or websites was tested.

---

## 🛠️ UI design guidelines and recommendations from the paper

**Features in the ADHD-friendly prototypes (p. 136):**
- **Simpler navigation.**
- **Less visual clutter.**
- **Micro-interactions** (small animated feedback).
- **Focus mode tools.**
- **Better typography** to reduce cognitive load.
- **High-contrast navigation.**
- **Customisable themes.**
- **Progressive disclosure** (staged content).
- **Accessibility controls.**
- Clear **error messages**, accessible **colour schemes**, Nielsen's heuristics, WCAG 2.1 (p. 136).

**What participants asked for or liked (pp. 140–141):**
- A visible **back button** and **clear navigation**.
- **Show right and wrong answers** after a quiz (results transparency).
- **Staged content**, not everything at once.
- **Interactive quiz reviews.**
- **Animations, focus mode and a study timer**: motivating for **some**, distracting for **others** → make them **optional / adjustable**.
- **Explicit focus states** and **accessible colours** (Table 4 prompt, p. 143).

**What to avoid (pp. 136, 140):**
- **Excessive colour** (a typical AI-generated problem).
- **Irrelevant decorative images** or interactive elements.
- **Overwhelming or inconsistent content** (linked to high quick-backs and dead clicks).
- **Slow loading** (Base LMS LCP 7.6 s coincided with low engagement).

**Process recommendations (pp. 131, 140–141):**
- Use a **hybrid** approach: **AI for speed**, **humans for instructional design and oversight**.
- Use **structured, staged prompts** (zero-shot → constraints → accessibility/persona → frozen template) if you generate UI with AI.
- Balance **stimulation** (rewarding cues) against **cognitive load** (calm clarity).
- Measure **usability AND behaviour/engagement**; they can disagree.
- Future: **eye tracking, clickstream, biometric sensors** for **real-time adaptation**.

---

## ✍️ Ready-to-use sentences

1. In a study with 22 young adults with ADHD, an AI-generated learning platform received the highest mean usability score (SUS 80.11), compared with 57.95 for a standard platform \cite{gunawardana2025}.
2. However, the overall difference in usability between the three platforms was not statistically significant \cite{gunawardana2025}.
3. A manually designed ADHD-friendly platform produced the best engagement and quiz results, even though it was rated slightly less usable \cite{gunawardana2025}.
4. Features such as focus mode, animations and a study timer motivated some users with ADHD but distracted others \cite{gunawardana2025}.
5. Users with ADHD preferred content shown in stages, clear navigation and quiz feedback that shows right and wrong answers \cite{gunawardana2025}.
6. AI tools could generate ADHD-friendly interfaces quickly, but the results needed substantial human oversight \cite{gunawardana2025}.

---

## 📌 Notes for accurate citing

### What the paper CAN support
- Usability and UX scores of **three LMS designs** rated by **22 adults with ADHD**.
- A **significant SUS difference for AI vs Base only** (Wilcoxon, adjusted p = 0.009).
- **Engagement data** (Clarity) favouring the **Manual** design.
- **Qualitative themes:** orientation/feedback, focus vs distraction, progressive disclosure, content fidelity.
- **GenAI limits** for building UIs: architecture problems, colour overuse, irrelevant images.
- A **concrete list of ADHD-friendly UI features** and a **staged prompting pipeline**.

### What it CANNOT support
- "**Adaptive** AI interfaces improve learning for ADHD." The interfaces were **not adaptive at runtime**, and quiz differences were **not tested statistically**.
- "Tailored designs **significantly** beat a standard LMS." True **only for AI vs Base on SUS**.
- "AI interfaces improve user experience." **UEQ showed no significant differences.**
- Claims about **severe ADHD**, **children/adolescents**, or **long-term** use.
- "Focus mode / timers help ADHD learners." Reactions were **split**.

### Wording traps
- Say **"AI-generated interface"**, not "adaptive AI interface" or "AI that adapts to users".
- Say **"higher mean usability ratings"**, not "significantly better usability" (unless you add "vs the base LMS only").
- Say **"participants with ADHD (68% self-identified via an online screener)"**, not "diagnosed students".
- Say **"single-session evaluation"**; avoid "learning gains".
- "Most effective" = the **authors' judgement** from quiz means + Clarity, not a statistical result.

### Honest links to your other papers
- **Hariadi 2026 (rigid distraction blockers):** Gunawardana's **"Focus vs. Distraction" split** (p. 140) points the same way: **one fixed focus tool does not suit every ADHD user**. Fair to cite both for **optional, user-controlled focus features**. Gunawardana did **not** test blockers.
- **Fontaine 2019 and du Plooy 2024 (adaptive e-learning):** those papers cover **content adaptivity** (what to learn next). Gunawardana covers **interface design**. Together they support the two halves of the Study Buddy: **adapt content** + **design the UI for ADHD**. Gunawardana adds **no adaptivity algorithm**.
- **Alonso-Virgós 2026:** both use **WCAG 2.1**. Both studied **timers**: Alonso-Virgós found a **non-flashing visible chronometer** gave the fastest times, while Gunawardana found timers **split opinion**. On **chunked content**, Gunawardana's users **liked progressive disclosure**, while Alonso-Virgós claims segmented text **took longer** (but shows no data for it). Present this as **mixed evidence**.
- **Biedermann 2021, Spiel 2022, Das 2025, Zhu 2026, Tang 2025, Halpin, Gallagher 2023, Parmar 2026, Díaz 2025, Aljedaani 2026, Xu 2025, Faudzi 2023, Kusumasari 2018:** Gunawardana **cites none of them**. Any link is your own synthesis; check each paper before pairing claims.

### ⚠️ Inconsistencies and surprises in the source (check the PDF before quoting)
1. **Diagnosis counts disagree.** Text (p. 137): **4 + 4 = 8 medically diagnosed**, **6 + 8 = 14 self-diagnosed**. Table 5 (p. 143): **7 medically**, **15 self-diagnosed**.
2. **Severity counts disagree.** Table 5: low negative **3**, high negative **4**. Fig. 13 bar chart: low negative **≈2**, high negative **≈5** (p. 143).
   - *My check, not the authors':* weighting the Fig. 8 group SUS means by **Fig. 13's counts (15/5/2)** reproduces the reported means (Manual ≈ 73.7, AI ≈ 80.1). **Table 5's counts (15/4/3)** do not (≈ 73.0, ≈ 79.3). So Fig. 13 may be the correct split.
3. **"Significantly outperformed" is overstated.** The Conclusion says **both** tailored systems significantly beat Base (p. 141). Table 2: **Base vs Manual adj. p = 0.190** (not significant).
4. **Post-hoc after a non-significant omnibus.** Friedman tests were **not significant** (p = 0.149 and 0.538), yet the paper then calls AI "statistically better" from Wilcoxon tests (p. 139). Normally you don't run post-hocs after a non-significant omnibus.
5. **Bonferroni applied twice?** Table 2 gives **adjusted** p-values, but the text compares results to **α = 0.0167**, which is the already-corrected cut-off (p. 139). The text also quotes **p = 0.0085** for Base vs AI, which matches **neither** the table's raw p (0.0029) nor adjusted p (0.009).
6. **Normality summary is wrong.** Text: "most" datasets had p < 0.05. Fig. 7: only **2 of 6** did (p. 139).
7. **SUS medians differ between sections.** AI median **83.8** (p. 138, §4.6.1) vs **"above 85"** (§4.7.2). Manual median **75** (§4.5.1) vs **"around 72"** (§4.7.2).
8. **UEQ "crossing" 4.0.** AI UEQ mean is exactly **4.00**, described as "the first to cross" the neutral benchmark (p. 138). Its **median is below 4.0**.
9. **UEQ scale changes.** Means are ~3.9–4.0 (Fig. 5), but Fig. 9 plots group UEQ averages of **≈23–24 on a 0–25 axis** (p. 140). The scoring is never explained. The UEQ is also normally reported on a −3 to +3 scale; the paper's 4.0 "threshold" suggests a different scoring that is not described.
10. **"Engagement" claim reversed.** The Conclusion says AI LMS excelled "in novelty and **engagement**" (p. 141), but Clarity data and §4.10.1 say AI had **weaker engagement** than Manual (pp. 140–141).
11. **"Seven" AI models**, but only **five are named** (p. 135).
12. **Prompt pipeline skips Stage 2** (Stages 0, 1A, 1B, 3) (p. 136).
13. **ASRS description.** Called an **18-item** questionnaire but scored **0–24** (p. 132). *(My note: an 18-item scale would not normally max out at 24. Check before citing the scoring.)* Also a typo: "low positive (14-1) range" (p. 132).
14. **Why not ANOVA?** The paper says repeated measures rule out one-way ANOVA (p. 139). The usual alternative would be repeated-measures ANOVA; the Friedman choice is fine, but the stated reason is muddled.
15. **"Fails to reach significance (p < 0.005)"** for Base Spearman (p. 139) is a typo; the actual p is 0.087.
16. **Effect size "d"** for Wilcoxon tests is reported (negative values) but **never defined** (p. 139).
17. **Typos:** "Accessability" in keywords (p. 131); "Vercel VO" (should be V0); references [7]/[8] and [38]/[39] are duplicates (pp. 141–142).

---

## BibTeX

```bibtex
@inproceedings{gunawardana2025,
  author    = {Gunawardana, Rashmi and Perera, Michelle and Lakshika, Rashini and Ranasinghe, Chaminda and Karunanayaka, Kasun},
  title     = {Enhancing Adaptive Personalized Learning Interfaces with Generative {AI} for Individuals with {ADHD}},
  booktitle = {IndiaHCI 2025 - The 16th International Conference of Human-Computer Interaction (HCI) Design \& Research (IndiaHCI '25)},
  year      = {2025},
  month     = nov,
  location  = {Delhi, India},
  publisher = {ACM},
  address   = {New York, NY, USA},
  pages     = {131--143},
  numpages  = {13},
  isbn      = {979-8-4007-1848-9},
  doi       = {10.1145/3768633.3770138}
}
```
- All fields are printed on p. 131 (ACM Reference Format box, footer and licence block) and in the running page numbers (131–143).
- `location` is the conference city (IEEEtran uses it for proceedings). `address` is ACM's address, as printed.
- The ISBN is printed with a suffix **"/25/11"**; only the ISBN itself is kept.
- **No editors, series or volume are printed**, so they are left out.
