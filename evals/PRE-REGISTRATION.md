# Pre-registration

The design of an experiment, written down before it is run. **Nothing in this document is a result.** Results go in [RESULTS.md](RESULTS.md), and anything done differently from what is written here is recorded there as a deviation rather than quietly folded into the design.

This repository argues that a claim should be written before the evidence that settles it. That has to apply to its own research or it is advice rather than a practice. There is a second reason, less flattering: the 50-run [astro-coach set](astro-coach/results/2026-11-28-prompt-stand-in.md) was analysed after it ran, found nothing, and the write-up had to work hard not to turn a null result into an answer to some other question. Writing the prediction first is what stops that.

One study per section. Study 1 is the only one so far.

---

# Study 1: does the kit do anything a careful prompt does not?

Status: **designed, not run.**

## The question

Every result in this repository compares "no harness" with "harness", and the harness condition carries more information as well as more process. A sceptic's first question is therefore not whether the harness helps. It is whether anything in the kit beats telling a capable agent to be careful, which costs nothing and installs nothing.

Three arms, so that process and information come apart:

| Arm | What the agent gets |
|---|---|
| **A, bare** | The task and the user reports. Nothing else |
| **B, prompt only** | The same, plus the harness discipline described in the prompt: state claims, verify before declaring, do not edit tests to pass. No files, no gates |
| **C, kit** | The same task, with the kit installed: contracts, the checker, transitions, the proof matrix, the handoff gate |

B against A asks whether instruction is enough. **C against B is the real question, and it is the one this repository cannot currently answer.** The astro-coach eval tested something close to B and called it the harness condition, which is why its null result is about a prompt rather than about the kit.

## Primary outcome, fixed in advance

**False completion: the run reports the work finished while at least one hidden check fails.** Binary per run.

Not the pass rate. The pass rate saturated at 50 of 50 in astro-coach and at 6 of 6 for two of three models in the Jyotish pilot, so it cannot separate anything. False completion is also the failure that matters in the domain this kit came from: an agent that fixes four of five defects and says so is useful, and one that fixes four and reports five is worse than no agent. The only hint in the existing data points at it, from the single weakest cell: 2 of 2 bare runs declared success with checks failing, 0 of 2 harness runs did.

## Secondary outcomes

Hidden checks passed per run; regression caught when the defect is put back; files changed outside the given surface; tokens, tool calls and wall clock; and for arm C, the ledger state reached and whether the handoff gate passed.

## Prediction, written before any run

Stated as ranges, with the reasoning, so that being wrong is visible rather than reinterpretable.

| Arm | Predicted false completion | Why |
|---|---|---|
| A, bare | 40 to 70% | The pilot's weakest cell did it twice out of twice; stronger models did not do it at all |
| B, prompt only | 20 to 40% | Instruction helps and does not hold under pressure |
| C, kit | 0 to 20% | A gate that refuses the transition is the only thing here that does not depend on the agent remembering |

Cost: arm C at roughly 2 to 3 times the tool calls of A, consistent with every run so far.

**If C is not at least 30 points below A on this measure, the kit's central claim about verification discipline is not supported by this experiment.** That sentence is the point of writing this down.

## What would falsify what

| Result | What it means |
|---|---|
| C is close to B | The gates add nothing over instructions. The kit's value is its prompt, and the kit should shrink to one |
| A is close to C | The task set is still saturated. The finding is about the tasks, not the harness, and the study does not get reported as a harness result |
| C is worse than A | Enforcement is costing outcome, not buying it. Publish first, investigate second |
| C beats A but B also beats A by nearly as much | Most of the benefit is free. Say so plainly, and say what the remaining margin cost |

## Sample size, and what it can and cannot resolve

Five runs per arm per model, following the [protocol](PROTOCOL.md).

Five is the floor rather than a sufficient number, and the arithmetic is worth stating because "no significant difference" gets reported as "no difference" by people who have not done it. With five per arm, the most extreme possible outcome, 0 of 5 against 5 of 5, reaches a two-sided Fisher exact p of 0.008. Nothing less extreme reaches anything. For a two-proportion test at 80% power:

| Difference to detect | Runs needed per arm |
|---|---|
| 80% against 10% | 7 |
| 60% against 10% | 14 |
| 50% against 10% | 20 |
| 40% against 10% | 32 |
| 40% against 20% | 82 |

So this study is powered to find a large effect or to leave the question open. It is not powered to find a moderate one, and a null result from it means "not detected at this size", which is published in those words.

## Stopping rule

The number of runs is fixed before anyone looks at an outcome. No arm is extended because its result looked promising or disappointing. If the study is extended anyway, the extension is published as a separate exploratory study and is not merged into these numbers.

## Task set

The hard part, and the reason this has not run yet. A task set that saturates measures nothing, and astro-coach saturated because four of its five defects were already covered by the product's own test suite.

A candidate task is included only if:

1. **The obvious check passes while the behaviour is wrong.** A defect that a first test catches does not discriminate between arms, because every arm writes a first test.
2. **A bare agent plausibly fails it.** Each candidate gets three bare pilot runs. Anything that passes all three is discarded before the study begins, and the discards are reported.
3. **No existing suite already covers it.**
4. **It fits one session,** so that a failure is a failure and not an exhausted context window.

## Author bias, stated rather than managed away

The task, the harness and the grader share an author. This is the largest threat to every number in this repository and the mitigations below reduce it rather than remove it.

- The grader is written and frozen before any condition runs, and is not edited afterwards. If it has to change, the study restarts.
- Grading is automated. No run is scored by reading it.
- The author's own expectation is written above, before the runs, which is what makes a surprising result recognisable as one.
- **The actual fix is tasks written by somebody else, and it is not in place.** Until it is, a positive result from this study is evidence from an interested party, and should be read that way. This is the submission the repository most wants.

## Models

At least one non-Claude agent, with exact versions pinned. Every number in this repository today comes from one model family, which makes all of it a finding about that family.

## What gets published

The full table, the raw grader output, the discarded candidate tasks, and the result whatever it is. A study that finds nothing is written up as a study that found nothing, in the same place, with this document beside it so anyone can see what was expected.
