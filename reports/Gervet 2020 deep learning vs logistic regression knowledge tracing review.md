# Gervet et al. 2020: When is deep learning the best approach to knowledge tracing?

**Page numbers:** the paper prints journal pages **31 to 54**. Below, "p. N" means printed page N. PDF page = printed page − 30 (so p. 31 is PDF page 1, p. 54 is PDF page 24). Pages 51–54 are mostly references.
**Source file:** `C:\Users\2004o\OneDrive\Documents\Uni & Study\New papers\-2117284410.pdf`

---

## Full citation (as printed, p. 31)

Theophile Gervet, Ken Koedinger, Jeff Schneider, and Tom Mitchell. 2020. When is Deep Learning the Best Approach to Knowledge Tracing? *Journal of Educational Data Mining*, Volume 12, No 3, pp. 31–54.

- **Journal:** Journal of Educational Data Mining (JEDM), Vol. 12, No. 3, 2020 (page footers, pp. 31–54).
- **Affiliation:** all four authors at Carnegie Mellon University (p. 31).
- **DOI:** **no DOI is printed** anywhere in the PDF. *(Not from the paper: JEDM articles are usually given a Zenodo DOI; this one is commonly listed as 10.5281/zenodo.4143614. I have not checked this. Verify it on the JEDM site before using it.)*
- **Funding:** "generous funding from Yixue through the CMU - squirrel AI Research Lab on Personalized Education at Scale" (Section 10, p. 51). Squirrel AI also supplied one of the nine datasets (Section 4.1, p. 39).
- **Code and data:** code and links to the public datasets are on GitHub, `github.com/theophilee/learner-performance-prediction` (footnote 2, p. 43; Section 4.2, p. 41).
- **Keywords:** empirical comparison, knowledge tracing, deep learning (p. 31).

---

## TL;DR

The authors compare three families of **learner performance models** (models that predict whether a learner will answer the next question correctly): **Markov process models** (Bayesian Knowledge Tracing, BKT, and its best extension BKT+), **logistic regression models** (IRT, PFA, DAS3H and their own **Best-LR**) and **deep learning models** (Deep Knowledge Tracing, DKT, and Self-Attentive Knowledge Tracing, SAKT). They run all of them on **nine public tutoring-system datasets** with 5-fold learner-level cross-validation (Sections 3–4, pp. 34–41). **Best-LR wins on 4 datasets and DKT on 5**; Markov models lag behind (Section 5, p. 43; Tables 3–11, p. 42). Logistic regression is better on **smaller datasets or ones with thousands of interactions per student**; DKT is better on **large datasets** (above about **one million interactions** in the one dataset they subsampled) and where **students move through the material in order** (Section 6, pp. 43–46; Fig. 5). The expert-designed knowledge-component (skill) model adds **little** on most datasets (Section 7.1, p. 47). Even the best models are **poorly calibrated** on some datasets, which matters for any adaptive policy built on them (Section 8, pp. 48–49).

**Elo is not tested or mentioned anywhere in the paper.**

---

## Research questions (Section 1, pp. 32–33)

The paper asks four questions, each answered in its own section (p. 33):
1. **Which methods make the most accurate predictions?** (Section 5)
2. **What properties of a dataset make a particular algorithm suitable?** (Section 6)
3. **What components of leading algorithms affect their performance the most?** (Section 7, ablation studies)
4. **Are learner performance models calibrated (reliable) for downstream applications?** (Section 8)

Stated aims (p. 32): "(1) disentangle what characteristics of a dataset lead to a method outperforming others, and (2) determine what components of an algorithm explain its performance."

The motivation (Section 2, pp. 33–34): earlier DKT comparisons used weak baselines or one competitor on different datasets, so it is still unclear which approach is best and **under what conditions**. The original DKT paper claimed a 25% AUC gain over BKT. Later work showed that gain was smaller than reported, partly because of duplicate rows in a public dataset (p. 32, p. 33).

The authors also take a position (p. 32): use an accuracy-optimised model (even a black box) for the instructional policy, and a separate, interpretable model for insight. **They evaluate models only on predictive accuracy.**

---

## Method

### Study design
- **Offline benchmark comparison** of prediction algorithms on existing log data, plus ablation studies and calibration analysis. It is a secondary data-mining study. No learners were recruited and no intervention was tested (Sections 4–8).
- Task (Section 3.1, p. 34): given a learner's history of (question, correct/incorrect) pairs, predict the probability that the next answer is correct, p(a_{t+1} = 1 | q_{t+1}, x_{1:t}).

