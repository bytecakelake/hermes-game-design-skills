---
name: game-core-experience
description: Pin a game concept's core experience and fun on paper.
version: 0.3.3
author: Lee Jonghyun (bytecakelake), Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [game-design, MDA, design-pillars, core-loop, playcentric]
    related_skills: []
---

# Game Core Experience Skill

Turns a vague game idea into a compact **Core Experience Brief** using a fixed chain of
established design theory: Experience Goal → fun focus → reverse MDA with a forward check →
Design Pillars → core loop as skill atoms → Flow/SDT check → lens audit → falsification test.
It deliberately stops at the theoretical core: no content lists, monetization, art direction,
market analysis or production plans. Theory produces hypotheses, not proof; the brief says so.
Pure reasoning skill; no dependencies. Sources and links: `references/bibliography.md`.

## When to Use

- User has a game idea, genre or one-line concept and wants to know "what is actually fun here".
- A design doc has bloated and needs its core re-derived or features cut against pillars.
- User asks to apply MDA, design pillars, core loop, Lazzaro/LeBlanc fun types, Flow or SDT.
- Don't use for: level/content design, balancing spreadsheets, economy simulation, business
  model, narrative writing.

## Session rules

- **Language.** Detect the user's preferred language actively: their current messages,
  stated preferences, user profile or memory. Conduct the session AND write the brief in that
  language, translating template headings (the template is English only as a neutral source).
  Never translate these tokens, including inside headings: MDA, Flow, SDT, skill atom,
  LeBlanc and Lazzaro category names, `provisional`, `not assessed`, Keep, Rework, Cut, Pending. If signals conflict,
  follow the language of the latest user message.
- **Pacing.** Confirm only material decisions (Experience Goal, fun focus, pillar priority),
  not every step. Delegation has a scope:
  - **Full delegation** ("decide everything for me"): ask nothing further. Decide, mark the
    choice `provisional`, and list unresolved must-keep conflicts and pillar ties under
    "Open decisions" in the Summary. Operational choices (file name, save path) get a stated
    default, never a question.
  - **Partial delegation** ("your call" for some items): those items are decided as above, but
    must-keep conflicts and pillar ties are not confirmations; ask them once, batched in
    step 5.
- **Length.** No length cap: focus comes from the structural constraints (one goal sentence,
  forced exclusions, ranked pillars, one falsification target), not from page count. Record
  the reasoning in the brief (forward-check findings, trade-offs, verdict rationales); chat
  is ephemeral, the brief persists. Cut padding instead: no restating other sections, no
  advice that would fit any game, no rows filled just to fill them. The Summary block sits
  first in the file so conclusions stay visible; it is written last (step 10).
- **Provenance labels.** Mark anything the user did not state as `provisional`. Keep the
  user's own words for the concept and every explicit must-keep; never silently drop one.
- **Claim types.** Keep theory, empirical findings and design judgment distinguishable; MDA,
  Flow and SDT are lenses for reasoning, not laws that guarantee fun or retention.

## Procedure

1. **Intake.** Ask only what could change the experience goal, loop or test: concept,
   target player and play context, session length, must-keeps (inspirations only if offered).
   Max 3 questions in one batch, each with a suggested default answer; skipped answers become
   `provisional` defaults. If the idea is too vague, offer 2-3 one-line interpretations to pick
   from; that offer counts as one of the 3 questions.
   *Done when:* concept, player, context and must-keeps are stated or marked provisional.
