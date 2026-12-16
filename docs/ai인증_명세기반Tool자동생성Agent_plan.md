# AI인증 과제 계획서: 명세 기반 Tool 자동 생성 Agent

# 1 과제 정의

## 1.1 대상
- 사용자
  ㆍ공동 과제를 수행하는 사업장 부서원 (Workfluence 채팅·위키로 소통)
  ㆍAI agent 운영 담당자 (tool 변경 검토·승인)
- 적용 환경
  ㆍWorkfluence: 사업장 자체 개발 소통 도구 (스페이스·페이지·댓글·라벨·알림·채팅)
  ㆍ공개 REST API: OpenAPI 3.1 명세 + 변경 확인용 sha256 제공 (동작 75개, 2026-10-13 기준)
  ㆍ명세 버전 표기 고정(1.0.0), changelog·변경 알림(webhook) 없음
  ㆍ호출 한도: token당 읽기 120회/분, 쓰기 30회/분
  ㆍ채팅: REST + WebSocket, 초대는 WebSocket 이벤트로 수신
  ㆍ운영 스택과 별도의 시험 스택 보유
- 분석 대상 데이터
  ㆍWorkfluence API 명세 (버전별)
  ㆍ부서원 요청 text (REST 요청, 채팅 메시지)
  ㆍWorkfluence 자료 (스페이스·페이지·댓글·알림 등)
- AI 자원
  ㆍLLM: gpt-oss-120b, GLM-5.2 (사내 OpenAI 호환 엔드포인트)
  ㆍText Embedding: bge-m3 (1024 Dimension)
  ㆍRAG: AI Pro Plus (AI Pro 솔루션을 부서에서 자체 확장 개발한 도구, Qdrant 기반 RAG 관리, REST API)

## 1.2 선정 배경
- Workfluence에 부서원처럼 일하는 AI agent를 붙이고, Workfluence 기능 변화를 agent가 스스로 따라가게 함
  ㆍ부서원 요청(문서 찾기, 댓글, 스페이스 만들기 등)을 채팅·REST로 받아 agent가 대신 수행
- 부서원이 Workfluence 러닝 커브를 넘지 못해 활성화되지 않음
  ㆍ사용법을 익히는 부담 때문에 사용이 저조함
  ㆍ익히지 못한 채 잘못 사용해 시스템에 가비지(빈 페이지, 중복 문서, 방치된 스페이스 등)가 쌓임
  ㆍ사용법을 익히지 않아도 자연어 요청만으로 올바르게 쓰게 하는 창구가 필요
- Workfluence는 기능이 자주 추가·변경됨
  ㆍ예: 2026-10-16 목록 조회에 "만든 사람" 조건 추가, 명세 동작 16개 변경
  ㆍagent가 새 기능을 바로 쓰려면 명세 변경을 사람 손 없이 따라가야 함
- 보유 LLM 자원은 소형 모델(gpt-oss-120b) 중심이며 폐쇄망이라 대형 상용 모델 사용 경로 없음
  ㆍtool 품질과 실행 통제를 모델 성능이 아닌 구조로 확보할 필요
- agent가 부서원 공간에 직접 글을 쓰므로 오작동·악용을 막는 장치가 필요

## 1.3 Pain point
- 러닝 커브로 인한 활성화 실패
  ㆍ스페이스·페이지·버전·라벨·Crew·채팅 등 기능이 많고 계속 추가되어 익히는 데 시간이 듦
  ㆍ업무와 병행하는 부서원에게 사용법을 익히는 부담 자체가 진입 장벽이 됨
  ㆍ장벽을 넘지 못해 익숙한 일부 기능만 쓰거나 사용을 포기함
  ㆍ결과적으로 공동 과제 소통 도구로 활성화되지 못함
- 오사용으로 인한 가비지 누적
  ㆍ사용법을 충분히 익히지 못한 채 쓰다 보니 오사용이 생김
  ㆍ기존 문서를 찾지 못해 중복 생성, 잘못된 위치에 작성, 쓰다 만 빈 페이지·방치된 스페이스
  ㆍ쌓인 가비지가 검색·탐색을 방해해 러닝 커브가 더 높아지는 악순환

