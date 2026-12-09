# Ozwell at HYROX Nashville

Results board for Ozwell members racing HYROX Nashville (Music City Center, Dec 9–13, 2026). Finishes are grouped by division and category and ranked fastest first.

## Two ways it runs

**As a Claude artifact** – staff can add, edit, delete and upload results right on the page. Those results live in the artifact's shared storage, not in this repo.

**From this repo (GitHub Pages, the Command Center, any web host)** – the board is read-only and reads its results from `results.csv` next to `index.html`. To add results, edit or replace `results.csv` and commit.

## results.csv format

One header row, then one row per result. Columns can be in any order.

| Column | Required | Example |
|---|---|---|
| name | yes | Jane Smith |
| date | no (race day) | 2026-12-11 or 12/11 |
| time | yes | 1:24:10 or 58:30 |
| division | no (defaults to Open) | Open, Pro, Doubles, Relay, Adaptive |
| category | no (defaults to Women) | Women, Men, Mixed |
| age_group | no | 30-34 |
| partner | no | Partner or relay team names |
| note | no | First race |

Rows missing a name or a readable time are skipped.

## Branding

Colors follow the Ozwell brand guidelines. Jost is a web stand-in for Visby CF. No logo is included yet; add only the official logo file.
