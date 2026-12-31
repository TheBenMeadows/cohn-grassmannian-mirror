[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/TheBenMeadows/cohn-grassmannian-mirror/badge)](https://scorecard.dev/viewer/?uri=github.com/TheBenMeadows/cohn-grassmannian-mirror)

# cohn-grassmannian-mirror

This repository is an unofficial copy of the values and credits in Henry Cohn's table of Grassmannian packings at https://cohn.mit.edu/grassmannian/. The page is read once an hour, and a commit is made when a row or a reference changed since the last read. It is here for programs that cannot load cohn.mit.edu and need to check their rows against the table.

Henry Cohn's page is the authority. Cite the page, not this repository. If this copy and the page differ, the page is correct. The files are tab-separated tables of the listed values and credits. The page's HTML and its text are not copied.

## Files

`grassmannian.tsv` has one row per table cell, sorted by m, then n, then N. The first line is a comment with the source URL and the time of the read in UTC. The columns are:

- `m`, `n`, `N`: a packing of N subspaces of dimension n in m dimensions, as the page states it.
- `value`: the squared chordal distance in the page's table (rounded down on the page).
- `bound`: the page's bound column (rounded up on the page), or empty where that cell of the page is empty.
- `starred`: `yes` when the page marks the row with a star.
- `noted_optimal`: `yes` when the credit text says "optimal packing" or "proof of optimality".
- `credit`: the credit text as the page shows it, with reference numbers in square brackets.

`references.tsv` has one row per entry of the page's reference list: `ref` (the number), `names` and `title`, with superscripts written after `^`. Cohn numbers his references alphabetically, so a new reference changes the numbers of the references after it. Read a credit's reference number with the `references.tsv` of the same commit.

`read.json` gives the read time in UTC, the number of rows, the number of references, the sha256 of `grassmannian.tsv`, and the number of rows that cite each reference number.

`changes/<read time>.tsv` (the UTC read time without colons, as in `2026-12-29T202124Z.tsv`) is written for each read in which a row changed. It has one line per changed cell, with the columns `cell` (m,n,N), `old_value`, `new_value`, `old_credit`, `new_credit` and `note`. The note names a change to the bound, the star or the optimality mark, a new cell or a removed cell. If a credit changed only in its reference numbers, the note has the form "reference numbers changed: [50] -> [51]; names and titles unchanged". A change file is not written for the first read.

## Checks before each commit

A read is not written when it fails one of these checks:

- Row count: above 3,000 and within 2% of the previous read.
- Values: each one is a decimal number.
- Credits: each reference number in them is in the page's reference list.
- Changed rows: at most 60% of the rows in one read. Rows whose credit changed only in its reference numbers are not counted.

A failed check stops the update until a later read passes. `read.json` and the newest commit message give the time of the latest read that changed something. If no commit appeared in an hour, either nothing changed or the read failed a check.

Maintained by Benjamin Meadows, who also appears in the table's credits as "B. Meadows". To report an error in this copy or to ask for its removal, open an issue in this repository.
