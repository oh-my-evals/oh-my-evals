# Tasks

These are future delivery tasks, not permission to implement. Obtain owner approval for the change, task scope and concrete contracts before starting the affected work. Return changed scope or contracts for review. Apply the safety rules before exercising any real action, not just at pilot review. Each task needs the evidence after the semicolon. Candidate acceptance does not authorize publication.

## 1. Foundation

### Contracts and packaging

[Suite contracts](specs/suite-contracts/spec.md) · [Local runner](specs/local-runner/spec.md) · [Design decisions](design.md)

- [ ] 1.1 Obtain and document owner approval for the CLI, suite, target and JSON report contracts; verify the decision covers exact subcommands, schemas, supported versions, exit values and precedence for mixed failures before implementing them.
- [ ] 1.2 Generate JSON Schema from TypeSpec and checked strict Pydantic v2 models from that schema at build time; verify valid round trips, invalid types, lost constraints and stale output against the same examples.
- [ ] 1.3 Use Pydantic v2 for internal and intermediate state, reusing shared models unchanged; verify the same target result keeps its meaning through grading and reporting and that private state does not weaken validation.
- [ ] 1.4 Support inline YAML and JSON Lines with stable expectation, case and grader links; verify equivalent and reordered cases agree, while a bad later line, duplicate identity, broken link or unsupported version stops the whole input before execution.
- [ ] 1.5 Package and document one isolated, lazily loaded Python 3.11+ installation of `oh-my-evals` through uv; verify the command works outside an app without build tools, leaves its dependencies alone and neither installs nor shadows `ome`.

### Local execution and recovery

[Local runner](specs/local-runner/spec.md) · [Run recovery](specs/run-recovery/spec.md) · [Execution safety](specs/execution-safety/spec.md)

- [ ] 1.6 Record the original plan, repetitions, approvals, attempts, decisions and allowances in private SQLite before relying on them; verify a restart preserves all planned work and an unreadable record cannot restore authority from a report.
- [ ] 1.7 Run deterministic saved checks directly and compare retained results offline; verify repeatable decisions without a graph, app, model, network, telemetry, LangSmith, Node or Docker, and no execution or extra reads from saved content.
- [ ] 1.8 Report the same evidence through the direct CLI and versioned JSON; verify quality-only findings remain advisory and invalid input, incomplete work and operational errors have distinct nonzero outcomes with every mixed cause visible.
- [ ] 1.9 Limit default retention to permitted metadata and protected references; verify raw prompts, answers and traces stay out of records, logs and errors without opt-in, and expired evidence produces explicit inspection and replay limits.
- [ ] 1.10 Support explicit resume and reviewed retries; verify matching completed trials make no new calls, changed or unverifiable conditions prevent reuse, and interrupted work needs side-effect review and approval for a fresh attempt.
- [ ] 1.11 Document repeat, resume and recovery using saved examples; verify a reader can distinguish two planned repetitions from two attempts at one trial and account for an interruption without losing a prior failure or usage.
- [ ] 1.12 Establish LangChain as the default local orchestration stack alongside the direct path; verify a deterministic check produces the same judgment and evidence through both paths without requiring orchestration for saved inputs.

## 2. First complete journey

### Guided checks and challenges

[Guided setup](specs/guided-setup/spec.md) · [Check challenges](specs/check-challenges/spec.md) · [Change analysis](specs/change-analysis/spec.md)

- [ ] 2.1 Teach setup, challenge, explanation and lost protection through the synthetic refund lesson; verify each outcome also works independently on user-supplied saved data without completing the lesson.
- [ ] 2.2 Let users inspect, correct and confirm a proposed expectation, its role, links, reference and examples; verify rejecting a draft leaves it unapproved and the direct CLI can repeat the confirmed project check.
- [ ] 2.3 Challenge the actual selected check on the approved pair under normal grading conditions; verify the valid alternative passes and the mistake fails for the intended reason, not because of a label, diagnostic check or unrelated error.
- [ ] 2.4 Compare the chosen reference with an unchanged check and a weakened copy; verify the copy actually ran and accepted the same mistake, the original stayed intact and an existing false pass is not reported as a new loss.
- [ ] 2.5 Explain each decision from permitted evidence and suggest what to inspect; verify false alarms, wrong or unknown reasons, unavailable checks and grader failures remain distinct without reconstructing missing answers or claiming a cause.
- [ ] 2.6 Write manual guided and direct instructions for all four outcomes; verify a reader without an agent can select a non-latest reference, repeat a check and interpret a comparison with missing evidence.

