# Product validation and release evidence

## Purpose

Define what would show that beginners can repeat a useful check, that agent assistance adds value and that a specific package is ready for owner review. These are acceptance criteria, not measured results.

## ADDED Requirements

### Requirement: Prove the first journey before the private pilot

The team SHALL demonstrate the connected [model-free journey](../guided-setup/spec.md), each outcome on its own, one real trusted local JSON command and one real coding-agent setup before opening the private pilot. The saved-output path MUST work without either integration.

#### Scenario: Show what a green result means

- **WHEN** the team demonstrates setup, a [check challenge](../check-challenges/spec.md), failure explanation and comparison against the user's chosen reference
- **THEN** the evidence shows the original check accepting an approved valid alternative and rejecting the known mistake for the intended reason
- **AND** a weakened copy accepts that same mistake, an unchanged copy shows no loss and unavailable evidence does not count as retained protection.

#### Scenario: The tutorial works but an integration is missing

- **WHEN** the synthetic refund example succeeds but the only agent demonstration is a proposed edit or the local command has never run
- **THEN** the pilot prerequisites remain unmet even if the saved-output path works.

### Requirement: Demonstrate authorization and isolation before pilot use

Pilot readiness SHALL require evidence that [setup](../guided-setup/spec.md) and [real execution](../execution-safety/spec.md) respect their separate permissions, including when a user declines an action or the approved inputs change.

#### Scenario: Exercise the real setup boundaries

- **WHEN** a coding agent inspects approved paths and proposes project changes
- **THEN** the evidence shows a synthetic-only Docker preview without project mounts, project code, readable secrets, network access or host writes
- **AND** the user sees the exact changes before approval, only approved files change and real execution, host access, spending and transfers do not inherit edit permission.

#### Scenario: Isolation or approval is missing

- **WHEN** Docker is unavailable, the user declines permission or a proposed action or its inputs change after approval
- **THEN** the evidence shows an untested preview without an automatic pull, install or host fallback when isolation is unavailable
- **AND** the affected action does not proceed without current approval. A skipped preview alone cannot prove isolation.

### Requirement: Count unaided success on the user's own project

The private usability pilot SHALL count all five assigned first-time users. At least four of five MUST start from a clean installation and repeat a useful check unaided on their own projects. The check MUST accept a user-approved valid alternative and reject a user-approved known mistake for the intended reason.

#### Scenario: Four users finish and one stalls

- **WHEN** four users independently repeat the check and the fifth stops during setup
- **THEN** the pilot meets the usability target at four of five, not four of four
- **AND** the record includes where the fifth user stopped and the stalls, corrections, retries and assistance for every assignment.

#### Scenario: A failure does not prove the check worked

- **WHEN** three users meet the criterion, one sees only a command error and one needs the facilitator to fix the check
- **THEN** the result is three of five, below target, even if all five finished the teaching example
- **AND** neither this outcome nor a successful pilot establishes a population success rate, demand or a benefit from AI setup.

### Requirement: Measure installation cost and speed before setting limits

The team SHALL measure download size, installed disk use, setup time, cold first-run time and repeat-run time for the full [installation](../local-runner/spec.md). The owner SHALL choose acceptable limits from the measurements, not from a proposed target or a claim that lazy loading makes the product fast.

#### Scenario: Present comparable measurements

- **WHEN** the owner reviews a candidate's footprint and speed
- **THEN** the evidence identifies the package, platform, environment, workload, units and timing boundaries so the owner can distinguish setup from execution and cold from repeat work
- **AND** the owner can compare these costs with the demonstrated help to users and see which measured values meet or exceed the chosen limits.

#### Scenario: A fast repeat run hides an unknown cost

- **WHEN** only a warm run or the download of the top-level package without its required dependencies was measured
- **THEN** the full installation and first-run costs remain unproven. Missing measurements or undecided limits do not count as acceptance.

### Requirement: Match the assisted and guided setup trials

The team SHALL compare real coding-agent assistance against the guided model-free CLI on matched tasks in both orders. Before running the comparison, the team MUST select one benefit criterion, identify setup method as the intended difference and fix the task conditions, budgets and assessment rules.

#### Scenario: Cover both orders without revealing the answers

- **WHEN** assignments cover guided first then assisted, and assisted first then guided
- **THEN** each route faces comparable tasks with equivalent available context and hidden variants that neither route sees during setup
- **AND** the evidence identifies the pair, route, order and variant so reviewers can inspect both orders rather than only the favorable one.

#### Scenario: The apparent gain has another explanation

- **WHEN** only one order ran, the agent received the hidden answers or one route received extra time for the equal-time comparison
- **THEN** the evidence identifies the mismatch and cannot establish the selected benefit.

### Requirement: Keep independent judgments and account for unfinished work

Independent human reviewers SHALL assess both routes against the same reference and scoring rules. The comparison MUST account for every original assignment, including failures, retries, unfinished work and unresolved reviews, without selecting the best attempt.

#### Scenario: Distinguish defects from volume

- **WHEN** a route reports the same mistake twice, flags a valid alternative and leaves another claim unconfirmed
- **THEN** reviewers count the confirmed mistake once, record the duplicate, identify the false alarm and keep the unconfirmed claim separate
- **AND** the evidence links each decision to the case and shows the counts and denominators behind accuracy and false alarms for both routes. The agent's own verdict is not independent confirmation.

#### Scenario: A trial stops before a useful result

- **WHEN** a user runs out of time or a setup fails before completion
- **THEN** the record shows the observed time, stopping reason and work actually assessed, not a completed result at the cutoff or a zero-time success
- **AND** a median from finishers alone cannot prove the target. If the unfinished observations leave the comparison undecidable, the benefit remains unproven.

