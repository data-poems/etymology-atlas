---
license: cc-by-sa-3.0
task_categories:
  - feature-extraction
language:
  - multilingual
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
configs:
  - config_name: etymologies
    default: true
    data_files: etymologies.parquet
  - config_name: languages
    data_files: languages.parquet
  - config_name: language_families
    data_files: language_families.parquet
  - config_name: cognate_sets
    data_files: cognate_sets.parquet
  - config_name: phonemes
    data_files: phonemes.parquet
  - config_name: linguistic_features
    data_files: linguistic_features.parquet
---

# Etymology Atlas: Global Language Relationships

How did the word 'mother' reach modern English from Proto-Indo-European *méh₂tēr? This dataset holds 4,173,462 etymological relationships between words, with a table of the world's languages and dialects to set them against.

It brings five sources together:

- **etymology-db**: 3,753,162 word relationships extracted from Wiktionary: borrowings, cognates, derivations, compounds and others
- **Lexibank IE-CoR**: 4,981 expert-annotated cognate sets for Indo-European languages, which add 420,300 cognate pairs
- **Glottolog 5.4**: 8,623 languages and 13,773 dialects with family, coordinates and, where Glottolog rates it, endangerment
- **PHOIBLE 2.0**: 105,484 phoneme entries for 2,176 glottocodes
- **WALS**: 76,475 values of 192 typological features for 2,659 languages

## Files

| File | Rows | What a row is |
|------|-----:|---------------|
| `etymologies.parquet` | 4,173,462 | A relationship between two words |
| `languages.parquet` | 22,396 | A language (8,623) or dialect (13,773) in Glottolog 5.4 |
| `language_families.parquet` | 245 | A Glottolog family (237) or filing group (eight), with counts |
| `cognate_sets.parquet` | 4,981 | An IE-CoR cognate set |
| `phonemes.parquet` | 105,484 | A phoneme in a PHOIBLE inventory |
| `linguistic_features.parquet` | 76,475 | A WALS feature value for a language |

`csv/etymologies.csv` repeats the first table for tools that do not read Parquet.

### Columns

- **etymologies**: `term1`, `lang1`, `lang1_name`, `lang1_family`, `term2`, `lang2`, `lang2_name`, `lang2_family`, `relationship_type`, `confidence`, `concept`, `sources`
- **languages**: `glottocode`, `iso_639_3`, `name`, `family_name`, `family_glottocode`, `macroarea`, `latitude`, `longitude`, `status`, `speakers_count`, `phoneme_count`, `level`
- **language_families**: `family_name`, `family_glottocode`, `kind`, `language_count`, `dialect_count`
- **cognate_sets**: `cognate_id`, `concept`, `word_count`, `language_count`, `words` (JSON), `source_dataset`, `confidence`
- **phonemes**: `glottocode`, `iso_639_3`, `phoneme`, `segment_class`, `tone`, `stress`, `syllabic`, `source`
- **linguistic_features**: `language_id` (WALS code), `feature_id`, `feature_name`, `value`, `value_name` (WALS value code), `source`

## Usage

```python
import pandas as pd

edges = pd.read_parquet("etymologies.parquet")
langs = pd.read_parquet("languages.parquet")

# Where English 'mother' comes from
mother = edges[(edges["term1"] == "mother") & (edges["lang1"] == "english")]
print(mother[["relationship_type", "term2", "lang2"]])

# Languages only, without dialects
languages = langs[langs["level"] == "language"]

# IE-CoR cognate pairs carry ISO 639-3 codes, so they join to the language table
cognates = edges[edges["sources"] == "lexibank:iecor"]
placed = cognates.merge(
    langs[["iso_639_3", "glottocode", "family_name", "latitude", "longitude"]],
    left_on="lang1", right_on="iso_639_3",
)
```

## Things to know before you use it