### Real command and agent setup

[Local runner](specs/local-runner/spec.md) · [Guided setup](specs/guided-setup/spec.md) · [Execution safety](specs/execution-safety/spec.md)

- [ ] 2.7 Limit setup reads to approved paths and purposes; verify a linked file outside scope stays unread, declining more access allows manual input and neither action grants write or execution rights.
- [ ] 2.8 Review the real target, inputs, environment and possible effects separately from setup; verify changed contents at the same path require new approval and unavailable isolation never implies host permission.
- [ ] 2.9 Connect a trusted local JSON command in the app's own environment through the target contract; verify a valid wrong answer gets graded while a crash, malformed response or mismatched result cannot supply another trial's judgment.
- [ ] 2.10 Support a real coding agent starting from a free-form request using canonical `.agents` guidance, `AGENTS.md` and the `CLAUDE.md` pointer; verify it proposes cases and integration from approved inputs and reads CLI results and errors through JSON, with a manual fallback.
- [ ] 2.11 Offer an approved synthetic-only Docker harness preview before showing file changes; verify success identifies what remains untested, a broken harness identifies the failed step and a declined or unavailable preview allows manual review without execution.
- [ ] 2.12 Show exact changes and apply only the files approved against current inputs; verify partial approval, refusal, a changed destination and a stale preview never cause silent overwrites, installs, hooks or CI edits.

### Safety before the pilot

[Execution safety](specs/execution-safety/spec.md) · [Run recovery](specs/run-recovery/spec.md) · [Pilot prerequisites](specs/product-validation/spec.md)

- [ ] 2.13 Document and enforce separate permissions for real execution, host use, provider and purpose, transferred inputs, spend, trace upload and raw retention; verify denying one or changing its scope prevents that action even with configured credentials or agent permissions.
- [ ] 2.14 Distinguish runner limits from independent app and agent policies and charges; verify outside spend needs consent, unknown charges are not zero and a requested whole-run cap is refused when outside spending cannot be bounded.
- [ ] 2.15 Durably reserve each runner-controlled call and possible cost before dispatch, including retries; verify competing requests cannot both consume the last allowance and failed storage or an unsafe upper bound under a hard money cap prevents dispatch.
- [ ] 2.16 Preserve unresolved exposure across timeout and restart; verify estimates, reservations, usage and confirmed charges remain distinct, a retry needs a new reservation and duplicate confirmation never releases funds twice.
- [ ] 2.17 Demonstrate an actual isolated preview and the refusal paths; verify no project mounts, code, real data, readable secrets, network or host writes reach the preview and missing isolation causes no pull, install or host fallback.
- [ ] 2.18 Collect end-to-end evidence before opening the pilot; verify the connected and independent saved journeys, challenge controls, real command, real agent-assisted setup and permission refusals all ran as intended. A proposed edit or skipped preview alone is insufficient.

## 3. Private pilot

### Usability study

[Product validation](specs/product-validation/spec.md) · [Guided setup](specs/guided-setup/spec.md)

- [ ] 3.1 Document the unaided task and observe five assigned first-time users starting from clean installations on their own projects; verify every assignment records stalls, assistance, retries, corrections and stopping points, including unfinished work.
- [ ] 3.2 Assess the pilot against the target of at least four of five unaided successes; verify each credited user repeated a check that accepted the approved alternative and rejected the mistake for the intended reason. Report usability only, not demand or agent benefit.

### Performance baseline

[Installation](specs/local-runner/spec.md) · [Measurement criteria](specs/product-validation/spec.md)

- [ ] 3.3 Measure the full download including dependencies, installed disk use, setup, cold first run and repeat run; verify the record identifies package, platform, environment, workload, units and timing boundaries for each observation.
- [ ] 3.4 Present the costs alongside demonstrated user outcomes for owner selection of acceptable limits; verify the decision distinguishes measurements from limits and leaves missing data or undecided limits unaccepted.
- [ ] 3.5 Return the pilot outcome to the owner before expanding scope; record whether the target was met and what the owner authorizes next. If it was missed, do not treat the end of the study as a pass or as permission to proceed.

## 4. Evaluation capabilities

### Targets and judgments

[Local runner](specs/local-runner/spec.md) · [Judgment](specs/judgment/spec.md) · [Execution safety](specs/execution-safety/spec.md)

