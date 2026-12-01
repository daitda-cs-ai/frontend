# DAITDA CS 챗봇 — 프론트엔드

쇼핑몰 고객 문의 챗봇 DAITDA의 화면입니다. Streamlit으로 만들었고, 모든 데이터는 [backend](https://github.com/daitda-cs-ai/backend) REST API로만 주고받습니다 (DB·AI 서버에 직접 접속하지 않음).

> **출처:** 이 레포는 K-뉴딜 한화 내일아카데미의 One-Work-AI 팀 프로젝트(2026-09~10, DAITDA CS 챗봇)에서 시작했습니다.
> 2026-12부터 김유민([yumimnmn](https://github.com/yumimnmn))이 개인 조직 [daitda-cs-ai](https://github.com/daitda-cs-ai)에서 이어서 완성하고 있습니다.
> 팀 프로젝트 때의 커밋 기록과 작성자는 그대로 보존했습니다 (원본: One-Work-AI/DAITDA-client).
> 팀 프로젝트 때 주요 작성자: zeon0xx0(초기 화면·백엔드 API 연동·AI 연동), woob0x(UI 수정).

## 화면

| 구분 | 화면 | 하는 일 |
|---|---|---|
| 공통 | 로그인 | **고객으로 체험 / 관리자로 체험** 버튼으로 입장 (비밀번호 없음) |
| 고객 | 고객 문의 | 주문 상품을 골라 채팅으로 문의. AI 상담사가 바로 답하거나, 확인이 필요하면 담당자에게 전달 |
| 고객 | 문의 내역 · 문의 상세 | 지난 채팅과 상담원 답변 확인, 이어서 채팅하기 |
| 관리자 | 문의 검토 · 상세 | 검토대기 / 전체 / 답변완료 목록, AI 초안을 고쳐 승인, 보낸 답변 수정 |
| 관리자 | 운영 대시보드 | 전체 문의 수, AI·상담원 답변 수, 검토대기, 가장 붐비는 시간대와 그때 많은 문의 유형 |
| 관리자 | 정책 문서 관리 | 정책 PDF 등록·교체·삭제·미리보기 |

## 실행하기 (Windows PowerShell, uv 사용)

먼저 백엔드를 켭니다. 백엔드 레포에서 `uv run python run_local.py`를 실행하면 http://127.0.0.1:8000 에 뜹니다.

```powershell
uv sync                       # 가상환경 + 패키지 설치
uv run streamlit run app.py   # http://localhost:8501
```

- 백엔드 주소는 환경변수 `DAITDA_API_URL`로 바꿉니다. 기본값은 `http://localhost:8000`입니다.
  예: `$env:DAITDA_API_URL="https://<배포한 백엔드 주소>"; uv run streamlit run app.py`
- 처음 실행할 때 Streamlit이 이메일을 물으면 Enter로 넘기면 됩니다.

## 폴더 구조

```
app.py          시작점 (페이지 등록, 로그인 여부에 따라 화면 전환)
views/          화면 8개 (login, customer_*, admin_*)
components/     공통 화면 조각 (채팅창, 사이드바, 레이아웃)
utils/api.py    백엔드 API 호출 — 화면 코드는 이 파일의 함수만 사용
utils/          세션, 화면 이동, 자동 새로고침(live), 문의 표시용 도우미
styles/         전체 CSS
.streamlit/     Streamlit 설정
```

## 관련 레포

- [backend](https://github.com/daitda-cs-ai/backend): API, DB 스키마, 자동답변/관리자 검토 규칙. API 설명은 backend의 `docs/API.md`
- ai-server (비공개): RAG + EXAONE 답변 생성 서버. 백엔드가 호출합니다
