# IMPOSSIBLE.md: log and rerun

`IMPOSSIBLE.md` is an empirical record of ambitious tasks that failed real
verification. It turns "the agent can't do that" from a feeling into evidence,
and shows when the ceiling moves.

## Log mode

No plan mode here: this mode has to write the file.

Create `IMPOSSIBLE.md` at the repo root (or in the working folder if there is
no repo), or append to it if it exists. If the file already exists, keep its
language and format.

Before writing, diagnose the failure honestly as exactly one of:

- **`underspecified`**: the goal or the definition of "good" was vague, so the
  agent guessed.
- **`missing-check`**: the agent had no runnable check, sandbox or feedback loop
  to verify its own work.
- **`model-ceiling`**: goal and check were clear, and the current model could
  not clear the bar.

Pick the diagnosis the evidence supports, ruling them out in this order:

1. `underspecified`, unless the prompt used is known to have stated the goal
   and what "good" meant (for example, the contract that broke). With only a
   one-line report, this is the default.
2. `missing-check`, unless a runnable check existed and the agent could run it
   during the attempt.
3. `model-ceiling` only when both of those are shown. It's the strongest claim
   ("better input won't fix this"), so it needs the most evidence.

If the diagnosis rests on missing information, mark it provisional and say what
would change it.

Write the entry in the user's language, but keep the status and diagnosis tags
exactly as below so the file stays searchable. Don't invent specifics (commits,
file names, test names, numbers): mark what you don't know as unknown.

```markdown
# IMPOSSIBLE.md

Empirical log of ambitious tasks that failed real verification. Rerun entries as
checks, prompts and models improve.

---

## [YYYY-MM-DD] <Short title>

- **Status:** `OPEN` | `SOLVED`
- **Diagnosis:** `underspecified` | `missing-check` | `model-ceiling`
- **Model / environment:** <model and agent harness, if known>
- **Goal:** <what we tried to achieve>
- **Prompt used:**
  > <exact or condensed prompt>
- **Context:** <commit, key files, environment, data>
- **Failing check:** <exact command, test, eval or criterion, and the observed result>
- **Best verified result:** <how far it got, with evidence>
- **Next time:** <better input, tighter spec, or the check to add before rerunning>
```

Confirm the path written, then give the fastest path to green in one line that
follows from the diagnosis, without branching: `underspecified` or
`missing-check` means fixing the spec or the check now; `model-ceiling` means
keeping the entry `OPEN` and rerunning it with the next model.

## Rerun mode

Runs in plan mode (Step 0 of SKILL.md).

1. Read `IMPOSSIBLE.md`. If it doesn't exist, say so in one line and offer to
   start one after the next ambitious run.
2. List the `OPEN` entries, or pick the one requested.
3. For the chosen entry, use its `Diagnosis` and `Next time`:
   - Sharpen the prompt or tighten the check; rerunning the same
     underspecified prompt teaches nothing.
   - Present the rerun prompt and get approval before running it.
4. After running it:
   - **Passes** every check: set the status to `SOLVED` and add a `Solved on`
     line with the date, the model and what unlocked it.
   - **Still fails**: append a dated attempt note with the model and the
     observed delta, so progress over time stays visible.
