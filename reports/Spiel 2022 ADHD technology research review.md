# ADHD and technology research, read by neurodivergent researchers: critical literature review summary

> ## ⚡ 30-second version
> - Four **neurodivergent HCI researchers** (three diagnosed with ADHD) critically read **52 computing/HCI papers** on ADHD tech (core corpus), plus **48 newer papers** (2018–2020) (pp. 4–5).
> - **Main finding:** most ADHD tech tries to **"mitigate" ADHD** behaviour that others find disruptive. It treats ADHD as a **deficit to fix** (abstract; pp. 7–8).
> - Papers were mostly **interventions (31/52)** and **diagnosis (14/52)**. Most were **short papers**, often **one-off prototypes** (pp. 5–7).
> - **Children dominate:** **61.5%** of papers focused on children, only **19.2%** on adults (p. 6).
> - **People with ADHD were rarely design partners.** **19** papers claimed user-centred design; only **5 projects** used people with ADHD as informants or co-designers (p. 8). About **12%** of papers sought ADHD people's feedback (p. 13).
> - **Participants resisted** intrusive tech: e.g. hiding timers, or **withdrawing after 10 false alarms in 2 hours** (pp. 9–10).
> - **Recommendations:** involve people with ADHD as partners, use **strengths-based** language, stop **behaviourist** reward/punishment designs, support **self-chosen tasks**, and study **adults** (pp. 15–16).

**Paper:** Spiel, K., Hornecker, E., Williams, R. M., & Good, J. (2022). ADHD and Technology Research – Investigated by Neurodivergent Readers. In *CHI Conference on Human Factors in Computing Systems (CHI '22)*, April 29–May 5, 2022, New Orleans, LA, USA. ACM, New York, NY, USA, 21 pages. https://doi.org/10.1145/3491102.3517592
**Affiliations (p. 1):**
- Katta Spiel: HCI Group, **TU Wien**, Vienna, Austria
- Eva Hornecker: **Bauhaus-Universität Weimar**, Germany
- Rua M. Williams: "University of Purdue" (as printed), West Lafayette, IN, USA
- Judith Good: **University of Amsterdam**, Netherlands

**Venue:** **CHI '22** (ACM's main HCI conference), full paper. ACM ISBN 978-1-4503-9157-3/22/04 (p. 1).
**Licence:** **CC BY-NC-ND 4.0** (Creative Commons Attribution-NonCommercial-NoDerivs). Copyright held by the owner/author(s) (p. 1).
**Funding:** **none printed.** There is no acknowledgements or funding section (pp. 16–17).
**Ethics:** **no ethics approval statement.** It is a literature review with no participants.
**Type:** **critical literature review** with qualitative **thematic analysis** (Boyatzis), written from an explicit **insider (neurodivergent) position** and grounded in **Critical Disability Studies** and **crip technoscience** (pp. 1, 3–5). **Not a systematic review**: no PRISMA, no quality scoring, no effect sizes.

---

## 🎯 Why it matters for the ADHD Study Buddy

- **It is the main "design ethics" warning for your app.** Most ADHD tech tries to make users behave in neurotypical ways. Frame the Study Buddy as **supporting the user's own goals**, not correcting their attention (pp. 7–8, 15–16).
- **Attention is contextual, and hyperfocus is real.** The authors argue that attention trained on random lab tasks **does not transfer** to real tasks. So adapt to the student's **actual study material and interests**, not to generic drills (p. 15).
- **Intrusive alerts backfire.** Alerts can **become distractions themselves** (p. 11). False alarms led one adult to **quit a trial** (p. 10). This is directly relevant to your **attention detection** and **distraction blocker**: keep them optional, explainable and low in false positives.
- **Clear research gap you can claim:** tech for **adults with ADHD** is rare, and so is support for **executive functioning on self-given tasks** (p. 16). University students are adults choosing their own study tasks.
- **Method lesson for your proposal:** involve students with ADHD **directly** (interviews, co-design, testing), not just teachers or clinicians as proxies. If you can't, **say so as a limitation** (pp. 8, 13, 15).

---

## 🧩 Jargon in one line