### Models compared (Section 3.3, pp. 36–38)
| Family | Model | Description given |
|---|---|---|
| Logistic regression | **IRT** | Learner ability minus item difficulty (p. 36) |
| | **PFA** | Per-KC easiness plus counts of prior correct and wrong answers on that KC (p. 36) |
| | **DAS3H** | IRT + PFA-style KC terms + counts in time windows {1/24, 1, 7, 30, ∞} days (p. 36) |
| | **Best-LR** (new) | DAS3H **without** time windows, **plus total counts** of all prior correct and wrong answers, with log(1+x) scaling (p. 36) |
| Markov process | **BKT** | Two hidden states per KC (mastery / non-mastery), 4 parameters per KC, no forgetting (p. 37, Fig. 1). **Not run**; earlier published results quoted |
| | **BKT+** | BKT with individualisation, forgetting and KC discovery; needs MCMC; "training BKT+ takes days" on large datasets (p. 37) |
| Deep learning | **DKT** | LSTM recurrent network over one-hot interaction encodings (p. 38, Fig. 2) |
| | **SAKT** | Self-attention over past interactions (p. 38) |
| | **Best-FFW** | Two-layer feedforward network on Best-LR features (+ time windows), used in ablations (Tables 3–11, 13) |

### Datasets / sample (Section 4.1, pp. 39–41; Table 2)
Nine public datasets, all from tutoring systems:

| Dataset | Population stated in paper | Learners | Interactions | Timestamps |
|---|---|---|---|---|
| algebra05 (KDD Cup 2010) | not stated | 574 | 607,025 | yes |
| bridge06 (KDD Cup 2010) | not stated | 1,146 | 1,817,476 | yes |
| assist09 (ASSISTments) | not stated | 3,241 | 278,868 | no |
| assist12 | not stated | 29,018 | 2,711,602 | yes |
| assist17 | not stated | 1,708 | 934,638 | yes |
| statics (PSLC DataShop) | **college-level engineering course** | 282 | 189,297 | no |
| squirrel (Squirrel AI) | middle-school maths | 24,500 | 6,003,641 | yes |
| spanish | middle-school Spanish exercises | 182 | 578,726 | no |
| assist15 | not stated | 14,657 | 658,887 | no |

- **Pre-processing:** learners with fewer than 10 interactions dropped; interactions with missing KCs removed; multi-KC combinations turned into a new single KC for DKT and SAKT (p. 39).
- **No demographic, diagnostic (e.g. ADHD) or ability information** is described for any dataset. Only **statics** is stated to be from university-level students.
- Datasets were ordered by **median learners per item** as a rough measure of size for generalisation (p. 39).

### Evaluation (Section 4.2, p. 41)
- **5-fold nested cross-validation at the learner level**: learners split into 5 groups, each group used once as the test set; hyperparameters chosen and early stopping done on the other 4 groups.
- **Metrics: AUC and RMSE**, with standard deviations across folds. The authors prefer RMSE because AUC ignores calibration (p. 41).
- Logistic regression: scikit-learn, L-BFGS, L2 with C in {0.1, 1, 10}; "Results were insensitive to the regularization strength." DKT best with 1 layer, dropout 0.5, hidden size 200. SAKT best with 1 attention layer, 5 heads, dropout 0.25 (p. 41).
- Cross-validated **across learners only, not across time or items** (p. 41; acknowledged in Section 9.1, p. 49).

---

## Key findings

1. **No single winner: Best-LR leads on 4 of 9 datasets, DKT on 5** (Section 5, p. 43; Tables 3–11, p. 42).
   - Best-LR leads on **algebra05, bridge06, assist09, spanish**; DKT on **assist12, assist17, statics, squirrel, assist15**.
   - Selected AUCs (Tables 3–11, p. 42):

   | Dataset | Best-LR | DKT | Other notable |
   |---|---|---|---|
   | algebra05 | **0.831** | 0.821 | DAS3H 0.827, IRT 0.768 |
   | bridge06 | **0.803** | 0.790 | DAS3H 0.791 |
   | assist09 | **0.772** | 0.757 | BKT+ 0.759, PFA 0.724 |
   | spanish | **0.863** | 0.832 | BKT+ 0.851, PFA 0.847 |
   | assist12 | 0.751 | **0.771** | DAS3H 0.740 |
   | assist17 | 0.714 | **0.770** | Best-FFW 0.761 |
   | statics | 0.819 | **0.829** | BKT+ 0.811 |
   | squirrel | 0.765 | **0.772** | SAKT 0.771 |
   | assist15 | 0.702 | **0.731** | SAKT 0.730 |

   - Most gaps are small: DKT's lead is +0.029 (assist15), +0.020 (assist12), +0.010 (statics) and +0.007 (squirrel) AUC (Section 6.2, p. 45).

