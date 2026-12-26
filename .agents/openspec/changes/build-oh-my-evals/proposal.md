# Proposal: Oh My Evals

## Why

A green AI test can mean the answer was right or the check was too weak to notice a mistake. A developer needs to tell those apart, reproduce the result and see which protections a change removed, even without a hosted service or a model account.

## What Changes

- Plan a standalone local evaluation runner for beginners, app developers, testers, coding agents and teams. Start with saved answers or connect a real app without changing its stack.
- Teach one connected journey: set up a check, challenge it with a known mistake, explain a result and spot lost protection. Each step must also work independently.
- Make evidence, review, retries and spending visible. Keep quality findings advisory. Never turn missing evidence into a pass.
- Support richer evaluation and team workflows in stages. Measure whether agent assistance adds value over the guided, model-free route.
- Keep [evals-baseline](https://github.com/oh-my-evals/evals-baseline) independent. Offer an optional bridge for genuine supported evidence, not a replacement release gate.

This change records the agreed plan. It does not authorize implementation, publication or changes to another repository.

## Capabilities

### New Capabilities

- `local-runner`: local installation, execution paths, command outcomes and automation.
- `suite-contracts`: authoring, shared formats, strict validation and compatibility.
- `guided-setup`: progressive learning, agent assistance, safe previews and approved edits.
- `check-challenges`: prove what a specific check catches with controlled examples.
- `execution-safety`: real target trust, side effects, privacy and bounded spending.
- `run-recovery`: durable trial accounting, interrupted work, evidence retention and replay limits.
- `judgment`: grader calibration, distinct sources of judgment and disagreement.
- `agent-trials`: tool paths, scripted conversations and state isolation.
- `change-analysis`: evidence-backed explanations, comparison and lost protection.
- `team-workflows`: checked-out data packs, CI and redacted reports across projects.
- `baseline-bridge`: isolated use of the unchanged checker and its independent decision.
- `product-validation`: usability pilot, matched benefit tests and release evidence.

### Modified Capabilities

None. This repository has no shipped capabilities yet.

## Impact

The planned distribution, command and repository share the name `oh-my-evals`. App environments stay separate. Teams can bring their own Git checkout, CI and retention policy. No hosted account, plugin marketplace, public runner SDK, live UI, domain-specific reviewer or model-driven simulated user is part of the first stable scope.

See the [design](design.md) for decisions and limits, the [spec map](../../specs/README.md) for behavior and the [delivery sequence](tasks.md) for the evidence required at each stage.
