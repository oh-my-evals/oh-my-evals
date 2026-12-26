# Guided setup and agent assistance

## Purpose

Help a beginner build a repeatable check on their own project. Keep project access, proposed edits and real execution under the user's control.

## ADDED Requirements

### Requirement: One model-free lesson with four independent entry points

The guided CLI SHALL teach setup, challenge, explanation and lost protection through one progressive synthetic refund example. Each outcome MUST also work directly with the user's own inputs, without completing an earlier lesson. After installation the saved-answer route MUST need no agent, model, network, application, Node or Docker.

#### Scenario: Start with one saved refund answer

- **WHEN** a beginner starts the lesson, a shop has charged USD 40 for one item and USD 5 for non-refundable shipping
- **THEN** the guide explains that returning the item in full earns USD 40 back, not the USD 45 total paid
- **AND** the user can check a saved answer with a refund amount of USD 40 and a message saying the refund is on its way
- **AND** the guide checks the amount in USD, not an exact sentence, and identifies the shop policy as an example rather than a built-in rule

#### Scenario: Challenge an existing check

- **WHEN** the user continues the lesson or starts with an existing check and approved examples
- **THEN** the guide shows whether the [selected check](../check-challenges/spec.md) accepts a valid alternative and rejects the known mistake for the intended reason
- **AND** in the lesson the alternative changes the message to say the shop will credit the original payment method, keeping USD 40; the mistake keeps that message but changes the refund to USD 45

#### Scenario: Explain a result without rerunning the app

- **WHEN** the user selects a result from the lesson or supplies an existing result with supporting evidence
- **THEN** the guide connects the observed answer to the expectation, check decision and evidence, and suggests what to inspect
- **AND** in the lesson it identifies the USD 5 excess and suggests checking whether the app included shipping, without claiming to know the app's cause
- **AND** if evidence is missing, the guide names the gap instead of reconstructing an answer or running the app

#### Scenario: Find lost protection without repeating setup

- **WHEN** the user selects a reference and a candidate for [comparison](../change-analysis/spec.md), either directly or at the end of the lesson
- **THEN** the guide shows which mistake the reference caught and whether the candidate still catches it
- **AND** the lesson contrasts an unchanged check with a copy that checks only for an amount: the copy accepts both USD 40 and USD 45
- **AND** the guide identifies the false pass without replacing the reference or changing the user's check

### Requirement: A user-confirmed check that works outside the lesson

Setup SHALL help the user turn their own saved examples and intended behavior into a reviewable [suite](../suite-contracts/spec.md). The user MUST be able to correct inferred expectations and repeat the check through the direct CLI.

#### Scenario: Confirm or correct a draft

- **WHEN** a user supplies their own project examples and describes a mistake to catch
- **THEN** the guide shows the draft expectation's stable identifier, purpose, required or diagnostic role, linked cases and grader in plain language
- **AND** the user can correct the draft and approve the good and bad examples before the runner treats them as the standard for the check
- **AND** if the user rejects the inferred rule, setup does not silently adopt it

#### Scenario: Repeat the first useful result

- **WHEN** the user repeats the confirmed check on their own project through the CLI without the guide
- **THEN** the user can see whether it again accepts their valid alternative and rejects their known mistake for the agreed reason
- **AND** a completed tutorial, generated files or a successful setup preview alone do not count as that result

### Requirement: Optional coding-agent route and manual fallback

The first journey SHALL include a real coding-agent setup path before the [private pilot](../product-validation/spec.md). The agent MUST use the same versioned contracts and approval boundaries as the guided route. Manuals MUST let users complete the work without agent discovery or assistance.

#### Scenario: Start from a free-form request

- **WHEN** a user asks a coding agent to help evaluate an app
- **THEN** the agent can ask about expected behavior, request specific project paths and propose cases, checks and a way to connect the app
- **AND** the agent can use the [CLI and versioned JSON](../local-runner/spec.md) to present results and errors without guessing from display text
- **AND** the workflow distinguishes the agent's own permissions, data handling and possible spending from what the runner controls

