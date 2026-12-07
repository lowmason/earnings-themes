# Stage 12 · Inductive and hybrid codebook

> Required next skill after design approval: writing-plans in a fresh session.

## Purpose and scope

Find themes in the pilot's training evidence, review what they add to the pilot
codebook, and re-code the complete training corpus under the approved next
version. Stage 12 delivers offline inductive discovery, an additive hybrid
codebook, and a version-bound re-code. It closes the Stage 12 portions of R9.1,
R9.3, R9.5, R10.3, and R12.3 in the [theme specification](evidence-linked-theme-extraction.md).

The owner chose an additive first version and approved the full-training-set
approach below. Carry forward v0's theme IDs, definitions, parent links, examples,
rules, and sector applicability. An approved theme may be a new root or a new
child under a valid parent. Existing themes retain their existing parents. When a
new child can be coded, the existing ancestor/descendant rules can change which
direct assignment a claim receives. Report the v1 decisions as a new run.

Grouping-only nodes, reparenting, changes to v0 definitions, scope splits,
structured exclusion routing, and new annotation dimensions require their own
contract decisions. Analytical family mappings remain a Stage 10 view. Gold
re-annotation, policy calibration, development-arm selection, and held-out
scoring belong to their later stages. The theme definitions themselves come from
the owner's evidence review.

## Approaches

- **Novelty first.** Cluster the valid v0 unmatched queue and look up related
  training evidence during review. This is a smaller reading task and inherits
  the v0 classifier's coverage. A pattern found only among matched or incomplete
  claims would need a separate route into review.
- **Full training set, with novelty used for review priority.** Run induction
  across all verified training claims, then overlay the v0 novelty pointers and
  coding status. This can recover patterns within existing themes. It requires
  review of overlaps and of groups that support keeping the current codebook.

The owner approved the second approach on the agent's recommendation. The
inductive methods receive a corpus of claims and evidence links without v0 theme
labels or novelty flags. The hybrid review uses their outputs, the v0 codebook,
and the novelty overlay to decide whether a proposal adds a distinct theme.

## Training intake and visibility

