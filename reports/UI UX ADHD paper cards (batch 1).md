# UI/UX for ADHD learning tools: paper cards (batch 1)

For the **ADHD Study Buddy** proposal (KH6002CMD). Groups: **A** = design *with* ADHD users · **B** = tested UI rules · **C** = adaptive / AI learning interfaces · **D** = self-regulation tools.

> **Page numbers:** "(p. X)" uses the page number printed on the paper. Zhu and Tang print no page numbers, so for those two it is the PDF page. Aljedaani is printed as pp. 6–17, so its page numbers start at 6.

## Summary table

| Paper | Group | n | One-line finding |
|---|---|---|---|
| Zhu 2026 | A, C | **20** students + **5** experts | Students want GenAI to **scaffold awareness, reflection and emotions**. Experts warn about **over-reliance** and AI that just agrees. |
| Tang 2025 | C | **2** testers | LLM agents can turn dense text into **ADHD-friendly interactive mind maps**. The evidence is very early. |
| Halpin 2025* | A, B | **9** | **Cluttered, unclear IDE screens** overwhelmed ADHD students, and they **blamed themselves**. |
| Parmar 2026 | C, D | **15** | AR + GenAI app showed **upward trends** in engagement and task completion, but **nothing was statistically significant**. |
| Aljedaani 2026 | D, A | focus group **3**, survey **25**, interviews **12** | A virtual fidget spinner **helped some users focus but distracted others**. It must be **optional and customisable**. |
| Faudzi 2023 | B | **20** articles | **Nielsen's heuristics** dominate mobile-learning UI. **Visual representation** and **content organisation** drive cognitive load. |

\*Key is `halpin2025`, but the PDF prints **2025** (see card 3).

---

## 1. Zhu 2026: GenAI to scaffold metacognition in task management

