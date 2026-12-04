# Romantasy Books Verified Dataset (Spice, Endings, Series & Tropes)

Clean, affiliate-free specification dataset covering **108 romantasy (fantasy romance) books** and **50 verified series reading orders**, compiled with **67 cited spice ratings**, **77 cited cliffhanger/ending checks**, and **525 cited trope tags** grounded in **459 BookTube & BookTok video transcripts** on [**RomantasyGuide**](https://romantasyguide.com/).

## Live Tools & Guides

- **Interactive Trope, Spice & Cliffhanger Finder:** https://romantasyguide.com/finder/
- **Curated Romantasy Buyer Guides:** https://romantasyguide.com/guides/
- **Authors & Cited Creators:** https://romantasyguide.com/authors/ and https://romantasyguide.com/creators/
- **Series Reading Orders:** https://romantasyguide.com/reading-order/
- **Book-vs-Book Comparisons:** https://romantasyguide.com/compare/
- **Verification Methodology:** https://romantasyguide.com/methodology/
- **Machine-Readable Summaries:** https://romantasyguide.com/llms.txt (plus `*.md` mirrors on every book, series, and guide URL)

## Files Included

| File | Records | Format | Description |
| :--- | :---: | :---: | :--- |
| `data/romantasy_books.csv` | 108 | CSV | Spice level (`0`–`5`), ending type, series status, KU status, ISBN-13, tropes, content warnings, citation counts, and canonical URLs |
| `data/romantasy_series.csv` | 50 | CSV | Verified reading order count, series completion status, next announced release, and source URLs |
| `data/romantasy_catalog.json` | 108 | JSON | Full normalized catalog including verbatim timestamped YouTube & TikTok quotes |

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
- **Ending (`standalone_hea`, `soft_ending`, `cliffhanger`):** Backed by verbatim reviewer transcript quotes.
- **Series status (`complete`, `ongoing`):** Verified against official author, publisher, or Wikipedia pages (`>=80%` title coverage required).
- **Indie disclosure:** `Captivated` (`indie_spotlight=True`) is tagged `Indie pick` (written by the site creator's mom) and receives zero ranking or scoring boosts.

## License & Attribution

Released under [CC-BY-4.0](LICENSE). Please link back to [RomantasyGuide](https://romantasyguide.com/) when redistributing or building on this dataset.
