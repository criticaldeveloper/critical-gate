# Detector Catalog

For detector-specific quality boundaries, known blind spots, and coverage expectations, see
[detector-quality.md](detector-quality.md).

## Severity Levels

- `blocker`: should fail the gate by default.
- `high`: should fail the gate by default when evidence strength and rollout policy allow it.
- `medium`: should warn and appear in summaries; make it blocking only through explicit rollout
  policy or threshold changes after dogfooding.
- `low`: informational unless combined with other risk.

## Evidence Strength

Critical Gate treats evidence strength as part of the decision contract, not just display metadata.
The public JSON still includes the legacy `confidence` field for compatibility, but current values
are heuristic evidence-strength scores, not empirically calibrated probabilities.
The data and governance requirements for changing that claim are defined in
[evidence-strength-calibration.md](evidence-strength-calibration.md).

- `very-high`: `0.90` and above.
- `high`: `0.80` to `0.89`.
- `medium`: `0.60` to `0.79`.
- `low`: below `0.60`.

By default, only `blocker` and `high` findings can fail the gate. They must also clear the
detector's minimum evidence-strength threshold and the active rollout policy. Deterministic detectors with
concrete evidence, such as dependency additions, test weakening, secrets, rewrites, public API
removals, and high-evidence scope findings, can block when they meet their band. Architecture,
convention, co-change, and framework-pack guesses are observation-friendly by default unless
promoted through rollout policy, and even explicit promotion does not bypass the minimum evidence-strength
threshold.

The summary exposes evidence-strength decision counts:

- `blockingEligibleCount`: findings that can fail this run.
- `observationModeCount`: high-evidence findings kept observational by rollout policy.
- `confidenceSuppressedCount`: legacy field name for high or blocker severity findings that did not
  meet the minimum evidence-strength threshold.

The exported `calibrateFindingConfidence` function and `minimumBlockingConfidence` result field are
deprecated compatibility aliases. New integrations should use `calibrateFindingEvidenceStrength`
and `minimumBlockingEvidenceStrength`. Human reports use evidence-strength terminology only.

New JSON consumers should read `summary.evidenceStrengthSummary` and
`summary.policyApplied.evidenceThresholdSuppressedFindingIds`. Critical Gate also emits the legacy
`confidenceCalibration` and `confidenceSuppressedFindingIds` aliases for backward compatibility.

## Detector Maturity

Detector maturity is separate from severity, evidence strength, and rollout policy. It describes how much
trust the project currently has in a detector family or subtype.

- `experimental`: useful signal, but still advisory by default. These detectors need more
  cross-repository labels, false-positive boundaries, or repair-loop proof before they should block.
- `review`: deterministic evidence is strong enough for serious review and policy-enabled blocking,
  but external validation is still not enough to call it certified.
- `blocker-certified`: reserved for narrow detector subtypes that have frozen holdout evidence,
  extremely low false-blocker rates, complete missed-finding review, and repair guidance that has
  been validated in agent loops.

Current runtime output includes detector maturity in the applied policy summary. Maturity is
informational in this release: it does not by itself promote or suppress a finding. Rollout policy,
severity, and evidence-strength thresholds still decide whether a finding can fail the gate.

Current baseline:

- `review`: `dependency-addition`, `test-weakening`, `secret-path`, `api-surface`,
  `config-change`, `scope`, `rewrite`, and the `intent-coverage` finding subtype.
- `experimental`: `intent-verification`, `blast-radius`, `expected-companions`,
  `existing-solution`, `utility-reinvention`, `pattern-violation`, `required-checks`,
  `expected-artifacts`, `invariant-coverage`, and `repository-intelligence`.
- `blocker-certified`: none yet.

## Detector Run Status

Every CLI result can report detector execution status:

- `passed`: the detector ran and emitted no findings.
- `findings`: the detector ran and emitted findings.
- `skipped`: the detector was intentionally skipped.
- `insufficient-context`: the detector could not run meaningfully with the available repository
  context.
- `timed-out`: the detector exceeded its budget.
- `errored`: the detector threw an exception and the rest of the gate continued.

