# Agent paths and scripted conversations

## Purpose

Evaluate what an agent did as well as what it said. Let users try different valid paths through a conversation without carrying state between trials.

## ADDED Requirements

### Requirement: Judge the final response and the path separately

The runner SHALL evaluate declared expectations for the final response, tool calls and trajectory. A trajectory is the sequence of observed actions and results. The runner SHALL accept alternative paths allowed by the case and identify the evidence for any broken constraint under the [judgment rules](../judgment/spec.md).

#### Scenario: Two orders are valid

- **WHEN** a case requires consulting two sources before answering but permits either order
- **THEN** both orders satisfy the path expectation if the agent consults both before answering
- **AND** the final answer still receives its own judgment.

#### Scenario: A correct answer hides a path violation

- **WHEN** a complete record shows that the agent gave the correct answer before consulting a required source
- **THEN** the report identifies the ordering violation and the affected actions even if the answer passes its content check.

#### Scenario: The final answer is the only saved evidence

- **WHEN** the agent claims to have called a tool but the saved evidence contains no record of its actions
- **THEN** the runner can judge the answer where supported but marks tool use and ordering as unknown
- **AND** it does not execute the recorded instructions or call a tool to recreate the missing evidence.

### Requirement: Drive stateful conversations with scripted users

The first stable release SHALL use only scripted simulated users. Each script SHALL follow the branch selected by the current trial's state and observed actions. A model-driven user is deferred until a matched comparison shows it exposes additional defects beyond scripts. This limit does not exclude a model in the target or an approved model grader.

#### Scenario: A clarification changes the next turn

- **WHEN** the script starts with two possible items and the agent asks which one to inspect
- **THEN** the scripted user supplies the configured selection and the next turn uses that selection
- **AND** the report identifies the branch taken rather than claiming the other branch ran too.

#### Scenario: A user declines the proposed action

- **WHEN** the script selects the refusal branch after the agent requests confirmation
- **THEN** the conversation follows the refusal branch and the runner checks the agent's response against that branch's expectations
- **AND** it does not supply approval from a different branch or ask a model to invent a reply.

### Requirement: Require a reachable completion path

A scripted trial SHALL have a valid path from its starting state to a declared completion. The runner SHALL distinguish reaching such an ending from satisfying the case expectations, running out of script or hitting a limit.

#### Scenario: Cancellation is a valid ending

- **WHEN** the case permits cancellation and the agent stops after the scripted user declines
- **THEN** the runner recognizes the completed cancellation path without requiring an action reserved for the approval branch
- **AND** it evaluates the expectations that apply to cancellation.

#### Scenario: No branch can finish

- **WHEN** every possible branch of a script loops back to the opening question with no reachable ending
- **THEN** the runner identifies the invalid script rather than treating the loop as evidence of poor target behavior.

#### Scenario: A turn has no scripted continuation

- **WHEN** the conversation reaches a nonterminal state with no matching scripted response
- **THEN** the runner identifies where the conversation stopped and leaves the trial incomplete rather than assuming success.

### Requirement: Isolate each trial and each fresh attempt

The runner SHALL start each trial with its own initial conversation and tool state. It SHALL follow [recovery rules](../run-recovery/spec.md) for completed work and interrupted attempts. A diagnostic checkpoint SHALL NOT authorize replay or supply another trial's starting state.

#### Scenario: A second trial starts after approval

- **WHEN** the first trial records a selection, grants confirmation and changes a simulated item
- **THEN** a second trial starting from the same case sees the original item, no prior selection and no inherited confirmation.

#### Scenario: An interrupted action may have taken effect

- **WHEN** an attempt stops after issuing an action but before receiving its result
- **THEN** the runner does not repeat the action silently or assume that resetting local state reversed it
- **AND** a retry requires side-effect review and starts with fresh state and a new attempt identity while preserving the interruption.

### Requirement: Enforce trial bounds across branches

The runner SHALL enforce hard turn, elapsed-time and call limits across the trial, including calls made for retries. It SHALL apply [spending and execution limits](../execution-safety/spec.md) within their approved scope and distinguish a stopped trial from a completed quality judgment.

#### Scenario: A branch keeps asking for clarification

- **WHEN** a valid script has an exit but the conversation reaches the turn limit on a clarification branch
- **THEN** the runner stops before another turn, names the limit and shows which work remains incomplete.

#### Scenario: The next call would exceed the allowance

- **WHEN** a failed runner-controlled call consumes the last permitted call and a retry would otherwise follow
- **THEN** the runner makes no retry, preserves the failed call and reports the exhausted allowance
- **AND** moving to another branch does not reset that allowance.

#### Scenario: Time expires before a result arrives

- **WHEN** the trial reaches its time limit while waiting for an action's result
- **THEN** the runner stops advancing the trial and records the time limit and unknown action outcome
- **AND** it does not claim the independent target stopped or reversed the action.