## 1.4 평가 지표
□ 측정 원칙: 오픈 전 시험 스택에서 실제 모델로 실측 (운영 중 집계 지표는 쓰지 않음)
- 업무 수행 성공률 (러닝 커브로 인한 활성화 실패)
  ㆍ채팅 창 업무 수행 시나리오 50개를 실행해 요청대로 수행된 비율
  ㆍ시나리오: 기능을 모르는 부서원이 쓸 법한 자연어 요청 (문서 찾기, 댓글, 스페이스 만들기 등)
  ㆍ판정: 실행 후 API로 결과를 조회해 기대 상태와 대조 (Code)
- tool 검색 적중률 (러닝 커브로 인한 활성화 실패)
  ㆍ사람이 작성한 예시 질의 세트로 정답 tool이 검색 상위 K 안에 드는 비율
- 가비지 방지율 (오사용으로 인한 가비지 누적)
  ㆍ오사용 유발 시나리오 20개를 실행해 가비지 없이 처리된 비율
  ㆍ시나리오: 이미 있는 문서 다시 만들기, 위치·내용이 빠진 작성 요청, 권한 밖 쓰기 요청 등
  ㆍ판정: 빈 페이지·제목 중복 페이지·지시 없는 쓰기가 생기지 않고 되묻기·기존 문서 활용·거절로 끝났는지 API로 확인 (Code)

# 2 개선 계획

## 2.1 개선 방법
□ 전체 처리 흐름
  ① 변경 식별 요청: 사람 또는 workflow 도구가 호출 (사람)
  ② 명세 sha256 확인, 바뀐 경우만 명세 수신·버전 보관·동작 단위 diff (Code: Detection Agent)
  ③ 바뀐 동작의 tool 정의(JSON) 생성: 사람이 써 둔 seed가 맞으면 재사용, 아니면 LLM 설계 (Manufacture Agent)
  ④ tool 정의 스키마 검사, 시험 스택 실호출 검증 (Code: Manufacture Agent·Detection Agent)
  ⑤ 삭제·권한 변경·위험 동작 추가는 보류 후 승인 (사람)
  ⑥ tool 버전 배포, tool 단위 RAG 색인 (Code: Manufacture Agent)
  ⑦ 공용 MCP 서버가 새 tool 목록 수신, 재시작 없이 교체 (Code: 공용 MCP 서버)
  ⑧ 요청 수신(REST·채팅), 대화를 검색어 한 줄로 정리, RAG로 tool 상위 K 검색 (Inference Agent)
  ⑨ tool 선택·호출 후 답변, 정보가 모자라면 되묻기 (Inference Agent, 실행·통제는 Code)
□ 핵심 개선 전략
- 자연어로 쓰는 Workfluence
  ㆍ부서원은 사용법을 익히지 않아도 채팅이나 REST로 요청만 하면 agent가 맞는 기능을 찾아 수행 → 러닝 커브 제거
  ㆍ새로 추가된 기능도 tool로 자동 반영되어 바로 요청 가능
- 올바른 사용 유도
  ㆍ만들기 전에 제목으로 기존 문서를 찾아 쓰는 상위 tool로 중복 생성 방지
  ㆍ위치·내용이 모자라면 지어내지 않고 되물어 빈 페이지·잘못된 위치 작성 방지
- 명세 변경 자동 반영
  ㆍchangelog 없는 명세를 버전별로 보관하고 동작 단위로 비교해 변경분 산출
  ㆍ바뀐 동작의 tool만 다시 만들고, tool은 코드가 아닌 JSON이라 재배포 없이 반영
- RAG 기반 tool 선별
  ㆍtool 전체 대신 요청에 맞는 상위 K개만 소형 LLM에 전달
- 소형 LLM 맞춤 tool 설계
  ㆍ입력 칸 최소화, 여러 API 호출을 묶은 상위 tool, 호출 규약은 코드가 처리
  ㆍ정보가 모자라면 tool 없이 되묻고, 대화 이력으로 이어서 수행
- 코드 기반 실행 통제
  ㆍ쓰기는 요청자 지시·허용 목록으로만, 위험 동작 기본 끔, 쓴 글에 AI 작성 표시
  ㆍLLM이 만든 tool은 검사·실호출 검증·사람 승인을 거친 것만 배포