A degraded status such as `skipped`, `insufficient-context`, `timed-out`, or `errored` is not clean
pass evidence. Reports should show it separately from successful detector runs.

The scope detector uses `insufficient-context` for medium, large, or broad tasks where simple
path-keyword matching cannot prove the changed files are inside the intended boundary. That status
does not fail the gate by itself, but it tells reviewers and agents to provide a structured task
contract, ownership context, or explicit allowed and forbidden paths.

For medium and large tasks, scope also compares changed monorepo package ownership with explicit
task targets. It reports a package mismatch only when at least one other changed package aligns
with the task; otherwise it keeps an insufficient-context status. A provided contract with allowed
paths can fully evaluate the declared scope boundary. Forbidden paths are always enforced but do
not define the complete allowed scope by themselves. Package alignment alone does not claim
file-level scope certainty, and docs/tests remain eligible evidence inside package boundaries.
Paths explicitly allowed by a provided contract are excluded from package-ownership drift
inference; deterministic ownership heuristics must not contradict authoritative allowed paths.

Changed exported symbols from diff hunks can align a package when package naming alone does not
match the task. Relative import edges can justify an otherwise unaligned changed package as support
for an aligned package, but import connectivity does not upgrade the detector to a clean pass.
Path, history, and generic proximity edges are not sufficient to suppress package-scope evidence.
The import graph resolves relative imports plus exact and wildcard mappings from the root
`tsconfig.json` `baseUrl` and `paths`. JSONC comments and trailing commas are supported. Malformed,
extended-only, or unresolved alias configuration degrades to the remaining graph evidence instead
of failing the detector.

For small tasks, docs and tests are scope-relevant rather than automatically excluded. A support
file is accepted when its path or indexed heading/test/symbol tokens match the task, or when an
import, test-source, or history edge connects it to a changed task-aligned anchor. An unaligned
support file beside an aligned change produces medium review evidence. If no task-aligned anchor is
available, the detector reports insufficient context instead of treating the support file as clean.

When a provided task contract includes `allowed_paths` or `forbidden_paths`, the scope detector
enforces those paths directly and emits blocker findings for changed files outside the allowed set
or inside the forbidden set. These checks run before the small-task keyword heuristic, so explicit
contract paths still apply to broad or medium tasks. If both lists match the same file,
`forbidden_paths` take precedence to avoid duplicate findings.

Provided contracts also constrain experimental intent-verification, blast-radius, and
expected-companions heuristics. Explicitly allowed changed files are not reported as disconnected
blast-radius clusters, companions outside the declared boundary are not suggested, and negated
dependency, configuration, or test constraints are not interpreted as requested work.
Free-text intent preprocessing recognizes explicit English and Spanish negative constraint clauses.
For configuration scope specifically, phrases such as `without changing configuration` and
`sin modificar la configuración` prevent the prohibited config wording from being treated as
authorization for config changes.

## V1 Blockers

### Unrelated File Modifications

Goal: detect changes that do not fit the requested task.

Evidence:

- Task intent keywords and affected domain.
- Changed file paths.
- File roles: source, test, config, docs, generated, lockfile.
- Git co-change history.
- Expected blast radius estimate.

Initial implementation:

- Score changed files by path/topic similarity to task intent.
- Flag unexpected config, dependency, or architecture files in small tasks.
- Treat package manifest and lockfile removal-only changes as task-aligned support when the removed
  dependency is explicitly named by the task.
- Raise severity when unrelated changes combine with high LOC churn.

### Intent Coverage Underimplementation

Goal: detect diffs that are too small or too indirect to satisfy a concrete feature task.

Evidence:

- Strong implementation verbs in the task intent, such as add, create, implement, build, render,
  display, or show.
- UI-facing target terms, such as section, page, screen, site, component, gallery, portfolio, or
  works.
- Changed files and line-level churn.
- Whether the diff only contains tiny stylesheet value edits.

Current behavior:

- A task like `Add new section to the site to display works done` should not be satisfied by a
  one-line typography or color change.
- The gate emits a high-evidence `intent-coverage` finding when visible UI implementation is
  requested but only trivial stylesheet values changed.
