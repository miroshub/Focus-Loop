# Digital self-control interventions: systematic review summary

**Paper:** Biedermann, D., Schneider, J., & Drachsler, H. (2021). Digital self-control interventions for distracting media multitasking – A systematic review. *Journal of Computer Assisted Learning*, 37(5), 1217–1231. https://doi.org/10.1111/jcal.12581
**Affiliations:** DIPF Leibniz Institute for Research and Information in Education (Frankfurt); Open University of the Netherlands; Goethe University Frankfurt.
**Timeline:** received 3 Nov 2020, revised 19 May 2021, accepted 23 May 2021.
**Licence:** open access, CC BY. **Funding:** Leibniz-Kooperative Exzellenz. No conflicts of interest.
**Type:** systematic review following PRISMA, with a narrative synthesis and effect sizes (Cohen's *d*) where they could be calculated.

---

## 1. One-paragraph summary

Apps and browser extensions promise to reduce digital distraction by blocking, goal setting or showing usage statistics, but little is known about whether they work. The authors searched five databases (ACM, Springer Link, Web of Science, IEEE Xplore, PubMed) plus snowballing. They found **16 peer-reviewed publications containing 28 interventions** and categorized them by feature: **awareness, goal advancement, blocking, content modification, reward/punishment**. Effectiveness varied:
- **Awareness-only interventions were barely effective.**
- **Sanctions only worked if they were hard enough to overcome.** Easy ones were quickly dismissed.
- **Users preferred interventions they could negotiate with**, but too little resistance meant they ignored them.

Overall confidence in the evidence is **low**: small samples, short studies (usually about a week), unclear contexts, little follow-up, and no studies in an actual learning context.

---

## 2. Motivation

- In self-directed learning (blended or online courses), digital content is **"Janus-faced"**. It gives access to knowledge, but distracting entertainment is just as accessible and is **engineered to be fun and addictive** (Eyal, 2014).
- **Evidence of the problem:**
  - Over **60%** of students felt they overused their smartphones and that phones distracted them in class (Ko et al., 2015).
  - Rosen et al. (2013) found learners **switched tasks every 6 minutes on average**, mostly to social media. Switching frequency was negatively associated with **GPA**.
  - Similar negative links with academic performance appear in Kirschner & Karpinski (2010) and Masood et al. (2020).
- **Terminology differs by field:**
  - **Psychology:** "media multitasking", which has validated surveys (e.g. Baumgartner et al., 2017). It is likely harmful to performance, though possible positive effects are debated.
  - **Workplace research:** "cyberloafing", undesirable from an employer's viewpoint.
  - **HCI:** "smartphone non-use", "self-interruption", "self-control failure".
  - The authors choose **self-control**, because it has a clear construct and model, and "self-control intervention" is the established term (Lyngs et al., 2019; Schwartz et al., 2021).

---

## 3. Theory and related work

- **Trait self-control** decides whether someone follows a short-term impulse or a long-term goal. It is **relatively stable** and **partly hereditary**, so some people are more susceptible to disruption than others.
- **Habit:** behaviour that has become automatic, built through repetition in a stable context and triggered by cues (location, a preceding action, a mental state).
  - Portable, ubiquitous devices let habits form in many contexts, so many learning disruptions are likely **habitual**.
  - Habit also explains why **heavy users severely underestimate** how much time they spend on distractions.
- **Lyngs et al. (2019)** reviewed **367 consumer self-control apps and extensions**. They built an **extended dual-systems model of self-control** (adapted from Shea et al., 2014; Figure 1) and sorted interventions into four categories:
  1. **Blocking/removing:** block apps or sites entirely, set time limits, possibly with friction to unblock (a menial task or password), or remove distracting features (newsfeed, recommendations). These interrupt **habitual** use and give users a chance to make a conscious choice.
  2. **Self-tracking:** usage statistics. These help when behaviour is **conscious**.
  3. **Goal advancement:** reminders of self-set tasks or goals. These also help when behaviour is conscious.
  4. **Reward/punishment:** points, achievements, social support or sanctions. These change the **value** of resisting a distraction (Shenhav et al., 2013).
- **Gap:** Lyngs et al. catalogued features but **not their effectiveness**.
- **The learning-specific problem:** total blocking can also block learning content, such as a lecture video hosted on the same platform as entertainment. That calls for more permissive tools, which raises questions. Do they work? Is seeing usage statistics enough? Are self-set limits followed, or are restrictions needed?

---

## 4. Research questions
- **RQ1:** Which types of intervention have evidence for achieving changes in the use of digital distractions? (Answered by a narrative, feature-based categorization.)
- **RQ2:** How effective were the interventions at alleviating digital distractions? (Answered by effect sizes where possible.)

---

## 5. Method

### Eligibility criteria
- Written in English and published in a **peer-reviewed** outlet.
- Applied a **digital intervention** to reduce distraction on a computer, smartphone or wearable.
- Reported outcomes on **changes in the use of distractions**. For blocking tools, which reduce use by definition, **use of the intervention** counted as an outcome (more blocking means less access).
- Design was either **treatment vs non-treatment group** or **single group with a baseline**.
- **Non-clinical population only.** Special-needs and **ADHD populations were explicitly excluded.**

### Search strategy
- **Search string:** (`self-control` OR `self-regulation` OR `mindwandering` OR cyberloafing OR `media multitasking` OR willpower OR `digital distractions` OR `smartphone addiction`) **AND** (intervention* OR app OR browser* OR tracker OR self-monitoring OR digital OR smartphone).
- **Databases and scope:** Web of Science (Topic), Springer Link (All), ACM Digital Library (Anywhere), IEEE Xplore (Full Text and Metadata), PubMed (All Fields).
- Screened by title, then abstract, then full text. Then **snowballing** through references and citing papers using Google Scholar.

### PRISMA flow (Figure 2)
| Stage | n |
|---|---|
| Identified: ACM 1,411; IEEE 946; PubMed 969; Springer 1,743; Web of Science 5,983 | **11,052** |
| Excluded by title | 10,896 |
| Abstracts read | 156 |
| Excluded by abstract | 99 |
| Full texts assessed | 57 |
| Excluded at full text | 44 |
| Eligible from database search | 13 |
| Added via references and citations | 3 |
| **Included publications** | **16** (28 interventions) |

### Data extraction and analysis
- **Extracted for each intervention and study:**
  - intervention description
  - research questions or hypotheses
  - outcomes and measured effects
  - year
  - design
  - population and recruitment criteria
  - duration
  - target distraction
- **Feature coding:** the first and second authors coded independently with **91% agreement**. The remaining 9% was resolved by discussion.
- **Effect sizes:** standardized mean difference (**Cohen's *d***, following Lakens, 2013).
  - Between-subjects: the difference in means divided by the average SD.
  - Within-subjects: the difference in means divided by the pooled SD.
  - The authors contacted corresponding authors when data was missing.
- **Quality and risk of bias:** they used the **NHLBI study quality assessment tools**, plus study duration, follow-up and clarity of reporting. The authors stress this rates how well each study answers *their* RQs, not whether it is a "good" or "bad" study.

### Changes to the Lyngs taxonomy
1. **"Awareness"** replaces "self-tracking" (following Parry & le Roux, 2019).
2. **"Modification of features/content"** is separated from blocking. Blocking prevents access entirely, while modification only takes effect *after* the content has been accessed.

---

## 6. The 28 interventions (Table 1)

| ID | Study | Intervention |
|---|---|---|
| #1 | Lottridge et al. (2012) | Browser redesign: "work" tabs larger, "non-work" tabs smaller and on the right, plus a work/non-work ratio bar |
| #2a/b | Ko et al. (2015) | **NUGU** app: set time goals for not using the phone; with (#2a) or without (#2b) **social comparison** |
| #3a/b | Foulonneau et al. (2016) | **TILT**: usage visualizations via messages, notifications and widgets; personalized (#3a) vs static (#3b) |
| #4 | Hiniker et al. (2016) | **MyTime**: time-limit goals for monitored apps; reminder pop-ups when the limit is reached |
| #5a/b | Y.-H. Kim et al. (2016) | **TimeAware**: time display with a **productivity** (#5a) vs **distraction** (#5b) framing |
| #6 | Terry et al. (2016) | Daily text messages with facts about the harms of media multitasking |
| #7a/b | Whittaker et al. (2016) | **meTime**: always-on dashboard of recently used apps, sized by use |
| #8 | Kim, Cho et al. (2017) | **PomodoLock**: blocks distracting apps and sites in 25-minute intervals on **both phone and PC** |
| #9a/b | Kovacs et al. (2018) | **HabitLab** browser extension: **rotating** interventions (#9a, effect on attrition); extra information and control (#9b) |
| #10a/b | Okeke et al. (2018) | **Repeated phone vibrations** when a monitored site (Facebook) is used past its limit: 5 min (#10a) or personalized (#10b) |
| #11a/b/c | Kim, Park et al. (2019) | **Lock n' Type**: type random digits before opening monitored apps: 0 (#11a), 10 (#11b), 30 (#11c) |
| #12a/b/c | Kim, Jung et al. (2019) | **Goalkeeper**: lockouts based on time goals: notification only (#12a, Non-ILM), increasing lockouts (#12b, Weak-ILM), full-day lock (#12c, Strong-ILM) |
| #13a/b | Tseng et al. (2019) | **UpTime**: **chatbot** website blocker where users must give reasons to visit sites (#13a) vs time-based blocker (#13b) |
| #14 | Holte & Ferraro (2020) | Phone display set to **grayscale** to make content less attractive |
| #15 | Loid et al. (2020) | Effect of push notifications on screen time and phone checking |
| #16a/b | Lyngs et al. (2020) | Facebook modifications: set an **action goal** on entry (#16a) vs **newsfeed removed** (#16b) |

**Monitoring scope:**
- Activities monitored were apps, programs or websites, mostly just **when an activity started and how long it lasted**. Only #16 analysed finer-grained interactions.
- **Mobile interventions:** 6 monitored all apps, 9 monitored a user- or app-defined list, and 2 monitored a single app.
- **Computer interventions:** all monitored websites, and 4 also monitored programs. 11 used URL lists and 2 targeted a single site.
- Only one intervention (#8) synced monitoring **across phone and computer**.

**Feature counts:**
| Feature | Interventions |
|---|---|
| Awareness | 16 |
| Goal advancement | 10 (mostly time-based) |
| Blocking | 9 |
| Content modification | 5 |
| Reward | 2 (variants of one intervention) |

---

## 7. Feature descriptions (RQ1)

- **Awareness:** information about one's own distraction use, intended to trigger self-reflection. The interventions varied in **mode** (in-app, SMS, push, pop-up) and **content** (statistics, messages, graphics).
  - Usage dashboards: #7, #1.
  - Notifications: SMS (#6), push (#3, #15), pop-ups (#11a, #4, #12a).
  - Most insistent: **#10's continuous vibration until the user leaves Facebook**.
  - Exceptions: #6 sent *facts about harms* rather than usage data, and #5a used *positive productivity framing*.
- **Goal advancement:** mostly **time-limit** goals (#2, #4, #12). Free-text **action** goals were rarer (#16a, #4).
  - Sanctions for going over: blocking (#12b, #12c), repeated reminders (#16a, #12a, #4), or **losing virtual points** (#2).
  - With #4, users could close the app, request an extension or dismiss the prompt.
  - #16a repeated the user's goal periodically during the Facebook visit.
- **Blocking:**
  - **Rigorous:** #8, #10, #12b, #12c, #13b. The text also mentions Mark et al. (2018) using the **Freedom** blacklist blocker during work time.
  - **Negotiable:** #11b, #11c, #13a, #12b.
  - **Pomodoro (#8):** 25 minutes of work, then a 5-minute break.
  - **UpTime (#13a):** a "break" means 5 minutes or more with no input. When work resumes, the chatbot blocks distracting sites for 25 minutes. The block can be lifted through conversation, and the chatbot *suggests* blocking after 15 minutes or more on distracting sites.
  - **Lock n' Type (#11):** random-digit entry before opening an app.
- **Content modification:** keeps the distraction usable but less appealing by removing its "engagement" elements.
  - Grayscale (#14, always on, all apps).
  - Tab redesign (#1).
  - HabitLab's rotating tweaks (#9), e.g. hiding the Facebook feed or YouTube "related videos".
  - Facebook newsfeed removal (#16b).
- **Reward/punishment:**
  - NUGU "missions" (e.g. "studying for 30 minutes") earn **points**. Any phone use except incoming calls fails the mission.
  - In #2a, users can form **groups**, do missions together and **compare** with peers.

---

## 8. Outcomes (RQ2)

### Outcome categories
| Category | What it measures | Interventions measured |
|---|---|---|
| (a) Time on distraction | time on flagged apps or sites | 17 |
| (b) Frequency of distraction starts | URL visits, app opens, phone unlocks | 9 |
| (c) Time on device | total use, including work and learning | 16 |
| (d) Intervention use | e.g. blocking sessions started; also shows whether failure was due to the design or to non-use | (Table 5) |

### Results by feature type

**Awareness: weak unless insistent.**
- **Dashboards:**
  - #7a/b gave medium-to-large reductions in time on distraction (Facebook *d* = 0.85; browsing *d* = 0.74) and total PC time (*d* = 0.61), **but they ran for only 2 days**.
  - #5 worked only with **distraction framing** (#5b), not productivity framing (#5a). Framing did not change how often people looked at the information.
- **Notifications:** no effect on device time (#3a, #15) or on phone checks (#15). Fact messages about harms (#6) had **no effect**.
- **Only insistent vibration worked:** #10a *d* = 0.49 and #10b *d* = 0.60 in Table 2. The confidence intervals cross zero: [−0.23, 1.22] and [−0.05, 1.25]. (The text reports these values inconsistently; see the notes at the end.)

**Goal advancement: works best with sanctions or action goals.**
- **Time goals with warnings:** reduced device and distraction time in #4, but **not** in #12a until a sanction was added.
- **Lockouts:**
  - Weekend use fell for all three Goalkeeper variants (#12a *d* = 0.56, #12b 0.51, #12c 0.51).
  - Workday use fell clearly only with the **full-day lock** (#12c *d* = 0.54). For #12b the effect was *d* = 0.35 with a CI crossing zero, and #12a showed none.
- **Action goals:**
  - Adding them to time goals made users **more likely to follow prompts** to leave (#4).
  - Setting an action goal **right before** entering Facebook (#16a) gave **large** reductions in total time (*d* = 1.62) and number of visits (*d* = 1.62), but **not in session length**.

**Blocking: effective in proportion to how hard it is to get around.**
- **Lock n' Type:** fewer app starts the harder the task. 30 digits *d* = 0.47 > 10 digits *d* = 0.27 > warning only *d* = 0.13.
  - It was the **only intervention that increased time on distraction**: users "compensated" for the hurdle by staying longer once inside.
  - It had **no effect on total phone time**.
- **Negotiable chatbot vs fixed timer:**
  - Users preferred the **negotiable** chatbot (#13a) to time-based blocking (#13b).
  - They activated it far more (*d* = 2.06) and started distractions less (*d* = 0.82 in the text; Table 3 lists 0.64 with a CI crossing zero).
  - **Caveat:** the chatbot also *suggested* sessions, which may skew the result.
- **PomodoLock (#8):** more blocking sessions than a self-monitoring control **in week 1 only**. By the end of two weeks the difference had disappeared, a **novelty effect**.

**Content modification**
- **Grayscale (#14):** reduced total phone use (*d* = 0.39), social media (*d* = 0.44) and browser use (*d* = 0.46), but **not video use**.
- **Newsfeed removal (#16b):** **shorter sessions** (*d* = 0.75), but no change in total time or number of visits. This is the mirror image of the goal-setting result in #16a.

**Reward and social**
- **Social features in NUGU (#2a):** more goals per day (*d* = 1.87), less device time (*d* = 0.83) and fewer distraction starts (*d* = 0.56).
- **None** of these effects appeared without social features (#2b).

**Mixed-feature interventions**
- **Browser redesign (#1):** reduced time on and starts of distractions, but **total activity also fell** (fewer URLs overall, *d* = 1.39; fewer tabs). So it may have reduced activity in general rather than distraction specifically.
- **HabitLab rotation (#9a):** **less distraction time but more attrition** (uninstalls).
  - Giving users more information or control (#9b) **greatly improved retention**: after 7 days, 44% remained in the control condition vs **79%** with information and **80%** with extra options.

---

## 9. Study quality and confidence (Table 6)

- **Recruitment was often self-selected:**
  - people wanting to reduce phone use, feeling distracted, or wanting to boost productivity
  - #1 pre-screened high or low scorers on the **Media Multitasking Index**
  - #12 selected by readiness stage in the **Transtheoretical Model**
- **No blinding** of participants or investigators in any study, though this is often impossible for this kind of intervention.
- **Sample sizes:** 12–217 (mean 52.18, SD 51.76). **Seven studies had fewer than 20 participants.** That is enough for usability testing (Caine, 2016) but small compared with behaviour-change studies in other fields.
- **Duration:** the most common active period was **7 days**, with a mean of 14.6 (SD 9.60). Only **6 interventions** reported a post-intervention period (#5a/b, #10a/b, #16a/b).
- **10 interventions could not be converted into effect sizes.** Seven lacked data (#3a/b, #5a/b, #7b, #9a/b). For #11a/b/c, the "prevented openings" measure had a baseline of zero.
- **Only one study shared open data**: Lyngs et al. (2020), on the Open Science Framework.
- **Populations:** students (most), office workers, crowdworkers, online users. Designs were mostly within-subjects.

---

## 10. Discussion: main takeaways

- **Positive outcomes were reported for every feature type**, but **mixed features make it hard to attribute effects**. This is especially true for awareness features, which are over-represented because they are easy to build (the usage data has to be collected anyway, and it makes "pretty visualizations"). They probably do no harm but muddy the evidence.

1. **Awareness and self-monitoring are insufficient on their own.** People avoid monitoring themselves on uncomfortable topics (Chang et al., 2017). Effects were often strongest at the **start**, suggesting **novelty effects**, and habits may come back. **Interventions that are easy to ignore don't work.**
2. **How hard it is to get around an intervention can tip the scales.** More insistent interventions, and ones that are harder to dismiss, work better. Because of **autonomy needs and reactance** (self-determination theory, Ryan & Deci, 2000), users should be able to influence strictness, and they prefer negotiable designs. But too little resistance means users ignore them. This balance calls for **adaptive sanctioning strictness** (Schwartz et al., 2021).
3. **Context detection.** Most studies used students, but **none was conducted in an actual learning context**. Future tools should detect context, for example by asking users what they are doing or inferring learning from activity in a learning platform. Classification also needs to go **beyond URL and app blacklists**, since learners may need social media for peer communication or video platforms for course content.
4. **Specific groups.** No studies covered **adolescents**, an especially at-risk group. Individual **traits** probably affect which features work (Mark et al., 2018), and these must be identified for adaptive interventions.
5. **Long-term effects.** The interventions that had follow-ups showed **no lasting behaviour change**.

### Limitations of the review
- The inclusion criteria will have missed promising work, e.g.:
  - group-based phone locking (Kim, Jung et al., 2017)
  - smartwatches (Dibia, 2016)
  - a physical doll that reminds users about overuse (Choi et al., 2016)
- **Qualitative studies and interviews were excluded**, even though they would add nuance about how interventions are received.
- (Also by design: clinical populations, including ADHD, were excluded.)

### Conclusion
Digital content will not become less distracting. Self-control interventions are one response, but **"there remain a lot of open issues before they can be called a solution."**

---

## Notes for accurate citing

- **Good to cite for:**
  - the five feature categories
  - "awareness alone is barely effective"
  - "sanctions must be hard enough to overcome, yet negotiable"
  - novelty effects and the lack of long-term evidence
  - the call for context-aware, adaptive strictness
  - the gap that no studies were done in learning contexts or with adolescents
- **Don't overstate it.** The authors themselves rate confidence as **low** (small n, short durations, no blinding, few follow-ups). It is a **narrative synthesis, not a meta-analysis**: no pooled effect size is reported.
- **It excluded ADHD and clinical populations and qualitative work.** This is the gap Hariadi et al. (2026) answer: they cite this review's call for more qualitative work and study neurodivergent students specifically. The two papers pair well in a literature review.
- **Inconsistencies in the source text** (check the original PDF before quoting exact numbers):
  - Vibration interventions: the text says #10a is personalized with *d* = 0.49 and #10b is static with *d* = 0.69. But Table 1 describes #10a as 5 minutes (static) and #10b as personalized, and Table 2 gives #10b *d* = 0.60.
  - "#12c: d = 54" in the text is presumably *d* = 0.54, which is what Table 4 shows.
  - #13a distraction starts: *d* = 0.82 in the text vs 0.64 in Table 3.
  - The text cites Mark et al. (2018, Freedom blocker) as "#10", but #10 in Table 1 is Okeke et al. (vibrations). Mark et al. does not appear in Table 1.
  - #7a browsing-time CI is printed as [1.11, 0.37] (bounds reversed). #16a reports an identical 1.62 [0.90, 2.33] for both time and visits.
