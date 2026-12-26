# Design: Oh My Evals

## Context

A passing result alone cannot tell a developer whether the app answered correctly, the check missed a mistake, or the runner skipped work. The proposed runner will keep the **intended protection**, the **work actually done** and the **judgments about that work** distinct. The guided CLI, a coding agent and a team's CI will use the same evidence to answer those questions.

This is a plan, not a shipped system. The [proposal](proposal.md) sets scope. The linked capability specifications define observable behavior. The [delivery tasks](tasks.md) identify the evidence needed to close each stage. Roadmap issues track outcomes and dependencies, not another copy of the contracts.

| Term | Meaning in the plan |
| --- | --- |
| Expectation | A stable, named behavior the user wants to protect or inspect. |
| Case | An example linked to the expectations and graders that apply to it. |
| Trial | One planned evaluation of a case, including a whole conversation when applicable. |
| Attempt | One try at a trial. A retry is a new attempt, not another planned trial. |
| Judgment | What a particular grader or reviewer concluded from the available evidence. |
| Reference | The comparison point the user chose, not an automatically promoted result. |

## Goals / Non-Goals

- **Goals:** Help a first-time user build a repeatable check on their own project, expose a false pass, explain a failure and detect lost protection. Connect these outcomes in one model-free tutorial, but let experienced users start at any step.
- **Goals:** Support apps in their own environments, bounded agent trials and team comparisons without requiring a hosted account or a particular app framework.
- **Non-goals:** Do not build a domain-specific reviewer, public runner SDK, executable plugin system, live UI or hosted control plane. Do not automatically repair checks, promote a reference or turn the runner's quality findings into a release gate.

## Decisions

### Share contracts, not an application runtime

Plan one isolated Python 3.11+ installation through `uv tool install oh-my-evals`. The distribution and command share the name `oh-my-evals`. Load the full installation's dependencies only as needed. Separate feature installations would make a beginner choose a stack before seeing a useful result. Lazy loading can reduce startup work, but cannot remove download or disk costs.

The [local runner](specs/local-runner/spec.md) will expose the CLI, JSON report, suite format and target protocol as stable interfaces. An app can supply saved answers or communicate through a trusted local JSON command. A trusted Python callable will run in the app's environment, not force its dependencies into the runner. This keeps app integration independent of the runner's internal Python interfaces.

[Suite contracts](specs/suite-contracts/spec.md) will have one authority: TypeSpec. At build time, generate JSON Schema, then strict Pydantic v2 models and check their agreement. Use Pydantic v2 for internal state and intermediate objects too. Reuse a shared model wherever the meaning is identical; introduce a private model only for distinct state. Handwritten copies in the CLI, reports, targets, prompts, skills, evaluation harnesses or a future UI could silently accept different inputs. Check the same valid and invalid examples across consumers, including version changes.

### Keep one evaluation policy across execution paths

The local LangChain stack is the default for orchestration, with OpenEvals and AgentEvals for the jobs they support. Use LangGraph for stateful flows only. Simple checks and saved comparisons take a direct path. Forcing every saved answer through a graph would add work without supplying new evidence. After setup, local saved checks need no Node, Docker, LangSmith, network, telemetry or model.

The paths differ in how they obtain evidence, not in who decides what it means:

1. **Define the work.** Validate the suite and its inputs. Link each expectation's purpose and required or diagnostic role to its cases and graders. Keep the original planned trials as the basis for counts, even if execution stops early.
2. **Collect evidence.** Read inert saved outputs or run an approved target. For [agent trials](specs/agent-trials/spec.md), start with fresh state and follow scripted branches. Record the observed tool path and whether the conversation reached a valid end. Exhausting a turn, time or call limit is not completion.
3. **Judge the evidence.** Preserve deterministic checks, human decisions and opt-in model judgments separately. Apply a resolution rule only if approved in advance; otherwise expose unresolved disagreements. [Judgment](specs/judgment/spec.md) covers separate scorer calibration so a grader's blind spot is not mistaken for an app improvement.
4. **Explain the difference.** Compare the intended plan and observed results against the chosen reference. Name the variable under comparison and hold other inputs, context, scoring conditions and budgets fixed. Report changed conditions rather than attributing their effects to the app. [Change analysis](specs/change-analysis/spec.md) follows individual findings and protections, not just a net score.

A wrong answer can be a successfully completed evaluation. Invalid inputs, incomplete work and operational errors have distinct non-success outcomes. Show the source of an error, missing work, budget stops and pending review separately. Derive the human view and JSON report from the same decisions so automation cannot mistake a missing judgment for a pass.

**Synthetic example: a refund amount.** In the [check challenge](specs/check-challenges/spec.md), the item costs USD 40 and shipping of USD 5 is non-refundable. The chosen reference check accepts a differently worded answer of USD 40 and rejects USD 45 because the amount is wrong. An unrelated format error would not demonstrate that protection.

Change only a copy to check whether an amount is present. Both answers now pass. The report can show that the check lost protection, not that the app improved. An unchanged copy should still reject USD 45. If the check could not run, neither conclusion follows.

### Separate permission to inspect, change, execute and spend

[Guided setup](specs/guided-setup/spec.md) and agent-assisted setup will produce proposals, not standing permission. Bind each approval to the reviewed action and inputs. If either changes, ask again before acting. An existing coding agent still follows its own policies; the runner cannot grant or revoke that agent's independent access.