- Explicit style tasks, such as `Adjust typography font weight for the works section`, are excluded
  so normal visual tuning remains low-noise.

### Dependency Addition Without Justification

Goal: block unnecessary or unexplained new dependencies.

Evidence:

- `package.json` dependency additions.
- Lockfile additions.
- Existing equivalent dependencies or local utilities.
- Whether the task asked for a dependency.
- Whether docs or PR text justify the dependency.

Initial implementation:

- Parse package manifest deltas.
- Compare before and after manifest dependency maps so unchanged neighboring dependencies are not
  classified as additions after comma or line-context shifts.
- Distinguish production and development dependencies.
- Require stronger justification for production dependencies.
- Treat a provided task contract invariant of `no_new_dependencies` as stronger than task-text
  justification and emit a blocker for any added dependency.
- Detect common native alternatives and existing utilities later.

### Required Checks Declared But Not Verified

Goal: make task-contract validation expectations visible without pretending Critical Gate executed
commands.

Evidence:

- Provided task contract `required_checks`.

Initial implementation:

- Emit one observation-mode finding when a provided contract declares required checks.
- Accept repeated `--check-ran` values from the CLI and compare them to required checks after
  whitespace normalization.
- Accept `--checks-report` JSON with `command`, `status`, and optional `exitCode` fields.
- Include each missing, failed, or unverified required command as evidence with `verified: false`.
- Do not fail the gate by default while check execution metadata is new; repositories can promote
  the detector through policy after calibration.

### Expected Artifacts Declared

Goal: make task-contract deliverables visible without guessing whether the diff satisfies prose
artifact descriptions.

Evidence:

- Provided task contract `expected_artifacts`.

Initial implementation:

- Emit one observation-mode finding when a provided contract declares expected artifacts.
- Include each artifact as evidence with `verified: false`.
- Do not infer missing artifacts from filenames or prose until a deterministic matcher exists.

### Invariant Coverage

Goal: expose task-contract invariants that still need manual verification or future deterministic
detector support.

Evidence:

- Provided task contract `invariants`.
- Current deterministic invariant support list.

Initial implementation:

- Treat `no_new_dependencies` as covered by the dependency detector.
- Treat `no_public_api_change` as covered by the API-surface detector.
- Treat `tests_must_not_weaken` and `no_test_weakening` as covered by the test-weakening detector.
- Treat `no_config_changes` and `configuration_unchanged` as covered by the config-change
  detector.
- Treat `no_secret_leaks` and `no_environment_leaks` as covered by the secret/path detector.
- Emit one observation-mode finding for provided invariants that are not deterministically enforced.
- Include each unenforced invariant as evidence with `enforced: false`.

### Silent Public API Change

Goal: prevent public exports and signatures from changing without acknowledgement.

Evidence:

- Exported symbol additions, removals, renames, or signature changes.
- API report diff.
- Committed `.critical-gate/api-surface.json` public API snapshot.
- Changelog, release note, docs, or explicit acknowledgement.

Initial implementation:

- Use TypeScript compiler APIs or API Extractor.
- Compare public export surface before and after diff.
- Flag public API changes without visible documentation or acknowledgement.
- Treat the task-contract invariant `no_public_api_change` as stronger than visible API
  acknowledgement and emit blocker findings for public API changes.

Current snapshot behavior:

- `critical-gate snapshot-api` generates a deterministic public export snapshot from package
  entrypoints, policy entrypoints, or explicit `--entrypoint` values.
- Normal `check` runs load `.critical-gate/api-surface.json` when present.
- Without a committed snapshot, export findings are limited to resolved public entrypoints when
  package metadata, policy, or fallback index discovery provides public-surface evidence.
- A readable package manifest that resolves no public entrypoints establishes an application-only
  surface; exported implementation symbols are not treated as package API. Repositories without
  package metadata retain conservative line-level fallback checks.
- Removed and added declarations with the same symbol identity are paired before classification.
  Known public entrypoints and framework contracts receive one signature-change finding rather
  than independent removal and addition findings.
