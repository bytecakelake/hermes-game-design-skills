# Evals for game-core-experience

Scripted-user regression scenarios. They check **behaviour** (does the agent follow the
skill's rules?), not the quality of a particular game idea. LLM output varies between runs, so
there are no golden briefs: a run is graded against `assertions.md`.

## Layout

| Path | Purpose |
|---|---|
| `runner-brief.md` | Instructions given to the agent under test (with the scenario appended) |
| `scenarios/*.md` | Simulated user scripts; each says which assertions apply |
| `assertions.md` | Behavioural checks, IDs used in result tables |
| `judge-brief.md` | Instructions for the grader |
| `results/` | One results table per eval round (scores and short evidence, not full briefs) |

## How to run

1. For each scenario × model, start a fresh agent with no prior context. Give it
   `runner-brief.md` + the scenario file. It writes `<scenario>-brief.md` and
   `<scenario>-log.md` to a scratch directory.
2. Give a grader (preferably a different model family than the runners) `judge-brief.md`,
   `assertions.md`, the scenario, and the two output files.
3. Record the scores in `results/<date>-<skill version>.md`.

Run it when a rule in `SKILL.md` or the template changes, not for wording fixes.

## Limits

- Passing both scenarios is a minimum bar, not proof that the skill works for every kind
  of game. Add scenarios when a new failure type appears instead of tuning the skill to
  these two.
- Scripted users cannot react the way a real person would; a run can only show whether the
  agent asks, marks, preserves and decides as the skill says.
