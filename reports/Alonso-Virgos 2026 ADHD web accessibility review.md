# Alonso-Virgós et al. 2026: testing WCAG-based web design choices with adolescents with ADHD

> ## ⚡ 30-second version
> - **26 adolescents aged 14–16** with **combined-type ADHD** did **25 short web trials** comparing two to four versions of a website (pp. 2, 4–6).
> - They tested **7 design areas**: multimedia, sound, background/contrast, text (definitions, abbreviations, memory), links, timers and icons. The **only measure was task time** (plus observation) (pp. 1, 4).
> - **Clear time wins:** **text links** (**3.70 s vs 7.07 s**), **giving definitions** of unusual words (**4.91 vs 8.53 s**), **writing words in full** (no abbreviations; **4.42 vs 7.91 s**), and **explaining things beforehand** (**4.68 vs 9.24 s**) (pp. 8–10).
> - **Plain single-colour background** was fastest (**4.24 s**) vs textured (**6.47 s**) and low-contrast (**6.07 s**) backgrounds (p. 8).
> - **Icons beat word menus** (**4.46 vs 6.22 s**). A **visible, non-flashing timer** was fastest (**4.42 s**) vs no timer (5.66 s) or a hideable one (6.05 s) (pp. 10–11).
> - Authors say some results **contradict WCAG 2.1** (subtitles, contrast, text labels for icons, splitting text) (p. 12).
> - ⚠️ **No statistical tests** at all, **adolescents not university students**, and **many internal number mix-ups**. Use with care.

**Paper:** L. Alonso Virgós, I. Morales Gil, L. Rodriguez Baena, J. Pascual Espada and R. González Crespo, "Exploring Web Accessibility and Usability for Users With Attention Deficit Hyperactivity Disorder: Evaluation of Specific Guidelines and Adaptations," *International Journal of Interactive Multimedia and Artificial Intelligence*, vol. 10, no. 1, e3563, 2026. https://doi.org/10.9781/ijimai.2026.3563
**Affiliations:** Department of Engineering, **Universidad Internacional de La Rioja (UNIR)**, Logroño, Spain (Alonso Virgós, Rodriguez Baena, González Crespo); Department of General Health Psychology, UNIR (Morales Gil); Department of Engineering, **Universidad de Oviedo**, Spain (Pascual Espada) (p. 1). **All Spanish.**
**Timeline:** received **9 Dec 2025**, accepted **26 Jun 2026**, published **13 Jul 2026** (p. 1).
**Licence:** **not printed in the PDF.**
**Funding:** "did not receive external funding" (p. 13). **Conflicts of interest:** none declared (p. 13).
**Ethics:** **no ethics approval, consent or assent statement is printed**, even though participants were **minors (14–16)**. The Acknowledgment thanks participants **and their families** (p. 13).
**Data:** available from the corresponding author **on reasonable request** (p. 13).
**Authors' roles (CRediT, p. 13):** Alonso Virgós led conceptualisation, method, admin, draft; Morales Gil (clinical psychologist) did data curation and investigation; Rodriguez Baena did software, analysis, visualisation.
**Type:** **controlled user-testing study** (A/B-style, each participant used each website version), **quantitative task times + qualitative observation**. Tests **reused and adapted from the team's earlier Down syndrome studies** (pp. 1, 3–4).
**Page numbers below** are **PDF pages 1–14** (the article has no printed page numbers; it uses article number e3563).

---

## 🎯 Why it matters for the ADHD Study Buddy

- It is a rare study that **tests individual web design choices with ADHD users**, one variable at a time, mapped to **WCAG 2.1 criteria** (pp. 4–6). Good evidence for **specific UI decisions**.
- **Direct design wins for a study app:** **inline definitions** of hard words, **avoid abbreviations**, **explain tasks in advance**, **descriptive text links**, **plain backgrounds**, **icons** for menus (pp. 8–11).
- **Timer finding is relevant to study sessions:** a **visible but non-flashing** timer gave the fastest times. Flashing or blinking elements were removed on purpose because they **capture attention involuntarily** (p. 6).
- It argues **WCAG is not enough for ADHD**: some guidelines may not help or may even slow ADHD users (p. 12). That supports **ADHD-specific design and testing** in your app.
- **Big caveat:** participants were **14–16-year-olds**, not university students, and **nothing was tested statistically**.

