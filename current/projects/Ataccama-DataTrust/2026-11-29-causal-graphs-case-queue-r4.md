---
type: model
date: 2026-11-29
course: R4.3:4, R4.3:5, R4.3:Tasks3
problem_card: 2026-11-18-problem-cards-r4.md, B-2
hypotheses: 2026-11-25-hypotheses-case-queue-r4.md (v1.1)
cause_effect: 2026-11-26-cause-effect-pairs-case-queue-r4.md (v1.2)
status: v1.0 (checked against FPF Library C.28.CM:4.2-4.7; snapshot 20261126T210836Z)
---

# Causal graphs for the case queue

> Assignment source: MimEcoSys/docs, `professional/counterfactuality/03-understanding-causality-and-counterfactual-thinking/10-building-a-causal-graph-practice.md`; lessons R4.3:4 "Core elements of causal graphs", R4.3:5 "How to work with causal graphs" (commit faed795, 2026-11-04). Continues `2026-11-25-hypotheses-case-queue-r4.md` and `2026-11-26-cause-effect-pairs-case-queue-r4.md`.

**Elements (R4.3:4-5):** nodes are events (states or changes of a part of the world); arrows go from cause to effect; no cycles - feedback is unfolded in time. **Mediator (M)** - the mechanism between cause and effect. **Confounder (C)** - a common cause of cause and effect. **Collider (K)** - a common effect of two events; selecting cases by a collider creates a link that does not exist.

**FPF guards (C.28.CM:4):**
- A node is a variable with values and an observation time, not a slogan (4.2).
- The role of a node is **relative to a path and a question**, not a permanent label (4.4): the same event can be a mediator on one path and a collider on another (escalation in graph 2).
- Feedback is unfolded in time (t → t+1), not erased (4.4).
- Keep three operations apart (4.5): **conditioning** - comparing cases with the same observed value; **intervention** - replacing a mechanism by our action; **omitting** a variable from a report - its influence stays. The lesson's "fix the variable" means conditioning when checking data and intervention when reasoning counterfactually.
- Fixing a mediator by intervention is not forbidden; it answers a **different question** - a direct effect, not the total effect (4.7).
- A graph earns support only through **testable implications** that could fail; absence of contradiction is not support (4.6). Each graph below lists them.
- The decomposition of objectives (`dgdq-roi-tree`) is not a causal graph; causal claims live here and in the hypotheses.

Legend in diagrams: C - confounder, M - mediator, K - collider, *condition* - a rule acting jointly with a cause.

## Graph 1. Triage and work in progress (H1a, H1b)

```mermaid
flowchart LR
  C3["C: PM holds 4 roles"]
  A["Cause H1a: no regular triage"]
  M4["M: untriaged cases pile up (≈40)"]
  B1["Effect H1a: requester waits > 1 month for a decision"]
  M1["M: every request treated as accepted by default"]
  W["M / cause H1b: ≈21 cases in progress per pair"]
  M2["M: switching and restarts"]
  B2["Effect H1b: 2-3 cases done per month"]
  C2["C: many large development cases in the mix"]
  C3 --> A
  C3 --> B1
  A --> M4 --> B1
  A --> M1 --> W --> M2 --> B2
  C2 --> W
  C2 --> B2
  subgraph SEL["Selection trap - single case level"]
    S["Case is small"] --> K["K: case appears in closed-case statistics"]
    D["Case got an early decision"] --> K
  end
```

**Arrows in words:**

| From (cause) | To (effect) | Pattern |
|---|---|---|
| PM holds 4 roles | No regular triage | fork from confounder C3 |
| PM holds 4 roles | Requester waits > 1 month for a decision | fork from confounder C3 |
| No regular triage | Untriaged cases pile up (≈40) | chain H1a |
| Untriaged cases pile up | Requester waits > 1 month for a decision | chain H1a |
| No regular triage | Every request treated as accepted by default | chain to H1b |
| Every request treated as accepted | ≈21 cases in progress per pair | chain to H1b |
| ≈21 cases in progress per pair | Switching and restarts | chain H1b |
| Switching and restarts | 2-3 cases done per month | chain H1b |
| Many large development cases | ≈21 cases in progress per pair | fork from confounder C2 |
| Many large development cases | 2-3 cases done per month | fork from confounder C2 |
| Case is small | Case appears in closed-case statistics | into collider K |
| Case got an early decision | Case appears in closed-case statistics | into collider K |

| Node | Role on which path | Why it is there |
|---|---|---|
| Untriaged cases pile up | M on A → B1 | the mechanism of waiting for a decision |
| Requests treated as accepted by default | M on A → B2 | why the absence of triage inflates work in progress |
| ≈21 cases in progress per pair | M on A → B2; cause in H1b | parallel work is both a link and a hypothesis of its own |
| Switching and restarts | M on W → B2 | the mechanism of low output (not measured) |
| PM holds 4 roles | C for A and B1 | an overloaded PM explains both the missing slot and slow ad hoc decisions - a slot without freed PM time may not help (the open "1.5 h/week" question) |
| Many large development cases | C for W and B2 | large cases stay in progress long and each takes much time - high WIP and low output without WIP causing it |
| Case appears in closed-case statistics | K of "small" and "early decision" | among closed cases, small cases and early decisions look negatively linked; flow time from closed cases only is too short |

