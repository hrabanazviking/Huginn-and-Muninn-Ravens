# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

1. Huginn analyze_query: expose selected query branch in diagnostics; test quoted and multilingual queries.
2. Huginn semantic_search: document deterministic equal-score ties; compare permuted stores.
3. Huginn RetrievalResult: expose backend and degraded state in opt-in explanation; mock outage.
4. Huginn _check_query_text: preserve exact composed/decomposed input at length boundaries; exercise both forms.
5. Huginn _check_content_size: pin quota interpretation with ASCII and multibyte regression cases.
6. Muninn _now: use injectable UTC clock for decay; deterministically advance time.
7. Muninn _check_delta/_check_strength: property-test numeric fences and check rejected writes preserve values.
8. Muninn _check_tag_list: specify duplicate-tag ordering for reproducible exports; reorder duplicate tags in test.
9. Muninn _check_value_no_lone_surrogates: test nested keys and values for field-specific pre-persistence errors.
10. pyproject.toml: verify each wheel independently in clean environment; smoke-call with sibling absent.

## 2026-12-17

1. Huginn _cache_store: copy result metadata at the cache boundary to prevent caller mutation changing subsequent reads; mutate a returned tag list then fetch again.
2. Huginn multi_hop_retrieve: track already-expanded memory IDs separately from emitted IDs so bridge results can be shared without expanding twice; test a diamond graph.
3. Huginn fly: expose selected hop budget and stopping reason in flight stats; assert empty results and budget exhaustion yield different reasons.
4. Huginn _ensure_backend: isolate backend lifecycle from query scoring using a fake provider; verify close then reopen behavior is explicit.
5. Huginn _extract_concepts: evaluate exclusion of token-only punctuation using a small query fixture; check no useless follow-up hop is emitted.
6. Muninn backup: return snapshot generation and schema version alongside path in an opt-in report; restore a prior fixture and compare metadata.
7. Muninn activate_batch: compare graph topology to the per-node path when deduplication encounters repeated IDs; check aggregate edge weights against the documented semantics.
8. Muninn _tick: test ordering when the wall clock moves backward across a restart; compare persistent sequence before and after reopening.
9. Muninn _normalize_path: specify Unicode and case behavior independently of OS path semantics; test identical keys across simulated environments.
10. Muninn remember_many: checkpoint batch error indices without leaking payload contents; verify rejected entry and scope of rollback with a three-item fixture.

## 2026-12-18

1. docs/INTEGRATION.md learn(): validate importance at the example API boundary and test a documented accepted boundary.
2. docs/INTEGRATION.md recall(): distinguish empty retrieval from recall unavailable through typed example outcomes; mock both.
3. docs/INTEGRATION.md recall(): record reinforcement separately from retrieval results; test a read that intentionally skips reinforcement.
4. docs/INTEGRATION.md nightly_maintenance(): make each example maintenance step report counts, and mock a no-op day.
5. docs/INTEGRATION.md versioning: add dependency-combination smoke tests to the proposed example harness; verify clear incompatibility diagnostics.
6. docs/INTEGRATION.md Bifröst example: add a synthetic unknown-tier item and assert explicit handling instead of implicit routing.
7. docs/INTEGRATION.md first smoke test: add an offline fixture where stored and retrieved IDs can be compared by value.
8. README paired setup: publish a concise ownership table for remember/store calls and have example snippets trace the named owner.
9. docs/INTEGRATION.md Git VCS route: pin a supported revision in reproducible examples and test the revision resolves.
10. docs/INTEGRATION.md nightly_maintenance(): isolate time input via a fake clock; verify a day boundary test without waiting.

## 2026-12-19

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. Build notes shared store schema: publish a schema-evolution fixture describing a valid old record and accepted additive metadata; validate the proposed consumer spec accepts both.
2. Build notes benchmark section: separate initial hydration from repeat-query figures in a standard bench receipt; reject comparisons mixing phases.
3. Build notes Muninn/Huginn contracts: add one example where both return a superficially similar result with different provenance; validate receipt types retain that distinction.
4. README honesty ledger: add artifact-producing rows alongside stated limitations; verify examples never infer runtime support from design evidence.