---

## 🧩 Jargon in one line

| Term | Plain meaning |
|---|---|
| **WCAG 2.1** | Web Content Accessibility Guidelines: the international rulebook for accessible websites. Numbered "success criteria", e.g. **1.4.3 = contrast** (p. 2). |
| **Combined ADHD** | Both inattention **and** hyperactivity-impulsivity symptoms. The most common subtype (**50–70%** of diagnoses) (p. 2). |
| **WISC-IV** | Wechsler Intelligence Scale for Children (ages 6–16). Gives a **full-scale IQ (FSIQ)** and 4 indices (p. 2). |
| **Working Memory Index (WM)** | Ability to hold and use information in mind (p. 3). |
| **Processing Speed Index (PS)** | How fast someone can scan and handle simple visual information (p. 3). |
| **Percentile** | Where you rank out of 100 people. 45th percentile = scored higher than 45%. |
| **"Temporal / temporary gain"** | The paper's main % metric. Defined **inconsistently** (see Inconsistencies). In practice it behaves like **the % time difference between the two versions**. |
| **Task completion time** | Seconds to do the test action, e.g. pause a video or find a link. |
| **Think-aloud** | Participants **say their steps out loud** while working (p. 4). |

---

## 1. One-paragraph summary

- **Problem:** web accessibility guidance lumps all **cognitive disabilities** together. **WCAG 2.1 does not specifically address ADHD**, and there is little evidence on whether its guidelines help ADHD users (pp. 1–2).
- **What they did:** took tests the team had built and validated with **users with Down syndrome**, adapted them, and ran them with **26 adolescents with combined ADHD**. Each test compared an **"accessible" vs "inaccessible"** website version (or 3–4 versions) (pp. 1, 3–4).
- **Measured:** **task completion time** (manually timed) and **observed reactions/comments** (p. 4).
- **Key findings (all descriptive):**
  - Faster with **definitions, full words, prior explanations, text links, plain backgrounds, icons, and a visible static timer** (pp. 7–11).
  - Some results seem to **contradict WCAG 2.1** (p. 12).
- **Conclusion:** consider the **specific cognitive profile of ADHD** and **avoid generalised accessibility assumptions** (pp. 1, 12).

---

## 2. Background (pp. 1–2)

- The team previously ran web accessibility tests with **Down syndrome** users and got "positive results". They **reused the same tests for ADHD**, slightly adapted (p. 1).
- Their assumption: guidelines that worked for Down syndrome are a **"solid foundation"** for ADHD (p. 1). *(This is an assumption, not a finding.)*
- ADHD = difficulties in **concentration, impulse regulation and activity control**, which can hurt web use (p. 2).
- **WCAG 2.1 does not specifically address ADHD** or other cognitive disabilities. Guidelines tend to **group all cognitive disabilities together** (p. 2).
- **Three ADHD profiles:** hyperactive-impulsive, inattentive, combined. **Combined = 50–70%** of diagnoses; inattentive next; hyperactive-impulsive least common (p. 2).
- **Goal:** practical, updated guidelines for web developers, by **grouping ADHD users by shared characteristics** (p. 2).

### Web barriers for combined ADHD listed by the authors (pp. 3–4)
1. **Sustaining attention:** easily distracted by external or internal stimuli.
2. **Restlessness and impulsivity:** rapid, disorganised, unplanned actions.
3. **Following instructions:** long or multi-step processes → **task abandonment**.
4. **Information overload:** many visual elements, **ads, pop-ups, cluttered layouts** raise distraction.
5. **Time management:** losing focus on the main goal, drifting into unrelated activities.

---

## 3. Method (pp. 2–4)