## 2.2 개선 목표
- 업무 수행 성공률: 시나리오 50개 중 95% 이상 성공
- tool 검색 적중률: 상위 K 적중률 0.9 이상
- 가비지 방지율: 시나리오 20개 100% (가비지 0건)

# 3 AI기술 활용

## 3.1 활용 계획
- Detection Agent (자체 개발, Code 전용·LLM 미사용)
  ㆍ명세 수신, 버전 보관(파일 + Git 이력)
  ㆍ동작 단위 diff로 변경분 산출
  ㆍtoken 권한 확인, tool 실호출 검증·시험 자료 정리
  ㆍ같은 입력이면 같은 결과가 필요해 AI 미사용
- Manufacture Agent (자체 개발, LLM: GLM-5.2)
  ㆍ변경 동작의 tool 이름·설명·입력 칸·묶음 설계 (LLM)
  ㆍ명세→HTTP 매핑 등 기계적 부분은 코드 생성
  ㆍtool 요약·예시 질의를 RAG에 색인 (bge-m3)
  ㆍ출력: tool 정의(JSON)와 tool 버전
- RAG tool 검색 (AI Pro Plus 연동, 색인·검색 클라이언트 자체 개발)
  ㆍtool 1개 = 문서 1건, bge-m3 임베딩
  ㆍ요청 검색어로 tool 상위 K 반환
- 공용 MCP 서버 (자체 개발)
  ㆍtool JSON 수신 → tools/list 제공
  ㆍtools/call을 agent 자기 계정 token으로 실행
  ㆍ새 tool 버전 재시작 없이 교체
- Inference Agent (자체 개발, LLM: gpt-oss-120b)
  ㆍ대화를 검색어 한 줄로 정리 (LLM)
  ㆍ후보 tool 중 선택·인자 결정·답변 (LLM tool calling)
  ㆍ정보 부족 시 되묻기, 대화 이력으로 이어 가기
  ㆍ채널: REST API, Workfluence 채팅 어댑터
- 정량 평가 (자체 개발 평가 도구)
  ㆍ예시 질의 세트로 tool 검색 적중률 측정
  ㆍ업무 수행·오사용 유발 시나리오를 실제 모델로 실행, 결과를 API로 대조 (Code)
  ㆍ업무 수행 성공률·가비지 방지율 산출

## 3.2 최적화 계획
- 변경분 한정 생성 (Incremental Update)
  ㆍ선택 이유: 대형 LLM 호출 비용·지연 때문에, 명세 전체 재생성 대신 바뀐 동작만 생성
  ㆍ내용: 동작 단위 diff로 대상 한정, seed가 새 명세에 맞으면 LLM 호출 생략
  ㆍ효과: LLM 호출 최소화, 새 기능을 바로 요청 가능 → 업무 수행 성공률 향상
- RAG 기반 tool 선별 (Tool Retrieval)
  ㆍ선택 이유: 소형 LLM의 선택 부담·context 한계 때문에, 전체 tool 탑재 대신 검색으로 선별
  ㆍ내용: 색인 글에 tool 요약과 사람 말투 예시 질의 포함, 검색 전 대화를 검색어 한 줄로 정리
  ㆍ효과: 입력 토큰 절감, 정답 tool 포함 → tool 검색 적중률·업무 수행 성공률 향상
- 소형 LLM 맞춤 tool 설계
  ㆍ선택 이유: 소형 LLM의 다단 호출·인자 추론 약점 때문에, 모델 대신 tool 구조로 난이도를 낮춤
  ㆍ내용: 보이는 입력 칸 4개 이하, 고정값 숨김, 여러 호출을 묶은 상위 tool
  ㆍ내용: 재시도·호출 한도·충돌 처리는 실행 코드가 처리, 오류에 다음 행동 안내
  ㆍ효과: 모델이 판단할 항목 축소 → 업무 수행 성공률 향상, 중복·빈 자료 생성 방지 → 가비지 방지율 향상