**Testable implications:**
- *Fork C2 (conditioning):* within months with a similar share of large development cases, higher WIP should still go with lower output. If the link disappears, the mix explains it, not WIP.
- *Chain W → M2 → B2 (intervention):* with WIP held at ≤ 4 per pair and the same arrivals, output should rise (intervention 1b). If it does not, H2 (capacity) takes over.
- *Fork C3:* if the triage slot is held but the PM's other roles are not reduced, decision time should still fall; if it does not, PM overload is the cause, not the missing slot.
- *Collider K:* never estimate time to decision or flow time from closed cases only; include open cases with their age.

## Graph 2. Urgent assignments and the feedback loop (H3), unfolded in time

```mermaid
flowchart LR
  W0["Cause: requester waited > 1 month (t)"]
  Sr["Requester is a senior manager"]
  E["Escalation to management (t+1): M on the loop, K for waiting and seniority"]
  U["M: urgent assignment to a pair (t+1)"]
  Rule["Condition: rule 'urgent preempts everything'"]
  P["M: pair drops other cases (t+1)"]
  B["Effect H3: fewer cases done (t+1)"]
  W2["Even longer waiting (t+2)"]
  Q["C: budget cycle, quarter end"]
  R["C: a new function joins"]
  Ar["M: more arrivals (t+1)"]
  Ab["Engineer on leave or ill"]
  Z["K: week with zero closures"]
  W0 --> E
  Sr --> E
  E --> U --> P --> B --> W2
  Rule --> P
  Q --> U
  Q --> B
  R --> U
  R --> Ar --> W2
  P --> Z
  Ab --> Z
```

**Arrows in words:**

| From (cause) | To (effect) | Pattern |
|---|---|---|
| Requester waited > 1 month (t) | Escalation to management (t+1) | loop; into collider E |
| Requester is a senior manager | Escalation to management (t+1) | into collider E |
| Escalation to management (t+1) | Urgent assignment to a pair (t+1) | loop |
| Urgent assignment to a pair | Pair drops other cases (t+1) | loop |
| Rule "urgent preempts everything" | Pair drops other cases | joint condition with the urgent assignment |
| Pair drops other cases | Fewer cases done (t+1) | loop |
| Fewer cases done (t+1) | Even longer waiting (t+2) | loop closes in the next period |
| Budget cycle, quarter end | Urgent assignment to a pair | fork from confounder Q |
| Budget cycle, quarter end | Fewer cases done | fork from confounder Q |
| A new function joins | Urgent assignment to a pair | fork from confounder R |
| A new function joins | More arrivals (t+1) | fork from confounder R |
| More arrivals (t+1) | Even longer waiting (t+2) | chain from R |
| Pair drops other cases | Week with zero closures | into collider Z |
| Engineer on leave or ill | Week with zero closures | into collider Z |

| Node | Role on which path | Why it is there |
|---|---|---|
| Escalation (t+1) | M on the loop W0 → U; **K** of long waiting and requester seniority | the same event has two roles; studying only escalated cases (the ones everybody remembers) creates a false link between seniority and waiting |
| Urgent assignment, pair drops cases | M on the loop | the mechanism of the dip in output |
| Rule "urgent preempts everything" | condition acting jointly with U | makes U → P sufficient; another rule (reserve, triage) changes it |
| Budget cycle, quarter end | C for U and B | urgents and low output can come together without urgents causing it |
| A new function joins | C for U and arrivals | the rollout feeds both urgents and the queue |
| Week with zero closures | K of "pair dropped cases" and "engineer absent" | analysing only bad weeks makes urgents and absences look negatively linked |

**Testable implications:**
- *Fork Q (conditioning):* outside budget-cycle peaks, weeks with an urgent assignment should still have fewer closures than weeks without one. If not, the cycle explains the link.
- *Temporal order:* an escalation should precede the urgent assignment by days. If urgents come without escalations, the loop is weaker than assumed and the rollout (R) drives urgents.
- *Collider E:* do not draw conclusions about who waits longer from escalated cases only.
- *Collider Z:* do not look for causes of low output in zero-closure weeks only.
- *Intervention on the rule:* with urgents routed through triage (intervention 1) or a reserve, the loop loses its link U → P; output dips after urgents should shrink.

## Graph 3. Onboarding of functions and the division of labour (H2, H4)

