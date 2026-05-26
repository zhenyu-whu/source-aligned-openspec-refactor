# Phase 6: Reconstruction Coverage Review

Phase 6 runs after Phase 5 returns `Phase 5 Status: reconstructed`. Its job is to independently verify that reconstructed source books preserve the original source meaning and are safe as the primary downstream reading surface for `openspec-propose` and `openspec-apply-change`.

Phase 6 is not another plan-refit pass and not another atom extraction pass. It reviews consistency across original source documents, Phase 3 coverage, Phase 4 final ownership, and Phase 5 reconstructed source books. If the problem is only missing or distorted reconstructed prose, return `needs-reconstruction-repair`. If the problem shows atom coverage or ownership is wrong, return `needs-coverage-recheck`.

Phase 6 MUST be performed by a fresh independent subagent. The reviewer must not trust Phase 5 summaries alone; it must inspect original source documents and source-book content sufficiently to prove reconstruction coverage.

## Inputs

- User-specified source document roots or exact source paths
- `openspec/orchestrate/change-plan.md`
- `openspec/orchestrate/change-capability-anchors/index.md`
- `openspec/orchestrate/change-capability-anchors/obligation-atom-index.md`
- `openspec/orchestrate/change-capability-anchors/<change-slug>/<change-slug>.md`
- `openspec/orchestrate/phase-works/phase-3/source-doc-manifest.md`
- `openspec/orchestrate/phase-works/phase-3/source-doc-coverage/<source>.coverage.md`
- `openspec/orchestrate/phase-works/phase-3/coverage-review.md`
- `openspec/orchestrate/phase-works/phase-4/atom-plan-mapping.md`
- `openspec/orchestrate/phase-works/phase-4/alignment-final-report.md`
- `openspec/orchestrate/phase-works/phase-5/source-relocation-map.md`
- `openspec/orchestrate/phase-works/phase-5/source-book-generation-log.md`
- `openspec/orchestrate/change-source-books/index.md`
- `openspec/orchestrate/change-source-books/source-relocation-map.md`
- `openspec/orchestrate/change-source-books/<change-slug>/source-book.md`
- `openspec/orchestrate/change-source-books/<change-slug>/capability-books/<capability-slug>.md`

## Outputs

Write the current Phase 6 packet directly under `openspec/orchestrate/phase-works/phase-6/`:

- `openspec/orchestrate/phase-works/phase-6/input-artifact-manifest.md`
- `openspec/orchestrate/phase-works/phase-6/reconstruction-coverage-review.md`
- `openspec/orchestrate/phase-works/phase-6/source-section-reconciliation.md`
- `openspec/orchestrate/phase-works/phase-6/atom-source-book-consistency-review.md`
- `openspec/orchestrate/phase-works/phase-6/final-refactor-readiness-report.md`
- `openspec/orchestrate/phase-works/phase-6/phase-6-agent-report.md`

Do not create pass-numbered or iteration-numbered Phase 6 subdirectories. If Phase 6 reruns after Phase 5 repair or Phase 3/4/5 rerun, update the current Phase 6 packet in place unless the user explicitly asks for archived history.

## Artifact Language Gate

Apply the skill-level Artifact Language Gate to every Phase 6 output. Keep fixed table headers, field names, enum/status values, atom ids, relocation ids, paths, line ranges, capability ids, change slugs, relation tokens, and exact source phrases as required. Write all agent-authored review judgments, repair instructions, reasons, summaries, and readiness assessments in Simplified Chinese.

## Review Decisions

Phase 6 ends with exactly one status in `phase-works/phase-6/phase-6-agent-report.md`:

- `Phase 6 Status: reconstruction-complete`
- `Phase 6 Status: needs-reconstruction-repair`
- `Phase 6 Status: needs-coverage-recheck`
- `Phase 6 Status: blocked`

Use `reconstruction-complete` only when reconstructed source books preserve full source meaning well enough for downstream proposal and implementation work, every original source section is relocated/cross-referenced/classified, every direct atom appears in the correct source books, contextual constraints appear where needed, and there are no open repair findings.

Use `needs-reconstruction-repair` when Phase 5 can fix the problem without changing atom coverage or final ownership. Examples: source prose omitted from a book, source examples summarized too aggressively, canonical/cross-reference target wrong, `RS-####` row missing for a known source section already covered by atoms, unreadable change book structure, or language-gate failures.

