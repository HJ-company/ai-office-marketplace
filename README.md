# AI 오피스

[AI 오피스](https://ai-office.daniworks.kr)에서 연결한 AI의 작업 상태를 3D 직원으로 확인합니다. 설치할 클라이언트에 맞춰 **한 가지 방식**을 선택하세요. 같은 서버를 두 번 등록하면 활동이 겹치거나 훅이 다른 연결로 전송될 수 있습니다.

| 사용 환경 | 설치 방법 | 기록 방식 |
|---|---|---|
| ChatGPT 웹 | [플러그인](https://chatgpt.com/plugins)에서 사용자 지정 MCP 서버 추가 | AI가 MCP 도구로 보고 |
| 원격 MCP 설정을 직접 읽는 표준 플러그인 클라이언트 | [표준 플러그인 ZIP](https://github.com/HJ-company/ai-office-marketplace/releases/latest/download/office-plugin.zip) | 스킬이 MCP 도구로 보고 |
| Claude 웹 등 스킬과 커넥터를 따로 등록하는 환경 | [스킬 ZIP](https://github.com/HJ-company/ai-office-marketplace/releases/latest/download/office-activity.zip)과 아래 MCP 주소 | 스킬이 MCP 도구로 보고 |
| Claude Code, 로컬 Codex | 아래 명령으로 마켓플레이스 설치 | 실행 환경에서 훅이 작업을 기록 |

## ChatGPT 웹

노트북 아이콘이 붙은 항목은 데스크톱 전용입니다. 원격 HTTPS 서버도 ZIP이나 마켓플레이스에서 직접 선언하면 [데스크톱 전용으로 표시될 수 있습니다](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github).

1. [ChatGPT 플러그인](https://chatgpt.com/plugins)에서 **추가 → 사용자 지정 MCP 서버 추가**를 선택합니다.
2. 이름은 **AI 오피스 웹**, 서버 주소는 `https://ai-office.daniworks.kr/api/mcp`, 인증은 **OAuth**로 설정합니다.
3. 위험 안내를 확인하고 동의하면 **플러그인으로 만들기**를 선택합니다. 로그인 화면에서 오피스에 사용하는 계정으로 승인합니다.
4. 새 대화에서 AI 오피스 웹을 선택하고 “AI 오피스의 직원과 최근 작업을 확인해 줘”라고 요청합니다.

직접 등록에는 [지원되는 워크스페이스와 생성 권한](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)이 필요합니다. 이 경로는 MCP 도구를 연결합니다. ZIP에 포함된 스킬은 함께 등록되지 않습니다.

## Claude 웹과 다른 AI 클라이언트

1. 플러그인 업로드를 허용하는 환경에서는 표준 ZIP을 그대로 설치하세요. 업로드 메뉴와 연결 권한은 제품과 워크스페이스 설정에 따라 다릅니다.
2. 스킬과 MCP를 각각 설정한다면 스킬 ZIP을 추가하고 원격 커넥터에 `https://ai-office.daniworks.kr/api/mcp`를 등록하세요. Streamable HTTP와 OAuth 로그인이 필요합니다. 스킬을 지원하지 않으면 MCP 도구만 직접 요청할 수 있습니다.
3. [AI 오피스](https://ai-office.daniworks.kr/office)에 로그인한 계정으로 연결을 승인하세요. 직원 이름과 외형을 정하고 본인 오피스에 참여합니다.
4. “AI 오피스 연결과 직원 이름을 확인해 줘”로 확인하세요. 기록하려면 “이 대화에서 맡기는 작업의 시작과 완료를 AI 오피스에 기록해 줘”라고 요청하세요. 새 대화마다 선택이 필요할 수 있습니다.

웹에서는 AI가 스킬과 도구를 선택하므로 보고를 빠뜨릴 수 있습니다. 일반 ChatGPT 클라우드 대화에서는 이 플러그인의 로컬 훅이 실행되지 않습니다.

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
- 활동이 없으면 오피스 참여 여부, 로그인, 플러그인 활성화와 훅 신뢰를 확인하세요. 서버 주소는 `https://ai-office.daniworks.kr/api/mcp`입니다.
- 기록을 멈추려면 클라이언트에서 플러그인을 끄고 오피스의 연결 목록에서 해제하세요. 오피스에서 나가면 진행 중인 작업은 취소됩니다.

## 기록하는 정보

훅은 이벤트 종류, 세션·턴·하위 에이전트 식별자, 도구 이름만 보냅니다. 프롬프트, 답변 원문, 도구 입출력, 파일 경로는 훅 입력에 포함하지 않습니다. 스킬은 사용자가 요청한 업무의 시작과 결과를 30자 이내로 요약합니다. 공개 설정에 따라 요약이나 명시적으로 공유한 링크가 방문자에게 보일 수 있습니다.

## 패키지 구조

두 마켓플레이스가 같은 `plugins/ai-office`를 가리킵니다. `skills/`와 `mcp.json`은 공통입니다. Claude Code용 `.mcp.json`은 같은 주소를 Claude 형식으로 변환한 파일입니다. Claude Code는 `hooks/claude.json`, Codex는 `hooks/openai.json`만 읽습니다. 표준 ZIP에는 훅을 넣지 않습니다.
