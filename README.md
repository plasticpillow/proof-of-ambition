<div align="center">

# Proof of Ambition

### Your prompts should be delusional, ambitious and provable.

**Outrageous targets. Hard invariants. External proof.**

A Claude Code skill that turns a timid ask into its most ambitious
*verifiable* version, written as a ready-to-run prompt.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-D97757)](https://code.claude.com/docs/en/skills)
[![Evals](https://img.shields.io/badge/evals-4_cases-blue)](evals/)

[Quick start](#quick-start) ·
[When to use it](#when-to-use-it) ·
[Use cases](#use-cases) ·
[How it works](#how-it-works) ·
[When it hits a wall](#when-it-hits-a-wall) ·
[Credits](#credits)

</div>

| You ask | You get |
|---|---|
| "Speed up the daily reconciliation script, it takes about 40 minutes." | **Under 30 s**, with an empty row-by-row diff over 30 days of real output as the invariant and p50 over 5 runs as proof. |
| "Analyze why on-time delivery dropped last week in the north region." | The KPI **rebuilt from raw events** and checked against the official figure first, then the drop broken down by depot, route and day, with each cause sized. |
| "We scoped enterprise SSO for next quarter, about 10 weeks." | **Behind a flag in about 2 weeks**: the slow external steps start today, and the checks that prove it works get built before any feature code. |

Nothing runs until you approve the rewritten prompt.

## Why

Timid asks get timid work. "Make it a bit faster" gets a tweak; "make it 100x
faster" forces profiling, redesign and deleting whole layers. Landing a third of
the way to 100x still beats a 20% goal by an order of magnitude.

Ambition is capped by **dual conservatism**: people anchor on what work cost
when it was done by hand, and models trained on human text echo back cautious
timelines and modest scope.

But anything that makes good work 10x cheaper also makes plausible slop 10x
cheaper. So every target this skill writes follows one formula:

> **Outrageous target + hard invariant + external check.**
> Without the last two it's vandalism; with them it's a forcing function.

## Quick start

```bash
git clone https://github.com/plasticpillow/proof-of-ambition ~/.claude/skills/proof-of-ambition
```

Then, in Claude Code:

```text
/proof-of-ambition Speed up the daily reconciliation script, it takes about 40 minutes.
```

Claude asks to switch to plan mode, writes the analysis and the rewritten prompt
into the plan, and waits. Approve the plan to run it, or say what to adjust.
Other install options are under [Install](#install).

## When to use it

Use it when all three hold:

1. **The result can be checked by something other than you or the model**:
   tests, a diff against today's output, a benchmark, a ledger, the raw data.
2. **Your first instinct is "a bit better"**: a bit faster, a sample, next
   quarter.
3. **The task is worth one extra round** of analysis and approval.

It also works on a prompt you're about to hand to another agent: run the skill
on the prompt first, then send the agent the rewritten version.

**Skip it for:**

- small edits, formatting, tone or length;
- adding features or scope: it goes deeper, never wider, and drops whatever
  makes the job bigger instead of better;
- work with no possible external check, such as pure opinion or creative
  writing;
- urgent fixes where an approval round costs more than it adds.

No baseline yet? That's fine: measuring it becomes the first step of the
prompt. No baseline, no 10x.

## Use cases

The targets below are illustrative; the skill sets real ones from your measured
baseline.

### Magnitude: push one number 10x-100x

| You ask | Target it writes | Invariant and check |
|---|---|---|
| "Optimize this SQL query, it takes 8 minutes." | Under 10 s | `EXCEPT` both ways against today's result returns 0 rows; p50 over 5 runs |
| "Our CI takes 12 minutes, speed it up." | Under 90 s | The same tests run, none skipped or deleted; p50 and p95 over 10 pipelines |
| "Clean up this script." | Delete 50% of the code | Identical output on the last 30 days of real input |
| "Spot-check the invoice mismatches." | 0 unexplained mismatches across 100% of invoices | No amount changes; totals reconcile to the cent with the ledger |
| "Fix this date-parsing bug, it's the third one this year." | Make the whole class of bug impossible | Every past bug of this kind in the git log becomes a test, and all pass |

### Depth: what would the best professional in the field do?

| You ask | What it raises the bar to | Check |
|---|---|---|
| "Analyze why on-time delivery dropped last week in the north region." | Rebuild the KPI from raw scan events instead of the dashboard; break the drop down by depot, route and day; size each cause | The rebuilt KPI matches the official one within ±0.1 pp before any conclusion; the causes add up to the drop |
| "Find out why this report doesn't match finance." | Reproduce the gap, isolate the first diverging row, explain it from the source system | After the fix, totals match the source to the cent |
| "Write a prompt for our support-triage agent." | A rubric and labeled examples taken from real tickets, as a top support lead would specify them | At least 95% agreement with human labels on 200 held-out tickets |

### Tempo: why not tomorrow?

| You ask | What it raises the bar to | Check |
|---|---|---|
| "We scoped enterprise SSO for next quarter, about 10 weeks." | Behind a flag in about 2 weeks; the security review and the customer's identity provider setup start today, in parallel | Conformance tests against a test identity provider pass; one pilot customer logs in |
| "Automate this monthly manual process over the next 3 months." | A shadow run beside the manual process within a week | The shadow output matches the manual output for the last 3 closed months |
| "Here's our 40-item backlog for the quarter." | Each item sorted as a real, inherited or verification constraint; the missing checks get built first | Every item that stays has a pass/fail check and a kill date |

<details>
<summary><b>Full output for the reconciliation example</b></summary>

<br>

> /proof-of-ambition Speed up the daily reconciliation script, it takes about 40 minutes.

**Field · lever:** Python data pipelines · Magnitude (+ Depth)

**Timid ceiling**
- The ask invites loop tweaks and a faster library for 20-30%.
- Anchor: 40 minutes feels normal because the script runs overnight.
- Model reflex: suggest "optimizations" without a baseline or a profile.

**Magnitude**
- 10x-100x leap: under 30 s can't come from tuning. It means pushing the joins
  down to the database and deleting the intermediate exports.
- Depth: work from the source tables, profile with py-spy and `EXPLAIN` before
  touching anything.

**Invariant:** the output for the last 30 days stays identical row by row; no
business rule changes or disappears.

**Check:** pass if p50 < 30 s over 5 runs and the diff is empty · fail if any
row differs or the gain comes from caching the benchmark input · honest floor:
a profile showing irreducible I/O from the source system.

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

Run it starting with Step 0, or adjust the target?

</details>

## How it works

```mermaid
flowchart LR
    A["Timid ask"] --> B["Plan mode"]
    B --> C{"Pick the lever"}
    C -->|craft deliverable| D["Depth"]
    C -->|measurable axis| E["Magnitude"]
    C -->|plan or estimate| F["Tempo"]
    D --> G["Diagnose the timid ceiling"]
    E --> G
    F --> G
    G --> H["Hard invariant + external check + honest floor"]
    H --> I["Rewritten prompt"]
    I --> J{"You approve?"}
    J -->|yes| K["Run it, checks first"]
    J -->|adjust| C
    K -->|real wall| L[("IMPOSSIBLE.md")]
    L -->|better check or new model| M["Rerun"]
```

| Lever | For | Key question | What it brings |
|---|---|---|---|
| **Depth** | Analysis, reports, research, design, debugging | What would the best professional in the field do? | Expert moves, the rawest material, named methods |
| **Magnitude** | Speed, cost, size, coverage, uptime | What would 10x-100x demand instead of +20%? | 10x-100x leap, radical subtraction, total systematization, kill the whole class, full population instead of a sample, exhaustive proof, zero human touch |
| **Tempo** | Plans, roadmaps, backlogs, estimates, stalled decisions | Why not tomorrow? | The 2x-100x ladder, divide-by-30 triage (real, inherited and verification constraints), an anti-slop harness built first |

Every rewrite, whatever the lever, includes:

- **a hard invariant**: what must stay true so the push can't cheat;
- **an external check** with an explicit pass and fail, never "looks good";
- **an honest floor**: the evidence that would prove the real ceiling;
- **a wall protocol**: if the target can't be met without cheating, stop, prove
  why, deliver the best verified version and log it.

It never widens scope: deeper and higher, never wider.

## When it hits a wall

Some targets are out of reach. The skill keeps an `IMPOSSIBLE.md` file so that
"the agent can't do that" becomes evidence instead of a feeling, and so you can
see when the ceiling moves.

```text
/proof-of-ambition log The agent couldn't migrate the billing webhooks without breaking the idempotency tests.
/proof-of-ambition rerun
```

`log` writes an entry with exactly one diagnosis, ruled out in this order:

| Diagnosis | Meaning | Fastest path to green |
|---|---|---|
| `underspecified` | The goal or what "good" meant was vague, so the agent guessed | Fix the spec now |
| `missing-check` | The agent had no runnable check to verify its own work | Build the check now |
| `model-ceiling` | Goal and check were clear and the model still couldn't clear the bar | Keep it `OPEN`, rerun with the next model |

`rerun` picks an `OPEN` entry, sharpens the prompt or the check, and asks for
approval before running it again. Passing entries become `SOLVED`, with the date,
the model and what unlocked them.

<details>
<summary><b>Example entry</b></summary>

<br>

```markdown
## [2026-12-09] Migrate billing webhooks without breaking idempotency

- **Status:** `OPEN`
- **Diagnosis:** `underspecified` (provisional: the prompt used is unknown;
  if it stated the idempotency contract, rule this out and check for `missing-check`)
- **Model / environment:** unknown
- **Goal:** migrate the legacy billing webhooks to the new handler
- **Prompt used:**
  > unknown
- **Context:** unknown
- **Failing check:** idempotency tests; exact command and output unknown
- **Best verified result:** unknown
- **Next time:** state the idempotency contract (keys, retry window, expected
  responses to duplicates) in the prompt and attach the test command
```

</details>

## Usage

```text
/proof-of-ambition <task | prompt | plan | roadmap | backlog | estimate>
/proof-of-ambition log <what failed>
/proof-of-ambition rerun [entry]
```

With no argument, it works on your latest request in the conversation. You can
also just say "raise the bar", "10x this", "why not tomorrow?", "what would an
expert do here?" or "challenge this estimate". Ask in any language; it answers
in yours.

**Plan mode.** Upgrades and reruns switch the session to plan mode first; you
approve the switch with one click. Approving the plan runs the prompt. `log`
skips plan mode because it has to write `IMPOSSIBLE.md`.

## Install

### Claude Code

Personal, for all your projects:

```bash
git clone https://github.com/plasticpillow/proof-of-ambition ~/.claude/skills/proof-of-ambition
```

On Windows (PowerShell):

```powershell
git clone https://github.com/plasticpillow/proof-of-ambition "$env:USERPROFILE\.claude\skills\proof-of-ambition"
```

For a team, clone it into `.claude/skills/proof-of-ambition` inside the
project. Update later with `git pull`.

### Claude apps

Download `proof-of-ambition.skill` from the
[Releases](https://github.com/plasticpillow/proof-of-ambition/releases) page and
upload it where you manage skills in Claude's settings.

## How it's built

```text
SKILL.md                      core flow: plan mode, principles, the 5 steps, output format
references/depth.md           expert moves, rawest material, named methods
references/magnitude.md       7 escalation modes, honest measurement
references/tempo.md           2x-100x ladder, divide-by-30 triage, 5 plays, anti-slop harness
references/impossible-log.md  IMPOSSIBLE.md log and rerun modes
evals/                        4 test cases with graders (magnitude, depth, tempo, log)
```

Only the reference for the chosen lever is loaded, which keeps each run light
on context.

The cases in `evals/` use the format `claude plugin eval` reads. From the
skill folder, run:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

## Credits

Proof of Ambition merges, rewrites and extends concepts from:

- [DannyMac180](https://github.com/DannyMac180/skills)
- Felix Rieseberg: "deeper, not bigger"
- Lauren Tan ([@poteto](https://x.com/poteto/status/2126754224843473374))
- Addy Osmani: [*Your Ambition is your Agent's Bottleneck*](https://x.com/addyosmani/status/2128026328871952420)
- Andy Grove: the original skill named its two-person-competitor play after him
  ("the Andy Grove test")

## License

[MIT](LICENSE). It includes the notice for the portions adapted from
DannyMac180/skills.