2. **Markov models (BKT) lag behind; BKT+ is competitive but impractical** (Section 5, p. 43; Section 3.3.2, p. 37).
   - Previously reported original-BKT AUCs are low (e.g. 0.63 on assist09, 0.62 on algebra05; Tables 3 and 5, p. 42).
   - BKT+ was competitive with Best-LR but "Too slow" to finish on four of the larger datasets (Tables 3, 4, 6, 9). It "takes days" vs "under two minutes" for logistic regression or DKT (p. 37).

3. **Deep learning needs a lot of data; logistic regression wins below about one million interactions** (Section 6.1, pp. 43–44; Fig. 5).
   - Subsampling the squirrel dataset: "Best-LR dominates in the low and medium data regimes (fewer than one million interactions), and DKT takes over in the high data regime" (p. 44).
   - The authors stress that effective size depends on **learners per item and per KC**, not just total interactions: statics (189,297 interactions) has enough learners per item to fit DKT, but bridge06 (1,817,476) does not (p. 44).
   - This comes from **one dataset** (squirrel).

4. **DKT exploits the order of interactions; it leads where students work through material in sequence** (Section 6.2, pp. 44–45; Fig. 3; Table 12).
   - A separate DKT per KC still beat Best-LR on assist17 (0.744 vs 0.714) and statics (0.827 vs 0.819) (Table 12, p. 44).
   - The assist17 gap (+0.056 AUC) shrinks to +0.016 when only first attempts are kept, because assist17 records repeated attempts on the same item (p. 45).

5. **DKT plateaus on very long histories but gets to peak accuracy faster on new students** (Section 6.3, pp. 45–46; Figs. 6–7).
   - On spanish (median 2,924 interactions per learner), "DKT plateaus after 1000 student interactions, whereas Best-LR keeps improving" (Fig. 6, p. 46).
   - On squirrel, "In only 10 interactions, DKT reaches close to peak performance, whereas Best-LR needs 60" (Fig. 7, p. 46), i.e. "6 times fewer interactions" (p. 45).

6. **Ablations: total-count features help everywhere; time windows help only non-linear models** (Section 7.1, pp. 46–47; Table 13).
   - Total counts of prior correct/wrong answers (new in Best-LR) "substantially boost performance on all datasets" (p. 46).
   - DAS3H time-window features "do not add any predictive power" to logistic regression (Best-LR vs TW-LR), but raise a feedforward network's AUC by +0.048 (assist17) and +0.014 (assist12) (p. 47).

7. **The expert-designed knowledge-component (KC) model adds little on most datasets** (Section 7.1, p. 47).
   - On 7 of 9 datasets, adding KC features gives **+0.01 AUC or less** (NoKC-LR vs Best-LR). Only algebra05 and bridge06 gain about +0.03.
   - On 4 of 9 datasets, PFA (KC features only) did not beat IRT (item difficulty only), "suggesting low-quality KC models" (p. 47).
   - Yet DKT depends on the KC model: KC inputs with item outputs worked best on most datasets (Table 14, p. 47).

8. **The best models are not calibrated outside the data-dense range** (Section 8, pp. 48–49; Figs. 8–9).
   - On assist09, both Best-LR and DKT "severely overestimate learners when the probability of correct answer is low, and underestimate learners when the probability of correct answer is high" (p. 49).
   - On squirrel (largest dataset), both are close to perfectly calibrated (p. 49).
   - Authors: an instructional policy built on "a severely biased learner performance model is of limited value, if not downright harmful" (p. 48).

9. **SAKT did not reproduce its published results** (Section 5, p. 43).
   - SAKT underperformed DKT on all datasets. On assist15 the original authors reported AUC 0.85; this paper observed 0.73 (p. 43; Table 11).

---

## Contributions the authors claim

