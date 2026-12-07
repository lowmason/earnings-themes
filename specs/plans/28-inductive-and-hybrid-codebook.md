# Stage 12 Inductive and Hybrid Codebook Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: implement this plan task-by-task via subagent-driven-development (the default) — or executing-plans when your human partner chose inline execution at the handoff. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Discover candidate themes from the sealed pilot training claims, freeze an owner-approved additive v1, and re-code all 20 training events against that exact version.

**Architecture:** The application verifies the historical training evidence and emits a sealed local handoff with an independent review overlay. A repository tool performs both offline discovery methods. The owner reviews the results, approves the exact candidate and lineage hashes in an ADR, and directs the existing coding and support path with the frozen v1 and sealed extraction.

**Tech Stack:** Python 3.14, Pydantic, Typer, existing typed stores and caches, pytest, the optional `earnings-themes[embeddings]` extra, and the existing loopback llama.cpp transport.

**Spec:** [Stage 12 design](../inductive-and-hybrid-codebook.md), approved at `64957c18960227b2f15c98a4842c16831937f53e`. Also read the [system requirements](../evidence-linked-theme-extraction.md#r9--codebook), [Stage 11 handoff](completed/21-feasibility-pilot-and-threshold-calibration-plan-b.md#handoff-to-later-stages), and [Stage 6 protocol](../completed/pilot-codebook-split-and-gold-set-protocol.md#decisions).

Roadmap: specs/evidence-linked-theme-extraction-roadmap.md, Stage 12

## Global Constraints

- The only research input is `split.events_in(Partition.TRAIN)`, exactly 20 pinned release events, from Stage 11 train `RunRecord.content_hash` `0ef1004fb3bdafe93677b3f460ab8cb0ad853f24219c2fc4af8b3b35752bd36f`.
- GS13 and GS18 apply through Stage 14's final test-gold drafting. Engineering, review agents, and CI use invented inputs and safe metadata. The owner runs protected commands. Gold-drafting sessions retain their existing allowlist. Keep dev, test, and excluded content and metrics out of Stage 12 inputs and decisions.
- Keep source text, claim wording, vectors, raw model responses, packets, and drafts under ignored `data/runs/stage12/`. Diagnostics contain IDs, counts, hashes, and closed reasons. Use the owner-run whole-corpus wording guard solely at the publication boundary. Keep its output to counts and closed reasons.
- Retain the exact extraction claim grain and original quote edges. Check canonical hash, half-open offsets, locator, and current masks. A verified extraction claim is a lead for human review.
- Both inductive methods receive the same train handoff without v0 coding or novelty metadata. Clustering must account for every claim as processed, including ungrouped claims. A partial LLM run may support approval on a disclosed common processed subset. Zero shared claims keeps freeze open.
- Carry forward v0's complete, ordered theme records and rules. A new theme may be a root or a child under a valid parent. Preserve v0 bytes, default commands, historical receipts, and hash exclusions for `status`, `approval`, and `content_hash`.
- v1 writes once to `codebooks/djia-pilot/codebook-v1.toml`. Use the kept draft for drafting provenance and an ADR confined to repository-relative `docs/adr/` (P10-7 and T11-M1). A zero-addition outcome leaves freeze and re-code exits open.
- The first v1 run uses a new ID and all 20 training events. Rebind the old extraction and generate or replay properly bound v1 classification and support replies. Use the existing review-only decision path. Stage 12 authorizes no paid or outbound inference, acquisition, gold work, policy calibration, dev selection, or test access.
- Plan paths refer to the Stage 12 spec branch at `64957c1`. Execute from a clean worktree based on a revision containing that spec and the sealed Stage 11 implementation. Recheck the named seams if integrating other branches before execution.
- Plan 22 also names `tests/contracts/test_import_scan.py` and `docs/data-dictionary.md`. Preserve its gold-workbench contract checks and dictionary entries when integrating branches.

## Review Focus

1. A train-labelled selection whose path aliases a dev file refuses before a content reader or adapter sees it. Task 1.
2. Two claims share a quote, oppose each other, and arrive in different method groups. Both original edge sets are visible after an owner merge. Task 3.
3. A partial LLM run reports ungrouped claims and exclusions from the comparison distinctly. A zero-overlap run cannot advance to freeze. Tasks 2 and 4.
4. A candidate can keep the same codebook hash while its reviewed lineage changes. An ADR for the prior lineage cannot publish the new candidate. Task 4.
5. A v0 reply placed at the v1 cache path or a claim cut by an approved ceiling cannot silently count as a completed v1 re-code. Task 5.

## Decisions

- **D1** (owner, plan review, 2026-12-07): Approved Plan 28 for execution. Applied in: Global Constraints and Tasks 1–6.

## File Structure

| Responsibility | Proposed location |
| --- | --- |
| Shared strict discovery, group, and bounded sidecar records | `packages/earnings-themes/src/earnings_themes/discovery.py` |
| Train-only preflight, evidence binding and projection, Typer commands | `apps/earnings-pipeline/src/earnings_pipeline/stage12_intake.py`, `stage12_cli.py` in the same package |
| Embeddings and saved/live local LLM comparison | `tools/stage12_discovery.py`, `prompts/discovery/consolidate-1.md` |
| Review projection, immutable adjudication, and approved hybrid | `apps/earnings-pipeline/src/earnings_pipeline/stage12_review.py`, `stage12_book.py` in the same package |
| v1 re-code and local receipts | `apps/earnings-pipeline/src/earnings_pipeline/stage12_recode.py` |
| Owner verification and consumer contracts | `docs/verification/pilot-hybrid-v1.md`, `docs/data-dictionary.md` |

Each generated stage record carries `schema_version=1` and a checked
`content_hash` using `earnings_themes.records.sealed/checked`. Use
`FileSelection.sha256` or equivalent byte digests for referenced files.
Content seals identify the record's meaning. File hashes bind the exact saved
bytes. Validate both when reading a selected artifact. Stage directories and
cache children use confined paths, atomic writes, and no destructive retry.
In tests, `open`/byte-reader spies must include `Path.open` and the relevant
external store readers, alongside spies on adapters.

---

### Task 1: Bind and export the complete training evidence

**Files**

- Create: `packages/earnings-themes/src/earnings_themes/discovery.py`
- Create: `apps/earnings-pipeline/src/earnings_pipeline/stage12_intake.py`
- Create: `apps/earnings-pipeline/src/earnings_pipeline/stage12_cli.py`
- Modify: `apps/earnings-pipeline/src/earnings_pipeline/cli.py`
- Modify: `apps/earnings-pipeline/src/earnings_pipeline/pilot_reporting.py`
- Test: `apps/earnings-pipeline/tests/test_stage12_intake.py`

**Interfaces**

- `open_training(layout: Layout) -> TrainingIntake` uses the pinned
  production configuration and run paths below. A private seam receives a
  fixture seal and paths in tests. No CLI overrides for the training partition,
  run seal, source path, or event allowlist.
- `TrainingIntake` contains `config: WorkflowConfig`, `split: SplitManifest`,
  `run: LoadedRun`, and `inputs: WorkflowInputs`. `make_handoff(intake:
  TrainingIntake) -> tuple[DiscoveryIntake, ReviewOverlay]` rejects an invalid
  link. `earnings-pipeline stage12 intake --id ID` writes `intake.json` and
  `overlay.json` into `data/runs/stage12/ID/`.
- `DiscoveryIntake` contains split, historical run, pass, extraction, and
  provenance hashes, selected event IDs, and ordered claims.
  `ClaimKey` is `(extraction_run_id, doc_id, claim_id)`. A claim has its
  key, event ID, issuer ID, fiscal period, wording, and ordered edges with
  `quote_id`, canonical hash, offsets, element ID, exact locator digest,
  and mask IDs. Materialize and check the locator and quote wording against
  the bound bundle for local review.
- `ReviewOverlay` binds `intake_hash`, the v0 `CodebookReference`, and one
  row per claim with classification outcome or closed refusal, proposed
  v0 theme IDs, and nullable `novelty_id`. Validate novelty's original
  edges and classification provenance before emitting the row.

- [ ] **Step 1: Write failing intake and CLI tests**

  Create an invented split with one event per partition and a verified
  train run with a matched claim, a novelty claim, and a verified claim
  with an incomplete coding outcome. Use the helpers in
  `apps/earnings-pipeline/tests/test_pilot_reporting.py` and
  `test_pilot_workflow.py` for typed historical rows.

  ```python
  def test_intake_keeps_all_verified_train_claims(stage12_case):
      result, handoff, overlay = stage12_case.intake()
      assert result.exit_code == 0
      assert handoff.event_ids == (stage12_case.train_event,)
      assert tuple(row.key for row in handoff.claims) == stage12_case.train_keys
      assert tuple(row.novelty_id for row in overlay.rows) == (None, "novelty-1", None)
      assert overlay.intake_hash == handoff.content_hash
      assert stage12_case.protected_reads == stage12_case.train_files_read

  def test_mixed_or_redirected_intake_refuses_before_source_read(broken_intake):
      result = broken_intake.invoke()
      assert result.exit_code != 0
      assert "input_changed" in result.output
      assert broken_intake.protected_reads == []
      assert broken_intake.dispatched == []
      assert "protected-sentinel" not in result.output
  ```

  Parameterize the second test with a valid self-seal that is the wrong
  pinned seal, missing or extra events, a substituted document, a train
  reference into a dev folder, and a same-root symlink and hardlink.
  Add a corrupt locator, altered masks, and foreign novelty edge test.
  Assert `exit_code != 0`, no handoff or overlay publication, and no
  sentinel from parser/transport exceptions.

- [ ] **Step 2: Run RED**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_intake.py -q`. Expect missing Stage 12 API or command.

- [ ] **Step 3: Implement the train-only boundary**

  Read exactly `data/runs/pilot/train/run/run-record.json` and
  `data/runs/pilot/config/train.json`, with the pinned train pass at
  `data/runs/pilot/train/pass/pass.json`. Check the run seal and partition,
  exact split and derived split match, pass selector SHA, pass self-seal,
  mode, event IDs, and digest of the train config. The expected pass seal
  is `44a9337fd45895c2473b0a69c88d891cc27a356855559f4ce2936148e6b5eb3b`.
  Require the v0 selected bytes to match the pinned codebook, and the local input root
  `data/runs/pilot/inputs/pilot-v1-inputs-1` from Plan 21 D21-24.
  Before source reads, match every event/document against the pinned
  acquisition predecessor and require the exact
  `sources/<file_stem(event_id)>/{canonical.json,metadata.json,raw.bin}`
  layout. Check every selected path for confinement, no symlinks and no
  aliases via hardlink. Verify train-only paths and `run.json` file seals
  for the historical pass and run stores against their selectors. Allow
  only the fixed `train/pass/{extraction,support,alternative,proposals.json}`
  and `train/run/{support,coding}` locations under `data/runs/pilot/`.
  Bind the replay support manifest to the coding manifest's
  `support_run_hash` before opening support rows. Use the existing
  support hash algorithm in `coding.decide`. Require acquisition states
  to match the sealed configuration and current train release predecessors.

  Factor the evidence-only tail of `pilot_reporting.load_run` into
  `load_run_evidence(config: WorkflowConfig, record: RunRecord,
  passed: LoadedPass, policy: AssignmentPolicy | None) -> LoadedRun`.
  Preserve the existing reader's audit order and outputs. After preflight,
  reuse `load_pass`, `load_workflow_inputs`, `load_run_evidence`, and the
  acquisition provenance comparisons in `observations`. Bind the sealed
  historical run with `policy=None` for its documented `no_candidate`
  outcome. Never invoke `open_pilot`, read a gold/calibration file or
  project accepted observations. The historical train projection must
  contain every `StoredRun.claims` row. Use `support.resolve.exact_quote`
  on every linked quote, preserve the original order, and use the current
  verified endpoints and masks in each evidence record.

  Register `stage12 intake` with the closed-reason handling pattern of
  `pilot_commands.safe`. Do not print raw exceptions, user-supplied paths,
  Typer values carrying source text, record bodies, or model logs. Use
  `write_new` and accept only identical bytes when repeating the same ID.
  Other Stage 12 commands use the same diagnostic contract and fixed root.

- [ ] **Step 4: Run GREEN**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_intake.py apps/earnings-pipeline/tests/test_pilot_reporting.py apps/earnings-pipeline/tests/test_pilot_workflow.py -q`. Expect all to pass using invented fixtures only.

- [ ] **Step 5: Commit**

  Commit the six files above as `feat(stage12): bind discovery to sealed training evidence`.

### Task 2: Run two offline methods over the same handoff

**Files**

- Modify: `packages/earnings-themes/src/earnings_themes/discovery.py`
- Create: `tools/stage12_discovery.py`
- Create: `prompts/discovery/consolidate-1.md`
- Test: `tests/contracts/test_stage12_discovery.py`
- Modify: `tests/contracts/test_import_scan.py`

**Interfaces**

- `MethodRun` records `method` (`cluster` or `llm`), `intake_hash`,
  ordered input keys, model/settings/software and prompt/schema/reply hashes
  where applicable, `groups`, `ungrouped` processed keys, and `omissions`
  keyed by claim with closed reasons. `validate_method(intake:
  DiscoveryIntake, output: MethodRun) -> MethodRun` requires every input key
  exactly once across grouped, ungrouped and omitted; a group provides only
  leaf claim keys and optional local review labels. The evidence remains in
  the intake and cannot be supplied by a comparator.
- `cluster_claims(intake: DiscoveryIntake, embedder: Embedder, *,
  label_vectors: ClusterLabels | None = None) -> MethodRun`
  accepts a local encoder with pinned identity and `encode(texts:
  Sequence[str]) -> Sequence[Sequence[float]]`. `ClusterLabels =
  Callable[[Sequence[Sequence[float]]], Sequence[int]]` permits invented
  grouping in the base test environment. The default uses sklearn.
  `consolidate_claims(intake: DiscoveryIntake, runtime: Consolidator,
  replies: Path, *, mode: Literal["local", "replay"]) -> MethodRun` accepts
  the pinned identity, chat token counter, and optional loopback dispatch.
  `python -m tools.stage12_discovery {cluster,llm} --id ID` reads
  `intake.json` and writes `cluster.json` or `llm.json` under the same ID.
  Cluster takes `--embedding-root`. LLM takes `--mode local|replay`
  and local mode additionally takes `--models-root`.

- [ ] **Step 1: Write failing discovery and import tests**

  ```python
  def test_full_cluster_and_partial_llm_bind_the_same_claims(discovery_case):
      cluster, llm = discovery_case.run_methods()
      assert cluster.intake_hash == llm.intake_hash == discovery_case.intake_hash
      assert cluster.input_keys == llm.input_keys == discovery_case.all_keys
      assert cluster.omissions == ()
      assert cluster.ungrouped == (discovery_case.isolated_key,)
      assert llm.ungrouped == (discovery_case.ungrouped_key,)
      assert [(row.key, row.reason) for row in llm.omissions] == [
          (discovery_case.cut_key, "request_ceiling")
      ]
      assert discovery_case.replay() == llm
      assert discovery_case.replay_dispatches == 0
  ```

  Test foreign or duplicate reply keys, altered replay bindings, reply-supplied
  evidence fields, invalid vectors, a single claim, and a claim over both model
  context limits. For embeddings, instrument token chunks and assert the tail
  is encoded. For LLM, assert the indivisible overflow is a recorded
  `context_limit` omission. A spy on both method inputs must find neither
  overlay fields nor a v0 theme ID. Extend the AST scan to forbid imports of
  the tool, `sentence_transformers`, `sklearn`, and the clustering-only
  dependencies in the workspace members' source. Include function-local
  imports. Check a normal app/Stage 12 help in a subprocess without the extra.
  `test_sklearn_groups_nearby_fixture_vectors` uses the real clustering
  backend when installed, with no model files. Assert two nearly aligned
  vectors group and an orthogonal third stays ungrouped. Base installs
  skip only that case when sklearn is unavailable.

- [ ] **Step 2: Run RED**

  Run `uv run --locked --offline --no-sync --all-packages pytest tests/contracts/test_stage12_discovery.py tests/contracts/test_import_scan.py -q`. Expect missing methods or import boundary test.

- [ ] **Step 3: Implement the two methods**

  Cluster in canonical `ClaimKey` order with CPU `all-MiniLM-L6-v2` at
  revision `1110a243fdf4706b3f48f1d95db1a4f5529b4d41`. Verify a manifest of
  exact local checkpoint file hashes, including `model.safetensors`
  at `53aa51172d142c89d9012cce15ae4d6cc0ca6895895114379cacb4fab128d9db`.
  Load the local directory with
  `local_files_only=True` and `trust_remote_code=False`. Record the
  model and library versions. Use the tokenizer's verified 256-token
  model limit including special tokens. For long claims encode overlapping
  token windows with a 32-token overlap, average the window embeddings,
  and normalize the result. Pass tokenized windows to the local model
  pipeline directly so a decode/re-encode cycle cannot change their bounds.
  Encode in batches of 32. For two or more
  claims, use sklearn agglomerative average linkage, cosine distance,
  `n_clusters=None`, `distance_threshold=0.32`. No random step.
  Require finite nonzero vectors and complete coverage. Singletons are
  processed and ungrouped. Derive group IDs from method and sorted member
  keys. Freeze these settings before the owner accesses the corpus.
  [Pinned local embedding checkpoint](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/tree/1110a243fdf4706b3f48f1d95db1a4f5529b4d41),
  [weight checksum](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/blob/1110a243fdf4706b3f48f1d95db1a4f5529b4d41/model.safetensors).

  Reuse the existing Gemma checkpoint and tokenizer identity in
  `config/models/pilot-v1-gemma.toml`. Use the file checks and local
  `ChatTokenCounter` pattern from `model_runtime.py` and `LocalAdapter`.
  Read the actual pinned local files before dispatch, with literal loopback
  transport, no redirects, no proxy environment, and no loader fallback.
  Fix `temperature=0`, `seed=0`, structured JSON, a maximum of 24 claims
  per request, at most 64 single-attempt requests, `prompt_tokens <= 8192`,
  and `max_tokens=2048`. Count the complete chat template and reserve
  output against the model's 12288-token context. Use consecutive batches
  in canonical key order, splitting a batch at the token ceiling. A single
  oversized claim is omitted explicitly. The prompt treats claim wording
  as data, requests same-concept groups of supplied claim keys, retains
  opposing accounts, and permits ungrouped claims. No v0 labels, novelty,
  or source excerpts enter requests. The tool validates the response
  schema and membership before accepting any group. Foreign or changed
  references refuse the output. Request ceilings or local transport
  failures account for each omitted claim. LLM grouping is within batches.
  Owner merge, in Task 3, can span batches.

  Save raw response files locally, keyed by a digest of intake, checkpoint,
  full request including claim order, prompt/schema, and bounds. Seal a batch
  index with each raw response SHA or omission reason. Replay requires the
  exact bound index and verifies raw files before reading replies. Replaying
  checks completeness and schema again, with no runtime connection and no
  fallback dispatch. Identical results are idempotent. Keep v0 metadata and
  protected error text outside method artifacts and console output.

- [ ] **Step 4: Run GREEN**

  Run the Task 2 RED command again. Expect both method runs, replay, and the
  import checks to pass with invented inputs and stubbed adapters. Before
  protected runs, install the optional extra in the fixture-only
  environment and run `uv run --locked --offline --no-sync --all-packages
  pytest tests/contracts/test_stage12_discovery.py::test_sklearn_groups_nearby_fixture_vectors -q`.
  Expect one pass with the real backend.

- [ ] **Step 5: Commit**

  Commit the five files above as `feat(stage12): compare offline induction methods`.

### Task 3: Produce a lossless local review packet and adjudication

**Files**

- Modify: `packages/earnings-themes/src/earnings_themes/discovery.py`
- Create: `apps/earnings-pipeline/src/earnings_pipeline/stage12_review.py`
- Modify: `apps/earnings-pipeline/src/earnings_pipeline/stage12_cli.py`
- Test: `apps/earnings-pipeline/tests/test_stage12_review.py`

**Interfaces**

- `build_review(intake: DiscoveryIntake, overlay: ReviewOverlay, cluster:
  MethodRun, llm: MethodRun) -> ReviewPacket` binds all four seals. The
  packet records method coverage, common processed keys, omitted keys,
  novelty priority, v0 overlap, groups and ungrouped evidence.
- `render_review(packet: ReviewPacket, intake: TrainingIntake, *,
  reviewed: ReviewedDiscovery | None = None) -> str` resolves quotes
  against current bundles, checks locator hashes and renders the owner's
  opposition pairs once present.
- `adjudicate(packet: ReviewPacket, decisions: ReviewDecisions) ->
  ReviewedDiscovery` validates owner dispositions and checked edge
  closure. A decision has an owner reason, references group IDs or leaf
  keys, and can explicitly pair opposing keys. `advance`, `merge`,
  `already_covered`, `reject`, and `needs_more_review` are the allowed
  dispositions. A candidate ID refers to an advanced disposition.
  `ReviewDecisions` has the packet hash and ordered entries with
  `decision_id`, `disposition`, `reason`, `group_ids`, `claim_keys`,
  `earlier_decision_ids`, `hard_negative_claim_keys`, and `opposing_pairs`.
  All reference lists can be empty except that a decision needs at
  least one group, claim, or earlier decision. An advanced
  `decision_id` is the candidate ID.
- `earnings-pipeline stage12 review --id ID` rebinds the current intake,
  writes `review.json` and a local UTF-8 Markdown view `review.md`, and
  prints counts and seals. `stage12 adjudicate --id ID` reads owner
  `decisions.working.json`, stores a sealed `reviewed.json` bound to the
  exact packet and decision bytes, renders `reviewed.md`, and prints
  the resulting counts/hashes.
  For a revised sealed adjudication, use a new ID and the same checked inputs.

- [ ] **Step 1: Write failing evidence closure and partial comparison tests**

  ```python
  def test_merge_retains_opposition_and_shared_quote(review_case):
      packet, reviewed = review_case.merge_across_methods()
      candidate = reviewed.candidates[0]
      assert candidate.claim_keys == (review_case.rise, review_case.fall)
      assert candidate.opposing_pairs == ((review_case.rise, review_case.fall),)
      assert packet.edges_for(candidate.claim_keys) == review_case.original_edges
      assert review_case.shared_quote_refs(packet, candidate) == 2
      assert packet.ungrouped_keys == (review_case.isolated,)
      assert review_case.rendered_contains_both_attributions()
      assert "protected-sentinel" not in review_case.command_output

  def test_partial_comparison_identifies_common_claims_and_omissions(review_case):
      packet = review_case.partial_llm()
      assert packet.common_processed_keys == review_case.expected_common
      assert packet.llm_omitted_keys == (review_case.omitted,)
      assert packet.comparison_ready is True
  ```

  Test zero common, incomplete clustering, stale packet and overlay seals,
  unknown IDs, recursive merges, evidence-link injection, and a no-advance
  adjudication. Assert that an invalid adjudication writes no reviewed
  artifact, and a no-advance case seals a reviewed outcome with an empty
  candidate list. A case with novelty in one of two otherwise equal groups
  puts the novelty-bearing group first. Use changed evidence and store read
  spies to prove the packet can only resolve admitted train pointers.

- [ ] **Step 2: Run RED**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_review.py -q`. Expect missing review/adjudication behavior.

- [ ] **Step 3: Implement review and lineage**

  Compare by common processed-key intersection, counting ungrouped as
  processed and showing both omission ledgers. Show v0 overlap by existing
  assignment proposal/status, with an explicit novelty flag. Keep any
  claim outside a group reachable using the ungrouped/omission index.
  Sort novelty-bearing groups first, then stable method/group IDs. The
  Markdown view lists method memberships, original wording, issuer,
  fiscal period, exact local evidence and owner-recorded opposition side
  by side. Escape text/control characters so claims cannot create
  executable markup or links. The JSON is the lineage source. Resolve
  claims through one verified edge index; never replace a claim key by a
  quote ID, or discard conflicting claims, when taking a union. Merges
  may reference earlier adjudications as well as method groups. Resolve
  to a deduplicated ordered leaf-key set with full edge tuples inherited
  from intake. Preserve the selected evidence and reasons for each
  candidate and the method groups leading to it. Record which candidate
  ideas are advanced, covered, rejected or held so the owner can compare
  the methods by what the review supported.

- [ ] **Step 4: Run GREEN**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_review.py tests/contracts/test_stage12_discovery.py -q`. Expect all tests to pass.

- [ ] **Step 5: Commit**

  Commit the four files above as `feat(stage12): preserve evidence through owner adjudication`.

### Task 4: Preview, approve, and freeze the additive v1

**Files**

- Create: `apps/earnings-pipeline/src/earnings_pipeline/stage12_book.py`
- Modify: `apps/earnings-pipeline/src/earnings_pipeline/codebook_cli.py`
- Modify: `packages/earnings-themes/src/earnings_themes/codebook.py`
- Test: `apps/earnings-pipeline/tests/test_stage12_book.py`
- Modify: `packages/earnings-themes/tests/test_codebook.py`

**Interfaces**

- `HybridDraft` contains `drafting_aid: DraftingAid` and additions of
  `(candidate_id, theme: Theme)`. `build_hybrid(intake: TrainingIntake,
  reviewed: ReviewedDiscovery, kept: HybridDraft, working: HybridDraft,
  *, kept_sha256: str, working_sha256: str) ->
  tuple[Codebook, HybridLineage]` uses the approved v0 base and the aid from
  the kept copy. `HybridLineage` is metadata-only and binds v1 candidate
  content hash, v0 reference, pin and split, historical train run and pass,
  extraction and evidence-intake hashes, both method seals, review and
  adjudication seals, kept and working file hashes, and a theme-ID to
  reviewed-candidate-ID mapping. It carries comparison coverage counts.
- `codebook freeze --version 1 --id ID` previews the exact candidate and
  lineage hashes from `codebook.draft.toml` and `codebook.working.toml`
  under the selected Stage 12 directory. With `--adr`, `--approver`,
  and `--approved-on YYYY-MM-DD`, the same command validates and publishes
  `codebooks/djia-pilot/codebook-v1-lineage.json` and
  `codebooks/djia-pilot/codebook-v1.toml`. Require the ADR to declare
  standalone fields `Codebook content hash: <hash>` and
  `Stage 12 lineage hash: <hash>`, and an `## Approved additions` table
  with exactly one approved theme ID and nonempty owner rationale per
  addition. The ADR is owner authored under `docs/adr/`.
- `load_frozen_v1(intake: TrainingIntake) -> tuple[Codebook, HybridLineage]`
  validates the safe committed artifacts, parent, split, exact pointers,
  and ADR. `codebook validate --version 1` uses it and outputs safe
  metadata. Keep imports inside the v1 command branch to avoid a cycle
  with the Stage 11 readers. Later stages can use the normal typed
  codebook loader and safe lineage without accessing the discovery
  packet. Existing v0 command defaults and hooks stay in place.

- [ ] **Step 1: Write failing freeze and compatibility tests**

  ```python
  def test_v1_preview_and_owner_freeze_keep_v0_bytes(hybrid_case):
      draft_hash, lineage_hash = hybrid_case.preview()
      assert not hybrid_case.v1_path.exists()
      assert hybrid_case.freeze_with_adr(draft_hash, lineage_hash).exit_code == 0
      book, lineage = hybrid_case.read_v1()
      assert book.codebook_version == 1
      assert book.content_hash == draft_hash
      assert lineage.content_hash == lineage_hash
      assert book.themes[: len(hybrid_case.v0.themes)] == hybrid_case.v0.themes
      assert book.rules == hybrid_case.v0.rules
      assert book.drafting_aid == hybrid_case.kept_aid
      assert hybrid_case.v0_path.read_bytes() == hybrid_case.original_v0_bytes
      assert hybrid_case.repeat_freeze_keeps_both_files()

  def test_old_adr_refuses_same_book_with_new_review_lineage(hybrid_case):
      first_book_hash, first_lineage_hash = hybrid_case.preview()
      second_book_hash, second_lineage_hash = hybrid_case.revised_review_preview()
      assert first_book_hash == second_book_hash
      assert first_lineage_hash != second_lineage_hash
      assert hybrid_case.freeze_with_adr(first_book_hash, first_lineage_hash).exit_code != 0
      assert not hybrid_case.v1_path.exists()
  ```

  Use separate fixture IDs for separate adjudications. Parameterize
  refusals for zero common claims, no approvals, changed inherited theme
  or rules, duplicate IDs, invalid parent/cycle, a foreign or off-candidate
  pointer, non-synthetic free text, missing kept draft, attempted editing
  of kept provenance after preview, absolute/traversing/symlink ADR,
  wrong exact hash fields, missing addition rationale, and differing
  overwrite. Spy on the wording guard to verify it checks the book and
  ADR only for publication and writes neither on a wording refusal. Check
  its console never emits the protected sentinel. Add invented fixture
  tests that call v0 freeze/validate without new flags and compare their
  bytes and exit outcomes.

- [ ] **Step 2: Run RED**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_book.py packages/earnings-themes/tests/test_codebook.py -q`. Expect missing explicit v1 freeze/validate behavior.

- [ ] **Step 3: Implement hash-bound hybrid publication**

  Copy the complete v0 theme tuple and rules. Append the owner-advanced
  additions in working-draft order. Map each to exactly one reviewed
  candidate. New non-synthetic examples must use an exact, currently
  verified edge in the candidate's training evidence or an explicitly
  referenced hard-negative claim from its reviewed disposition. Validate
  the existing `Theme`, hierarchy, and `ExamplePointer` contract over the
  full book. Drafts carry pointers for such examples. Synthetic examples
  use the existing explicit synthetic flag. Copy `drafting_aid` only
  from kept bytes, seal that hash on the first preview, and require it
  on later previews/publication under the same ID. A human-authored v1
  records `model_id="human-only"` and the actual draft date. Existing
  drafting-aid values and version serialization remain valid for v0.

  Add `expected_version: int = CODEBOOK_VERSION` to
  `validate_codebook`. The new path constructs v1 from typed inherited
  records and uses the same `codebook_hash`, contract validation and
  serialization as v0. Separate preview from publication. Preview records
  the checked working selection and the two hashes locally. Publication
  recomputes both from current inputs, loads the confined ADR, and
  requires one exact declaration of each hash and matching rationale
  rows. Validate the explicit date and approver. Before either output
  write, run the existing Stage 6 wording check on the candidate book
  and the complete ADR. Keep that guard outside discovery and suppress
  free-text diagnostics, affected event IDs, and matching strings from
  its broader scan. Check existing output bytes and write the lineage
  first and the book last under a local publication lock. Identical
  retries finish an interrupted publication. A lineage file without its
  book does not validate as frozen. Revalidate by reading public outputs
  back, including the ADR approved field and current parent.

- [ ] **Step 4: Run GREEN**

  Run the Task 4 RED command and `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_cli.py apps/earnings-pipeline/tests/test_stage6_cli.py -q`. Expect v0 compatibility and v1 approval/refusal checks to pass on invented fixtures.

- [ ] **Step 5: Commit**

  Commit the five files above as `feat(stage12): freeze an ADR-approved additive codebook`. Actual v1 and its ADR are owner outputs in Task 6.

### Task 5: Re-code all admitted training claims with a bounded local runtime

**Files**

- Create: `apps/earnings-pipeline/src/earnings_pipeline/stage12_recode.py`
- Modify: `apps/earnings-pipeline/src/earnings_pipeline/stage12_cli.py`
- Test: `apps/earnings-pipeline/tests/test_stage12_recode.py`

**Interfaces**

- `RecodeSettings` binds new run ID, frozen v1 hash, intake and lineage
  hashes, mode-independent `CodingCeilings` and `SupportCeilings`, and the
  pinned Stage 11 runtime manifest and model identities by hashes. Read
  the owner-approved settings from
  `data/runs/stage12/ID/recode-settings.json`. Every ceiling is explicit.
  Propose Stage 11 D21-12's starting values, opening no allowance until the
  owner approves the new settings digest. For coding use 2/128/2560
  requests per claim/document/run and 1572864/31457280 tokens per
  document/run. For support use 16/2048/40960 scorer calls and
  8/1024/20480 judge calls per target/document/run, and
  6291456/125829120 judge tokens per document/run.
- `recode_training(intake: TrainingIntake, book: Codebook, lineage:
  HybridLineage, settings: RecodeSettings, runtime: WorkflowRuntime, *,
  mode: Literal["local", "replay"], output: Path,
  support_ready: Callable[[], None], now: Callable[[], datetime]) ->
  RecodeReceipt` uses the existing coding/support stores. The runtime
  must carry no assignment policy. A separate validated receipt reader
  rechecks all bound phases before returning coverage.
- `earnings-pipeline stage12 recode --id ID --mode local|replay` accepts
  `--models-root` in local mode and the owner-confirmed
  `--approved-settings-hash` in both modes. `recode-preview --id ID`
  checks the settings and v1 inputs and prints the canonical settings
  digest and ceilings without constructing a runtime.
  `recode-status --id ID --mode local|replay` verifies and reports the
  selected output without constructing a runtime. Console output exposes
  counts, artifact hashes, phase status and closed reasons.

- [ ] **Step 1: Write failing v1 re-code tests**

  ```python
  def test_recode_reuses_extraction_and_publishes_real_v1_rows(recode_case):
      result, receipt = recode_case.local_run()
      assert result.exit_code == 0
      assert recode_case.extraction_dispatches == 0
      assert recode_case.classifier_keys == recode_case.train_claim_keys
      assert recode_case.support_target_ids == recode_case.classifier_target_ids
      assert receipt.event_ids == recode_case.train_event_ids
      assert receipt.source_extraction_hash == recode_case.historical_extraction_hash
      assert recode_case.published_coding.record.codebook.codebook_version == 1
      assert recode_case.published_coding.record.codebook.content_hash == recode_case.v1.content_hash
      assert {row.target.codebook for row in recode_case.published_coding.proposals} == {recode_case.v1_ref}
      assert {row.codebook for row in recode_case.published_coding.decisions} == {recode_case.v1_ref}
      assert {row.codebook for row in recode_case.published_coding.novelty} == {recode_case.v1_ref}
      assert recode_case.published_coding.assignments == ()

  def test_stale_v0_reply_and_ceiling_cut_are_never_full_recode(recode_case):
      local, local_receipt = recode_case.run_with_claim_cut()
      assert local_receipt.status == "partial"
      assert local_receipt.uncovered_claims == 1
      replay = recode_case.replay_with_stale_v0_entry()
      assert replay.exit_code != 0
      assert recode_case.replay_dispatches == 0
      assert not recode_case.full_replay_receipt_exists()
  ```

  Also exercise a matching saved-v1 replay that emits version-bearing rows
  with zero dispatch, a partial extraction event with valid claims, a
  train event with zero eligible claims, support budget exhaustion,
  per-event incomplete/refused/review/unmatched outcomes, a policy
  injection, wrong settings hash, and corrupt store/receipt bytes.
  Assert non-train reads or extraction callbacks are absent. Exercise
  stopping after a published proposal and resuming the same support
  checkpoint without recoding. An interrupted phase with unsealed
  attempts and a mismatched settings hash both fail before dispatch.

- [ ] **Step 2: Run RED**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_recode.py -q`. Expect missing re-code API or command.

- [ ] **Step 3: Implement narrow local and replay paths**

  Re-use `open_training` and `load_frozen_v1` before constructing adapters.
  Require the pinned local manifest, matching cached/actual model identities,
  no hosted transports, and no v0 acceptance policy. Rebind the sealed
  `StoredRun`, bundles, masks and acquisition provenance into
  `SupportSources` with the frozen v1 book. Verify every original claim
  key matches the Stage 12 intake projection. Derive new run IDs for
  proposal/coding and support from the approved run ID. Use canonical
  stored claim order for both live and replay of coding.

  Use `propose_run`, `ProposalSnapshot`, `assess_run`,
  `write_support_run/read_support_run`, `finalize_coding` with
  `policy=None`, and `write_coding_run/read_coding_run`. The re-code
  performs no extraction, analysis publication, or acquisition transition.
  Use explicit v1-only cache roots under the selected ID, separate from
  v0 caches, and the existing version-bearing request keys. Local mode
  builds the bounded Stage 11 runtime from the selected model manifest,
  with the existing operator checkpoint between classification and
  support. Replay uses `replay_runtime` and the same approved v1 inputs
  and caches. A cache miss, model mismatch, or wrongly bound eligible
  reply leaves no successful replay receipt. `extract run` is
  replay-only and supplies no responses for this operation.

  Under a per-ID process lock, bind settings and phase receipts before
  use. Keep `recode/local/` and `recode/replay/` immutable and distinct.
  Resume a sealed completed phase by reading it back and rechecking its
  bindings. If a crash left a started phase with no sealed result, refuse
  further dispatch under that ID. Preserve its bytes and counts, and
  require the owner to approve a replacement ID and remaining allowance
  before a retry. At the classifier/support boundary, an operator stop
  before the support phase starts is resumable via the sealed proposal.

  Verify both stores with their existing public reverifiers and compare
  proposal target IDs and codebook references before sealing a receipt.
  Use a coverage row for every pinned event, even with no claims.
  Record source coverage, eligible/requested/classified claims, unmatched,
  incomplete and refused claims, and support/decision outcomes. Count a
  no-theme/unmatched classifier result as an applied claim. Account for
  failed-closed results from a fully attempted model path in the
  incomplete/refused outcomes. Count undispatched claims or required
  targets cut by ceilings or interruption as uncovered. Report partial
  coverage when anything is uncovered, while retaining available evidence
  and outcomes. Give each refusal
  and stage boundary closed diagnostic reasons. Keep source extraction
  limitations separate from coverage of eligible claims under v1.

- [ ] **Step 4: Run GREEN**

  Run `uv run --locked --offline --no-sync --all-packages pytest apps/earnings-pipeline/tests/test_stage12_recode.py apps/earnings-pipeline/tests/test_pilot_workflow.py apps/earnings-pipeline/tests/test_extract_cli.py -q`. Expect v1 live/replay fixture coverage and existing replay contracts to pass.

- [ ] **Step 5: Commit**

  Commit the three files above as `feat(stage12): recode sealed training evidence under v1`.

### Task 6: Verify the integrated fixture and run the protected owner gates

**Files**

- Test: `tests/integration/test_stage12_hybrid.py`
- Create: `docs/verification/pilot-hybrid-v1.md`
- Modify: `docs/data-dictionary.md`
- Create at owner approval: `codebooks/djia-pilot/codebook-v1.toml`
- Create at owner approval: `codebooks/djia-pilot/codebook-v1-lineage.json`
- Create at owner approval: `docs/adr/0008-adopt-codebook-v1-as-the-pilot-hybrid.md`, using the next free ADR number if 0008 has been taken on the execution branch.

**Interfaces**

- The integrated fixture calls the production entry points on an invented
  split and stub runtimes. The owner follows the same command sequence
  against the pinned research setup from the owner checkout.
- The public verification record includes approved version and hash,
  ADR, both method coverage counts, reviewed and re-code seals, all-20
  train accounting, phase outcomes, and observed limitations. It
  contains no protected content, names of local/private artifacts, or
  acceptance-policy claims.

- [ ] **Step 1: Write the integrated acceptance fixture**

  ```python
  def test_owner_path_produces_sealed_hybrid_recode(stage12_fixture):
      result = stage12_fixture.run_owner_commands()
      assert result.exit_codes == (0,) * len(result.exit_codes)
      assert result.published_versions == (0, 1)
      assert result.coding_hash == result.approved_book_hash
      assert result.lineage_hash == result.adr_lineage_hash
      assert result.seen_events == stage12_fixture.train_events
      assert result.dev_test_excluded_reads == ()
      assert result.hosted_dispatches == 0
      assert "protected-sentinel" not in result.merged_output
  ```

  Include an early freeze attempt before adjudication and assert
  `exit_code != 0` with no public artifacts. Cover review and re-code
  with non-train paths backed by read spies. Do not weaken pin constants
  through CLI flags for this fixture.

- [ ] **Step 2: Run the integrated fixture**

  Run `uv run --locked --offline --no-sync --all-packages pytest tests/integration/test_stage12_hybrid.py -q`. Expect fixture pass after Tasks 1–5. If an entry point is disconnected, record the failing command and fix the owning task before continuing.

- [ ] **Step 3: Write the owner runbook and data dictionary rows**

  Document the commands from Steps 5–7, artifact paths and row grains,
  input and output seals, version selector, review-only semantics,
  interruption handling, and the Stage 14 consumer path. Include valid
  invented examples of `decisions.working.json`, both `HybridDraft`
  files, the ADR hash declarations and reason table, and
  `recode-settings.json`. Describe the
  fixed discovery settings as exploratory and the LLM's within-batch
  operation. Include no performance or coverage results until measured.

- [ ] **Step 4: Run the offline engineering gate and commit it**

  From a clean implementation worktree without the ignored pilot store,
  run the commands below. Expect Ruff and the default offline tests to
  pass. Existing tests that require owner-only artifacts must skip
  visibly. Ensure `data/runs` holds no protected data in that worktree
  before running the full suite. Commit the integration test and two
  docs as `docs(stage12): document and verify the owner run sequence`.

  ```bash
  uv run --locked --offline --no-sync --all-packages ruff check .
  uv run --locked --offline --no-sync --all-packages ruff format --check .
  uv run --locked --offline --no-sync --all-packages pytest packages apps tests -m "not live and not browser"
  ```

- [ ] **Step 5: Owner runs protected discovery and adjudication**

  Owner provisions the reviewed checkpoint and extras before using
  protected inputs. Install from the lockfile with
  `uv sync --locked --all-packages --extra embeddings --extra live-models`.
  Run only from the protected owner checkout with matching tested code,
  local pinned snapshots, and outbound service access disabled for the
  discovery process. Set `STAGE12_ID` to a new safe identifier and set
  `STAGE12_EMBEDDING_ROOT` and `STAGE12_MODELS_ROOT` to the prepared
  directories. Use the pinned local Stage 11 Gemma service, with its
  request logging confined or disabled, for LLM local mode.

  ```bash
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 intake --id "$STAGE12_ID"
  uv run --locked --offline --no-sync --all-packages python -m tools.stage12_discovery cluster --id "$STAGE12_ID" --embedding-root "$STAGE12_EMBEDDING_ROOT"
  uv run --locked --offline --no-sync --all-packages python -m tools.stage12_discovery llm --id "$STAGE12_ID" --mode local --models-root "$STAGE12_MODELS_ROOT"
  uv run --locked --offline --no-sync --all-packages python -m tools.stage12_discovery llm --id "$STAGE12_ID" --mode replay
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 review --id "$STAGE12_ID"
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 adjudicate --id "$STAGE12_ID"
  ```

  Between the final two invocations the owner reads the local packet
  and saves `decisions.working.json` using its checked disposition
  schema. Expect 20 events and the sealed report's historical count of
  1,171 extracted claims and 278 valid novelty items. Compare observed
  counts to the historical report and investigate any mismatch without
  opening the corpus in an engineering session. A complete clustering
  ledger and nonzero common processed count are required to advance.
  The owner shares metadata-only receipts. A zero-addition adjudication
  is a recorded outcome and keeps the remaining stage exits open.

- [ ] **Step 6: Owner previews and approves the additive codebook**

  Owner writes the kept candidate and working `HybridDraft` using the
  adjudicated candidate IDs and reviews both preview hashes. Owner
  writes the ADR with those exact hashes and the reason for each new
  theme before supplying approval flags. Set `STAGE12_ADR`,
  `STAGE12_APPROVER`, and `STAGE12_APPROVED_ON` from that decision.

  ```bash
  uv run --locked --offline --no-sync --all-packages earnings-pipeline codebook freeze --version 1 --id "$STAGE12_ID"
  uv run --locked --offline --no-sync --all-packages earnings-pipeline codebook freeze --version 1 --id "$STAGE12_ID" --adr "$STAGE12_ADR" --approver "$STAGE12_APPROVER" --approved-on "$STAGE12_APPROVED_ON"
  uv run --locked --offline --no-sync --all-packages earnings-pipeline codebook validate --version 1
  ```

  Expect matching preview/freeze/validate hashes, approved status, and
  successful metadata-only wording check. A refusal keeps the stage open.

- [ ] **Step 7: Owner applies v1 and verifies the published re-code**

  Owner checks the local `RecodeSettings` using `recode-preview`, then
  explicitly authorizes its call/token ceilings and exact settings hash,
  and runs the local classifier and support panel with the Stage 11 server
  handover.
  `STAGE12_SETTINGS_HASH` is the exact owner-approved digest.

  ```bash
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 recode-preview --id "$STAGE12_ID"
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 recode --id "$STAGE12_ID" --mode local --models-root "$STAGE12_MODELS_ROOT" --approved-settings-hash "$STAGE12_SETTINGS_HASH"
  uv run --locked --offline --no-sync --all-packages earnings-pipeline stage12 recode-status --id "$STAGE12_ID" --mode local
  ```

  Expect a checked receipt, 20 event rows, the approved v1 hash in both
  support and coding stores, and zero eligible uncovered claims or
  required targets before reporting full-corpus application. Report
  source processing limitations, incomplete/refused counts, or bounded
  interruptions in the verification record. A replay can run only with
  its matching saved v1 replies. The fixture replay proves the replay
  behavior, so a second train-scale re-code is unnecessary for this gate.

- [ ] **Step 8: Close the verification record from safe receipts**

  Compare the owner-supplied seals and counts to Steps 5–7, record
  in-sample methods and coverage, and stage only the approved book, its
  lineage, ADR, and updated verification record for the owner checkpoint
  commit. If a required result is open, record the explicit gate outcome
  and leave Stage 12 unticked. Once all exits hold, run the writing-plans
  Plan Completion Protocol and record the Stage 14 consumer handoff.

## Spec Coverage

| Requirement | Implementation and proof |
| --- | --- |
| R12.3 and GS13/GS18 | Task 1 pins and confines intake. Tasks 2–5 verify its reuse without non-train reads. Task 6 verifies the integrated visibility boundary. |
| R10.3 | Tasks 1–3 preserve and display every evidence edge, opposing claims, and ungrouped claims. Task 4 binds approved additions to reviewed evidence. |
| R9.5 offline comparison | Task 2 makes the optional tool unreachable from the application, with shared-input comparison and replay. Task 3 exposes bounded omissions and common coverage. |
| R9.1 and R9.3 | Task 4 verifies inherited records, exact approvals, provenance and immutable publication. Task 5 re-codes against verified v1 requests and stores. |
| Pilot application | Task 6 checks protected owner receipts and all 20 events before Stage 12 can exit. Stage 14 consumes the frozen artifact and safe lineage under its own eligibility rules. |
