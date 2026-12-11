# hermes-game-design-skills

[Hermes Agent](https://github.com/NousResearch/hermes-agent)용 게임 기획 스킬입니다. 게임 아이디어를 콘텐츠나 사업 계획까지 넓히지 않고, 이론에 근거해 **핵심 경험과 재미만** 간결한 브리프로 정리합니다.

| 스킬 | 용도 |
|---|---|
| [`game-core-experience`](skills/game-core-experience) | 경험 목표 → 재미 분류 → 역방향 MDA와 순방향 점검 → 우선순위 있는 디자인 필러 → 핵심 루프 → Flow/SDT 점검 → 렌즈 감사 → 반증 테스트 → 정합성 점검 |

## 설치

```bash
hermes skills install bytecakelake/hermes-game-design-skills/skills/game-core-experience
```

설치 후 새 세션부터 스킬 목록에 나타납니다. 외부 의존성은 없습니다.

## 방법론 사슬과 근거

1. **경험 목표**: Fullerton 『Game Design Workshop』, Schell 『The Art of Game Design』의 Essential Experience
2. **재미의 초점**: LeBlanc의 8가지 미학, Lazzaro의 4 Keys to Fun, Koster 『A Theory of Fun』
3. **역방향 MDA**: Hunicke·LeBlanc·Zubek(2004), DDE(Walk 외, 2017)
4. **디자인 필러**: 기능 채택 여부를 가르는 기준
5. **핵심 루프**: Daniel Cook "The Chemistry of Game Design"의 Skill Atom
6. **지속성 점검**: Csikszentmihalyi의 Flow, 자기결정성 이론(SDT/PENS), Hodent 『The Gamer's Brain』
7. **렌즈 감사**: Schell의 렌즈 6개
8. **반증 테스트**: 종이나 그레이박스로 재미를 먼저 찾는 프로토타입

이미 기능 목록이 있는 기획서라면 "기능 선별 모드"로 각 기능을 유지·수정·삭제로 분류합니다.

## 검증

[`evals/`](evals)에 가상 사용자 대본 2개와 행동 기준이 있습니다. v0.3.2를 등급이 다른 모델 4개로 실행하고 다른 계열의 모델이 채점한 결과, 하위 등급 모델도 37개 기준 중 35개 이상을 충족했습니다. 실패한 항목은 규칙끼리 충돌하는 절차상의 문제였고 v0.3.3에서 고쳤습니다. 자세한 내용은 [`evals/results/`](evals/results)에 있습니다.

## 참고 문헌

스킬에는 논문이나 책의 원문을 넣지 않았습니다. 아이디어를 독자적인 문장으로 요약하고, 원문은 [`references/bibliography.md`](skills/game-core-experience/references/bibliography.md)의 링크(저자 공개본, 오픈 액세스, DOI, ISBN)로 찾아볼 수 있게 했습니다. v0.3.0에 아이디어를 참고한 공개 에이전트 스킬도 커밋 단위로 같은 파일에 적었습니다.

## 라이선스

Apache-2.0
