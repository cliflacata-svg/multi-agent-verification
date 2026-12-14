# Worked example: a brief with quotes that have to be real

This is a small, complete run of the multi-agent-verification skill, done by hand. One agent session played the boss, the worker and the checker in separate passes (the skill's degraded mode). The checker started from the source files every time and never trusted what the worker said about its own work. The whole run is here: the standard, the ledger, the spec, both checker verdicts and the dispute.

## The job

Write a one-page brief for a small engineering team: three principles for code review, each backed by quotes from text that ships with Python itself. The sources are the Zen of Python and the json and csv module docstrings, saved to `sources/` from Python 3.13.5. The non-negotiable: every quote has to be verbatim.

## What happened

1. The boss wrote `swarm/CONSTITUTION.md` (testable clauses) and `swarm/specs/TASK-T01.md` (one task, with a Check a second agent can run).
2. Attempt 1. To see what a fast worker does, the worker wrote the brief from memory without opening the sources.
3. The checker ran the spec's Check: one `grep -F -c` per quote against its cited file. 2 of 7 quotes were not in the source. The json docstring quote was misremembered, and the csv quote ran across a line break in the source. Verdict: FAIL, with both defects located (`swarm/reports/TASK-T01/check-1.md`).
4. Attempt 2. The worker opened the sources and quoted single lines exactly. The checker re-ran every grep, and 8 of 8 matched. Verdict: PASS (`check-2.md`).
5. The checker also raised a DISPUTE. The run's intent said "no claims beyond the sources", but the constitution never said it, so the checker had no rule to apply. The boss ruled for the checker, added clause C8, and confirmed the brief already met it (`swarm/disputes/D1.md`).

None of the defects above were planted. The 5 Zen quotes written from memory were exact. The 2 docstring quotes were not.

## Re-run the check yourself

From this folder, each line should print 1:

```bash
grep -F -c -- "Explicit is better than implicit." sources/zen.txt
grep -F -c -- "Errors should never pass silently." sources/zen.txt
grep -F -c -- "JSON (JavaScript Object Notation) <https://json.org> is a subset of" sources/json-module-doc.txt
grep -F -c -- "the format is not formally defined by a stable specification" sources/csv-module-doc.txt
```

The full list is in the spec. Your Python version may print slightly different docstrings, which is why the sources are saved here. The rest of this repository does not run Python, and the skill does not require a Python version. 3.13.5 is only the interpreter that printed these excerpts.

The sources are short excerpts printed by the Python interpreter.

Excerpts from Python documentation: Copyright (c) 2001-2024 Python Software Foundation; All Rights Reserved. Used under the Python Software Foundation License Version 2.
