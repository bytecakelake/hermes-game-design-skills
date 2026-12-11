---
name: game-core-experience
description: Pin a game concept's core experience and fun on paper.
version: 0.2.0
author: Lee Jonghyun (bytecakelake), Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [game-design, MDA, design-pillars, core-loop, playcentric]
    related_skills: []
---

# Game Core Experience Skill

Turns a vague game idea into a one-page **Core Experience Brief** using a fixed chain of
established design theory: Experience Goal → fun taxonomy → reverse MDA → Design Pillars →
core loop as skill atoms → Flow/SDT sustainability check. It deliberately stops at the
theoretical core: no content lists, monetization, art direction or production plans.
Pure reasoning skill; no dependencies.

## When to Use

- User has a game idea, genre or one-line concept and wants to know "what is actually fun here".
- A design doc has bloated and needs its core re-derived or features cut against pillars.
- User asks to apply MDA, design pillars, core loop, Lazzaro/LeBlanc fun types, Flow or SDT.
- Don't use for: level/content design, balancing spreadsheets, business model, narrative writing
  (use `novel-studio` for story prose if installed).

## Procedure

Work interactively. Each step ends with an explicit artifact; show it, get a quick
confirm or correction, then continue. If the user wants speed, draft all steps at once
and mark assumptions as `(assumption)`.

**Language rule.** Detect the user's preferred language actively: their current messages,
stated preferences, user profile or memory. Conduct the session AND write the final brief in
that language, translating the template headings and labels (the template is written in
English only as a neutral source). Keep framework proper names (MDA, Flow, SDT, skill atom)
in their original form. If signals conflict, follow the language of the latest user message.

1. **Intake.** Collect: one-line concept, target player, platform/session length, any
   must-keep inspiration. Ask at most 3 questions in one batch; assume the rest.
   *Done when:* concept + target player + session length are stated.
2. **Experience Goal (Fullerton / Schell "Essential Experience").** Write ONE sentence:
   "The player feels [emotion] while [action] in [situation]." Emotion must be specific
   (tension, awe, sly satisfaction), never "fun" or "immersed".
   *Done when:* the sentence names a concrete emotion and a concrete player action.
3. **Fun focus.** Pick 1 primary + max 1 secondary from LeBlanc's 8 aesthetics, and map to
   one of Lazzaro's 4 Keys. Name explicitly which aesthetics are **out of scope**.
   *Done when:* primary/secondary chosen, ≥3 aesthetics explicitly excluded with reason.
4. **Reverse MDA.** Work backward: Aesthetic (target emotion) → Dynamics (player behaviour
   patterns that would produce it, 2-4) → Mechanics (minimal rules that would produce those
   dynamics). Each mechanic must cite which dynamic it serves.
   *Done when:* every mechanic traces to a dynamic and every dynamic to the aesthetic; orphans deleted.
5. **Design Pillars.** 3-5 pillars, each a short imperative with a testable edge
   ("every fight is decided within 30 seconds"), plus one "We will NOT" line each.
   *Done when:* each pillar could reject a concrete feature proposal.
6. **Core loop as skill atoms (Daniel Cook).** Describe the 30-second loop as
   Action → Simulation → Feedback → Player model update, then the 5-minute and session loops
   that wrap it. State what the player *learns/masters* (Koster: fun = pattern learning).
   *Done when:* the loop names a learnable pattern and a feedback signal per atom.
7. **Sustainability check.** Flow: how challenge scales with skill, where boredom/anxiety
   would hit. SDT: one concrete source each of autonomy, competence, relatedness (or a stated
   reason relatedness is out of scope). Flag risks.
   *Done when:* ≥1 risk named with a mitigation tied to an existing pillar or mechanic.
8. **Lens audit (Schell).** Run the 6 lenses in `references/frameworks.md` §Lens audit;
   cut or revise anything failing.
9. **Paper-prototype test.** Propose the smallest paper/grey-box test that would falsify the
   Experience Goal, with the observable signal to watch.
10. **Deliver.** Fill `templates/core-experience-brief.md` (read it with `read_file` from the
    skill dir). Translate it into the session language, then save it to the user's chosen path
    (ask if none is given). *Done when:* every template section is filled or marked `N/A + reason`.

## Feature triage mode

When the user brings a feature list instead of an idea: run steps 2-5 from the doc, then
classify each feature Keep / Rework / Cut by whether it traces to a pillar and a dynamic.
Output a table with one-line reasons.

## Pitfalls

- **Mechanics-first drift.** Users describe features; always pull back to the emotion first.
  If step 2 is weak, everything downstream is decoration.
- **"Everything is fun".** Picking 4+ aesthetics means no focus. Force exclusions.
- **Vague pillars** ("fun combat") can't reject anything; rewrite with a measurable edge.
- **Genre-copy loops.** A loop identical to a reference game needs a stated differentiator
  in dynamics, not just theme.
- Theory gives hypotheses, not proof; step 9 is mandatory output, not optional advice.

## Verification

- Brief has: 1 Experience Goal sentence, fun focus with exclusions, MDA trace table with no
  orphans, 3-5 pillars with NOT lines, a loop with learnable pattern, Flow/SDT risks,
  lens audit results, and one falsifiable prototype test.
- Pick a random proposed feature: the pillars alone decide Keep/Cut without debate.
