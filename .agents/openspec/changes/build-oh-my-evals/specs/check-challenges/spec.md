# Challenging a check

## Purpose

Show whether a particular check catches a known mistake for the right reason while accepting a valid alternative. Distinguish a false pass from a check that never ran.

## ADDED Requirements

### Requirement: User-approved examples and a named check

The runner SHALL let the user challenge a specific check in their own suite without taking the tutorial. It MUST identify the expectation, the actual check and its version or settings, the approved valid alternative, the known mistake and the reason the user expects rejection.

#### Scenario: Isolate the mistake in a pair of answers

- **WHEN** the user selects the amount check from the [synthetic refund example](../guided-setup/spec.md) and approves the two answers with the same alternative wording
- **THEN** the challenge holds the return and shipping policy fixed and changes only the refund amount between the answers
- **AND** the user can see in advance that USD 40 is valid and USD 45 should fail because shipping is not refundable

#### Scenario: A suggested label is not approval

- **WHEN** an agent proposes a bad answer but the user has not confirmed the mistake or intended reason
- **THEN** the runner identifies what needs review and does not count the suggestion as a confirmed mistake or as proof of protection

### Requirement: Exercise the actual check, not a substitute

The challenge MUST exercise the selected project's check under its normal grading conditions on both approved answers. It MUST use the check's own decision and evidence, not the suite total, a demonstration rule or the expected challenge labels.

#### Scenario: Reject for the intended reason and accept a valid alternative

- **WHEN** the actual amount check accepts the reworded USD 40 answer and rejects the USD 45 answer because the amount exceeds the refundable USD 40
- **THEN** the result shows both decisions, the expectation and the evidence for the amount mismatch
- **AND** it credits that check with catching this specific mistake, not with proving all refund answers correct

#### Scenario: An unrelated check rejects the same answer

- **WHEN** a separate wording check rejects the bad answer but the selected amount check completes and accepts it
- **THEN** the result reports a false pass for the amount check even though the suite reports a failure
- **AND** it shows which check produced each decision

#### Scenario: The selected check rejects for the wrong reason

- **WHEN** the selected check rejects the bad answer only because of its wording or the available evidence cannot establish the reason
- **THEN** the result distinguishes a wrong reason from an unknown reason and does not credit either as catching the amount error

#### Scenario: An overstrict check rejects both answers

- **WHEN** the check rejects the known mistake but also rejects the approved alternative because its wording differs from the original
- **THEN** the result shows the false alarm on the valid answer separately from the decision on the mistake
- **AND** the pair does not demonstrate a useful check

### Requirement: Compare against the user's chosen reference

For a protection comparison the runner MUST use the reference the user selects and identify the candidate and the intended change. It MUST hold the approved pair, context, other grading conditions and budgets fixed to attribute a changed outcome to that change. A standalone challenge MUST NOT require a prior run.

#### Scenario: Choose a reference other than the latest run

- **WHEN** the user chooses an earlier amount check that caught the mistake and a more recent run used a weaker check
- **THEN** the report names the chosen earlier reference and compares the candidate with that reference, not the most recent or most favorable result

#### Scenario: The reference already missed the mistake

- **WHEN** both the selected reference and the candidate accept the same approved bad answer
- **THEN** the report identifies the existing false pass rather than claiming the candidate lost a protection the reference never demonstrated

#### Scenario: Evidence cannot support a matched comparison

- **WHEN** the selected reference is unavailable, its decision lacks supporting evidence, or the candidate also used a different shipping policy
- **THEN** the runner identifies the missing evidence or changed condition and does not substitute another reference or attribute the difference to the check alone
- **AND** it preserves any independently supported observations about each side

### Requirement: Unchanged and weakened-copy controls

The challenge workflow SHALL demonstrate the difference between retaining and losing protection using an unchanged control and a deliberately weakened copy. The runner MUST show which rule actually ran on each side and leave the original intact.

#### Scenario: Unchanged check retains the protection

- **WHEN** the user repeats the deterministic refund challenge with the reference check unchanged under matching conditions
- **THEN** the unchanged check accepts the same valid alternative and rejects the same mistake for the amount mismatch
- **AND** the comparison reports retained protection for that pair, not a new gain or loss

#### Scenario: A weaker copy falsely passes the same bad answer

- **WHEN** the user compares the working reference with a copy that checks only whether a refund amount is present
- **THEN** the copy accepts both the valid answer and the exact bad answer that the reference rejected
- **AND** the result links the false pass to the lost amount comparison and shows that the valid answer still passes
- **AND** the [protection finding](../change-analysis/spec.md) remains advisory and does not fix, replace or promote either check

#### Scenario: A proposed change did not take effect

- **WHEN** the proposed copy was weaker but the runner actually exercised the original rule again
- **THEN** the result does not present the run as evidence about the weakened copy, even if every decision matches the reference

### Requirement: Missing work and operational failures are not judgments

The runner MUST distinguish actual acceptance or rejection from missing, invalid or failed work. It MUST preserve the available decisions, identify the affected example and source of failure, and follow the [CLI outcome rules](../local-runner/spec.md) rather than reporting a completed challenge.

#### Scenario: The check is unavailable

- **WHEN** the reference caught the mistake but the candidate no longer runs the selected check
- **THEN** the report shows the missing check and the gap in coverage rather than claiming that the candidate accepted or rejected the bad answer
- **AND** it distinguishes a known removal from a lack of evidence about what ran

#### Scenario: Infrastructure fails on one answer

- **WHEN** the valid answer passes but the grader times out on the bad answer
- **THEN** the result retains the valid answer's decision, reports the grader error and shows that the bad answer has no judgment
- **AND** neither a catch nor a false pass counts for the failed attempt

#### Scenario: A malformed example never reaches the check

- **WHEN** a saved example violates the input contract before grading
- **THEN** the runner identifies the invalid input instead of crediting a check with rejecting the example
- **AND** it does not launch the app to replace the missing evidence
