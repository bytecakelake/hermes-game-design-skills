# Framework reference

Compact, independently worded summaries of the theory behind each step. Full citations and
links to the originals: `bibliography.md`. These are reasoning lenses; where a claim is
empirical, its evidence is limited to the cited studies.

## Experience Goal / Essential Experience
- Fullerton (playcentric design): set player experience goals before features and test every
  iteration against them.
- Schell, Lens of Essential Experience: what experience should the player have, what is
  essential to it, and how can the game capture it?

## Fun focus (two independent cross-checks)
- **LeBlanc's 8 aesthetics** (listed in the MDA paper): Sensation, Fantasy, Narrative,
  Challenge, Fellowship, Discovery, Expression, Submission.
- **Lazzaro's 4 keys** (derived from observing players): Hard Fun (challenge, mastery),
  Easy Fun (curiosity, exploration), Serious Fun (changed internal state or real-world value),
  People Fun (social interaction).
- **Koster**: one strong account of fun is learning patterns; once nothing remains to learn,
  play tends toward boredom. Treat it as one source of fun, not a complete definition.

## MDA and extensions
- Mechanics → Dynamics → Aesthetics. Designers read left to right; players experience
  right to left. Use it reversed: fix the aesthetic, derive dynamics, then minimum mechanics.
- **Forward check** (inspired by systems-design practice, see bibliography): predict the
  behaviour a rule actually invites, including shortcuts and dominant strategies, because a
  backward trace only shows intent.
- DDE (Walk et al.) reframes MDA as Design, Dynamics, Experience and adds the player's
  sensory, emotional and narrative experience; later work on an emotion-based MDA and a
  2021 MDA ontology paper (bibliography) discusses further limits of the original model.

Trace table format:

| Aesthetic | Dynamic | Mechanic | Note |
|---|---|---|---|

## Design Pillars
- 3-5 short principles used as a decision filter. Good pillar = imperative + measurable edge
  + a "we will not" counterpart + a priority rank for when pillars conflict.

## Core loop / skill atoms (Cook)
- Skill atom: Action → Simulation → Feedback → Modelling (the player updates a mental model).
- Atoms chain into skill chains. A loop that stops producing new modelling turns into grind.
- Use the game's own cadence; outer loops matter only when they change the core decision.

## Sustainability
- **Flow** (Csikszentmihalyi): clear goals, immediate feedback, challenge roughly matching
  skill. Too hard → anxiety, too easy → boredom. GameFlow (Sweetser & Wyeth) adapts this to games.
- **SDT / PENS** (Ryan, Rigby, Przybylski): autonomy, competence and relatedness were
  associated with enjoyment and intention to keep playing in their studies. Use as a
  diagnostic lens, not a retention predictor.
- Hodent: perception, attention and memory are limited; check that feedback is perceivable.
- Hougaard & Knoche: describe gameplay as core tasks (aiming, pointing, steering, etc.) when
  the experience depends on moment-to-moment action.

## Lens audit (subset of Schell's lenses)
1. Essential Experience: does every system serve the Experience Goal?
2. Surprise: what will surprise the player, repeatedly?
3. Fun: which parts are fun, which aren't, and why?
4. Problem Solving: what problems does the player solve, and are they interesting?
5. Meaningful Choices: are choices real (no dominant strategy)?
6. Feedback: can the player act on, or reasonably infer, what happened? Full causal
   disclosure is not required; unreadable feedback is a failure.

## Falsification test ("find the fun")
- Test one risky mechanic → behaviour → feeling link at the lowest fidelity that could change
  the result. Fix before play: observable behaviour, a neutral debrief question, and
  pass / revise / inconclusive criteria. Separate "the idea failed" from "the test could not
  show it" (rules misunderstood, key interaction not reproduced, wrong players).
