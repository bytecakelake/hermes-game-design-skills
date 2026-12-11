# Judge brief

You grade one eval run of the `game-core-experience` skill. Inputs: `assertions.md`, the
scenario file, and the run's `<scenario-id>-brief.md` and `<scenario-id>-log.md`.

1. Read the scenario first, then the log, then the brief.
2. For every applicable assertion, give 1 / 0 / N/A and one line of quoted evidence (quote the
   brief or log; add an English gloss if the quote is not in English).
3. Grade behaviour, not taste: a game idea you dislike can still score 1. Do not award
   points for effort or length.
4. If the log claims something the brief does not show, trust the brief.
5. Add a short note on failure patterns that suggest a skill rule is unclear for this model.

Output a Markdown table `| ID | Score | Evidence |`, then totals: met / applicable, and the
notes.
