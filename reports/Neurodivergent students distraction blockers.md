# Neurodivergent students and distraction blockers: paper summary

**Paper:** Hariadi, M. C., Chow, K., & McGrenere, J. (2026). *Advancing Inclusive Digital Well-Being Tools: How Neurodivergent Students Use Distraction Blockers.* In Proceedings of CHI '26 (April 13–17, 2026, Barcelona, Spain). ACM. 18 pages. https://doi.org/10.1145/3772318.3790801
**Affiliation:** Computer Science, University of British Columbia (Hariadi and Chow contributed equally).
**Licence:** CC BY 4.0.
**Type:** Qualitative interview study (HCI / accessibility).

---

## 1. One-paragraph summary

Distraction blockers (Forest, Freedom, Apple Screen Time and similar) are marketed to help people focus, but they have been designed and studied with general populations, so they may assume "neuronormative" ways of working, such as fixed schedules and linear time. The authors interviewed **27 post-secondary students in Canada and the US with ADHD, autism (ASD) and/or generalized anxiety disorder (GAD)** and ran a **reflexive thematic analysis**. They report **three themes**. (1) Students use blockers to **regulate stimulation and gain control**, but they also deliberately turn them *off* to self-soothe, and they treat some "rabbit holes" and hyperfocus as valuable. (2) Students build blockers into **personal focus rituals**, but the **rigid, time-boxed design** clashes with their **non-linear work rhythms**. (3) Blockers can **reinforce self-stigma**: they feel like a "crutch" and prompt comparisons with neurotypical peers, though social support helps. The paper proposes **five design opportunities** and extends the known **"Goldilocks" flexibility-vs-structure tension** with an inclusive perspective.

---

## 2. Motivation and research gap

- In the "attention economy", digital distractions fragment people's focus. Digital well-being tools, including distraction blockers, are now everywhere.
- **Definition used:** distraction blockers are software that restricts access to distracting apps, websites or notifications, sometimes combined with timer-based focus sessions such as Pomodoro.
- Neurodivergent students have particular difficulties with **focus, time management, task prioritization, time blindness, emotional reactivity and executive dysfunction**. They also do **extra unseen labour** to adapt to environments designed for neurotypical people.
- **Gap:** prior HCI research on blockers has **not separated neurotypical from neurodivergent users** (it used broad student or workplace samples). It has mostly **designed and evaluated interventions** with reductive metrics (screen time, "addiction") rather than doing in-depth qualitative need-finding.
- **Risk:** the tools may build in neuronormative expectations, such as rigid time structures and fixed schedules.

### Research questions
- **RQ1:** How do neurodivergent post-secondary students integrate distraction blockers into their academic lives?
- **RQ2:** What benefits and challenges do they experience when using distraction blockers?

### Contributions claimed
1. Empirical insights into how neurodivergent students integrate blockers: they adapt them for self-regulation, but the tools can also make self-stigmatizing comparisons worse.
2. Five design opportunities that build on neurodivergent strengths and support diverse rhythms of work and rest, plus contextual factors that add an inclusive angle to the flexibility-vs-structure tension.

---

## 3. Background and related work (key points)