- [ ] 4.1 Add a trusted Python callable in the app's own environment; verify it uses an app-only dependency without importing app code into the runner and cannot run after an unapproved target or input change.
- [ ] 4.2 Extend grading with OpenEvals and AgentEvals where supported; verify adapters preserve the shared judgment and evidence rules, with no fresh allowance or unreserved framework retry.
- [ ] 4.3 Preserve deterministic, human and opt-in model judgments by source and attempt; verify target approval does not authorize model grading, and a grader timeout or pending review cannot erase another judgment.
- [ ] 4.4 Apply only an applicable resolution rule approved in advance; verify covered conflicts show the rule and both originals while uncovered disagreements stay unresolved, regardless of order or majority.
- [ ] 4.5 Document and calibrate graders separately on correct, wrong, paraphrased, duplicate and plausible false-alarm cases; verify each expected and observed decision, gap and scoring condition is visible and prior calibration does not cover a changed scorer.

### Trajectories and scripted conversations

[Agent trials](specs/agent-trials/spec.md) · [Run recovery](specs/run-recovery/spec.md) · [Execution safety](specs/execution-safety/spec.md)

- [ ] 4.6 Judge final answers, tool use and observed action order separately; verify permitted alternative orders pass, a correct answer cannot hide a path violation and missing actions remain unknown without tool replay.
- [ ] 4.7 Use LangGraph for stateful scripted branches and document valid endings; verify clarification and refusal follow the observed branch, cancellation can complete, unreachable endings invalidate the script and a missing continuation leaves work incomplete.
- [ ] 4.8 Reset conversation and tool state for each trial and fresh attempt; verify selections, approvals and simulated changes do not carry over, and a possible external effect still requires review before retry.
- [ ] 4.9 Enforce hard time, turn and call bounds across branches and retries; verify each limit stops further progress without accepting a partial answer or claiming an independent action was reversed.
- [ ] 4.10 Persist diagnostic LangGraph checkpoints under explicit retention controls; verify restart, expiry, deletion and a checkpoint ahead of SQLite disclose diagnostic gaps without leaking raw data or changing completion, permissions, replay or spending.

Keep simulated users scripted for stable release. Only matched evidence of additional confirmed defects beyond scripts warrants reconsidering model-driven users.

### Comparison and agent benefit

[Change analysis](specs/change-analysis/spec.md) · [Matched evaluation](specs/product-validation/spec.md)

- [ ] 4.11 Compare the selected reference and candidate with one declared variable; verify target changes and grader changes lead to distinct explanations and drift in inputs, context, scoring, trials or budgets limits attribution.
- [ ] 4.12 Show item-level gains, losses, retained findings and established severity; verify equal totals can hide a loss and duplicates, false alarms, unresolved claims and operational errors do not count as confirmed gains.
- [ ] 4.13 Compare planned protection with actual work and document how to read repeated results; verify missing checks, changed roles, fewer trials and weaker scoring are distinct from demonstrated misses, with all attempts visible and no statistical claim or automatic promotion.
- [ ] 4.14 Before matched trials, obtain owner agreement on one criterion: at least 30% lower median time including review, corrections and retries, or at least 25% more confirmed distinct mistakes at equal time; verify the chosen measure, assessment rules, tasks, context and budgets are fixed in advance.
- [ ] 4.15 Run real assisted and guided setup in both orders on matched tasks with hidden variants; verify independent human reviewers use the same reference, neither route sees hidden answers and all assignments retain failures, retries, observed time and unresolved work.
- [ ] 4.16 Assess the preselected gain against the guided denominator and document both quality safeguards; verify a zero or unknown denominator, finishers-only median, worse accuracy, extra false alarms or insufficient evidence cannot qualify. Record experimental status or removal if unproven without blocking model-free delivery.

## 5. Team workflows

### Shared packs and CI

[Team workflows](specs/team-workflows/spec.md) · [Suite contracts](specs/suite-contracts/spec.md) · [Local runner](specs/local-runner/spec.md)

- [ ] 5.1 Read data-only packs from approved user or CI checkouts and record version, immutable revision and reviewed digest; verify each independently and reject missing, unsupported or changed content without fetching, modifying or substituting a checkout.
- [ ] 5.2 Validate packs and the suite together before execution; verify conflicting roles or thresholds identify both sources in either load order and even a valid pin cannot authorize executable content, extra access, transfers or spending.
- [ ] 5.3 Document and exercise caller-managed noninteractive CI; verify local and CI reports agree on identical inputs, missing permission stops without a prompt, and advisory losses remain distinct from non-success outcomes without installing workflows or promoting references.