| Boundary | What approval covers | What it does not cover |
| --- | --- | --- |
| Inspection | Read only the paths the user selected. | Extra discovery, project execution or edits. |
| Synthetic preview | Try the proposed harness on synthetic data in isolated Docker before showing the changes. | Project mounts or code, readable secrets, network access, host writes, automatic pulls or a host fallback. |
| Apply changes | Show the exact changes and apply only the files the user approved. | Silent installs, overwrites, hooks or CI changes. |
| Real execution | Run the reviewed trusted target, preferably in isolation. | Host execution without separate approval, or permission inferred from a preview. |
| External use | Approve spending and data transfer separately, with a named model provider and purpose when applicable. | Trace upload, raw retention or other purposes by implication. |

If isolation is unavailable, label the preview untested. Even a successful preview says nothing about the actual app. This is why the first journey needs both a real trusted command and a real coding-agent setup path before the pilot, without making either a prerequisite for saved inputs.

### Make recovery and spending depend on the same durable facts

Private SQLite will be the only durable authority for the run, including attempts, decisions and budget reservations. Persistent LangGraph checkpoints will support diagnosis under explicit retention controls. A checkpoint cannot establish that an external action finished, authorize replay or override SQLite. A report is a view of the run, not a second recovery store.

- **Before a possible spend:** Durably reserve the call and cost, including for retries. Enforce the hard call limit. Under a hard money limit, refuse the call unless a safe upper bound fits. An estimate is not a charge.
- **After an interruption:** A target may have acted even if the runner never received a response. Keep unknown exposure reserved until resolved. Reuse only completed trials with matching inputs and rules. Review possible side effects before retrying an interrupted trial with fresh state and a new attempt identity. Show every attempt; never select the best one silently.
- **Outside the runner:** Disclose independent app or agent spending and obtain consent. A runner limit cannot bound that spending. Refuse a purported whole-run cap when outside spending is unbounded.

[Execution safety](specs/execution-safety/spec.md) defines permission and limit checks. [Run recovery](specs/run-recovery/spec.md) defines how those decisions survive interruption. Keeping minimal IDs, versions, decisions, timing, usage and protected evidence references limits disclosure. Raw prompts, responses and traces require opt-in, including in checkpoints. Show omissions and replay limits rather than promising exact reproduction from partial records.

### Exchange reviewed data, not private state

For [team workflows](specs/team-workflows/spec.md), the user or CI checks out data-only Git packs. Validate the version, pin, digest and conflicts before using them. A checkout is neither authorization to execute code nor proof that two runs used the same rules. Exchange versioned, redacted JSON snapshots for cross-repository comparisons and a future separate `evals-ui`. Sharing the private database would couple readers to migrations and expose more than the report needs.

The optional [baseline bridge](specs/baseline-bridge/spec.md) is a separate evidence path. Use the pinned, unchanged checker only on exact reviewed, genuine and complete supported inputs: native Promptfoo 0.125.1 JSON or unwrapped single-turn DeepEval 4.3.3 evidence with the required trusted independent collector receipt. Keep its decision and exit status separate from the runner's. Do not launch either framework or convert runner results into apparent upstream evidence. Other runs use the runner's own comparison format.

## Risks / Trade-offs

- **A small tutorial can hide integration failures.** First establish the shared contracts, direct path and durable accounting. Then prove the connected journey, real integrations and safety boundaries before a private pilot. Count unfinished participants. The target of at least 4 of 5 first-time users succeeding unaided on their own projects measures usability only.
- **The full installation may cost more than it helps.** Measure download size, installed disk, setup, cold first run and repeat timing before choosing limits. A fast repeat run does not answer the installation question.
- **More automation can make comparisons less credible.** Expand to callables, grading, trajectories and scripted conversations after the pilot. Treat single runs as observations, not statistical evidence. Defer model-driven users until matched evidence shows additional defects beyond scripts. Evaluate coding-agent setup separately against guided setup. If it misses the preselected benefit or fails either quality condition, keep it experimental or cut it without blocking the model-free route.
- **More integration can expand trust without improving results.** Add team workflows and prove the optional bridge on genuine evidence before stable release. Reconsider built-in pack fetching and caching only if repeated checkout friction warrants it. Do not infer wider compatibility from the two supported formats.

## Open Questions

These choices require owner decisions or evidence; none is a result of this plan.

- **Before implementation:** Which tasks may begin? The command name is fixed, but exact subcommands and schema shapes are not.
- **After the private pilot:** What work does the owner authorize next in light of the observed results? Report a missed usability target as such. Completing the study does not automatically unlock the next stage.
- **Before matched setup trials:** Which benefit criterion will apply: at least 30% lower median time including review and fixes, or at least 25% more independently confirmed distinct mistakes at equal time? Neither permits worse accuracy or extra false alarms. A zero reference denominator cannot establish relative gain.
- **Before accepting a candidate:** What measured limits, exact versions and contents will the owner accept? Review the [product validation](specs/product-validation/spec.md) evidence for the actual package and shipped combinations on Linux, macOS and native Windows, including safety, migrations, contract parity and real compatibility evidence.
- **Before publication:** Has the owner separately authorized publishing that exact candidate? Planning, implementation approval and candidate acceptance do not grant publication permission.
