# Run recovery and evidence retention

## Purpose

Users should see what happened to every planned trial, even after an interruption. Recovery must preserve prior decisions and spending without silently repeating work or retaining private content.

## ADDED Requirements

### Requirement: SQLite is the sole durable run authority

The runner SHALL use private local SQLite records as the sole durable authority for the original plan, trials, attempts, decisions, approvals and budget accounting. A report, evidence file or LangGraph checkpoint MUST NOT independently establish completion, grant permission or restore an allowance.

#### Scenario: A checkpoint is ahead of the run record

- **WHEN** a stateful trial has a checkpoint showing its final step but SQLite records an unfinished attempt
- **THEN** the runner shows the unfinished attempt and preserves its outstanding reservations
- **AND** it neither marks the trial complete nor continues from the checkpoint.

#### Scenario: The run record is unavailable

- **WHEN** the runner cannot read the authoritative run state during resume but a prior report is available
- **THEN** it reports an operational error and does not resume, recreate a fresh budget or infer permission from the report.

### Requirement: Count work against the original plan

The runner SHALL record the planned trials before execution, including each requested repetition. A trial is one planned evaluation; an attempt is one effort to perform it. Reports MUST keep the original trial count and distinguish observed quality outcomes, operational errors by source, missing work, budget stops and pending human review. A retry MUST NOT add a planned trial.

#### Scenario: A run stops with mixed outcomes

- **WHEN** five trials were planned and one produced a wrong answer, one had an app error, one awaits human review, one was blocked by the call limit and one never started
- **THEN** the report accounts for all five against the original five and identifies each reason separately
- **AND** it does not grade the app error, pending review or absent answers as correct or incorrect.

#### Scenario: The same case has two planned repetitions

- **WHEN** the first repetition finishes and the second stops before returning an answer
- **THEN** the report shows one finished trial out of two, not a completed case covering both trials
- **AND** resuming the run cannot drop the unfinished repetition from the planned count.

### Requirement: Preserve the history of all attempts

The runner SHALL give each attempt a distinct identity linked to its planned trial and keep every attempt visible, including interruptions and failed retries. It MUST NOT silently select the best outcome, overwrite prior judgments or discard usage from unsuccessful attempts.

#### Scenario: A retry succeeds after an interruption

- **WHEN** a single planned trial finishes on a fresh second attempt after the first attempt timed out
- **THEN** the user sees one completed trial, two distinguishable attempts, the earlier timeout and accounting for both attempts
- **AND** the later answer does not turn the earlier timeout into a quality verdict or erase possible costs.

#### Scenario: Observations disagree

- **WHEN** one planned repetition passes and another fails the same expectation
- **THEN** both observations remain visible and the passing observation does not replace the failure
- **AND** the runner preserves the [judgments and review decisions](../judgment/spec.md) attached to each observation.

### Requirement: Resume reuses only matching completed trials

On an explicit resume, the runner SHALL reuse a completed trial only when it can establish that the original inputs and rules still match. Matching includes the target, case, context, applicable checks, grading conditions and limits. The runner MUST NOT silently rerun completed work, infer a match from a name alone or treat a recorded approval as permission for changed work.

#### Scenario: A completed trial rejected the answer

- **WHEN** a user resumes with the same inputs and rules after one completed trial found a mistake
- **THEN** the runner keeps that result without another target or grader call for the completed trial
- **AND** any remaining work is subject to the existing usage, outstanding reservations and applicable approvals.

#### Scenario: A rule changes under the same identifier

- **WHEN** the expectation identifier stays the same but the grading threshold changes
- **THEN** the runner identifies the mismatch and does not count the old decision as a result under the new rule
- **AND** it leaves the original record intact and does not execute the changed work without fresh approval.

#### Scenario: The runner cannot establish a match

- **WHEN** the evidence needed to verify that an input is unchanged is unavailable
- **THEN** the runner explains what it cannot verify and does not reuse or silently repeat the trial.

### Requirement: Interrupted work requires side-effect review

Before retrying an interrupted trial, the runner SHALL surface known and possible side effects for review, confirm permission for the retry and enforce the [execution and spending limits](../execution-safety/spec.md). A permitted retry MUST start a new attempt with fresh trial state, not continue a partial conversation or repeat an action silently.

#### Scenario: A tool may already have issued a refund

- **WHEN** a trusted test app stops responding after sending a request for the [synthetic refund case](../guided-setup/spec.md) and the effect has not been reviewed
- **THEN** the runner identifies the uncertain effect and does not send another request on resume
- **AND** it does not equate a missing receipt with proof that no refund occurred.

#### Scenario: A retry is safe and authorized

- **WHEN** the user reviews the possible effects, approves the unchanged retry and enough allowance remains
- **THEN** the runner starts a fresh attempt for the same planned trial from its initial [trial state](../agent-trials/spec.md)
- **AND** it preserves the interrupted attempt, its usage and any unresolved exposure.

### Requirement: Retain minimal local evidence and disclose gaps

By default the runner SHALL retain only the identifiers, versions, decisions, timing, usage and protected evidence references needed for accounting and recovery. It MUST require explicit opt-in to retain raw prompts, responses or traces. It SHALL identify omissions and explain which inspection, replay or comparison steps the retained evidence cannot support.

#### Scenario: A private answer is graded without raw retention

- **WHEN** a trial completes without approval to retain its prompt, answer or trace
- **THEN** the local record can identify the trial, applied rules, decision, timing and known usage without copying that content into records, errors or diagnostic logs
- **AND** the report distinguishes a recorded decision from the ability to reconstruct the answer.

#### Scenario: Evidence is no longer accessible

- **WHEN** a protected reference points to evidence that has expired or that the reader cannot access
- **THEN** the runner marks the evidence unavailable and names the affected inspection or replay step
- **AND** it neither claims the old result was reproduced nor fetches another copy without permission.

### Requirement: Persistent LangGraph checkpoints are diagnostic only

For stateful LangGraph flows, the runner SHALL persist diagnostic checkpoints under explicit retention controls and the same privacy rules as other local evidence. Checkpoints MUST NOT serve as replay state or a second run history. The runner SHALL disclose omitted checkpoint content and the diagnostic limits of expiry or deletion.

#### Scenario: Checkpoint data includes a conversation

- **WHEN** a stateful flow records progress without permission to retain raw conversation content
- **THEN** diagnostic progress remains available across a restart subject to the retention controls, without the raw messages or trace
- **AND** the runner identifies which details cannot be inspected from the retained checkpoint.

#### Scenario: Diagnostic checkpoints expire

- **WHEN** the selected retention policy removes a trial's checkpoints
- **THEN** the runner reports the loss of those diagnostics without changing the SQLite completion decision, attempt history or spending record
- **AND** it does not rerun the trial to regenerate the missing diagnostics.
