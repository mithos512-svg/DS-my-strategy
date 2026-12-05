---
type: model
date: 2026-12-05
course: R4.4:5, R4.4:6, R4.4:Tasks5
problem_card: 2026-11-18-problem-cards-r4.md, B-2
graphs: 2026-11-29-causal-graphs-case-queue-r4.md (v1.0)
interventions: 2026-11-22-interventions-case-queue-r4.md (v1.4) - interventions 1b and 4
status: v1.0 (checked against FPF Library C.28:4.3, 4.8, 4.16, OPS.16:4.3-4.4, C.11.DUA:4.2; snapshot 20261205T065712Z)
---

# Experiment plans for the case queue

> Assignment source: MimEcoSys/docs, `professional/counterfactuality/04-design-and-planning-of-empirical-experiments/11-planning-and-designing-experiments.md`; lessons R4.4:5 "Preparing and running an experiment", R4.4:6 "Typical mistakes in experiments". Continues the causal graphs of R4.3:Tasks3.

**Why experiments:** for H1b, H2 and H4 history has no comparable periods (no WIP limit ever, team unchanged, no first line at the engagement department) - only an intervention can give rung-2 evidence (`2026-11-25-hypotheses-case-queue-r4.md`, threat screen).

**FPF guards:**
- The lesson's error list is mapped onto the FPF threat screen: comparability of groups, overlap, interference, selection, measurement (C.28:4.3). Units of observation: pair-week and function, not case and question.
- Evidence is worth planning only if it can change a decision; each plan states what happens under the hypothesis and under its rival (C.28:4.8). Two reports of one observation are one observation (C.28:4.8).
- A trial has a launch condition, early stop, observation burden and a dry run (OPS.16:4.3-4.4).
- "We changed it once, so it works" is not accepted: comparison in the same weeks, not only before/after (C.28:4.16).
- The answer's timing is matched to the decision it serves (C.11.DUA:4.2).

## Experiment 1. WIP limit per pair (graph 1: H1b vs H2)

**Question:** does output rise if a pair holds at most 4 cases in progress instead of ≈ 21? Under H1b (switching losses) output rises; under H2 (capacity, invisible work) output does not change and a queue of accepted-but-not-started cases grows.

| Element | Decision |
|---|---|
| What we change | The DQ pair holds at most 4 cases in progress; a new case starts only after one is done or explicitly parked |
| Comparison | Stepped launch: first 6 weeks the limit only for the DQ pair, the catalog pair works as before; then the limit for the catalog pair too. Each pair is compared with its own baseline and with the other pair in the same weeks |
| Primary measure (fixed before start) | Cases "done" per pair per 6 weeks; "closed as not relevant" not counted |
| Secondary | Time in progress per case; number of parked cases; urgent assignments and absences per week |
| Duration and stop rule | 12 weeks for the whole stepped scheme, no stopping at the first good result; early stop if a project A/B date is at risk |
| Preparation | Tracker fields "in progress since" and status "parked"; a dry-run week to check that dates are actually recorded |

| Error (R4.4:6) | How it would show here | Protection |
|---|---|---|
| **8. Insufficient sensitivity** | Baseline 2-3 closures per month for the whole team, ≈ 1 per pair; in 6 weeks a doubling may not be told from noise | Extend to 12 weeks; decide in advance that at least a doubling matters; add time in progress, which reacts faster than the count of closures |
| **1. Groups differ before the intervention** | The pairs have different case mixes; the catalog pair may hold more large development cases (confounder C2, graph 1) | Compare each pair mainly with its own past; record the share of large cases in progress per pair |
| **4. Conditions changed** | December holidays, end of the budget cycle, a wave of urgent onboarding requests | Do not start in the last two weeks of December; record urgents by subject and absences weekly; the other pair is the same-weeks comparison |
| **5. Measuring the wrong thing** | The limit is kept formally: cases are "parked" but worked on; or triage closes obsolete cases and "closed" grows without more output | Separate status "parked" and its count; primary measure is "done" only |
| **3. Several changes at once** | If triage with "not now" and the onboarding kit start in the same weeks, a rise in output cannot be attributed | Triage acts on a different measure (time to decision) and may run in parallel; the kit and the agreement with the engagement department start only after this window |