## 2026-12-20

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. README Quickstart: keep runnable examples separate from package bring-up assumptions, with an empty backing store as a named start state; verify an isolated example leaves no dependency on records created by a preceding example.
2. docs/BUILD_NOTES_2026-10-30.md §1.2: add a transaction boundary to the cross-package store specification and require readers to see the old or new state, never a half-transition; describe a two-reader synthetic acceptance fixture.
3. README Both together: annotate which quickstart output is an observation and which is a derived answer; assert the tutorial preserves that distinction after swapping the order of the two examples.

## 2026-12-21

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. Three-tier integration architecture references: add a release/revision receipt alongside the branch URLs so downstream reviews can identify which proposed specification was used; verify references at a known snapshot still resolve after the living branch advances.
2. Three-tier owner requirement: introduce a small contract table enumerating denied cross-tier transitions, with a mock restart scenario showing short-term state is not restored as mutable medium-term focus.
3. Three-tier correction semantics: specify an explicit missing-predecessor outcome for a valid read of an immutable correction whose linked source is unavailable; verify readers do not silently select an older value as current.

## 2026-12-22

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. Huginn core.py analyze_query: classify through whole lexical tokens instead of substring membership so incidental sequences inside unrelated words don't switch strategy; validate explanatory interrogatives against words that merely contain the same characters.
2. Huginn core.py analyze_query: retain an explicit classification precedence table as data; check queries containing both comparison and explanatory indicators get the documented classification.
3. Huginn core.py semantic_search: create a small immutable corpus-statistics snapshot for repeated queries of a fixed caller-supplied document set, avoiding repeated token counts; benchmark matching scores while measuring tokenization calls on two queries.
4. Huginn core.py semantic_search: define zero and negative top_k behavior explicitly at the API boundary instead of converting such requests to one result; check zero, negative, positive and empty corpus cases.
5. Huginn core.py RetrievalResult: add an optional truncation or result-limit reason separate from compressed status, so callers distinguish limited retrieval from compressed content; exercise an oversized candidate set and small uncompressed result.
6. Muninn core.py _check_attenuation and _check_threshold: use a shared parameterized interval validator with explicit open/closed edges, preserving typed errors; verify zero and one against each named parameter.
7. Huginn and Muninn core.py count validators: add a shared cross-project contract fixture covering integer-valued floats, booleans, and nonfinite values without coupling packages in production; check both implementations against the same case table.

## 2026-12-23

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. Huginn core.py fly: measure elapsed flight duration with a monotonic time source so wall-clock corrections cannot produce negative retrieval latency; use a fake clock with backward wall time and positive elapsed time.
2. Huginn core.py _compress_result: apply truncation only to declared presentation fields rather than any long string or list, preserving identifiers and structured provenance; check a long synthetic content field and a long identifier retain their respective contracts.
3. Huginn core.py get_flight_stats: expose error-flight count independently of successful empty searches, so an unavailable backend is not mistaken for a lack of relevant memory; compare one synthetic error and one successful empty result.
4. Huginn core.py fly: replace the history's 100-to-50 sawtooth trimming with bounded-window storage of explicit capacity, so diagnostics retain a consistent sample horizon; verify exact counts at 99, 100 and 101 synthetic flights.
5. Huginn core.py multi_hop_retrieve: stop if the generated next query is identical to one already issued, avoiding repeated retrieval when concepts stop changing; use a stub returning the same concepts on all hops and verify a bounded call count.
6. Muninn core.py get_tree_structure: represent a node's aggregate count separately from child names so a literal path component matching the reserved count key cannot collide with it; check a temporary tree containing that name.
7. Muninn core.py secure_forget: invalidate cache immediately after the durable removal, even when the later rewrite fails, to keep cache behavior consistent with the already committed live state; simulate a purge-stage failure in a temporary database and confirm the deleted node is absent from the next lookup.
8. Muninn core.py _apply_backpressure_locked: offer aggregate counts by victim-ranking reason in an optional maintenance receipt without disclosing memory content; use a small fixture whose ranking ties resolve by identifier.