### Participants (pp. 2–3)
| Characteristic | Value |
|---|---|
| **n** | **26** |
| **Age** | **14–16 (adolescents)**: 14 y **38.46%** (≈10), 15 y **30.77%** (≈8), 16 y **30.77%** (≈8) |
| ADHD type | **All combined type** |
| IQ (WISC-IV FSIQ) | Low average (80–89) **15.38%** (≈4); average (90–110) **61.54%** (≈16); high average (111–120) **23.08%** (≈6) |
| Working memory | **46.15% (n = 12) at or below the 45th percentile** → lower WM capacity; 53.85% (n = 14) higher |
| Processing speed | All scored between the **20th and 60th percentile** (Table III) |
| Gender, country, school, recruitment, diagnosis source, medication | **Not reported** |

- **Why WISC-IV, not WISC-V:** for consistency with the team's earlier studies (p. 2).
- WISC-IV reliability as quoted: **.92 VC, .91 PR, .89 WM, .86 PS, .95 FSIQ** (p. 2).

**Working memory percentiles (Table II, p. 3, only the n = 12 low scorers):**
| Percentile | 25 | 30 | 35 | 40 | 45 |
|---|---|---|---|---|---|
| % of sample | 3.85 | 11.54 | 7.69 | 15.38 | 7.69 |

**Processing speed percentiles (Table III, p. 3):**
| Percentile | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 55 | 60 |
|---|---|---|---|---|---|---|---|---|---|
| % of sample | 15.38 | 7.69 | 11.54 | 15.38 | 19.23 | 7.69 | 11.54 | 7.69 | 3.85 |

**Descriptive patterns (p. 3):**
- **Age 16** had **fewer concentration problems on long tasks** than 14–15-year-olds (**25% vs 40%**). No 16-year-old had processing-speed difficulties; some 14- and 15-year-olds did (**33.33% and 20%**).
- **No consistent link** between age and working memory.
- **Mid-range IQ (90–110)** had **fewer** WM and PS difficulties than low or high IQ. But **no consistent pattern** between IQ and task performance.

### Test set-up (pp. 3–4)
- **Two websites** per test: one **accessible**, one **inaccessible**, based on the Down syndrome findings. Some tests used **3 or 4** versions (pp. 4–6).
- Site structure: **HOME page + 5 pages** hosting the tests. Elements: text, audio, images, videos with/without subtitles, configuration options, a form (p. 4).
- A **script** with dialogues and instructions, **adapted to ADHD**, was prepared (p. 4).
- Each participant was tested **individually in a separate room** (p. 4).
- **Order of tests was randomised** per participant to avoid learning effects (p. 4).
- **Think-aloud:** participants **verbalised their steps** (p. 4).
- An **assistant** was present to support autonomy, but **gave no hints**; only explained unfamiliar buttons/phrases (e.g. CONFIGURATION) (p. 4).
- **Time limit: 10 minutes per attempt**, set on professionals' advice. **Breaks** were offered between tests to prevent fatigue (p. 4).
- **Screen recording** captured time and duration, but **all tests were timed manually** (p. 4).
- **Not all participants completed all tests** (comprehension difficulties or fatigue) (p. 4). **Per-trial n is never reported.**
- The authors note participants are **prone to distraction**, so **fatigue or distraction may have affected objectivity** (p. 4).

### The 25 trials and WCAG criteria (pp. 4–7)
| Trials | Area | What was compared | WCAG criteria cited |
|---|---|---|---|
| **1–6** | Multimedia | 31-second videos; combinations of **audio, subtitles, visible narrator**. Task: **pause the video** when a red triangle and blue circle appear together | **1.2.2** |
| **7–9** | Sound | Messages at **15 dB** and **20 dB**, with/without background noise; with sound controls vs autoplay | **1.4.7** (low/no background audio) |
| **10–12** | Content design | **A: plain single-colour background**; **B: textured background**; **C: plain but low colour contrast** | **1.4.3** (contrast), **1.3.1** |
| **13–14** | Text: unusual words | **Definition given** when needed vs **not given** | **3.1.3** |
| **15–16** | Text: abbreviations | **Full word** vs **abbreviation** | **3.1.4** |
| **17–18** | Text: memory/reading | Memory test on vocabulary; **explanation given 30 minutes before** vs not | **3.1.5** (reading level); also 1.4.10 reflow, 1.4.12 text spacing (discussed) |
| **19–20** | Links | **Text link** available vs **manual action** needed | **2.4.4**, **2.4.9** (link purpose) |
| **21–23** | Timers | Questionnaire with **visible chronometer** vs **no chronometer** vs **chronometer that can be hidden** | **2.2.1** (timing adjustable), **2.2.2** (pause, stop, hide) |
| **24–25** | Icons | Online purchase task; menu with **icons** (A) vs **words** (B) | **1.1.1** (text alternatives) |

