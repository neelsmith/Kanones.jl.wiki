Work notes.

1. ✅ FST source is copied over (generic fst symbols, and project-specific alphabet)
2. Rules and stems go through a parallel pipeline:
    - `read[stem|rule]row(KanonesIO, delimitedrow) |> fst`
3. Build system installed (top-level fst + make file)


## Unicode Greek

- It should be possible to use Unicode Greek in SFST.
- But should work only on forms stripped of accent: this is the hypothesis.
- Wrapper function generates accent for analysis and verifies.  Comparing generated to actual.

