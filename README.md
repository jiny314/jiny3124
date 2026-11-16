# 낙서 그림체 Skill (uhzzul-doodle-style)

그림판(MS Paint)에서 마우스로 대충 그린 것 같은 **우스꽝스러운 낙서 그림**을 그려 주는 AI Skill입니다.
삐뚤빼뚤한 검은 선, 평평한 원색, 흰 바탕, 점 눈 막대 인간이 특징이고 그림에 글자는 넣지 않습니다.

## 설치

1. 이 저장소의 [`SKILL.md`](SKILL.md) 파일을 내려받습니다.
2. Skill 폴더 안에 `uhzzul-doodle-style` 폴더를 만들고 그 안에 넣습니다.
   - Claude Code 예시: `~/.claude/skills/uhzzul-doodle-style/SKILL.md`

```bash
mkdir -p ~/.claude/skills/uhzzul-doodle-style
curl -o ~/.claude/skills/uhzzul-doodle-style/SKILL.md https://raw.githubusercontent.com/jiny314/jiny3124/main/SKILL.md
```

## 사용법

AI에게 그리고 싶은 주제를 말하면 됩니다.

```text
낙서 그림체로 커피잔에 담긴 감자 수프 그려줘
병맛 그림으로 출근길 지하철 그려줘
$uhzzul-doodle-style 3단계로 산책하는 강아지 그려줘. 바탕화면에 저장해줘.
```

### 바보같음 단계 (1~3)

| 단계 | 느낌 |
|---|---|
| 1 (기본) | 단순하지만 모양과 행동이 또렷함 |
| 2 | 덩어리 몇 개로 단순화, 비율이 살짝 어긋남, 멍한 표정 |
| 3 | 최소한의 선, 비율을 크게 과장, 배경은 거의 없음 |

- 단계를 말하지 않으면 **1단계**로 그립니다.
- 그린 뒤 "더 바보같게" / "덜 바보같게"라고 하면 한 단계씩 올리거나 내립니다.

### 이미지를 직접 못 그리는 AI라면

그림 대신 **영어 지시문(프롬프트)** 을 만들어 줍니다. 그 지시문을 다른 그림 AI에 붙여 넣으면 같은 그림체가 나옵니다.

## 참고

- 실존 인물, 유명 캐릭터, 브랜드, 로고는 그리지 않고 비슷한 일반 모습으로 바꿉니다.
- 슬프거나 무거운 주제는 웃기지 않은 **차분한 풍경 그림**으로 그립니다.
- 무섭거나 잔인한 장면은 그리지 않습니다.