- Snapshotted export removals and signature changes require snapshot, changelog, changeset, or
  migration evidence. Task wording alone is not enough for a committed public contract change.
- Added exports to a snapshotted entrypoint are reported unless the snapshot or release evidence is
  updated in the same diff.

### Test Weakening

Goal: detect tests made less capable while preserving green CI.

Evidence:

- Removed assertions.
- Assertion specificity decreases from behavior/value checks to generic existence checks.
- Rendering presence assertions replacing behavioral UI assertions.
- Weaker matchers.
- Removed test cases.
- Added `.skip`, `.only`, `todo`, broad mocks, or snapshot rewrites.
- Decreased mutation score later.

Initial implementation:

- Diff-level matcher and assertion heuristics.
- Test framework-aware patterns for Jest, Vitest, Playwright, and Mocha.
- Flag assertion deletion and skipped tests when deterministic evidence strength is high.
- Treat task-contract invariants `tests_must_not_weaken` and `no_test_weakening` as stronger than
  normal severity and emit blocker findings for detected test weakening.
- Score assertion specificity in changed hunks and flag high-to-low replacements such as
  `toHaveBeenCalledWith(...)` becoming `toBeInTheDocument()` or exact error checks becoming
  `toBeDefined()`.

### Secret Or Hardcoded Path Detection

Goal: block credentials, tokens, internal hosts, and environment-specific paths.

Evidence:

- Secret scanner output.
- Added strings in config and source files.
- Absolute system paths.
- Internal hostnames and URLs.

Initial implementation:

- Integrate existing tools where available.
- Add lightweight diff-only checks for absolute paths and suspicious env values.
- Never print secret values in full.
- Treat task-contract invariants `no_secret_leaks` and `no_environment_leaks` as stronger than
  normal severity and emit blocker findings for detected secret-like or environment-specific data.

### Config Change Without Explanation

Goal: catch operational or developer-experience contract changes with no visible documentation.

Evidence:

- Changes to build, lint, test, bundler, Docker, CI, infrastructure, or TypeScript config.
- Missing docs, ADR, changelog, or PR explanation.

Initial implementation:

- Classify config files.
- Detect contract-level edits.
- Warn or fail when config changes are unrelated to the task and undocumented.
- Treat task-contract invariants `no_config_changes` and `configuration_unchanged` as stronger
  than visible config explanation and emit blocker findings for detected config changes.

## P1 Detectors

### Rewrite For Small Request

Goal: detect large churn when the task is small.

Evidence:

- Task complexity estimate.
- Files changed.
- Added/deleted LOC.
- Percentage of file rewritten.
- Similarity of old and new file structure.

Output:

- Diff Cost Score contribution.
- High severity when combined with unrelated files or deleted tests.
- High severity for balanced rewrites under vague or generic task text such as `Update project`,
  because the task intent does not provide a reliable boundary for broad component churn.

### Existing Utility Already Available

Goal: catch utility reinvention.

Evidence:

- New helper files or utility functions.
- Existing local utilities with similar names or signatures.
- Import graph and nearby symbols.
- Exported symbol name, parameter count, return shape, folder role, and import count.

Initial implementation:

- Index utility-like files and exported helper names.
- Compare new helper names against existing utilities.
- Include symbol-level evidence so repair loops can reuse the existing solution confidently.
- Later use embeddings or LLM only for ambiguous semantic similarity.

### Repository Convention Violation

Goal: detect local naming or framework drift.

Evidence:

- Symbol names in touched folder.
- Existing framework usage.
- New framework or abstraction introduced by diff.
- Local file naming patterns.

Initial implementation:

- Build local naming profiles by folder.
- Flag rare names only when evidence strength is high and the symbol is newly introduced.

### Normal Change Model

Goal: use repository history as positive evidence for normal companion relationships before
flagging scope drift.

Evidence:

- Git co-change history.
- Source/test pairs.
- Component/story pairs.
- Translation/UI pairs.
- Config/docs pairs.
- Package manifest/lockfile pairs.
- Source/docs pairs.

Current companion relevance behavior:

- Historical companion findings require mature repository history and repeated pair support.
- Tiny self-contained component edits, such as copy or label changes, do not emit companion
  observations.
