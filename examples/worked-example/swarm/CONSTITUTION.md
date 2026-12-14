# Constitution: code review brief

C1. Every quotation is verbatim from its cited source file, punctuation included. Check: for each quote, grep -F -c the exact text in the cited file; the count must be at least 1.
C2. Every quotation of four or more words carries a [source: path] tag. Check: read each quote and confirm a tag follows it.
C3. The brief has at least six source-tagged quotations from at least two different source files. Check: count the tags and the distinct files.
C4. The brief is 350 words or fewer, has a title and exactly three numbered principles. Check: wc -w brief.md, and count the numbered items.
C5. The source files are what the interpreter printed: python3 -c "import this", the json and csv module __doc__, and python3 --version. Check: regenerate each one and diff it.
C6. No em dashes or double hyphen dashes in the brief's own prose. Check: search the brief, outside quotes.
C7. The brief names its sources and the Python version. Check: the last line names them.
C8. Every claim the brief makes about a source can be confirmed by opening that source; anything else is phrased as the team's advice. Check: read each claim next to its cited file. (Added by ruling D1.)
