# Project rules

## Keep planning separate from delivery

Use the [active change](../openspec/changes/build-oh-my-evals/proposal.md) for the approved plan. Write in English and use synthetic examples in prose. Leave out secrets, real personal data, private traces, and workstation paths. Keep open decisions and missing evidence visible; do not turn a proposal into an approval or a planned check into a result.

Keep intended behavior in the active change's spec deltas. The [spec map](../openspec/specs/README.md) is an index, not a main spec. Do not add a main `spec.md` before the behavior ships and has been verified. Keep artifact rules in [OpenSpec configuration](../openspec/config.yaml), not generated files.

Plan approval does not authorize implementation, release, or changes to `evals-baseline`. Keep unfinished tasks unchecked. Apply only the task scope the owner explicitly authorizes. Archive only on request, after checking shipped behavior and reconciling the spec map. Publishing needs separate approval.

## Keep the roadmap separate

Use the private GitHub Project for roadmap outcomes and dependencies. Use the public issue hierarchy to track the work without copying the technical plan. Keep detailed requirements, design decisions, acceptance criteria, and evidence needs in this repository. Link roadmap entries back to the relevant OpenSpec artifacts.

## Check the plan

Use an already installed OpenSpec CLI, version `1.14.1`. Start at the repository root in a POSIX shell and enter `.agents`; resolve any `openspec/` paths printed by the CLI from there. The settings below disable telemetry, update checks, and automatic setup. They do not provide network isolation.

```sh
cd .agents || exit 1
export OPENSPEC_NO_UPDATE_CHECK=1 OPENSPEC_NO_AUTO_CONFIG=1 OPENSPEC_NO_COMPLETIONS=1
export OPENSPEC_TELEMETRY=0 DO_NOT_TRACK=1
openspec --version
openspec status --change build-oh-my-evals --json
openspec show build-oh-my-evals --type change --json --deltas-only
openspec validate --all --strict --no-interactive --json
```

Check the version before running the last three commands. Use `status` to check which planning artifacts are present. Compare the requirements and scenarios parsed by `show` with each linked delta; strict validation can miss a malformed scenario heading. Read each command's exit status and diagnostics. Check that validation covers the active change and does not report main specs for unshipped behavior. A successful check confirms plan structure, not working software.

If OpenSpec `1.14.1` is unavailable, read the [spec map](../openspec/specs/README.md) and its linked files directly. Report the CLI checks as not run. Do not download tools, run `openspec init` or `openspec update`, or generate a second workspace to review the plan.