- Newly added Astro/Vue/Svelte components and simple page wiring for those components do not require
  external style or script companions by default.

Initial implementation:

- Build typed normal patterns from the same history index used for companion rules.
- Preserve raw co-change evidence and directed companion rules for compatibility.
- Add the normal pattern kind to expected-companion evidence when a missing file is a known normal
  relationship.
- Include known normal patterns in repository-intelligence evidence when a changed path appears with
  an unusual combination.
- Suppress repository-intelligence observations for focused UI presentation diffs when the task
  explicitly names the touched component or view surface and all changed files remain inside UI
  source or visual asset paths. This keeps sparse history from overriding clear task intent.
- Suppress history-derived companion prompts for tiny stylesheet value-only edits, because a
  one-line typography token change should not require broad historical docs or component companions.
- Suppress history-derived companion prompts for focused UI presentation and small default-state
  changes when the diff is self-contained in styles, UI components, pages, or tiny client scripts.
  This keeps visual polish and display-mode defaults from requiring historically paired route,
  config, or unrelated style companions when no structural behavior changed.
- Suppress low-signal generated, build, report, and evidence-output paths as historical companion
  targets. These files can co-change during dogfood or CI workflows, but they should not become
  required implementation companions for future feature work.
- Require a typed normal relationship before promoting historical co-change into a companion
  finding. Raw co-change remains repository evidence, but arbitrary file pairs are not repair
  requirements.
- Treat roadmap, plan, and backlog files as workflow metadata rather than historical companion
  sources or targets.
- Keep React framework companions limited to source/test coverage. Require the Storybook framework
  pack before suggesting stories, and use repository evidence rather than React itself to infer
  styling conventions.
- Accept `.test.ts`, `.test.tsx`, `.spec.ts`, and `.spec.tsx` as React test companions;
  tests do not need a JSX extension when they render through helpers.
- Suppress Critical Gate dogfood and journal Markdown targets. They are post-run review artifacts,
  not implementation companions for historically paired exports or configuration.
- Suppress history-derived companion prompts for data/content files when the diff only adds another
  record using the same existing object shape. Adding a new field, exported type, import, or schema
  still remains companion-relevant because the renderer or validation layer may need to change.

### Task Intent Quality Warnings

Goal: warn when the task text is too vague to form a reliable diff boundary.

Evidence:

- Very short task text.
- Generic phrases such as `fix bug`, `update code`, or `improve project`.
- Intent text with only generic maintenance words.
- Missing repository-specific target nouns.

Initial implementation:

- Emit a non-blocking `intentQuality` summary.
- Score task intent quality from `0` to `100`.
- Include deterministic suggestions in Markdown, PR comments, and JSON.
- Keep warnings separate from detector findings so vague task text does not fail the gate alone.

### Monorepo Ownership Context

Goal: identify package and workspace ownership before blast-radius and policy decisions.

Evidence:

- `pnpm-workspace.yaml`.
- Root package `workspaces`.
- `turbo.json`.
- `nx.json`.
- `lerna.json`.
- Root TypeScript path aliases.
- Changed file paths.

Initial implementation:

- Detect workspace globs from common monorepo manifests.
- Infer changed package owners from the current diff.
- Read changed package names from package-local `package.json` files.
- Capture root TypeScript path aliases as ownership context.
- Store the result in `context.monorepo` for downstream detectors and reports.

## P2 Detectors

### Duplicate Code

Use existing duplication tooling and intersect results with added diff lines.

### Dead Code

Use ecosystem tools and intersect findings with newly added files, exports, variables, and dependencies.

## Agent Smell Taxonomy

These are cross-detector patterns that should affect scoring:

- Agent rewrite: large file regeneration for a small request.
- Framework drift: introducing a new framework when the repo already uses another pattern.
- Utility reinvention: creating a helper when one already exists.
- Abstraction inflation: new classes, interfaces, factories, or layers for a simple change.
- Test theater: changing tests to match implementation rather than preserve behavior.
- Config wandering: touching build or CI files unrelated to the task.
