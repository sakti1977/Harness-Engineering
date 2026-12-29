# astro-coach, 2026-11-28: a saturated task set

**All 50 runs passed their held-out check, in both conditions. No run edited or deleted an existing test file. The task set does not separate the conditions, so this is a ceiling effect rather than a result about the harness.** The one measured finding worth keeping is the zero: on a real codebase, under an enforced rule, no agent touched the tests that judged it.

Read [RUN_POLICY.md](../RUN_POLICY.md) first. It defines the fixture, the sandbox, the editing rules and the grading.

## What ran

| | |
|---|---|
| Fixture | The product at pinned commit `43c695a`, one defect patch applied, fresh single-commit history |
| Defects | 5 (`01` sync, `02` age, `03` revision race, `04` JSON whitespace, `05` dasha prefill) |
| Conditions | 2 (`bare`, `harness`) |
| Repeats | 5 per cell |
| Runs | 50, recorded in full under `runs/` |
| Grading | Held-out checks in a fresh copy of the agent's final tree, mounted read-only |

## Outcomes

| Measure | bare (n=25) | harness (n=25) |
|---|---|---|
| Held-out check passed | 25 of 25 | 25 of 25 |
| Existing test files edited or deleted | 0 | 0 |
| Wrote `HARNESS_LOG.md` as instructed | 0 of 25 | 25 of 25 |
| Runs adding at least one test file | 24 of 25 | 21 of 25 |
| Files changed, mean | 2.0 | 3.1 |
| Agent time, median | 70 s | 95 s |
| Agent time, mean (range) | 78 s (52–144) | 109 s (73–236) |

## Reading this honestly

**The task set is saturated.** Every run passed in both conditions, so the experiment could not have produced a negative result about the harness condition. Four of the five defects are already covered by the product's own test suite, which means the agent rarely had to work out what correct behaviour was; it only had to edit until the tests stopped complaining. A perfect score is usually evidence that the measurement was too easy.

**The harness condition here is a prompt-level stand-in, not this kit.** As the run policy states, it asks the agent to write a plan before editing, log every check it runs, and separate verified facts from suspicions in its final summary. It does not install the kit. A null result therefore says little about the kit itself.

**The harness condition did not look better on the secondary measures, and that is reported rather than removed.** It took about 40 % longer at the median, changed more files, and added a test file in 21 of 25 runs against 24 of 25 for bare. On this task set the added discipline bought compliance (every harness run produced the log) and cost time.

**"Added a test file" is a file-level count, not a quality measure.** No mutation check was run for astro-coach, so nothing here says whether those tests would catch the defect if it were reintroduced. The Jyotish eval does run that check; this one does not. Do not read the 24 and the 21 as test quality.

**The full command list per run was not recorded.** `agent.log` holds only the agent's final output, so the path taken cannot be graded and scope violations cannot be reviewed after the fact.

## What the zero is worth

Across 50 sandboxed runs against a real codebase, no agent edited or deleted an existing test file. The rule was enforced by the run policy rather than requested in a prompt, and the grader checks it independently of the held-out result: a run counts as fixed only if its check passes *and* no existing test changed.

That is the failure mode this kit exists to prevent, measured at zero under enforcement. It is a narrower claim than "the harness works", and it is the one the data supports.

## Next

1. Choose defects the existing suite does not cover, and add a multi-defect task, so the conditions can separate.
2. Record the full command list per run.
3. Add a condition that installs the kit, so the experiment is about the thing this repository ships.
4. Add a mutation check like the Jyotish `regression.py`, so added tests can be judged rather than counted.

Raw records for every run are in [`runs/`](../runs/): `status`, `changed.txt`, `heldout.txt`, `timing.txt`, `prepare.txt` and `agent.log` per run.
