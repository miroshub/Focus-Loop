# Das et al. 2025: an all-in-one lecture tool for university students with ADHD

> ## ⚡ 30-second version
> - A **4-page** ACM ASSETS '25 paper. It designs and tests **one lecture interface** that puts ADHD supports **inside** the video lecture page (p. 1).
> - Features: **chaptered video**, **AI summaries and quizzes (GPT-3.5)**, **AI chatbot**, **AI mind maps**, **Pomodoro timer with rewards**, notes, slide annotation, TTS, dark mode (pp. 2–3).
> - Built with **user-centred design**: interviews with **5 students with ADHD (~50 min each)**, a Figma prototype, think-aloud with **5 students + 5 experts** (p. 2).
> - Final test: **7 students diagnosed with ADHD + 5 experts**. **SUS 94 (students)** and **92.5 (experts)**, both "excellent" (p. 3).
> - Self-rated support (out of 5): **attention 4.43**, **comprehension 4.29**, **retention 3.86** (p. 3).
> - Key idea: separate focus tools (e.g. **Cold Turkey, Freedom, Pomodoro**) live **outside** the lecture and rely on **self-regulation**. Embedding support cuts **tool-switching** (pp. 1–2).
> - **No control group, no learning test, one short session.** All outcome data are **opinions** (pp. 3–4).

