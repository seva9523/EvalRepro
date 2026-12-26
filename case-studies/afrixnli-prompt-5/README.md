# AfriXNLI: unchanged answer counts can hide incorrect benchmark targets

**Status:** fork-validated; contributor-submitted comparison reproduced on the maintainer side
on 2026-12-26 with AI assistance. No upstream review, merge, or adoption is claimed.

## The problem

In LM Evaluation Harness's AfriXNLI prompt 5, the baseline maps two source labels to the wrong
English answer choices. Since those labels occur equally often, swapping their mappings leaves
each answer's total count unchanged. A distribution check can therefore miss the change while
the expected answer for an individual example changes.

On 2026-12-25, [Lazarus-coder](https://github.com/Lazarus-coder) independently submitted
[issue #62](https://github.com/seva9523/EvalRepro/issues/62) with a reproducible comparison using
EvalRepro's Hugging Face adapter. The contributor also authored the proposed target correction in
[LM Evaluation Harness PR #5036](https://github.com/EleutherAI/lm-evaluation-harness/pull/5036).
The correction was still awaiting upstream review when this case was recorded.

## Pinned comparison

| Component | Revision |
| --- | --- |
| Harness baseline (prompt version 1.0) | `65a25f43a712bceced763bcb2a1e31e16936253f` |
| Harness candidate (prompt version 2.0) | `5cd9d0e96ae2fa7d460794634fa90ba8282dc1f1` |
| EvalRepro | `a8b6683816994fe876d93589b87afac7518c6736` |
| Direct dataset | `e3ca06b30f3e7af2a86f6c8609ea76fee326bc56` |
| Translate-test dataset | `644f2fe8ea0eb588a4b4659de815f57fb822d1e5` |
| Contributor's replay and evidence | `961446f2b7ca1bd395fcb6652016c1e7eb0dccaf` |

The replay renders the evaluation records separately from the two clean harness revisions and
compares their complete manifests. Each record associates the rendered input, ordered choices,
expected answer, and source label. Each language/split is compared separately; the original
dataset revision and record scope remain fixed. A second comparison deliberately removes the
expected answer to check that the other fields are unchanged.

## Results

| Pool | Language configurations | Rows | Changed expected answers |
| --- | ---: | ---: | ---: |
| Direct test | 18 | 10,800 | 7,200 |
| Translated test | 17 | 10,200 | 6,800 |
| **All test rows** | **35** | **21,000** | **14,000** |
| Direct validation (few-shot pool) | 18 | 8,100 | 5,400 |
| **Total** | — | **29,100** | **19,400** |

- All **53/53** language/split comparisons returned `semantic_drift` with matching unordered
  field digests and a difference in the ordered target field.
- All **53/53** controls excluding the target returned `reproducible`.
- The candidate's expected answers agree with the source labels in every compared row.
- The maintainer-side replay used Python 3.12.16, datasets 2.21.0, huggingface-hub 0.36.2,
  and pyarrow 27.0.0 and produced byte-identical aggregate JSON to the contributor's result.
  A second replay with Hugging Face offline mode enabled produced the same bytes.

## Reproduce and inspect the evidence

The contributor's [pinned reproduction guide and commands](https://github.com/Lazarus-coder/lm-evaluation-harness/blob/961446f2b7ca1bd395fcb6652016c1e7eb0dccaf/afrixnli-card/README.md)
and [replay script](https://github.com/Lazarus-coder/lm-evaluation-harness/blob/961446f2b7ca1bd395fcb6652016c1e7eb0dccaf/afrixnli-card/compare.py)
contain the exact checkout and installation steps. The
[original aggregate result](https://github.com/Lazarus-coder/lm-evaluation-harness/blob/961446f2b7ca1bd395fcb6652016c1e7eb0dccaf/afrixnli-card/counts.json)
matches the [maintainer-side aggregate result](results.json). The [registry card](../../registry/lm-eval/afrixnli-prompt-5.json)
records the provenance and review status.

## Interpretation and limits

This demonstrates why checking the association between inputs and expected answers is important
even when per-field distributions match. The drift verdict identifies a change; the source
dataset labels, not the verdict alone, establish the direction of the proposed correction.

Counts refer to rows across language configurations, including translations of shared source
examples, rather than distinct underlying items. Validation rows are not additional test rows.
No model inference was performed, and no real model-score impact was measured. No raw dataset
records or per-sample hashes are published in this case. An open upstream PR and a reproduced
comparison are not evidence of upstream acceptance or adoption.

Credit: Lazarus-coder authored the original comparison and proposed correction. The maintainer-side
reproduction and documentation were prepared with AI assistance.
