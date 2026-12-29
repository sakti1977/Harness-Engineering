# Failure codes

Every code a gate can emit, in one place. A receipt is the sorted list of codes a gate returned; an empty list means it passed.

Two rules keep this page honest. A code with no defect fixture and no clean fixture fails the build (`UNCOVERED`, see [harness tests](../harness-tests/README.md)). A code missing from this page fails it too (`UNDOCUMENTED`). Both run in [checks.yml](../.github/workflows/checks.yml).

Deeper explanations live with each control: [transitions](transitions.md), [session checker](checker.md), [handoff](handoff.md), [attempts](attempts.md), [proof gaps](proof-gaps.md).

## Artifacts and the ledger

| Code | Emitted when |
| --- | --- |
| `ARTIFACT_INVALID` | A core artifact is present but will not parse |
| `FEATURE_JSON_INVALID` | `.harness/feature.json` will not parse |
| `FEATURE_SCHEMA` | The feature does not match `schemas/feature.schema.json` |
| `STATE_MISMATCH` | The ledger state and the recorded history disagree |

## Session and scope

| Code | Emitted when |
| --- | --- |
| `SCOPE_OUTSIDE_SURFACE` | A changed file is not in the feature's `expected_surface`. Amend the scope with a reason, or revert |
| `SCOPE_EXCLUDED` | A changed file is inside a path the feature excluded |
| `SESSION_GIT_UNAVAILABLE` | The session check cannot read git, so it cannot tell you what changed |
| `SESSION_SKIPPED` | The session check could not run against this working tree |

## Claims, evidence and the proof matrix

These are the uncovered-claim gate. A claim without a check is invisible by construction, so each way of being uncovered gets its own code.

| Code | Emitted when |
| --- | --- |
| `PROOF_MATRIX_NO_TABLE` | `docs/proof-matrix.md` has no table to read |
| `PROOF_CLAIM_MISSING` | A claim in the feature has no row in the matrix |
| `PROOF_PRODUCER_MISSING` | A row names no evidence producer |
| `PROOF_BOUNDARY_GAP` | The tested boundaries do not cover the boundaries the claim requires |
| `PROOF_BOUNDARY_UNKNOWN` | A row names a boundary that is not one of the defined boundaries |
| `PROOF_UNKNOWN_CLAIM` | A row quotes a claim the feature does not contain: stale or reworded |
| `EVIDENCE_INVALID` | `.harness/evidence.json` is malformed |
| `EVIDENCE_UNKNOWN_CLAIM` | Recorded evidence quotes a claim that does not exist. Quote it exactly as written |
| `CLAIM_UNPROVEN` | A claim has no passing evidence at a point where it needs some |

## Transitions

| Code | Emitted when |
| --- | --- |
| `TRANSITION_NOT_ALLOWED` | The policy does not permit this state change from the current state |
| `TRANSITION_NOT_INDEPENDENT` | The actor who requested verification is trying to approve it |
| `TRANSITION_ROLE_DENIED` | This actor's role may not make this transition |
| `PASSING_WITHOUT_LOG` | `passing` was reached with no audit-log entry |
| `PASSING_UNVERIFIABLE` | `passing` was reached with nothing that could have verified it |
| `PASSING_STALE` | Verified code changed after it was marked passing |

## The audit log

| Code | Emitted when |
| --- | --- |
| `LOG_INVALID` | The feature log will not parse |
| `LOG_GENESIS_REQUIRED` | The log does not start with a genesis entry |
| `LOG_CHAIN_BROKEN` | A hash in the chain does not match its predecessor |
| `LOG_REWRITTEN` | An existing entry was altered |
| `LOG_FEATURE_MISMATCH` | The log belongs to a different feature |

## Handoff and resume

The checkpoint is what the next session reads instead of asking what happened, so these codes are about a handoff that would mislead it.

| Code | Emitted when |
| --- | --- |
| `HANDOFF_UNREADABLE` | The repository cannot be observed or the checkpoint cannot be read |
| `CHECKPOINT_STALE` | The checkpoint was written before the state it describes changed: a revision that is not a commit here, files committed since, uncommitted files that no longer match, or a feature that has moved on |
| `CHECKPOINT_MISSING_FIELD` | A required answer is missing or still says TODO |
| `CHECKPOINT_OVERCLAIM` | A claim is listed as verified without current evidence |
| `CHECKPOINT_UNDECLARED_UNVERIFIED` | A claim has not been verified since the last edit and the checkpoint does not say so |

## Attempts with side effects

Work that reaches outside the repository runs once per intent. The important distinction is between *failed* and *unknown*: a timeout is unknown, and retrying an unknown is how an effect happens twice.

| Code | Emitted when | What to do |
| --- | --- | --- |
| `ATTEMPT_OUTCOME_UNKNOWN` | The attempt timed out or its result was lost | Do not run it again. Probe for the effect with `reconcile`, or report it so an operator can settle it |
| `ATTEMPT_ALREADY_COMPLETE` | This intent already ran to completion | Nothing. The effect exists |
| `ATTEMPT_KILL_SWITCH` | An operator stopped execution | Do not retry or work around it. Report and wait |
| `ATTEMPT_PRECONDITION_FAILED` | A named prerequisite does not hold | Fix the prerequisite. Running the work again will not |
| `ATTEMPT_BUDGET_EXHAUSTED` | The attempt budget ran out | Stop and report. An operator can grant a fresh budget with `resolve --verdict rerun` |
| `ATTEMPT_KEY_PAYLOAD_MISMATCH` | The idempotency key is bound to different work | Derive a new key for new work |
| `ATTEMPT_LEDGER_INVALID` | The attempt ledger was edited or damaged | Execution stays blocked until an operator inspects it |
| `ATTEMPT_ROLE_DENIED` | This actor's role may not take this action | |
| `ATTEMPT_RESOLVE_NOT_PENDING` | A resolution was offered for an attempt that is not pending | |
| `ATTEMPT_RESOLVE_NOT_INDEPENDENT` | The actor resolving the attempt is the one that ran it | |

## Results that are not failures

These appear in output and never fail a gate: `ARTIFACT_PRESENT`, `CLAIM_PENDING`, `CLAIM_PROVEN`, `EXCLUSIONS_REMINDER`, `LOG_VERIFIED`, `PROOF_COVERED`, `SESSION_CHANGES`.

`CLAIM_PENDING` and `CLAIM_UNPROVEN` are the same observation at different moments: a claim with no evidence is pending while the feature is still active, and unproven once it asks for verification.

## What these codes cannot cover

The checker never runs your code. It reads files and git, which is what makes it safe to point at a repository you do not fully trust, and it is also the limit.

So there is no code for an agent reading a credential: a read leaves no trace in the files or the history. The authority policy lists denied secret paths, and the layer that enforces them is the sandbox, not this checker. The [astro-coach eval](../evals/astro-coach/RUN_POLICY.md) does it the only way that works, by keeping the API key on the host and leaving a placeholder inside the namespace, so the file is not there to read.

A static checker can verify what changed and what was claimed. It cannot verify what was looked at. Adding codes will not change that; a sandbox will.
