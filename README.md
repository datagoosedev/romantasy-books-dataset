---
pretty_name: Romantasy Books Spice, Cliffhanger & Trope Index
license: cc-by-nc-4.0
language:
  - en
tags:
  - books
  - literature
  - fantasy
  - romance
  - romantasy
  - booktok
size_categories:
  - n<1K
configs:
  - config_name: books
    data_files: data/romantasy_books.csv
    default: true
  - config_name: series
    data_files: data/romantasy_series.csv
---

# Romantasy Books Verified Index (Spice, Cliffhangers, Series & Tropes)

Aggregate, affiliate-free specification dataset covering **250 romantasy (fantasy romance) books** and **96 book series**, compiled with **154 spice scores (`0`–`5`)**, **194 ending checks** (**48%** cliffhangers, **46** standalone HEAs), and **1137 trope tags** derived from **910 BookTube & BookTok transcripts** on [**RomantasyGuide**](https://romantasyguide.com/).

> **Aggregate index only:** Timestamped BookTube & BookTok review quotes, full step-by-step series reading orders, and spoiler-gated content warning details stay on [**RomantasyGuide**](https://romantasyguide.com/) via each row's `canonical_url`.

## Live Tools & Guides

- **Interactive Trope, Spice & Cliffhanger Finder:** https://romantasyguide.com/finder/
- **Curated Romantasy Buyer Guides:** https://romantasyguide.com/guides/
- **Authors & Cited Creators:** https://romantasyguide.com/authors/ and https://romantasyguide.com/creators/
- **Series Reading Orders:** https://romantasyguide.com/reading-order/
- **Book-vs-Book Comparisons:** https://romantasyguide.com/compare/
- **Verification Methodology:** https://romantasyguide.com/methodology/

## Files Included

| File | Records | Format | Description |
| :--- | :---: | :---: | :--- |
| `data/romantasy_books.csv` | 250 | CSV | Spice score (`0`–`5`), ending type, series status, KU status, ISBN-13, trope keys, warning count, citation counts, and canonical URLs |
| `data/romantasy_series.csv` | 96 | CSV | Series completion status, published book count, upcoming release flag, and canonical reading-order URLs |
| `data/romantasy_catalog.json` | 250 | JSON | Normalized aggregate index (metadata, labels, and canonical URLs; verbatim reviewer quotes omitted) |
| `notebooks/romantasy_spice_vs_cliffhangers.ipynb` | — | Notebook | Exploratory charts for cliffhanger rate, spice distribution, page length vs. heat, and top tropes |

## Quickstart (Python / pandas)

```python
import pandas as pd

books = pd.read_csv("data/romantasy_books.csv")
series = pd.read_csv("data/romantasy_series.csv")

# Verified cliffhanger-free standalones / HEAs
no_cliff = books[books["ending"] == "standalone_hea"]
print(no_cliff[["title", "author", "spice_0_to_5", "pages", "canonical_url"]])

# Completed series you can binge today
done = series[series["status"] == "complete"]
print(done[["series_name", "author", "published_books", "canonical_url"]])
```

## Schema & Verification Rules

- **No guesswork:** Missing fields stay empty/`null` rather than inferred.
- **Spice (`0`–`5`):** Assigned only when verified verbatim across at least **2 independent** BookTube/BookTok video transcripts (`0` = kissing at most, `1` = mild/fade-to-black, `2` = closed door, `3` = open door, `4` = explicit, `5` = very explicit).
- **Ending (`standalone_hea`, `soft_ending`, `cliffhanger`):** Backed by verbatim reviewer transcript quotes on the canonical book page.
- **Series status (`complete`, `ongoing`):** Verified against official author, publisher, or Wikipedia pages (`>=80%` title coverage required).
- **Indie disclosure:** `Captivated` (`indie_spotlight=True`) is tagged `Indie pick` (written by the site creator's mom) and receives zero ranking or scoring boosts.

## Pipeline & Transcript Tooling

Timestamped BookTube & BookTok transcript verification in our ingestion pipeline uses [Supadata](https://supadata.ai/?ref=romantasyguide) *(developer referral link; all dataset CSV/JSON files remain 100% affiliate-free)*.

## License & Attribution

Released for non-commercial research and analysis under [CC-BY-NC-4.0](LICENSE). Please link back to [RomantasyGuide](https://romantasyguide.com/) when redistributing or building on this dataset.
