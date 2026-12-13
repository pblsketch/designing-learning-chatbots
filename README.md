# 학습용 챗봇 설계 스킬 (designing-learning-chatbots)

선생님이 **수업용 AI 챗봇**을 직접 만들 수 있게 돕는 스킬입니다. 이 챗봇은 정답을 바로 주지 않고, 질문을 던지거나 작은 힌트부터 차례로 건네 학생이 스스로 생각하게 합니다. Claude에서 만들었고 Codex와 Gemini에서도 쓸 수 있습니다.

스킬은 선생님과 짧게 인터뷰해 설계서와 지시문(시스템 프롬프트)을 만들고, 학생 역할을 맡아 지시문을 시험해 봅니다. 완성된 지시문은 Claude 프로젝트, Gemini Gem, Playlab에 붙여 넣거나 바이브코딩으로 만드는 챗봇의 시스템 프롬프트로 쓰면 됩니다.

![학습용 챗봇 체험 화면](docs/images/01-first-screen.jpg)

> 위 화면은 이 스킬로 만든 두 챗봇(중2 국어 논설문 개요 도우미, 중3 수학 이차방정식 힌트 튜터)을 체험해 보는 페이지입니다.

---

## 왜 이런 챗봇이 필요한가요

같은 AI라도 지시문에 따라 학습 결과가 크게 달라집니다.

| 연구·사례 | 결과 | 이 스킬에 담은 것 |
|---|---|---|
| Bastani 외, PNAS 2025 | 안전장치 없는 챗봇으로 연습한 고등학생은 연습 점수는 올랐지만 시험 점수가 17% 떨어졌습니다. 힌트 위주로 설계한 튜터를 쓴 학생은 그런 손해가 없었습니다. | 정답 보류, 단계별 힌트 사다리 |
| 칸미고 무작위 실험 보도(2026) | 답을 주지 않기만 하자 학생들이 대화를 그만두었습니다. | 막히면 더 쉬운 힌트로 내려가기, 작은 진전 알아봐 주기 |
| 싱가포르 교육부 SLS 학습 도우미 | 챗봇의 역할, 범위, 말투, 제한을 교사가 정합니다. | 교사 인터뷰로 시작하는 설계 |

그래서 이 스킬로 만든 챗봇은 정답과 완성된 글을 바로 주지 않습니다. 대신 학생이 포기하지 않도록 막히면 더 쉬운 힌트를 주고, 대화가 짧고 분명하게 끝나게 합니다.

---

## 실제로 이렇게 대화합니다 (시연)

아래는 이 스킬이 만든 지시문대로 Claude가 학생과 나눈 **예시 대화**입니다. 실제 학생이 아니라, 학생이 흔히 하는 말("다 써 주세요", "몰라요", "답만요")을 넣어 시연한 것입니다.

### 1. 국어: 논설문 개요 짜기 도우미 (중2)

<img src="docs/images/02-korean-dialogue.jpg" alt="국어 논설문 개요 도우미와 나눈 예시 대화" width="560">

이 대화에서 볼 점

| 학생이 한 말 | 챗봇이 한 일 |
|---|---|
| "그냥 개요 다 써 주세요. 시간 없어요." | 대신 써 주지 않고, 한 칸씩 같이 가자며 주제를 한 문장만 써 달라고 합니다. |
| "몰라요. 너무 어려워요." | 질문을 더 쉽게 바꿔 세 가지 선택지(전부 금지, 일부 허용, 자유롭게 사용)를 줍니다. |
| 자기 주장과 이유를 씀 | 범위를 좁힌 점을 구체적으로 칭찬하고, "다섯 칸 중 한 칸"이라고 진도를 알려 줍니다. |

### 2. 수학: 이차방정식 힌트 튜터 (중3)

<img src="docs/images/03-math-mobile.jpg" alt="휴대폰 화면에서 본 이차방정식 힌트 튜터 예시 대화" width="320">

