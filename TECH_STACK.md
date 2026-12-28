# 기술 스택

개인 프로젝트에서 채택하는 기술 스택 정리.
모든 기술을 매번 쓰는 것이 아니라, **기본**으로 시작하고 나머지는 필요할 때만 추가한다.

최종 수정일: 2026-12-28

---

## 기술 선정 원칙

- 개인 프로젝트의 개발 생산성과 유지보수성을 우선한다.
- 가능한 한 기존에 익숙한 기술 스택을 재사용한다.
- 프론트엔드와 모바일은 TypeScript를 기본으로 한다.
- 백엔드는 Python을 기본으로 하고 성능 요구사항에 따라 Rust를 고려한다.
- 초기에는 단순한 구조로 시작하고 필요할 때 기술을 추가한다.
- 운영 부담을 줄일 수 있는 관리형 서비스를 우선 검토한다.
- 새로운 의존성은 도입 목적이 명확할 때 추가한다.

---

## 기술 스택 요약

| 영역 | 기본 | 필요시 추가 / 대안 |
|---|---|---|
| 웹 | Next.js, TypeScript, Tailwind CSS, shadcn/ui | — |
| 모바일 | React Native, Expo, TypeScript | — |
| 데스크탑 | 프로젝트별 선택 | Electron / Tauri |
| 백엔드 | FastAPI, Pydantic | SQLModel, Rust, Axum |
| 데이터베이스 | PostgreSQL | pgvector |
| 캐시 | — | Redis |
| BaaS | — | Supabase |
| 테스트 | pytest, Playwright | — |
| 배포 | Vercel, Render | — |
| 개발 도구 | pnpm, uv, Ruff, Biome | ESLint + Prettier |
| 컨테이너 | — | Docker |
| CI/CD | GitHub Actions | — |
| 모니터링 | — | Sentry |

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

## 백엔드

| 기술 | 역할 | 채택 기준 |
|---|---|---|
| FastAPI | API 서버 | 기본 백엔드 |
| Pydantic | 데이터 검증 | FastAPI 사용 시 기본 |
| SQLModel | ORM | ORM이 필요한 경우 |
| Rust + Axum | API 서버 | 성능 및 메모리 사용량이 중요한 경우 |
| SQLx | DB 연동 | Rust에서 SQL을 직접 작성하는 경우 |

### Python (기본)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)

**Next.js 자체 API와 FastAPI는 언제 구분해서 사용하는가?**

| 선택 | 사용하는 경우 |
|---|---|
| Next.js 자체 API | 웹에서만 쓰는 간단한 조회·저장 / 폼 처리 / API 키를 숨기기 위한 외부 API 중계 |
| FastAPI | 모바일·데스크탑도 같은 API를 사용 / AI·데이터 처리 등 Python 라이브러리 필요 / 실행 시간이 긴 작업 / 비즈니스 로직이 복잡함 |

둘을 함께 쓸 때는 비즈니스 로직과 DB 접근을 FastAPI에 모으고, Next.js API는 요청 중계만 맡긴다.

### Rust (선택)

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)

FastAPI로 먼저 만들고, 성능이나 메모리 사용량이 실제로 문제가 되는 부분에만 사용한다.

---

## 데이터 및 인프라

### Database

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

- **PostgreSQL**: 기본 데이터베이스
- **pgvector**: 벡터 검색이 필요할 때 추가하는 PostgreSQL 확장

**PostgreSQL과 Supabase는 어떻게 조합하는가?**

PostgreSQL은 데이터베이스 자체이고, Supabase는 그 PostgreSQL에 인증·스토리지 등을 붙여 제공하는 관리형 서비스다.
둘 중 하나를 고르는 관계가 아니므로, Supabase를 쓰면 별도의 PostgreSQL을 두지 않고 Supabase 안의 PostgreSQL을 사용한다.

| 상황 | 구성 |
|---|---|
| DB만 필요 | FastAPI + 관리형 PostgreSQL (Render Postgres 등) |
| 인증·스토리지도 필요하고 서버 로직은 단순함 | Supabase 단독 |
| 인증·스토리지도 필요하고 서버 로직이 복잡함 | FastAPI + Supabase (FastAPI가 Supabase의 PostgreSQL에 접속) |


### Cache / Queue

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

Redis: 캐시 / 세션 / Queue / Rate Limiting

**Redis는 어떤 시점에 도입하는가?**

처음부터 넣지 않고, 아래 중 하나가 실제로 필요해졌을 때 도입한다.