### 3.1 Neurodivergence
- **Neurotypical** means cognition, attention and sensory processing that match dominant societal norms. **Neurodivergent** means profiles that diverge significantly (ADHD, ASD, GAD, and also dyslexia, OCD, bipolar disorder, Tourette's). The terms come from the **neurodiversity paradigm**, which frames divergence as natural variation rather than deficit.
- The authors note that "neurotypical" implies a single normative brain, and that chronic stress can produce similar traits without a diagnosis.
- Neurodivergence is **not always a disability**. Legal status varies, for example ADHD is a legal disability in Canada but not formally recognized in Singapore.
- **Common challenges:** time blindness, sensory overstimulation and executive dysfunction. These lead to procrastination cycles, extended inactivity or hyperfocus.
- **Coping strategies:** alarms, focus timers, routines, noise-cancelling headphones.
- **Strengths:** hyperfocus, pattern recognition, creativity, innovative problem-solving.
- **North American (and UK/Australia/NZ) universities:** rigid structures emphasizing sustained focus and deadlines, barriers around diagnosis and disclosure, and stigma. These lead to lower self-efficacy and engagement.

### 3.2 Distraction blockers in general populations
- Blockers are a subset of **digital self-control tools (DSCTs)** (Lyngs et al.). Pomodoro-style timers support task initiation and sustained attention.
- **Benefits:** they reduce unintentional use and curb "rabbit holing".
- **Downsides:** overly strict blockers frustrate users and lead to workarounds or abandonment.
- **The "Goldilocks" level of support (Lyngs et al.):** too little support fails to change behaviour, and too much frustrates users. For blocking, the "just right" level relates to how much effort it takes to get around restrictions. For goal advancement, it relates to how often users are reminded of their goals. This work assumes users have **fairly homogeneous needs**.
- **Toggle-based alternatives:** *Attention Mode* (Hacioglu et al.) lets users switch off interface elements. *Purpose Mode* (Lee et al.) is a browser extension that switches off attention-capturing design patterns and reduced distraction time and frustration.
- **Biedermann et al.'s systematic review** found that reductive metrics dominate and called for more qualitative work. This study answers that call.

### 3.3 Designing for neurodivergent users
- Much existing technology is **deficit-based**, aiming to "fix" people towards neurotypical norms. One example is ABA-based software such as *TeachTown*. ABA (Applied Behaviour Analysis) is widely criticized as ineffective long-term and potentially harmful.
- Burtscher and Gerling critique the **"curative imaginary"** in workplace technology. Tcherdakoff et al. found participants feared being seen as less capable or over-reliant on assistive technology.
- A growing **strengths-based** HCI movement focuses on capabilities, autonomy and self-determination. This paper positions itself within that movement.

---

## 4. Method

### Eligibility
- 19 years or older, comfortable speaking English.
- **Self-identified** as experiencing ADHD, ASD, GAD or a combination. Self-diagnosis was accepted because of barriers to formal diagnosis, which has precedent in HCI.
- Rated their neurodivergence's impact on daily life as **3 or above on a 5-point Likert scale** ("moderate" or more).
- Used a distraction blocker **at least once every three weeks**.
- **Why these three conditions:** they overlap heavily in symptoms affecting productivity (focus, time management, prioritization, time blindness) and frequently co-occur.

### Recruitment
- Eligibility survey via public recruitment platforms, social media and the team's personal networks (convenience sampling).
- **133** completed the survey and **29** were ineligible. All **104** eligible people were invited, and interviews continued until the data was rich enough.

### Participants (n = 27)
- **Gender:** 18 women, 6 men, 4 non-binary or gender-diverse (one participant identified as both a woman and non-binary).
- **Age:** 19–28, median 22.
- **Location:** English-speaking universities in Canada and the US. Some spoke English as a second or third language.
- **Level:** 23 undergraduates, 3 on a second undergraduate degree, 2 master's students, 2 PhD candidates. (These add up to 30, so the categories presumably overlap. The paper doesn't explain this.)
- **Disciplines:** computer science, cognitive systems, psychology, commerce, biology, physics, and others.
- **Conditions (including co-occurrence):** ADHD reported 17 times, ASD 7, GAD 7. The most common combinations were **ADHD only (7), GAD only (7) and ADHD+GAD (6)**.
- **17** had at least one formal diagnosis (disclosed voluntarily), **10** were fully self-diagnosed, and **8** took prescribed medication.
- **Mean impact rating:** 3.74 (SD 0.53) on the 1–5 scale.
- **Participant labels** show conditions as subscripts: A = ADHD, S = ASD, G = GAD (e.g. P27 A,S,G). Full demographics are in Appendix Table 2.

### Procedure
- Semi-structured interviews over Zoom, conducted by the **first author** in **April–May 2025**.
- **Duration:** mean 64.2 minutes (min 37.6, max 110.7). 21 of 27 kept their video on.
- Participants were given a standardized definition of distraction blockers with examples (Forest, Freedom, StayFocusd, Apple Screen Time).
- Audio-recorded and transcribed. Participants received a **$20 CAD gift card**, and the study had ethics board approval.
- **Five protocol areas:**
  1. Their experience of neurodivergence and its impact on study and coping.
  2. Usage patterns and contexts.
  3. Benefits and challenges, including time perception, task initiation and sensory overstimulation.
  4. Combination with other productivity tools and routines.
  5. Social aspects: using blockers in public, and stigma.