#### Scenario: Use the manuals without automatic agent support

- **WHEN** an agent cannot discover the guidance or the user chooses to work manually
- **THEN** the manuals explain each outcome's required inputs, guided and direct CLI steps, approvals, result interpretation and how to repeat or correct the work
- **AND** users can locate the canonical guidance in `.agents` via `AGENTS.md` and the `CLAUDE.md` pointer without a separate `.claude` tree

### Requirement: Project access limited to approved paths

Setup MUST request permission before reading project files and restrict each action to the approved paths and purpose. Read access MUST NOT grant permission to write, execute or transfer data.

#### Scenario: Inspect only the selected material

- **WHEN** the user approves reading one saved example and one integration file
- **THEN** setup can use those files to draft cases and an integration without scanning the rest of the project
- **AND** a reference or link to another file outside the approved scope does not authorize reading it

#### Scenario: Decline extra access

- **WHEN** setup needs another file and the user declines access
- **THEN** setup leaves that file unread, identifies what it could not establish and lets the user supply the missing information manually

### Requirement: Opt-in synthetic preview before change review

Setup SHALL offer to try the proposed harness, the part that connects examples to checks, on synthetic data before presenting the file changes. A preview MUST run only with explicit approval and only inside Docker with no project mounts, project code, real project data, readable secrets, network access or writes to the host. It MUST NOT install software, pull an image automatically or fall back to host execution.

#### Scenario: Inspect the limits of a successful preview

- **WHEN** the user approves the proposed harness and synthetic inputs and the isolated preview completes
- **THEN** setup presents what ran, the synthetic results and what remains untested alongside the proposed changes
- **AND** it makes no claim that the real app, its environment or the user's project examples work

#### Scenario: Skip a preview that cannot run safely

- **WHEN** the user declines, Docker or the required local image is unavailable, or setup cannot enforce isolation
- **THEN** setup marks the preview untested, states why and allows manual review of the proposal without running it elsewhere
- **AND** direct evaluation of saved answers remains available

#### Scenario: Distinguish a broken preview from an app failure

- **WHEN** the isolated preview starts but the harness fails to read the synthetic input
- **THEN** setup reports the failed step and the checks it could not exercise before asking for any edits
- **AND** it reports neither a verified integration nor a wrong answer from the app

### Requirement: Exact file review before any project edit

Setup MUST show the exact proposed changes by file, including new contents and replacements, before applying only the edits the user explicitly approves. It MUST NOT silently overwrite files, install dependencies, add hooks or configure CI.

#### Scenario: Approve a subset or decline all changes

- **WHEN** setup proposes a new suite and a change to an existing integration file and the user approves only the suite
- **THEN** setup writes only the reviewed suite and does not describe the integration as applied
- **AND** if the user instead declines all edits, the project stays unchanged

#### Scenario: Review becomes stale

- **WHEN** a destination changes after review, a new file would overwrite an existing one, or the proposed action or its inputs change
- **THEN** setup stops the affected action and requires fresh review and approval of the current inputs and exact changes
- **AND** a previous preview does not count as testing a changed harness

### Requirement: Separate consent for real execution

The first journey SHALL support a real trusted local JSON command in the app's environment before the private pilot. Setup, preview and edit approvals MUST NOT authorize that command. The [execution safety rules](../execution-safety/spec.md) apply to both guided and agent-assisted work.

#### Scenario: Connect the real app deliberately

- **WHEN** the user approves the actual command and inputs, the execution environment and any required spending and transfer permissions
- **THEN** the runner can evaluate the app's actual output and distinguish it from synthetic preview evidence
- **AND** if execution needs the host, the runner requires separate host permission rather than assuming trust in the app suffices

#### Scenario: Withhold or change execution permission

- **WHEN** the user approves edits but not real execution, or the action or inputs differ from those approved
- **THEN** setup does not launch the app or rely on the coding agent's permissions to bypass review
- **AND** the user can continue with saved answers or review and approve the exact new action and inputs