Leave fetching and caching to the caller. Repeated checkout friction is evidence for reconsideration, not approval to add either feature.

### Portable reports

[Team workflows](specs/team-workflows/spec.md) · [Change analysis](specs/change-analysis/spec.md) · [Run recovery](specs/run-recovery/spec.md)

- [ ] 5.4 Export an explicitly shared, versioned JSON snapshot and document its use without a live runner or database; verify a separate repository can inspect permitted identities, versions, plan, outcomes, errors, usage and omissions without the source checkout or a UI.
- [ ] 5.5 Redact the snapshot independently of local retention; verify sensitive identifiers and errors, raw evidence, credentials, local paths, private links, checkpoints and database contents stay out and nothing uploads automatically.
- [ ] 5.6 Compare supported snapshots by stable identity; verify reordered items align, malformed or unsupported versions fail, and changed packs or redacted conditions can prevent a matched conclusion even when both reports are readable.

### Independent checker integration

[Baseline bridge](specs/baseline-bridge/spec.md) · [Execution safety](specs/execution-safety/spec.md) · [Release evidence](specs/product-validation/spec.md)

- [ ] 5.7 Document and protect the approved unchanged checker, offline invocation, expected treatment, working directory, environment, controls and output channel; verify the candidate cannot replace them, changed approvals stop execution and ordinary runs need no checker.
- [ ] 5.8 Bind the reviewed manifest, policy, trust record, reference and independent approvals; verify candidate-supplied controls, stale exceptions and matching digests without review cannot authorize a comparison.
- [ ] 5.9 Require protected independent receipts for both exports and the current expected collection; verify altered bytes, wrong treatment, missing diagnostic proofs and ambiguous receipts fail, and confirmed scorer throws remain distinguishable from judged failures.
- [ ] 5.10 Pass genuine complete Promptfoo 0.125.1 native JSON and unwrapped single-turn DeepEval 4.3.3 pairs unchanged; verify original bytes, individual verdicts and gaps reach the checker without conversion, framework launch or inferred grades from partial, wrapped or unsupported inputs.
- [ ] 5.11 Preserve the checker decision, declared exit and observed exit independently of runner status; verify parity with direct checks for both profiles and mixed findings, and reject missing, malformed or contradictory output without fabricating a verdict or echoing untrusted text.

## 6. Release readiness

### Packaged compatibility matrix

[Product validation](specs/product-validation/spec.md) · [Contract parity](specs/suite-contracts/spec.md) · [Recovery](specs/run-recovery/spec.md) · [Baseline bridge](specs/baseline-bridge/spec.md)

- [ ] 6.1 Identify the exact packaged candidate and proposed combinations on Linux, macOS and native Windows; verify each matrix entry names the package, platform, Python, dependency and integration versions, exercised behavior, outcome and gaps.
- [ ] 6.2 Exercise each proposed combination from a clean installation using the manuals; verify CLI and JSON outcomes, offline saved checks, the complete first journey, real targets, any included agent workflow, grading, scripted trials and comparisons against the installed package.
- [ ] 6.3 Exercise supported upgrades, migrations and contract parity across the shipped consumers, including prompts, skills and harnesses; verify earlier failures, incomplete trials, approvals, reservations and evidence limits survive, and unsupported versions never silently convert.
- [ ] 6.4 Exercise allowed and refused actions on each combination; verify isolation with and without Docker, consent changes, privacy, retention, concurrent reservations, retry limits and recovery after interruption using observable effects and recorded outcomes.
- [ ] 6.5 Exercise packs, CI, redacted cross-repository reports and the pinned checker on the packaged candidate; verify genuine independently attested evidence for both supported profiles, negative controls and separate decision and exit records. Synthetic exports cannot qualify.

### Candidate review

[Acceptance criteria](specs/product-validation/spec.md) · [Open decisions](design.md)

- [ ] 6.6 Compare full candidate measurements with owner-selected limits and assemble the review evidence; verify usability, assisted-route disposition, manuals, tested scope and matrix gaps match the proposed contents without borrowing results from another build or platform.
- [ ] 6.7 Obtain explicit owner acceptance of the exact candidate, versions, contents, measured limits and supporting evidence before claiming readiness; verify changed contents or versions return for fresh evidence and review and that the record grants no publication permission.
