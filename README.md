# 안녕하세요, 국태양입니다 👋

서비스를 **출시하고 운영하는 데까지** 책임지는 백엔드 개발자를 목표로 합니다.
인증·도메인 설계부터 결제, 데이터 파이프라인, 클라우드 장애 대응, LLM 응답 품질까지 실제 서비스에서 다뤄 왔습니다.

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Language | Java 21 · Python 3.12 · TypeScript |
| Backend | Spring Boot 3 · Spring Security · JPA · Flyway · FastAPI · SQLAlchemy · Celery |
| DB | PostgreSQL · MySQL · MongoDB · Redis |
| Infra | AWS (EC2 · RDS · S3 · CloudWatch · EventBridge · Secrets Manager · IAM) · Docker · nginx · GitHub Actions |
| AI | OpenAI API (GPT-4o) · SSE 스트리밍 · 음원 분리 / 음 인식 모델 파이프라인 |

## 🚀 Projects

| 프로젝트 | 설명 | 역할 | 기술 | 링크 |
|---|---|---|---|---|
| **Mio (미오)** 🏆 | CBT 기반 AI 캐릭터 정서 코칭 앱 + 베타 유입 페이크도어(번아웃 유형 테스트) · FIN:NECT 챌린지 2026 입상 · iOS 출시 | 백엔드 (PR 61 · 이슈 62) · 운영 서버 장애 대응 리드 | Spring Boot · PostgreSQL · Redis · OpenAI · AWS · nginx | [mio_server](https://github.com/Yarr-mio/mio_server) · [mio_fakedoor](https://github.com/Yarr-mio/mio_fakedoor) |
| **더나은폼** | 치수 입력 즉시 가격 계산·결제하는 맞춤 재단 자사몰 (외주) | 백엔드 담당 (PR 49) | Spring Boot · MySQL · 토스페이먼츠 · AWS RDS/EC2 | 비공개 (외주) |
| **Earmark** | 음원 악기 분리·기타 타브 생성 카피 보조 웹서비스 (캡스톤) | 백엔드 (PR 21) | FastAPI · Celery · Redis · PostgreSQL · SeaweedFS | [capstoneBu-2026-BE](https://github.com/capstoneBU-02/capstoneBu-2026-BE) |
| **MOAU** | 팀 일정 협업 서비스 | 백엔드 (커밋 148, 팀 내 1위) | Spring Boot · JPA · Kakao OAuth · JWT | [MOAU_BE](https://github.com/rlagycks/MOAU_BE) |
| **건강한가 (골골방지)** | 가족 단위 예방 헬스케어 앱 | 백엔드 단독 | Spring Boot · MongoDB · Kakao SDK · Expo | [BE](https://github.com/sunchips0103/golgolengi_BE) · [App](https://github.com/sunchips0103/golgol_an) |
| **2025 충남톤** | 구름톤 유니브 충남 연합 해커톤 (칠면조팀) | 백엔드 (QR 생성) | Spring Boot · Docker · GitHub Actions | [TEAM_7_BE](https://github.com/2025Chungnamthon/2025_CHUNGNAM_TEAM_7_BE) |

## ✨ Highlights

- **Mio** — 왜곡 카운터 미배선으로 무력화된 CBT 질문 제어를 4단계로 복구, 실제 GPT 호출 실측으로 위반 응답 교정률 0% → **96.4%**
- **Mio** — 이벤트 수집 파이프라인(값 도메인 검증 · rate limit · 카탈로그 CI 드리프트 검사), 세션당 AI 비용 집계 · 리텐션 분석 API
- **더나은폼** — KG이니시스 → 토스페이먼츠 전환: 금액 위조 방어, 승인 결과 3분류(UNKNOWN은 조회로 확정), 외부 호출 트랜잭션 분리, 복구 스케줄러
- **Mio 페이크도어 운영** — 예방·탐지·분석·복구 체계 구축: 운영 WARN 로그 **−98%**, 오류 알림 **1분 이내**, 복원 **10초대**, 추가 비용 **≈ $0** · nginx RCE 취약점(NGINX2Root) 공격 경로 **3분 내 차단**

## 🎓 Activities

- 구름톤 유니브 4기 (백석대학교 컴퓨터공학부)
- 핀테크 아카데미 7회차 수료
- FIN:NECT 챌린지 2026 AI 헬스케어 분야 입상 (Mio)