**Cite as:** Z. Zhu, J. Yu, and Y. Luo, "Scaffolding metacognition with GenAI: Exploring design opportunities to support task management for university students with ADHD," in *Proc. 2026 CHI Conf. Human Factors in Computing Systems (CHI '26)*, Barcelona, Spain, Apr. 2026, 24 pp., doi: 10.1145/3772318.3790697. · **Type:** qualitative **co-design sessions** + expert interviews, thematic analysis · **Group:** **A**, C

**Who and how many:** **20** undergraduates with a **diagnosed** ADHD (11 F, 9 M), aged **19–24** (M = 21.4). All were Chinese: 17 in mainland China and 3 abroad (p. 4). Plus **5 ADHD experts** (coaches and intervention specialists) (p. 4). Sessions lasted **70–100 min** and were held in Mandarin (p. 4).

**⚡ Main finding:** Task-management problems sit in **metacognitive knowledge, abilities and emotion**. Students' designs gave **3 directions**: (1) **scaffold task and self-awareness**, (2) prompt **reflective task execution**, (3) support **emotional regulation** (p. 1, p. 17). Experts warned of **over-reliance** and **AI that agrees too much** (p. 14, p. 16).

**🎯 Use it for:** Group A. Students with ADHD can **co-design** their own AI study support, and their ideas differ from expert views.

**🧩 Design lessons for the app:**
- Show **a few subtasks at a time** and reveal the next ones as the user progresses (P17, p. 11).
- Make the AI a **reflective partner**, not an auto-planner: **"Promote reflection, not automation"** (p. 15).
- **Avoid penalty-based feedback**. Experts said it triggers frustration and resistance (p. 13).

**⚠️ Weakness:**
- All participants were recruited on **Chinese social media** and shared a **Mandarin-speaking** background, so the findings may not generalise (p. 16).
- These are **design ideas only**. No system was built or tested (p. 16–17).

**✍️ Ready-to-use sentence:** Co-design work with university students with ADHD suggests that GenAI should prompt reflection on tasks rather than simply automate them \cite{zhu2026}.

---

## 2. Tang 2025: LLM agents as interactive mind-map creators

**Cite as:** K. Tang, K. Chen, Z. Jiang, M. Quinlan, and Y. Cho, "Exploring LLM agents as interactive mind map creators tailored for students with ADHD," in *The 38th Annual ACM Symp. User Interface Software and Technology (UIST Adjunct '25)*, Busan, Republic of Korea, Sep.–Oct. 2025, 6 pp., doi: 10.1145/3746058.3759012. · **Type:** **prototype** (short adjunct paper) + informal initial evaluation · **Group:** **C**

**Who and how many:** **2 researchers** with lived ADHD experience tested the prototype (p. 4). Two lead authors with diagnosed adult ADHD guided the design (p. 3). The team is based at UCL in the UK (p. 1). No ages were reported.

**⚡ Main finding:** A **four-agent** LLM system turns text-based learning material into a clickable mind map. Users can extract details, take quizzes, chat and mark progress (p. 4–5, Fig. 3–4). The testers felt it **reduced text density** and was **engaging** (p. 4).

**🎯 Use it for:** Group C. LLMs can **restructure dense content** into a visual, non-linear, ADHD-friendly format.

**🧩 Design lessons for the app:**
- Show **only the detail the user needs, when they need it**, to avoid overload (p. 4).
- Allow **non-linear exploration** node by node, with **"mark as done"** progress (DG2–DG3, p. 3–4).
- Build in **executive-function support**: task breakdown, progress tracking and key-point extraction (DG3, p. 4).

**⚠️ Weakness:**
- The authors state it has **not had extensive user testing**, and the LLM output **may lack precision** (p. 5).
- **n = 2**, with no measures or statistics (p. 4).

**✍️ Ready-to-use sentence:** Early prototypes show that LLM agents can turn dense text into interactive mind maps for students with ADHD, although user testing is still limited \cite{tang2025}.

---

## 3. Halpin 2025: accessible IDE design, a think-aloud study

**Cite as:** L. Halpin, P. Benachour, T. Hall, A.-M. Houghton, and E. Winter, "Accessible design in integrated development environments: A think aloud study exploring the experiences of students with ADHD," arXiv preprint arXiv:2506.10598v1 [cs.HC], Jun. 2025. *(No DOI or venue is printed in this PDF.)* · **Type:** qualitative **retrospective think-aloud** + Likert questionnaire + short interviews, thematic analysis · **Group:** **A**, B

**Who and how many:** **9** computing undergraduates with ADHD (6 F, 3 M), aged **19–23**, at Lancaster University in the UK (p. 1, p. 5). **Self-diagnosis was accepted** (p. 5). 7 of the 9 mainly used VS Code (p. 5). Data were collected in June–July 2024 (p. 5).

**⚡ Main finding:** Three themes emerged: **self-confidence, interaction and learning** (p. 6). **Busy layouts and pop-ups** overwhelmed students (p. 9), and unclear system status made them **blame themselves** rather than the tool (p. 7–8, p. 12). Students gave the IDE **positive Likert scores** that **contradicted what they said** (p. 7).

**🎯 Use it for:** Group A/B. **Interface design can amplify** ADHD students' self-doubt. Also, **self-report ratings alone can hide usability problems**.

**🧩 Design lessons for the app:**
- **Cut on-screen clutter and pop-ups**, and let users **minimise or hide** panels (p. 9–10).
- **Clearly communicate system state** (running, ready, error type) so users don't blame themselves (p. 8–9, p. 12).
- Offer **personalisation and adaptability**, such as a built-in note-maker (p. 12–13).

**⚠️ Weakness:**
- The authors state the **sample is small** (p. 13). Self-diagnosed participants were included (p. 5).
- This was **one IDE, one university and one Java task**. This file is a **preprint** version.

**✍️ Ready-to-use sentence:** A think-aloud study found that cluttered and unclear interfaces led students with ADHD to blame themselves for problems caused by the tool \cite{halpin2025}.

---

## 4. Parmar 2026: AR + GenAI for engagement and task management

**Cite as:** R. Parmar, S. S. Oyelere, and K. Aruleba, "A user-centred approach to enhancing engagement and task management for ADHD students using AR and generative AI," *Discover Education*, vol. 5, Art. no. 235, 2026, doi: 10.1007/s44217-026-01264-9. · **Type:** **pilot**, design-based research, **within-subjects** (3 conditions), mixed methods · **Group:** **C**, D

**Who and how many:** **15** undergraduates **diagnosed** with ADHD, recruited by purposive sampling at a **UK university** (University of Exeter ethics) (p. 12, p. 24). **No age or gender was reported.** Each did **3 sessions of about 90 min** (p. 13). **5** were interviewed (p. 13).

**⚡ Main finding:** Means rose from baseline to AR to AR + GenAI. Engagement went **40.67 → 54.47 → 69.32 min**, and task completion went **61.60% → 75.57% → 84.80%** (Table 1, p. 14). However, **all ANOVAs were non-significant** (p = **0.265, 0.886, 0.708**) (Table 2, p. 15).

**🎯 Use it for:** Group C/D. **Just-in-time GenAI scaffolding** plus **visible tasks** is a *plausible* support. Cite it as **feasibility evidence, not proof**.

**🧩 Design lessons for the app:**
- Use a **minimalist UI**, **short actionable prompts** and **modular features** that users switch on when needed (p. 6–7).
- Add a **focus timer with gentle cues** and a **"re-entry" prompt after breaks** (p. 8, p. 17–18).
- Make the AI a **"nudge" for the next step**, not an answer engine (p. 18, p. 20).

**⚠️ Weakness:**
- The authors list a **small n (15)**, **novelty effects**, **researcher presence**, **carry-over**, and **no no-tech control** (p. 21–22).
- Some numbers **don't add up** (see Internal inconsistencies).

**✍️ Ready-to-use sentence:** A pilot study of an AR and GenAI study app for students with ADHD found upward trends in engagement and task completion, but none were statistically significant \cite{parmar2026}.

---

## 5. Aljedaani 2026: a virtual fidget spinner in the browser

**Cite as:** W. Aljedaani, A. Wegener, W. Leonard, H. R. Ruiz, and M. M. Eler, "Fidgeting in the browser: An empirical study of a virtual self-regulation tool for ADHD," in *Proc. 23rd Int. Web for All Conf. (W4A '26)*, Dubai, UAE, Apr. 2026, pp. 6–17, doi: 10.1145/3800424.3800446. · **Type:** **participatory design** (focus group) + online survey + **think-aloud interviews** · **Group:** **D**, A

**Who and how many:** A **focus group of 3** and one author with ADHD (p. 8). An **online survey of 25** adults aged 18+, fluent in English (p. 10). **Interviews with 12** aged **18–38** (7 M, 5 F), some formally diagnosed and some self-identified (p. 12). The country is not stated.

**⚡ Main finding:** **23 of 25** fidget with physical objects, and **20** had never fidgeted digitally (p. 11). The spinner **helped some users focus**, but **5 of 12** (P5–P8, P12) said it **could interrupt concentration** (p. 13). The authors give **5 design guidelines** (p. 15).

**🎯 Use it for:** Group D. Self-regulation tools must **balance stimulation and distraction**, and they work best when **user-controlled**.

**🧩 Design lessons for the app:**
- Make the tool **optional**: it should be easy to **toggle on and off** and **move around the screen** (p. 8, p. 10).
- Keep it **unobtrusive**, with a **minimal colour scheme** or **transparency** (p. 8, p. 13, p. 15).
- Provide **brief onboarding**. The hover-to-spin control confused some users at first (p. 13–14).

**⚠️ Weakness:**
- The authors call the **sample small and demographically narrow**, with **short-term reading tasks only** and **visual-only** feedback (p. 15).
- Diagnosis status was mixed, and the survey numbers are inconsistent (see Internal inconsistencies).

**✍️ Ready-to-use sentence:** Users with ADHD found a virtual fidget tool helpful for focus only when it stayed unobtrusive and under their control \cite{aljedaani2026}.

---

## 6. Faudzi 2023: UI design frameworks for mobile learning apps (systematic review)

**Cite as:** M. Ahmad Faudzi, Z. Che Cob, R. Omar, S. A. Sharudin, and M. Ghazali, "Investigating the user interface design frameworks of current mobile learning applications: A systematic review," *Education Sciences*, vol. 13, Art. no. 94, 2023, doi: 10.3390/educsci13010094. · **Type:** **systematic literature review** (PRISMA) · **Group:** **B**

**Who and how many:** **20 articles** from 2020–2022, drawn from ScienceDirect, Emerald Insight and Google Scholar (p. 3–4). The authors are based in Malaysia. **The review is not ADHD-specific**: it covers general learners from preschool to adult (p. 8).

**⚡ Main finding:** **Nielsen's heuristics** were the most used framework (p. 8). The authors list **18 UI criteria categories** (p. 9, p. 14). **Visual representation** (13/20 articles) and **content organisation** contribute most to **cognitive load** (p. 9, p. 12).

**🎯 Use it for:** Group B. It gives an **evidence-mapped set of UI rules** that lower cognitive load on small screens, which the app can adapt for ADHD.

**🧩 Design lessons for the app:**
- **Chunk content**: one concept per screen, and **fewer than 30 words per frame** (Table A1, p. 18).
- Use **at most 2 images per frame**, and **avoid pop-ups, mouse-overs and auto-refresh** (Table A1, p. 19).
- Use **signalling**: highlight key words. Also give users **control of their own pace** (Table 8, p. 13).

**⚠️ Weakness:**
- **Not about ADHD**. It also **excluded gamified, AR, VR and MR apps** (p. 4) and only covers **2020–2022** (p. 3).
- **9 of 20** included studies did **no usability evaluation** (Table 7, p. 12). The review has **no limitations section** of its own.

**✍️ Ready-to-use sentence:** A systematic review of mobile learning apps found that visual representation and content organisation are the UI features that most affect learners' cognitive load \cite{faudzi2023}.

---

## BibTeX

```bibtex
@inproceedings{zhu2026,
  author    = {Zhu, Zihao and Yu, Junnan and Luo, Yuhan},
  title     = {Scaffolding Metacognition with {GenAI}: Exploring Design Opportunities to Support Task Management for University Students with {ADHD}},
  booktitle = {Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems (CHI '26)},
  year      = {2026},
  month     = apr,
  location  = {Barcelona, Spain},
  publisher = {ACM},
  address   = {New York, NY, USA},
  numpages  = {24},
  doi       = {10.1145/3772318.3790697}
}

@inproceedings{tang2025,
  author    = {Tang, Kaiyuan and Chen, Kerui and Jiang, Zhou and Quinlan, Mark and Cho, Youngjun},
  title     = {Exploring {LLM} Agents as Interactive Mind Map Creators Tailored for Students with {ADHD}},
  booktitle = {The 38th Annual ACM Symposium on User Interface Software and Technology (UIST Adjunct '25)},
  year      = {2025},
  location  = {Busan, Republic of Korea},
  publisher = {ACM},
  address   = {New York, NY, USA},
  numpages  = {6},
  doi       = {10.1145/3746058.3759012}
}

% PDF is the arXiv preprint (v1, 12 Jun 2025). No DOI or venue is printed in it.
% The key keeps the "2026" from the file name; the year field follows the PDF.
@misc{halpin2025,
  author        = {Halpin, Luke and Benachour, Phillip and Hall, Tracy and Houghton, Ann-Marie and Winter, Emily},
  title         = {Accessible Design in Integrated Development Environments: A Think Aloud Study Exploring the Experiences of Students with {ADHD}},
  year          = {2025},
  month         = jun,
  howpublished  = {arXiv preprint arXiv:2506.10598v1 [cs.HC]},
  eprint        = {2506.10598},
  archiveprefix = {arXiv},
  primaryclass  = {cs.HC}
}

@article{parmar2026,
  author  = {Parmar, Ritul and Oyelere, Solomon Sunday and Aruleba, Kehinde},
  title   = {A User-Centred Approach to Enhancing Engagement and Task Management for {ADHD} Students Using {AR} and Generative {AI}},
  journal = {Discover Education},
  year    = {2026},
  volume  = {5},
  note    = {Art. no. 235},
  doi     = {10.1007/s44217-026-01264-9}
}

@inproceedings{aljedaani2026,
  author    = {Aljedaani, Wajdi and Wegener, Adrian and Leonard, Weston and Ruiz, Hector Roy and Eler, Marcelo Medeiros},
  title     = {Fidgeting in the Browser: An Empirical Study of a Virtual Self-Regulation Tool for {ADHD}},
  booktitle = {Web4All 2026: 23rd International Web for All Conference (W4A '26)},
  year      = {2026},
  month     = apr,
  location  = {Dubai, United Arab Emirates},
  publisher = {ACM},
  address   = {New York, NY, USA},
  pages     = {6--17},
  doi       = {10.1145/3800424.3800446}
}

@article{faudzi2023,
  author  = {{Ahmad Faudzi}, Masyura and {Che Cob}, Zaihisma and Omar, Ridha and Sharudin, Sharul Azim and Ghazali, Masitah},
  title   = {Investigating the User Interface Design Frameworks of Current Mobile Learning Applications: A Systematic Review},
  journal = {Education Sciences},
  year    = {2023},
  volume  = {13},
  note    = {Art. no. 94},
  doi     = {10.3390/educsci13010094}
}
```

---

## Internal inconsistencies spotted

These are places where a paper disagrees with itself. **Check them before you lean on a number.**

**Halpin (year and version)**
- The PDF prints only **arXiv:2506.10598v1, 12 Jun 2025** (p. 1). **No 2026 date, venue or DOI** appears anywhere, so the "2026" in the file name is not supported by this PDF. If a 2026 published version exists, it is a different file. Cite this one as **2025**.
- RQ1 is worded differently in two places. On p. 2 it asks "How does the design ... impact usability". On p. 13 it asks "Does the UI design ... have an impact on ease of use".
- The abstract calls the work a "participatory approach" (p. 1). The method is actually a think-aloud study with short interviews (p. 4).

**Parmar (several numbers don't fit together)**
- **Table 1 vs Fig. 6 (p. 14):** Table 1 gives engagement of **40.67 / 54.47 / 69.32 min**. The bars in Fig. 6 look **roughly equal** (about 52–56 min), with large error bars. The Fig. 6 caption says "task completion rates" but the figure shows three metrics.
- **Table 1 vs Table 2:** The means differ by about **29 min** while each SD is only about **4.5**. A non-significant **F = 1.39, p = 0.265** is very hard to reconcile with that gap (p. 14–15).
- **Sequential or counterbalanced?** The design is first described as "sequential" (baseline, then AR, then AR + GenAI). The same paragraph then says the order was **counterbalanced** (p. 12).
- **Table 3 percentages (p. 15):** Values such as **35%, 45% and 65%** are impossible as head-counts when **n = 15** (each person is 6.7%).
- **Five interviewees, fifteen voices:** Interviews were held with **5** participants (p. 13). Yet quotes "across the interview corpus" are attributed to **all of P01–P15** (p. 16–19).
- **Missing measures:** **LASSI** and **SUS** are listed as instruments (p. 13), but **no LASSI or SUS results are reported**.
- **Citations that don't match the reference list:** "Martin et al. [7]" (p. 4) points to a Yousefdeh & Oyelere paper. "Akçayır and Akçayır [41]" and "Garzón et al. [42]" (p. 5) both point to Fredricks et al. (p. 24–25). The Pomodoro claim is also cited to [41] (p. 8).

**Aljedaani (survey and interview counts)**
- **Survey denominator:** The authors say n = **25** (p. 10). But every demographic percentage fits **23**, not 25: 8 = 34.8%, 11 = 47.8%, 69.6% male, 52.2% aged 18–24.
- **Openness question:** The answers are **11 + 15 + 3 = 29**, described as "of the 25 respondents" (p. 11). The percentages (37.9%, 51.7%, 10.3%) match **29**.
- **Formal diagnosis:** The text says **8 of 12** interviewees were formally diagnosed (p. 12). **Table 1 shows 9** "Yes" (P1–P4, P7–P11).
- **Diagnosis claim:** The Limitations say they "recruited participants with confirmed ADHD diagnoses" (p. 15). But the survey and interviews also included **self-identified** participants (p. 10, p. 12).
- **Duplicate references:** [22]/[23], [47]/[48] and [53]/[54] repeat each other (p. 16–17).

**Faudzi (search counts and table mismatches)**
- **Search total:** The database counts **37 + 41 + 778 = 856**, but the text says **586** records (Fig. 1 vs text, p. 3–4).
- **Typo:** The text says "Six ... quantitative, six used the **quantitative** method" (p. 8). Table 3 shows the second six are **qualitative**.
- **Table 7 vs text (p. 12, p. 15):** Ref **[50]** is counted among studies that *did* usability testing, but Table 7 lists it under "No Usability Evaluation". Ref **[56]** is counted among studies that did *not*, but Table 7 lists it under "Collect Usability Requirement and Measure Usability".

**Tang (claims vs evidence)**
- The abstract claims improvements in **four key areas** (p. 1). The evaluation section reports **two aspects** (p. 4).
- The abstract uses the word "improvements", but the discussion says the prototype has **not been subjected to extensive user testing** (p. 5).
- It is unclear whether the **2 testers** (p. 4) are the **2 lead authors** with ADHD who guided the design (p. 3). If they are, the evaluation is not independent.

**Zhu**
- **No real inconsistencies found.** Table 1 matches the text: 11 F / 9 M, ages 19–24, expert mean age 35.6. There is one minor typo: "self-exception" for "self-expectation" (p. 14).