- **Timer design detail (p. 6):** all **flashing/pulsing effects were removed** from the chronometer (e.g. blinking colons), because blinking acts as **involuntary attention capture** for combined ADHD and raises cognitive load.

---

## 4. Results (pp. 7–12)

**All results are averages, SDs, fastest and slowest times. No significance tests were run.**

### 4.1 Multimedia, trials 1–6 (p. 7; Figs 1–2)
| Website | Set-up (as stated in Results) | Mean time | "Temporary gain" as printed |
|---|---|---|---|
| **Web B** | Narrator only, **no audio, no subtitles** | **3.59 s** (fastest) | 28.22% |
| Web A | Narrator + audio + subtitles | 5.01 s | 50.27% |
| Web C | Narrator + subtitles, no audio | 7.23 s | 60.72% |
| Web D | Audio + subtitles, **no narrator** | **9.15 s** (slowest) | 9.15% |
- **No one failed** to complete these tests (p. 7).
- **Authors' reading:** sites **with a narrator** did better than the one without (Web D) (p. 7).
- ⚠️ The four "websites" don't match the six-trial design described in Methods (p. 4). See Inconsistencies.

### 4.2 Sound, trials 7–9 (p. 7; Figs 3–4)
| Website | Condition | Mean | SD | "Temporal gain" |
|---|---|---|---|---|
| **A** | **20 dB** (quiet baseline) | **4.10 s** | 0.70 | – |
| B | 15 dB (slight background noise, per p. 7 note) | 4.75 s | 1.03 | −13.65% |
| C | **20 dB with background noise** | **5.89 s** | 1.50 | **−30.30%** |
- **No unfinished tests**; none over the limit (p. 7).
- **Authors' reading:** Website A suits ADHD best (**least time**). C was hardest (information processing, impulse control) (p. 7).

### 4.3 Content design / background, trials 10–12 (p. 8; Figs 5–6)
| Website | Background | Mean time | "Temporary gain" as printed |
|---|---|---|---|
| **A** | **Plain single colour** | **4.24 s** (fastest) | 52.63% |
| B | **Textured** | **6.47 s** (slowest) | 43.08% |
| C | Plain, **low colour contrast** | 6.07 s | 52.63% |
- **Authors' reading:** plain backgrounds give a **simpler, neutral** environment. Textured and low-contrast sites were **harder** and **slower** (pp. 5, 8).

### 4.4 Textual content, trials 13–18 (pp. 8–10; Figs 7–12)
| Test | Better version | Time | Worse version | Time | "Gain" | Unfinished |
|---|---|---|---|---|---|---|
| **Unusual words (13–14)** | **Definition given** | **4.91 s** | No definition | 8.53 s | 73.80% | A 0.26%, B 1.56% |
| **Abbreviations (15–16)** | **Full word** | **4.42 s** | Abbreviation | 7.91 s | 78.82% | None |
| **Memory (17–18)** | **Explanation 30 min before** | **4.68 s** | No prior explanation | 9.24 s | **97.55%** | A 0%, B 2.08% |
- **Authors' reading:**
  - Definitions **at the right moment** help ADHD users process new words (p. 9).
  - **Avoid abbreviations**; use clear language and contextual aids (p. 9).
  - **Prior explanations** help retention and retrieval from **working memory** (p. 10).

### 4.5 Links, trials 19–20 (p. 10; Figs 13–14)
| Website | Mean time |
|---|---|
| **A: text link available** | **3.70 s** |
| B: no link (manual action) | 7.07 s |
- "Almost twice as fast" with links; "gain" **90.94%** (p. 10).
- **No unfinished tests** (p. 10).