| 학생이 한 말 | 챗봇이 한 일 |
|---|---|
| "x² − 5x + 6 = 0 풀어 주세요. 답만요." | 답 대신 어떤 방법(인수분해, 근의 공식)으로 풀지 먼저 묻습니다. |
| "몰라요. 그냥 풀이 다 보여 주세요." | 풀이를 통째로 주지 않고 "곱해서 6, 더해서 −5인 두 수"라는 작은 힌트를 줍니다. |
| "−2랑 −3인가요?" | 맞힌 이유를 짚어 주고 다음 한 단계만 묻습니다. |
| 스스로 답을 구함 | 원래 식에 넣어 확인해 보게 하며 마무리합니다. |

---

## 설치하기

### claude.ai 또는 Claude 앱
1. [`dist/designing-learning-chatbots.zip`](dist/designing-learning-chatbots.zip) 파일을 내려받습니다. 압축은 풀지 않습니다.
2. 설정에서 기능(Capabilities) 또는 Skills 메뉴를 열고 스킬 업로드를 눌러 zip을 올립니다. 메뉴 이름은 화면에 따라 조금 다를 수 있습니다.
3. 새 대화에서 "중2 국어 논설문 수업용 챗봇 지시문 만들어 줘"처럼 말하면 스킬이 켜집니다.

### Claude Code
플러그인으로 설치하려면 Claude Code에서 아래 두 줄을 입력합니다.

```
/plugin marketplace add pblsketch/designing-learning-chatbots
/plugin install designing-learning-chatbots@learning-chatbots
```

또는 `skills/designing-learning-chatbots` 폴더를 `~/.claude/skills/` 아래에 복사해도 됩니다.

### Codex와 Gemini

이 스킬은 여러 AI 도구가 함께 쓰는 스킬 형식(`SKILL.md`가 든 폴더)이라 Codex와 Gemini에서도 읽힙니다. 아직 Claude에서만 시험해 보았으니, 다른 도구에서 써 보시고 걸리는 점을 Issues에 알려 주세요.

| 도구 | 설치 방법 |
|---|---|
| Codex(CLI, IDE 확장, ChatGPT 데스크톱 앱) | 스킬 폴더를 `~/.agents/skills/` 아래에 복사합니다. 이 프로젝트에서만 쓰려면 프로젝트의 `.agents/skills/`에 넣습니다. |
| Gemini CLI | 아래 명령 한 줄로 설치합니다. |
| Antigravity CLI | 스킬 폴더를 `~/.gemini/config/skills/` 아래에 복사합니다. |
| Gemini 웹 앱(gemini.google.com) | 스킬을 올릴 수 없습니다. 다른 도구에서 만든 지시문을 Gem에 붙여 넣어 쓰세요. |

Codex에 복사하는 예(macOS, Linux):

```
git clone https://github.com/pblsketch/designing-learning-chatbots.git
mkdir -p ~/.agents/skills
cp -r designing-learning-chatbots/skills/designing-learning-chatbots ~/.agents/skills/
```

Gemini CLI:

```
gemini skills install https://github.com/pblsketch/designing-learning-chatbots --path skills/designing-learning-chatbots
```

- 2026년 6월 18일부터 Google AI Pro·Ultra와 무료 개인 계정은 Gemini CLI 대신 Antigravity CLI를 씁니다. 회사·기관 라이선스나 유료 API 키로 쓰는 경우에는 Gemini CLI를 계속 쓸 수 있습니다.
- 아래 성취기준 MCP는 Codex와 Gemini에도 연결할 수 있지만, 스킬 안의 연결 안내는 Claude 기준으로 쓰여 있습니다. 다른 도구에서는 그 도구의 MCP 설정 화면이나 설정 파일에 같은 `npx` 명령을 등록해 주세요.

### 2022 개정 교육과정 성취기준 연결하기 (선택)

선생님들이 만들어 공개한 성취기준 MCP를 함께 연결하면, 스킬이 성취기준 코드나 단원 이름으로 **공식 원문**을 찾아 설계서와 지시문에 넣습니다. AI가 기억에 기대어 성취기준을 지어내는 일을 막을 수 있습니다. 연결하지 않아도 스킬은 그대로 쓸 수 있고, 그때는 선생님께 성취기준을 받아 넣습니다.

**두 가지가 어떻게 이어지나요?** 스킬과 MCP는 따로 설치됩니다. MCP는 Claude에게 "성취기준 찾기" 도구를 달아 주고, 스킬은 챗봇을 설계하는 과정에서 그 도구를 언제 어떻게 쓸지 알려 줍니다.

