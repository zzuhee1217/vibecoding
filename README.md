AI Paper Analysis & Dashboard — Vibe Coding

n8n + Claude AI로 논문 100편을 자동 분석하고 인터랙티브 대시보드로 시각화하는 워크플로우

[필요성]
센서/AI 분야 논문을 연구할 때 가장 힘든 일은 반복 작업임
논문 한 편 읽고 → 파라미터 추출하고 → 엑셀에 직접 입력하고 → 다음 논문 반복.
100편이면 수십 시간이 걸리는 작업으로 실수나 일관성이 떨어지는 문제가 발생
이 워크플로우를 통해 이러한 과정을 완전 자동화할 수 있음.
Google Drive에 논문 PDF만 넣으면, AI가 읽고 분석하고, 결과를 Claude가 대시보드로 시각화가 가능함.

워크플로우 구조
When clicking 'Execute workflow' (수동 트리거)
        ↓
Search Files and Folders — Google Drive에서 PDF 논문 목록 탐색
        ↓
Download File — PDF 파일 다운로드
        ↓
Loop Over Items — 논문 1편씩 순차 처리
        ↓
Extract from File (Extract from PDF) — PDF 텍스트 추출
        ↓
AI Agent (OpenAI Chat Model 연결) ← 핵심: 논문 분석 및 파라미터 추출
        ↓
Code 노드 — JSON 데이터 정리
        ↓
Append Row in Sheet — Google Sheets에 결과 저장
        ↓
Get Row(s) in Sheet — 전체 누적 데이터 불러오기
        ↓
Code in JavaScript — Claude API 요청 Body 생성
        ↓
HTTP Request (POST https://api.anthropic.com) — Claude가 대시보드 HTML 생성

핵심: AI Agent 프롬프트
이 프로젝트의 가장 중요한 부분은 AI Agent에 입력한 프롬프트임.
단순히 "논문 요약해줘"가 아니라, 연구 목적에 맞는 정확한 파라미터를 구조화된 JSON으로 추출하도록 설계했다.
추출 항목은 다음과 같다:
필드설명Title논문 제목Author저자Year출판 연도SensingType센서 종류 (Pressure, Strain 등)Keywords핵심 키워드AIPurposeAI를 사용한 이유AIMethodAI 적용 방법론CouplingLevelAI-센서 결합 수준 (raw-signal → AI / feature-level → AI / physics+AI hybrid)RoleofAIintheSystem시스템 내 AI 역할Preprocessing전처리 단계RealtimeProcessing실시간 처리 방식Postprocessing후처리 단계TargetApplication응용 분야DatasetScale데이터셋 규모EvaluationMetric평가 지표KeyLimitation주요 한계점KeyMechanism핵심 메커니즘Model사용된 AI 모델Accuracy정확도 수치Improvement기존 대비 성능 향상Summary (KR/EN)한국어/영어 요약

사용 방법
1. 사전 준비

n8n 계정 (self-hosted 또는 cloud)
Google Drive 연동 설정
OpenAI API 키 (AI Agent용)
Anthropic API 키 발급 (console.anthropic.com) (대시보드 생성용)

2. 워크플로우 불러오기

이 레포에서 workflow.json 다운로드
n8n 우측 상단 메뉴 → Import from file
workflow.json 선택

3. 연동 설정
노드설정 내용Search Files / Download FileGoogle Drive 계정 연결AI AgentOpenAI API 키 입력Append Row / Get Row(s)결과 저장할 Google Sheets 연결HTTP RequestAnthropic API 키 입력 (Header: x-api-key)

4. 실행

Google Drive에 분석할 PDF 논문 업로드
n8n에서 Execute workflow 클릭
루프가 논문을 1편씩 자동 처리 → Google Sheets에 누적 저장
루프 완료 후 Claude API가 전체 데이터로 인터랙티브 대시보드 HTML 생성
HTTP Request 결과에서 content[0].text 꺼내면 완성된 HTML


주의사항

논문 수가 많을수록 API 비용이 발생한다 (논문 1편당 약 $0.003~0.01)
max_tokens는 16000 이상으로 설정 권장 (대시보드 HTML이 길어질 수 있음)
루프 중 오류가 나면 해당 노드 Settings → On Error → Continue 설정으로 건너뛸 수 있다
Google Sheets가 중간 저장소 역할을 하므로 루프 재실행 시 중복 저장에 주의


기술 스택

n8n — 워크플로우 자동화
OpenAI — 논문 분석 AI Agent
Claude API (Anthropic) — 대시보드 HTML 생성
Google Drive — PDF 논문 저장소
Google Sheets — 분석 결과 누적 저장