- LLM 생성 tool 검증 (Structured Output, Human-in-the-loop)
  ㆍ선택 이유: LLM이 만든 tool이 바로 실행 대상이 되므로, 단순 생성 대신 검증 통과분만 배포
  ㆍ내용: 정의 스키마 검사(칸 누락·지어냄·필수 칸 숨김 거절), 시험 스택 실호출 검증
  ㆍ내용: 삭제·권한 변경·위험 동작 추가는 사람 승인 전까지 보류
  ㆍ효과: 잘못된 tool 배포 차단 → 업무 수행 성공률 유지
- 실행 통제 (Fail-safe)
  ㆍ선택 이유: 프롬프트 방어를 모델에만 맡길 수 없어, 쓰기 경로를 코드로 통제
  ㆍ내용: 쓰기는 요청자 지시·허용 목록만, 목록 밖이면 쓰기 tool 미탑재·실행 차단
  ㆍ내용: 쓰기 호출 상한, 위험 동작 기본 끔, 정보 부족 시 되묻고 종료, AI 작성 표시 자동 부착
  ㆍ효과: 지시 없는 쓰기와 권한 초과 차단 → 가비지 방지율 100%

## 3.3 처리 흐름

### (1) tool 만드는 절차 (명세 변경 시)

```mermaid
---
title: tool 생성 절차 (명세 변경 시)
---
flowchart TB
    S1["① 변경 식별 요청<br/>(사람 / workflow 도구)"]
    S2["② 명세 sha256 확인·버전 보관·동작 단위 diff<br/>(Detection Agent, Code)"]
    S3{"seed가 새 명세에 맞는가"}
    S3a["seed 재사용<br/>(Code)"]
    S3b["③ tool 이름·설명·입력 칸 설계<br/>(Manufacture Agent, LLM GLM-5.2)"]
    S4["④ 스키마 검사·시험 스택 실호출 검증<br/>(Code)"]
    S5{"삭제·권한 변경·위험 동작?"}
    S5a["⑤ 보류 후 승인<br/>(사람)"]
    S6["⑥ tool 버전 배포<br/>(Manufacture Agent, Code)"]
    S6r["⑥ tool 단위 RAG 색인<br/>(AI Pro Plus, bge-m3)"]
    S7["⑦ 새 tool 목록 수신, 재시작 없이 교체<br/>(공용 MCP 서버)"]
    S1 --> S2 --> S3
    S3 -- 예 --> S3a --> S4
    S3 -- 아니오 --> S3b --> S4
    S4 --> S5
    S5 -- 예 --> S5a --> S6
    S5 -- 아니오 --> S6
    S6 --> S6r
    S6 --> S7

    classDef ai fill:#cfe2ff,stroke:#1f5fbf,color:#0b2a5b
    classDef rag fill:#ffd6e7,stroke:#c2185b,color:#5b0b2a
    class S3b ai
    class S6r rag
```

### (2) tool 사용하는 절차 (요청마다)

```mermaid
---
title: tool 사용 절차 (요청마다)
---
flowchart TB
    R1["요청 수신<br/>(채팅 / REST)"]
    R2["⑧ 대화를 검색어 한 줄로 정리<br/>(Inference Agent, LLM gpt-oss-120b)"]
    R3["⑧ tool 상위 K 검색<br/>(AI Pro Plus, bge-m3, 절차 (1)에서 색인된 tool)"]
    R4{"⑨ 정보가 충분한가<br/>(Inference Agent, LLM)"}
    R4a["tool 없이 되묻기<br/>(Inference Agent, LLM)"]
    R5["⑨ tool 선택·인자 결정<br/>(Inference Agent, LLM tool calling)"]
    R6["쓰기 허용·상한 확인, AI 작성 표시 부착<br/>(Code)"]
    R7["tool 실행 (agent 자기 token)<br/>(공용 MCP 서버, Code, 절차 (1)에서 교체된 tool 정의)"]
    R8["결과 답변<br/>(Inference Agent, LLM)"]
    R1 --> R2 --> R3 --> R4
    R4 -- 아니오 --> R4a
    R4 -- 예 --> R5 --> R6 --> R7 --> R8

    classDef ai fill:#cfe2ff,stroke:#1f5fbf,color:#0b2a5b
    classDef rag fill:#ffd6e7,stroke:#c2185b,color:#5b0b2a
    class R2,R4,R4a,R5,R8 ai
    class R3 rag
```
