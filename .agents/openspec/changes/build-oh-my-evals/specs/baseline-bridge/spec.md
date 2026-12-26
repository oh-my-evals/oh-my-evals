# Optional evals-baseline bridge

## Purpose

Teams that already collect native evidence can ask the unchanged `evals-baseline` checker for an independent decision. Its decision and process exit are separate from the runner's advisory findings.

## ADDED Requirements

### Requirement: Invoke only the reviewed offline checker

The bridge SHALL be optional and require explicit approval for the exact pinned checker, invocation and inputs under the [execution rules](../execution-safety/spec.md). It SHALL use the unchanged checker's offline `check` operation with a protected expected treatment and JSON output. A treatment identifies the intended collection, not the subject being evaluated.

#### Scenario: Run without the bridge

- **WHEN** a user evaluates saved answers without requesting a baseline check
- **THEN** the runner needs neither the checker nor either producer framework and reports no external decision

#### Scenario: Request a protected check

- **WHEN** the user or CI provides the approved checker and reviewed inputs for one comparison
- **THEN** the bridge requests only that check, without installing software, launching Promptfoo or DeepEval, collecting new grades or recording a new reference

#### Scenario: The checker is unavailable or the approved invocation changes

- **WHEN** the pinned checker is missing, its identity differs or the requested inputs or permissions change after approval
- **THEN** the bridge does not substitute another checker or proceed on stale approval
- **AND** it reports the unmet prerequisite as non-success without inventing a checker decision or exit

### Requirement: Pass original native evidence without conversion

The bridge SHALL support only a genuine, complete native reference export and candidate export for the same reviewed profile: `promptfoo@0.125.1` or `deepeval@4.3.3`. It SHALL preserve the original bytes, including native errors and gaps, for the checker to assess. A complete file does not guarantee that every required check received a verdict.

#### Scenario: Compare two original exports

- **WHEN** an independent collector supplies the original files for one supported profile
- **THEN** the checker receives the same bytes the collector attested, without parsing and rewriting the files, filtering rows or repairing totals

#### Scenario: A report resembles native evidence

- **WHEN** a user has only a runner report, an aggregate, a cache, a hand-built imitation, mixed profiles or an unsupported producer version
- **THEN** the bridge cannot claim a supported comparison or create replacement exports, receipts or grades
- **AND** it never treats a [shared snapshot](../team-workflows/spec.md) as native evidence even if it contains a prior checker decision

### Requirement: Preserve the Promptfoo native run

For Promptfoo the bridge SHALL support the full JSON export with `metadata.promptfooVersion` equal to the string `0.125.1`, numeric `results.version` equal to 3, nonempty `results.prompts` and `results.results` arrays and the `results.stats` object.

#### Scenario: Check individual assertion results

- **WHEN** a graded row includes its provider, `testCase.vars`, `testCase.assert` and `gradingResult.componentResults`
- **THEN** the checker can use the complete named, flat assertion definitions and component scores and verdicts alongside the case, prompt and run totals
- **AND** a matching overall score cannot hide a new failure on a required assertion

#### Scenario: A partial export loses assertion identity

- **WHEN** only named score totals remain, the version is the string `3` or a component lacks the definition needed to identify its assertion
- **THEN** the bridge does not infer a supported grade from row position, explanatory text or aggregate scores

### Requirement: Preserve the unwrapped DeepEval single-turn run

For DeepEval the bridge SHALL support the original single-turn run object at the JSON root. It MUST contain `testCases` and `metricsScores` arrays and `testPassed` and `testFailed` counts. `conversationalTestCases` MUST be absent or an empty array. The independent receipt, not the filename, establishes the producer profile.

#### Scenario: Check a fully judged single-turn run

- **WHEN** each case has string `input`, absent, null or string `expectedOutput`, Boolean `success` and a `metricsData` array
- **THEN** the checker can match a judged metric by case and its `name`, numeric `threshold` and Boolean `strictMode`, with numeric `score` and Boolean `success` as separate evidence
- **AND** the native `metricsScores` summaries retain each exact `metric` name, the `scores` array and `passes`, `fails` and `errors` counts for reconciliation

#### Scenario: A nested run or conversation is supplied

- **WHEN** the only run is inside `testRunData`, or `conversationalTestCases` is null or contains turns
- **THEN** the bridge does not unwrap the file, discard conversations or claim single-turn compatibility

#### Scenario: A metric lacks a verdict

- **WHEN** a required metric has a score but no `success` value, or the native run records a metric error instead of a score
- **THEN** the bridge preserves the gap rather than deriving a verdict from the threshold, case result or summary

