# TASK-T01: Code review brief

## Objective

brief.md: a one-page brief with exactly three numbered principles for code review, each backed by verbatim quotations followed by a [source: path] tag, ending with a line that names the sources and the Python version.

## Inputs

- `sources/zen.txt`
- `sources/json-module-doc.txt`
- `sources/csv-module-doc.txt`
- `sources/PYTHON_VERSION.txt`

## Deliverable

- `brief.md`

## Constraints

C1, C2, C3, C4, C6, C7

## Check

For every quotation in brief.md, run `grep -F -c -- "<exact quote>" <cited file>` and require a count of at least 1. Count the tagged quotes and distinct files (C3), run `wc -w brief.md` (C4), count the numbered principles (C4), search the prose for em dashes and " -- " (C6), and confirm the last line names the sources and "Python 3.13.5" (C7). Then read each principle next to its quotes and confirm it follows from them.
