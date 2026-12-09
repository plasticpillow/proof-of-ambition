# Magnitude lever

Magnitude pushes the same axis by an order of magnitude. It escalates speed,
simplicity, coverage, reliability, cost or rigor; it never bolts on unrelated
features.

Pick the sharpest mode (or combine two that reinforce each other) and set the
new target as a number or a universal scope:

- **10x-100x leap:** push one metric (latency, throughput, memory, cost, build
  time, size, tokens, time to close) far past what tuning can reach.
- **Radical subtraction:** delete 50%+ of the code, config, dependencies,
  process steps, columns or reports while keeping every required behavior.
- **Total systematization:** instead of fixing or testing one case, sweep the
  whole surface or history (every bug in the git log, every endpoint, every
  config flag) into permanent automated checks or property tests.
- **Kill the whole class:** instead of fixing this instance, make the whole
  family of errors impossible: types, schema or database constraints,
  validation at the boundary, linters.
- **Full population, not a sample:** instead of eyeballing 20 rows, reconcile
  100% against an independent source; instead of one period, all available
  history.
- **Exhaustive proof or counterexample:** extract the implicit invariants and
  verify them formally, fuzz them or surface concrete counterexamples, instead
  of spot-checking a few edge cases.
- **Zero human touch:** a recurring manual process runs and validates itself,
  and a person only steps in on exceptions.

## Measuring honestly

- **Baseline first.** No target without a measured starting point. If it
  can't be measured yet, measuring it is the first line of the prompt.
- **Distributions, not best runs.** Report p50 and p95 over several runs on the
  same environment; a single fast run proves nothing.
- **Same workload.** The before and after numbers come from the same,
  representative input.
