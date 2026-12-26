# Judgment and grader calibration

## Purpose

Let a user see who or what judged each result, where the judgments disagree and how the grader performed on known examples.

## ADDED Requirements

### Requirement: Keep each source of judgment distinct

The runner SHALL preserve deterministic checks, human reviews and opt-in model judgments separately. It SHALL link each decision to its case, trial attempt, [expectation](../suite-contracts/spec.md), grader, applicable versions and permitted evidence. Direct checks and framework graders SHALL follow the same rules for decisions and evidence.

#### Scenario: Different checks answer different questions

- **WHEN** a deterministic check finds every required field but a reviewer finds that one value contradicts the supplied source
- **THEN** the report shows which expectation each judgment addresses and the evidence for each decision
- **AND** it does not treat agreement on structure as agreement on content.

#### Scenario: A diagnostic check finds a problem

- **WHEN** all required expectations are satisfied but a diagnostic grader flags repeated wording
- **THEN** the report shows the finding as diagnostic without changing the required expectations' results.

### Requirement: Make model grading a separate choice

The runner SHALL use a model grader only with explicit permission for that purpose. It SHALL respect the [execution, transfer and spending approvals](../execution-safety/spec.md) for the selected provider and inputs. Grading permission SHALL NOT authorize trace upload or raw evidence retention.

#### Scenario: The target already uses a model

- **WHEN** the user approves the target's model use but chooses only deterministic checks and human review
- **THEN** the runner makes no model grading call and requires no model account for those checks.

#### Scenario: The approved grading inputs change

- **WHEN** a proposed external grading call includes a tool result outside the approved inputs
- **THEN** the runner withholds the call until the user approves the changed action and inputs
- **AND** it does not substitute another judge or report the missing decision as a pass.

### Requirement: Resolve disagreements only under a prior rule

For conflicting judgments on the same expectation and attempt, the runner SHALL apply only a resolution rule approved in advance that covers that conflict. It SHALL show the original judgments, the applicable rule and its result, or leave the disagreement unresolved for review.

#### Scenario: The approved rule covers the disagreement

- **WHEN** a model rejects a paraphrase and a human accepts it under a prior rule giving human review precedence for that expectation
- **THEN** the report shows the acceptance, the rule that selected it and both original judgments.

#### Scenario: A rule covers a different expectation

- **WHEN** graders disagree on tool use and the only approved rule covers wording
- **THEN** the tool-use decision remains unresolved for review
- **AND** neither the last judgment nor a majority silently decides it.

### Requirement: Distinguish missing judgments from wrong answers

The runner SHALL distinguish evidence of a wrong answer from missing evidence, pending review, a budget stop and an operational error. It SHALL identify the source of an error and keep outstanding judgments visible against the [original plan](../run-recovery/spec.md).

#### Scenario: A grader fails after the target responds

- **WHEN** the target returns a response, a deterministic check rejects it and a model grader times out
- **THEN** the rejection remains visible alongside a grader error, not a second rejection or a target error.

#### Scenario: Review has not happened

- **WHEN** the plan requires a human decision and only the automatic judgments are available
- **THEN** the report identifies the outstanding review even if every automatic judgment is favorable.

### Requirement: Calibrate the grader separately from the target

The runner SHALL compare a grader's decisions with known outcomes for correct, wrong, paraphrased, duplicate and plausible false-alarm examples. It SHALL show the expected and observed decisions, disagreements and unavailable results per example for the scoring conditions used. Calibration assesses the scorer, not whether a [particular check catches a chosen mistake](../check-challenges/spec.md) or whether [AI-assisted setup helps users](../product-validation/spec.md).

#### Scenario: A scorer rewards repetition and rejects equivalent wording

- **WHEN** the calibration examples include a correct finding, a valid paraphrase, a wrong answer, two descriptions of one defect and a plausible claim contradicted by the source
- **THEN** the report shows whether the grader credited the correct finding and its valid alternative, rejected the wrong answer, counted the defect only once and recognized the false alarm
- **AND** it identifies each mismatch as a grading problem rather than a new target defect.

#### Scenario: Scoring conditions change

- **WHEN** a user changes a grader version or threshold after calibration
- **THEN** the earlier evidence remains tied to the earlier conditions and does not establish how the changed scorer performs
- **AND** an unjudged example remains unknown rather than counting as agreement.
