# Local evaluation runner

## Purpose

Let people and automation repeat checks on saved answers or a trusted local app. Keep the quality of each answer separate from whether the evaluation finished correctly.

## ADDED Requirements

### Requirement: One isolated installation and command

The runner SHALL provide one full, lazily loaded Python 3.11+ distribution named `oh-my-evals`. The user installs it with `uv tool install oh-my-evals` and invokes `oh-my-evals`. The installation MUST stay separate from the app's environment and MUST NOT register a global `ome` command or alias.

#### Scenario: Start without an app project

- **WHEN** a user installs the tool in a clean environment and supplies a saved answer and a valid suite
- **THEN** the installed command can run the check without an app package or a second installation for grading
- **AND** no runner SDK is required

#### Scenario: Another tool already owns the short name

- **WHEN** the user installs Oh My Evals on a machine with an existing `ome` command
- **THEN** `oh-my-evals` starts the runner and `ome` still resolves to the original tool

#### Scenario: The app uses different dependencies

- **WHEN** a project uses a different version of a dependency from the runner
- **THEN** installing the runner leaves the project's dependencies unchanged
- **AND** choosing a richer evaluation later does not trigger a silent install into either environment

### Requirement: Direct local checks and comparisons

The runner SHALL run simple checks and compare saved results directly, loading only the parts needed for the requested work. After setup, the model-free local path MUST work without network access, telemetry, LangSmith, a hosted account, Node.js or Docker.

#### Scenario: Check saved answers offline

- **WHEN** a user runs a deterministic check on saved answers with network access disabled and no model credentials
- **THEN** the runner reports each check's outcome without starting a graph, calling a provider or uploading data
- **AND** the runner treats tool calls or commands in the answers as evidence, not instructions to execute

#### Scenario: Compare results after the app is gone

- **WHEN** a user selects two saved runs and the original app is unavailable
- **THEN** the runner compares the retained evidence under the [comparison rules](../change-analysis/spec.md) without invoking the app or repeating the grading
- **AND** it identifies any conclusion that missing evidence prevents

### Requirement: One evaluation policy across execution paths

The runner SHALL use LangChain as the default local orchestration stack, with OpenEvals and AgentEvals for supported grading work and LangGraph only for stateful flows. Direct and orchestrated work MUST follow the same [judgment](../judgment/spec.md), [authorization and budget](../execution-safety/spec.md) and [evidence and recovery](../run-recovery/spec.md) rules.

#### Scenario: A deterministic check also runs within a conversation

- **WHEN** the same check receives the same answer, context and approved rules directly and within a scripted conversation
- **THEN** both paths give the same judgment for that check and identify the same supporting evidence
- **AND** the conversation can still have separate [path and completion outcomes](../agent-trials/spec.md)

#### Scenario: A retry would exceed the call limit

- **WHEN** a runner-controlled retry would exceed the approved call limit on either path
- **THEN** the runner withholds the call and reports the budget stop and unfinished work
- **AND** neither a framework retry nor a switch of execution path grants a fresh allowance

### Requirement: Trusted targets run in the app environment

The runner SHALL support a trusted local JSON command for the first journey and a trusted Python callable in the broader integration stage. Both MUST run in the app's own environment, not by importing project code into the tool environment. The app need not use LangChain. Saved outputs MUST remain usable without either integration.

#### Scenario: Run a local app before the private pilot

- **WHEN** the user approves a real local JSON command, its inputs and the required execution permissions
- **THEN** the runner can evaluate the app's actual answer through the target protocol without requiring Python integration in the app
- **AND** it distinguishes that run from a synthetic [setup preview](../guided-setup/spec.md)

#### Scenario: Evaluate a callable that needs an app-only dependency

- **WHEN** the user authorizes a trusted callable that depends on a package installed only in the app environment
- **THEN** the callable can use that dependency there and return its result for the runner to grade
- **AND** the runner does not require the application to depend on its private Python models

#### Scenario: The approved environment cannot run the target

- **WHEN** the approved isolated execution environment is unavailable and host execution lacks separate approval
- **THEN** the runner identifies the unavailable execution path and leaves the work unfinished rather than launching on the host

### Requirement: Versioned target exchange

The runner SHALL use the [shared target contract](../suite-contracts/spec.md) to associate approved case input with the returned answer and any supplied evidence for that trial and attempt. It MUST distinguish an answer that fails a check from a failure to obtain a valid target result.

#### Scenario: The app returns a wrong answer

- **WHEN** a trusted command returns a valid response for the requested case but the answer contradicts the approved reference
- **THEN** the runner grades the returned answer against the linked expectation rather than treating successful command execution as a quality pass

#### Scenario: The target cannot supply a usable result

- **WHEN** a running target crashes or returns malformed JSON instead of the contracted response
- **THEN** the runner attributes the operational error to the target and identifies the affected attempt
- **AND** it does not grade the error text, substitute another case's answer or credit the check with catching a mistake

### Requirement: Repeatable runs with visible limits

The runner SHALL let users repeat a check using the same approved inputs, reference, rules and scoring conditions. It MUST identify the versions and decisions behind the result in the private SQLite record from the first local run, subject to [retention and replay limits](../run-recovery/spec.md).

#### Scenario: Repeat a deterministic check on the same saved evidence

- **WHEN** the user supplies the same saved examples and repeats the same deterministic check under unchanged conditions
- **THEN** the user can match the judgments by case and expectation and see the same reason for each acceptance or rejection
- **AND** the records distinguish the two runs without requiring raw answers in storage

#### Scenario: The original input cannot be recovered

- **WHEN** a user requests a repeat but a protected input is unavailable and the record contains only a reference
- **THEN** the runner explains which input the user must supply again instead of claiming an exact replay
- **AND** it does not silently execute a live target to replace the missing input

### Requirement: Automation distinguishes quality from execution status

The CLI SHALL provide direct use without the tutorial and a stable, versioned JSON report for coding agents and CI. A completed evaluation with only quality findings MUST remain advisory. Invalid input, incomplete work and operational failure MUST have distinct nonzero exit statuses. Reports MUST preserve each applicable cause and account for work against the original plan. Exact subcommands, status values and precedence for mixed failures remain open in the [design](../../design.md).

#### Scenario: A complete run finds a regression

- **WHEN** every planned check finishes and one previously valid answer now fails a required expectation
- **THEN** the command reports successful execution and the JSON report identifies the failed expectation and quality regression
- **AND** the runner neither blocks release nor promotes a new reference

#### Scenario: A user supplies an invalid suite

- **WHEN** the suite refers to a grader that it cannot resolve
- **THEN** automation receives the invalid-input status and can identify the bad reference without parsing human prose

#### Scenario: A valid evaluation stops short

- **WHEN** a call limit stops an otherwise valid run after two of three planned trials finish
- **THEN** automation receives the incomplete-work status and the report accounts for the two finished trials and the missing third trial

#### Scenario: An operational failure occurs alongside quality findings

- **WHEN** one answer fails a check and a grader crashes while judging another answer
- **THEN** automation can distinguish the operational failure from invalid input and a budget-only stop
- **AND** the report preserves the first finding, the grader error and the work left unjudged
- **AND** any [independent checker decision and exit](../baseline-bridge/spec.md) remain separate from the runner's status
