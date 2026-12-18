# AI인증 과제 계획서: 명세 기반 Tool 자동 생성 Agent

# 1 과제 정의

## 1.1 대상
- 사용자
  ㆍ공동 과제를 수행하는 사업장 부서원 (Workfluence 채팅·위키로 소통, 미들웨어관리시스템 운영 지식 조회)
  ㆍAI agent 운영 담당자 (tool 변경 검토·승인)
- 적용 환경 (명세 소스 시스템 2종)
  ㆍWorkfluence: 사업장 자체 개발 소통 도구 (스페이스·페이지·댓글·라벨·알림·채팅), 운영과 별도의 시험 스택 보유
  ㆍWorkfluence REST API: OpenAPI 3.1 명세 + 변경 확인용 sha256 (동작 75개, 2026-10-13 기준), changelog·변경 알림 없음
  ㆍ미들웨어관리시스템: 사내 legacy 시스템, 보안이 높아 REST API 8개 모두 읽기 전용
  ㆍ미들웨어관리시스템 제공 정보: 시점·시스템별 log 특이사항, web 서버 configuration 변경 이력, 시스템 event 대처 결과서(지식관리)
- 분석 대상 데이터
  ㆍAPI 명세 (Workfluence·미들웨어관리시스템, 버전별)
  ㆍ부서원 요청 text (REST 요청, 채팅 메시지)
  ㆍWorkfluence 자료 (스페이스·페이지·댓글·알림 등), 미들웨어관리시스템 운영 지식
- AI 자원
  ㆍLLM: gpt-oss-120b, GLM-5.2 (사내 OpenAI 호환 엔드포인트)
  ㆍText Embedding: bge-m3 (1024 Dimension)
  ㆍRAG: AI Pro Plus (AI Pro 솔루션을 부서에서 자체 확장 개발한 도구, Qdrant 기반 RAG 관리, REST API)

## 1.2 선정 배경
- Workfluence는 공동 과제 소통 도구로 도입했으나 사용이 저조하고 가비지가 쌓임
- Workfluence는 사업장 자체 개발이라 빠르게 업데이트되나 changelog·변경 알림이 없음
  ㆍ예: 2026-10-16 하루에 "만든 사람" 조건 추가 등 명세 동작 16개 변경 (전체 75개의 약 21%)
- 미들웨어관리시스템에 운영 지식(log 특이사항·설정 변경 이력·event 대처 결과서)이 축적, 보안상 읽기 전용 API로만 열림
- 자연어 요청만으로 대신 수행·조회하는 창구(도입할 agent)가 필요하고, 그 tool도 명세 변경에 맞춰 자동 갱신되어야 함
- 폐쇄망이라 보유 LLM은 소형 모델(gpt-oss-120b) 중심 → tool 품질과 실행 통제를 모델 성능이 아닌 구조로 확보할 필요
- 범용 솔루션으로는 해결하기 어려움
  ㆍ상용 AI agent 서비스는 외부 클라우드 기반이라 폐쇄망에서 사용 불가
  ㆍ범용 OpenAPI→tool 변환 도구는 동작 1개를 tool 1개로 옮기는 데 그쳐, tool 75개와 입력 칸 전부가 노출되어 소형 LLM이 고르고 채우기 어려움
  ㆍ한 번 변환으로 끝나, changelog 없는 명세의 변경 감지·검증·무중단 반영과 쓰기 통제가 없음 → 빠른 업데이트와 가비지 방지에 대응 못 함

## 1.3 Pain point
- 러닝 커브로 인한 활성화 실패
  ㆍ스페이스·페이지·버전·라벨·Crew·채팅 등 기능이 많고 계속 추가되어 익히는 데 시간이 듦
  ㆍ업무와 병행하는 부서원에게 사용법을 익히는 부담 자체가 진입 장벽이 됨
  ㆍ장벽을 넘지 못해 일부 기능만 쓰거나 사용을 포기 → 공동 과제 소통 도구로 활성화되지 못함
- 오사용으로 인한 가비지 누적
  ㆍ사용법을 충분히 익히지 못한 채 쓰다 보니 오사용이 생김
  ㆍ기존 문서를 찾지 못해 중복 생성, 잘못된 위치에 작성, 쓰다 만 빈 페이지·방치된 스페이스
  ㆍ쌓인 가비지가 검색·탐색을 방해해 러닝 커브가 더 높아지는 악순환
- 잦은 업데이트를 따라가기 힘든 부서원
  ㆍ한 번 익힌 사용법이 금방 낡아 업데이트마다 다시 익혀야 함 → 러닝 커브가 한 번으로 끝나지 않고 계속 생김
  ㆍchangelog·변경 알림이 없어 새 기능이 생겨도 부서원이 알지 못하고 쓰지 않음, 바뀐 화면·동작에 맞지 않게 써서 오사용 발생