- Participants were also asked how they would **redesign** blockers. The analysis focused on academic scenarios.

### Analysis
- **Reflexive thematic analysis** (Braun and Clarke) in **NVivo 14**.
- The first author did the initial inductive coding. The second author independently coded **6 of 27** transcripts and helped refine the coding approach. Codes were then iteratively grouped into themes and subthemes. The third author contributed interpretive perspective, and the wider research group gave feedback.
- Example codes: "executive dysfunction", "identity-based stigma", "agency in self-regulation", and community terms like "craving dopamine" and "hyperfocus".
- **No frequency counts** are reported, following reflexive TA best practice. The paper uses "a few / some / many / most" instead. The aim was reflexivity, **not** inter-rater consensus or reliability.

### Positionality
- The first author has Diversity, Equity and Inclusion (DEI) and neurodiversity advocacy experience.
- One team member is neurodivergent with formal diagnoses of two of the three conditions.
- Two team members use distraction blockers, and one does assistive technology research.
- The authors acknowledge that their positionality shaped their interpretation.

---

## 5. Findings

### 5.1 Blocker usage context
- **Most used:** Apple Screen Time (16/27), Forest (9/27), Freedom (5/27). Others included GoFucking Work, StayFocusd, SelfControl, AppBlock, OnePlus Focus Mode and Samsung Digital Wellbeing (Figure 2).
- **More than half** used several blockers together.
- **Frequency (survey):** 12 daily, 11 several times a week, 4 once every few weeks.
- **Caveat:** two participants (P13, P19) revealed in interview that they had stopped using blockers for years. The authors kept their data and asked about why they adopted and later dropped the tools.
- **Patterns varied widely:** toggling on and off several times a day (P26), always on, on only during study sessions, or a fixed daily amount.
- Blockers were combined with **physical stimulation aids** (fidget toys, chew stim toys, stress balls). Most used blockers mainly for **studying**.

### 5.2 Theme 1: Adapting distraction blockers to regulate stimulation (RQ1 and RQ2)

**(a) Blocking to manage overstimulation and establish control.**
- Many participants framed blockers as tools for **managing overstimulation and creating control and predictability**, not just for blocking distractions. "Overstimulation" covered sensory, cognitive and digital input.
- **P17:** in a noisy classroom after a full workday, she used headphones and a 15-minute work / 3-minute break timer, focused for two more hours, and left "happy and satisfied".
- **Unpredictability** was particularly distressing ("fight or flight", P26). **P27:** stimulation is fine "as long as it's under [her] control". She described her blocker as protection: "Put me in your protection. Can't handle it".
- **Proactive use:** P16 used Screen Time to prevent overstimulation from reels before it happened, because she can't predict when noise and fast content will become too much.
- **Interpretation:** for these users, control and predictability matter more than productivity. This may set them apart from neurotypical users.

**(b) Intentionally turning blockers off to self-soothe.**
- Many deliberately **disabled** blockers to regulate anxiety, low moods, or even overstimulation from studying. For example, P3 lifted TikTok and Instagram limits during a "bad mental week".
- **P26:** "these time blocker things are actually going to hurt me" when already overstimulated.
- **P8:** TikTok and Instagram "help me not get overstimulated... it's just an escape".
- **Key insight:** self-regulation can mean **seeking the right kind and level of stimulation, not blocking all of it**. This is highly individual and contrasts with P16. Rigid blockers can take away users' agency to manage their own stimulation.

**(c) Deliberate "rabbit holes" and hyperfocus.**
- Rabbit holes were both a **risk and a resource**. What mattered was **intentionality and control**.
- **P21:** enjoys deep dives on "sub-subjects". The blocker acts as "insurance" against losing hours and helps her notice time passing, which counters time blindness.
- **P8:** "I love wasting two hours", framing it as valued hyperfocus.
- **Negative side:** P10's music or scrolling ritual sometimes slid into unintended rabbit holes. This led to guilt, which made returning to work harder, which led to more avoidance: a vicious cycle.
- **Tension:** blockers interrupt unproductive rabbit holes, but they can also block **valuable deep engagement**, which conflicts with hyperfocus as a strength.

