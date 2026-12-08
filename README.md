**English** · [Magyar](README.hu.md)

# AWK assignment

A set of small AWK scripts written as university coursework. The repository was uploaded on 1 July 2017 as a reference copy. The course name and the university are not recorded in the repository.

## What the assignment was

Each numbered folder holds one exercise: an AWK script and, where needed, the test data it was run on. The folder numbers are the exercise numbers from the course task list. Comments and output are in Hungarian.

## Contents

| Folder | Script | What it does |
| :-- | :-- | :-- |
| `67/` | `aktktalktfeb.awk` | Runs `ls -lR` and prints the directories whose month column is `febr` (February in a Hungarian locale). The test folders were created with `touch -a -m -t`. |
| `71/` | `lslminmaxatlag.awk` | Reads `ls -l` output and prints the smallest and largest file with its name, then an average size. `a.txt` … `h.txt` are test files. |
| `72/` | `forditva.awk` | Saves `ls -l` into a file called `lista`, then prints odd lines unchanged and even lines reversed with `rev`. `szerver.txt` is a sample output. |
| `74/` | `gyakorisag.awk` | Prints the file name, then the most frequent line of the input and its count. |
| `80/` | `osszesteli.awk` | Reads `otos.csv` (semicolon-separated Hungarian five-number lottery results) and prints year, week and date for the draws that had a jackpot winner. |
| `91/` | `csvbolhtmltablazat.awk` | Converts a comma-separated file (`adat.csv`, stock tickers and company names) into an HTML table. `adat.html` and `szerver.html` are sample outputs. |

## Tech

- AWK (`#!/usr/bin/awk -f`), with shell commands called from AWK (`ls`, `rev`).
- Some scripts expect Hungarian locale output from `ls` (month names such as `febr`).

## How to run

```sh
awk -f 74/gyakorisag.awk 74/adat.txt
awk -f 80/osszesteli.awk 80/otos.csv
awk -f 91/csvbolhtmltablazat.awk 91/adat.csv > table.html
ls -l | awk -f 71/lslminmaxatlag.awk
(cd 72 && awk -f forditva.awk)   # writes the file "lista" in 72/
(cd 67 && awk -f aktktalktfeb.awk)
```

## Status

Archived coursework. Kept for reference and not maintained.

## Licence

No licence file is included. All rights reserved.

## Author

Armand Viktor Bozsik