## 2026-12-24

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. Huginn core.py fly: detach the history record from the returned mutable RetrievalResult so a caller editing a result cannot retroactively change aggregate instrumentation; mutate a fictional return record and compare subsequent counts.
2. Huginn core.py get_flight_stats: return the same schema for empty and populated histories, with zero totals and explicitly absent means, simplifying dashboard consumption; snapshot both states and verify identical keys.
3. Huginn core.py multi_hop_retrieve: construct the next query from a bounded base query and an independently bounded concept suffix rather than appending to the raw input, so a long initial query cannot consume all the budget reserved for expansion; use a long synthetic query and inspect actual requests to a fake searcher.
4. Huginn core.py _extract_concepts: evaluate frequency weighted, stable tie-broken concept selection versus arbitrary alphabetical selection; compare retrieval recall for a fixture with a frequent bridge term and several unrelated earlier-sorting words.
5. Huginn core.py last_search_stats: expose whether the zero accounting record means no local search, a remote backend, or a closed object, avoiding a misleading zero-work measurement; use fake backend variants and confirm reading still does not instantiate a backend.
6. Huginn core.py fly: separate original query presentation from the actual normalized query executed using an optional metadata field, allowing investigation of a length-boundary search without guessing; check long and whitespace-padded toy inputs.
7. Huginn core.py close: publish an optional aggregate close outcome when underlying cleanup reports an error, preserving idempotent cleanup while surfacing operational failures; use a fake backend that fails once and confirm no second close is attempted.

## 2026-12-25

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. MuninnConfig._coerce_float: convert huge Python integer inputs into the same typed configuration refusal as other failed coercions rather than leaking OverflowError; test an oversized synthetic integer and ordinary finite values without opening a database.
2. MuninnConfig.__post_init__: reject nonfinite half-life values even where positive infinity satisfies the numeric range comparison, ensuring decay periods represent finite durations; test positive infinity, NaN and a legitimate positive period.
3. MuninnConfig._coerce_int: distinguish an exactly integral float from a fractional one before integer conversion; exercise 3.0 and 3.5 as proposed configuration inputs and document the deliberate compatibility decision.
4. MuninnConfig.__post_init__: normalize only the validated public numeric configuration values to their declared numeric types in the frozen object so callers see the same canonical representation regardless of input spelling; compare dataclasses.replace outputs for equivalent synthetic numeric values.
5. MuninnConfig.__post_init__: explicitly validate bool-typed switches rather than accepting strings that behave truthily, preventing unexpected mode changes from configuration parsing; exercise representative ordinary toggle fields with false, true and a nonboolean string.
6. MuninnConfig.max_content_bytes/max_metadata_bytes: add a read-only summary of configured byte limits excluding all sensitive fields for use by a downstream size-aware client; snapshot the summary across defaults and small custom limits and assert it contains only allow-listed keys.
7. MuninnConfig.resolved_path: provide an optional explicit base for relative paths, allowing identical configuration to resolve predictably in a test whether launched from a service or a terminal; compare two fake working-directory fixtures.
8. MuninnConfig.maintenance_chunk_size: supply a documented tuning worksheet that distinguishes transaction row count from bytes held and callback frequency, reducing incorrect memory-budget assumptions; validate a synthetic maintenance receipt has all three independently labelled values.

## 2026-12-26

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. text.py tokenize: add an opt-in explicit Unicode normalization mode tagged with a tokenizer revision while retaining legacy default, enabling comparable composed/decomposed text without silently changing stored retrieval behavior; test canonically equivalent accented synthetic words.
2. text.py term_counts: provide a token iterator variant for callers whose only requirement is accumulation, reducing peak intermediate list memory on long records; compare equivalent counts for a long invented string and empty input.
3. text.py sparse_tfidf: explicitly handle zero-total supplied counts before division and validate negative counts at the boundary, ensuring empty-like dictionaries cannot produce undefined weighting; table-test zero-only and positive fixture maps.
4. text.py idf: require document frequency within the corpus count for direct calls, preserving the documented positive weight contract; compare frequency zero, total and out-of-range fixture values.
5. text.py HashingEmbedder.__init__: validate strictly positive integral dimensions before allocating or computing a bucket, reporting a clear configuration error for malformed direct constructor calls; table-test zero, fractional, true and valid dimensions.
6. text.py HashingEmbedder.embed: evaluate accumulating distinct token counts before hashing each distinct term exactly once, reducing repeated digest work; compare exact vectors on repetitive synthetic input and benchmark hash-call count.
7. text.py SentenceTransformerEmbedder: expose model revision and effective dimension in a read-only embedder descriptor so a cache can distinguish models with matching dimensions; test two stub models with equal dimensions and different revisions.
8. text.py dense_cosine: return a typed compatibility diagnostic for dimension mismatch separately from overlap score, retaining the current tolerant read mode but avoiding misinterpretation of a cross-model score; test two unequal-length synthetic vectors.