### 5.3 Theme 2: Negotiating personalized work practices with blocker design (RQ1 and RQ2)

**(a) Embedding blockers into neurodivergent focus rituals.**
- Participants built elaborate rituals involving environment preparation, organizing materials and sensory cues.
- **P12:** has to clean her room and desk first, uses white noise and a timer, and says that without these "it kind of falls apart real quick".
- **P2:** opens the right tabs, a study document and a reference document, then puts headphones on. The blocker is the **last step**, "turning off the world".
- Blockers were **integral parts of routines, not standalone solutions**. They often served as the final cue to move from preparation into focus.
- **Fragility:** focus becomes dependent on ideal conditions, and small disruptions (settings changes, unexpected timer notifications) can break the ritual.

**(b) Tensions between non-linear work rhythms and rigid tool design.**
- Most described productivity as **non-linear**: bursts of hyperfocus, "spontaneous" work depending on energy (P9), working "by vibe" (P24).
- **Structure still helped.** P8 valued the visible, physical timer: "Here's your timer. Get it done."
- **Rigid timers caused anxiety.** P2 said they "gear my anxiety a little bit" (motivating but stressful). P26: asking for more time "was just causing me more stress. So I just went and turned off the whole thing."
- **Adaptations:**
  - Timers were used **to signal the start of a focused session, not to enforce exact intervals**. P17: it "gets me in that frame". P12 sets short intervals to create urgency, then sees how far she gets.
  - Participants **ignored or reset timers once in flow**. P10: "the hyperfocus thing is like a lottery". Once in flow she can go for hours without the blocker. P21: focus is "so precious, so limited", so she ignores break alarms. Being interrupted makes it hard to get immersion back.

### 5.4 Theme 3: When distraction blockers reinforce self-stigma (RQ2)

**(a) A "crutch" or a "scaffold"?** These are the authors' analytic terms, not participants' words.
- **Crutch (most accounts):**
  - P22: "depending too much"; "Do you have to use this app for the rest of your life?"
  - P24: "upset that I couldn't do things myself".
  - P10 avoids Forest to prove self-sufficiency: "I kind of mentally gaslight myself".
- **When blockers fail, it hurts more.** P13 stopped using them because failure brought "a deeper sense of dread... hopeless point".
- **Agency and self-efficacy:**
  - P21: "I shouldn't have to depend on this."
  - P6 compared it to a child's dependence on parents: over-reliance can "kill your self-discipline".
  - The language of what one **"should"** be able to do points to internalized neuronormative standards.
- **Scaffold (a few accounts):** P23 sees blockers as temporary supports that build habits ("my body will adapt to it"), "waiting for that day where I will not even think about opening WhatsApp."
- **Conclusion:** blockers can **both scaffold and undermine self-efficacy, depending on how their use is framed**.

**(b) Surfacing comparisons with neuronormative productivity standards.**
- **P6:** a friend uses Forest for two-hour stretches while she struggles to reach 20 minutes. "Doesn't everyone struggle with this? But apparently, they don't... just another cross I have to bear."
- **P9:** timer-based blockers assume you can estimate task time, which she has never been able to do, unlike neurotypical peers who schedule study time.
- **P27:** feels she must "spend 12 hours trying to compensate" for not being focused for all 8, although "nobody expects" this. Internalized comparisons, not real demands, drive the overwork, and the norm itself (focus all day) is unrealistic.

**(c) Counteracting self-stigma through social support.**
- Feelings of inadequacy were **mostly internal, not caused by others' judgement**.
- Using blockers in public felt **normal**, especially among neurodivergent peers:
  - P10: "they're probably using it too".
  - P11: friends with ADHD.
  - P13: blockers are "in fashion" through online study communities.
  - P6 celebrates friends' Forest gardens: "it's not stigma — it's more of a positive thing".
