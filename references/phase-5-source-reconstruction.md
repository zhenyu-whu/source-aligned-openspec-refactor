# Phase 5: Change-Scoped Source Reconstruction

Phase 5 runs after Phase 4 returns `accepted` or `adjusted`. Its job is to rebuild the original source material into final change/capability reading books so downstream `openspec-propose` and `openspec-apply-change` agents can read coherent source context rather than isolated atom rows or narrow source windows.

Phase 5 does not replace atom coverage. It derives readable source books from original source documents, Phase 3 global atoms, and Phase 4 final change packets. The global atom index remains the audit source of truth for obligation identity; final change packets remain the source of truth for ownership and artifact projection; reconstructed source books become the primary semantic reading surface for later proposal and implementation work.

Phase 5 MUST be performed by a fresh independent subagent. It may reread original source documents in full because it is relocating source content, not extracting new obligations. It must not edit Phase 2 source atom files, Phase 3 coverage files, the global atom index, Phase 4 mapping, or final change packets.

## Inputs

- `openspec/orchestrate/change-plan.md`
- `openspec/orchestrate/change-capability-anchors/index.md`
- `openspec/orchestrate/change-capability-anchors/obligation-atom-index.md`
- `openspec/orchestrate/change-capability-anchors/<change-slug>/<change-slug>.md`
- `openspec/orchestrate/change-capability-anchors/<change-slug>/capability-anchors/<capability-slug>.md`
- `openspec/orchestrate/phase-works/phase-1/source-doc-manifest.md`
- `openspec/orchestrate/phase-works/phase-2/source-obligation-atoms/index.md`
- `openspec/orchestrate/phase-works/phase-2/source-obligation-atoms/<source>.atoms.md`
- `openspec/orchestrate/phase-works/phase-3/source-doc-manifest.md`
- `openspec/orchestrate/phase-works/phase-3/source-doc-coverage/<source>.coverage.md`
- `openspec/orchestrate/phase-works/phase-3/coverage-review.md`
- `openspec/orchestrate/phase-works/phase-4/atom-plan-mapping.md`
- `openspec/orchestrate/phase-works/phase-4/alignment-final-report.md`
- User-specified source document roots or exact source paths.

## Outputs

Write the current Phase 5 packet directly under `openspec/orchestrate/phase-works/phase-5/`:

- `openspec/orchestrate/phase-works/phase-5/input-artifact-manifest.md`
- `openspec/orchestrate/phase-works/phase-5/reconstruction-plan.md`
- `openspec/orchestrate/phase-works/phase-5/source-relocation-map.md`
- `openspec/orchestrate/phase-works/phase-5/source-book-generation-log.md`
- `openspec/orchestrate/phase-works/phase-5/reconstructed-source-review-aid.md`
- `openspec/orchestrate/phase-works/phase-5/phase-5-agent-report.md`

When Phase 5 status is `reconstructed`, also write proposal-facing copies:

- `openspec/orchestrate/change-source-books/index.md`
- `openspec/orchestrate/change-source-books/source-relocation-map.md`
- `openspec/orchestrate/change-source-books/<change-slug>/source-book.md`
- `openspec/orchestrate/change-source-books/<change-slug>/capability-books/<capability-slug>.md`

Do not create pass-numbered or iteration-numbered Phase 5 subdirectories. If Phase 5 reruns after Phase 6 repair, update the current Phase 5 packet and promoted source books in place unless the user explicitly asks for archived history.

## Artifact Language Gate

Apply the skill-level Artifact Language Gate to every Phase 5 output. Table headers, IDs, enum/status values, paths, commands, exact source phrases, source quotations, code/API/DB/package symbols, filenames, capability ids, change slugs, and `GA-####` / `RS-####` identifiers may remain as-is. All agent-authored explanations, relocation reasons, source meaning interpretations, review notes, synthesis prose, evidence descriptions, and report summaries must be written in Simplified Chinese.

When copying original source text, preserve exact wording when it carries product, legal, UI, API, verification, or acceptance meaning. When adding explanation around copied text, write the explanation in Chinese.

## Reconstruction Model

Phase 5 introduces `RS-####` reconstructed source section IDs.

An `RS-####` row is not an obligation atom. It is a relocation unit that maps original source content into a final change source book. Each relocation unit must include:

- original source document path
- source line range or section locator
- source section title or semantic label
- production meaning classification
- related `GA-####` atoms, or a justified non-atom status
- canonical target change
- canonical target capability when applicable
- canonical target file and section
- optional cross-reference target files
- relocation status
- relocation reason

Relocation statuses:

- `relocated-canonical`
- `relocated-context`
- `cross-referenced`
- `reference-only`
- `background`
- `formatting-only`
- `prototype-only-not-production`
- `explicit-non-goal`
- `duplicate-source`
- `superseded`
- `blocked`

Every source section under the specified source roots must have exactly one canonical `RS-####` relocation row or a justified non-relocation status. Other change books may include a short contextual excerpt or pointer, but they must reference the canonical `RS-####` row instead of creating a second canonical owner.

## Scope Rules

Phase 5 may:

- reread original source documents to preserve full source meaning
- reorganize source content by final change and capability
- copy source wording, tables, examples, acceptance criteria, verification notes, explicit non-goals, and contextual background into reconstructed books
- write Chinese synthesis prose that explains how relocated source sections fit the final change
- create `RS-####` relocation IDs and maps
- cross-reference a source section from other change books when it constrains their design
- include future obligations as contextual or downstream constraints when Phase 4 classified them that way
- flag missing, broad, or conflicting source obligations for Phase 3 recheck

Phase 5 must not:

- edit Phase 2, Phase 3, or Phase 4 source-of-truth artifacts
- change final `GA-####` ownership, final artifact projection, capability advancement labels, or change order
- invent new production obligations outside Phase 3 normalization
- hide a direct atom in a source book for a different change
- treat source-book prose as permission to override final change packets
- drop source examples, negative cases, acceptance notes, or verification constraints merely because they are not standalone atoms
- create multiple canonical targets for one source relocation unit
- summarize away source details that a later implementation agent would need to avoid rereading the original docs

If source reconstruction exposes a production obligation not represented by a `GA-####` atom, an atom that is too broad for safe reconstruction, or a contradiction between source meaning and final ownership, return `Phase 5 Status: needs-coverage-recheck`.

## Reconstruction Method

1. Verify Phase 4 status is `accepted` or `adjusted`, final change packets exist, and root `change-plan.md` is the latest effective plan.
2. Write `input-artifact-manifest.md`, listing every input artifact, whether it was read, and any blocker.
3. Build a final change/capability reading order from `change-plan.md`, `change-capability-anchors/index.md`, and final change packets.
4. Read the Phase 3 source manifest and per-source coverage files to identify source documents, obligation-bearing sections, non-atom classifications, related `GA-####` atoms, and Phase 4 placement results.
5. Reread original source documents as needed to migrate full section meaning, not only atom summary text.
6. Create `reconstruction-plan.md`, explaining the change/capability book structure, relocation strategy, source-copy strategy, cross-reference strategy, and blocked areas.
7. Create `source-relocation-map.md` with one row per `RS-####` relocation unit.
8. Generate one `source-book.md` for every final change. The book must include enough source context for a later agent to propose and implement the change without routinely opening original source docs.
9. Generate capability source views for every capability directly advanced by the change.
10. Write `source-book-generation-log.md`, recording which source sections were written into which files and which cross-references were created.
11. Write `reconstructed-source-review-aid.md`, a compact checklist for Phase 6 reviewers.
12. Promote `source-relocation-map.md` and final source books to root `change-source-books/` only when Phase 5 can return `reconstructed`.
13. Write `phase-5-agent-report.md` with status, files written, source coverage summary, language-gate result, and blockers.

## Required Tables

`phase-works/phase-5/input-artifact-manifest.md` must include:

| Artifact | Required? | Read Status | Purpose | Blocker |
| --- | --- | --- | --- | --- |

`phase-works/phase-5/reconstruction-plan.md` must include:

| Change | Source Book Target | Direct Capabilities | Source Families To Relocate | Context Families To Reference | Reconstruction Strategy |
| --- | --- | --- | --- | --- | --- |

`phase-works/phase-5/source-relocation-map.md` and root `change-source-books/source-relocation-map.md` must include:

| RS ID | Source Document | Lines / Section | Source Meaning | Production Meaning | Related GA IDs | Canonical Change | Canonical Capability | Canonical Target | Cross References | Relocation Status | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

`phase-works/phase-5/source-book-generation-log.md` must include:

| Target File | Section | RS IDs Written | Related GA IDs | Content Strategy | Cross References Added | Notes |
| --- | --- | --- | --- | --- | --- | --- |

`phase-works/phase-5/reconstructed-source-review-aid.md` must include:

| Review Area | Expected Evidence | Files To Inspect | Known Risk | Suggested Phase 6 Check |
| --- | --- | --- | --- | --- |

## Source Book Requirements

Each `change-source-books/<change-slug>/source-book.md` must include:

### Book Identity

- Change slug
- Change title or closed-loop outcome
- Read this with the matching final change packet path
- Root relocation map path
- Phase 6 readiness status, initially `pending-phase-6`

### Source Reading Summary

| Source Family | Canonical RS IDs | Related GA IDs | Why This Matters For This Change |
| --- | --- | --- | --- |

### Reconstructed Source Content

Organize source content by final capability or workflow section. Each section must contain:

- canonical `RS-####` IDs
- related `GA-####` atoms
- migrated source prose, tables, examples, acceptance notes, or verification details
- Chinese explanation of how the source content constrains this change
- cross-references to canonical locations when the content belongs elsewhere but affects this change

### Contextual And Downstream Constraints

List source content that is not direct scope but affects design, data model, API contract, state machine, auth/privacy boundary, worker boundary, persistence format, or verification truthfulness.

### Non-Goals And Exclusions

List explicit non-goals, prototype-only source content, reference-only content, and deferred obligations that a proposal agent must not accidentally implement early.

### Evidence And Acceptance Source

Summarize source-backed verification, fixture, smoke, visual, or acceptance obligations using related `GA-####` atoms and original source context.

### Trace Appendix

| RS ID | Source Document | Lines / Section | Related GA IDs | Canonical / Cross-Reference |
| --- | --- | --- | --- | --- |

Each `change-source-books/<change-slug>/capability-books/<capability-slug>.md` must include a capability-scoped subset of the same content. It is a reading aid and must link back to the change source book and relocation map.

## Status

Phase 5 ends with exactly one status in `phase-works/phase-5/phase-5-agent-report.md`:

- `Phase 5 Status: reconstructed`
- `Phase 5 Status: needs-coverage-recheck`
- `Phase 5 Status: blocked`

Use `reconstructed` only when every source section has an `RS-####` row or justified non-relocation status, every final change has a source book, every directly advanced capability has a capability source view, `GA-####` IDs are preserved, and no reconstruction finding requires Phase 3.

Use `needs-coverage-recheck` when reconstruction finds missing, over-broad, conflicting, or ownership-inconsistent source obligations that Phase 3/4 must resolve before source books can be trusted.

Use `blocked` when source roots, document access, user decisions, or unresolved source conflicts prevent reconstruction.