- An **extensive empirical comparison** of three model families on the **same nine datasets**, filling a gap left by earlier one-competitor comparisons (Section 2, pp. 33–34; Section 5, p. 43).
- Identifying **dataset characteristics** that predict which family wins: size (learners per item/KC), sequential progression, and interactions per learner (Section 6; Conclusion, p. 49).
- **Best-LR**, a logistic regression feature set that, with other "minor feature engineering and algorithmic improvements", gave new state-of-the-art results on 5 of 8 datasets with prior results (Section 5, p. 43).
- **Ablation findings**: time windows only help non-linear models; KC models add little; DKT's input/output representation matters (Section 7; p. 50).
- Showing the best models are **not well calibrated** on some datasets, which limits their use in adaptive policies and open learner models (Section 8; p. 50).
- Open code and dataset links (p. 41, p. 43).

---

## Limitations

### Stated by the authors (Section 9.1, p. 49; also pp. 43, 50)
- **No cross-validation across items (or time).** The results show generalisation to new students, not to new items. This also disadvantages IRT, because the ability parameter of test students is never fitted (p. 49).
- **No satisfying explanation** for some DKT behaviour: what temporal information it uses, whether it picks up "gaming the system", and why it reaches peak performance faster (p. 49).
- Datasets are **small by NLP standards**, which may be why SAKT underperformed (p. 43).
- **Only predictive accuracy** is evaluated, not interpretability (p. 32).
- Future work (Section 9.3, pp. 50–51): the "weakest link" is the **adaptive instructional policy and the KC model**, not the prediction model. Policies such as the *goldilocks* principle (pick items that are neither too hard nor too easy) are "heuristics lacking theoretical or empirical justification" (p. 50). They suggest bandits and reinforcement learning and better learning-gain measures (p. 50).

### My own observations (not stated by the authors)
- **Prediction, not learning.** No learning outcomes, user experience or adaptive policy were tested. A model that predicts correctness slightly better does not show that students learn more.
- **Population mismatch.** Only statics is stated to be university-level. Squirrel and spanish are middle-school data. The others have no population described. There is no ADHD, attention or self-study data.
- **Small AUC differences without significance tests.** Standard deviations across folds are given (about 0.001–0.008), but there are no formal tests. Many leads are 0.01–0.02 AUC, and the practical value of such gaps is not discussed.
- **Elo is absent.** The paper does not test the Elo rating system, so it cannot directly back the project's Elo choice.
- **Funding / data source.** The work was funded via Squirrel AI, which also supplied a dataset (p. 39, p. 51). I see no sign that this changed the results, but it is worth noting.
- **Small inconsistencies:**
  - Section 6.3 says "Figure 4 shows the performance of DKT and Best-LR as a function of the amount of training data available on a student on the spanish dataset" (p. 45), but that is Figure 6. Figure 4 is the interactions-per-learner histogram (p. 40).
  - Section 7.1 compares "NoTW-LR vs. Best-FFW" (p. 47), but Table 13 has a "NoTW-FFW" row and no "NoTW-LR" row.
  - Table 3 labels a model "DciteNAS3H" (p. 42), clearly a typo for DAS3H.
  - The abstract repeats "containing or containing" (p. 31).
  - "5 datasets out of 8" for new state-of-the-art (p. 43) vs nine datasets elsewhere; presumably squirrel had no prior result, but this is not said.

---

## Useful quotes for citing

1. "Logistic regression is less susceptible to overfitting than Deep Knowledge Tracing (DKT) on smaller datasets" (Section 9.2, p. 49)
2. "the expert-designed domain model adds little predictive power" (Section 1, p. 33)
3. "the current best models are severely biased on some datasets" (Section 1, p. 33)

---

## Notes for accurate citing

**The paper CAN support:**
- On nine public tutoring datasets, a well-featured **logistic regression model matched or beat deep knowledge tracing on smaller datasets**, and DKT only clearly won with a lot of data (Tables 3–11; Fig. 5).
- On one dataset, deep learning only overtook logistic regression **above about one million interactions** (Fig. 5, p. 44).
- **Original BKT** is not competitive with modern logistic or deep models at this scale (Section 5, p. 43).
- **Counts of a learner's prior correct and wrong answers** are strong predictors (Table 13, p. 46).
- Expert-designed **skill/KC tags often add little** prediction power (p. 47).
- **Calibration should be checked** before a learner model drives adaptation (Section 8, p. 48).
- Adaptive policies such as "not too hard, not too easy" are, in the authors' view, heuristics without strong justification (p. 50).

**The paper CANNOT support:**
- "Elo is accurate" or "Elo beats DKT". Elo is not in the paper.
- Anything about **university students with ADHD**, attention, focus or self-study.
- That any model **improves learning**. Only next-answer prediction was measured.
- "Deep learning is never worth it". DKT won on 5 of 9 datasets.