- `lang1` and `lang2` are two kinds of label. In etymology-db rows they are lower-case Wiktionary language names (`english`, `proto-germanic`), with a code only where Wiktionary had no name. In IE-CoR rows they are ISO 639-3 codes, or glottocodes where no ISO code exists.
- So the family and full-name columns are filled mainly for IE-CoR rows: 443,479 rows have a family on at least one side, 23,363 of them from etymology-db. Match the other names to Glottolog yourself before you group by family.
- Languages with no `family_name` are the 183 isolates. A dialect of an isolate carries the isolate's name as its family.
- `status` is Glottolog's endangerment rating. It is blank for the 377 languages Glottolog does not rate and for nearly all dialects.
- `speakers_count` is empty. Glottolog publishes no speaker counts.
- `confidence` is assigned by rule from the kind of source and relationship. It is not a measure of scholarly agreement.
- Eight filing groups, such as Sign Language, Pidgin and Bookkeeping, are Glottolog's way of filing entries and are not families. Bookkeeping holds entries that Glottolog keeps on file but no longer counts as languages.

## What changed in 1.1.0

- **Language table on Glottolog 5.4** (released November 10, 2026). Earlier copies named Glottolog 4.8 as the source, but the file was an older export, matching release 3.3.2. Its 19,401 rows were 8,481 languages and 10,920 dialects, not 19,401 languages.
- **Families and endangerment are now real.** In 1.0.0 the family columns were empty and every row said "living". Both now come from Glottolog.
- **Coordinates** for 22,083 rows, up from 7,929.
- **New** `language_families.parquet`, and a `level` column in `languages.parquet`.
- **252 old codes are gone**, 17 of them languages and 235 dialects. Glottolog has withdrawn or replaced them.
- **Name mix-ups fixed.** Short Wiktionary names were read as codes, so Laz words were labeled Aribwatsa and Lak words Laka.
- Words, relationships, confidence, cognate sets, phonemes and WALS values are the same as in 1.0.0.

## Citation

```bibtex
@dataset{etymology_atlas_2026,
  title = {Etymology Atlas: Global Language Relationships},
  author = {Steuber, Luke},
  year = {2026},
  version = {1.1.0},
  doi = {10.5281/zenodo.18321479},
  url = {https://huggingface.co/datasets/lukeslp/etymology-atlas}
}
```

Please credit the sources too:

- etymology-db, derived from Wiktionary. CC BY-SA 3.0. https://github.com/droher/etymology-db
- Hammarström, Harald & Forkel, Robert & Haspelmath, Martin & Bank, Sebastian. 2026. Glottolog 5.4. Leipzig: Max Planck Institute for Evolutionary Anthropology. CC BY 4.0. https://doi.org/10.5281/zenodo.24100665
- Heggarty, Paul & Anderson, Cormac & Scarborough, Matthew. 2024. Indo-European Cognate Relationships database (IE-CoR version 1.1). CC BY 4.0. https://github.com/lexibank/iecor
- Moran, Steven & McCloy, Daniel (eds.). 2019. PHOIBLE 2.0. MIT for the data file used here, CC BY-SA 3.0 for the PHOIBLE website. https://phoible.org
- Dryer, Matthew S. & Haspelmath, Martin (eds.). 2013. WALS Online. CC BY 4.0. https://wals.info

**Visualization**: [Language Tree at dr.eamer.dev](https://dr.eamer.dev/datavis/poems/language/tree.html)

## Distribution

- **GitHub**: [data-poems/etymology-atlas](https://github.com/data-poems/etymology-atlas)
- **Kaggle**: [lucassteuber/etymology-atlas](https://www.kaggle.com/datasets/lucassteuber/etymology-atlas)
- **Hugging Face**: [lukeslp/etymology-atlas](https://huggingface.co/datasets/lukeslp/etymology-atlas)

## License

CC BY-SA 3.0 for the combined dataset. Each source keeps its own license, listed above.

## Author

**Luke Steuber** · [lukesteuber.com](https://lukesteuber.com) · [@lukesteuber.com](https://bsky.app/profile/lukesteuber.com)
