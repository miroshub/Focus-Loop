# Strukova et al. 2023: knowledge inference algorithms (BKT, PFA, Elo, DKT) in a geometry puzzle game

**Page numbers:** the paper prints pages as **21:1 to 21:23**. Below, "p. N" means printed page 21:N (same as PDF page N). Pages 20–23 are mostly references.
**Source file:** `C:\Users\2004o\OneDrive\Documents\Uni & Study\New papers\3614436.pdf`

---

## Full citation (as printed, p. 1)

Sofia Strukova, José A. Ruipérez-Valiente, and Félix Gómez Mármol. 2023. Adapting Knowledge Inference Algorithms to Measure Geometry Competencies through a Puzzle Game. *ACM Trans. Knowl. Discov. Data.* 18, 1, Article 21 (September 2023), 23 pages. https://doi.org/10.1145/3614436

- **Journal:** ACM Transactions on Knowledge Discovery from Data (TKDD), Vol. 18, No. 1, Article 21. ISSN 1556-4681 (p. 1 footer).
- **Affiliation:** Department of Information and Communication Engineering, University of Murcia, Spain (p. 1).
- **Funding:** REASSESS project (grant 21948/JLI/22), Seneca Foundation, Region of Murcia (p. 1).
- **Dates:** received 3 Aug 2022; revised 27 Jun 2023; accepted 28 Jul 2023 (p. 23).
- **Licence:** standard ACM notice, publication rights licensed to ACM; no Creative Commons licence printed (p. 1).

---

## TL;DR

The authors take four standard knowledge-tracing ("knowledge inference") algorithms, which are mostly used in intelligent tutoring systems: Bayesian Knowledge Tracing (BKT), Performance Factors Analysis (PFA), Elo and Deep Knowledge Tracing (DKT). They adapt them to **Shadowspect**, an MIT 3D geometry puzzle game used as a game-based assessment (GBA). Using interaction logs from **322 US 7th- and 10th-grade students**, they predict whether each puzzle attempt is correct. They test two set-ups: all knowledge components (KCs, i.e. geometry skills) weighted equally, and certain KCs **prioritised**. All four algorithms work reasonably well (AUC 0.72–0.89, accuracy 0.84–0.94, F1 0.91–0.97). **Elo is the best** (AUC 0.89, accuracy 0.94, F1 0.97 without prioritisation). **All algorithms do slightly worse when KCs are prioritised**, which the authors put down to information loss because the game's KCs are highly correlated (Table 1, p. 13; Sections 4.1, 5.2). They then use Elo to estimate per-puzzle difficulty and per-student competency for teacher-facing formative assessment (Section 4.2, Figs. 3–4).

---

## Research questions / aims (Section 3.1, p. 5)

- **RG1:** Adapt and compare knowledge inference algorithms in Shadowspect. Measure how well they predict student performance and model knowledge using **AUC, accuracy and F1**. Test how **including or excluding (prioritising) KCs** affects performance.
  - *Note:* RG1 says "four different" algorithms but lists only "BKT, PFA, DKT". Elo is missing from that list, although it is included everywhere else (p. 5).
- **RG2:** Evaluate the best algorithm from RG1 in more depth: **accuracy per puzzle, accuracy per user, puzzle difficulty and student competence**. The aim is to support personalised feedback in game-based learning (p. 5).
- **Broader aim** (Section 1, p. 3): to be, as far as the authors know, the first study to adapt and compare these algorithms in GBA. It also extends their earlier work [47], which applied BKT, PFA and Elo to Shadowspect **without** separating or prioritising KCs.

---

## Method

