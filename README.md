# Not That Dominica

Code and data behind **Not That Dominica**, piece on [Filed Under Mhea](https://filedundermhea.substack.com).
It asks how often the world mixes up Dominica and the Dominican Republic, and where.

## What's in here

| Folder | What it holds |
|---|---|
| `data/raw/` | The 921 search results as collected, the hand checks, the two raw lists of mix-ups (34 sightings), notes on how each was gathered, name facts and the map |
| `data/processed/` | Every search result with its label, the 23 separate mix-ups, and every number the essay quotes (`findings.json`) |
| `data/quotes.md` | Every quote used in the essay, with source and link |
| `data/sources.md` | The main sources and what each was used for |
| `src/` | Scripts to label the search results, build the mix-up list, count and check, and draw the charts, plus the script that records the hand checks |
| `notebooks/` | The whole analysis in one notebook |
| `charts/` | The charts and drawings used in the essay |

See [METHOD.md](METHOD.md) for the rules: how a search result is labelled, how the hand
checks work, how sightings become mix-ups, and the checks.

## The short version

- **The internet mostly knows the difference.** In 37 everyday searches for "Dominica" plus
  a topic, 6% of results I could place were about the Dominican Republic (47 of 779).
- **Unless you ask about the Republic's famous things.** "Dominica cigars" gave 21 of 21
  Republic results and "Dominica baseball" 18 of 21. Without those two topics the rate
  is 1.1%. 29 of the 37 topics had no Republic results at all.
- **Searches that already contain the mistake** ("Dominica Republic", "Dominica Spanish",
  "Dominica Punta Cana") were 94% Republic (59 of 63). But the first result for
  "Dominica Republic" was Dominica's own Wikipedia page.
- **The word "Dominican" is a coin toss.** Of 58 titles that say "Dominican" without
  "Republic", 25 were about Dominica, 26 about the Republic and 7 couldn't be told.
- **23 documented mix-ups, 2001 to 2026**, from a Ukrainian government statement about a
  ship's flag to a cookbook, a US visa and a sports photo site. 18 of the 23 call
  Dominica the Republic; only 5 go the other way.
- **The headline holds under every check**: top 10 results only (6.5%), one result per
  website (6.0%), rules without hand labels (6.0%), every "can't tell" counted as
  Dominica (5.5%).

## How to run it

```bash
pip install -r requirements.txt
python src/classify_search.py   # labels every search result
python src/prepare_mixups.py    # merges sightings into separate mix-ups
python src/analyse.py           # counts and checks, writes findings.json
python src/make_charts.py       # draws charts/
```

Or open `notebooks/not_that_dominica.ipynb` and run all cells.

The charts use the Carlito font (a free match for Calibri). Without it, matplotlib falls
back to its default font and the charts still draw.

## Limits

- **One day, one search tool, in English.** The search test was run on 15 December 2026
  with a general web search tool returning US results. Another day, engine or language
  would give different numbers. The searches can't be rerun to get the same list, so the
  raw results are kept here.
- **Titles and addresses only.** Pages weren't opened, so a page whose title and address
  give no clue is left as "can't tell" (79 of 921) and kept out of the percentages.
- **The mix-up list is only what got written down.** It's built from public pages in
  English and leans on a few Dominican websites that collect these stories. Five of the 23
  are only claimed by one person and couldn't be checked. Private social media posts were
  left out. The real number of mix-ups is far bigger.

## Credits

Map data: Natural Earth (public domain). Everything else, including the drawings, is my own.

Data and code: [MHEA: choose a licence, for example CC BY 4.0 for the data and MIT for the code].
