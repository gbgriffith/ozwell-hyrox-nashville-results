# Ozwell at HYROX Nashville

Results board for 18 Ozwell Fitness athletes racing HYROX Nashville (Music City Center, Dec 9–13, 2026). The page reads `data/results.json` on load. Nobody has to upload a file for the public site.

A countdown at the top shows the next tracked start. A row says Racing now after its Central time wave begins, then Awaiting results if three hours pass with no finish. Each posted finish notes its best station by official station place, and an Ozwell recap lists those finishes in day order. Wave times are read as Central time and displayed in Eastern time, with Central time in parentheses. Entries are grouped by race day, Wednesday through Sunday, and ordered by start wave. Someone who races more than once appears under each day. Anyone with no Nashville start list or result is listed at the bottom as “Not raced yet.” Split times open under the row. The header still shows the fastest finish in each division on its own, so a relay time is not compared with a singles time.

Doubles and relay rows are team entries. The finish and the splits belong to the team. When the official page publishes per-leg splits, those are shown under each member’s name.

## Update results

`scripts/update_results` reads `data/roster.txt` and searches the public HYROX start list and results pages for **2026 Nashville** only (the same pages as [results.hyrox.com](https://results.hyrox.com/) and [startlist.hyrox.com](https://startlist.hyrox.com/)). It does not call a private API.

```bash
python3 scripts/update_results
```

Commit `data/results.json` and `results.csv` after it runs.

The script prints athletes with a finish, upcoming races, names it could not find, and any ambiguous matches. An ambiguous match is the same roster name, or one of that athlete's aliases, on more than one Nashville entry in the same division and category. Those entries are left out unless a bib pin picks one of them.

## data/roster.txt

One athlete per line. The name before `|` is the name on the page. Later names are aliases and use the same collision rule.

```
Stacey Weimer | Stacey Ferguson
Lauren Littell bib:171050 !bib:125023
```

`bib:171050` keeps that bib when Lauren matches more than once in the same division and category. `!bib:125023` is never her, including on later runs. Her Friday doubles entry uses a different bib, so it stays. A line that both pins and excludes the same bib is rejected.

When an alias is the name HYROX published, the row uses the roster name and notes the listed name, such as “Stacey Weimer listed as Stacey Ferguson”.

## data/results.json

| Field | Meaning |
|---|---|
| `roster` | Athletes who always appear on the page |
| `entries` | One object per race (a team is one entry) |
| `entries[].division` | `Open`, `Pro`, `Doubles`, `Pro Doubles`, `Relay`, or `Adaptive` |
| `entries[].category` | `Women`, `Men`, or `Mixed` |
| `entries[].status` | `finished`, `upcoming`, or `disqualified` |
| `entries[].seconds` | Finish time in seconds, or `null` |
| `entries[].rank` | Official gender rank, when posted |
| `entries[].members` | Athletes on that entry, in official order |
| `entries[].ozwellMembers` | Roster names on that entry |
| `entries[].teamName` | Team name when HYROX lists one that is not just the members |
| `entries[].splitsScope` | `individual` or `team` |
| `entries[].splits` | Run 1–8, eight stations, Roxzone, run total, best run lap |
| `entries[].memberSplits` | Per-leg splits when the official page published them |
| `entries[].listedAs` | Roster name and the official name, when they differ |
| `rosterRules` | Aliases, pinned bibs, and excluded bibs from `data/roster.txt` |
| `ambiguous` | Matches that were left out |
| `excluded` | Bibs the roster file told the script to skip |

`results.csv` is a flat copy of the finishes (`name,division,category,time,date,age_group,partner,note`) so the older spreadsheet path still loads. Rows already represented in the JSON are not shown twice. Splits live only in the JSON.

Hand edits belong in `data/results.json`, using the fields above. A finish needs `status` of `finished` and `seconds`. An athlete with no entry is still drawn from `roster`.

## Two ways it runs

**From this repo (GitHub Pages)** – read-only. The board loads `data/results.json`.

**As a Claude artifact** – staff can add, edit, delete, and upload results on the page. Those edits live in the artifact’s shared storage, not in this repo. CSV columns can be in any order. `name` and `time` are required. Division defaults to Open and category to Women. Time is `h:mm:ss` or `mm:ss`.

## Branding

Colors follow the Ozwell brand guidelines. Jost is a web stand-in for Visby CF. No logo is included yet; add only the official logo file.