## 2026-12-27

Default branch `main` at [`6bd231dce961`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/6bd231dce9617841dba5d9a87f8813c44b040f4f); active.

1. huginn/src/huginn/config.py HuginnConfig.__post_init__: normalize successfully parsed numeric config fields to their declared canonical types within the frozen initialization boundary, rather than testing a converted temporary and leaving the original type stored; check direct string settings and dataclass replacement.
2. huginn/src/huginn/config.py _coerce_float: cover overflow from oversized integer conversion with the typed configuration-error path, preserving uniform failure handling; test a large synthetic integer alongside ordinary numeric input.
3. huginn/src/huginn/config.py HuginnConfig.__post_init__: ensure positive timeout settings are also finite, so unsupported infinite waiting policies are rejected early; check infinite, NaN, zero and ordinary fractional seconds.
4. huginn/src/huginn/config.py _coerce_int: explicitly deprecate non-integral floats for integer-sized fields rather than silently discarding fractional parts, with a compatibility phase for existing callers; test integral floating input and fractional input.
5. huginn/src/huginn/config.py HuginnConfig: add a documented field-level configuration schema identifying which values are local-backend-specific versus remote-backend-specific, helping UI clients hide irrelevant options without changing constructor defaults; verify known fields are exhaustively classified against dataclass metadata.
6. huginn/src/huginn/config.py resolved_local_path: convert path expansion failure into typed configuration feedback rather than exposing an incidental expansion exception; check a mocked unknown home expansion and ordinary relative path.

## 2026-12-28

Default branch `main` at [`a2073e74408a`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/a2073e74408a81b833333ba87d131272ff51df09); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: code/static analysis.

1. huginn/src/huginn/core.py HuginnMemory._compress_result: expose original length for each intentionally compressed presentation field in separate optional metadata, distinct from a boolean or merely restricting which fields compress; test 199/200/201 character text and five/six items.
2. huginn/src/huginn/core.py HuginnMemory._extract_concepts: provide opt-in frequency-based ranking with deterministic lexicographic tie break instead of alphabetically selecting arbitrary terms, retaining compatibility default; compare repeated high-salience terms to one-off terms.
3. huginn/src/huginn/core.py HuginnMemory.fly: store a defensive diagnostic snapshot rather than the returned mutable flight, avoiding caller alterations affecting later stats; modify a synthetic returned flight list and compare counts.

Limitations: Read-only pinned source and cumulative proposal comparison; proposals only; no tests run.

## 2026-12-29

Default branch `main` at [`2375a07036be`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/2375a07036be58fe43e689ee27e34d28fd50ea36); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: huginn/src/huginn/_crypto.py and muninn/src/muninn/_attest.py.

1. huginn/src/huginn/_crypto.py open_store_cipher: validate supported encryption metadata version before key derivation, preventing accidental opening under an unimplemented future format; use synthetic supported and unsupported version records.
2. huginn/src/huginn/_crypto.py open_store_cipher: validate salt and wrapped envelope lengths before expensive key work, yielding actionable typed header errors; test truncated and correctly shaped synthetic headers.
3. huginn/src/huginn/_crypto.py open_store_cipher: enforce a documented supported iteration policy and return typed configuration feedback for out-of-range metadata; table-test near policy boundaries without expensive key derivation.
4. huginn/src/huginn/_crypto.py open_store_cipher: distinguish structurally invalid key-check envelopes from wrong-passphrase failures in internal diagnostic codes without revealing protected material; test mock decoder outcomes.
5. huginn/src/huginn/_crypto.py probe_store: construct a properly escaped SQLite file URI rather than interpolating the path into the URI, supporting ordinary filenames with reserved characters; use isolated filenames containing spaces and number signs.
6. muninn/src/muninn/_attest.py open_attestation_chain: validate fixed SHA256 head length, canonical hex form and nonnegative count before constructing the chain; use synthetic malformed metadata and valid control.
7. muninn/src/muninn/_attest.py sync_chain_head: reuse the same header-field validation as open so transaction startup cannot accept a shape the initial open refuses; table-test equivalent records at both entry points.
8. muninn/src/muninn/_attest.py probe_attestation: separate a missing file from an existing but unreadable database in optional diagnostics while preserving legacy tuple semantics; use temporary missing, valid and non-database files.
9. muninn/src/muninn/_attest.py verify_attestation: add a structured diagnostic containing expected and observed counts without disclosing row content or keys, keeping the public tamper_detected verdict unchanged; test synthetic count drift and successful match.
10. muninn/src/muninn/_attest.py AttestationChain: factor one canonical row-to-next-head helper shared by advance and recompute so serialization stays aligned; verify fixed small synthetic rows yield the same incremental and replay heads.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `main` at [`4281eaae4d5d`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/4281eaae4d5da50575da49f049cfb0747f4bea9f); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: huginn/src/huginn/text.py, huginn/scripts/atlas.py, muninn/scripts/atlas.py; cumulative SAGA_IDEAS.md reviewed.

