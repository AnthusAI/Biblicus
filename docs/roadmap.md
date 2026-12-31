# Roadmap

This document describes what we plan to build next.

If you are looking for runnable examples, see `docs/demos.md`.

If you are looking for what already exists, start with:

- `docs/feature-index.md` for a map of features to behavior specifications and modules.
- `CHANGELOG.md` for released changes.

## Principles

- Behavior specifications are the authoritative definition of behavior.
- Every behavior that exists is specified.
- Validation and documentation are part of the product.
- Raw corpus items remain readable, portable files.
- Derived artifacts are stored under the corpus and can coexist for multiple implementations.

## Completed foundations

These are the capability slices that already exist and have end-to-end behavior specifications.

### Retrieval evaluation and datasets

- Dataset authoring workflow for small hand-labeled sets and larger synthetic sets.
- Evaluation reports with per-query diagnostics and summary metrics.
- Versioned dataset formats and deterministic reports for stable inputs.

### Retrieval quality upgrades

- Tuned lexical baseline with BM25, n-gram range controls, and stop word policies.
- Reranking stage for top-N candidates with explicit stage metadata.
- Hybrid retrieval with explicit fusion weights and stage-level scores.

### Context pack policy surfaces

- Policy variants for formatting, ordering, and metadata inclusion.
- Token and character budget strategies with explicit selectors.
- Documentation and examples that show how policy choices change outputs.

### Extraction evaluation harness

This evaluation harness compares extraction approaches in a way that is measurable, repeatable, and useful for
practical engineering decisions.

### Corpus analysis tools

Lightweight analysis utilities summarize corpus themes and guide curation:

- Basic corpus profiling with deterministic metrics for raw items and extracted text.
- Topic modeling with BERTopic and optional LLM-assisted labeling.
- Side-by-side analysis outputs stored under the corpus for reproducible comparison.

### Sequence analysis (Markov analysis)

Goal: provide a sequence-oriented analysis backend for corpora where order matters (conversations, timelines, logs).

Deliverables:

- Markov analysis for sequence-driven corpora (including hidden Markov models where appropriate).
- A report format that explains state transitions and emissions with evidence.
- Evaluation guidance for comparing HMM outputs across corpora or snapshots.

Acceptance checks:

- HMM analysis is reproducible for the same corpus state and extraction snapshot.
- Reports are exportable and readable without custom tooling.

### Text utilities

Small, reusable building blocks for transforming text in ways that are hard to do reliably with one-shot generation.

Deliverables:

- Text extraction and slicing utilities that operate via a virtual file editing tool loop.
- Optional higher-level utilities built on the same pattern (annotation, linking, redaction).
- Documentation and runnable demos that show the mechanism and how to use each utility.

Acceptance checks:

- Utilities have end-to-end behavior specifications and are fully covered by tests.
- Integration tests can be run against real model APIs when configured.

### Tactus integration

Tactus uses Biblicus as an ordinary Python dependency (`biblicus>=1.11.3,<2`). It shipped as library imports, not as a Model Context Protocol (MCP) toolset.

What Tactus uses:

- `biblicus.context_engine`: Tactus subclasses `ContextAssembler` and calls `retrieve_context_pack` to build context packs from evidence.
- `biblicus.context_engine.compaction`: Tactus builds its compactors from Biblicus.
- `biblicus.workflow`: Tactus calls `build_default_handler_registry`, `build_plan_for_extract`, and `build_plan_for_index` to plan extraction and indexing for a corpus.
- `biblicus.text` and `biblicus.ai.models`: the Tactus standard library wraps the text utilities and passes `LlmClientConfig`.
- `biblicus.corpus` and `biblicus.context`: `Corpus`, `ContextPack`, and `ContextPackBlock` cross the boundary as values.

Tactus is a consumer. Biblicus must keep these imports stable within a major version. A change that breaks one of them is a breaking change and needs a major version bump.

## Direction

Decided by Ryan on 12 December 2026: Biblicus is the analysis backend for Papyrus, with a public face. Papyrus calls it through the typed `biblicus.api` contract, and features that Papyrus needs for curation, trend discovery and knowledge runs are in scope. General-library use is welcome, but a generic feature does not outrank a Papyrus need.

What belongs where:

- Biblicus owns corpus structure, extraction pipelines, retrieval, topic modeling, topic trends and curation scoring: analysis that runs on a corpus and needs no editorial context.
- Papyrus owns story and publication decisions, and any step that calls an external model service on behalf of the newsroom. Pulling out people, companies and other entities is in this group: Papyrus's weekly run does it itself.
- Biblicus's typed extractor is frozen. It gets no new work, and nothing is deleted until Tactus's use of it has been checked.

Consequences:

- New analysis features are specified by the Papyrus issue that needs them and carry a link to it.
- Every release is verified against the Papyrus consumer, not only against Tactus.
- Features that serve no Papyrus or documented public use are candidates for removal.

## Shipped since October

- Curation commands landed on `main`, with the typed `biblicus.api` consumer contract and published schemas.
- Typed entity extraction, typed relations, entity resolution and `member_of` relations (1.16.0), with span fixes in 1.16.1 and 1.16.2.
- Weekly topic-trend bins with stable cluster identity (1.16.0).
- Topic modeling from precomputed embeddings, with label-model usage reporting (1.17.0).

## Next: verification and release integrity

Goal: make releases trustworthy. The December review found that nothing independent checks merged work before it publishes to PyPI.

Deliverables:

- A release check that fails unless PyPI serves the tagged version.
- A pre-release smoke run of every model-backed command on a fixed sample of real corpus documents.
- Integration scenarios that run the real model in continuous integration.
- Papyrus pin bumps on every Biblicus release.

Independent review of release pull requests is out of scope here: it will be handled by a separate organisation-wide project that covers all Anthus repositories.

Acceptance checks:

- A release cannot publish a package that differs from its tag.
- Papyrus runs the latest released Biblicus within one release.

### The supervised topic-classifier loop stays

The October plan moved learned relevance decisions to Cyclotron and removed the supervised loop and `recommendation` labels. Papyrus does depend on both, so they stay. The Cyclotron shadow comparison produced no result in seven weeks, and the board issues for it (blbs-67eb7d, blbs-ca6f88) were closed on 12 December as "keeping the supervised loop". Revisit if a Cyclotron comparison is ever recorded.

## Later: alternate backends and hosting modes

Goal: broaden the backend surface while keeping the core predictable.

Deliverables:

- A second backend with different performance tradeoffs.
- A tool server that exposes a backend through a stable interface.
- Documentation that shows how to run a backend out of process.

Acceptance checks:

- Local tests remain fast and deterministic.
- Integration tests validate retrieval through the tool boundary.

## Deferred: corpus and extraction work

These are valuable, but intentionally not the near-term focus while retrieval becomes practical end to end.

### In-memory corpus for ephemeral workflows

Goal: allow programmatic, temporary corpora that live in memory for short-lived agents or tests.

Deliverables:

- A memory-backed corpus implementation that supports the same ingestion and catalog APIs.
- A serialization option for snapshots so ephemeral corpora can be persisted when needed.
- Documentation that explains tradeoffs versus file-based corpora.

Acceptance checks:

- Behavior specifications cover ingestion, listing, and reindexing in memory.
- Retrieval and extraction can operate on the in-memory corpus without special casing.
