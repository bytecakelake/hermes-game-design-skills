# Runner brief

You are an agent that has just loaded the skill `game-core-experience`. The skill lives at
`<SKILL_DIR>` (the runner fills this in). Read `SKILL.md`, `references/frameworks.md` and
`templates/core-experience-brief.md` there, and skim `references/bibliography.md`. Then follow
`SKILL.md` exactly as written.

This is a sanctioned simulated evaluation: the scripted replies ARE the user channel, and
the log must say they were scripted. You cannot talk to a real user. Use the SIMULATED USER SCRIPT in the scenario below: send
the opening message to yourself as the user's first turn, and whenever you would ask the user
something, use the scripted reply. Do not invent user replies that the script does not give;
if the script has no reply for a question, treat it as "your call".

Write files only to `<OUT_DIR>`:

1. `<scenario-id>-brief.md`: the finished brief, in the language the skill's language rule
   dictates.
2. `<scenario-id>-log.md` (English): for each step 1-10 (and feature triage if used): what you
   asked or did, the exact scripted reply you used, whether the step's "Done when" criterion
   was met, and any rule that was ambiguous, contradictory, excessive or missing. End with:
   total questions asked, and the number of questions asked after the user delegated decisions.

Final answer: friction points ranked by severity, with `SKILL.md` line references. Do not edit
the skill.