1. **huginn/scripts/atlas.py run_at_scale** — Wrap the temporary store and close in context-managed cleanup, including exception paths.
   - Payoff: Repeated benchmarks cannot accumulate orphan scratch directories.
   - Check: Stub a failure during seeding and verify close and temporary directory cleanup.
2. **muninn/scripts/atlas.py run_at_scale** — Apply finally-protected store closure and scratch cleanup to the graph benchmark.
   - Payoff: Prevents disk consumption from interrupted atlas runs.
   - Check: Simulated failure at activate, verify handle and directory cleanup.
3. **huginn/scripts/atlas.py main** — Validate all scale values positive and unique before running any benchmark.
   - Payoff: Malformed scale list cannot consume time or divide by zero.
   - Check: Parse empty, zero, negative, duplicate and valid scales.
4. **muninn/scripts/atlas.py main** — Reject empty/nonpositive scales and explicitly bound requested synthetic workload at admission.
   - Payoff: Operator sees intended workload before allocating graph stores.
   - Check: Stub runner and confirm invalid values called no run.
5. **muninn/scripts/atlas.py run_at_scale** — Take a measured seed count immediately after remember and record activation count separately after warm workload.
   - Payoff: Correctly labels the actual state supporting each measurement.
   - Check: Synthetic store stats before and after activations must differ at named checkpoints.
6. **muninn/scripts/atlas.py _bench_ms/run_at_scale** — Reset state between repeat measurements for mutating decay and consolidation or explicitly measure successive passes as distinct samples.
   - Payoff: Median no longer mixes different graph states invisibly.
   - Check: Instrument a fake mutating store and compare state at each sample.
7. **huginn/scripts/atlas.py _search_median** — Name the percentile convention explicitly and use a shared helper for published p95.
   - Payoff: Readers can compare atlas and regression summaries without hidden estimator differences.
   - Check: Hand-calculate sample sizes 1, 20, 25 and 50.
8. **huginn/scripts/atlas.py run_at_scale** — Record aggregate capped/truncated search counts across measured searches, retaining the final-search stats field for compatibility.
   - Payoff: A single last query no longer stands in for all benchmark semantics.
   - Check: Synthetic mixed capped and uncapped searches produce distinct aggregate counts.
9. **muninn/scripts/atlas.py run_at_scale** — Replace side-effect list comprehensions for activation and seeding with loops that discard unused results.
   - Payoff: Avoids measuring incidental large Python result-list allocation in a memory benchmark.
   - Check: Compare operation call sequence and peak synthetic allocations.
10. **huginn/scripts/atlas.py and muninn/scripts/atlas.py run_atlas** — Attach per-scale before/after load observations rather than only final environment snapshot.
   - Payoff: Long multi-scale experiments preserve load variation for interpretation.
   - Check: Stub changing load provider across two scales and inspect receipt.

Coverage note: Static sample only; no tests executed or source changed.



## 2026-12-31

Default branch `main` at [`743a3368cd4d`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/743a3368cd4d4c2588c0ab9257703f7ee42b2bdd); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **huginn/src/huginn/text.py HashingEmbedder.__init__** — Validate direct constructor dimension as positive integer instead of relying on config validation
   - Payoff: Public use receives clear errors for invalid vector sizes
   - Check: Check zero, negative, fractional and existing default
2. **huginn/src/huginn/text.py HashingEmbedder.embed** — Count repeated tokens before hashing and multiply signed bucket contributions by term frequency
   - Payoff: Cuts hashing work on repetitive text without changing accumulation semantics
   - Check: Compare vectors and hash call counts on repeated input
3. **huginn/src/huginn/text.py tokenize** — Add versioned Unicode normalization option without changing existing lexical defaults
   - Payoff: Equivalent composed/decomposed words can be indexed consistently in newly declared mode
   - Check: Test accent-equivalent strings and legacy behavior