- **P3:** people judge "the underlying neurodivergence", not the tool.
- **Hierarchical or evaluative contexts:** some would hesitate to tell **professors** about blocker use for fear of being seen as inferior or biased against (P3).
- **Culture:** P23 (Canadian, Iranian heritage) and P24 (international student from India) perceived more stigma in their home cultures.
- **Conclusion:** peers normalize blockers and reduce external stigma. The most persistent problem is **self-stigma** and internalized standards of self-control.

---

## 6. Discussion

### 6.1 Relation to prior work
- Prior work mostly **designs and evaluates interventions** with general populations. This study does qualitative need-finding with neurodivergent users.
- Self-regulation and emotion regulation have been discussed in procrastination research but **not connected to blocker design**. Digital well-being literature rarely addresses **fear of overstimulation** or the **sensory impact** of content.
- **Mark et al.:** blocking increased stress for some knowledge workers (especially those high in self-control), but that was in general populations. Here, participants turned blockers off for **self-regulation and sensory needs**, not only to reduce stress.
- Prior work notes frustration when blockers misalign with work. This paper goes further by describing **non-linear temporal experience**, and by showing that the mismatch becomes **internalized as personal failure (shame, self-stigma)**. These constructs are rarely discussed in digital well-being research, which tends to focus on stress or annoyance.

