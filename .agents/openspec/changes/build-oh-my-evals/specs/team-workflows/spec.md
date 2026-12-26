# Team workflows and portable reports

## Purpose

Teams need to reuse reviewed checks in several repositories and compare results without sharing a working directory, a database or private run data.

## ADDED Requirements

### Requirement: Use an existing Git checkout

The runner SHALL read a shared pack only from a local checkout that the user or CI supplies within the [approved read scope](../execution-safety/spec.md). The first release SHALL leave checkout and updates to the caller. Built-in fetching and managed caching are deferred until teams show repeated friction.

#### Scenario: Use a pack offline

- **WHEN** a developer or CI supplies a valid pinned checkout and saved answers after setup
- **THEN** the runner can use the pack without contacting a Git remote, installing anything or modifying the checkout

#### Scenario: A checkout is missing

- **WHEN** a suite names a pack but the approved local checkout is unavailable
- **THEN** the runner identifies the missing input and stops before running the suite
- **AND** it neither retrieves the pack nor substitutes an older copy or a reduced suite

### Requirement: Verify version, revision and content independently

The runner SHALL validate each pack against the supported [versioned data contract](../suite-contracts/spec.md), the reviewed immutable Git revision and the reviewed content digest. It SHALL use only the verified content and identify the pack version, pin and digest in the run evidence.

#### Scenario: A team adopts a new revision

- **WHEN** the team reviews a new pin and digest and supplies matching content in a supported version
- **THEN** the new run identifies that revision and digest without changing the evidence for earlier runs

#### Scenario: One check passes but another fails

- **WHEN** the pack uses an unsupported version, has only a moving branch name, or comes from the wrong revision even though its content matches
- **THEN** the runner identifies the failed check and refuses the pack before execution

#### Scenario: Files change under a valid pin

- **WHEN** an edited file changes the pack content while the checkout still reports the approved revision
- **THEN** neither that revision nor a replacement digest supplied by the edited pack authorizes the changed content
- **AND** if the content changes after preview, the old approval cannot authorize the new inputs

### Requirement: Treat packs as data, not permissions

The runner SHALL accept only declarative pack content under the shared contract. A pack MUST NOT supply executable extensions, authorize a target, widen read access or grant permission to spend or transfer data.

#### Scenario: Reuse a declared check

- **WHEN** a pack describes a supported check for the [refund example](../guided-setup/spec.md)
- **THEN** the runner can apply that check to saved answers using its existing capabilities without loading code from the pack

#### Scenario: A pinned pack requests a side effect

- **WHEN** pack content asks the runner to load a custom plugin, launch a command or read a file outside the approved scope
- **THEN** the runner refuses the offending content without performing the action, even if the pin and digest match

### Requirement: Resolve conflicts before work starts

The runner SHALL validate the suite and selected packs together before execution. It SHALL identify conflicting definitions and their sources without choosing a winner by load order or silently dropping a protection.

#### Scenario: Packs disagree on a check

- **WHEN** two packs give the same check identity different thresholds
- **THEN** the runner reports the conflicting identity and both pack sources and stops before any trial
- **AND** reversing the order of the packs does not change which conflict the team must resolve

#### Scenario: A local rule weakens a shared requirement

- **WHEN** the suite and a pack disagree on whether the same check is required or diagnostic
- **THEN** neither definition silently overrides the other
- **AND** the team can proceed after supplying a consistent, reviewed selection that passes validation

### Requirement: Support noninteractive team runs

CI SHALL use the same [CLI, JSON results and completion rules](../local-runner/spec.md) as local runs. The caller controls CI setup, approvals and any decision to block a change. The runner MUST NOT install hooks or workflows, promote a reference or turn its own quality findings into an automatic gate.

#### Scenario: A completed comparison finds a loss

- **WHEN** CI runs the same reviewed saved inputs and packs as a developer and a required check loses protection
- **THEN** both reports expose the loss and the original comparison scope as an advisory quality outcome
- **AND** a separately requested [baseline check](../baseline-bridge/spec.md) retains its own decision and exit

#### Scenario: Automation cannot complete the requested work

- **WHEN** a pack is invalid, required work is missing or an operational failure prevents completion
- **THEN** CI receives a non-success outcome that distinguishes invalid input, incomplete work and operational failure from a completed quality finding
- **AND** missing authorization stops the affected action without waiting for a prompt or assuming consent

### Requirement: Share versioned, redacted snapshots

The runner SHALL provide a versioned JSON report snapshot for explicit sharing across repositories and later consumption by the separate `evals-ui` project. The snapshot SHALL use the shared report contract and [retention rules](../run-recovery/spec.md). It MUST NOT require a live runner, a shared database, a hosted service or a UI.

#### Scenario: Review a run from another repository

- **WHEN** a reviewer receives a supported snapshot without access to the source checkout
- **THEN** the reviewer can see permitted run, suite, pack, target and check identities and revisions, the original planned work, completed and missing work, item outcomes, errors, timing and usage where available
- **AND** the snapshot distinguishes required and diagnostic findings, discloses omissions and replay limits, and keeps any external checker result separate

#### Scenario: Local evidence contains sensitive content

- **WHEN** a run includes private prompts, answers, traces, credentials, local paths or sensitive text in identifiers or errors
- **THEN** the shared snapshot excludes those values, raw evidence, private access links, database contents and checkpoints even if local retention was approved
- **AND** the report marks unavailable evidence without inventing replacement values or automatically uploading the snapshot

### Requirement: Distinguish readable reports from comparable runs

Report consumers SHALL validate snapshot versions and contents before use. For supported reports, the runner SHALL apply the same [comparison rules](../change-analysis/spec.md) across repositories as within one repository. A snapshot MUST NOT grant execution authority or replace the original run record.

#### Scenario: Compare matching evidence across repositories

- **WHEN** compatible snapshots identify the same reviewed cases, checks and controlled conditions except for the declared change
- **THEN** the comparison aligns items by stable identity rather than file order or display label and shows gains, losses and gaps against the planned work

#### Scenario: Similar labels hide different evidence

- **WHEN** two readable reports have the same check labels but an undeclared pack change or redaction prevents a valid match
- **THEN** the comparison identifies the difference or missing information and withholds the affected like-for-like conclusion
- **AND** it does not count an unmatched or missing item as a pass

#### Scenario: A consumer cannot interpret a snapshot

- **WHEN** a snapshot is malformed or uses an unsupported contract version
- **THEN** the consumer identifies the compatibility problem without guessing field meanings, silently dropping results or claiming a comparison
