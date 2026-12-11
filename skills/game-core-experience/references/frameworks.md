# Framework reference

Compact reference for each step of the chain. Sources are standard game-design literature.

## Experience Goal / Essential Experience
- Tracy Fullerton, *Game Design Workshop* (playcentric design): set player experience goals
  before features; test every iteration against them.
- Jesse Schell, *The Art of Game Design: A Book of Lenses*: Lens of Essential Experience —
  "What experience do I want the player to have? What is essential to it? How can my game capture it?"

## Fun taxonomies
- **LeBlanc's 8 aesthetics** (from MDA paper): Sensation, Fantasy, Narrative, Challenge,
  Fellowship, Discovery, Expression, Submission.
- **Lazzaro's 4 Keys to Fun** (XEODesign, 2004): Hard Fun (challenge → fiero), Easy Fun
  (curiosity, exploration), Serious Fun (altered state / real value), People Fun (social).
- **Koster, *A Theory of Fun for Game Design***: fun is the brain learning patterns; when
  nothing is left to learn, the game becomes boring.

## MDA (Hunicke, LeBlanc, Zubek, 2004)
- Mechanics → Dynamics → Aesthetics. Designer reads left-to-right, player right-to-left.
- Use it reversed: fix Aesthetic, derive Dynamics, then minimum Mechanics.
- Extension: DDE (Design, Dynamics, Experience; Walk, Görlich, Barrett 2017) adds narrative/
  sensory design and player experience layers.

Trace table format:

| Aesthetic | Dynamic | Mechanic | Note |
|---|---|---|---|

## Design Pillars
- 3-5 short principles used as a decision filter. Good pillar = imperative + measurable edge
  + a "we will not" counterpart.

## Core loop / Skill atoms (Daniel Cook, "The Chemistry of Game Design", 2007)
- Skill atom: Action → Simulation → Feedback → Modeling (player updates mental model).
- Atoms chain into skill chains; a loop with no new modeling becomes grind.
- Nest loops: moment (≈30 s) → encounter/round (≈5 min) → session → meta.

## Sustainability
- **Flow** (Csikszentmihalyi): challenge ≈ skill; clear goals; immediate feedback.
  Too hard → anxiety, too easy → boredom.
- **SDT / PENS** (Ryan, Rigby, Przybylski 2006): autonomy, competence, relatedness predict
  enjoyment and retention.
- Celia Hodent, *The Gamer's Brain*: perception, attention, memory limits — check the
  feedback is actually perceivable.

## Lens audit (subset of Schell's lenses)
1. Essential Experience — does every system serve the Experience Goal?
2. Surprise — what will surprise the player, repeatedly?
3. Fun — which parts are fun, which aren't, and why?
4. Problem Solving — what problems does the player solve, and are they interesting?
5. Meaningful Choices — are choices real (no dominant strategy)?
6. Feedback — does the player always know what happened and why?

## Prototype ("find the fun")
- Paper or grey-box only the core loop. Define in advance the observable signal
  (e.g. players voluntarily replay, verbal reactions, choice variety) that would confirm or
  falsify the Experience Goal.