### Study design
- **Secondary analysis of existing game logs** comparing algorithms' predictive performance. It is an observational data-mining study, not an experiment with conditions for students (Sections 3.3–3.5, pp. 6–8).
- Six-step pipeline (Fig. 2, p. 8): (1) students play; (2) data collection in MySQL; (3) compute variables; (4 / 4') run BKT, PFA, Elo, DKT **with** and **without** KC prioritisation; (5) choose the best algorithm and configuration; (6) compute extra metrics (puzzle difficulty, user competency).

### Setting and game (Section 3.2, pp. 5–6; Fig. 1)
- **Shadowspect**, developed at the MIT Playful Journey Lab. Students build 3D shapes from primitives (cubes, pyramids, ramps, cylinders, cones, spheres) to match given silhouettes. They can rotate the camera, use a "Snapshot" tool and submit a solution for feedback.
- **30 levels:** 9 tutorial, 9 intermediate, 12 advanced (p. 5).
- The authors argue the method generalises to any educational game with multiple atomic tasks, tasks linked to KCs, and re-attempts (p. 6).

### Data and sample (Section 3.3, pp. 6–7)
| Item | Value |
|---|---|
| Teachers recruited by MIT | 7 |
| Classes | 7th-grade and 10th-grade maths/geometry, US schools |
| Play time per class | 2 hours |
| Events logged | ~428,000 (~1,320 per user) |
| Total active time | 260 hours (~0.82 active hours per student) |
| Puzzles solved | 3,802 (reported mean 13 per student) |
| **Students analysed** | **322** |
| Personal data | None. Only a self-chosen nickname; no demographics (pp. 6–7) |

- **Pre-processing (Section 3.5, p. 8):** events sorted by timestamp and split by student. Each attempt coded correct/incorrect. Several submissions on one puzzle counted as **one attempt**. Attempts after a puzzle was already solved were **discarded**. Sessions with no submission were **not counted**. The data set is **imbalanced** (more correct than incorrect records).

### Knowledge components (Section 3.4, p. 7)
- A maths teacher-consultant mapped puzzles to four US Common Core geometry standards:
  - **MG.1** – use shapes and their properties to describe objects;
  - **GMD.4** – 2D cross-sections of 3D objects and 3D objects from rotating 2D ones;
  - **CO.5** – draw transformed figures (rotation, reflection, translation);
  - **CO.6** – predict effects of rigid motions; congruence.
- **90% of puzzles** need the same three KCs (GMD.4, CO.5, CO.6). The rest add MG.1 (p. 7).
- **Configuration A (no prioritisation):** every KC in a puzzle has equal weight (e.g. 33% each for three KCs), as in the earlier work [47].
- **Configuration B (prioritisation):** the expert assigned a priority/dominant KC per puzzle (p. 7; example in Section 5.2, p. 16).

### Algorithms (Section 3.6, pp. 8–11)
| Algorithm | Core idea (as described) | Adaptation details given |
|---|---|---|
| **BKT** | Two-state Bayesian model per KC; parameters p(L0), p(T), p(G), p(S); only first attempt counts; no forgetting (pp. 8–9, Eqs. 1–2) | Guess factor is "almost 0" in Shadowspect (p. 9) |
| **PFA** | Logistic regression on prior successes and failures per KC, with separate success/failure learning rates (pp. 9–10, Eqs. 3–4) | Parameters "adjusted ... for our particular case study" (p. 10) |
| **Elo** | Updates student competency θ and item difficulty d after each attempt (p. 10, Eqs. 5–7) | Initial θ and d = 0; **K = 0.05**; KC term in the student update (Eq. 6) |
| **DKT** | RNN/LSTM over the sequence of interactions (pp. 10–11, Eqs. 8–9) | No architecture or hyperparameters reported |

- Section 3.7 (pp. 11–12) compares their strengths and weaknesses in this context. For example, BKT suits single-KC tasks, PFA and Elo handle multiple KCs, Elo is simple and fast, and DKT can give inconsistent KC predictions over time.

### Metrics (Section 3.8, p. 12)
- **Accuracy, AUC and F1 score**, chosen after Pelánek [37]. F1 is included because the data set is imbalanced.
- *My observation:* the paper does **not** report a train/test split, cross-validation, how BKT/PFA parameters were fitted, DKT hyperparameters, confidence intervals or significance tests.

---

## Key findings

1. **All four algorithms could be adapted to the GBA and predicted performance "decently"** in both configurations (Section 4.1, p. 13; Section 5.1, p. 15).
   - Without KC prioritisation: AUC 0.78–0.89, accuracy 0.87–0.94, F1 0.93–0.97 (Table 1, p. 13).

2. **Elo was the best algorithm on every metric** (Table 1, p. 13):

   | Without KC prioritisation | AUC | Accuracy | F1 |
   |---|---|---|---|
   | BKT | 0.78 | 0.87 | 0.93 |
   | PFA | 0.78 | 0.87 | 0.93 |
   | **Elo** | **0.89** | **0.94** | **0.97** |
   | DKT | 0.79 | 0.88 | 0.93 |

   | With KC prioritisation | AUC | Accuracy | F1 |
   |---|---|---|---|
   | BKT | 0.72 | 0.84 | 0.91 |
   | PFA | 0.72 | 0.85 | 0.92 |
   | **Elo** | **0.87** | **0.94** | **0.97** |
   | DKT | 0.74 | 0.85 | 0.91 |

   - Authors' summary: without prioritisation, Elo beats the others by about **7–8% accuracy**, **10–11% AUC** and **4% F1** (Section 4.1, p. 13). A later paragraph on the same page says about **8% accuracy and 5% F1**.
   - These are differences in proportion points between single values, with no significance tests (my note).

3. **BKT and PFA performed identically, and DKT was only slightly better** (accuracy 0.87 vs 0.88; AUC 0.78 vs 0.79) (Table 1; Section 4.1, p. 13). The authors say this matches other work in which DKT generally outperforms BKT and PFA [45] (p. 13).

4. **Prioritising KCs made every algorithm slightly worse** (Table 1, p. 13; Section 5.2, p. 16).
   - **AUC was hit hardest**: BKT and PFA −0.06, DKT −0.05, Elo −0.02 (0.89 → 0.87).
   - Accuracy and F1 dropped by about 1–3 points for BKT, PFA and DKT, and **not at all for Elo** (Section 4.1, p. 13; Section 5.2, p. 16).
   - **Explanation given:** prioritising means **information loss**. For example, the puzzle "Bull Market" uses all four KCs. Once the expert made MG.1 its priority, the other three KCs (**75% of the original information**) were effectively lost (Section 5.2, p. 16). The KCs are also highly correlated by design (p. 16; Section 6, p. 20).
   - The authors note this does **not** mean other contexts (e.g. ITSs) would not benefit from KC separation (p. 16).

5. **Elo puzzle difficulty tracks the designers' difficulty levels** (Fig. 3, p. 14; Section 4.2).
   - Estimated difficulty rises from basic to intermediate to advanced puzzles. A difficulty regression line runs upwards across the puzzle sequence.
   - **Prediction accuracy is highest for basic/tutorial puzzles and falls for advanced ones**, which the authors explain by more variance in student ability on harder puzzles (p. 14).
   - **"Bear Market" and "Orange Dance"** stand out as much harder than the rest (p. 14).

6. **Per-student analysis: competency rises with puzzles solved** (Fig. 4, p. 15; Section 5.3, p. 17).
   - Filtered sample: **85 students** had more than 60 s active time per puzzle; **51 students** attempted at least 12 puzzles. The same 51 met all criteria (pp. 14–15).
   - Elo competency (via Eq. 6) ranged roughly **0.2–0.9**; per-user accuracy roughly **0.55–1.0** (read from Fig. 4, p. 15).
   - Top performers are easier to predict than struggling students (p. 17).

7. **Elo is proposed as usable for formative assessment** (Section 5.3, pp. 16–17).
   - Two uses: **task-difficulty estimation** for adaptive item sequencing (citing Pankiewicz and Bator [34]) and **estimating learner proficiency** [52].
   - It works in real time, so a teacher could see competency and puzzle difficulty before formal assessment (p. 8, p. 15, p. 17).

8. **Behaviours that make prediction harder were observed** (Section 5.3, p. 17).
   - **"Gaming the system"**: in Shadowspect, students repeatedly clicked **submit** to get feedback.
   - Cheating, shallow learners and erratic answer-entering are also discussed (p. 17). Cheating and shallow learning are discussed in general terms (citing literature); only the repeated-submit behaviour is stated as seen in this data.

---

## Contributions the authors claim

- **First study** (to their knowledge) to adapt, apply and compare BKT, PFA, Elo and DKT in a **game-based assessment** (Section 1, p. 3; Section 2.2, p. 5; Section 6, p. 20).
- **First comparison** of two algorithmic configurations: **with vs without KC prioritisation** (Section 5.1, p. 16).
- A **methodology** that they say generalises to other educational games with atomic tasks, KC-linked tasks and re-attempts (Section 3.2, p. 6; Section 5.1, p. 15).
- Showing **Elo** can support **formative assessment** through puzzle difficulty and student competency (Sections 4.2, 5.3).
- Wider claims (Section 5.4, pp. 18–19): theory put into practice; better resource targeting; more inclusive education; input to policy and curriculum design.
  - *My note:* these broader claims are argued, not tested in the study.

---

## Limitations

### Stated by the authors (Section 5.5, p. 19)
- **Single context.** 322 students from one data collection (an assessment-machinery development project). The authors say more diverse data are needed, including from students **not** playing as part of their curriculum, and they are **not confident the results generalise**.
- **KCs are highly correlated and overlapping.** The puzzles were **designed before KCs were considered**, which limited the prioritisation experiment. They suggest defining KCs from the start of level design.
- The findings apply mainly to **similar GBAs whose KCs cover similar skills** (p. 19; also p. 16).
- **No demographic data** were collected (by design, for privacy), so the sample cannot be described (pp. 6–7).
- **Unusual learners** (shallow learners, erratic behaviour, "gaming the system") are harder to model (p. 17).

### My own observations (not stated by the authors)
- **Evaluation protocol not reported.** There is no train/test split, cross-validation, fitting procedure or DKT hyperparameters. So it is unclear whether the scores are in-sample or held-out. High accuracy/F1 on an imbalanced data set may partly reflect the majority (correct) class. The authors acknowledge this risk in general (p. 12).
- **No statistical tests or uncertainty.** Differences such as DKT 0.79 vs BKT 0.78 AUC cannot be judged as meaningful.
- **Elo's KC term (Eq. 6) and the prioritisation weights are not fully specified.** It is unclear exactly how priorities were coded for each algorithm.
- **The prioritisation comparison is confounded** by the high KC correlation the authors describe. The result says more about this game than about KC prioritisation in general.
- **Ethics approval or consent** is not mentioned; only the no-personal-data approach is described (pp. 6–7).
- **Small internal inconsistencies:**
  - RG1 lists three algorithms while saying four (p. 5).
  - Elo's advantage is given as "7–8% / 4%" and then "~8% / ~5%" on the same page (p. 13).
  - Section 4.1 says "all of them narrowly worsened", but Elo's accuracy and F1 did not change (Table 1).
  - 3,802 puzzles / 322 students ≈ 11.8, not the stated mean of 13 (p. 6; my arithmetic).
  - The Fig. 4 caption mentions "average activity time", but the plot shows competency vs accuracy (p. 15).

---

## Implications and future work

### Educational implications (Section 5.4, p. 18)
- **Personalised learning:** adapt the game to each student's modelled knowledge.
- **Early intervention:** detect difficulties and misconceptions early.
- **Adaptive assessment:** tailor assessment to predicted knowledge.
- **Improved instructional design:** use the data to refine game mechanics and learning objectives.
- Two extra recommendations (p. 18): use knowledge tracing to assess knowledge **more accurately and objectively than traditional assessments**, and to **optimise game design** for different learner types.
  - *My note:* neither recommendation is tested here.

### Practical challenges for teachers (Section 5.3, p. 17)
- Teachers need clear instructions to interpret results, especially in big classes. A visualisation dashboard [41] is suggested as a support.
- When a student scores oddly, a teacher must work out whether this is careless play, a real difficulty with a concept, or a hard puzzle.

### Future work (Section 6, p. 20)
- More experiments to determine whether **KC prioritisation** might not work in GBA.
- Try **ensemble** methods combining several models (following Pardos et al. [35]), especially for large data sets.
- Collect data from more diverse users and contexts (Section 5.5, p. 19).

---

## Useful quotes for citing

1. "we found Elo to be the algorithm with the best prediction power" (Abstract, p. 1)
2. "assigning priorities to KCs, in fact, signifies information loss" (Section 5.2, p. 16)
3. "not confident that our algorithms adaptation and outcomes would generalise to other contexts" (Section 5.5, p. 19)

---

## Notes for accurate citing

**The paper CAN support:**
- Elo predicted correctness better than BKT, PFA and DKT in **one** geometry GBA (AUC 0.89 vs 0.78–0.79).
- Equal KC weighting did slightly better than KC prioritisation **in this game**.
- Elo can give per-item difficulty and per-student competency estimates that teachers could use for formative assessment.

**The paper CANNOT support:**
- "Elo is the best knowledge-tracing algorithm in general." This is one game, one data set and no significance tests.
- "KC prioritisation harms prediction" as a general rule. The authors themselves limit this to correlated-KC games (p. 16, p. 19).
- Claims that the game or algorithms **improved learning**. No learning outcomes were measured.

**Wording tips:**
- Say "predicted puzzle-attempt correctness". Avoid "measured learning".
- Say "in a single game-based assessment with 322 secondary students".

---

## BibTeX

```bibtex
@article{strukova2023,
  author    = {Strukova, Sofia and Ruip{\'e}rez-Valiente, Jos{\'e} A. and G{\'o}mez M{\'a}rmol, F{\'e}lix},
  title     = {Adapting Knowledge Inference Algorithms to Measure Geometry Competencies through a Puzzle Game},
  journal   = {ACM Transactions on Knowledge Discovery from Data},
  volume    = {18},
  number    = {1},
  articleno = {21},
  numpages  = {23},
  year      = {2023},
  month     = sep,
  issn      = {1556-4681},
  doi       = {10.1145/3614436}
}
```
- All fields are printed on p. 1 (ACM Reference Format box and footer). IEEEtran ignores `articleno`; add `pages = {21:1--21:23}` if your style needs a page field.
