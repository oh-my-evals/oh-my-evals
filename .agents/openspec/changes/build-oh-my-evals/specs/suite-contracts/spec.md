# User-authored suites and shared contracts

## Purpose

Let users define what a check protects and which examples demonstrate it. Give the runner, apps and report readers one versioned interpretation of the same data.

## ADDED Requirements

### Requirement: User-owned evaluation data

The runner SHALL accept user-authored suites with inline YAML examples or JSON Lines case data. Users MUST be able to supply their own inputs, saved answers and chosen references without a model, coding agent or executable plugin.

#### Scenario: Use either representation for the same examples

- **WHEN** a user supplies the same approved cases inline in YAML and then as JSON Lines
- **THEN** the runner resolves the same case identities, inputs, answers, references and linked checks in both runs
- **AND** the same deterministic grader gives the same judgments for both representations

#### Scenario: Move beyond the teaching example

- **WHEN** a user replaces the tutorial examples with a project-specific pair of valid and mistaken answers
- **THEN** the suite uses the user's selected reference and checks rather than a built-in domain policy or a previous run's answer

### Requirement: Stable, approved expectations

Each expectation SHALL have a stable identity, a stated purpose, a required or diagnostic role, and links to the cases and graders that exercise it. The runner MUST distinguish a proposed expectation from one the user has confirmed. A diagnostic result MUST NOT substitute for evidence about a required expectation.

#### Scenario: Confirm a beginner's draft

- **WHEN** [guided setup](../guided-setup/spec.md) infers an expectation from a user's examples
- **THEN** the user can inspect its purpose, role, examples, reference and grader before confirming or correcting it
- **AND** an unconfirmed suggestion does not become the standard for a [check challenge](../check-challenges/spec.md)

#### Scenario: Two checks cover different properties

- **WHEN** a required check tests the answer's amount and a diagnostic check tests its wording
- **THEN** a wording failure does not show that the amount check rejected an incorrect amount
- **AND** a wording pass does not cover a missing amount judgment

#### Scenario: The author reorders cases

- **WHEN** the author reorders cases without changing the expectations, links or grading rules
- **THEN** a reader can still match results to the same expectations and cases without relying on their position

### Requirement: Validate data before using it

The runner SHALL validate the declared format, required data, types, identities and links before treating a suite as runnable. It MUST identify invalid input at its source rather than silently dropping cases, inventing missing references or executing data. A valid suite with missing run evidence is a different condition from a malformed suite.

#### Scenario: A later record is malformed

- **WHEN** the first JSON Lines case is valid but a later line is not valid JSON
- **THEN** the runner identifies the affected line and reports invalid input instead of reporting success for the valid subset
- **AND** it does not invoke a trusted target on the strength of a partially validated suite

#### Scenario: The links do not identify a single check

- **WHEN** two expectations claim the same identity in one suite or an expectation refers to an absent case or grader
- **THEN** the runner names the conflicting identity or unresolved link and does not select a definition by file order

#### Scenario: A valid case lacks an observation

- **WHEN** a valid suite plans a tool-path check but the supplied evidence contains only the final answer
- **THEN** the runner identifies the missing path evidence and does not infer the tool sequence from the answer
- **AND** it preserves the planned check in the [accounting for unfinished work](../run-recovery/spec.md)

#### Scenario: Data resembles an instruction

- **WHEN** a saved answer contains a command or a reference to a file outside the approved inputs
- **THEN** the runner treats that content as data and neither runs the command nor reads the file
- **AND** validating a suite grants no [permission to execute, spend or transfer data](../execution-safety/spec.md)

### Requirement: Limited public compatibility surface

The project SHALL offer stable, versioned contracts only for the CLI, JSON report, suite format and target protocol. It MUST NOT require users to depend on a public runner SDK, internal Python types, SQLite tables or graph checkpoints. The [design](../../design.md) leaves exact interface spellings, schema details and supported versions for later approval.

#### Scenario: A team connects an app and reads a report

- **WHEN** a team runs a suite through the CLI against a local JSON target and shares the result with another project
- **THEN** the integration can use the [target exchange](../local-runner/spec.md) and a [redacted report snapshot](../team-workflows/spec.md) without importing runner code or opening its database

#### Scenario: An internal representation changes

- **WHEN** the runner changes how it stores a trial internally but still supports the same public contract versions
- **THEN** a consumer using only those contracts can interpret the same case, judgment and completion status without learning the private storage layout

### Requirement: One authority for shared data

TypeSpec SHALL define shared data contracts. The build MUST generate JSON Schema from TypeSpec, then generate and check strict Pydantic v2 models against that schema. The installed runner MUST use those checked models without running the generation toolchain at evaluation time.

#### Scenario: A shared constraint changes

- **WHEN** the approved TypeSpec definition changes which values a shared contract permits
- **THEN** the generated JSON Schema and strict Pydantic v2 models reflect the same change
- **AND** a stale model or a constraint lost during generation prevents the build from qualifying as compatible

#### Scenario: Validate on a Python-only installation

- **WHEN** a user validates a saved suite and produces a JSON report without Node.js or the TypeSpec compiler installed
- **THEN** the packaged validators enforce the same versioned constraints as the build artifacts

### Requirement: Reuse models for shared and private state

The runner SHALL use Pydantic v2 for internal state and intermediate objects. It MUST reuse the generated model wherever the data has the same shared meaning and shape. Private models MUST describe only distinct internal state, not parallel definitions of shared data.

#### Scenario: A target result passes through several stages

- **WHEN** the runner validates a target result, passes it to a grader and uses it to prepare a report
- **THEN** each stage that handles the same shared result uses the same strict definition
- **AND** private trial state can carry that result without relaxing its constraints or changing its meaning

### Requirement: Contract parity across consumers

The project SHALL check that JSON Schema and strict Pydantic v2 agree on valid and invalid shared examples and preserve their meaning across a round trip. CLI, suite, target, report, prompt, skill and harness consumers MUST follow the same contract wherever they use the same data. The same rule applies to a future separate UI reading snapshots, not to a live UI in this release.

#### Scenario: A valid example crosses boundaries

- **WHEN** a case used in setup material passes through the CLI and a target harness into a report
- **THEN** the consumers preserve the case identity and the distinction between a missing judgment and a failing judgment wherever those facts appear
- **AND** a report reader needs no private state to tell them apart

#### Scenario: One reader silently coerces an invalid value

- **WHEN** a shared example supplies text where the contract requires a number and one validator converts it to a number
- **THEN** the parity check exposes the difference and the candidate cannot claim compatibility until both validators reject the invalid value

### Requirement: Explicit version compatibility

The runner SHALL check compatibility before interpreting versioned data. It MUST preserve the meaning of supported inputs and reports across supported upgrades and identify unsupported versions rather than guessing, silently converting them or discarding unfamiliar evidence.

#### Scenario: Read supported evidence after an upgrade

- **WHEN** a newer runner reads a supported earlier report that records a failed check and an unfinished trial
- **THEN** the reader preserves both distinctions and the original evidence limits rather than treating the unfinished trial as a pass

#### Scenario: The supplied version is unsupported

- **WHEN** a user supplies an unsupported suite or report version
- **THEN** the runner identifies the incompatible contract and version before executing the suite or drawing a comparison from the report
- **AND** the user receives an [invalid-input outcome](../local-runner/spec.md), not a quality verdict
