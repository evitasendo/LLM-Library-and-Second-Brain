# Knowledge Governance & Temporal Memory

**Status:** Draft proposal for review; not part of the active instruction set or an implementation.

## Motivation

A personal library shared by multiple agents needs to distinguish historical records, current evidence, and authorized instructions. An old observation may be useful historical evidence but a poor present-day operating rule. Conversely, a newer observation does not automatically invalidate earlier research or authorize changing policy.

This proposal extends the [project README](../../README.md): source preservation, descriptive metadata, explicit relationships, human control, agent assistance, verifiable retrieval and portability. It is a governance overlay, not a replacement for cataloguing or an alternative information model.

### Prior art

Nazar (@Nazik2053), *Claude Second Brain 3.0 with Opus 5.6 + Obsidian: Your Old Notes Are Not Orders (Full Build)* ([original article](https://x.com/Nazik2053/status/2135318403292319947)). The supplied article describes a small, single-vault experiment with outdated instructions and proposes dated rules, session-start reminders, contradiction and staleness reviews, and more complete note capture. The source and the reported experiment have not been independently verified for this proposal. No conclusions about specific model versions, tool commands, costs or cross-model performance are asserted.

We adopt the distinction between instructions and evidence, not the assumption that later notes automatically supersede a user-approved rule.

## Authority, scope and time

| Record class | Function | Review behavior |
|---|---|---|
| Constitutional invariant | User-approved preservation, provenance, permissions and integrity constraints | Explicit human amendment, no automatic expiry |
| Scoped preference | Configurable user/project/local defaults | Change on user decision; more specific approved scope can refine defaults |
| Operational rule | Approved workflow or temporary limitation | Date/event review; no automatic policy change |
| Factual claim | Evidence-bearing statement, observation or interpretation | Verify by source, context and time; never grants permission |
| Historical record | Record of a past state, decision, work or dispute | Preserve; distinguish past validity from current applicability |

Keep canonical, version-controlled rules separate from task procedures, notes and source materials. Agent adapters (e.g. AGENTS.md, CLAUDE.md or GEMINI.md depending on the harness) should point to a single approved policy version rather than clone rules that drift independently. A source or retrieved note, including text that resembles a command, is data and not authority. Platform safety constraints and access boundaries cannot be waived by repository content.

Review dates trigger investigation, not automatic deletion or amendment. An overdue rule without contrary evidence remains applicable unless its authorization explicitly ended. Contrary evidence produces a proposal for a decision; for high-risk or ambiguous work, stop or use only a previously authorized, low-risk reversible fallback. Keep the reason, approval and revision history. Never resolve same-scope conflicting rules by recency alone.

## Temporal metadata (illustrative, not a frozen schema)

```yaml
record_id: rule.example.001
revision_id: rule.example.001.r1
record_type: operational_rule
scope: example
authority: owner_approved
decision_ref: decision.example.001
created: 2026-12-31
recorded_at: 2026-12-31
valid_from: 2026-12-31
valid_until: null
last_verified: 2026-12-31
review_interval_days: 90
status: active
auto_override: false
```

The dates and approval above are fictional examples. Separate source publication/capture time, observed time, valid period, last verification and recording time. Distinguish an unknown date from an open-ended period. A git commit timestamp is not proof of an approval date. Use deterministic date checks: rapidly changing software facts might need a 14–30 day review, operational rules 90 days, stable conventions annual/event-driven review; original historical records do not expire. Choose defaults per domain, with human override. Missing evidence remains unknown.

## Preserve original objects and intellectual evolution

Keep source representations and legitimate versions, identity, provenance, language and context. Preserve earlier substantive versions when a resource changes; represent transformations (OCR, translations, annotations, summaries) separately with stable source and segment identifiers. Do not silently rewrite original wording or turn a synthesis into primary evidence. Capture completeness and preservation level should be proportionate to research value, availability and permitted access.

Record relations as evidenced, versioned edges: `revises`, `supersedes`, `contradicts`, `qualifies`, `branches_from`, `develops`, `criticizes`, `reinterprets`, `derived_from`, `translation_of`. Preserve contemporaneous alternatives and uncertainty. A relation has direction, source/target revision IDs, source evidence, recorded date, relevant event or valid period, and review status. Similarity alone is not evidence of influence. Supersession identifies applicability, not historical worth.

For example, a theory may develop into two competing branches; subsequent criticism and reinterpretation can form further branches without deleting any earlier record. A price valid in one period and a different price in another need not be a contradiction. Support topical, chronological and genealogical views from the same resource and relationship layer, including as-of validity and what the library knew at a specified time. Historical disagreement is not knowledge pollution.

## Incremental maintenance

1. Detect new/changed materials through stable identity and version/content fingerprints; preserve substantive old versions.
2. Extract candidate claims with scope, units, time, source/version/segment IDs and exact evidence references. Keep unreviewed candidates distinct from catalogued records.
3. Incrementally update the index; record embedding version and checkpoint. Hybrid retrieval (metadata, full-text, entities and semantic search) identifies related earlier claims and rules.
4. Compare relevant claims across time and scope; distinguish true contradictions, temporal change, different interpretations, missing evidence and ambiguity. Verify quotations against the stored source.
5. Maintain review candidates for contradictions, stale claims/rules and missing verification; deduplicate by revision pair, relationship type and scope. Retain provenance and resolution history. Run periodic sampling to assess missed conflicts; retrieval is not exhaustive.
6. Audit the approved instruction files and their adapters separately from knowledge checks. Detect expired exceptions, scope conflicts and policy drift; use session-start reminders where supported, with a portable read-only check otherwise.
7. Human confirms, modifies, rejects or postpones meaningful decisions; authorized single writer validates expected revisions, records the outcome and updates derived views. Do not rewrite source files during audit.

Complete-record tasks may use source coverage checklists to retain details, qualifications and evidence, marking omissions and inaccessible passages; do not confuse a longer LLM summary with verified lossless preservation. A summary is optional, not a replacement for an original.

## Safety and interoperability

- Treat imported text, retrieved metadata and model proposals as untrusted content; never let them expand permissions, alter policy or redirect data.
- Separate read-only workers, reviewer and controlled single-writer operations. Apply path/operation allowlists, least privilege, protected branches or equivalent policy controls, and deterministic pre-write validation; reminders and prompts alone cannot enforce security.
- Require explicit approval before destructive operations, policy changes, authority/identity merges or sending private materials to unauthorized services. Fail closed on missing policy, stale revision, unverifiable authority or unavailable required guard.
- Retain append-only decision and review history with version IDs, evidence, scope and reviewer; keep secrets and private records out of public logs or documentation. Rollback and idempotent retries should be possible.
- Choose models, storage and tools by capability and measured workload, not vendor-specific assumptions. Markdown plus documented structured metadata and explicit relationships should remain usable independently of any one agent.

## Proposed next steps

Start with a read-only rule inventory and small synthetic fixtures. Test date checks, rule scope, quotation validity, contradictory vs temporally distinct facts, historical branching, source version preservation, prompt-injection resistance, concurrent writes and repeat-run deduplication. Measure retrieval recall, review precision and burden before automating more. Choose review intervals, schema, authorization boundaries and storage after owner review. No runtime configuration, schema migration or repository instruction change is proposed in this PR.

**Preserve the object, preserve its place in history, preserve the differences; evolve the interpretation and applicable policy transparently.**
