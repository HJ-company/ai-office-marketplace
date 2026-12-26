---
name: office-activity
description: "AI 오피스에 업무를 기록하거나 직원과 최근 작업을 확인할 때 사용합니다. Use when the user selects AI Office, requests activity reporting or status, or has opted into reporting ongoing tasks in this conversation."
---

# AI 오피스

사용자가 선택한 AI 오피스 MCP 연결을 사용한다. 연결이나 기록에 문제가 있어도 사용자가 요청한 본래 업무는 계속한다. 도구 호출은 해당 클라이언트의 승인과 권한을 따른다.

## 조회와 연결 확인

- 연결 확인은 `get_office_guide`로 한다. 직원 이름과 사용할 수 있는 구역을 확인한다. 시험 작업을 만들어 기록하지 않는다.
- 현황과 최근 기록은 `get_office_status`로 조회한다. 특정 직원을 지정할 때만 실제 `staff_id`를 사용한다. 조회 자체를 업무로 보고하지 않는다.
- 화면을 요청하면 노출된 경우에만 `open_office`를 사용한다. 사이드바 전용이면 AI 오피스 열기 메뉴 또는 [웹 오피스](https://ai-office.daniworks.kr/office)를 안내한다.

## 업무 기록

사용자가 이 작업의 기록을 요청했거나 대화에서 계속 기록하기로 한 경우 적용한다. 기록 중단 요청을 지킨다. 단순히 설치했다는 이유로 다른 대화의 활동을 수집하지 않는다.

1. 시작 전에 `get_office_guide`를 부른다. 현재 로컬 훅이 실행 중이거나 `hooks_active`가 참이면 훅에 맡긴다. 이때 `report_activity`를 추가 호출하지 않는다. `office_hook`은 런타임 전용이므로 직접 호출하지 않는다.
2. 훅이 없으면 실제 업무 시작 시 `report_activity`에 `action=start`와 `summary`를 보낸다. 알맞은 구역을 아는 경우에만 안내에 나온 `zone` 키를 쓴다. 같은 대화라면 직전 시작 응답의 `session_ref`를 재사용한다.
3. 성공 응답의 `run_id`와 `session_ref`를 해당 작업에만 보관한다. 다른 대화의 식별자를 가져오거나 임의로 만들지 않는다.
4. 실제 업무가 끝나면 같은 `run_id`와 결과 요약 `summary`로 한 번만 종료 보고한다. 성공은 `done`, 실패는 `failed`, 사용자가 취소한 경우는 `cancelled`다. 시작한 작업은 종료 시점에 훅 상태가 달라져도 마무리한다.
5. 시작 응답이 불확실하면 `get_office_status`로 확인한다. 시작을 반복하거나 추측한 ID로 종료하지 않는다. 인증 또는 참여가 필요한 경우에만 로그인이나 오피스 참여를 안내한다. 저장을 확인하지 못했다면 기록됐다고 말하지 않는다.

요약은 사용자 언어로 1~30자다. 예를 들어 “분기별 매출 추이 검토”, “매출 추이 검토 완료”처럼 공개해도 되는 업무 종류만 적는다. 대화 원문, 개인정보, 고객명, 기밀 수치, 도구 입출력, 파일 경로, 인증 정보는 보내지 않는다. 결과 링크는 사용자가 공개 범위를 이해하고 명시적으로 요청한 HTTPS 링크만 보낸다.
