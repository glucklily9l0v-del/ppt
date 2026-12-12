# Google UX Research References — Quick Reference

## HEART framework (Google)

Source: Rodden, Hutchinson & Fu, "Measuring the User Experience on a Large Scale: User-Centered Metrics for Web Applications", CHI 2010 (Google).

Five dimensions of user experience. Pick only the ones relevant to the product or feature. You don't need all five.

| Dimension | Question | Example metrics |
|-----------|----------|-----------------|
| **H**appiness | How do users feel about it? | Satisfaction (CSAT), perceived ease of use, NPS, in-product survey score |
| **E**ngagement | How much and how deeply do they use it? | Sessions per user per week, actions per session, depth of feature use |
| **A**doption | Are new users (or existing users of a new feature) starting to use it? | % of users using feature X in their first 7 days, new accounts |
| **R**etention | Do they keep coming back? | 7- and 30-day retention, churn rate, repeat use |
| **T**ask success | Can they complete key tasks efficiently and accurately? | Completion rate, time on task, error rate |

### Goals → Signals → Metrics (GSM)

For each chosen HEART dimension:
1. **Goal:** What experience do we want? (Example: "Users can find a file quickly.")
2. **Signal:** What user behavior or attitude would show success or failure? (Example: search followed by an open within 30 s, or repeated searches.)
3. **Metric:** How do we quantify and track the signal? (Example: median time from search to open; % of searches that end in an open.)

Output format:

| HEART | Goal | Signals | Metrics |
|-------|------|---------|---------|
| Task success | [Goal] | [Behavior] | [Measurable metric + target] |

Use HEART to connect qualitative findings to metrics teams can track after launch.

## GV Design Sprint (Google Ventures)

Source: Knapp, Zeratsky & Kowitz, *Sprint* (2016). Also https://www.gv.com/sprint/.

| Day | Phase | Output |
|-----|-------|--------|
| Mon | Map & choose a target | Long-term goal, sprint questions, user-journey map, "How might we" notes, target moment |
| Tue | Sketch | Lightning demos, Four-step sketch (notes → ideas → Crazy 8s → solution sketch) |
| Wed | Decide | Heat-map vote, speed critique, Decider's supervote, storyboard |
| Thu | Prototype | Realistic "Goldilocks-quality" facade prototype |
| Fri | Test | 5 one-on-one interviews, pattern grid of findings |

### GV "Five-act interview" (Friday)

1. **Friendly welcome:** Put the participant at ease and explain that the test is of the product, not of them.
2. **Context questions:** Ask about their life, work, and current tools.
3. **Introduce the prototype:** Say it may not work fully, invite honest reactions, and ask them to think aloud.
4. **Tasks and nudges:** Give realistic tasks, watch, and ask "What are you looking for?" or "What do you expect?" Don't lead.
5. **Quick debrief:** Ask for overall impressions and what they would compare it to.

Five participants usually expose most major usability patterns. Synthesize with a **pattern grid**: participants as columns, prototype sections as rows, and a positive, negative, or neutral mark per cell. Then look for patterns seen with 3 or more of the 5 participants.

## Google Design / Material research practice

- **Jobs, not features:** Frame questions around user goals and contexts. Ask "Tell me about the last time…" rather than "Would you use…".
- **Mixed methods:** Pair qualitative findings with HEART metrics and logs-based analysis at scale.
- **Inclusive research:** Recruit across abilities, ages, languages, connectivity, and device classes (low-end Android, foldables, large screens). This is the "Next Billion Users" lens: low bandwidth, shared devices, data cost, and literacy.
- **Large-scale surveys (HaTS-style):** Use short in-product satisfaction surveys: one satisfaction question, one open-ended "why", and optional attribute ratings. Sample randomly and track the trend over time.