Use the pinned pilot and frozen issuer/time split from Stage 6. Admit exactly the
event IDs from `split.events_in(Partition.TRAIN)` and their pinned release
documents. Bind intake to the historical train `RunRecord` seal
`0ef1004fb3bdafe93677b3f460ab8cb0ad853f24219c2fc4af8b3b35752bd36f`, the
associated pass, and the canonical document and acquisition provenance that
[Plan 21 hands forward](plans/completed/21-feasibility-pilot-and-threshold-calibration-plan-b.md#handoff-to-later-stages).
Check the seal, train partition, event allowlist, event/document relationships,
and selected artifact bindings before opening source text or invoking a model.
Missing or extra events, substituted documents, mismatched hashes, and links
outside the admitted corpus refuse the intake. A documented partial downstream
outcome does not make verified extraction claims disappear.

Reuse the evidence and acquisition checks exercised by `pilot_reporting.load_run`
and `observations`. The general Stage 11 intake opens train and dev annotation
records to establish the historical evaluation gate. Extract or reuse the
train-scoped evidence checks under a narrow Stage 12 entry point. Use the sealed
Stage 11 record and committed report for historical lineage, and verify the
selected train artifacts against the current evidence. Stage 12 does not repeat
the Stage 11 annotation or calibration audit. In particular, `observations`'
gold and accepted-assignment projections are not the claim input. The 22
train per-theme rows in the [feasibility report](../docs/verification/pilot-v1-feasibility.md#train-per-theme-exact-f1)
are descriptive and may inform the owner's training review. Dev, test, and
excluded claims, text, labels, and metrics stay out of discovery, method
selection, and the approval packet.

Apply [GS13 and GS18](completed/pilot-codebook-split-and-gold-set-protocol.md#decisions)
through Stage 14's final test-gold drafting. Implementers and reviewers work
with invented fixtures, code, and safe metadata. The owner runs the protected
steps locally. Discovery model processes and the owner review use only admitted
training inputs. Gold-drafting sessions remain fresh and use their existing
brief, contracts, permitted frozen codebook, and assigned bundle. Their allowlist
excludes Stage 12 code, prompts, discovery outputs, review packets, and
re-coded results. The test partition stays sealed under GS18.

Keep source text, model claim wording, embeddings, model replies, and review
material in ignored, local artifacts. Protected command diagnostics carry IDs,
counts, hashes, and closed reasons. The existing project-wide wording guard is
an owner-run publication check with metadata-only output. Any broader scan it
performs remains outside discovery and supplies no content or design feedback
from another partition. See the [Stage 6 wording guard](completed/pilot-codebook-split-and-gold-set-protocol.md#wording-guard).

## Offline discovery and consolidation

The application-facing step prepares a checked local handoff. The clustering
aid and local LLM comparison consume it from an offline tool outside the
application import graph. Use the existing optional `embeddings` extra for
clustering. The default application install and import paths carry no clustering
dependency. Run the model-based comparison using a locally available checkpoint
and local execution, with an explicit model identity and bounded settings.
Dependency and checkpoint provisioning happen before protected execution. The
discovery runs themselves use saved inputs and no outbound service.

The handoff carries every verified extraction claim with its original evidence
edges, keyed by extraction run, `doc_id`, `claim_id`, and `quote_id`. Bind each
quote to its canonical hash, offsets, and locator, and reverify its span and
current document/mask binding. A novelty item must resolve to the same claim
and its original quote links. Record v0 coding status as review metadata.
Stage 11's `no_candidate` policy outcome makes these discovery leads. Owner
review establishes whether a passage supports a proposed theme and whether a
sample is suitable as an example or a hard negative.

Run embeddings and clustering on the saved claim wording and compare with a
local LLM consolidation pass over the same eligible claims. Freeze each
method's input digest, model and settings, ordering, and seed where applicable.
Allow saved-response replay for the LLM comparison. Its proposals refer to
supplied claim keys and obey a checked schema. A foreign key or changed link
refuses the output. Items outside a group remain available in an ungrouped
review list. Account for every input claim as processed, including ungrouped
claims, or omitted with a reason. The clustering pass must process the full
training set before freeze. The LLM pass attempts the same set within the run
bounds. If it is partial, compare the methods on the claims both processed and
include the coverage and omissions in the owner's review. This comparison can
support approval. A run with zero comparable claims leaves the comparison and
the freeze gate open.

Each group has review metadata and leaf claim references. Merges and nesting
preserve the complete set of original claim-to-quote edges. Two claims sharing
a quote remain two claims. Record opposing claims side by side and retain their
issuer, period, and wording so the owner can distinguish genuine disagreement
from a difference in scope. Neither the clustering label nor the LLM grouping
is a codebook definition or a pipeline assignment.

In the local review packet, prioritize groups containing novelty items and
make all evidence reachable. Compare the methods on corpus coverage, overlap
with v0, and which distinct, evidence-backed candidates the owner advances.
Cluster counts and owner judgments are in-sample discovery outcomes. The
packet supports dispositions of advance, merge, already covered, reject, or
needs more review, with a reason and links to group or claim IDs. The owner
writes the candidate definitions after adjudication.

## Approve and freeze an additive hybrid

Keep the original candidate draft and the owner's working copy locally. Start
from the exact approved v0 theme records and append the accepted additions.
Every new theme satisfies the existing `Theme` contract, including positive
examples and hard negatives. Examples are verified pointers into admitted
training bundles or explicitly labeled synthetic examples. A new codebook
version declares its parent version and hash, the training split and evidence
seal, and the reviewed discovery artifact hashes. Use the existing codebook
schema where it fits and keep extra discovery and lineage details in a sealed
manifest cited by the decision record.

Extend `codebook freeze` and validation to select the new version explicitly.
Preserve v0's existing default entry points and bytes. The preview gives the
candidate content hash. The owner records approval of that exact hash and the
addition rationale in an ADR, then freezes `codebooks/djia-pilot/codebook-v1.toml`
write-once. `codebook_hash` retains its existing exclusions for status, approval,
and its own hash. As required by P10-7 and T11-M1, take the drafting aid from the
kept draft and require a repository-relative `--adr` path confined beneath
`docs/adr/`. Record the actual drafting provenance, including human-only
authorship where applicable. Make any new convention for that provenance
version-specific and preserve v0's representation. The ADR and frozen codebook
carry pointers, hashes, and the owner's words and pass the wording guard before
publication. If no candidate is approved, record that outcome and leave the
new-version and re-code exits open.

## Re-code the declared corpus

The first re-code covers all 20 events in the pinned train partition. It is an
in-sample application of the approved hybrid. Use a new run ID and explicit
v1 content hash. Reuse the sealed extraction only after rebinding it to the
same canonical documents, masks, and provenance. Send every eligible claim
through the existing classifier and support-target path with the complete v1
book. The v0 coding and support cache entries do not satisfy v1 inputs. Use
saved responses only when their v1 bindings match. A protected run requiring
new replies uses the existing bounded local adapters under owner-approved run
settings. The replay-only `extract run` command can consume valid saved inputs;
the plan must account for generating v1 responses before relying on replay.

Write new version-bound classification, proposal, decision, and novelty
artifacts using the existing run contracts. Reverify them before publication.
Record coverage and per-event accounting, including unmatched, incomplete,
refused, and review outcomes. Apply the existing review-only path in the absence
of a policy validated for v1. Stage 12 requires versioned re-coding and truthful
coverage. It does not require a positive accepted-assignment count or a new
acceptance policy. Freeze v1 before any later arm consumes it. Version-specific
evaluation and eligibility are governed by the later stage.

## Builder decisions and exit checks

The agent proposes using the full training corpus as the initial re-code target,
keeping discovery lineage in a sidecar manifest, using current evidence and
coding contracts at both boundaries, and treating a no-policy run as review-only.
The agent also proposes allowing a disclosed partial LLM comparison over shared
processed claims after full clustering coverage.
The implementation plan chooses the clustering algorithm and fixed settings,
the local consolidation checkpoint and request bounds, the local review format,
the exact narrow entry points, and how to bind receipts to immutable artifacts.
Check these choices on invented inputs before protected execution.

| Requirement | Evidence for exit |
| --- | --- |
| R12.3 and GS13/GS18 | An invented train/dev/test/excluded manifest and read-spies show only the sealed train corpus reaches either method, review projection, or re-code. Wrong seals, mixed rows/configurations, and redirected source paths fail before non-train content can be read. A text sentinel cannot appear in command output, including refusals. |
| R10.3 | Invented groups with same-quote distinct claims, contradictory claims, and ungrouped items retain every original claim/evidence edge through grouping, merge, review, and draft lineage. Tampered or foreign links refuse. |
| R9.5 and offline comparison | A direct and transitive import check excludes clustering tooling from the application pipeline. A fixture run compares both methods on the same manifest and replays without a network service. A partial comparison identifies the shared subset and omissions, and zero comparable claims block freeze. A protected result records method coverage and the owner's review. |
| R9.1/R9.3 | An invented end-to-end check covers preview, ADR-bound approval, write-once freeze, and real version-bearing v1 coding artifacts. It catches a changed inherited theme, wrong ADR/hash/provenance, non-training example, stale v0 response, and inappropriate assignment acceptance. Preserve existing v0 freeze, validation, and historical receipts. |
| Pilot application | The owner approves a v1 ADR and supplies metadata-only receipts for the sealed discovery and re-code, with all 20 train events accounted for and the v1 version and hash in the coding artifacts. Report refusals and partial outcomes explicitly. Resolve any uncovered event or claim before claiming a full-corpus re-code. |

## Rollout

Roadmap: specs/evidence-linked-theme-extraction-roadmap.md, Stage 12

Plan the offline build and fixture checks before the owner-run pilot, and the
hash-bound approval before the re-code. When the stage exits hold, record the
approved book and ADR, discovery and re-code seals, scope and limitations in
the stage verification record. Mark Stage 12 complete and revalidate downstream
handoffs against what shipped. Later evaluation receives the frozen artifact and
safe provenance. Gold drafting receives only its existing allowlisted inputs.
