---
type: model
date: 2026-12-03
course: R4.4:1, R4.4:Tasks1, R4.4:Tasks2, R4.4:Tasks3, R4.4:Tasks4
problem_card: 2026-11-18-problem-cards-r4.md, B-1 (funding 2027)
status: v1.1 (checked against FPF Library FIN.16:4, C.11.DUA:4, 6, C.28:4.1, 4.8, 4.9, C.28.CM:4.1-4.6, A.2.8:4.4; snapshots 20261126T210836Z, 20261205T065712Z)
---

# Clarifying an uncertain situation: the 2027 funding request

> Assignment source: MimEcoSys/docs, `professional/counterfactuality/04-design-and-planning-of-empirical-experiments/02-clarifying-an-uncertain-situation.md`; lesson R4.4:1 "Solve the problem or reduce uncertainty?". Continues problem card B-1 (signal: budget cycle; decides: DG lead; approve: CFO and D&A lead).

**Principle (R4.4:1):** when the situation is poorly understood, start with exploratory questions that add a new point of view, new objects and a new language, and widen the list of ideas - before testing the first hypotheses that came to mind. Counterfactual questions help.

**FPF guards:**
- Recover the decision the inquiry serves, who makes it and by when; include smaller, later and conditional actions, not only the first two ideas (FIN.16:4.2).
- State an information need as a threshold that can change the decision ("is the amount above or below X"), not as "find out everything" (FIN.16:4.6).
- Think the adverse branch through before acting; "proceed and clarify later" without it is incomplete (FIN.16:4.5).
- An own estimate is a forecast with a source, not a fact (FIN.16:4.7).
- Urgency pushes towards the cheap action even when a decisive check is available (C.11.DUA:6).
- A suspicion about another party's motive is a hypothesis with rivals and a distinguishing observation, not a fact (C.28).
- A vendor roadmap is a statement of intent, not a commitment; it becomes one only through contract terms (A.2.8:4.4).

## 1. Sense of the problem

A funding request has to be submitted. Its main part - the vendor's costs - is not known in detail: the vendor does not provide a breakdown. The manager asks to submit as soon as possible. Submitting fast means an unverified amount; waiting means missing the timing.

**Additional facts (user, 03.12):**
- A **limit has already been approved** before the concrete budget request - a two-stage approval exists.
- The vendor's information is needed to see whether the request **fits the approved limit**; if not, everything has to be revised.
- **Suspicion:** the vendor delays the breakdown because not all functionality included in the budget is ready on its roadmap; it is buying time to finish the product.

## 2. First impulses

- **Idea 1:** take own cost estimates and put them into the request.
- **Alternative:** explain the situation to the manager and agree to postpone the submission.

FPF check: this is a false choice between two options. Smaller, reversible and conditional steps belong in the comparison too (FIN.16:4.2, C.11.DUA:4.2).

## 3. What the additional facts change

1. **The decision now is a threshold question:** does the concrete request fit the approved limit (FIN.16:4.6).
   - the whole plausible range of the own estimate is **below** the limit → the vendor's breakdown is not needed for this decision; it can be refined for the contract;
   - the range **crosses** the limit → the vendor's answer is decisive, waiting is justified;
   - the estimate is clearly **above** the limit → revision is needed anyway; start it now, without waiting for the vendor.
2. **"Revise everything" is the adverse branch** and must be thought through beforehand: cut scope, move modules to 2028, ask for a new limit - with the time each path takes and whether it fits the budget cycle (FIN.16:4.5).
3. **The roadmap suspicion moves the problem from unknown price to unknown availability.** If true, the main risk is not missing the limit but paying in the 2027 budget for functions that may not exist in 2027.

## 4. The vendor hypothesis and its rivals

| Explanation of the missing breakdown | What we would observe if it is true |
|---|---|
| **Functionality not ready on the roadmap** | prices for existing modules come fast, prices for roadmap modules are delayed; release dates are vague, nothing in writing |
| **Prices for new modules not approved yet**, even if the modules exist | the module is in demos or with pilot customers but has no price list |
| **The vendor lacks our parameters** | after we send licensing metrics (users, sources, data volume) the price comes quickly |
| **A formal request for quotation via procurement is needed** | an official request is answered within the usual time |
| **Negotiation tactic** | the breakdown comes close to our deadline, when pressure on us is highest |