**Paper:** A. Das, A. Constantin and G. Imperatore, "Towards a Technology that Improves Focus, Comprehension, and Retention in E-learning for Higher Education students with ADHD," in *The 27th International ACM SIGACCESS Conference on Computers and Accessibility (ASSETS '25)*, Denver, CO, USA, Oct. 26–29, 2025. New York, NY, USA: ACM, 4 pages. https://doi.org/10.1145/3663547.3759705
**Affiliations:** **Das** and **Constantin**: School of Informatics, **The University of Edinburgh**, UK. **Imperatore**: Computer and Information Sciences, **University of Strathclyde**, Glasgow, UK (p. 1).
**Venue:** ACM ASSETS '25 proceedings. ACM ISBN **979-8-4007-0676-9/25/10**. **4 pages** (p. 1). The PDF does **not** label it as a poster, demo or full paper.
**Licence:** **no Creative Commons licence printed.** Standard ACM notice: free copies for **personal or classroom use**, not for profit. © 2025 held by the owner/author(s) (p. 1).
**Funding:** **not stated.** **Competing interests:** not stated. **Acknowledgements:** none printed.
**Ethics:** **not mentioned at all.** No ethics approval, consent or data-handling statement in the PDF.
**Data/materials:** none shared. No code or prototype link.
**Type:** **design-based / user-centred design (UCD) prototype study** with a **small formative and summative evaluation**: interviews, think-aloud, SUS, 1–5 ratings, thematic analysis (pp. 2–3).
**Page numbers below** are **PDF pages 1–4**. The PDF prints **no page numbers** and no page range.

---

## 🎯 Why it matters for the ADHD Study Buddy

- It targets **your exact users**: **university (HE) students with ADHD** in the **UK** (p. 2). Rare in this literature.
- It argues that **separate focus tools fail** because they sit outside the learning task and need **self-regulation**. It names **Cold Turkey** and **Freedom** blockers (pp. 1–2). This supports building focus help **into** the study app, with the blocker as an **optional extra**.
- It states the gap you fill: existing tools **"are not designed to adapt to moment-to-moment changes in attention"** (pp. 1–2). Das **does not build that adaptivity either**. Your real-time adaptation is the next step.
- It gives a **ready feature list** students asked for: **chunked content, summaries, quizzes, mind maps, gamified rewards, minimal UI** (p. 2).
- A student said the **adjustable Pomodoro timer** helped because focus length changes **day to day** (p. 3). This supports **user-adjustable** session lengths.

---

## 🧩 Jargon in one line

| Term | Plain meaning |
|---|---|
| **HE** | Higher education (university). |
| **UCD** (user-centred design) | Design by involving users at every step: interviews, prototypes, testing, redesign (p. 2). |
| **Low- / high-fidelity prototype** | A rough mock-up (here in **Figma**) / a near-real working app. |
| **Think-aloud** | Users say their thoughts out loud while using the tool. "Cooperative" = the researcher can talk with them. |
| **Formative evaluation** | Testing **during** design to improve it, not to prove it works. |
| **Thematic analysis** | Coding interview text into themes. **Inductive (bottom-up)** = themes come from the data. **Deductive (top-down)** = themes set in advance (pp. 2–3). |
| **SUS** (System Usability Scale) | 10-question usability score, **0–100**. Here **94** and **92.5** are called "excellent" (p. 3). |
| **Pomodoro technique** | Work in timed blocks (classic: 25 min) with short breaks. |
| **ELM** (Edinburgh Language Model) | The University of Edinburgh's platform giving access to a **GPT-3.5**-based model (p. 2). |
| **WCAG 2.2** | Web Content Accessibility Guidelines, the main web accessibility standard (p. 2). |
| **WebAIM** | A free colour contrast checker (p. 2). |
| **TTS** | Text-to-speech: the app reads text aloud (p. 3). |
| **React Tour** | A code library for step-by-step onboarding tours (p. 3). |

---

## 1. One-paragraph summary

- **Problem:** recorded lectures (e.g. **Echo360, Panopto**) are **long and non-interactive**. Students with ADHD struggle to keep attention, understand and remember (p. 1).
- **Gap:** support tools (**Glean, Pomodoro, Cold Turkey, Freedom**) work **outside** the lecture and rely on **self-regulation** and motivation (pp. 1–2).
- **What they built:** one web tool that puts **chapters, AI summaries, quizzes, mind maps, a chatbot and motivational rewards** inside the lecture page (pp. 2–3).
- **How:** UCD in 4 steps: interviews → Figma low-fi prototype → think-aloud formative test → high-fi prototype and evaluation (pp. 2–3).
- **Findings:** very high usability (**SUS 94 / 92.5**) and positive self-ratings for attention (**4.43/5**) and comprehension (**4.29/5**). Retention was lower (**3.86/5**) (p. 3).
- **Conclusion:** embed support **at the heart** of learning tools instead of **retrofitting** accessibility (p. 3).

---

## 2. Background and motivation (pp. 1–2)

### ADHD in university
- ADHD = **inattention, hyperactivity, impulsivity**. Usually diagnosed in childhood but **often continues into adulthood** (p. 1).
- With age, **hyperactivity and impulsivity usually decline**. **Inattention often persists** and becomes more prominent (p. 1).
- HE expects **self-learning and time management**. The move from structured school to self-managed study can bring **poor performance and reduced motivation** (p. 1).

### Why e-learning makes it worse
- HE has shifted towards **e-learning**. Lecture capture (**Echo360, Panopto**) is common (p. 1).
- Recordings are **long and non-interactive** (p. 1).
- When watching passively, attention in students **without ADHD** can drop after **10–15 minutes**. The drop is said to be **stronger with ADHD** (p. 1, citing a teaching handbook [13]).
- Echo360 and Panopto offer **speed controls and captions**, but **no engagement support** and **no splitting into short segments** (p. 1).

### Existing tools and their limits (pp. 1–2)
| Tool / strategy | What it does | Limit stated by authors |
|---|---|---|
| **Glean** | Capture and annotate lectures | Not integrated into the lecture |
| **Pomodoro technique** | Timed work blocks | Relies on self-regulation |
| **Cold Turkey, Freedom** | **Distraction blockers** | Not integrated; rely on self-regulation and motivation |
| All of the above | – | **Do not adapt to moment-to-moment attention**; no interactive elements in the lecture |

- **Their answer:** a **unified** tool. It aims to cut **cognitive load from switching between tools** (p. 2).

---

## 3. Method (pp. 2–3)

### Overall design: user-centred design (p. 2)
| Step | What happened | Who |
|---|---|---|
| **1. Pre-design study** | Semi-structured interviews, **~50 min each**. Inductive thematic analysis | **5 university students with ADHD (S1–S5)**, various subjects, **different UK universities** |
| **2. Low-fi prototype** | Figma mock-up: **Course Library, Lecture List, Lecture Content** | Researchers |
| **3. Formative evaluation** | Think-aloud sessions → redesign | **5 students + 5 experts (E1–E5)** in HCI, Education, Accessibility, Software Engineering |
| **4. High-fi prototype + evaluation** | Cooperative think-aloud, **SUS**, semi-structured interviews, deductive thematic analysis | **7 students diagnosed with ADHD (S1–S7) + 5 experts** in HCI, Accessibility, Education |

- **Not reported:** ages, gender, year of study, ADHD subtype, medication, how diagnosis was checked, session length, the lecture used, how the 1–5 ratings were asked, and who gave them.

### Pre-design themes (p. 2)
Four themes:
1. **Attention-related challenges.** Long recordings are hard. Shorter videos feel easier (S1). Students **zone out even when interested** (S3).
2. **Distractions.** **Notifications and background clutter** made it worse.
3. **Existing adaptive strategies.** **Changing playback speed, captions, self-set goals.** Often **not enough**.
4. **Preferred tool functions** (see table below).

**Features students asked for (p. 2):**
| Requested feature | Purpose |
|---|---|
| **Segment long videos** into topic-based chapters | Shorter, manageable chunks |
| **Summary per segment** | Catch up after drifting off |
| **Embedded interactive quizzes** | Check understanding |
| **Visual aids, e.g. mind maps** | Show links between concepts |
| **Gamified elements** (e.g. "watering a plant" after a segment, S3) | Motivation |
| **Minimal, intuitive interface** (strong theme across all) | Lower cognitive load |

### Design principles (p. 2)
- **Lorna McKnight's ADHD guidelines:**
  - **calm, neutral colour palette** (less overstimulation);
  - **minimalist layouts**;
  - **orderly grouping** of related content;
  - **concise, clearly signposted instructions**.
- **Nielsen's usability heuristics:** consistent feedback, minimalist structure, intuitive navigation, flexible user control.

### Formative feedback → changes (p. 2)
- Students liked it: very straightforward and intuitive (S5); labels, symbols and pictures help (S4).
- An expert (E3) said having everything on **one platform** helps attention.
- **Requested fixes:**
  - **clearer labels** on summaries;
  - **chapter-specific progress indicators**;
  - **moving the transcript** for better usability;
  - a **brief onboarding tutorial**.

### The high-fidelity prototype (pp. 2–3, Fig. 1)
| Feature | Details | Source of idea |
|---|---|---|
| **Segmented video player** | Lecture split into **chapters**; clickable sections on the progress bar | Students (p. 2) |
| **Chapter summaries + quizzes** | Generated with **GPT-3.5 via ELM**; quizzes give **immediate visual feedback** (active recall) | Students (p. 2) |
| **AI mind maps** | Visual map of lecture concepts | Students (p. 2) |
| **AI chatbot** | Context-aware; instant clarification of lecture content | Authors (pp. 1–2) |
| **Accessibility** | **WCAG 2.2**; **high-contrast** colour schemes checked with **WebAIM**; **full keyboard navigation** | Authors (p. 2) |
| **Text-to-speech** | Reads summaries aloud | **Participants suggested** (p. 3) |
| **Slide annotation + structured notes** | Personalise slides, take notes | Participants (p. 3) |
| **Reflective quizzes** | Active learning; build **self-regulation** skills | Authors (p. 3) |
| **Pomodoro timer** | **Customisable** focus and break lengths | Authors (p. 3) |
| **Visual rewards** | Animations and **character badges that grow over time** after timed sessions | Gamification request (pp. 2–3) |
| **Onboarding tutorial** | Built with **React Tour** | Formative feedback (pp. 2–3) |
| **Progress bar / tracker** | Shows completion | Formative feedback (pp. 2–3) |
| **Dark mode, subtitles** | Mentioned in results | Not described in Section 3 (p. 3) |

---

## 4. Results (p. 3)

### 4.1 Numbers
| Measure | Score | Range | Who |
|---|---|---|---|
| **SUS, students** | **94** (mean) | not given | 7 students |
| **SUS, experts** | **92.5** (mean) | not given | 5 experts |
| **Attention support** | **4.43 / 5** | **4–5** | "students" |
| **Comprehension** | **4.29 / 5** | not given | not stated |
| **Information retention** | **3.86 / 5** | **3–5** | not stated |
| **Accessibility** | **no score** | – | – |

- Authors call the SUS scores **"excellent" on the adjective rating** (Bangor et al.) (p. 3).
- Authors say the lower retention score **may be due to the short evaluation** (p. 3).
- *My check, not the authors':* 4.43 = 31/7, 4.29 = 30/7 and 3.86 = 27/7. So the 1–5 ratings were **probably from the 7 students only**.
- **No SDs, no statistical tests, no comparison condition.**

### 4.2 Themes (deductive, 5 predefined) (p. 3)
| Theme | What participants said (paraphrased) |
|---|---|
| **1. Usability** | Intuitive, structured, efficient. Liked the **onboarding tour** (S4) and **clear chapters in decent chunks** (S6). Glad **everything is integrated** instead of separate tools (S1). |
| **2. Attention support** | **Pomodoro timer** and **progress tracker** helped focus. S4 liked **adjusting the timer by how they feel that day**, as 25 min can be too long. S3 found a **full progress bar satisfying**. Experts: the timer builds **structured study habits**. |
| **3. Comprehension** | **Chapter summaries** help after drifting off (S1). **Quizzes during the lecture** break it up and keep attention (S2). Slide annotation also mentioned. |
| **4. Information retention** | **Mind maps** better than "lines and lines of text" (S7). **Quizzes feel like a game** and make you active (S4). |
| **5. Accessibility** | **Dark mode** for late-night study (S2). **Captions** help follow along (S2). **TTS** eases reading when tired, or with **visual stress, dyslexia, ADHD**. |

---

## 5. Discussion and conclusion (pp. 3–4)

- The tool targets three problems: **staying focused**, **processing unstructured content**, **retaining information** in video learning (p. 3).
- Segmented videos, summaries, quizzes and the Pomodoro timer **broke content into manageable parts** and **encouraged re-engagement** (p. 3).
- Participants saw the tool as **"promising"**. That is a **perception**, not a measured effect (p. 3).
- Main message: move from **retrofitting accessibility** to **embedding support** in the core of educational tools (p. 3).
- **There is no separate discussion section.** No comparison with other studies.

### Future work (pp. 3–4)
- Replace the **basic GPT model** output with **validated educational content**, so material stays accurate even when modified by AI.
- **Longitudinal** studies in **real academic settings** with a **more diverse** sample.

---

## 🛠️ UI design guidelines and recommendations from the paper

**Visual and layout (p. 2, from McKnight and Nielsen):**
- **Calm, neutral colour palette** to avoid overstimulation.
- **Minimalist layout.**
- **Group related content** in an orderly way.
- **Short, clearly signposted instructions.**
- **Consistent feedback**, intuitive navigation, **flexible user control**.
- **Clear labels, symbols and pictures** (S4, p. 2).

**Content structure (pp. 2–3):**
- **Split long lectures into short, topic-based chapters**, with clickable markers on the progress bar.
- **Summary at the end of each chapter**, as a "catch-up" after mind-wandering.
- **Quizzes during the lecture**, with **immediate visual feedback**.
- **Mind maps** as a visual alternative to long text.

**Focus and motivation (pp. 2–3):**
- **Pomodoro timer with adjustable focus and break lengths.**
- **Progress indicators**, including **per chapter**.
- **Gamified rewards** that **grow over time** (badges, animations).

**Accessibility (pp. 2–3):**
- **WCAG 2.2**, **high contrast** checked with a contrast tool, **full keyboard navigation**.
- **Text-to-speech**, **captions/subtitles**, **dark mode**.
- **Onboarding tour** for first use.

**Architecture (pp. 1–2):**
- **Put all supports in one place** to avoid switching between tools.

---

## 6. Author-stated limitations (pp. 3–4)

There is **no limitations section**. Two limits appear under **Future Work**:
- **Basic GPT model** → may have limited the **quality and specificity** of summaries, quizzes and chatbot answers.
- **Controlled setting** and **relatively small sample**.
- Also: the lower **retention score** may reflect the **short evaluation** (p. 3).

---

## 🚫 What it does NOT show

- **Not that the tool improves focus, comprehension or retention.** Despite the title, there is **no test score, no control group, no before/after**. Only **self-ratings and quotes** (p. 3).
- **Not real-time adaptivity.** The abstract mentions "adaptive features", but nothing adapts automatically. Only the **timer is user-adjustable**. The authors themselves say existing tools don't adapt to moment-to-moment attention (pp. 1–2), and **their tool doesn't either**. *(My observation.)*
- **Not a test of distraction blockers.** Cold Turkey and Freedom are only **mentioned** as outside tools (p. 1).
- **Not which feature helps.** Everything was tested together, so effects **can't be attributed** to one feature. *(My observation.)*
- **Not a large or described sample.** **7 students**; no age, gender, subtype, medication or diagnosis-check details (p. 3).
- **Not independent testers.** The 5 formative students were said to be the **same people as the interview group** (p. 2). Final students are labelled **S1–S7**, so S1–S5 were **probably the same** again. They helped design it, which may **inflate ratings**. *(My inference; the paper does not say.)*
- **Not long-term.** One controlled session; length not given (pp. 3–4).
- **Not checked for AI accuracy.** No check of GPT-3.5 summaries, quizzes or chatbot answers is reported (pp. 2–4).
- **Not ethically documented.** **No ethics approval or consent statement** in the PDF.

---

## ✍️ Ready-to-use sentences

1. Das et al. designed a lecture tool for university students with ADHD that places chaptered videos, summaries, quizzes and a timer inside one interface \cite{das2025}.
2. They argue that separate focus tools, such as distraction blockers, sit outside the lecture and rely heavily on self-regulation \cite{das2025}.
3. In a small evaluation with seven students with ADHD, the prototype received a mean usability score of 94 on the System Usability Scale \cite{das2025}.
4. Students rated support for attention (4.43 out of 5) higher than support for retention (3.86 out of 5) \cite{das2025}.
5. Students with ADHD valued an adjustable Pomodoro timer, because the length of time they can focus changes from day to day \cite{das2025}.
6. However, the study measured user perceptions only, with no control group or learning test \cite{das2025}.

---

## 📌 Notes for accurate citing

### What the paper CAN support
- **HE students with ADHD** find **long recorded lectures** hard and want **chunked, interactive** content (p. 2).
- A **feature list** co-designed with students: chapters, summaries, quizzes, mind maps, gamified rewards, minimal UI (p. 2).
- **High perceived usability** (SUS 94 / 92.5) of an **integrated** lecture tool in a small sample (p. 3).
- The **argument** that external tools (incl. **distraction blockers**) depend on self-regulation (pp. 1–2).
- Students' **preference for an adjustable timer**, progress bars, dark mode, captions and TTS (p. 3).

### What it CANNOT support
- "The tool **improves** focus/comprehension/retention." Only **self-ratings** exist.
- "**Adaptive** e-learning for ADHD works." Nothing adapts automatically.
- "AI summaries are **accurate**." Not checked; authors call the model **basic** (p. 3).
- "Distraction blockers **don't work**." Not tested; only argued.
- Any claim about **effect size, significance** or **generalisation**.

### Wording traps
- Say **"perceived"** or **"self-rated"** support, not "improved focus".
- Say **"a small formative evaluation (n = 7 students, 5 experts)"**.
- Say **"integrated"** or **"embedded"** supports, not "adaptive".
- The SUS "excellent" label is the **authors' use of Bangor's adjective scale**.

### Honest links to your other papers
- **Gunawardana 2025:** both use **McKnight's ADHD guidelines + Nielsen's heuristics**. Both found **timers/focus tools** liked. Gunawardana adds that they **distracted some** users. Das found **no** negative views, but with **7 people**. Present as **mixed but mostly positive**.
- **Hariadi 2026 (rigid blockers):** Das's point that blockers sit **outside** the task and need **self-regulation** fits with critiques of **rigid** blocking. Das did **not** study blockers. Your synthesis only.
- **Fontaine 2019, du Plooy 2024 (adaptive e-learning):** they cover **content adaptivity**. Das covers **interface supports** with **no adaptivity**. Together they frame your gap: **real-time adaptation inside an integrated interface**.
- **Xu 2026, Spiel 2022:** Das **cites neither**. Any link is your own synthesis.
- Das's reference list includes **none** of the other papers in your theme.

### ⚠️ Inconsistencies and surprises in the source (check the PDF before quoting)
1. **Formative participants.** Section 2.3 says formative think-aloud used **"the same participants who took part in the pre-design studies: five students and five experts (E1–E5)"** (p. 2). But the pre-design study had **only 5 students**, **no experts** (p. 2).
2. **Expert labels change.** Formative: **E1–E5** (p. 2). Final evaluation: **"E1, E2, E5, and two additional experts"** (p. 3). So 2 experts were swapped, **without explanation**. Expert fields also change: formative includes **Software Engineering**; final lists only HCI, Accessibility, Education.
3. **"Adaptive" claim.** The abstract says "embedding accessible **adaptive** features" (p. 1), but no feature adapts automatically.
4. **Claims beyond data.** Abstract: findings suggest the tool can **"reduce cognitive load and improve engagement"** (p. 1). Neither was **measured**. Section 3 says the chatbot is **"significantly improving user autonomy and comprehension"** (p. 2). **No data or test** supports this; it appears **before** the evaluation.
5. **"Relevance" not reported.** The abstract says the prototype was evaluated for **relevance** (p. 1). No relevance result appears.
6. **Rating method missing.** The 1–5 scores (p. 3) have **no described questionnaire**, and the text does not say who rated comprehension and retention.
7. **Diagnosis wording.** Pre-design: "students **with** ADHD" (p. 2). Evaluation: "students **diagnosed** with ADHD" (p. 3). How diagnosis was confirmed is **not stated**.
8. **Weak support for some background claims.** The **10–15 minute** attention claim cites a **teaching handbook** (Davis 2009, [13]). The claim that **video chapters** support attention cites a **YouTube help page** ([22]) (p. 1). The **gamification** claim for "HE students" cites a study on HE students **with autism** ([3]) (p. 2).
9. **Two titles.** The running header on p. 3 reads **"A Supportive E-learning Tool for ADHD in Higher Education"**, unlike the main title (p. 3).
10. **Lowercase "students"** in the title is as printed ("Higher Education students with ADHD") (p. 1). Keep it, or protect capitals in BibTeX.
11. **First author email** is a personal Gmail address, not a university one (p. 1). Not an error, but the affiliation is Edinburgh.

---

## BibTeX

```bibtex
@inproceedings{das2025,
  author    = {Das, Aishee and Constantin, Aurora and Imperatore, Gennaro},
  title     = {Towards a Technology that Improves Focus, Comprehension, and Retention in {E}-learning for Higher Education students with {ADHD}},
  booktitle = {The 27th International ACM SIGACCESS Conference on Computers and Accessibility (ASSETS '25)},
  year      = {2025},
  month     = oct,
  location  = {Denver, CO, USA},
  publisher = {ACM},
  address   = {New York, NY, USA},
  numpages  = {4},
  isbn      = {979-8-4007-0676-9},
  doi       = {10.1145/3663547.3759705}
}
```
- All fields are printed on p. 1 (ACM Reference Format box, footer and copyright block).
- **No page range is printed**, so `pages` is left out. `numpages = 4` comes from "4 pages" in the ACM Reference Format.
- The ISBN is printed with a suffix **"/25/10"**; only the ISBN itself is kept.
- `location` is the conference city (IEEEtran uses it for proceedings). `address` is ACM's address, as printed.
- **No editors, series or volume are printed**, so they are left out.