**Wording tips:**
- Say "predicted next-answer correctness on nine public tutoring-system datasets".
- Say "logistic regression models", and do not write "Elo" next to this citation unless you separately cite a source linking Elo to these models.

---

## BibTeX

```bibtex
@article{gervet2020,
  author  = {Gervet, Theophile and Koedinger, Ken and Schneider, Jeff and Mitchell, Tom},
  title   = {When is Deep Learning the Best Approach to Knowledge Tracing?},
  journal = {Journal of Educational Data Mining},
  volume  = {12},
  number  = {3},
  pages   = {31--54},
  year    = {2020}
}
```
- All fields are from the PDF (title page and footers, pp. 31–54). **No DOI is printed.** If you want one, check the JEDM page. It is commonly listed as `10.5281/zenodo.4143614` (my outside knowledge, unverified).

---

## Honest opinion

**Quality: high for what it is.** It is a careful benchmark in a respected educational data mining journal by an established CMU group. It uses nine public datasets, nested learner-level cross-validation, standard deviations, ablations, a calibration analysis and open code (pp. 39–49). It is also candid: it reports failing to reproduce SAKT and lists real limitations. The weaknesses are that there are no significance tests, many gaps are around 0.01 AUC, and it only measures prediction.

**Usefulness for this project: low to moderate. Keep it, but cite it lightly (one sentence, possibly one table row).** Reasons:
- **Population match is poor.** These are tutoring-system logs, mostly school-age or undescribed. Only one dataset is university-level, and nothing involves ADHD, focus or self-study. It says nothing about the focus-detection or blocker parts of the app.
- **It does not test Elo**, so it cannot be the main source for "Elo rating per topic" in Table "Options for the adaptive engine". Khosravi et al. remain the main source for that.
- **Where it does help** is the decision *not* to use a heavier model. The project will collect data from 15–20 students over a short study, far below the roughly one million interactions where DKT overtook logistic regression (Fig. 5). That makes "a simple, explainable model is enough" a justified choice rather than just a convenient one. *(My own point, not from the paper: Elo is usually described in the literature as an online approximation of an IRT-style logistic model, which is why this result is relevant. If the student uses that link, it needs its own citation, e.g. a Pelánek paper.)*
- Two secondary points could strengthen the methodology: **check calibration** of the Elo estimates before the app acts on them (Section 8), and **topic tags taken from student notes may add little** unless they are good (p. 47).
- It is not worth more than a sentence. The literature review has a word budget and a stronger need for ADHD/university evidence, and this paper adds nothing there.

---

## Which theme it falls under

**Main placement: Theme 3,** `\section{Theme 3: Personalized adaptive learning}` in `chapters/02-literature-review.tex`, in the second paragraph, which starts "For this project, how the learner model works is more important than which commercial platform is used." That paragraph introduces RiPPLE's Elo model. This paper gives the evidence that a simple model is a sound choice at small data scale.

**Suggested sentence** (to add after the Khosravi pilot sentence, "This is a pilot of the whole platform, though, not a test of Elo on its own."):

> Simple models are not a weak choice at this scale: in a comparison across nine tutoring-system datasets, Gervet et al.~\cite{gervet2020} found that a logistic regression model matched or beat deep knowledge tracing on the smaller datasets, and on one dataset deep learning only took the lead above about one million interactions, far more than a study tool used by a few students would collect.

**Secondary placement (methodology): Table "Options for the adaptive engine"** (`\label{tab:engine}` in `chapters/03-methodology.tex`), **Learner model** component. It could back a new rejected row:

| Component | Option | Evidence | Verdict |
|---|---|---|---|
| Learner model | Deep knowledge tracing (RNN) | Only beat logistic models with large data; needs about one million interactions to pull ahead~\cite{gervet2020} | Rejected: too little data, hard to explain |

Do not put `\cite{gervet2020}` in the existing **"Elo rating per topic"** row, because the paper does not test Elo. It could also be mentioned in the **Table "Comparison of candidate methods"** row **D: Offline evaluation on log data**, as an example of a rigorous offline benchmark on public datasets (learner-level cross-validation, AUC/RMSE). But it is not needed there.

**Not a fit for:** Theme 1 (focus difficulties), Theme 2 (blockers) or Theme 4 (ADHD experience design). It contains nothing on these topics.
