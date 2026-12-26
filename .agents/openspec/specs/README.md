# Spec map

There are no shipped Oh My Evals capabilities and no main `spec.md` files yet. The twelve links below are deltas for `build-oh-my-evals`. They specify planned behavior, not guarantees about running software.

Start with the [proposal](../changes/build-oh-my-evals/proposal.md) for scope and exclusions, then read the [design](../changes/build-oh-my-evals/design.md) for decisions and open questions. The [task list](../changes/build-oh-my-evals/tasks.md) records the delivery order and required evidence. The [project rules](../../rules/project.md#check-the-plan) explain how to check these artifacts with OpenSpec.

| Planned delta | What it covers |
| --- | --- |
| [`local-runner`](../changes/build-oh-my-evals/specs/local-runner/spec.md) | Local installation, execution paths, CLI outcomes, and automation. |
| [`suite-contracts`](../changes/build-oh-my-evals/specs/suite-contracts/spec.md) | Suite authoring, shared formats, strict validation, and compatibility. |
| [`guided-setup`](../changes/build-oh-my-evals/specs/guided-setup/spec.md) | The model-free tutorial, agent-assisted setup, safe previews, and approved edits. |
| [`check-challenges`](../changes/build-oh-my-evals/specs/check-challenges/spec.md) | Controlled examples that show what a specific check catches. |
| [`execution-safety`](../changes/build-oh-my-evals/specs/execution-safety/spec.md) | Authorization, trusted execution, side effects, privacy, and spending limits. |
| [`run-recovery`](../changes/build-oh-my-evals/specs/run-recovery/spec.md) | Trial accounting, interrupted work, evidence retention, and replay limits. |
| [`judgment`](../changes/build-oh-my-evals/specs/judgment/spec.md) | Grader calibration, sources of judgment, and disagreements. |
| [`agent-trials`](../changes/build-oh-my-evals/specs/agent-trials/spec.md) | Tool paths, scripted branching conversations, and trial isolation. |
| [`change-analysis`](../changes/build-oh-my-evals/specs/change-analysis/spec.md) | Evidence-backed explanations, comparisons, and lost protection. |
| [`team-workflows`](../changes/build-oh-my-evals/specs/team-workflows/spec.md) | Checked-out data-only Git packs, CI, and redacted cross-repo reports. |
| [`baseline-bridge`](../changes/build-oh-my-evals/specs/baseline-bridge/spec.md) | Optional use of the unchanged checker on supported evidence, with its decision kept separate. |
| [`product-validation`](../changes/build-oh-my-evals/specs/product-validation/spec.md) | The usability pilot, matched tests of agent assistance, and release evidence. |

See the [design](../changes/build-oh-my-evals/design.md) for deferred work, including the separate future `evals-ui` and model-driven simulated users. The roadmap tracks outcomes and dependencies, not a second set of requirements.
