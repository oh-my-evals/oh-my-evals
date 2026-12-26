# Explaining results and comparing changes

## Purpose

Help users inspect one result or compare a candidate with a chosen reference. Distinguish changes in behavior from changes in what the evaluation can detect.

## ADDED Requirements

### Requirement: Explain a result from its evidence

The runner SHALL explain a result without requiring a comparison or a model. It SHALL identify the case, attempt, expectation, applicable rule, observed outcome and supporting [judgments](../judgment/spec.md). It SHALL link permitted evidence, distinguish observation from possible cause and suggest what to inspect next.

#### Scenario: An answer omits a required item

- **WHEN** a check finds only one of two required items in a saved answer
- **THEN** the explanation identifies the missing item, the rule that required it and the evidence for the decision
- **AND** it points the user to the expected items and the relevant answer without claiming to know why the target omitted one.

#### Scenario: Evidence is no longer available

- **WHEN** a decision remains but the user did not retain the underlying response or trace
- **THEN** the explanation distinguishes the recorded decision from details the user can no longer verify or replay
- **AND** it does not reconstruct a quotation, expose restricted data or silently rerun the target.

### Requirement: Name the intended change and disclose drift

The runner SHALL use the user's chosen reference and name the variable under comparison. For a controlled comparison it SHALL hold the other inputs, context, scoring conditions, trial plan and budgets fixed. It SHALL identify other differences or unknown conditions and limit conclusions to what the evidence supports.

#### Scenario: Only the target changes

- **WHEN** the user compares two target versions on the same cases with the same context, graders, rules, repetitions and budgets
- **THEN** the report identifies the reference, candidate and target version as the intended difference and pairs the corresponding results.

#### Scenario: The grader is the intended change

- **WHEN** the user compares two graders on identical saved answers with other conditions fixed
- **THEN** the report describes differences in grading rather than crediting the target with better answers.

#### Scenario: Another condition changed or cannot be established

- **WHEN** the target version is the intended change but the candidate also used a different grader threshold or lacks a record of its context
- **THEN** the report identifies the changed threshold or unknown context and does not attribute the affected differences to the target alone.

### Requirement: Show gains and losses at item level

The runner SHALL compare corresponding items by case, expectation and supporting evidence, not just aggregate scores. It SHALL distinguish gains, losses, retained findings, duplicates, false alarms and unresolved items, showing severity where established. It SHALL keep operational errors separate from evidence of changed quality.

#### Scenario: Equal totals conceal a loss

- **WHEN** the reference detects confirmed omissions A and B and the candidate detects B and C on the same complete input containing all three omissions
- **THEN** the report shows A as lost, B as retained and C as gained, with each item's evidence and known severity
- **AND** the equal number of findings does not hide the lost detection.

#### Scenario: More reports do not mean more confirmed mistakes

- **WHEN** the candidate describes B twice, claims a missing item that the source includes and raises another concern awaiting review
- **THEN** the report links the duplicate to B, shows the contradicted claim as a false alarm and leaves the unreviewed concern unresolved
- **AND** none of those additional reports counts as a distinct confirmed gain.

#### Scenario: A result is unavailable on one side

- **WHEN** a target or grader error prevents a corresponding item from being assessed in the candidate
- **THEN** the report names the error source and marks the affected comparison unknown rather than calling the item fixed or missed.

### Requirement: Compare protection separately from observed answers

The runner SHALL compare what each plan covers and what actually ran, including expectation identities, required or diagnostic roles, linked cases and checks, trials, thresholds and scoring rules. It SHALL distinguish removed or weakened protection from confirmed changes in detection and from missing evidence.

#### Scenario: The candidate tests less

- **WHEN** the candidate removes a required check, makes another diagnostic and schedules fewer trials while all remaining checks pass
- **THEN** the report identifies each affected expectation and shows the changes in role and planned coverage against the reference
- **AND** it does not present the missing checks or trials as successful results.

#### Scenario: A weaker rule lets the same mistake through

- **WHEN** a [controlled challenge](../check-challenges/spec.md) shows that the reference rejects an approved mistake for the intended reason and a weakened copy accepts it while both accept the valid alternative
- **THEN** the report links the changed rule and both outcomes to the affected expectation and identifies the demonstrated loss of protection.

#### Scenario: The rule changed without a comparable challenge

- **WHEN** the candidate relaxes a threshold but evidence for the same mistake is unavailable
- **THEN** the report shows the weaker threshold and labels its effect on that mistake unknown rather than claiming a demonstrated false pass.

#### Scenario: No change in the compared evidence

- **WHEN** the reference and candidate have identical coverage, scoring conditions and complete item outcomes
- **THEN** the report shows the retained protection and outcomes without inventing a gain or loss beyond the compared evidence.

### Requirement: Report variation against the original trial plan

The runner SHALL show each side's planned and completed trials, all attempts and observed variation by item under the [trial accounting rules](../run-recovery/spec.md). It SHALL distinguish wrong answers, errors by source, missing work, budget stops and pending human review. The first stable release SHALL report observations without statistical inference or silent best-attempt selection.

#### Scenario: A single observation differs

- **WHEN** one trial per side produces different answers
- **THEN** the report shows the observed difference without claiming a repeatable improvement or regression.

#### Scenario: Repeats disagree and a trial is interrupted

- **WHEN** three trials are planned for one case, one accepts the answer, one rejects it and the third stops at a budget limit
- **THEN** the report shows two completed trials out of three, the split decisions and the budget stop
- **AND** it neither drops the unfinished trial from the plan nor treats it as a wrong answer.

#### Scenario: A retry succeeds

- **WHEN** a fresh attempt completes a previously interrupted trial
- **THEN** the report links both attempts to that planned trial and does not count the retry as an extra planned repetition.

### Requirement: Keep comparison findings advisory

The runner SHALL explain changes in its own results without automatically editing checks, promoting a candidate or replacing the reference. It SHALL keep any [independent checker decision](../baseline-bridge/spec.md) separate. Comparing runs SHALL NOT substitute for the [matched evaluation of AI-assisted setup](../product-validation/spec.md).

#### Scenario: A candidate gains a confirmed finding

- **WHEN** the candidate detects a mistake the reference missed
- **THEN** the report points to the changed item for inspection and leaves the chosen reference and checks unchanged
- **AND** it does not turn that gain into a release decision or a claim about the benefit of AI-assisted setup.
