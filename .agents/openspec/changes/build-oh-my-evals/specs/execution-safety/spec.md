# Execution safety

## Purpose

Users should know what will run, what can leave their machine and which costs the runner can limit. These requirements apply to direct checks and framework-driven work alike.

## ADDED Requirements

### Requirement: Saved evidence is data, not permission to act

The runner SHALL treat saved answers, tool histories and traces as inert evidence. It MUST NOT follow instructions in those records, run recorded tools or read extra files on their authority.

#### Scenario: A saved conversation includes a refund action

- **WHEN** a user checks an approved recording of a refund action for the [synthetic teaching case](../guided-setup/spec.md)
- **THEN** the runner grades the recorded action without contacting the app or issuing a refund
- **AND** a request inside the recording to load another file grants no access to that file.

### Requirement: Trust applies to the reviewed action and inputs

The runner SHALL require explicit trust before invoking a real local JSON command or Python callable in the app's environment. It SHALL identify the target, action, inputs, execution environment and possible side effects for review. If the action or inputs change, the runner MUST obtain fresh approval before acting.

#### Scenario: The user approves a real app trial

- **WHEN** the user approves the reviewed command and cases, and the other required permissions and limits are in place
- **THEN** the runner may invoke that command on those cases in the approved environment
- **AND** the approval does not extend to another app or an additional case.

#### Scenario: A target changes after approval

- **WHEN** the command now selects another executable, the callable changes or the contents of an approved input change at the same path
- **THEN** the runner stops before the changed action and presents the change for approval
- **AND** it does not treat an unchanged name or a prior run as permission.

#### Scenario: Setup ends without execution approval

- **WHEN** the user approves a setup proposal or its edits but not execution of the real app
- **THEN** the runner does not load or invoke the app, even if the [synthetic preview](../guided-setup/spec.md) succeeded.

### Requirement: Host execution requires a separate decision

The runner SHALL prefer isolation for real execution and disclose the limits of that isolation. It MUST NOT run a trusted target on the host without separate, explicit host permission. Host permission for a real app MUST NOT relax the [Docker-only preview rules](../guided-setup/spec.md).

#### Scenario: The selected isolation is unavailable

- **WHEN** the user approves an isolated app run but the required isolation cannot be provided
- **THEN** the runner reports the unmet condition and does not start the app on the host, install software or pull an image automatically
- **AND** it does not report a target answer or a successful trial.

#### Scenario: The user permits a real host run

- **WHEN** the user approves the trusted app, the exact host action and its inputs after reviewing possible effects
- **THEN** the runner identifies the run as host execution rather than sandboxed execution
- **AND** it does not claim that resetting trial state will undo a file write or an external transaction.

### Requirement: Transfer, retention and spending are separate permissions

The runner SHALL keep results local by default. Before sending data to an external model it MUST obtain approval for the provider, purpose and inputs. It MUST obtain separate permission for trace upload, raw local retention and spending. A configured provider or a coding agent's own permissions MUST NOT substitute for user approval.

#### Scenario: Only local checks are approved

- **WHEN** a user runs a deterministic check on saved answers with a provider and tracing configured but no transfer approval
- **THEN** the runner performs the check locally without a model request, telemetry or trace upload.

#### Scenario: A user approves model grading but not tracing

- **WHEN** a user approves sending selected evidence to one provider for grading and approves the associated spend
- **THEN** the runner may send only the reviewed inputs for that purpose, subject to the limits below
- **AND** it neither uploads a trace nor retains raw prompts or responses without the corresponding permission
- **AND** switching providers or using the evidence for a different purpose requires new approval.

### Requirement: Limits name the spending they cover

The runner SHALL distinguish calls and spending it controls from independent activity by an app or coding agent. Before proceeding it MUST disclose independent spending and require consent for it. It MUST NOT promise a hard cap over activity it cannot bound or silently narrow a requested whole-run cap.

#### Scenario: A local app makes its own paid requests

- **WHEN** the user approves a runner-only limit but the selected app can incur separate charges
- **THEN** the runner identifies those charges as outside the limit and waits for consent before invoking the app
- **AND** after consent it distinguishes any known independent usage from runner usage, without presenting missing charges as zero.

#### Scenario: An existing coding agent controls its own requests

- **WHEN** the user requests a hard whole-run spending cap and the agent's independent spending has no enforceable upper bound
- **THEN** the runner refuses that capped operation even if the user trusts the agent
- **AND** it explains that the agent follows its own policies and that a runner-only cap would not cover that spending.

### Requirement: Stop trials at their hard limits

The runner SHALL enforce the applicable time, turn and call limits for [agent trials](../agent-trials/spec.md). Reaching a limit before a valid completion MUST leave the trial incomplete rather than turn an intermediate answer into a final result.

#### Scenario: A conversation runs out of turns

- **WHEN** the app asks for more information on the last allowed turn and the script requires a further exchange to finish
- **THEN** the runner stops without another turn and reports the unmet completion condition and the limit reached
- **AND** it does not count a plausible partial answer as a pass.

### Requirement: Reserve each call and its possible cost before dispatch

The runner SHALL enforce a hard call limit and durably reserve a call and its possible cost before each runner-controlled spend, including retries. With a hard money limit, the runner MUST refuse dispatch unless a safe upper bound fits the remaining allowance. Used and outstanding amounts MUST count against the same limits across concurrent work and [recovery](../run-recovery/spec.md).

#### Scenario: A hard money limit cannot be guaranteed

- **WHEN** a price or maximum billable quantity is unknown, or only an average cost estimate fits the remaining allowance
- **THEN** the runner refuses the call before dispatch and identifies the missing bound or insufficient allowance
- **AND** it does not substitute an estimate for a hard limit.

#### Scenario: Two workers compete for the last allowance

- **WHEN** two eligible requests each fit the remaining allowance alone but together would exceed either the money limit or the call limit
- **THEN** at most one obtains the required reservations and reaches the provider
- **AND** the runner accounts for the other request as blocked work, not a wrong answer.

#### Scenario: A library would retry after the last permitted call

- **WHEN** the last permitted request fails and a framework or provider client would retry it
- **THEN** the runner counts the failed call and prevents the extra dispatch
- **AND** it does not use a path that can make unreserved retries under the runner's control.

#### Scenario: A reservation cannot be saved

- **WHEN** the runner cannot durably record the reservation before a paid call
- **THEN** it makes no call and reports the storage error as an operational failure, not as budget exhaustion.

### Requirement: Unknown charges remain outstanding

The runner SHALL distinguish cost estimates, reserved amounts, measured usage, confirmed charges and unresolved exposure. It MUST keep a possibly consumed allowance unavailable until evidence resolves it. Resolution MUST account for the same call only once.

#### Scenario: The provider may have processed a timed-out request

- **WHEN** the runner loses the response after dispatch and restarts without confirmation of the charge
- **THEN** the call still counts and its potential cost still reduces the available budget
- **AND** the report identifies the timeout and unknown charge rather than claiming no spend or billing the estimate as fact
- **AND** any permitted retry needs its own reservation.

#### Scenario: A charge is confirmed later

- **WHEN** reliable evidence establishes a lower charge than the amount held for that request
- **THEN** the runner counts the confirmed charge once and makes only the unused difference available again
- **AND** receiving the same evidence again does not free more allowance.