```mermaid
flowchart LR
  Rp["C: pace of the DG/DQ rollout"]
  F["Cause: a new function becomes interested in DG/DQ"]
  Nb["Condition H4: duty boundary of the engagement department not agreed"]
  Dp["M: engagement department forwards questions to the team"]
  T["M: team explains to each function individually"]
  H["M: engineer hours on explanation"]
  B["Effect H2/H4: fewer cases done"]
  Urg["Urgent onboarding assignments (graph 2)"]
  St["M: the function's steward is trained"]
  Sv["Steward resolves DQ problems alone (t+1)"]
  Fq["Fewer repeated questions and misrouted DQ cases (t+1)"]
  Mt["C: data maturity of the function"]
  Ed["Engagement department's effort"]
  K["K: function counted as 'engaged' in the department's report"]
  Rp --> F
  Rp --> Urg
  F --> Dp
  Nb --> Dp
  Dp --> T --> H --> B
  T --> St --> Sv --> Fq
  Mt --> St
  Mt --> Sv
  Mt --> Fq
  T --> K
  Ed --> K
```

**Arrows in words:**

| From (cause) | To (effect) | Pattern |
|---|---|---|
| Pace of the DG/DQ rollout | A new function becomes interested in DG/DQ | fork from confounder Rp |
| Pace of the DG/DQ rollout | Urgent onboarding assignments (graph 2) | fork from confounder Rp |
| A new function becomes interested | Engagement department forwards questions to the team | chain H2/H4 |
| Duty boundary of the engagement department not agreed | Engagement department forwards questions to the team | joint condition (H4) |
| Engagement department forwards questions | Team explains to each function individually | chain H2/H4 |
| Team explains individually | Engineer hours on explanation | chain H2/H4 |
| Engineer hours on explanation | Fewer cases done | chain H2/H4 |
| Team explains individually | The function's steward is trained | balancing branch |
| Steward is trained | Steward resolves DQ problems alone (t+1) | balancing branch |
| Steward resolves DQ problems alone | Fewer repeated questions and misrouted DQ cases (t+1) | balancing branch |
| Data maturity of the function | Steward is trained | fork from confounder Mt |
| Data maturity of the function | Steward resolves DQ problems alone | fork from confounder Mt |
| Data maturity of the function | Fewer repeated questions and misrouted DQ cases | fork from confounder Mt |
| Team explains individually | Function counted as "engaged" in the department's report | into collider K |
| Engagement department's effort | Function counted as "engaged" in the department's report | into collider K |

| Node | Role on which path | Why it is there |
|---|---|---|
| Forwarding, individual explanation, explanation hours | M on F → B | the mechanism of H2/H4: interest of a function becomes lost case time |
| Duty boundary not agreed | condition acting jointly with F | without it forwarding is not automatic (A.2.8: a missing rule, not a fault) |
| Steward trained, steward resolves alone | M on T → Fq | the balancing loop: explanation now, less demand later |
| Pace of the rollout | C for F and urgent onboarding | connects graph 3 with graph 2 |
| Data maturity of the function | C for St, Sv and Fq | mature functions train faster, resolve alone and ask less - the association "trained steward → fewer questions" can come from maturity |
| Function counted as "engaged" | K of the department's effort and the team's explanation | among "engaged" functions the two efforts look substitutes; the report credits the department for the team's work |

**Testable implications:**
- *Fork Mt (conditioning):* among functions of similar data maturity, those with a trained steward should still ask fewer repeated questions. If the link disappears, maturity explains it and the balancing loop is weaker.
- *Chain Dp → T → H (intervention):* if the engagement department answers basic questions from a kit (intervention 4), explanation hours per new function should fall while new functions keep coming.
- *Collider K:* do not infer the team's contribution from the number of "engaged" functions; record who actually performed the explanation.
- *Training vs capability:* the effect of St is measured by Sv (DQ issues resolved without help), not by sessions held (HCD.Reference:3).

## What the graphs changed

- Two confounders appeared that were not in the hypotheses: **PM overload** (graph 1) and **data maturity of a function** (graph 3). The first ties the triage hypothesis to the unresolved question where the PM's 1.5 h/week come from; the second can fake the balancing loop.
- **Escalation** is both a mediator and a collider - the cases we remember best (escalated ones) are a biased sample.
- Three **collider traps** in our own data: closed-case statistics, zero-closure weeks, "engaged functions" in the department's report.
- Every graph now carries implications that could fail - that is what makes it a hypothesis, not a picture.

## Changes

- v1.0 (2026-11-29): first version after the FPF check - roles per path (escalation as M and K); conditioning vs intervention separated in the implications; mediator fixing reframed as a direct-effect question; feedback unfolded in time; testable implications listed per graph.

---

Sources: R4.3:4, R4.3:5, R4.3:7, R4.3:Tasks3 (MimEcoSys/docs, commit faed795); FPF Library `C.28.CM:4` (https://fpf.tools/C.28.CM:4), `A.2.8:4` (https://fpf.tools/A.2.8:4), `HCD.Reference:3` (https://fpf.tools/HCD.Reference:3), snapshot 20261126T210836Z-2911a9cddef818df.