4. **huginn/src/huginn/text.py idf** — Define behavior for invalid negative or above-corpus document counts before arithmetic
   - Payoff: Clear diagnostic instead of meaningless score or division failure
   - Check: Use synthetic invalid df and valid bounds
5. **huginn/src/huginn/text.py sparse_tfidf** — Validate supplied count maps contain positive integral frequencies when used directly
   - Payoff: Avoids zero denominators and nonsensical lexical weights
   - Check: Check zero-sum map and normal two-token map
6. **huginn/src/huginn/text.py cosine** — Offer precomputed vector-norm helper for repeated queries on immutable sparse vectors
   - Payoff: Reduces repeated norm computation
   - Check: Compare scores and norm calls across two queries
7. **huginn/src/huginn/text.py dense_cosine** — Document and expose mismatch diagnostic alongside compatibility score rather than silently concealing dimensional disagreement
   - Payoff: Helps detect stale vector schema
   - Check: Compare mismatched versus identical dimensions
8. **huginn/src/huginn/text.py SentenceTransformerEmbedder.embed** — Validate returned embedding shape and finite entries before passing through typed backend error
   - Payoff: Protects callers from malformed optional-provider results
   - Check: Use fake encoder returning wrong length and NaN
9. **huginn/src/huginn/text.py SentenceTransformerEmbedder.embed** — Offer optional batch encoding interface preserving input order and explicit model identity
   - Payoff: Reduces repeated encoder overhead for ingestion
   - Check: Fake model records one batched call and ordered outputs
10. **huginn/src/huginn/text.py dense_cosine** — Define explicit nonfinite vector handling before norm or clamping
   - Payoff: Invalid numeric inputs cannot silently look similar
   - Check: Fixture finite vectors, NaN and infinity

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`78e1cc212ae0`](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/tree/78e1cc212ae057582d9b056591f62d7c59bffa52); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **huginn/src/huginn/_crypto.py require_cryptography/_load_aesgcm** — Encryption dependency diagnostics: Make optional dependency check cover successful import of the required AEAD interface, not merely discoverability.
   - Payoff: Distinguishes an incomplete installation from absent package.
   - Check: Stub missing module, import failure and valid provider..
2. **huginn/src/huginn/_crypto.py new_store_cipher** — Rotation measurement: Expose non-content setup timing diagnostics for key derivation separate from database operations.
   - Payoff: Improves profiling without logging keys or passphrases.
   - Check: Inject fake timing source; assert no key material in metadata..
3. **huginn/src/huginn/_crypto.py probe_store** — Typed probe results: Offer structured compatibility result for missing database, unreadable schema and readable unmarked store.
   - Payoff: Improves maintenance decision clarity.
   - Check: Temporary mock database classifications..
4. **muninn/src/muninn/_attest.py AttestationChain** — Read-only chain snapshots: Expose immutable public progress receipt with row count and observation generation only.
   - Payoff: Allows reporting progress without transferring key-bearing object.
   - Check: Verify receipt independent from later advance..
5. **muninn/src/muninn/_attest.py AttestationChain.recompute** — Attestation verification progress: Add optional bounded progress callback reporting rows scanned, without exposing row values.
   - Payoff: Long startup verification can explain apparent delay.
   - Check: Synthetic SQLite rows with count-only progress..
6. **muninn/src/muninn/_attest.py verify_attestation** — Snapshot consistency: Document and test verification under a stable read view of metadata and log.
   - Payoff: Ensures health verdict refers to one database revision.
   - Check: Use fictional two-reader snapshot consistency test..
7. **muninn/src/muninn/_attest.py AttestationChain.recompute** — Verification cost: Add offline scaling benchmark for row count versus elapsed time and allocations, no real records.
   - Payoff: Quantifies long-log startup costs.
   - Check: Compare synthetic 100, 1k, 10k rows..
8. **muninn/src/muninn/_attest.py _row_bytes** — Shared codec golden fixture: Define compatibility fixture across supported interpreter versions for finite numeric representations and Unicode values.
   - Payoff: Protects existing proof readability after runtime upgrades.
   - Check: Reproduce fixed synthetic canonical byte digest across supported versions..

Coverage note: 8 qualifying public proposals; bounded sample, no code changes or tests executed.