### Requirement: Apply only the benefit criterion selected in advance

The assisted route MUST show either at least 30% lower median time to a useful check, including review and corrections, or at least 25% more independently confirmed distinct mistakes within the same time budget, according to the prior selection. Both relative changes SHALL use the guided route as the denominator.

#### Scenario: Time is the selected measure

- **WHEN** the guided median is positive and both medians are established on the agreed basis
- **THEN** the time target is met only if the assisted median is at most 70% of the guided median
- **AND** the clock includes reviewing, correcting and retrying the setup through the repeatable result, not just generating a draft.

#### Scenario: Mistakes are the selected measure

- **WHEN** reviewers confirm a positive number of distinct mistakes for the guided route within the agreed time
- **THEN** the assisted count must reach at least 125% of that number within the same time. More proposed cases or repeated reports do not qualify.

#### Scenario: A relative gain cannot be established

- **WHEN** the guided denominator is zero or unknown, or only the unselected measure reaches its target
- **THEN** the comparison shows the available absolute observations and does not claim the preselected benefit or switch criteria after the fact.

### Requirement: Protect accuracy and keep the model-free release independent

The team SHALL treat the benefit as established only if the selected target is met with no reduction in accuracy and no increase in false alarms against the guided route. A missed or unproven benefit MUST leave agent setup experimental or out of the release, without blocking the model-free product on that decision.

#### Scenario: A faster route raises more false alarms

- **WHEN** the time target is met but assisted setup flags more valid cases, reduces accuracy or lacks enough independent evidence to compare either safeguard
- **THEN** the team cannot claim a qualifying gain and records the experimental or removal decision separately from readiness of the guided route.

#### Scenario: All benefit conditions hold

- **WHEN** the matched evidence supports the selected gain and both quality safeguards
- **THEN** the team can present the observed benefit for the assessed tasks to the owner, without claiming a general advantage or automatic release approval.

### Requirement: Verify the packaged candidate on every supported combination

Release evidence SHALL cover the actual distribution on Linux, macOS and native Windows for the combinations proposed for shipment. The matrix MUST identify the exact candidate, platform, Python and applicable dependency and integration versions, the behavior exercised, the outcome and any gaps.

#### Scenario: Exercise the installed workflows

- **WHEN** the team assesses a supported combination
- **THEN** the evidence covers clean installation, CLI and JSON outcomes, offline saved data, the first journey, real target execution and any included agent workflow
- **AND** it covers [contract parity and compatibility](../suite-contracts/spec.md), [migrations and recovery](../run-recovery/spec.md), grading, scripted trials, comparisons, [packs, CI and redacted reports](../team-workflows/spec.md)
- **AND** it shows both allowed actions and refusals for budgets, retries, isolation, permissions and private evidence, including what happens without Docker.

#### Scenario: A platform or version is untested

- **WHEN** the only Windows evidence comes from a Linux environment or the package differs from the tested candidate
- **THEN** the matrix identifies the missing native or candidate evidence rather than carrying over a pass from another environment or build.

### Requirement: Demonstrate the optional bridge with genuine evidence

Stable readiness SHALL include the [unchanged pinned checker](../baseline-bridge/spec.md) on exact reviewed inputs for both supported sources. The evidence MUST preserve the checker's own decision and exit separately from the runner's advisory findings.

#### Scenario: Exercise both supported sources

- **WHEN** the team reviews bridge compatibility
- **THEN** the matrix shows actual checker outcomes for genuine complete Promptfoo 0.125.1 native JSON and unwrapped single-turn DeepEval 4.3.3 evidence with the required trusted independent collector receipt
- **AND** the evidence shows how the bridge handles incomplete or unsupported inputs without converting runner results into upstream evidence or launching either framework.

#### Scenario: Only synthetic exports are available

- **WHEN** a demonstration uses converted data or lacks the required receipt
- **THEN** it cannot establish supported compatibility, even if the file shape looks right or the runner's own checks succeed.

### Requirement: Separate candidate acceptance from publication

The owner MUST explicitly accept the measured limits, exact versions, contents of the candidate and supporting evidence before release readiness is claimed. Publication MUST require separate authorization.

#### Scenario: The candidate changes after review

- **WHEN** the proposed package changes a dependency version or adds a workflow after owner acceptance
- **THEN** the earlier decision does not cover the changed candidate. The owner needs the evidence for the proposed contents before accepting it.

#### Scenario: The owner accepts the exact candidate

- **WHEN** the owner accepts the measurements, limits, scope, versions and evidence for that candidate but has not authorized publication
- **THEN** the acceptance applies only to that candidate and does not permit publishing it.

### Requirement: Require evidence before reopening deferred work

The team SHALL keep model-driven simulated users and built-in Git pack fetching and caching outside the first stable scope. Evidence to reconsider either feature MUST address the reason for deferral and does not itself approve implementation.

#### Scenario: Consider model-driven simulated users

- **WHEN** a matched comparison against [scripted conversations](../agent-trials/spec.md) shows additional confirmed defects that the scripts missed
- **THEN** the team can present those defects for reconsideration. More turns, novel wording or duplicate findings alone do not meet the condition.

#### Scenario: Consider built-in pack retrieval

- **WHEN** users or CI repeatedly encounter friction with [external Git checkout](../team-workflows/spec.md)
- **THEN** the team can present the recurring problems for reconsideration. A single inconvenience or a preference for automation does not establish repeated friction.
