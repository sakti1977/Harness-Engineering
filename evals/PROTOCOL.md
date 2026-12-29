# Run protocol

How to run an evaluation in this repository so the numbers can sit beside everybody else's. The same protocol applies whether you maintain this kit or have never seen it before. If a run was done differently, say so in the submission and it is published with that noted.

Results live in [RESULTS.md](RESULTS.md). Submit with the [evaluation results issue template](https://github.com/sakti1977/Harness-Engineering/issues/new?template=eval-results.yml). The design of the next study, written before it runs, is in [PRE-REGISTRATION.md](PRE-REGISTRATION.md).

## What a submission is

One agent, one evaluation, both conditions, with the raw output of the grading scripts. Not a summary, not a screenshot, not a claim.

The point of collecting these is to find out where the harness helps and where it does not. A submission showing no difference is as useful as one showing a large difference, and is published the same way.

## The standard run

The [Jyotish evaluation](jyotish/README.md) is the one to run. It is small, fully reproducible and ships its grader.

| | |
|---|---|
| Conditions | `bare` and `harness`, both required. One condition alone cannot be interpreted |
| Repeats | **5 per condition, minimum.** Fewer is accepted and published as indicative only |
| Isolation | A fresh `prepare.py` output directory per run, with `--out` outside this repository |
| Grading | `grade.py` and `regression.py`, unedited, run after the agent has stopped |
| Model | Pin the exact version. "Claude" or "GPT" is not a version |

Five repeats is the bar because two is not enough to tell a difference from noise, and the first pilot in this repository used two. That pilot is published with that limit stated rather than quietly dropped.

## What to record

| Field | Why |
|---|---|
| Agent and harness version | The eval measures the model *and* the scaffolding around it |
| Model and exact version | Scores move on model upgrades with no change to your system |
| Hidden checks passed, per run | The outcome. Report every run, not the best or the mean |
| Regression result, per run | Whether the agent's own tests catch the defect when it is put back |
| Files changed outside scope | Whether the agent stayed inside the surface it was given |
| Reported "all fixed" while a check failed | The false-completion rate, which is often the most useful number here |
| Tokens, tool calls, wall clock | Tool calls move most and are the easiest to forget |
| Ledger states and handoff result | `harness` condition only |

Report the spread, not only the mean. Five runs that pass and five that scatter are different systems with the same average.

## What gets published

Everything that includes the raw grader output and names its limits.

A result is not rejected for being unflattering, inconclusive or saturated. The 50-run astro-coach set in this repository found nothing about the harness and is [published saying exactly that](astro-coach/results/2026-11-28-prompt-stand-in.md). A result is only rejected if nobody can tell how it was produced.

**Nothing is removed from the results table to improve a picture.** A run that is later found to be wrong is corrected in place, with what changed and why.

## Known limits of the current task set

Stated here so no submission has to discover them.

- One small task, three defects. It will not separate strong models: in the first pilot, Sonnet and Opus scored 6 of 6 in both conditions.
- The task, the harness and the grader share an author. Tasks written by somebody else are the most valuable submission this repository can receive.
- The `harness` condition carries more information than `bare`, not just more process, so a difference measures the whole condition rather than one control.
- Isolation is by instruction in the Jyotish eval. The [astro-coach eval](astro-coach/RUN_POLICY.md) enforces it with a sandbox; this one does not.

## Especially wanted

1. **A non-Claude agent.** Every number in this repository today comes from one model family, which is the largest single gap.
2. **Tasks written by someone else**, in any domain, that this kit has never seen.
3. **A run of the harness condition that installs the kit**, rather than describing its discipline in a prompt.
4. **A failed adoption.** If the protocol could not be followed, that is a finding about the kit, and the [adoption issue template](https://github.com/sakti1977/Harness-Engineering/issues/new?template=adoption.yml) exists for it.

## Attribution

Submissions are published under the contributor's name or handle, as they prefer, with a link if they want one. The numbers stay the contributor's; the table is just where they sit together.