### 4.6 Timers, trials 21–23 (pp. 10–11; Figs 15–16)
| Website | Timer | Mean | SD | Slower than fastest by | Faster than slowest by |
|---|---|---|---|---|---|
| **A** | **Visible chronometer (non-flashing)** | **4.42 s** | 0.81 | 1.34 s | 1.95 s |
| B | **No** chronometer | 5.66 s | 1.53 | 2.46 s | 3.52 s |
| C | Chronometer **can be hidden** | 6.05 s | 1.78 | 2.97 s | 3.37 s |
- **No unfinished tests**; none over the limit (p. 11).
- **Authors' reading:** a **non-flashing visible timer may help this group keep focus**. B was slightly better than C (p. 11).
- Section M (p. 12): A had a **26.94%** gain and B **6.44%**, both vs C.

### 4.7 Icons, trials 24–25 (p. 11; Figs 17–18)
| Website | Menu | Mean | SD | Slower than fastest by | Faster than slowest by |
|---|---|---|---|---|---|
| **A** | **Icons** | **4.46 s** | 1.29 | 2.11 s | 3.04 s |
| B | Words | 6.22 s | 2.19 | 2.95 s | 3.19 s |
- "Gain" **39.58%** for icons; **no unfinished tests** (p. 11).
- **Authors' reading:** icons may **reduce cognitive load** and speed up processing (p. 11).

### 4.8 Summary of "temporal gains" (Sections H–N, p. 12)
| Area | Gain as stated (p. 12) |
|---|---|
| Multimedia | 28.22% (audio+video+narrator); 50.27% (+subtitles); 60.72% (video+subtitles+narrator) |
| Sound | 13.65% (B), 30.30% (C), vs A |
| Background | 43.08% (A) and 52.63% (C), vs B |
| Definitions | 73.80% |
| Memory | 97.55% |
| Links | 90.94% |
| Timer | 26.94% (A), 6.44% (B), vs C |
| Icons | 39.58% |

---

## 5. Conclusions: where results "contradict" WCAG 2.1 (p. 12)

| WCAG guideline | What WCAG suggests | What the authors say they found |
|---|---|---|
| **1.2.2** (multimedia alternatives) | Provide **subtitles** | **Subtitles + video took longer** than video without subtitles |
| **1.4.3** (contrast) | **Adequate contrast** text vs background | A **low-contrast** design did better than a **high-contrast design with a textured background** |
| **1.1.1** (text alternatives) | **Text labels** for icons | **Icons without text labels** were more efficient |
| **3.1.5** (reading level) | **Split long content** into smaller sections | **Segmented content took longer** than longer continuous content |

- **Authors' explanations:** difficulty **telling apart visual elements** among many (contrast); icons **reduce text-processing load**; some ADHD users may find **continuous text easier to retain** (p. 12).
- **Overall message:** WCAG 2.1 gives general guidance, but **not every recommendation fits every profile**. Designers should adapt to ADHD (p. 12).

---

## 6. Author-stated limitations

There is **no limitations section**. Only scattered points:
- **Not all participants completed all tests** (comprehension or fatigue) (p. 4).
- Participants are **prone to distraction**; **fatigue or distraction may have affected objectivity** (p. 4).
- Test order and procedure **varied per participant** due to their diverse needs (p. 4).
- Tests were **reused from Down syndrome research**, though adapted (pp. 1, 3).

---

## 🚫 What it does NOT show

- ⚠️ **NOT university students.** Participants were **adolescents aged 14–16**. Your Study Buddy targets university students. **Flag this every time you cite it.**
- **Not statistically tested.** **No t-tests, no ANOVA, no p-values, no effect sizes, no confidence intervals.** The words "significant" and "significantly" are **descriptive only** (pp. 7–12).
- **Not other ADHD types.** **Combined type only** (p. 2). Inattentive-type users might respond differently.
- **Not a big or described sample.** **n = 26**, and **per-trial n is not reported**. Gender, country, recruitment, diagnosis source and **medication** are **not reported** (pp. 2–4).
- **Not learning or comprehension.** The outcome was **seconds to finish small tasks**, not learning, accuracy, satisfaction or UX scores (p. 4). Errors and satisfaction were planned for icons (p. 7) but **not reported**.
- **Not long tasks or real study sessions.** Average times were **3.6–9.2 seconds** per trial (pp. 7–11).
- **Not the segmentation claim.** The Conclusion says segmented text took longer, but **no segmented-text trial results are shown** (p. 12).
- **Not ethically documented.** No ethics approval or consent/assent statement for **minors** (p. 13).
- **Not independent replication.** Same team built, reused and evaluated its own tests.

