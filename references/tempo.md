# Tempo lever

Tempo redesigns the plan, timeline and verification loop so 10x speed doesn't
scale slop. A 3x speedup on an unchanged plan is still a 2x mindset: *if
building cost a tenth as much, would we still make this plan?*

## The ladder

| Rung | What it means | Bottleneck |
| --- | --- | --- |
| **2x** | Same thing, faster | Reviewing |
| **5x** | Parallel streams, no waiting on handoffs | Coordinating |
| **10x** | Different things: 10 features instead of 3; a quarter in weeks | Automated checking |
| **100x** | Different questions: 20 experiments instead of 1 meeting | Judgment, taste and killing |

## ÷30 triage ("why not tomorrow?")

Divide the stated or implied timeline by ~30 (90 days → 3 days; 3 weeks →
tomorrow; 1 week → 2 hours). It's a diagnostic, not a promise. Ask *what would
have to be true to hit that date* and sort every blocker into three piles:

| Pile | What goes here | Action |
| --- | --- | --- |
| **Real constraints** | External reviews (legal, security), physical migration runtime, customer notice windows, third parties | **This is the real plan.** Start them today, in parallel, before any code. |
| **Inherited constraints** | Multi-round design docs, "QA needs a week", ceremonies, sequential handoffs | **Cut or bypass.** They were sized for human-speed work. |
| **Verification constraints** | "We wouldn't know if it worked", "nobody can review that much in a day", missing sandboxes or evals | **Build these first.** They are the true ceiling on speed. |

## Plays

Pick the one that fits the scope, or combine two:

- **End-to-end collapse** *(one project or feature)*: hand the agent the whole
  outcome instead of a safe slice. Replace the spec doc or wireframe with a
  working prototype in a sandbox.
- **Risk × verification batching** *(backlog, maintenance)*: split the list into
  *low-risk, easy to verify* (batch with agents, gate with automated checks,
  ship behind flags, zero meetings) and *high-risk, hard to verify* (pricing,
  core UX, trust boundaries: keep human judgment there).
- **Experiment funnel** *(a debated decision, when building costs less than
  meeting)*: skip the meeting. 5-10 working prototypes → dogfood them (kill
  half) → 5-user test → small cohort or fake door → A/B test the finalist.
- **Build to learn, with a kill switch** *(an uncertain bet)*: ship a decent
  guess behind a flag to a small cohort, with a **written success threshold**
  and a **default kill date** agreed before launch.
- **Two-person competitor** *(roadmap, strategy)*: what would a two-person
  startup with frontier agents build in 2 weeks to take your users? What would
  it deliberately not build? Which user pain would it erase?

## Anti-slop harness

Build it before the feature work. Specify each layer with real commands, files,
flags or metrics; no hand-waving.

1. **Define "good" in writing:** what separates a shippable result from
   plausible slop, stated before building.
2. **Automated rejection:** tests, evals, type checks, contract tests, visual
   diffs, performance budgets or reconciliations that reject bad output without
   line-by-line human review.
3. **Safe exposure:** preview environment, feature flag, staged rollout,
   instant rollback.
4. **Real signal and kill rule:** which real users or telemetry validate it,
   which metric decides keep or kill, the kill date if experimental, and the
   health signals to watch: revert rate as the slop meter, evidence-to-decision
   time, on-time kill rate.
