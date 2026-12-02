---
license: cc-by-sa-3.0
task_categories:
  - feature-extraction
language:
  - en
tags:
  - linguistics
  - etymology
  - historical-linguistics
  - cognates
  - language-families
  - indo-european
  - phonology
  - typology
  - nlp
  - glottolog
  - wiktionary
pretty_name: "Etymology Atlas: Global Language Relationships"
size_categories:
  - 1M<n<10M
---

# Etymology Atlas: Global Language Relationships

I use this repository to document Etymology Atlas, an externally hosted dataset of word relationships and language metadata. The Parquet records are distributed separately on Hugging Face and Kaggle.

The checked-in `dataset_stats.json` reports 4,173,462 etymological relationships and 19,401 languages for version 1.0.0, generated January 20, 2026. It contains aggregate statistics, not individual records.

## Data sources

The dataset documentation identifies five third-party sources:

- **etymology-db / Wiktionary**: Word relationships, including borrowings, cognates, and derivations; `dataset_stats.json` attributes 3,753,162 relationships to etymology-db.
- **Glottolog**: Language metadata.
- **Lexibank IE-CoR**: Indo-European cognate groups.
- **PHOIBLE**: Phoneme inventories; `dataset-metadata.json` names PHOIBLE 2.0.
- **WALS**: Typological features.

This repository does not include the source snapshots, processing scripts, source-specific citations, or upstream license notices. Apart from the PHOIBLE version named above, the upstream versions are not recorded. The dataset citation below does not replace attribution to these sources.

## Files

| File | Records | Description |
|------|---------|-------------|
| `etymologies.parquet` | 4.17M | Core etymology graph |
| `languages.parquet` | 19,401 | Language metadata from Glottolog |
| `cognate_sets.parquet` | 4,981 | Expert cognate groups (IE-CoR) |
| `phonemes.parquet` | 105,484 | PHOIBLE phoneme data |
| `linguistic_features.parquet` | 76,475 | WALS typological features |

These filenames are listed in `dataset-metadata.json`; the counts come from `dataset_stats.json`. The Parquet files are not included in this Git repository.

## Quick Start

1. Open the [Hugging Face dataset mirror](https://huggingface.co/datasets/lukeslp/etymology-atlas) and select **Files and versions**.
2. Download `etymologies.parquet` and `languages.parquet` into the repository root for the example below. Download the other three files in the table separately if needed. Keep their filenames unchanged.
3. From the repository root, create a Python environment and install pandas with a Parquet reader:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install pandas pyarrow
```

The download and installation steps require network access. This repository has no dependency manifest or pinned versions, and the remote file listing has not been verified here.

Run this Python example from the same directory to inspect the downloaded schema:

```python
import pandas as pd

etymologies = pd.read_parquet("etymologies.parquet")
languages = pd.read_parquet("languages.parquet")

for name, table in (("etymologies", etymologies), ("languages", languages)):
    print(name)
    print(table.dtypes)
    print(table.head())
```

## Current limits

The actual record schema and join keys cannot be verified from the aggregate statistics in this clone. Inspect both downloaded tables before filtering records or joining language metadata; a shared `glottocode` column is not established by the files here. There are no build scripts or tests, and the Python example has not been run against the external records.

## Citation

```bibtex
@dataset{etymology_atlas_2026,
  title = {Etymology Atlas: Global Language Relationships},
  author = {Steuber, Luke},
  year = {2026},
  doi = {10.5281/zenodo.18321479},
  url = {https://huggingface.co/datasets/lukeslp/etymology-atlas}
}
```

**Visualization**: [Language Tree at dr.eamer.dev](https://dr.eamer.dev/datavis/poems/language/tree.html)

## Distribution

- **GitHub**: [data-poems/etymology-atlas](https://github.com/data-poems/etymology-atlas)
- **Kaggle**: [lucassteuber/etymology-atlas](https://www.kaggle.com/datasets/lucassteuber/etymology-atlas)
- **HuggingFace**: [lukeslp/etymology-atlas](https://huggingface.co/datasets/lukeslp/etymology-atlas)

## License

The existing [LICENSE](LICENSE), Hugging Face card, and distribution metadata declare CC BY-SA 3.0. That declaration does not establish the applicable terms for every third-party source or the combined dataset. Source versions, citations, upstream notices, and license compatibility still need confirmation before the combined dataset's licensing can be treated as established.