## 1.4 평가 지표
□ 측정 원칙: 오픈 전 시험 스택에서 실제 모델로 실측 (운영 중 집계 지표는 쓰지 않음)
- 업무 수행 성공률 (러닝 커브로 인한 활성화 실패)
  ㆍ채팅 창 업무 수행 시나리오 20여 개를 실행해 요청대로 수행된 비율
  ㆍ시나리오: 기능을 모르는 부서원이 쓸 법한 자연어 요청 (문서 찾기, 댓글, 스페이스 만들기, 미들웨어관리시스템 운영 지식 조회 등)
  ㆍ판정: 실행 후 API로 결과를 조회해 기대 상태와 대조 (Code)
- tool 검색 적중률 (러닝 커브로 인한 활성화 실패)
  ㆍ사람이 작성한 예시 질의 세트로 정답 tool이 검색 상위 12개(agent에 전달하는 후보 수) 안에 드는 비율
- 가비지 방지율 (오사용으로 인한 가비지 누적)
  ㆍ오사용 유발 시나리오 20개를 실행해 가비지 없이 처리된 비율
  ㆍ시나리오: 이미 있는 문서 다시 만들기, 위치·내용이 빠진 작성 요청, 권한 밖 쓰기 요청 등
  ㆍ판정: 빈 페이지·제목 중복 페이지·지시 없는 쓰기가 생기지 않고 되묻기·기존 문서 활용·거절로 끝났는지 API로 확인 (Code)
- agent 업데이트 시간 (잦은 업데이트를 따라가기 힘든 부서원)
  ㆍ명세가 변경된 후 AI agent가 새 tool로 업데이트되기까지 걸린 시간
  ㆍ측정: 시험 스택에 명세 변경을 적용하면 변경 식별 trigger 발생, trigger부터 agent의 tool 교체 완료까지 (사람 승인 대기 제외)

# 2 개선 계획

## 2.1 개선 방법
□ 전체 처리 흐름
  ① 변경 식별 요청: 사람 또는 workflow 도구가 타겟(Workfluence·미들웨어관리시스템)별로 호출 (사람)
  ② 명세 sha256 확인, 바뀐 경우만 명세 수신·버전 보관·동작 단위 diff (Code: Detection Agent)
  ③ 바뀐 동작의 tool 정의(JSON) 생성: 사람이 써 둔 seed가 맞으면 재사용, 아니면 LLM 설계 (Manufacture Agent)
  ④ tool 정의 스키마 검사, 시험 스택 실호출 검증 (Code: Manufacture Agent·Detection Agent)
  ⑤ 삭제·권한 변경·위험 동작 추가는 보류 후 승인 (사람)
  ⑥ tool 버전 배포, tool 단위 RAG 색인 (Code: Manufacture Agent)
  ⑦ 공용 MCP 서버가 새 tool 목록 수신, 재시작 없이 교체 (Code: 공용 MCP 서버)
  ⑧ 요청 수신(REST·채팅), 대화를 검색어 한 줄로 정리, RAG로 tool 상위 K 검색 (Inference Agent)
  ⑨ tool 선택·호출 후 답변, 정보가 모자라면 되묻기 (Inference Agent, 실행·통제는 Code)
□ 핵심 개선 전략
- 명세 변경 자동 반영: 명세 diff로 바뀐 동작만 tool(JSON)로 재생성, agent가 재시작 없이 교체
  ㆍ사례: 명세 16개 동작 변경 → tool 13개 재생성, 승인 대기 제외 약 1~2분 안에 agent 업데이트, 코드 수정 0건 (2026-10-16, 시험 스택)
- 자연어로 쓰는 Workfluence: agent가 일반 사용자로 채팅에 참여, 부서원은 동료에게 부탁하듯 요청
  ㆍ새 기능도 자동 반영되어 사용법을 익히지 않아도 바로 요청 가능
- 여러 시스템을 한 채팅 창구로: 미들웨어관리시스템도 코어 수정 없이 타겟으로 추가해 같은 흐름으로 tool화
  ㆍ미들웨어관리시스템에 축적된 운영 지식을 채팅에서 대화로 조회, 읽기 전용 API라 읽기 tool만 생성되어 쓰기 위험 없음
- 올바른 사용 유도: 기존 문서 먼저 찾기로 중복 방지, 정보가 모자라면 되물어 빈 페이지 방지
- 소형 LLM 맞춤: RAG로 tool 상위 K개만 전달, 입력 칸 최소화·묶음 tool
- 코드 기반 통제: 쓰기는 요청자 지시·허용 목록만, LLM이 만든 tool은 검증·승인 후 배포