| Term | Plain meaning |
|---|---|
| **Neurodiversity** | The natural variety of brain types. Rejects calling them "deficits" (p. 1). |
| **Neurodivergent / neurotypical** | Brain works noticeably differently from the "norm" (e.g. ADHD, autism, dyslexia) / matches the assumed norm (p. 1). |
| **Medical (deficit) model** | Disability is a problem inside the person that needs fixing (p. 3). |
| **Social (access) model** | Disability comes from barriers in the environment (p. 3). |
| **Critical Disability Studies** | Academic field that questions how society defines and "fixes" disability (p. 3). |
| **Technoableism** (Shew) | Tech that pushes disabled people towards a "normal" body/mind standard instead of supporting their own ways of coping (p. 3). |
| **Crip technoscience** (Hamraie & Fritsch) | A framework that puts disabled people at the centre as **makers and knowers** of tech (p. 3). "Crip" is a reclaimed slur, like "queer". |
| **Crip time** | Letting timelines bend to disabled bodies and minds, not the other way round (p. 3). |
| **Positionality** | Stating who the researchers are, because that shapes how they read (p. 4). |
| **UCD** (user-centred design) | Designing around end users and involving them through the whole process (p. 8). |
| **Co-design / Participatory Design** | Users actively shape ideas and prototypes, not just test them (pp. 8–9). |
| **Proxy users** | Others (parents, teachers, clinicians) who speak for the real end users (p. 13). |
| **Behaviourism / token economy** | Changing behaviour through rewards and punishments; a token economy gives points for "good" behaviour (p. 10). |
| **Hyperfocus** | Intense, absorbed focus on something interesting, sometimes ignoring bodily needs (p. 15). |
| **Ability-based design** | Design that starts from what people *can* do (p. 16). |

---

## 1. One-paragraph summary

- **Problem:** ADHD tech research is shaped by **neuro-normative goals** (making people act "normally"). People with ADHD rarely shape the research, so there is an **"epistemic imbalance"** (who gets to define meaning) (abstract, p. 1).
- **What they did:** four neurodivergent HCI researchers critically read ADHD papers from **computing and HCI**, looking at how ADHD is framed, research aims, the role of people with ADHD, and the types of technology (p. 1).
- **Three main findings (abstract, p. 1):**
  1. Tech mostly **"mitigates"** ADHD experiences seen as disruptive to neurotypical standards.
  2. Little HCI work **co-constructs** tech with people with ADHD or uses their experience to set research aims.
  3. **Participant resistance** to deficit framing can be read in the researchers' own reports.
- **Output:** a discussion based on **crip technoscience** and a set of **recommendations** for future research (pp. 14–16).

---

## 2. Background (pp. 1–3)

### ADHD (p. 2)
- Medically defined by **hyperactivity, impulsivity and inattention**, with three presentations: predominantly inattentive, predominantly hyperactive-impulsive, or combined.
- First seen as a **childhood disorder**. This left out the inattentive "daydreamer" type and **adults**.
- The "**grows out of it**" belief persists. Adults may be **under-diagnosed** due to masking strategies and different life settings.
- Diagnosis is skewed by **gender and race** norms, leading to misdiagnosis (e.g. depression or oppositional defiance disorder).
- Advocates describe **strengths**: cognitive dynamism, courage, energy, humanity, resilience, **hyperfocus**.
- Footnote 1: the authors use the medical abbreviation "ADHD" only for lack of a better term. They see ADHD as a **variance, not a disorder**.

### HCI and neurodivergence (pp. 2–3)
- Mack et al.: neurodivergent groups were the focus of only **about 5%** of accessibility papers (1994–2019).
- Spiel & Gerling's games review: ADHD was relevant in **11%** of papers; autism dominated.
- Two earlier ADHD tech reviews existed: one **medical/deficit-driven**, and one on **children only** (Cibrian et al.).
- Neurodivergent researchers often **don't disclose ADHD** publicly. One case: an author lost a job opportunity after disclosure (p. 3).

### Critical Disability Studies and crip technoscience (p. 3)
- Disability studies push back on tech that upholds a **"corporeal standard"** instead of supporting disabled people's own strategies.
- The authors call themselves **disabled** as a **political act** of solidarity, since living with ADHD means a **mismatch** between outside expectations and how they process input.
- **Crip technoscience** centres disabled people and commits to **access, interdependence and disability justice**. It had **not been applied to neurodivergent groups** before (p. 3).

---

## 3. Method (pp. 3–5)

### Timeline and team (pp. 3–4)
- Project ran **2.5 years**, starting **early 2019**. The team met at a conference in early 2019.
- They worked in **"crip time"** and also "grief time" (losing peers and friends, illness, the pandemic) (pp. 3–4).

### Positionality (p. 4)
- **Four HCI researchers:** two non-binary, two women. Two have tenure.
- **All neurodivergent; three formally diagnosed with ADHD.**
- Background: gender, disability, neurodivergence, children; games, wearables, tangibles, VR.
- Approach: emancipatory, feminist, Critical Disability Studies, neurodiversity paradigm.
- **They openly say reading the corpus affected them emotionally** (unease, disquiet, pain, fear, anger). They kept those emotions as an analytic tool but used time and group discussion so they didn't override the analysis.

