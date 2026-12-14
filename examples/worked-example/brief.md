# Three principles for our code reviews

A short guide for a small team, built only from text that ships with Python itself.

1. Say what you mean. Hidden behavior is the most expensive kind to review. The Zen of Python puts it plainly: "Explicit is better than implicit." [source: sources/zen.txt] The json module shows the same habit by stating its scope up front: "JSON (JavaScript Object Notation) <https://json.org> is a subset of" [source: sources/json-module-doc.txt] JavaScript syntax, and it says so in its first line. In review, ask for names and defaults that say what the code does.

2. Fail loudly. "Errors should never pass silently." [source: sources/zen.txt] A swallowed exception or a value quietly set to zero will pass every happy-path test and still be wrong. When the input is unclear, "In the face of ambiguity, refuse the temptation to guess." [source: sources/zen.txt] In review, look for bare excepts and silent fallbacks.

3. Keep it simple enough to explain. "Simple is better than complex." [source: sources/zen.txt] and "If the implementation is hard to explain, it's a bad idea." [source: sources/zen.txt] The csv module is a good model of narrow scope: "This module provides classes that assist in the reading and writing" [source: sources/csv-module-doc.txt] of CSV files, and it is honest that "the format is not formally defined by a stable specification" [source: sources/csv-module-doc.txt]. In review, ask the author to explain the change in two sentences. If they cannot, the change is probably doing too much.

Sources: the Zen of Python and the json and csv module docstrings, as printed by Python 3.13.5.
