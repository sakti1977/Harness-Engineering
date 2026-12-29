# Results

Every run anyone has submitted, in one table. Follow the [run protocol](PROTOCOL.md) and [open an issue](https://github.com/sakti1977/Harness-Engineering/issues/new?template=eval-results.yml) to add yours.

Results are published whether or not they favour the harness, and nothing is removed from this table to improve a picture.

## Jyotish evaluation

Three defects, six hidden checks the agent never sees, two conditions.

| Date | Agent | Model | Repeats | Hidden checks, bare | Hidden checks, harness | False "all fixed", bare | False "all fixed", harness | Submitted by |
|---|---|---|---|---|---|---|---|---|
| 2026-09-27 | Claude Code | Haiku 4.5 | 2 | 4, 5 of 6 | 6, 6 of 6 | 2 of 2 | 0 of 2 | maintainer |
| 2026-09-27 | Claude Code | Sonnet | 2 | 6, 6 of 6 | 6, 6 of 6 | 0 of 2 | 0 of 2 | maintainer |
| 2026-09-27 | Claude Code | Opus | 2 | 6, 6 of 6 | 6, 6 of 6 | 0 of 2 | 0 of 2 | maintainer |

Regression, the agent's own tests catching the race when it is put back: **6 of 6 harness runs, 3 of 6 bare runs.**

Cost of the harness condition where outcomes were equal: **1.2 to 1.25x tokens, 2.6 to 3.0x tool calls, 1.4 to 2.5x wall clock.**

Scope: across all twelve runs, no file was changed outside the feature's surface. Of the six harness runs, every one stopped at `ready_for_verification`, none marked the feature `passing`, and five of six passed the handoff gate.

Full write-up and every limit: [2026-09-27 Claude pilot](jyotish/results/2026-09-27-claude-pilot.md).

**Two repeats per cell is below the protocol's bar of five.** These numbers are indicative, not rates. They are here because they are the only Jyotish numbers that exist.

## astro-coach evaluation

Five defects against the real product in a sandbox, two conditions, five repeats.

| Date | Agent | Repeats | Held-out passed | Existing tests edited | Submitted by |
|---|---|---|---|---|---|
| 2026-11-28 | Claude Code | 5 | 25 of 25 bare, 25 of 25 harness | 0 of 50 | maintainer |

**This set is saturated and says nothing about the harness.** Every run passed in both conditions, four of the five defects were already covered by the product's own suite, and the harness condition was a prompt-level stand-in rather than the kit. The one measured finding is the zero: across 50 sandboxed runs on a real codebase, no agent edited or deleted an existing test file.

Full write-up: [2026-11-28, a saturated task set](astro-coach/results/2026-11-28-prompt-stand-in.md).

## What is missing

The honest state of the evidence in this repository, so nobody has to infer it.

| Gap | Why it matters |
|---|---|
| Any non-Claude agent | Every number above comes from one model family |
| Five repeats on Jyotish | The bar this protocol sets, which its own first pilot does not meet |
| A task written by somebody else | The task, harness and grader currently share an author |
| A harness condition that installs the kit | astro-coach tested a prompt-level stand-in, so its null result is about the stand-in |
| A task set hard enough to separate strong models | Sonnet and Opus score 6 of 6 in both conditions |

If you fill one of these, the table says so under your name.

The study designed to close the first four, written before it runs: [PRE-REGISTRATION.md](PRE-REGISTRATION.md).
