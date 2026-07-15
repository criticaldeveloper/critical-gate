# Virtual Tamagotchi And Blog 2.10.1 Evidence Analysis

## Scope

This review covers 12 newly collected Critical Gate 2.10.1 runs:

| Repository               | Reports | Findings | Useful | False positives | Missed | Repair attempts |
| ------------------------ | ------: | -------: | -----: | --------------: | -----: | --------------: |
| `tamagotchi`             |       6 |       19 |      0 |              19 |      0 |               0 |
| `criticaldeveloper-blog` |       6 |       40 |      0 |              40 |      0 |               0 |
| **Total**                |  **12** |   **59** |  **0** |          **59** |  **0** |           **0** |

Every run passed. The labels are complete, use Critical Gate 2.10.1, and record an explicit
missed-finding review.

## Finding Distribution

| Detector                  | False positives | Main pattern                                                                                                       |
| ------------------------- | --------------: | ------------------------------------------------------------------------------------------------------------------ |
| `blast-radius`            |              32 | Explicit icons, screenshots, downloads, post media, and prior evidence were split into unexpected clusters.        |
| `repository-intelligence` |              13 | Co-change history treated intentional docs, content synapses, and release files as suspicious.                     |
| `scope`                   |               5 | Reciprocal synapse edits and evidence support files were treated as unrelated to the post task.                    |
| `expected-companions`     |               3 | Existing `.test.ts` files were not accepted for `.tsx` components, and Cargo files prompted a JavaScript lockfile. |
| `api-surface`             |               2 | A component signature edit was reported as removing and adding the same export.                                    |
| `intent-verification`     |               3 | Release/config tasks produced missing dependency or config-tooling findings despite explicit intent.               |
| `secret-path`             |               1 | A distributable NSIS executable was scanned as if it were source text containing a secret assignment.              |

## Strongest Calibration Signals

### React test companions

Two Tamagotchi runs changed `TamagotchiShell.tsx` together with
`TamagotchiShell.test.ts`. Critical Gate still requested a React component test because the
companion used `.test.ts` rather than `.test.tsx`. Test companionship should be based on the
component stem and recognized test suffix, not whether the test contains JSX.

### Same-symbol API edits

The mini-game feedback task changed the existing `PetStage` component signature. API-surface
analysis emitted one removed-export and one added-export finding for the same symbol. A declaration
that remains exported should not be represented as two independent removals/additions. Public API
policy may still decide whether a signature change needs review, but identity matching must happen
before that decision.

### Explicit task artifacts

Thirty-two blast-radius findings concerned files directly implied by the task: Tauri icons, release
configuration, screenshots, post media, article downloads, and their owning content files. Typed
artifact relationships and explicit task-contract paths should connect these files before cluster
scoring. Broadly suppressing assets would hide real unrelated binary or media additions.

### Binary scanning

The Windows installer produced a `secret-path` finding from text-like bytes inside an executable.
Binary artifacts should receive metadata/path checks, but source-text secret assignment patterns
must not scan binary contents.

## Evidence Workflow Signal

Several Blog reports analyzed accumulated evidence and earlier task changes alongside the current
task. This inflated blast-radius and scope noise, especially in the cover-image run. Future cycles
should commit each completed task before starting the next, or use a staged/task-base run that
isolates only the current diff. These findings remain valid false-positive labels for the analyzed
diff, but they are weaker detector-calibration evidence than isolated task runs.

## Regression Work

This batch adds focused development fixtures for:

1. a `.tsx` React component changed with its colocated `.test.ts` companion;
2. an existing exported component whose signature changes without removing the symbol.

Existing fixtures already cover React without Storybook and broad coherent Astro visual tasks.
Binary secret scanning and explicit media/release artifact clustering should receive separate
fixtures after the current two identity/companion regressions are resolved.

## Next Cycle

1. Re-run React UI work after the test-companion and export-identity fixes.
2. Use task contracts for release assets, downloadable binaries, screenshots, and post media.
3. Keep each Blog evidence range isolated to one task.
4. Confirm binary deliverables are not parsed with source-text secret heuristics.
5. Continue collecting repair-loop evidence; this batch produced no useful repair prompt.