## Experiment 2. First line at the engagement department (graph 3: H4 vs "real technical need")

**Question:** if the engagement department answers basic questions of new functions using our kit, do engineer hours on explanation fall? Under H4 they fall strongly (most questions are basic); under the rival explanation (functions want to build things themselves and need technical help) little changes.

| Element | Decision |
|---|---|
| What we change | For 2-3 months the engagement department answers basic questions using the kit; technical questions come to the team through triage |
| Comparison | New functions are assigned by order of arrival: odd ones through the first line, even ones the old way. The order decides, not people's choice |
| Primary measure | Engineer hours on explanation per new function |
| Secondary | Share of basic questions among those that still reach the team; complaints about wrong first-line answers; after 3 months - DQ issues resolved by the steward alone |
| Launch condition | Agreement of the engagement department and the DG lead - the intervention needs others; without the agreement there is no experiment |
| Preparation | Dry run of the kit on one function (is it clear to non-technical staff?); 4 weeks of recording forwarded questions as the baseline |

| Error (R4.4:6) | How it would show here | Protection |
|---|---|---|
| **1. Groups differ before the intervention** | Functions mature in data ask fewer questions anyway (confounder Mt, graph 3); if the engagement department chooses whom to lead the new way, it picks the "easy" ones | Assignment by order of arrival, not by choice; record data maturity at intake; compare like with like |
| **6. Observer bias** | The questions are classified as basic or technical by me, and I want H4 to hold | Classification rule fixed in advance: "the answer is in the kit or not"; a sample is classified blind by a second person who does not know the group |
| **5. Measuring the wrong thing** | Fewer forwarded questions because functions stopped asking and went around the team (own extracts, shadow tables), not because the first line works | Count questions closed by the first line; look for workaround signs in the catalog; after 3 months check whether stewards resolve issues alone |
| **7. Repeated measurements counted as new cases** | Twenty questions from one function are not twenty independent observations | The unit is the function, not the question; conclusions by number of functions, with their small number stated |
| **8. Insufficient sensitivity** | In 2-3 months maybe 4-6 functions join | Treat it as a pilot; decide in advance that at least halving hours per function matters; with fewer than 4 functions the conclusion is qualitative only |

## Common to both

- Primary measure, analysis method and stop rule are written down **before the start** (error 9). Anything else found in the data is a new signal for a separate check, not a result.
- A **deviation log**: when the limit was broken, which function was led outside the rule. Without it, it is impossible to tell later what was actually tested.
- **Order:** experiment 1 first, then 2. The kit and the first line change urgent assignments and therefore output; run at the same time as the limit, they would make its result unreadable.
- **Observation effect** (error 2): talking about the limit and about forwarding may change things before the start. Recorded as a result, but checked for persistence after the experiment ends.
- **Timing:** experiment 1 takes 12 weeks - useful for decisions on the team's work in Q1 2027, not for the funding request.

## Changes

- v1.0 (2026-12-05): two experiment plans after the FPF check - stepped launch with same-weeks comparison (C.28:4.16); units pair-week and function (C.28:4.3); launch conditions, early stop and dry run (OPS.16); rival outcomes stated in advance (C.28:4.8); timing matched to the decision (C.11.DUA:4.2).

---

Sources: R4.4:5, R4.4:6, R4.4:Tasks5 (MimEcoSys/docs); FPF Library `C.28:4` (https://fpf.tools/C.28:4), Operations Management DPF `OPS.16:4` (https://fpf.tools/OPS.16:4), `C.11.DUA:4` (https://fpf.tools/C.11.DUA:4), snapshot 20261205T065712Z-71cacfe2095e0c23.