Use `needs-coverage-recheck` when the defect indicates Phase 3 or Phase 4 must change. Examples: source obligation lacks a `GA-####` atom, one atom compresses multiple production obligations too broadly, final ownership contradicts original source meaning, direct/contextual status is wrong, or a final change packet omits a source-backed direct obligation.

Use `blocked` when source documents are unavailable, user decisions are required, source conflicts cannot be resolved, or the reviewer cannot establish completeness from available artifacts.

## Review Method

1. Verify Phase 5 status is `reconstructed` and all promoted `change-source-books/` files exist.
2. Write `input-artifact-manifest.md`, listing every input artifact, whether it was read, and any blocker.
3. Compare root `change-source-books/source-relocation-map.md` against `phase-works/phase-5/source-relocation-map.md`; they must match unless Phase 5 explicitly records a promotion difference.
4. Read Phase 3 source manifest and per-source coverage files to build the expected source section inventory.
5. Inspect original source documents, using full reads or targeted section reads sufficient to verify every source section and every obligation-bearing area.
6. For each original source section, verify it has one canonical `RS-####` row or a justified non-relocation status.
7. For each `RS-####` row, verify the canonical target file contains the source meaning, not merely an atom summary.
8. For each final direct `GA-####` atom, verify it appears in exactly the source books for its final owner change/capability, except where cross-reference/context handling is explicitly justified.
9. For contextual, preserve, downstream-constraint, evidence-only, and non-goal atoms, verify they appear in source books when they affect design truthfulness.
10. Verify source books include important examples, state relationships, negative cases, acceptance/verification notes, and explicit non-goals from original docs.
11. Verify capability source views are consistent with the change source book and do not introduce separate ownership claims.
12. Verify source books do not override Phase 4 final ownership, artifact projection, capability progression labels, or `GA-####` IDs.
13. Verify the source books are readable by Chinese reviewers and can guide `openspec-propose` without routinely reopening original docs.
14. Write review artifacts and the final status.

## Required Tables

`phase-works/phase-6/input-artifact-manifest.md` must include:

| Artifact | Required? | Read Status | Purpose | Blocker |
| --- | --- | --- | --- | --- |

`phase-works/phase-6/reconstruction-coverage-review.md` must include:

| Source Document | Original Read Scope | Relocation Coverage Summary | Source Meaning Preserved? | Missing / Distorted Content | Decision | Reason |
| --- | --- | --- | --- | --- | --- | --- |

`phase-works/phase-6/source-section-reconciliation.md` must include one row for every reviewed source section or relocation unit:

| Source Document | Lines / Section | RS ID | Related GA IDs | Canonical Target | Cross References | Relocation Status | Original Meaning Review | Repair Needed? | Review Judgment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

`phase-works/phase-6/atom-source-book-consistency-review.md` must include:

| Global Atom ID | Final Owner Change | Final Owner Capability | Artifact Projection | Expected Source Book Presence | Actual Source Book Presence | Context / Cross-Reference Handling | Consistency Judgment | Repair Or Recheck |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

`phase-works/phase-6/final-refactor-readiness-report.md` must include:

| Readiness Check | Result | Evidence | Remaining Risk | Required Next Step |
| --- | --- | --- | --- | --- |

The readiness report must explicitly cover:

- original source section relocation coverage
- direct atom presence in source books
- contextual/downstream constraint presence
- non-goal and exclusion preservation
- examples, acceptance notes, and verification details
- canonical vs cross-reference integrity
- language-gate result
- downstream read instructions for `openspec-propose`

## Repair Handoff

When returning `needs-reconstruction-repair`, Phase 6 must provide a targeted repair handoff:

| Repair ID | Problem Type | Source Evidence | Target File | Target Section | RS IDs / GA IDs | Required Repair | Why Phase 5 Can Repair |
| --- | --- | --- | --- | --- | --- | --- | --- |

Repair IDs may use `P6-REPAIR-####`. They are not source obligations.

When returning `needs-coverage-recheck`, Phase 6 must provide a Phase 3/4 handoff:

| Recheck ID | Problem Type | Source Evidence | Affected GA IDs / Missing Atom | Affected Change / Capability | Required Earlier Phase | Reason |
| --- | --- | --- | --- | --- | --- | --- |

Use `needs-coverage-recheck` sparingly. If the global atom index and final packets are correct but the source book is incomplete or confusing, return `needs-reconstruction-repair` instead.

