Phase,Task Group,Task,Detail,Output
Phase 1: 요구사항 분석 & 환경 준비,환경 분석,프레임워크 선정,Shiny/React/FastAPI 구조 결정,아키텍처 개요 문서
Phase 1: 요구사항 분석 & 환경 준비,BIO 데이터 분석,로컬 BIO 데이터 구조 파악,폴더 구조/파일 형식 분석,BIO 데이터 요약 문서
Phase 1: 요구사항 분석 & 환경 준비,문제 정의,10개 문제 유형 정리,문제 메타데이터 설계,problem_set.json

Phase 2: 아키텍처 설계,Agent 구조 정의,Prompt Orchestrator 설계,LLM 호출 방식/로컬 데이터 처리 흐름 정의,agent_architecture.md
Phase 2: 아키텍처 설계,UI/UX 설계,Shiny + React 하이브리드 구조 설계,와이어프레임 생성,ui_design.png
Phase 2: 아키텍처 설계,백엔드 설계,FastAPI 엔드포인트 정의,API Specification 문서,api_spec.md

Phase 3: 프론트엔드 구축 (Shiny 중심),Shiny App 구축,기본 UI 틀 구성,문제 선택/결과 표시 UI 완성,app.R
Phase 3: 프론트엔드 구축 (Shiny 중심),React 채팅 UI,대화형 Chat 컴포넌트 개발,스트리밍 응답 처리,ChatWindow.jsx
Phase 3: 프론트엔드 구축 (Shiny 중심),Shiny-React 연동,iframe 또는 shiny.react 기반 통신 구축,연동 스크립트,react_bridge.js

Phase 4: 백엔드 구축,API 서버 개발,/chat /solve_problem /load_bio_data 구현,FastAPI 기반 서버,main.py
Phase 4: 백엔드 구축,LLM API 연동,OpenAI/Claude 연동 모듈 작성,API Key 관리 구조 확립,llm_openai.py / llm_claude.py
Phase 4: 백엔드 구축,BIO 데이터 로더,BIO 데이터 파서 구축,문제 해결용 데이터 제공,data_loader.py
Phase 4: 백엔드 구축,문제 해결 Agent,로컬 데이터 기반 reasoning 모듈 구현,step-by-step agent,problem_agent.py

Phase 5: 문제 풀이 자동화,문제 데이터 구성,10개 문제 JSON 생성,문제-데이터 매핑 구조 설계,problem_set.json
Phase 5: 문제 풀이 자동화,풀이 엔진 구현,각 문제에 대해 LLM reasoning 수행,풀이 결과 저장,solutions/
Phase 5: 문제 풀이 자동화,UI 반영,문제 선택 → 답변 출력 흐름 완성,Shiny UI 완성판

Phase 6: 테스트 & 검증,기능 테스트,로컬 BIO 데이터 기반 문제 해결 시험,테스트 리포트,test_report.md
Phase 6: 테스트 & 검증,오류 처리,예외 처리/로그 시스템 추가,로그 파일,logs/
Phase 6: 테스트 & 검증,UX 안정화,에러 메시지 및 인터랙션 개선,UI 안정화 버전

Phase 7: 배포,GitHub 정리,폴더 구조 정리 및 README 작성,GitHub 초기 버전 업로드,README.md
Phase 7: 배포,실행 스크립트 작성,백엔드/프론트엔드 실행 스크립트 구성,run_backend.sh / run_shiny.sh
Phase 7: 배포,배포 준비,ShinyApps.io 또는 Docker 기반 배포 옵션 준비,deploy.md

Phase 8: 확장 계획,PubMed 데이터 정제,수집/전처리/엔티티 추출 기법 설계,pubmed_pipeline.md
Phase 8: 확장 계획,RAG DB 도입,향후 벡터 DB 설계,rag_design.md
Phase 8: 확장 계획,Multi-agent 구조 확장,약물-질병 분석 Agent 추가 설계,agent_extension.md