2. **Experience Goal (Fullerton; Schell's Essential Experience).** ONE sentence:
   "The player feels [emotion] while [action] in [situation]." Emotion must be specific
   (tension, awe, sly satisfaction), never "fun" or "immersed". State the assumed player
   motivation and play context beside it.
   *Done when:* the sentence names a concrete emotion and a concrete player action.
3. **Fun focus.** Pick 1 primary + max 1 secondary from LeBlanc's 8 aesthetics, then
   independently name the dominant Lazzaro key. These are two cross-checks, not a required
   mapping; if they disagree, explain why instead of forcing a fit. Name explicitly which
   aesthetics are **out of scope**. A must-keep that serves an excluded aesthetic stays: record
   it as a constraint outside the fun focus (not an MDA orphan) and check in step 5 whether it
   conflicts with a pillar.
   *Done when:* a primary is chosen (secondary optional), ≥3 aesthetics excluded with reason.
4. **Reverse MDA, then forward check.** Backward: Aesthetic → Dynamics (2-4 player behaviour
   patterns) → Mechanics (minimal rules), each mechanic citing the dynamic it serves.
   Then play one turn forward: rule → what a player would most likely actually do → what
   they would feel. Name one plausible shortcut, dominant strategy or failure behaviour and
   the rule that enables it; revise the smallest rule if it undercuts the goal.
   *Done when:* no orphan links, and the forward check is recorded with its fix or accepted risk.
5. **Design Pillars.** 3-5 pillars, each an imperative with a testable edge ("every fight is
   decided within 30 seconds"), a "We will NOT" line, and a priority rank. Give each pillar one
   plausible A-versus-B trade-off and state which pillar wins. Ties are resolved against the
   Experience Goal; if still tied, ask the user.
   *Done when:* each pillar could reject a concrete feature and the ranking resolves conflicts.
6. **Core loop as skill atoms (Cook).** Use the concept's natural cadence, not fixed
   durations. For the core repeat give Action → Simulation → Feedback → Model update, and
   close the loop: how the update changes the player's next action, expectation or choice.
   Add an outer loop only if it changes the core decision or experience. Name what the
   player comes to understand or master; if the fun is mainly sensory, social or emotional,
   say what renews it instead (Koster's pattern learning is one source of fun, not the only one).
   If external payouts exist, state what appeal remains without them.
   *Done when:* every atom has a readable feedback signal and the loop visibly feeds back into play.
7. **Sustainability check.** Flow: how challenge tracks skill; where boredom or anxiety
   would appear. SDT: one concrete source each of autonomy, competence, relatedness (or why
   relatedness is out of scope), plus any way the loop undermines a need it claims to serve.
   If players must react fast while making the choice that delivers the experience, name what
   gets missed. *Done when:* ≥1 risk named with a mitigation tied to an existing pillar or mechanic.
8. **Lens audit (Schell).** Run the 6 lenses in `references/frameworks.md` §Lens audit.
   For each failure, name the conflicting rule or assumption and the smallest revision, then
   recheck the affected MDA links, pillars and loop; carry open risks into step 9.
   *Done when:* every lens has a verdict and every failure a revision or an accepted risk.
9. **Falsification test.** Pick the riskiest mechanic → behaviour → feeling link and design
   the smallest paper or grey-box test of it with target players. Specify before play: who
   plays, the minimal task, one observable behaviour, one neutral debrief question, and
   pass / revise / inconclusive criteria with what each result changes. Replay or "it was fun"
   alone does not confirm the target emotion. If the medium cannot reproduce the key
   interaction, or the test never exercised the link, mark the feeling `not assessed`;
   use inconclusive only when the link was exercised but the evidence is mixed.
   *Done when:* the test can fail, and a failed claim is distinguishable from a failed test.
10. **Deliver.** If a feature list was given, run Feature triage first. Fill
    `templates/core-experience-brief.md` (read it with `read_file` from the skill dir), write
    the Summary block last, translate into the session language, and save it to the user's
    chosen path (if none was given, ask once during intake; under full delegation use a
    stated default). Before handing over, run the coherence check: user intent → goal →
    dynamics → pillars → loop → test. Quote each mismatch and mark it fixed or open.
    *Done when:* every section is filled or `N/A + reason` and the coherence check is recorded.

## Feature triage mode

Use it when the user brings a feature list. With only a list or design doc, derive steps 2-5
from it first; with an idea plus a list, run the full procedure, then triage. Verdicts:

- **Keep**: traces to a pillar and a dynamic without violating a higher-ranked pillar.
- **Rework**: the benefit can survive if the conflicting part changes; say what changes.
- **Cut**: no trace to any pillar and dynamic, or the benefit cannot survive the conflict.
- **Pending**: a user must-keep (or a listed feature that *is* that must-keep) that the analysis
  would Rework or Cut. Features that merely touch a must-keep get a normal verdict plus a note. Give the recommendation;
  only the user can change a must-keep. Pillar priority decides recommendations, not permission.

Judge business features (monetization, retention rewards, social add-ons) only by their effect
on the core experience; do not design economies, prices or odds. Fill the triage section of
the template with one-line reasons.

## Pitfalls

- **Mechanics-first drift.** Users describe features; pull back to the emotion first.
  If step 2 is weak, everything downstream is decoration.
- **"Everything is fun".** Picking 4+ aesthetics means no focus. Force exclusions.
- **Paper coherence ≠ fun.** A clean MDA trace says nothing about real behaviour; that is
  why step 4 has a forward check and step 9 exists.
- **Vague pillars** ("fun combat") can't reject anything; rewrite with a measurable edge.
- **Genre-copy loops.** A loop identical to a reference game needs a stated differentiator
  in dynamics, not just theme. Don't fill gaps with genre defaults before the goal is set.
- **Scope creep.** Economy curves, system diagrams, personas, market fit and build plans
  belong to other work; mention them as follow-ups at most.

## Verification

- The brief has: 1 Experience Goal sentence, fun focus with exclusions, an MDA trace with no
  orphans plus a forward check, 3-5 ranked pillars with NOT lines, a closed loop, Flow/SDT
  risks, lens verdicts, one falsifiable test, and a coherence check with no unmarked mismatch.
- Take one borderline feature (hypothetical if no list was given): pillar ranking plus MDA
  traceability yields Keep, Rework, Cut or Pending without new criteria.