### Corpus construction (p. 4)
| Step | Detail |
|---|---|
| **Sources** | **ACM Digital Library** and **hcibib** (hcibib stopped indexing in 2018) |
| **Search** | "ADHD" and "ADD" in title, abstract or keywords |
| **Date** | **19 February 2019** |
| **Included formats** | Full/long papers, short papers, Work-in-Progress, posters, demos, journal articles |
| **Excluded formats** | Workshop descriptions, panels, SIG proposals |
| **Hits** | **56** papers |
| **Removed** | 4 unrelated (2 abstracts only, 2 patents) |
| **Core corpus** | **52 papers** |
| **Extended corpus** | Same sources, **ca. mid-2018 to end 2020**; removed 1 workshop, 1 paper in a language none could read, and online PhD theses → **48 papers** after removing duplicates |

- **Deliberately limited to computing/HCI.** Clinical and medical journals were **not** searched (p. 4).

### Analysis (pp. 4–5)
- **All four authors close-read the core corpus**, each with one **lens**:
  - **participants** (who was involved, and how)
  - **disability** (how ADHD was explained)
  - **researchers** (research framing, discipline)
  - **technology** (design process, artefacts, purpose)
- Separate lenses helped **"chunky" reading** and let readings diverge.
- They coded subcategories, read each other's codes, and discussed papers they rated differently. The aim was **not to agree**, but to use differences productively.
- **Thematic analysis (Boyatzis):** inductive + deductive, multiple coders. They **deliberately avoided a quantitative codebook** approach (p. 5).
- **Concept mapping**, then theory from Critical Disability Studies.
- **Extended corpus:** analysed by **two of the four** coders, reusing the codes. New codes only for a new trend (p. 5).
- They **made no assumptions about the neurotype** of the authors of corpus papers (p. 5).

---

## 4. Results: what the corpus looks like (pp. 5–7)

### Paper length (p. 5, footnotes 11–12)
| Length | n | What it means |
|---|---|---|
| **Short** | **31** | e.g. ACM Extended Abstracts, 2–5 page ACM papers, 4–11 page Springer papers |
| **Medium** | **15** | 6–9 page ACM, 12–15 page Springer, 5-page IEEE |
| **Long** | **6** | 5 ACM conference papers (10–13 pages) + 1 IEEE journal paper |

### Topic × length (Table 1, p. 7)
| Topic | Short | Medium | Long | **Total** |
|---|---|---|---|---|
| Diagnosis | 5 | 7 | 2 | **14** |
| Intervention/therapy | 23 | 7 | 1 | **31** |
| ADHD as narrative | 1 | 2 | 1 | **4** |
| Abstract/general | 0 | 1 | 2 | **3** |
| **Total** | | | | **52** |

