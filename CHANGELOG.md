# Changelog

All notable changes will be documented here. The format follows Keep a Changelog and the project
uses semantic versioning once the manifest and adapter contracts reach stability.

## [Unreleased]

## [0.1.0a3]

### Added

- Optional Hugging Face adapter for caller-supplied, non-streaming `datasets.Dataset` objects, with explicit field mapping, provenance and fail-closed feature validation (Python API only; tested with Python 3.11 and 3.12).
- Independently submitted AfriXNLI case study and matched-distribution control; no model inference or upstream adoption is claimed.
- Public project website with synthetic browser demo, contributor intake clinic, replayable terminal demo, and first public design-partner case study.
- Pinned consumer Action smoke test, additional path portability fixtures and offline adapter/CLI regression tests.

- Opt-in Harvey LAB firm-knowledge pinned-revision case study with hash-only manifests, stable
  machine-readable evidence, aggregate document/task counts, and a least-privilege validation
  workflow.

### Fixed

- JSONL input errors for invalid UTF-8 now surface as user-facing adapter errors.

### Validation

- Consecutive Harvey LAB revisions `55510f0e...` and `60071cc4...`: 250 complete task contracts
  over the same 9,288-file, 520,597,269-byte DMS corpus; 250 changed task contracts; semantic drift
  isolated to `input` and `target`.
- Core CI on Python 3.11, 3.12 and 3.13; Hugging Face extra CI on Python 3.11 and 3.12.

## [0.1.0a2] - 2026-08-10

### Added

- First-party Harvey LAB task-contract adapter and CLI for hash-only comparison of exact tasks,
  task-prefix selections, or complete local benchmark checkouts.
- Deterministic effective-instruction, rubric, deliverable, unknown-field, document-path, and
  document-content semantics for Harvey LAB adapter contract version 1.
- Credential-stripped Git provenance, shared-document inventory caching, `--no-id-preview`, and
  synthetic offline mutation coverage for the Harvey LAB workflow.

### Security

- Harvey LAB snapshots reject absolute or repository-escaping document roots and symbolic-link task,
  instruction, document-root, and source-file paths.

### Validation

- Python 3.11, 3.12, and 3.13 CI.
- Ruff formatting and linting, strict mypy, and distribution builds.
- 72 offline tests with 95.25% branch coverage on Python 3.12.

## [0.1.0a1] - 2026-08-10

### Added

- Hash-only manifest schema v1.
- Generic JSONL and optional Inspect AI adapters.
- Scope, coverage, ordering, semantic-field, membership, and type drift classification.
- Text, JSON, and Markdown reports with CI-friendly exit codes.
- Composite GitHub Action.
- Founding Inspect Evals dependency-reproducibility case study.
- `--no-id-preview` for JSONL and Inspect snapshots, contributed by
  [`@uuzzrm`](https://github.com/uuzzrm), so published manifests can omit diagnostic identifiers
  without weakening semantic drift detection.

### Validation

- Python 3.11, 3.12, and 3.13 CI.
- Ruff formatting and linting.
- Strict mypy checks.
- 54 offline tests and 96.22% branch coverage after the first external contribution.
- Source distribution and wheel builds.

[0.1.0a3]: https://github.com/seva9523/EvalRepro/releases/tag/v0.1.0a3
[0.1.0a2]: https://github.com/seva9523/EvalRepro/releases/tag/v0.1.0a2
[0.1.0a1]: https://github.com/seva9523/EvalRepro/releases/tag/v0.1.0a1