---

## 🛠️ UI design guidelines and recommendations from the paper

**Supported by the trial times (pp. 7–12):**
1. **Give definitions of unusual words right where they are needed** (WCAG 3.1.3).
2. **Write words in full; avoid abbreviations** (3.1.4).
3. **Explain tasks or content in advance** (prior explanations helped memory) (3.1.5).
4. **Use clear, descriptive text links** so users don't have to work out actions manually (2.4.4, 2.4.9).
5. **Use plain, single-colour backgrounds.** **Avoid textured backgrounds** (1.4.3, 1.3.1).
6. **Keep enough colour contrast** (low contrast slowed users vs the plain site) (1.4.3).
7. **Keep background audio low or absent**; offer **volume control** (1.4.7).
8. **Use a narrator** (visible or audio guide) for multimedia instructions (1.2.2).
9. **Icons can work well for menus**, even without labels, for this group (1.1.1).
10. **If you show a timer, make it static: no flashing or blinking digits or colons** (2.2.2). Let users **control** time-based elements (2.2.1).

**Recommended in the text (pp. 3–6, 12):**
- **Clear, concise information** and **straightforward language**; avoid jargon (p. 5).
- **Break information into digestible sections** with **visual cues or bullet points** (p. 5). *(Note: the Conclusion later says segmentation slowed users; see Inconsistencies.)*
- **Avoid ads, pop-ups and clutter** that overload attention (p. 4).
- **Visually simple layouts, clear organisation, suitable contrast** to reduce cognitive load (p. 5).
- **Short, clear instructions**; avoid long multi-step processes (p. 3).
- **Allow breaks** to manage fatigue (p. 4).
- **Don't assume general cognitive-disability guidelines fit ADHD**; design and test for the ADHD profile (pp. 1, 12).

---

## ✍️ Ready-to-use sentences

1. In a study with 26 adolescents with combined-type ADHD, tasks were completed faster when unusual words were defined and abbreviations were avoided \cite{alonsovirgos2026}.
2. The same study found that descriptive text links roughly halved task time for adolescents with ADHD \cite{alonsovirgos2026}.
3. A plain single-colour background led to faster task times than a textured or low-contrast background \cite{alonsovirgos2026}.
4. A visible timer without flashing elements was associated with the fastest task times \cite{alonsovirgos2026}.
5. The authors argue that some WCAG 2.1 recommendations may not suit users with ADHD, although their results were descriptive only \cite{alonsovirgos2026}.
6. These findings come from adolescents aged 14 to 16, so they may not transfer directly to university students \cite{alonsovirgos2026}.

---

## 📌 Notes for accurate citing