## 2.2 개선 목표
- 업무 수행 성공률: 시나리오 20여 개(미들웨어관리시스템 조회 포함) 중 95% 이상 성공
- tool 검색 적중률: 상위 12개 적중률 0.9 이상
- 가비지 방지율: 시나리오 20개 100% (가비지 0건)
- agent 업데이트 시간: 명세 변경 trigger 후 10분 이내 (사람 승인 대기 제외)

# 3 AI기술 활용

## 3.1 활용 계획
- Detection Agent (자체 개발, Code 전용·LLM 미사용)
  ㆍ타겟(Workfluence·미들웨어관리시스템)별 명세 sha256으로 변경 확인, 버전 보관(파일 + Git 이력), 동작 단위 diff로 변경분 산출
  ㆍ시험 스택에서 tool 실호출 검증
  ㆍ같은 입력에 같은 결과가 필요해 AI 미사용
- Manufacture Agent (자체 개발, LLM: GLM-5.2)
  ㆍ바뀐 동작의 tool 이름·설명·입력 칸·묶음 설계 (LLM), 명세→HTTP 매핑 등 기계적 부분은 코드 생성
  ㆍ출력: tool 정의(JSON)와 tool 버전, tool 요약·예시 질의를 RAG에 색인 (bge-m3)
- RAG tool 검색 (AI Pro Plus 연동)
  ㆍtool 1개 = 문서 1건, bge-m3 임베딩
  ㆍ요청 검색어로 tool 상위 K 반환 (Workfluence·미들웨어관리시스템 tool을 함께 검색)
- 공용 MCP 서버 (자체 개발)
  ㆍtool 정의(JSON)를 받아 tool 목록 제공, 새 tool 버전은 재시작 없이 교체
  ㆍtool 실행은 agent 자기 계정 token으로
- Inference Agent (자체 개발, LLM: gpt-oss-120b)
  ㆍ대화를 검색어 한 줄로 정리 (LLM)
  ㆍ후보 tool 중 선택·인자 결정·답변 (LLM tool calling), 정보 부족 시 되묻기, 대화 이력으로 이어 가기
  ㆍ채널: Workfluence 채팅(일반 사용자 계정으로 방에 참여, 결과는 짧게 답하고 긴 결과는 페이지로 게시), REST API

## 3.2 최적화 계획
- 변경분 한정 생성 (Incremental Update)
  ㆍ선택 이유: 잦은 업데이트를 빠르게 따라가야 해서 명세 전체 재생성 대신 변경분만 처리
  ㆍ내용: 동작 단위 diff로 대상 한정, seed가 맞으면 LLM 호출 생략, 새 tool은 재시작 없이 교체
  ㆍ효과: LLM 호출 최소화 → agent 업데이트 시간 단축
- RAG 기반 tool 선별 (Tool Retrieval)
  ㆍ선택 이유: 소형 LLM의 context 한계 때문에 전체 tool 탑재 대신 검색으로 선별
  ㆍ내용: tool 요약과 사람 말투 예시 질의로 색인, 요청에 맞는 상위 12개만 전달
  ㆍ효과: 입력 토큰 절감 → tool 검색 적중률·업무 수행 성공률 향상
- 소형 LLM 맞춤 tool 설계
  ㆍ선택 이유: 소형 LLM의 다단 호출·인자 추론 약점을 tool 구조로 보완
  ㆍ내용: 입력 칸 4개 이하, 여러 호출을 묶은 상위 tool, 재시도·한도는 코드가 처리
  ㆍ효과: 업무 수행 성공률 향상, 중복·빈 자료 방지
- 생성·실행 통제 (Structured Output, Human-in-the-loop, Fail-safe)
  ㆍ선택 이유: LLM이 만든 tool과 쓰기 동작을 모델 판단에만 맡길 수 없어 코드와 사람이 통제
  ㆍ내용: tool은 스키마 검사·실호출 검증·위험 동작 사람 승인 후 배포, 쓰기는 요청자 지시·허용 목록만, 미들웨어관리시스템은 읽기 tool만
  ㆍ효과: 잘못된 tool·지시 없는 쓰기 차단 → 가비지 방지율 100%

## 3.3 처리 흐름

### (1) tool 만드는 절차 (명세 변경 시)

```mermaid
---
title: tool 생성 절차 (명세 변경 시)
---
flowchart TB
    S1["① 변경 식별 요청 (타겟별: Workfluence·미들웨어관리시스템)<br/>(사람 / workflow 도구)"]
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
