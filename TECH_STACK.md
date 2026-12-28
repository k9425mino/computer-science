# 기술 스택

개인 프로젝트에서 기본으로 채택하는 기술 스택 정리.

최종 수정일: 2026-12-28

---

## AI 에이전트

| 도구 | 모델 | 입력 / 출력 가격 (100만 토큰) | 장점 | 용도 |
|---|---|---|---|---|
| ![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white) | Opus | $4 / $20 | 종합 지능 지수 65로 셋 중 최고, 코드 리뷰 정밀도 38.5% | 기본 개발 전반 / 설계 / 리팩토링 / 코드 리뷰 |
| ![OpenAI](https://img.shields.io/badge/Codex-412991?style=flat&logo=openai&logoColor=white) | GPT Sol | $2 / $10 | 셋 중 최저가, 리뷰 결함 발견율은 Opus와 같은 75.5% | 비용이 중요한 구현 / 반복 작업 / 교차 리뷰 |
| ![OpenAI](https://img.shields.io/badge/Codex-412991?style=flat&logo=openai&logoColor=white) | GPT Astra | $8 / $40 | 종합 지능 지수 61, 음성·영상 입력 지원 | 음성·영상이 포함된 작업 / Opus가 막혔을 때 대안 |

**이미지 생성**

| 도구 | 모델 | 장당 가격 | 장점 | 용도 |
|---|---|---|---|---|
| ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white) | GPT Image | 약 $0.08 (고품질 포스터 실측) | 이미지 생성 선호도 1,415점 (Nano Banana 3은 1,356점) | 새 이미지 생성 / 썸네일 / 포스터 |
| ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white) | Nano Banana 3 | $0.034 (1K) / $0.050 (2K) | 부분 편집 시 나머지 영역이 거의 변하지 않음 | 기존 이미지 수정 / 부분 편집 / 배경 제거 |


---

## 모바일

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

| 구성 요소 | 설명 |
|---|---|
| React Native | 모바일 UI 프레임워크 |
| Expo | React Native 개발/빌드 플랫폼 |
| TypeScript | 타입 시스템 |

---

## 데스크탑

![Electron](https://img.shields.io/badge/Electron-191970?style=flat&logo=electron&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat&logo=tauri&logoColor=white)

Electron 또는 Tauri 중 프로젝트 특성에 맞게 선택.

- **Electron**: TypeScript만으로 빠르게 개발 / OS별 화면이 같아야 할 때
- **Tauri**: 앱 크기와 메모리 사용을 줄이고 싶을 때 (네이티브 로직은 Rust)

---

## 프론트엔드

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat&logo=shadcnui&logoColor=white)

| 구성 요소 | 설명 |
|---|---|
| Next.js | 애플리케이션 프레임워크 |
| TypeScript | 타입 시스템 |
| Tailwind CSS | 스타일링 |
| shadcn/ui | UI 컴포넌트 |

---

## 백엔드

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)

| 구성 요소 | 설명 |
|---|---|
| FastAPI | API 서버 |
| Pydantic | Request/Response 데이터 검증 및 schema |
| SQLModel | 필요할 경우 추가하는 ORM |

**Rust (선택)**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)

기본은 FastAPI, 성능 / 저자원이 중요할 때 Rust 사용.

| 구성 요소 | 설명 |
|---|---|
| Axum | API 서버 |
| SQLx | PostgreSQL 연동 (SQL 직접 작성) |

---

## DB

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

- **pgvector**: 벡터 검색

---

## Cache / Queue

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

Redis: 캐시 / 세션 / Queue / Rate Limiting

---

## BaaS

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)

Supabase: PostgreSQL + Auth + Storage ...

---

## 테스트

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)

| 도구 | 용도 |
|---|---|
| pytest | Python 테스트 |
| Playwright | E2E 테스트 |

---

## 배포

| 영역 | 서비스 |
|---|---|
| 프론트엔드 | ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white) |
| 백엔드 | ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=white) |

---

## 컨테이너

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## DevOps / CI·CD

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

---

## Git 브랜치 전략

**GitHub Flow**

---

## 모니터링

![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat&logo=sentry&logoColor=white)