*(The row-by-length numbers in Table 1 don't match the text. See "Inconsistencies" below.)*

- **Pattern flips with length:** short papers are mostly **interventions**; long papers are mostly **diagnosis/technical** (pp. 5–6).
- Only **1 long paper** proposes a behavioural intervention (p. 6).
- Short intervention papers often build a prototype, test it with **few users**, and then the work seems to **"disappear"** (p. 6).

### Low build-up of knowledge (p. 6)
- Only **5 clusters** of papers build on each other:
  - two from the same PhD student's work (*ChillFish* and *Mobero*)
  - one on diagnosis and activity measuring
  - two short-paper clusters on **emotional regulation** and **planning skills**
- In contrast to autism research, there is **little accumulated design knowledge** about how to design for ADHD (p. 6).

### Gender and age (p. 6)
| Measure | Result |
|---|---|
| Papers with **no participants** | **12 (23.1%)** |
| Papers **not reporting gender** | **25 (48.1%)** |
| Papers reporting gender | **15 (28.8%)** |
| Participants in those 15 | **235 men/boys (74.8%)**, **78 women/girls (24.8%)**, 1 undisclosed |
| Focus on **children** | **32 papers (61.5%)** |
| Focus on **youth (teens)** | **7 (13.5%)** |
| Focus on **adults** | **10 (19.2%)** |
| No age group | **3 (5.8%)** |

- **Gender:** about 2× more boys diagnosed, but the adult ratio is almost even, so future work should **match real gender ratios** (p. 6).
- **Age skew:** the authors suggest causes: the "grows out of it" belief, the idea that early intervention helps most, and **schools** being a convenient place for research. But this **ignores a big part of the ADHD lifespan** (p. 6).

### Extended corpus trends (p. 7)
- **Faster publication rate** than the core corpus.
- Interventions still mostly short (**20 of 27**). More short diagnosis papers (**7 of 15**).
- Still mostly **one-offs**.
- New cluster: **co-regulation** of behaviour and emotion between children and caregivers; and **inclusive play spaces** for neurodiverse children.

---

## 5. Results: how papers frame ADHD (pp. 7–8)

ADHD is usually framed as **a problem for others** (family, society) more than for the person. It is presented as an urgent problem needing **early intervention** (p. 7).

| Framing | What papers do | Authors' critique |
|---|---|---|
| **4.2.1 Individual suffering** (p. 7) | Use "suffer from", "afflicting", "devastating". Call non-ADHD participants "healthy" or "normal". Call ADHD traits "undesirable", "excessive", "invasive". | Makes ADHD a **deviant "other"** and something **separate from the person**. Ignores strengths. Goes against ACM SIGACCESS writing guidelines. |
| **4.2.2 Burden to others** (p. 8) | Children "at risk" of underachievement, substance abuse, crime. Burden on family, carers, teachers, public health, even national economy. | Ignores **stigma and social context** as causes. Puts the burden **on the person to adjust**: **curative, not assistive**. |
| **4.2.3 "Interesting argument"** (p. 8) | **4 papers** use ADHD as a keyword but study **"healthy"** people, e.g. smartphone interruptions or modality effects on attention. | ADHD used as a **"sales pitch and attention grabber"**. Equates everyday inattention with ADHD. |

---

## 6. Results: role of people with ADHD in research (pp. 8–10)

*Only intervention papers were analysed here (not diagnosis or pure technical work) (p. 8).*

### UCD numbers, core corpus (p. 8)
| Measure | n |
|---|---|
| Intervention papers | **31** |
| No UCD mentioned, design rationale only | **11** |
| Plans UCD in future only | **1** |
| Claim UCD but minimal or no evidence (e.g. a passive survey) | **3** |
| **Actually followed UCD** | **16 papers (12 projects)** |
| ...of which co-design | **6 papers (4 projects)** |
| ...UCD but not co-design | **10 papers (8 projects)** |
| Papers claiming UCD out of all 52 | **19** |
| **Projects using people with ADHD as primary informants/co-designers** | **only 5** |

- **UCD without co-design (10 papers):** **no ADHD people** were interviewed before or after. Input came from teachers, parents and clinical "experts" (pp. 8–9).
- Evaluations mostly ask **whether teachers or parents see improvement**, a "view from the outside", not the user's well-being (p. 9).

### Examples (p. 9)
- **ChillFish** (breath-controlled biofeedback game): designed with professionals, tested **late** with children, and the device **didn't work adequately**. Footnote: an ethics board didn't allow children earlier.
- **Sonne et al.** (morning/bedtime routine app with timers and star rewards): parents set the routine and were interviewed. **Children's views were not reported.**
- **Garcia et al.** (wearable + "companion creature"): the creature gets happier **the less the child moves**. Children played a passive role until a final focus group.

### Co-design done better (p. 9)
- **Eriksson et al.:** workshops and lo-fi prototyping **with students with ADHD** to represent **time** in a way that fits their perception.
- **Zuckerman et al. (TangiPlan):** children set **their own routines and goals** and chose where to place reminders: "one of very few" projects giving **agency** to people with ADHD.
- **Huh & Ackerman:** interviewed **adults with ADHD** about personal information management strategies; no follow-up.
- **Counter-example, Pina et al.:** "working with families" but only **parents** were involved; children were never asked.

### Participant resistance (pp. 9–10)
- **Tactile feedback** meant to correct behaviour: participants **enjoyed the sensation** and did more of the behaviour to trigger it, so game "scores" went up while behaviour targets went down (p. 9).
- **Mobero timers** caused **stress and frustration**; one participant **hid the timers** at mealtimes (p. 9).
- **Adult time-based intervention:** rated **"intrusive"**; **one participant withdrew after 10 false alarms within 2 hours** (p. 10).
- **"Embodied resistance":** children's bodies disrupted sensor data (moving in brain scans, fiddling with electrodes), which the papers reported as data problems (p. 10).
- Eriksson et al., by contrast, designed time as **activities in order**, not clock hours: an **appreciative** result (p. 10).

### Extended corpus (p. 10)
- **14 of 27** intervention papers report UCD; **11** classical UCD.
- **6** engaged teachers, therapists or parents **but not** the ADHD participants.
- **4 papers** (one project) engaged directly with ADHD children. **But** children asked that their data **not be shared with parents and teachers** for privacy, and this request was **ignored**.
- One survey study with **ADHD adults**. Boyd et al. co-designed with families and interviewed ADHD children.
- Example: a classroom **token economy** with a glanceable display where **all children can see each other's status**.

### Summary (p. 10)
- Experiments are often **invasive** (body sensors to detect "excessive motor activity" or attention loss), sometimes for long periods, sometimes **without explicit consent**, with alerts sent to the child or visible to the **whole class**.
- **No paper explained** why ADHD children or teens were not interviewed directly. Little information on **child assent** beyond parental consent.
- A **"by-proxy" approach** ignores **power differences** and **conflicts of interest** (e.g. a teacher wants a quiet class; a child needs more activity).

---

## 7. Results: technology types (pp. 11–12)

### Technologies in the core corpus (p. 11)
| Technology | n papers | Examples |
|---|---|---|
| **Wearables** | **10** | Deep-pressure vest, wristbands + phones, breath/acceleration belts, smartwatches |
| **EEG** | **4** | Everyday tracking, neurofeedback training, evaluation of media |
| **Smartphones** | **4** | General tech, time-structuring apps |
| **AR/VR** | **3** | Skill training, time perception, brain-computer interface |
| Robots | 2 | |
| Once or twice | – | Eye-tracking games, handheld breathing controller, fidget toys, full-body games, tangibles |

### Intervention aims (p. 11)
- **Biggest group: 10 projects train focus, concentration or attention span**, mostly in children.
- 2 projects on self-regulation of attention.
- Other aims: **frustration tolerance**, **working memory**, **self-regulation** (breathing, emotion, "motor excess"), **suppressing impulsive action** (2 projects), **time perception**, **home routines** (2), **parenting strategies**, and **only 1** on personal information management for **adults**.
- **Hyperactivity** is used as a diagnostic signal, though only some people with ADHD are hyperactive.

### 4.4.1 Controlling body movements (p. 11)
- Wearables are often **intrusive and stigmatising** and use **stimulus–response conditioning**.
- **Blurtline:** a chest belt that warns children before they speak impulsively. Risk of **false alarms** when a child is doing calming breathing.
- **Sonne et al.:** **8 accelerometers**, a heart-rate sensor and an EEG headset to detect loss of attention in class. **Alerts might act as distractors themselves.**
- Movement may actually help a child **focus or calm down**, which these designs ignore.
- Risk: users learn that how they comfortably move is **wrong**.

### 4.4.2 Diagnosis (pp. 11–12)
- Motivated by wanting **"objective"** assessment and less clinician workload.
- Methods: **fMRI/MRI (6)**, EEG (2), eye tracking (3), touchscreen or movement data (6), combined bio-data (2), screen-based tasks (3), **machine learning** on questionnaires or task-switching performance.
- **All** diagnostic papers rely on **outside observation**. Audience = clinicians.
- **Only 1** considers **self-diagnosis**. Only one 2020 CHI paper interviewed the children about the experience (p. 12).

### Extended corpus tech (p. 12)
- **Attention and concentration** still dominate (**7**): screen focus training, an eye-gaze game, and **adaptive learning environments that guide attention via an on-screen virtual agent**.
- **Time management (2)**, including the **only paper on adults**.
- Self-regulation via **token economies**.
- **Response inhibition / impulsivity (2)**.
- A **voice bot** for daily tasks, goals and planning.
- Boyd et al.: **sensory-inclusive play spaces**.

> **Note for your lit review:** the core corpus includes a paper on **"Extending Attention Span of ADHD Children through an Eye Tracker Directed Adaptive User Interface"** (ref [4], Asiry et al. 2015, p. 17). It is listed as an intervention (Table 1, p. 7). This is the closest prior work to an attention-adaptive UI, and Spiel's critique of attention-training applies to it.

---

## 8. Discussion (pp. 12–15)

### 5.1 Population of interest (p. 12)
- Papers reduce people with ADHD to **symptoms** to detect and fix.
- Most tech is **not meant to be used or controlled by people with ADHD**, but by others around them.
- "**Nothing about us without us**": people must be actively involved, especially when they are **data sources** or **tracked**. Footnote 24: this means seeking their views (interviews, co-design), **not** requiring researchers to have or disclose ADHD.

### 5.2 UCD without the users (pp. 12–13)
- Most projects **don't meet modern UCD standards**.
- Teachers/parents/clinicians = **proxy users**. In UCD, the people who wear or use the system are the **primary stakeholders**.
- **Testing with neurotypical people can't replace testing with ADHD users**, just as simulating a disability doesn't replace lived experience.
- **Only ~12%** of core papers interviewed or got feedback from ADHD individuals (p. 13).
- Child–computer interaction already says children should be **testers, informants or design partners**.

### 5.3 Study subjects without subjectivity (p. 13)
- **Consent questions:** Can parents consent for children? Can clinicians represent adults' wishes?
- **Ethics boards** treat children and disabled people as **vulnerable**. This creates incentives to **work through teachers and parents** and to **pre-test prototypes on neurotypical people** first. Unhelpful designs then go unchallenged.
- The authors found **no direct evidence** that ethics boards blocked involvement, because **no paper explained** why ADHD people weren't interviewed.

### 5.4 Crip technoscience for ADHD research (p. 14)
Their own speculations, which they say do **not** replace involving people with ADHD:
1. **Disabled people as knowers and makers:** collaborative partnerships; allyship when disclosure isn't safe.
2. **Access as friction:** don't automatically smooth over friction. Ask **why** it appears. Neurodiverse groups' differences can be productive.
3. **Interdependence as political:** everyone depends on others. Researchers should state the **politics** of their tech.
4. **Disability justice:** put the design's **impact on the community** above the designer's intentions; attend to harms caused.

### 5.5 Reading while neurodivergent (pp. 14–15)
- The authors read descriptions **of themselves and their families**: drill techniques, **reward and punishment**, little care for emotional well-being.
- They admit **bias** and an **emotional reaction**, but argue their marginalised view adds a needed perspective. They **don't claim to speak for all** people with ADHD.

---

## 9. Implications and recommendations (pp. 15–16)

### 6.1 Conceptualising ADHD (p. 15)
- The dominant frame is the **medical deficit model**. This causes "plain faulty assumptions" and **active harm**.
- **Attention-training assumption:** many papers assume neurotypical "paying attention" helps people with ADHD in the same way. This:
  - only sees **distractibility**, ignoring **hyperfocus**
  - ignores that attention is **highly contextual** (a strategy for building prototypes may not work for writing a paper)
  - trains attention on **random lab tasks** that **don't transfer** and ignore **motivation and goals**
- **Behaviourism** is still common despite being called ineffective and harmful elsewhere. The authors link it to **higher depression and suicidal-ideation rates** among people with ADHD (citing other work, not their own data).
- **Three asks to researchers:** (a) acknowledge possible harms, (b) use **appreciative, non-deficit language**, (c) recognise the "other" group may be **closer than assumed** (p. 15).

### 6.2 Neurodivergent people as research partners (p. 15)
- Advocate with **IRBs/ethics committees** for UCD and participatory approaches.
- Argue explicitly why ADHD participants are **not "higher risk"** and why their participation is **essential**.
- Share examples of **IRB-approved co-design** with "vulnerable" groups.
- Partner with ADHD researchers and activist organisations.

### 6.3 Attending to technology (pp. 15–16)
- Design for ADHD as **a difference**, build on **strengths** (ability-based design).
- **Adults:** a significant lack of tech for adults with ADHD. Adults lead successful work lives but may need **different stimuli**. Daily-structure tools should give **flexible options** for complex lives (p. 16).
- **Move away from behaviourist "disciplining"** interventions.
- **Diagnostic tech** could be **dialogical**, consider age and gender, and support **self-determined management**.
- **Executive functioning on self-given tasks:** help people do what **they** want to succeed at, intrinsically, not follow an outside task regime (p. 16; footnote 26 links this to **self-determination theory**).
- **Strengths to support:** creativity, connecting different areas, abstracting, planning (for others).
- Study how people with ADHD **already use and adapt existing tech** (e.g. social media communities).
- Study **why neurotypical strategies fail** people with ADHD, e.g. **weekly calendar planning** (p. 16).

### 6.4 Gaps in research (p. 16)
- Biggest gap for the authors: **adults**, including **older adults**.
- Adults' lives are less externally structured, so tech would play **different roles**. Children also have **less power** than adults, so working with adults can **challenge paternalism**.
- They say this gap list is **not complete**.

---

## 10. Conclusion (pp. 16–17)
- People with ADHD are often **kept from co-producing** tech meant to help them.
- Research focuses on **diagnosis and intervention**; attitudes are only starting to change.
- Researchers should drop their **commitment to neurotypical norms** and work with ADHD people from a position of **solidarity**, not paternalism.

---

## 11. Author-stated limitations

1. **All authors are white and from the Global North** (p. 17).
2. They have **privileged access to diagnosis** (which also unlocks accommodations) and to academic careers (p. 17).
3. They **can't speak for all people with ADHD**, only for their shared analysis (pp. 15, 17).
4. Their reading is **biased** and **emotionally affected** by personal involvement (pp. 4, 14).
5. **Computing/HCI only.** No clinical or medical journals were searched (p. 4).
6. **Extended corpus** got only a **high-level analysis** by **two of four** coders (pp. 4–5).
7. Their crip-technoscience ideas are **speculation** and don't replace involving people with ADHD (p. 14).
8. Claims about **ethics boards** are inference. They rely on **future work** interviewing authors about ethics procedures (p. 13).
9. The gaps list is **"by no means"** complete (p. 16).
10. Paper length limits stopped them going deeper on some points (footnote 22, p. 11).

---

## 12. What it does NOT show

- **No new empirical data.** No participants, no user study, no experiment. It is an **interpretive** reading of papers.
- **No effect sizes or efficacy data.** It does **not** test whether any ADHD tech works.
- **Not a systematic review.** No PRISMA, no risk-of-bias scoring, no inter-rater reliability statistics (they rejected a codebook approach on purpose, p. 5).
- **Population of the corpus:** mostly **children (61.5%)**; adults only **19.2%**; mostly **male** participants where gender was reported (p. 6).
- **Setting:** mostly schools, homes and labs. **Not university study or e-learning** specifically.
- **Time window:** papers up to **end of 2020** only (p. 4). Nothing on recent AI tools.
- **Not about learning outcomes** or study apps. It doesn't give concrete UI rules (colours, layouts, timers). Its guidance is about **values, framing and process**.
- **No direct evidence** on distraction blockers. The closest material is the critique of intrusive alerts and timers (pp. 9–11).
- **"About 12%"** and the UCD counts are the authors' own coding, not independently checked.

---

## 13. Notes for accurate citing

### What the paper CAN support
- Most ADHD tech in **computing/HCI** (to 2020) frames ADHD as a **deficit** and aims to **normalise** behaviour.
- People with ADHD are **rarely design partners**; proxies (parents, teachers, clinicians) dominate.
- Research is **skewed to children** and lacks **adults**.
- Intrusive interventions (alerts, timers, false alarms) can provoke **resistance** and **withdrawal**.
- Calls for **strengths-based**, **non-behaviourist**, **co-designed** tech that supports **self-chosen goals**.
- The argument that **attention is contextual** and lab-trained attention may not transfer (an **argument**, not a tested finding).

### What it CANNOT support
- "ADHD apps don't work" or "attention training is ineffective". They **didn't measure** efficacy.
- "Behaviourist designs cause depression." They **cite** other work linking behaviourism-related stigma to depression and suicide; they didn't test it.
- Anything about **university students** or **study apps** directly.
- Any **specific UI design rule**.

### Wording traps
- Call it a **"critical literature review"**, **not** a "systematic review".
- Say **"52 papers"** (core corpus), **not "52 studies"**: 12 had no participants (p. 6). The **48** extended-corpus papers were only analysed at a high level.
- The corpus is **computing and HCI** literature only (ACM DL + hcibib).
- Percentages for children/adults are **% of papers**, not % of participants.
- "**Neurodivergent readers**" = the **authors**. It is an insider reading, not a survey of ADHD users.
- **"About 12%"** is printed as "roughly 12%" (p. 13). Keep the "roughly".
- "Only 5 projects" used people with ADHD as **primary informants and/or co-designers**. Don't say "only 5 papers involved ADHD participants": many papers tested tech **on** them.
- The authors prefer **identity-affirming** language. Avoid "suffering from ADHD" in your own writing; they criticise it (p. 7).

### Honest links to your other papers
- **Hariadi 2026 (CHI; neurodivergent students and rigid distraction blockers):**
  - **Strong thematic fit.** Spiel shows that **rigid, externally imposed** tools (timers, alerts, rewards) provoke **resistance** (hidden timers, quitting after false alarms, pp. 9–10). Hariadi's finding about rigid blockers fits this pattern.
  - Spiel calls for tech that supports **self-given tasks** and **flexible options** (p. 16). That backs making your blocker **optional and user-controlled**.
  - **But** Spiel's corpus ends in 2020 and is mostly **children**. Present it as **consistent with** Hariadi, not as evidence about students' blocker use.
- **Fontaine 2019 and du Plooy 2024 (adaptive e-learning reviews):**
  - Those reviews cover **adaptivity to performance**. Spiel adds the **ethics and framing** layer: adapting to "attention" can easily become **training users towards a norm**.
  - Spiel's corpus includes an **eye-tracker-driven adaptive UI** to extend attention span (ref [4]) and, in the extended corpus, **adaptive learning environments guiding attention** (p. 12). Spiel critiques the attention-training goal, not adaptivity itself.
  - Use together: Fontaine/du Plooy = adaptivity **can** help learning; Spiel = **how** to frame and design it for ADHD users responsibly.
- **Biedermann 2021:** **not cited** in Spiel's reference list. No direct link in this paper.
- **UI/UX theme papers (Gunawardana 2025, Alonso-Virgós 2026, Das 2025, Zhu 2026, Tang 2025, Halpin 2025/2026, Gallagher 2023, Parmar 2026, Díaz 2025, Aljedaani 2026, Xu 2025, Faudzi 2023, Kusumasari 2018):**
  - **None are cited** by Spiel (most are later than 2022; Kusumasari 2018 is not in the reference list).
  - **Best use:** Spiel gives you a **critical lens** to compare them. For each, check:
    1. Were people with ADHD **co-designers/informants**, or only **testers** or represented by **proxies**?
    2. **Children or adults**?
    3. **Deficit** or **strengths** framing?
    4. **Behaviourist rewards** (points, tokens) or support for **self-chosen goals**?
  - I have not checked those papers here, so don't claim they share Spiel's findings without reading them.
- **Related review cited by Spiel:** Cibrian et al. 2022 (ref [26], p. 17), a review of self-regulation tech for **children** with ADHD.

### Inconsistencies and surprises in the source text (check the PDF before quoting)
- **Table 1 vs text on paper length.** The text and footnotes say **31 short / 15 medium / 6 long** (p. 5). Figure 1 matches this. But **Table 1's rows add up to 29 short / 17 medium / 6 long** (p. 7). Topic totals (14 / 31 / 4 / 3 = 52) match.
- **Table 1, Intervention "medium" lists only 6 references** ([42, 59, 81, 113, 126, 144]) but says **n = 7** (p. 7).
- **Duplicate reference:** refs **[180] and [181]** are the **same Zuckerman et al. 2015 IDC paper**, printed twice (p. 21). Table 1 cites both as "[180–182]".
- **Diagnosis count:** p. 12 says "**twelve** publications in our core corpus" focus on diagnosis, but Table 1 and Figure 1 give **14** (pp. 6–7).
- **Ref [97] (tactile robot)** is classed as **Diagnosis** in Table 1 (p. 7), but the text discusses it as an **intervention** (tactile feedback, robots, social touch; pp. 9, 11).
- **Core vs extended mixing:** the core-corpus diagnosis paragraph cites "one recent **2020** CHI paper [88]" (p. 12), but the core search was run on **19 Feb 2019** (p. 4). That paper must belong to the extended corpus.
- **Extended corpus "only four" papers:** "Only four publications (all from the same project)" engaged directly with ADHD children, then Boyd et al. [19] is said to **interview ADHD children** too (p. 10). That makes at least five.
- **Corpus windows overlap:** core search to Feb 2019; extended from "ca. mid 2018". They say duplicates were removed (p. 4), so not an error, but the boundary is fuzzy.
- **Running header** on even pages reads "**Anonymous**" instead of the authors' names (e.g. pp. 2, 4, 6). It is a leftover from the anonymised review version. Harmless, but don't cite the author as "Anonymous".
- **Rua M. Williams's affiliation** is printed as "**University of Purdue**" (p. 1), not the usual "Purdue University". Copy it as printed only if your style requires it.
- **Numbers that do add up (checked):** footnote 11 sums to 31 short papers and footnote 12 to 15 medium (p. 5). Gender: 235 + 78 + 1 = 314; 74.8% and 24.8% are correct. Age: 32 + 7 + 10 + 3 = 52 (p. 6). UCD: 11 + 1 + 3 + 16 = 31; 16 + 3 = 19 claims (p. 8).

---

## ✍️ Ready-to-use sentences

1. A critical review of 52 computing and HCI papers found that most ADHD technologies aimed to reduce behaviours that others saw as disruptive \cite{spiel2022}.
2. People with ADHD were rarely design partners, and researchers often consulted parents, teachers or clinicians instead \cite{spiel2022}.
3. Most of this research focused on children, and technology for adults with ADHD was rare \cite{spiel2022}.
4. Spiel et al. argue that attention is highly contextual, so attention trained on lab tasks may not transfer to real tasks \cite{spiel2022}.
5. Some participants resisted intrusive tools, and one adult left a trial after ten false alarms in two hours \cite{spiel2022}.
6. The authors recommend tools that support users' own goals and offer flexible options, rather than enforcing outside rules \cite{spiel2022}.

---

## BibTeX

```bibtex
@inproceedings{spiel2022,
  author    = {Spiel, Katta and Hornecker, Eva and Williams, Rua M. and Good, Judith},
  title     = {{ADHD} and Technology Research -- Investigated by Neurodivergent Readers},
  booktitle = {CHI Conference on Human Factors in Computing Systems (CHI '22)},
  year      = {2022},
  publisher = {ACM},
  address   = {New York, NY, USA},
  location  = {New Orleans, LA, USA},
  numpages  = {21},
  isbn      = {978-1-4503-9157-3},
  doi       = {10.1145/3491102.3517592}
}
```
- Built only from the **ACM Reference Format** box and footer on p. 1.
- The PDF prints **no article number and no page range**, so `pages` is left out. It only says "21 pages".
- `{ADHD}` is in braces so IEEEtran keeps the capitals. The en dash in the title is written as `--`.
- IEEEtran ignores `location` and `numpages`; they are harmless.
