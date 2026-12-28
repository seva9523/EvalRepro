# The answers stayed balanced. The benchmark changed.

## Why record-level reproducibility matters in AI evaluation

A benchmark can preserve the number of samples, the distribution of answer labels and the apparent dataset schema, yet change which answer is associated with which input. An aggregate distribution check will miss that change.

A recent independent contribution by [Lazarus-coder](https://github.com/Lazarus-coder) documents exactly that pattern in a proposed AfriXNLI target correction for LM Evaluation Harness.

### What the comparison established

The contributor compared pinned baseline and candidate revisions as documented in [the original issue](https://github.com/seva9523/EvalRepro/issues/62) and [the replay materials](https://github.com/Lazarus-coder/lm-evaluation-harness/blob/961446f2b7ca1bd395fcb6652016c1e7eb0dccaf/afrixnli-card/README.md). Maintainer-side replay reproduced the aggregate results.

| Surface | Result |
| --- | --- |
| Test rows across 35 language configurations | 14,000 changed targets / 21,000 rows |
| Separate direct validation pool | 5,400 changed targets / 8,100 rows |
| Complete-record comparisons | 53 of 53 detected semantic drift |
| Controls omitting the target | 53 of 53 matched |

Rows include translated versions of underlying examples; these counts are not counts of distinct underlying items. The 53 comparisons include the separate direct validation pool. No model inference was performed.

The underlying target correction is proposed in [LM Evaluation Harness PR #5036](https://github.com/EleutherAI/lm-evaluation-harness/pull/5036). Credit for the original submission and correction belongs to Lazarus-coder. The analysis is fork-validated and does not claim upstream acceptance, deployment, endorsement or a measured model-score impact.

### A minimal synthetic example

| Input | Baseline answer | Candidate answer |
| --- | --- | --- |
| 2 + 2 | 4 | 6 |
| 3 + 3 | 6 | 4 |

Both versions have one answer labelled 4 and one answer labelled 6. The histogram is unchanged. The relation between the input and the expected answer, however, is different. This example is synthetic and does not reproduce AfriXNLI data.

### How to guard against it

Before changing an evaluation dataset, dependency or task definition:

1. Pin the baseline and candidate source revisions.
2. Record the task identity, selected fields and coverage; distinguish complete from partial snapshots.
3. Hash whole records and compare order, membership, selected semantic fields and type distributions.
4. Include a negative control that omits the field suspected to be drifting.
5. Inspect the comparison report and decide whether the change is intended before interpreting model-score changes.

EvalRepro creates hash-only manifests and returns distinct verdicts for order drift, semantic drift, scope mismatch and coverage mismatch. It does not run a model, grade responses or imply that hashes anonymise sensitive data.

### Reproduce or discuss

- [Complete AfriXNLI case study](../case-studies/afrixnli-prompt-5/README.md)
- [Registry evidence](../registry/lm-eval/afrixnli-prompt-5.json)
- [Original contributor report](https://github.com/seva9523/EvalRepro/issues/62)
- [Install EvalRepro](https://pypi.org/project/evalrepro/)
- [Reproducibility Clinic](reproducibility-clinic.md)

If you maintain an evaluation pipeline and have a public, pinned baseline and candidate, the Clinic welcomes concrete comparisons. Please do not submit credentials or restricted evaluation records.

*Prepared with AI assistance from the public, contributor-credited case-study evidence. The technical findings are attributed to the original contributor and documented maintainer replay.*
