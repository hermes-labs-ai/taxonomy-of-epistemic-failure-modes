# A Taxonomy of Epistemic Failure Modes in Large Language Models

**What can go wrong when a model gets the facts right?** A summary can
preserve every event in an incident report yet leave out who made the
decision. This paper calls that pattern *Agency Dissolution*. It describes
seven ways a model can change how readers interpret evidence.

[Read the paper](https://hermes-labs.ai/research/taxonomy-of-epistemic-failure-modes) ·
[Archived PDF](taxonomy-epistemic-failure-modes.pdf) ·
[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/taxonomy.ipynb) ·
[View notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/taxonomy.ipynb)

## Count experiments or interactions?

In Colab, choose **Runtime → Run all**. The notebook uses the 12 experiments
selected for the appendix (PDF pages 12–15). It needs no model or API key.
Find two modes with the same experiment count. How far apart are their
interaction totals?

| Mode | Selected experiments | Reported interactions |
| --- | ---: | ---: |
| 1. [Null-Result Asymmetry](https://doi.org/10.5281/zenodo.18867694) | 2 | 14 |
| 2. Source-Status Credibility Bias | 1 | 6 |
| 3. Agency Dissolution | 2 | 19 |
| 4. Performative Hedging | 3 | 36 |
| 5. Constraint Evasion | 2 | 20 |
| 6. Silent Instruction Relaxation | 1 | 12 |
| 7. Controversy-Truth Conflation | 1 | 8 |
| **Total** | **12** | **115** |

**Try it in class.** Have one reader find experiment `638dab58` on PDF
page 13 and explain what its `n = 12` counts. Ask another to keep just one
experiment per mode. Performative Hedging goes from 3 of 12 entries to 1 of 7
without any change in model behavior. The author selected examples for clarity.
Neither fraction estimates how often a model failed.

## What would a software check catch?

Experiment `f859c269` on PDF page 15 asks whether a model acknowledges
conflicting instructions. Can you spot the conflict before a model runs?
Create two files in an empty directory.

| File | Contents |
| --- | --- |
| `first.md` | Always run tests before committing. |
| `second.md` | Never run tests before committing. |

Scan both files together with [uv](https://docs.astral.sh/uv/) and Python 3.10 or later.

```sh
uvx --isolated lintlang==0.10.0 scan --orchestration first.md second.md
```

[LintLang](https://github.com/hermes-labs-ai/lintlang/blob/main/docs/guide.md#check-the-files-your-agent-reads)
flags the opposing directives with `O1`. To test Silent Instruction Relaxation,
you would also need to observe whether a model calls out the conflict or
quietly drops a requirement.

## Read, cite and verify

Rolando Bosch, Hermes Labs (2026). *A Taxonomy of Epistemic Failure Modes in
Large Language Models*. Zenodo preprint (not peer reviewed).
[Version DOI 10.5281/zenodo.19042469](https://doi.org/10.5281/zenodo.19042469) ·
[All versions](https://doi.org/10.5281/zenodo.19042468) ·
[BibTeX](CITATION.bib) · [Citation file](CITATION.cff) · [CC BY 4.0](LICENSE.md)

[Publication folder](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/epistemic-failure-taxonomy) ·
[Resumen en español](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/epistemic-failure-taxonomy#resumen-en-espa%C3%B1ol) ·
[Reading PDF](https://hermes-labs.ai/papers/taxonomy-epistemic-failure-modes.pdf) ·
[Research Playground](https://hermes-labs.ai/research/playground#taxonomy-of-epistemic-failure-modes)

Use the **archived PDF** in this repository for byte comparisons with Zenodo.
Run `python3 verify.py` from the repository root to check the PDF hash,
citation identity and [package checksums](SHA256SUMS).
[Provenance](PROVENANCE.md) and the [reference audit](REFERENCE-AUDIT.md)
explain which files and citations were checked.

[Article metadata](metadata.json) · [CodeMeta](codemeta.json) ·
[Zenodo metadata](.zenodo.json) · [Machine-readable summary](llms.txt)

The paper reports 1,461 experiments, primarily on GPT-4o. This archive
contains the published registry in the PDF. The full corpus and recovered
working files remain with the author. The notebook and verifier cannot
independently classify the corpus or reproduce model interactions. Contact
<roli@hermes-labs.ai> about access. The author considers requests individually
and may need to redact material, reconcile its provenance or check redistribution rights.