### What the paper CAN support
- **Descriptive** evidence that ADHD adolescents were **faster** with definitions, full words, prior explanations, text links, plain backgrounds, icons and a static visible timer.
- The **argument** that WCAG 2.1 does **not specifically address ADHD** and that generic cognitive-accessibility advice may not fit.
- The idea that **flashing/blinking UI elements capture attention involuntarily** in combined ADHD (authors' rationale, p. 6).
- A **list of web barriers** for combined ADHD (attention, impulsivity, instructions, overload, time management) (pp. 3–4).

### What it CANNOT support
- "**Significantly** faster" in a statistical sense. **No inference tests.**
- Anything about **university students** or **adults**.
- Anything about **learning outcomes**, **satisfaction** or **long study sessions**.
- "**Subtitles hurt** ADHD users" or "**splitting text hurts**". Both rest on **confused or missing data** (see below).
- "**Low contrast is better**." The **plain site with normal contrast** was fastest; low contrast only beat the **textured** site.

### Wording traps
- Say **"completed tasks faster"** or **"shorter average task times"**, not "significantly improved performance".
- Say **"adolescents (14–16) with combined-type ADHD"**, not "ADHD users" in general.
- Avoid quoting the **"temporal gain" %** figures. Quote **mean seconds** instead; they are clearer and consistent.
- Say the authors **"argue"** that results contradict WCAG; don't say WCAG was "disproved".
- The first author's surname is printed **"Alonso Virgós"** on the title page and "please cite" box, but **"Alonso-Virgós"** in the team's own reference list (pp. 1, 13).

### Honest links to your other papers
- **Gunawardana 2025:** both apply **WCAG 2.1** to ADHD.
  - **Age gap:** Gunawardana = **adults 18–30**; Alonso-Virgós = **adolescents 14–16**.
  - **Timers:** Alonso-Virgós: visible **static** timer was fastest. Gunawardana: timers **split opinions** (some found them too distracting). → **offer a timer, keep it non-flashing, make it optional.**
  - **Chunking:** Gunawardana's users **liked progressive disclosure**; Alonso-Virgós **claims** segmented text took longer (no data shown). → mixed evidence.
  - **Clutter/colour:** Gunawardana's users and authors disliked **excessive colour and clutter**; Alonso-Virgós found **textured backgrounds** slowest. → consistent.
- **Hariadi 2026 (rigid distraction blockers):** Alonso-Virgós did **not** test blockers. But its **user-controllable timer** condition (2.2.1) fits the general theme of **giving users control**. Note that the **hideable timer was actually the slowest** here (p. 11), so don't over-claim that control always helps.
- **Fontaine 2019 / du Plooy 2024:** no adaptivity in this paper. It is **static design guidance**, not adaptive learning.
- **Spiel 2022, Das 2025, Zhu 2026, Tang 2025, Halpin, Gallagher 2023, Parmar 2026, Díaz 2025, Aljedaani 2026, Xu 2025, Faudzi 2023, Kusumasari 2018, Biedermann 2021:** **none are cited** by this paper. Any link is your own synthesis.

### ⚠️ Inconsistencies and surprises in the source (check the PDF before quoting)
1. **No statistics, but "significant" everywhere.** E.g. "significant differences" for words, memory, links (pp. 8–10). **No tests were run.**
2. **"Temporal gain" has four different definitions:**
   - % of **participants** who beat the average time (p. 7, multimedia);
   - time difference vs the **average** (p. 7, sound);
   - vs the **fastest** time (p. 11, timers);
   - improvement vs the **slowest** time (p. 11, icons).
   - *My check, not the authors':* the printed % values match **the relative time difference between versions**. E.g. links: (7.07 − 3.70) / 3.70 ≈ 91% (printed 90.94%); definitions: (8.53 − 4.91) / 4.91 ≈ 74% (printed 73.80%); memory: (9.24 − 4.68) / 4.68 ≈ 97% (printed 97.55%). In the figures, the gain line is **highest on the slower site**. So a big "gain" means a **big gap**, not a benefit to one site.
3. **Multimedia design vs results don't match.** Methods: **3 pairs of trials** (with/without narrator) (p. 4). Results: **4 websites (A–D)** with different combinations (p. 7).
   - Section H (p. 12) assigns 28.22% to "audio + video + narrator", but p. 7 assigns 28.22% to **Web B (narrator, no audio or subtitles)**.
   - *My check:* the printed gains fit (site time − 3.59) / site time: **A 28%, C 50%, D 61%**. The text instead gives 50.27% to A, 28.22% to B, 60.72% to C, and **9.15% to D** (the same number as D's time, 9.15 s, possibly a copy error).
4. **The "narrator helps" conclusion is shaky.** The fastest site (**Web B, 3.59 s**) had **only a narrator**; the slowest (**Web D, 9.15 s**) had **audio + subtitles**. The paper doesn't separate these factors.
5. **Subtitles conclusion uses the wrong numbers.** The Conclusion (p. 12) says subtitles made users slower and cites "Website C … **5.89 s**, followed by B and A". **5.89 s is from the sound test**, not the multimedia test.
6. **Contrast trial labels are swapped.** p. 8: A gain 52.63%, B 43.08%, **C also 52.63%**. Section J (p. 12): **43.08% for A** and 52.63% for C, both "compared to version B". *My check:* (6.47 − 4.24) / 4.24 ≈ 52.6% (B vs A) and (6.07 − 4.24) / 4.24 ≈ 43.2% (C vs A).
7. **Contrast "contradiction" is overstated.** Results say low contrast made the site **harder** (pp. 5, 8). The Conclusion says low contrast beat **high-contrast with texture** (p. 12). The **plain, normal-contrast** site was fastest.
8. **Abbreviation result is reversed in the text.** Methods: one site had the abbreviation, the other the full word (p. 5). Results: **A = full word (4.42 s)**, **B = abbreviation (7.91 s)**. Then the text says "the **presence** of abbreviations facilitated faster processing" (p. 9), the opposite of its own data and its own advice to avoid them.
9. **Segmentation claim has no data.** The Conclusion cites a **segmented-content** test (3.1.5) with longer times (p. 12), but **no such trial is reported** in Results. Also, the background section **recommends** breaking text into sections (p. 5).
10. **Sound conditions disagree.** Methods: 15 dB **with** slight noise, 15 dB **without** noise, and 20 dB (p. 5). Results: A = 20 dB, B = 15 dB, **C = 20 dB with background noise** (p. 7). The **sound-adjustment tools vs autoplay** comparison (p. 5) is **never reported**, yet Section I credits "volume control and adjustment tools" (p. 12).
11. **Time limit: minutes or seconds?** Methods: **10 minutes** per attempt (p. 4). Results: no tests **"exceeded 10 seconds"** (pp. 7, 10, 11).
12. **Task times vs 31-second videos.** Multimedia videos were **31 s long**, but mean times were **3.6–9.2 s** (pp. 4, 7). What exactly was timed is **not explained**.
13. **Impossible unfinished percentages.** With 26 people, one non-completion = **3.85%**. Yet the paper reports **0.26%, 1.56% and 2.08%** unfinished (pp. 9–10). Per-trial n isn't given, so these can't be checked.
14. **"No unfinished tests" vs Methods.** Methods say **not all participants completed all tests** (p. 4). Most Results sections say **no tests were unfinished**.
15. **Timer sections disagree.** §F (p. 11): A −21.97%, "B and C −26.92% respectively" (one number for two sites). §M (p. 12): A **26.94%**, B **6.44%**, vs C.
16. **Figure labels.** "WEB B 1/2/3" are said to mean Websites B, C, D (pp. 7–8, 11). Fig. 1's legend lists **"WEB B 3" twice** and **no "WEB B 2"** (p. 7).
17. **IQ table overlaps.** Table I: "70–79 Low" and "**Less than 79** Very low" (p. 2).
18. **"Two websites: one accessible, one inaccessible"** (p. 4), but several tests used **3–4** versions.
19. **Funding.** "No external funding" (p. 13), yet the CRediT statement credits González Crespo with **"Funding acquisition"** (p. 13). Not a strict contradiction, but unclear.
20. **Typos:** a stray "26" starts §III.D (p. 5); "Website An" (p. 11); WISC index abbreviations are Spanish-style (CV, RP, MT, VP) (p. 2).

---

## BibTeX

```bibtex
@article{alonsovirgos2026,
  author  = {Alonso Virg{\'o}s, Luc{\'i}a and Morales Gil, Isabel and Rodriguez Baena, Luis and Pascual Espada, Jord{\'a}n and Gonz{\'a}lez Crespo, Rub{\'e}n},
  title   = {Exploring Web Accessibility and Usability for Users With Attention Deficit Hyperactivity Disorder: Evaluation of Specific Guidelines and Adaptations},
  journal = {International Journal of Interactive Multimedia and Artificial Intelligence},
  year    = {2026},
  volume  = {10},
  number  = {1},
  pages   = {e3563},
  doi     = {10.9781/ijimai.2026.3563}
}
```
- All details are from p. 1 (header, title block, DOI/eLocator box and "Please cite this article as" box).
- `pages` holds the **article number (eLocator e3563)**. **No page range is printed.**
- Names are spelled as in the **title-page byline** ("Rodriguez Baena" without accent or hyphen). The author bio on p. 14 spells it "Rodríguez-Baena"; the team's reference list uses "Alonso-Virgós" with a hyphen.
- Compound surnames are written "Surname Surname, Firstname" so BibTeX keeps both parts together.
