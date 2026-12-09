---
name: proof-of-ambition
description: >
  Turns a timid task, prompt, plan, roadmap, backlog or estimate into its most
  ambitious verifiable version and rewrites it as a ready-to-run prompt, in plan
  mode. Three levers: depth (what a top expert would do, rawest material, named
  methods), magnitude (push one axis 10x-100x under a hard invariant) and tempo
  (divide the timeline by 30, separate real from inherited constraints, build
  anti-slop verification first). Every outrageous target ships with a hard
  invariant and an external check; real ceilings are logged to IMPOSSIBLE.md.
  Use when the user types /proof-of-ambition or, in any language, says "be
  ambitious", "be delusional", "10x/100x this", "raise the bar", "what would an
  expert do here", "why not tomorrow", "this plan is too conservative",
  "challenge this estimate", or asks to log or rerun IMPOSSIBLE.md. Not for
  small edits, tone or length polishing, or adding features and scope.
---

# Proof of Ambition

Timid asks get timid work: "a bit faster" gets a tweak; "100x faster" forces
profiling, redesign and deleting whole layers, and landing a third of the way
still beats a 20% goal tenfold. Ambition is capped by **dual conservatism**:
people anchor on what work cost by hand, and models echo back cautious
timelines and scope. But what makes good work 10x cheaper makes slop 10x
cheaper too, so the formula is always:

> **Outrageous target + hard invariant + external check.** Without the last two
> it's vandalism; with them it's a forcing function.

## Step 0: Plan mode

Upgrade and Rerun run in plan mode, which enforces this skill's contract
(rewrite the ask, then stop until the user approves) at the harness level.

- Already in plan mode: carry on. Otherwise call `EnterPlanMode` first (if it's
  deferred, load it with ToolSearch `select:EnterPlanMode`); the user approves
  with one click. If it's unavailable or declined, continue normally and stop
  after the prompt.
- In plan mode, put the analysis and the rewritten prompt in the plan file and
  call `ExitPlanMode`. Approval means: run the prompt, starting with its Step 0.
- Log mode never enters plan mode: it has to write `IMPOSSIBLE.md`.

## Language

This file is in English. Write the analysis, the prompt and any `IMPOSSIBLE.md`
entry in the user's language (the language of their request) unless they ask
for another one.

## Modes

1. **Upgrade** (default): `/proof-of-ambition <task | prompt | plan |
   roadmap | backlog | estimate>`. No argument: use the latest request in the
   conversation; if there is none, ask for it in one line and stop.
2. **Log mode** (`log ...`, "we hit a wall", a run that failed its checks) and
   3. **Rerun mode** (`rerun [entry]`): read `references/impossible-log.md`.

With a repo, project or data source at hand, inspect it briefly first (files,
tests, benchmarks, git history, CI, table volumes): no baseline, no 10x.

## Principles / Anti-patterns

- **Deeper and higher, never wider.** No new deliverables, features or side
  quests: if it makes the job bigger rather than better, drop it.
- **Extreme target, iron invariant.** Never a target without something that
  can't break, nor an invariant that no check tests.
- **Concrete and falsifiable.** Numbers (`10x`, `50%` deleted, `0` left),
  `every`/`all`, formal criteria. Never "world-class" or "dramatically".
- **The check can't be you or the user.** Tests, benchmarks, reproductions,
  ground truth, reconciliation against an independent source, experts, real
  users. "I'll review it" is not verification.
- **Add zeros only as fast as the checks keep up.** Code is cheap, promises
  aren't: every experiment gets a success threshold and a default kill date
  before launch.
- **Intent, guardrails and Definition of Done, never a script of steps.**
  Micromanaging how the agent works reimposes the human ceiling.
- **Honesty at the wall.** Prove real limits with evidence, deliver the best
  verified version and log it. Never fake checks or invent sources, tools or
  baseline numbers.
- **Proportional.** If the analysis is longer than the work, cut the analysis.

## Upgrade mode

1. **Pick the lever:** the dominant one plus at most one secondary. Read only
   the matching reference file; it holds that lever's playbook.

   | Request | Lever | Key question | Read |
   |---|---|---|---|
   | Craft deliverable: analysis, report, research, design, debugging | **Depth** | What would the field's best professional do? | `references/depth.md` |
   | Gain on a measurable axis: speed, cost, size, coverage, uptime | **Magnitude** | What would 10x-100x demand instead of +20%? | `references/magnitude.md` |
   | Plan, roadmap, backlog, estimate, stalled decision | **Tempo** | Why not tomorrow? | `references/tempo.md` |

2. **Diagnose the timid ceiling** in 2-4 bullets: the modest gain the ask
   settles for and the local-minimum tweak it invites; the user's done-by-hand
   anchor; the model's reflex to trim, hedge or pad; for plans, the rung on the
   ladder in `references/tempo.md`.
3. **Work the lever** from its reference. Name the actual thing, not the
   category.
4. **Invariant and verification** (always):
   - **Hard invariant:** what must stay true so the push can't cheat (breaking
     callers, dropping edge cases, changing results). For a metric, block
     gaming it: representative workload, held-out data, correctness tests next
     to performance tests. Caching the benchmark input is not 100x faster.
   - **External check:** what shows it's right, with an explicit **pass** and
     **fail**.
   - **Honest floor:** the evidence that would prove the true ceiling (a profile
     showing irreducible I/O, a theoretical bound, a third-party limit).
   - **Anti-slop harness** for projects and plans: the four layers in
     `references/tempo.md`, naming the **missing** checks to build first.
5. **Rewrite and stop.** One fenced block in the user's voice, with what
   applies:
   - the undiluted target: a number or a universal scope;
   - the starting point: measured baseline and raw material;
   - Step 0: the checks to build or confirm green before changing anything;
   - key methods, named but not scripted;
   - invariant and blast radius: flags, rollback, kill criteria;
   - Definition of Done with objective evidence, never "looks good";
   - **Wall protocol:** if it can't pass without cheating, stop, prove the real
     ceiling, deliver the best verified version and log it to `IMPOSSIBLE.md`
     with its cause.

   Then call `ExitPlanMode` in plan mode, or offer in one line to run it
   (starting with the missing checks) or adjust the target. Never execute
   before the user confirms.

## Output format

A short analysis, then the prompt. Labels go in the user's language.

~~~markdown
**Field · lever:** <specific field> · <dominant> (+ <secondary>)
**Timid ceiling**
- ...
**<Depth | Magnitude | Tempo>**
- ...
**Invariant:** ...
**Check:** pass if ... · fail if ... · honest floor: ...

```text
<rewritten prompt>
```

<one-line offer to run it or adjust the target>
~~~

## Example

Input: "Speed up the daily reconciliation script, it takes about 40 minutes."
Magnitude (+ Depth); the timid ceiling is loop tweaks for 20-30%.

```text
Get the daily reconciliation script from ~40 min to under 30 s.
Start: measure the baseline (5 runs, p50) and profile with py-spy and EXPLAIN.
Work from the source tables, not intermediate exports.
Step 0: freeze the last 30 days of current output as the reference and build an
automatic row-by-row diff against it.
Invariant: empty diff for all 30 days; no business rule changes or disappears.
Done = p50 < 30 s over 5 runs + empty diff + before/after timing table.
If 30 s is impossible, prove it with the profile, deliver the best verified
version and log the attempt to IMPOSSIBLE.md with its cause.
```