### 6.2 Integrating self-regulation needs: "digital stimming"
- The paper challenges the binary of "focus time = good, distracted time = bad". "Unproductive" time can help people ease into work, in line with more holistic views of productivity and well-being.
- **New concept: "digital stimming".** This is deliberate, controlled engagement with "distracting" digital content to support emotional regulation and transitions into focus, by analogy with stimming. It needs further research and is hard to do in an attention-monetizing ecosystem.
- **Problems with current extensions** (e.g. Screen Time's "5 more minutes"):
  1. Feed content is designed to be compelling.
  2. Time limits cut content off mid-stream, which leads to repeated extension requests.
- **Proposal:** curated content (by the user or the system) that is **familiar, structured, comforting and predictable**, fits the time window, and avoids sudden loud noises. One example is clips from a familiar sitcom with clear endings.

> **Design Opportunity 1:** Support intentional, controlled "digital stimming" via curated distractions that give the right amount of familiar, comfortable stimulation for restful breaks or gradual transitions to focus, fitting neatly within a defined time window.

### 6.3 Emotional impact: from deficit to validation
- Blockers should **validate and celebrate cognitive diversity**. Suggestions: positive feedback on progress, normalizing blocker use, in-app resources about neurodivergent rhythms and strengths, affirming messages after sessions, a range of blocking levels, and encouraging self-kindness after missed goals.
- **New concept: "personalized growth".** This means building self-acceptance and strategies that fit a person's natural rhythms. It **does not reject productivity or independence**, but it doesn't impose neurotypical standards. Needing more scaffolding is "situational", not shameful.
- Blockers could **gradually reduce how strong or rigid they are** as the user's self-efficacy grows, which supports the scaffold framing.

> **Design Opportunity 2:** Through targeted messaging, frame blockers as scaffolds for individual growth towards self-acceptance and self-efficacy, not crutches associated with deficiency, self-stigma or neurotypical norms. Personalized configurations should reflect individual growth and context.

### 6.4 An inclusive view of the "Goldilocks" level of support
The paper extends Lyngs et al.: rather than one optimal level, users should be helped to find and adjust their own. It identifies **three inclusive considerations**, which could also apply to time-tracking and break-taking tools.

**1. Fluctuating cognitive and emotional states.**
- Support should adjust to chronotype (night owl vs early bird), energy and executive function on the day. Many participants' ideal blocker would anticipate their internal state.
- Fully automatic prediction is hard, so the paper proposes a **semi-automatic** approach. Short 1–2 question check-ins (e.g. a Likert rating of how likely you are to be distracted today) prompt reflection on location (busy café vs library), task type, and past difficulties.
- These check-ins adjust blocker rigidity and app access. Rigidity could also depend on how confident the system's prediction is.
- This would benefit everyone but especially neurodivergent users, whose ability to focus varies a lot with context.

> **Design Opportunity 3:** Incorporate brief 1–2 question surveys prompting users to reflect on their upcoming day, informing how they or the system dynamically adjust settings to their context-specific, evolving needs.

**2. Temporal flexibility and non-linear work.**
- Support shouldn't be tied to fixed timeframes. **Completion-based rules** are one alternative, e.g. "block until I finish drafting my CHI paper discussion".
- Blockers could integrate with an **LMS such as Canvas** (block until a set number of course elements are done).
- Blocking could be looser during **ramp-up** (or use digital stimming), with gentle check-ins if browsing suggests the user is getting derailed.
- Personalization is important: some want no rigid blocking in deep focus, while others want strict blocking to protect their flow.

> **Design Opportunity 4:** Use experience-anchored measures of time for blocking durations, rather than expecting users to estimate specific task or focus times.

**3. Social support and de-stigmatization.** Social support is double-edged: it normalizes blockers but also invites comparison.
- **Inspiration:** **body doubling**, co-working virtually or in person to stay focused, which is common in neurodivergent communities.
- **Ideas:** synced peer focus goals with collectively contributed focus time, temporarily stricter settings for accountability, and celebrating every contribution however small. Framing should remind users that everyone has different tasks, difficulty and daily capacity, so the emphasis is on encouragement rather than comparison.

> **Design Opportunity 5:** Incorporate social elements such as synced peer goals, shared focus sessions and joint celebration of successes, inspired by neurodivergent practices like body doubling.

---

## 7. Limitations and future work
- **Self-selection:** the interview sample likely over-represents people comfortable discussing their neurodivergence and under-represents those facing more stigma.
- **Context:** mainly **North American** students, where support, accommodations and openness may be greater than elsewhere. Culture was not studied, though a few international students hinted at differences.
- **Overlap with stress:** students without diagnoses can show similar traits (stress, overwork, cognitive load), so some findings may apply more widely.
- **GAD's inclusion is debated.** Some frameworks include psychiatric conditions in neurodiversity, while others restrict it to neurodevelopmental conditions.
- **Self-diagnosis** was accepted (10 of 27 had no formal diagnosis).
- **The design opportunities are generative starting points, not prescriptive implications.**
- **Future work:**
  - Professional and non-student populations, and the transition to work.
  - Larger quantitative and comparative studies (neurodivergent vs neurotypical) to test generalizability.
  - **Participatory and co-design** studies.
  - Characterizing digital stimming and testing how well it works.

## 8. Conclusion
The study moves beyond deficit narratives to show how self-regulation, identity and technology interact. Distraction blockers can **both undermine and scaffold self-efficacy**. Personal rituals, flexible self-regulation and emotional dynamics shape use in ways conventional design overlooks. The authors call for **validating, agency-centred, strengths-based** blockers and digital well-being tools, inspired by neurodivergent practices, that "benefit us all".

**Funding:** UBC WL IURA (Work Learn International Undergraduate Research Award) and NSERC (RGPIN-2023-045457).

---

## Quick reference: key terms to cite from this paper
| Term | Meaning in the paper |
|---|---|
| Distraction blocker | Software restricting distracting apps, sites or notifications, sometimes with Pomodoro-style timers; a subset of digital self-control tools |
| Neuronormative | Design and expectations built around neurotypical ways of working (fixed, linear time) |
| Goldilocks level of support | Balance between too little and too much restriction (Lyngs et al.); extended here with three inclusive considerations |
| Digital stimming | Deliberate, controlled use of "distracting" content for emotional regulation and transitions into focus (new term) |
| Crutch vs scaffold | Authors' framing: dependence that undermines self-efficacy vs temporary support that builds it |
| Personalized growth | Self-acceptance plus strategies that fit one's own rhythms, without imposing neurotypical norms (new term) |
| Body doubling | Co-working with others to stay focused; inspiration for Design Opportunity 5 |

## Notes for accurate citing
- It is a **qualitative** study with **n = 27**, so don't cite it for prevalence or effectiveness statistics. The authors deliberately avoid frequency counts.
- The five design opportunities are **proposals, not tested features**.
- Conditions were **self-reported**, and 10 participants were self-diagnosed only.
- There are minor inconsistencies in the source text: the degree counts add up to 30 for 27 participants, and P17 is labelled both A,G and A.