### Requirement: Keep control of the comparison outside the candidate

The trusted caller SHALL protect the checker, arguments including the expected treatment, working directory, environment, output channel, reference, controls, receipts and approval history from candidate changes. Only the candidate export may come from an untrusted source. Matching hashes alone MUST NOT establish review authority.

#### Scenario: Supply the reviewed control set

- **WHEN** the caller supplies the protected checker working directory
- **THEN** `manifest.json` defines the suite, revision, profile and required and diagnostic slots, each identifying a property in one trial
- **AND** `policy.json` binds the exact manifest and reference bytes by SHA-256, the reference treatment, required-slot rules and exceptions
- **AND** `evals-trust.json` binds the exact manifest and policy bytes by SHA-256 and supplies `referenceFile` as a plain filename in that directory, the reference and candidate receipts and independent approvals

#### Scenario: The candidate attempts to authorize itself

- **WHEN** a candidate, its repository or a shared pack supplies replacement controls, an approval or an alternative checker output channel
- **THEN** the bridge cannot use those claims to replace protected inputs or accept a decision from that channel

#### Scenario: A reference exception is requested

- **WHEN** a reviewed noncritical reference failure is otherwise eligible for an exception
- **THEN** only the checker's explicit policy exception and matching independent approval for the review, manifest, reference, slot and predicate can authorize it
- **AND** an old approval cannot excuse changed evidence, a hard breach or a missing required observation

### Requirement: Bind both exports to independent collection receipts

The bridge SHALL require the checker's protected collector receipts for both native files. Each receipt identifies the exact original bytes by `sha256`, the `treatment` and `profile`, and includes `scorers` and `errors`. The bridge MUST NOT generate proof from the files it is checking.

#### Scenario: Bind the intended collection

- **WHEN** the checker assesses a reference and a present candidate
- **THEN** the reference receipt must agree with the policy's reference digest and treatment, and both receipts must agree with the reviewed profile
- **AND** exactly one candidate receipt must bind the independently expected treatment and the candidate byte digest; CI pins the current collection's receipt, not a history of acceptable candidates

#### Scenario: Supply proof for every reviewed slot

- **WHEN** the collector attests the actual scoring work
- **THEN** each receipt's `scorers` contains exactly one proof with `id`, `scorer`, `version`, `caseRevision` and `predicateSha256` for every reviewed slot, including diagnostics even when the diagnostic observation is absent
- **AND** `errors` lists unique reviewed slot IDs for confirmed scorer throws that can look like grades, or an empty array when there are none

#### Scenario: A stale receipt appears to match

- **WHEN** a present candidate matches a different treatment's digest, a byte changes under the expected treatment or a diagnostic proof is missing
- **THEN** the bridge cannot accept the comparison as valid or try another receipt to obtain a pass

#### Scenario: A failed zero resembles a scorer exception

- **WHEN** Promptfoo records a failed zero for a required assertion
- **THEN** the bridge leaves the checker to distinguish a confirmed throw from a judged failure using the protected receipt, not a guess based on the score or free text

### Requirement: Preserve the checker decision and observed exit separately

The bridge SHALL accept only one valid `result/2.0` JSON decision from the protected invocation. It SHALL preserve the checker's `status`, declared `exit`, `findings`, `gains` and `outstanding` and record the observed process exit separately. It MUST NOT fold the checker into the runner's quality score, change its precedence or substitute the runner's exit for the checker's.

#### Scenario: Compare against the same direct check

- **WHEN** the pinned checker runs directly and through the bridge on the same protected inputs
- **THEN** both produce the same decision and observed exit, with precedence `INVALID` (2), `INCOMPLETE` (3), `REGRESSION` (1), then `PASS` (0)
- **AND** only `PASS` is a successful checker decision; a valid `REGRESSION` is not a launcher failure or an advisory pass

#### Scenario: Required evidence is incomplete

- **WHEN** a required candidate verdict is missing alongside a genuine regression and no invalid finding exists
- **THEN** the bridge retains `INCOMPLETE` and exit 3 with the regression finding still visible
- **AND** if the checker instead finds a binding defect in a present candidate, `INVALID` and exit 2 take precedence

#### Scenario: The output cannot establish a decision

- **WHEN** the checker fails to start, returns malformed or contradictory output, or declares `PASS` with a different observed exit
- **THEN** the bridge reports a separate operational or result-validation failure, retains any observed exit and accepts no checker verdict
- **AND** it does not echo untrusted process output or replace the failed check with the runner's own result