**Cheapest distinguishing step:** request prices for existing modules and for new (roadmap) modules separately. If the first arrive and the second do not, the roadmap hypothesis gets much stronger.

## 5. Research questions

**A. The decision: who decides what and by when**

| Question | What it adds |
|---|---|
| What exactly is decided by the request (amount, limit, budget line), and by whom (CFO, D&A lead)? | New object: budget process rules |
| Which formats does the process allow: range, contingency reserve, two-stage approval? | Options beyond the first two ideas (two-stage approval already exists - the limit) |
| What is the real deadline of the cycle, and what happens if the request comes 2 or 4 weeks later? | New language: "as soon as possible" vs a deadline; information after the deadline does not help this decision (FIN.16:4.2) |
| What is worse for the manager: submitting later, or submitting an inaccurate amount and correcting it? | Ask, do not infer motives; shows which risk the manager is ready to carry |

**B. The limit**

| Question | What it adds |
|---|---|
| What is the range of my estimate per cost item, and where is the limit relative to it? | The threshold test from section 3 |
| Which part of the amount is known now (renewal of current licences, people), and which depends on the vendor? | Part of the amount may not be uncertain at all |
| What formally counts as "outside the limit": any excess, or is there a tolerance? Who decides on an excess? | The real threshold and its owner |

**C. The vendor and availability**

| Question | What it adds |
|---|---|
| Which functions in the budget already exist at the vendor, and which are only on the roadmap? | New object: split by readiness, not by price |
| Does the vendor have written release dates for those functions? | A roadmap slide is intent, not commitment (A.2.8:4.4) |
| Can payment for new modules be tied to their actual availability in the contract? | A contract term that turns intent into commitment |
| Are there customers of the vendor where these functions already run? | An independent source on dates and quality |
| What do our cost drivers look like for the vendor (users, sources, connectors, modules, volume), and did we send them? | The "missing parameters" rival hypothesis |
| Do procurement or finance have their own channel to the vendor or a benchmark? | New participants |

**D. The request itself**

| Question | What it adds |
|---|---|
| Can the request be split: known part now, uncertain part conditional or later? | An option where most of the amount is reliable today |
| What must the request show besides the amount: value, for whom, what happens without funding? | Link to card B-1, where "value not shown" remained a rival formulation |

**E. Counterfactual questions**

- **If function X were not released in 2027**, what value would the rest of the budget deliver? If the main value rests on roadmap functions, the budget depends on someone else's development plan - this must be shown to the CFO, not hidden in the amount.
- **If the vendor gave a price tomorrow but no release dates**, would the situation be clearer? If not, the unknown is availability, not price, and the vendor should be asked about something else.
- **If the vendor gave exact figures tomorrow**, would the CFO's decision change? If not, waiting is pointless for this decision.
- **If we had an alternative** to these functions (another vendor, own development, moving them to 2028), how would that change the negotiating position?

## 6. Widened list of ideas

1. **Check the estimate against the limit:** compute the range per item; if all is below the limit, submit with the estimate's source stated and a condition to confirm with the vendor's price.
2. **Split request to the vendor:** existing modules separately from new ones - a distinguishing check and a fast way to the reliable part of the amount.
3. **Split the budget request by readiness:** existing functions - firm amount; roadmap functions - conditional part or reserve released only after confirmed availability.
4. **Contract terms:** payment for new modules after availability; written release dates.
5. **The adverse branch prepared:** what is cut, what is moved, whom to inform and when.
6. **Conversation with the manager** not about postponing, but about two facts: where the estimate is relative to the limit, and which part of the budget depends on the vendor's roadmap. A conversation about timing becomes a conversation about risk - a decision at the manager's level.

Plus the original two (own estimate as a single figure; postponing) - now as two of eight options, not the only ones.

**Cheapest and most decisive first steps:** the range-vs-limit check (own work, no vendor needed) and the split price request to the vendor.

## 7. Alternative hypotheses and a distinguishing prediction (R4.4:Tasks2)

