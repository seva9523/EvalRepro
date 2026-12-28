# Roadmap

## v0.1 — usable public alpha

- [x] Hash-only manifest schema and comparator
- [x] JSONL adapter
- [x] Inspect AI adapter
- [x] Harvey LAB task-contract adapter
- [x] Text, JSON, and Markdown reports
- [x] GitHub Action
- [x] Founding reproducibility case study
- [x] Harvey LAB pinned-revision case study
- [ ] External schema review
- [ ] First external beta repository
- [x] First external contributor

## v0.2 — adapter ecosystem

- [x] Hugging Face Datasets adapter (initial Python API: caller-supplied non-streaming datasets; not a CLI downloader)
- [ ] lm-evaluation-harness adapter
- [ ] Promptfoo export adapter
- [ ] Adapter contract conformance tests
- [ ] Versioned reproducibility-card schema and validator
- [ ] Windows and macOS path/content fixtures

## v0.3 — CI and privacy hardening

- [ ] Keyed digest mode
- [x] Disable ID previews (`--no-id-preview`)
- [ ] HTML report
- [ ] Signed manifest attestations
- [ ] Baseline selection and update workflow
- [ ] SARIF or PR annotation output

## Adoption checkpoints

The project will be narrowed or integrated upstream rather than maintained as a vanity project if it
does not obtain meaningful external use. Initial checkpoints are:

- 30–45 days: three external testers, one external contributor, and two real framework adapters;
- 90 days: five external users/repositories, three external contributors, and one upstream reference.

These are operating targets, not claims of current adoption.