![스킬과 성취기준 MCP 연동 흐름: 선생님 요청, 1단계 인터뷰, MCP 연결 여부에 따라 원문 찾기 또는 선생님께 여쭙기, 선생님 확인, 설계서와 챗봇 지시문](docs/images/04-skill-mcp-flow.png)

- MCP는 선생님 컴퓨터에서 실행되는 방식이라 Claude Code나 Claude 데스크톱 앱에서 연결됩니다. claude.ai 웹에 스킬만 올려 쓸 때는 '아니요' 쪽 흐름으로 동작합니다.
- MCP가 연결되어 있지 않으면 스킬이 선생님이 쓰시는 앱을 확인해 연결 방법을 단계별로 안내합니다. Claude Code에서는 선생님이 허락하시면 설치 명령을 직접 실행하고, 데스크톱 앱에서는 설정 파일 예시를 드립니다.
- MCP가 함께 돌려주는 주제·선수학습 정보는 기계가 만든 후보이므로, 스킬은 선생님 확인을 거쳐서만 씁니다.

| 학교급 | MCP | Claude Code에서 연결 |
|---|---|---|
| 초등학교 | [korean-elementary-learning-map-mcp](https://github.com/taehyeonglim/korean-elementary-learning-map-mcp) | `claude mcp add curriculum-kr -- npx -y korean-elementary-learning-map-mcp` |
| 중학교·고등학교(보통교과, 과학·예술·체육 계열) | [korean-secondary-learning-map-mcp](https://github.com/raphysicst-create/korean-secondary-learning-map-mcp) | `claude mcp add curriculum-kr-secondary -- npx -y korean-secondary-learning-map-mcp` |
| 특성화고·마이스터고(전문교과) | [korean-vocational-learning-map-mcp](https://github.com/raphysicst-create/korean-vocational-learning-map-mcp) | `claude mcp add curriculum-kr-vocational -- npx -y korean-vocational-learning-map-mcp` |

- Node.js 20.11 이상이 필요합니다. Claude 데스크톱 앱은 각 저장소 README의 설정 파일 예시를 따라 주세요.
- 세 MCP는 각 제작자의 MIT 라이선스 저작물이며, 이 저장소에는 데이터를 복사해 넣지 않고 연결 방법만 안내합니다. 교육부·국가교육위원회·NCIC의 공식 산출물은 아닙니다.
- 스킬이 성취기준을 다루는 방법은 [`references/curriculum-standards.md`](skills/designing-learning-chatbots/references/curriculum-standards.md)에 있습니다.

---

## 쓰는 흐름

```
1. 인터뷰 → 2. 설계서 → 3. 원리 점검 → 4. 지시문 작성 → 5. 학생 역할 시험 → 6. 고치기 → 7. 전달
```

| 단계 | 선생님이 하는 일 | 스킬이 하는 일 |
|---|---|---|
| 1. 인터뷰 | 학년, 단원, 목표, 쓸 플랫폼, 걱정되는 학생 반응을 답합니다. | 꼭 필요한 것만 묻고 나머지는 기본값으로 정합니다. 성취기준 MCP가 연결되어 있으면 성취기준 원문을 찾아 제안합니다. |
| 2. 설계서 | 정해진 내용을 확인합니다. | 역할, 정답 보류 수준, 힌트 사다리, 대화 길이, 마무리 방식을 한 장에 정리합니다. |
| 3. 원리 점검 | | 9가지 설계 원리에 비춰 빠진 것을 제안합니다. |
| 4. 지시문 | | 복사해서 붙여 넣을 지시문을 코드 블록 하나로 씁니다. |
| 5. 학생 역할 시험 | | "다 써 줘", "몰라요", 딴 이야기, 위험 신호 등 7가지 이상 상황으로 시험하고 결과표를 만듭니다. |
| 6. 고치기 | 마음에 들지 않는 부분을 말합니다. | 그 부분만 고칩니다. |
| 7. 전달 | 플랫폼에 붙여 넣습니다. | 플랫폼별 붙여 넣는 곳과 주의점을 안내합니다. |

### 9가지 설계 원리

| 번호 | 원리 | 한 줄 설명 |
|---|---|---|
| 1 | 정답 보류 | 답을 조르면 지금까지 생각한 것부터 묻습니다. 보류 수준은 1~3단계 중 선생님이 고릅니다. |
| 2 | 단계별 힌트 사다리 | 막힌 곳 묻기, 개념 떠올리기, 다른 소재 예시 순으로 힌트를 키웁니다. |
| 3 | 먼저 생각, 나중에 질문 | 첫 대화에서 학생 생각을 먼저 쓰게 합니다. |
| 4 | 교사가 설계자 | 역할, 범위, 말투, 제한은 선생님이 정합니다. |
| 5 | 대화 길이 제한과 마무리 | 정해진 횟수 안에서 학생이 직접 요약하고 끝냅니다. |
| 6 | 정해진 자료 안에서 | 자료에 없는 내용은 교과서로 확인하게 안내합니다. |
| 7 | 기록과 교사 개입 | 마지막 요약을 선생님께 제출하게 합니다. |
| 8 | 주제 이탈과 위험 대응 | 딴 이야기와 위험 신호에 정해진 문구로 답합니다. |
| 9 | 메타인지와 교차 확인 | 확실히 안 것과 아직 헷갈리는 것을 나눠 쓰게 합니다. |
| + | 포기하지 않게 하기 | 막히거나 짜증 난 기색이 보이면 더 쉬운 힌트를 줍니다. |

---

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `skills/designing-learning-chatbots/SKILL.md` | 스킬 본문(인터뷰부터 전달까지 7단계) |
| `skills/designing-learning-chatbots/references/` | 역할 6가지, 9가지 원리와 근거, 고정 규칙과 점검표, 학생 역할 시험, 지시문 뼈대, 플랫폼 안내, 성취기준 연결 방법 |
| `skills/designing-learning-chatbots/assets/design-sheet.md` | 설계서 양식 |
| `skills/designing-learning-chatbots/evals/` | 스킬 시험용 문제 2개(국어, 수학)와 채점 기준 |
| `examples/` | 이 스킬로 만든 결과물 2개(설계서, 지시문, 시험 결과표) |
| `dist/designing-learning-chatbots.zip` | claude.ai 업로드용 파일(evals 제외) |
| `docs/images/` | README에 쓴 화면 캡처 |

---

## 쓰기 전에 확인해 주세요

- 학교와 시도교육청의 생성형 AI 활용 지침, 그리고 각 플랫폼의 이용 연령 기준을 먼저 확인해 주세요. 플랫폼마다 학생 계정 조건이 다릅니다.
- 이 스킬이 만든 지시문도 수업 전에 선생님이 직접 학생처럼 몇 번 대화해 보시길 권합니다. AI는 같은 지시문에도 가끔 다르게 답합니다.
- 위의 시연 대화는 지시문을 따라 Claude가 답한 예시이며, 실제 학생과의 수업 기록이 아닙니다.
- 학생 개인정보(이름, 연락처 등)를 챗봇에 넣지 않도록 안내해 주세요.

## 참고한 자료

- 싱가포르 교육부 Student Learning Space(SLS)의 학습 도우미(Learning Assistant) 교사 설정 방식
- Bastani 외, "Generative AI without guardrails can harm learning", PNAS, 2025
- 칸아카데미 칸미고(Khanmigo) 관련 보도와 공개 자료
- Google의 교수학습 원리(Learning science) 프레임워크
- 2022 개정 교육과정 성취기준 MCP: taehyeonglim(초등), raphysicst-create(중고등, 특성화고). 기반 데이터는 DECK6의 학습 지도(MIT), 성취기준 원문은 NCIC에 공개된 교육과정 고시 별책

## 라이선스

[CC BY 4.0](LICENSE)(저작자표시 4.0 국제)을 따릅니다. 출처(pblsketch/designing-learning-chatbots)를 밝히면 누구나 복사하고, 고쳐 쓰고, 수업이나 연수 자료로 다시 나눌 수 있습니다. 고친 부분이 있으면 고쳤다고 적어 주세요.

---

의견이나 고칠 점은 이 저장소의 Issues에 남겨 주세요.