**User's first version:**
- Explanation 1: vendor functionality not ready → vendor delays the estimate → I cannot submit.
- Explanation 2: we bundled several projects into one request → one project (P) has no estimate → I cannot submit the whole request.
- Predictions were written as actions (meeting with a demo; ask the manager about the priority of the bundled request).

**FPF check:** the two explanations are not rivals - they sit on different links and can both be true. Explanation 1 answers "why is there no estimate"; explanation 2 answers "why does a missing estimate for one project block everything". Bundling is a joint condition, like the rule "urgent preempts everything" in the case-queue graphs (C.28.CM:4.1, 4.3).

```
Vendor functionality not ready → vendor delays estimate → no estimate for project P ─┐
Projects bundled into one request ────────────────────────────────────────────────────┴→ cannot submit
```

**Predictions rewritten as observations:**
- *Explanation 1:* at the meeting the vendor shows existing modules working and can price them at once; roadmap functions appear only as slides, without a release date the vendor will put in writing. If all budgeted functions are shown working and there is still no estimate - explanation 1 is refuted.
- *Explanation 2:* asked whether projects with estimates can be submitted now and P separately later, the manager and the budget process allow it, the projects with estimates fit the approved limit, and the block disappears without any vendor information.

**Distinguishing prediction (same intervention in both models, C.28.CM:4.5):** split the request while the vendor's behaviour stays the same.
- If bundling is the block → after splitting, the projects with estimates are submitted now; waiting concerns only P.
- If the vendor is the block → splitting does not help (the limit is shared, so without P's amount it is unknown whether room remains for the others; or the process requires one request); nothing can be submitted until there is an estimate or at least a range for P.
- Settled by one conversation with the manager plus one calculation: projects with estimates + the upper bound of the own estimate for P vs the limit.

## 8. Alternative results of the check (R4.4:Tasks3)

**Hypothesis:** functionality included in the budget is not ready → the vendor delays the estimate for project P → I cannot submit the request. Three links: L1 not ready; L2 the delay is because of that; L3 without P's estimate the request cannot be submitted.

**Check:** meeting with a demo of every budgeted function + a split price request (existing vs new modules). **Conditions** without which results cannot be read: our parameters sent; the request in the form the vendor or procurement requires.

Results mapped to C.28:4.9 verdicts:

**Refuted (unsupported):**

| Observation | Condition | Link refuted |
|---|---|---|
| All budgeted functions shown working, still no estimate | parameters sent, request correct | L2 |
| Existing-module prices delayed as much as new ones | both requests sent at once in the same form | L2 |
| After the meeting the vendor quickly sends prices for new functions too, with a written release date | the vendor's usual turnaround | L1, L2 |
| The request can be submitted without P's estimate (range accepted, or split allowed) | manager's answer / budget process rules | L3 - the hypothesis may be right about the vendor and still wrong about the request |

**Partly supported (bounded):**

| Observation | Limitation |
|---|---|
| Core (catalog, DQ) works and is priced fast; only some functions (e.g., MCP, AI features) are not ready and unpriced | holds for **part of project P**; the rest can be submitted |
| Functions work in the vendor's demo environment but are not released for our deployment or version | "not ready" means **not ready for our environment**; the date depends on a release, not on development |
| The vendor gives an estimate "subject to the function's release" | readiness affects the estimate's **bindingness**, not its existence; that part goes in as a reserve |
| Readiness is one cause, but prices for new modules are also not approved | the hypothesis explains **part of the delay**; two events to wait for |
| The delay is due to readiness, but the upper bound of the estimate for P plus the other projects fits the limit | L1, L2 true, L3 not: the estimate is not needed for the **limit check**, only for the contract |

**Uninformative (no change):** "we are working on it"; a roadmap presentation (intent, not commitment - A.2.8); a verbal "all ready by Q2" without a written date or contract term; other customers praising existing modules; speed and tone of correspondence; the manager's pressure on timing; any answer arriving after the budget deadline (C.11.DUA:4.2).

## 9. Updating the degree of confidence (R4.4:Tasks4)

**Method (R4.4:4):** posterior odds = prior odds × likelihood ratio; the likelihood ratio = P(observation | H) / P(observation | not H). Numbers below are **expert guesses** to be replaced by the user's own; the value is in the structure - which observation moves the estimate most and where the action changes (FIN.16:4.6).

**Prior, spread over the rivals:**

| Explanation | Prior |
|---|---|
| H: functionality not ready | 0.40 |
| Prices for new modules not approved | 0.20 |
| Negotiation tactic | 0.15 |
| Vendor lacks our parameters | 0.15 |
| Formal request via procurement needed | 0.10 |

Prior odds of H = 2 : 3.

**O1 - existing modules priced fast, new ones not:**

| Explanation | P(O1 \| explanation) | Weight before | Weight after |
|---|---|---|---|
| H | 0.8 | 0.40 | 0.32 |
| Prices not approved | 0.8 | 0.20 | 0.16 |
| Tactic | 0.3 | 0.15 | 0.045 |
| Lacks parameters | 0.1 | 0.15 | 0.015 |
| Formal request | 0.1 | 0.10 | 0.01 |

Odds after O1 ≈ 0.32 : 0.23 ≈ **1.4 : 1** (likelihood ratio ≈ 2). Removes "parameters" and "procurement"; hardly separates H from "prices not approved".

**O2 - roadmap functions shown only on slides, no working demo** (taken second because it targets the remaining rival):

| Explanation | P(O2 \| explanation) | Weight after O1 | Weight after O2 |
|---|---|---|---|
| H | 0.9 | 0.32 | 0.288 |
| Prices not approved | 0.1 | 0.16 | 0.016 |
| Tactic | 0.2 | 0.045 | 0.009 |
| Lacks parameters | 0.1 | 0.015 | 0.0015 |
| Formal request | 0.1 | 0.01 | 0.001 |

Odds after O1 and O2 ≈ 0.288 : 0.0275 ≈ **10 : 1** (~90 %).

- **O2′ - all functions shown working:** P(O2′ | H) ≈ 0.05 → odds fall about 15 times, to **1 : 10 or lower**; turn to the rivals.
- **O3 - "we are working on it":** ≈ 0.9 under every explanation → likelihood ratio ≈ 1, no change (the uninformative observation from section 8, in numbers).

**Lesson's three questions:** how likely is the delay if H is true - high; if H is false - also high (four other explanations), so the delay itself says little; how surprised if H is false - not very, so 2 : 3 is a fair prior, not the 4 : 1 it felt like.

**Action thresholds (confidence matters only where it changes the action):**

| Odds of H after the meeting | Action |
|---|---|
| ≥ 3 : 1 | Split the budget request by readiness: roadmap functions as a conditional part or reserve; contract term "payment after availability" |
| between 1 : 3 and 3 : 1 | Decision not moved: one more distinguishing observation (written release date, a reference customer) |
| ≤ 1 : 3 | Work on the rivals: send parameters, formal request via procurement |

**FPF notes:** two reports of one observation are one piece of evidence - O1 and O2 are updated sequentially with the rivals' weights recomputed, not by multiplying fixed ratios (C.28:4.8). This reasoning is on the observational rung: O2 supports link L1 (not ready), O1 supports link L2 (the delay is because of it) - both are needed (C.28:4.1). An observation compatible with every explanation gives no support (C.28.CM:4.6).

**Meeting checklist:** `2026-12-05-vendor-meeting-checklist.md`.

## Changes

- v1.1 (2026-12-05): sections 7-9 - R4.4:Tasks2 (explanations on different links; predictions as observations; distinguishing prediction by splitting the request), R4.4:Tasks3 (results by C.28:4.9 verdicts, with conditions and limitations), R4.4:Tasks4 (sequential odds update over five explanations, action thresholds); link to the vendor meeting checklist.
- v1.0 (2026-12-03): sense of the problem, first impulses, research questions after the FPF check; additional facts (approved limit, roadmap suspicion) turned the decision into a threshold question, added the adverse branch, the vendor hypothesis with four rivals and a distinguishing step, and the readiness split.

---

Sources: R4.4:1, R4.4:Tasks1 (MimEcoSys/docs); FPF Library Corporate Finance DPF `FIN.16:4` (https://fpf.tools/FIN.16:4), `C.11.DUA:4` (https://fpf.tools/C.11.DUA:4), `C.28:4` (https://fpf.tools/C.28:4), `A.2.8:4` (https://fpf.tools/A.2.8:4), snapshot 20261126T210836Z-2911a9cddef818df.
