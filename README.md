# AI 오피스

[AI 오피스](https://ai-office.daniworks.kr) 플러그인 하나에 업무 기록 스킬과 원격 MCP 서버가 들어 있습니다. 설치 후 오피스 계정으로 OAuth 로그인을 승인하세요. 서버 주소나 API 키를 입력할 필요가 없습니다.

| 사용 환경 | 설치 및 인증 | 기록 방식 |
|---|---|---|
| Claude Code | 아래 명령으로 설치 후 `/mcp`에서 로그인 | 로컬 훅 |
| 로컬 Codex | 아래 설치 및 로그인 명령 실행 후 훅 신뢰 | 로컬 훅 |
| 표준 원격 MCP 번들을 지원하는 클라이언트 | [플러그인 ZIP](https://github.com/HJ-company/ai-office-marketplace/releases/latest/download/office-plugin.zip) 설치 후 연결 승인 | 스킬이 MCP 도구로 보고 |

## ChatGPT 웹

웹용 플러그인은 배포 준비 중입니다. 현재 GitHub에서 가져온 항목은 [데스크톱 전용](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)입니다. 웹에서 설치하려면 게시자가 스킬과 OAuth MCP를 포함한 ZIP을 [OpenAI 플러그인 배포 절차](https://developers.openai.com/plugins/deploy/submission)에 따라 게시해야 합니다.

웹용 플러그인이 배포되면 플러그인에서 **연결**을 선택하고 오피스 계정으로 승인하세요. 설치 후 **설정(Setup)** 을 실행하면 작업을 기록하지 않고 연결 상태와 직원 이름을 확인합니다. 웹 대화에서는 로컬 훅이 실행되지 않아 AI가 보고를 빠뜨릴 수 있습니다.

## Claude Code

2.1.335 이상이 필요합니다.

```sh
claude plugin marketplace add HJ-company/ai-office-marketplace
claude plugin install ai-office@ai-office
```

새 세션에서 `/mcp`를 열어 AI 오피스에 로그인합니다. 인증 전에는 훅 호출이 실패할 수 있습니다.

## Codex

```sh
codex plugin marketplace add HJ-company/ai-office-marketplace
codex plugin add ai-office@ai-office
codex mcp login ai-office
```

로컬 세션의 `/hooks`에서 훅 내용을 확인하고 신뢰하세요. 훅이 변경되면 다시 확인해야 합니다. 로컬 데스크톱에서는 설정의 MCP 서버와 훅 메뉴를 사용하세요.

## 확인과 해제

- 로컬에서 짧은 작업을 시작하고 [오피스](https://ai-office.daniworks.kr/office)의 활동 목록에서 시작과 완료를 확인합니다. 연결 승인과 첫 기록은 별도로 확인하세요.
- 활동이 없으면 오피스 참여 여부, 로그인, 플러그인 활성화와 훅 신뢰를 확인하세요. “AI 오피스 연결과 직원 이름을 확인해 줘”라고 요청하면 기록을 만들지 않고 확인할 수 있습니다.
- 기록을 멈추려면 클라이언트에서 플러그인을 끄고 오피스의 연결 목록에서 해제하세요. 오피스에서 나가면 진행 중인 작업은 취소됩니다.

## 기록하는 정보

훅은 이벤트 종류, 세션·턴·하위 에이전트 식별자, 도구 이름만 보냅니다. 프롬프트, 답변 원문, 도구 입출력, 파일 경로는 훅 입력에 포함하지 않습니다. 스킬은 사용자가 요청한 업무의 시작과 결과를 30자 이내로 요약합니다. 공개 설정에 따라 요약이나 명시적으로 공유한 링크가 방문자에게 보일 수 있습니다.

## 패키지 구조

두 마켓플레이스가 같은 `plugins/ai-office`를 가리킵니다. `skills/`와 `mcp.json`은 공통입니다. Claude Code용 `.mcp.json`은 같은 주소를 Claude 형식으로 변환한 파일입니다. Claude Code는 `hooks/claude.json`, Codex는 `hooks/openai.json`만 읽습니다. 표준 ZIP에는 훅을 넣지 않습니다.