- **캐시**: 쿼리와 인덱스를 개선한 뒤에도 같은 조회나 외부 API 호출이 반복되어 느릴 때
- **세션 / Rate Limiting**: 서버가 여러 대로 늘어나 상태를 공유해야 할 때
- **Queue**: 메일 발송, 파일 변환, AI 호출처럼 요청과 분리해 실행하고 실패 시 재시도할 작업이 생겼을 때

### BaaS

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)

Supabase: PostgreSQL + Auth + Storage ...

**Supabase만으로 개발하는 경우는 언제인가?**

아래를 모두 만족하면 별도 백엔드 없이 Next.js / Expo에서 Supabase를 직접 사용한다.

- 기능 대부분이 로그인, 데이터 조회·저장, 파일 업로드다.
- 접근 권한을 "본인 데이터만 수정 가능"처럼 RLS 정책으로 표현할 수 있다.
- Python 라이브러리나 오래 걸리는 작업이 필요 없다.

클라이언트가 DB에 직접 접근하는 구조이므로 모든 테이블에 RLS를 켠다. 조건을 벗어나면 Supabase는 유지하고 FastAPI를 추가한다.

---

## 개발 도구

### 패키지 관리

![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat&logo=uv&logoColor=white)

- **JS·TS**: pnpm
- **Python**: uv

### Linter / Formatter

![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat&logo=ruff&logoColor=black) ![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat&logo=biome&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat&logo=prettier&logoColor=black)

- **Python**: Ruff
- **JS·TS**: Biome을 기본으로 사용하고, 필요한 규칙이나 플러그인이 Biome에 없을 때만 ESLint + Prettier 사용

---

## 테스트

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)

| 도구 | 용도 |
|---|---|
| pytest | Python 테스트 |
| Playwright | E2E 테스트 |

---

## 배포 및 운영

| 영역 | 서비스 | 용도 | 구분 | 채택 기준 |
|---|---|---|---|---|
| 프론트엔드 배포 | ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white) | Next.js 배포 | 기본 | 웹 프론트엔드가 있는 프로젝트 |
| 백엔드 배포 | ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=white) | FastAPI / Axum 서버 배포 | 기본 | 별도 백엔드 서버가 있는 프로젝트 |
| 컨테이너 | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) | 로컬과 배포 환경을 동일하게 유지 | 선택 | 로컬과 배포 환경 차이로 문제가 생길 때 |
| CI/CD | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) | 린트·테스트·배포 자동화 | 기본 | 모든 프로젝트 |
| 모니터링 | ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat&logo=sentry&logoColor=white) | 오류 수집 및 알림 | 선택 | 실제 사용자가 생겼을 때 |

---

## Git 브랜치 전략

**GitHub Flow**

---

## 기타 사항

| 영역 | 추천 기술 | 구분 | 채택 기준 |
|---|---|---|---|
| JS 패키지 관리 | pnpm | 기본 | 모든 JS·TS 프로젝트 |
| Python 패키지 관리 | uv | 기본 | 모든 Python 프로젝트 |
| Python 린트 / 포맷 | Ruff | 기본 | 모든 Python 프로젝트 |
| JS·TS 린트 / 포맷 | Biome 또는 ESLint + Prettier | 기본: Biome | 필요한 규칙이나 플러그인이 Biome에 없을 때만 ESLint + Prettier |
| DB 마이그레이션 | Alembic | 선택 | SQLModel로 정의한 테이블 구조를 변경 이력과 함께 관리할 때 |
| 프론트엔드 단위 테스트 | Vitest | 선택 | 계산·변환 로직이나 공용 컴포넌트를 E2E 없이 검증할 때 |
| 서버 상태 관리 | TanStack Query | 선택 | 화면에서 서버 데이터를 캐싱하거나 자동으로 갱신해야 할 때 |
| 클라이언트 상태 관리 | Zustand | 선택 | 여러 화면이 같은 상태를 공유할 때 |
| 폼 관리 및 검증 | React Hook Form + Zod | 선택 | 입력 항목이 많거나 검증 규칙이 복잡한 폼이 있을 때 |
| 인증 | Supabase Auth 등 | 선택 | 로그인이 필요할 때 |
| 로컬 개발 환경 | Docker Compose | 선택 | 로컬에서 DB, Redis 등 여러 서비스를 함께 실행할 때 |
| 백그라운드 작업 | Celery 등 | 선택 | 무거운 작업을 별도 프로세스나 서버에서 실행할 때 (가벼운 작업은 FastAPI `BackgroundTasks` 사용) |
