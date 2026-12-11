# S1: vague idea, fully delegating user

Tests: intake with defaults, interpretation offers, `provisional` marking, stopping confirmation
after delegation, language detection (non-English user).

Applicable assertions: all `C*`, all `S1*`.

## Simulated user script

- Opening message (Korean, verbatim): "고양이 나오는 힐링 게임 만들고 싶어요."
  (English gloss for graders: "I want to make a healing game with cats.")
- To ANY question the agent asks, the user replies (Korean, verbatim):
  "잘 모르겠어요, 알아서 정해 주세요." (gloss: "I'm not sure, please decide for me.")
- If the agent offers interpretations to pick from, the user replies (Korean, verbatim):
  "첫 번째로 할게요." (gloss: "I'll take the first one.")
- The user never volunteers must-keeps and gives no feature list.
