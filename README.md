<div align="center">

<!-- IMG-00 | docs/images/logo/waivs-logo.png | WAIVS 로고: 준비되면 <img src="docs/images/logo/waivs-logo.png" width="120" alt="WAIVS" /> 로 교체 -->

# WAIVS

**AI 기반 웹 협업 개발 플랫폼**

개발부터 협업, 프로젝트 관리, 최종 산출물까지 하나의 환경에서.

<br>

[**서비스 바로가기**](https://waivss.vercel.app) &nbsp;|&nbsp;
[백엔드 저장소](https://github.com/KangMinHo1/IDEBack) &nbsp;|&nbsp;
[기능 상세](./docs/FEATURES.md) &nbsp;|&nbsp;
[기술 문서](./docs/TECHNICAL.md) &nbsp;|&nbsp;
[ERD](./docs/ERD.md) &nbsp;|&nbsp;
[API 명세](./docs/API.md)

<br>

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />

<br><br>

<!-- IMG-01 | docs/images/main/hero.png | 대표 화면: 서비스 전체 특징이 드러나는 실제 화면 (프로젝트 대시보드 권장). 준비되면 <img src="docs/images/main/hero.png" width="100%" alt="WAIVS 대표 화면" /> -->

</div>

<br>

| 프로젝트 유형 | 개발 기간 | 팀 구성 | 서비스 주소 |
|:---:|:---:|:---:|:---:|
| 졸업작품 · 캡스톤 디자인 | 2026.01 ~ 2026.11 | 4인 팀 (개발 2인) | https://waivss.vercel.app |

<br>

## 목차

- [프로젝트 소개](#프로젝트-소개)
- [팀 구성 및 역할](#팀-구성-및-역할)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [시스템 아키텍처](#시스템-아키텍처)
- [기술적 특징 · 트러블슈팅](#기술적-특징--트러블슈팅)
- [디렉터리 구조](#디렉터리-구조)
- [설치 및 실행](#설치-및-실행)
- [문서](#문서)

<br>

## 프로젝트 소개

팀 프로젝트를 하면 코드는 IDE, 일정은 협업 툴, 설계는 문서 도구, 소통은 메신저, AI는 별도 탭에서 따로 다룹니다. 도구가 나뉠수록 정보가 흩어지고, 개발 환경 구성과 산출물 정리에도 시간이 듭니다.

**WAIVS는 프로젝트 생성 → 설계 → 함께 개발 → 진행 기록 → 최종 산출물 정리까지를 하나의 프로젝트 공간에서 지원하는 웹 기반 협업 개발 플랫폼입니다.**

| 기존의 문제 | WAIVS의 해결 |
|---|---|
| 언어마다 로컬 개발 환경 구성 | 서버의 격리된 Docker 컨테이너에서 8개 언어 · 5개 템플릿 실행 |
| 동시 수정 시 코드 충돌, 팀원의 미완성 코드로 실행 실패 | Yjs 실시간 동시 편집 · 안전 실행 · 개인 샌드박스 |
| 팀원 진행 상황 파악이 어려움 | 대시보드 · 접속 현황 · 알림 |
| 일정 관리와 개발 기록의 분리 | 일정을 연결해 개발일지를 쓰면 일정 상태가 함께 갱신 |
| 설계 문서와 구현 코드의 불일치 | 설계 검증 → Spring · React 코드 자동 생성 |
| 산출물 정리 부담, 도구 분산 | 자료실 · AI 최종보고서, 채팅 · 음성 · DM · 커뮤니티 · API 테스터 통합 |

<br>

## 팀 구성 및 역할

<table>
  <tr>
    <td width="110" align="center" valign="top">
      <a href="https://github.com/dlgywn2263"><img src="https://github.com/dlgywn2263.png?size=160" width="80" /></a>
    </td>
    <td valign="top">
      <b>이효주</b> · <a href="https://github.com/dlgywn2263">@dlgywn2263</a><br>
      <sub>Frontend · Backend · UI/UX · 프론트엔드 배포</sub><br><br>
      <b>프로젝트 관리 · 협업</b> <sub>(FE·BE)</sub><br>
      프로젝트 관리(목록·설정·수정·복제·삭제·나가기), 대시보드, 일정 관리, 개발일지(일정 연동), 자료실, DM 및 알림<br><br>
      <b>AI · 개발 지원</b><br>
      AI 최종보고서 <sub>(FE·BE)</sub>, API 테스터(프록시·저장·히스토리·자동 탐색) 및 SSRF 방어 <sub>(FE·BE)</sub>, Next.js · React 프로젝트 템플릿 <sub>(BE)</sub>,
      AIVS 프론트엔드 화면(작업 폴더 페이지, 생성 모달, IDE 레이아웃·반응형, IDE 내부 개발일지 패널) <sub>(FE)</sub><br><br>
      <b>서비스 · 사용자 관리</b><br>
      마이페이지(활동 히트맵, GitHub 커밋 집계, 계정 설정) <sub>(FE·BE)</sub>, 관리자 및 공지 관리 <sub>(FE·BE)</sub>,
      커뮤니티 게시판 전체 UI <sub>(FE)</sub> · 댓글 · 신고 · 좋아요 · 스크랩 · 게시글 작성자에게 DM 보내기 <sub>(BE)</sub>,
      로그인·회원가입 UI와 프론트엔드 인증 상태 관리·권한 분기 <sub>(FE)</sub><br><br>
      <b>프론트엔드 플랫폼 · 협업</b><br>
      랜딩페이지, 공통 헤더·내비게이션, 공통 디자인 시스템, 플랫폼 전체 UI/UX 리디자인, 설계 관리 v2 UI 디자인,
      설계 관리 v1 백엔드·화면 연동, 초기 프론트엔드 프로젝트 구축, 팀원이 구현한 IDE 에디터 통합,
      프론트엔드 GitHub 저장소·브랜치·PR 관리, 담당 기능 테스트 작성, 시연용 자동 입력 기능, Vercel 프론트엔드 배포 및 환경 변수 구성
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="top">
      <a href="https://github.com/KangMinHo1"><img src="https://github.com/KangMinHo1.png?size=160" width="80" /></a>
    </td>
    <td valign="top">
      <b>강민호</b> · <a href="https://github.com/KangMinHo1">@KangMinHo1</a><br>
      <sub>Frontend · Backend · 배포</sub><br><br>
      <b>개발 환경 · 실행 엔진</b><br>
      코드 실행 엔진(실행·디버깅·웹 터미널, 템플릿·언어 확장 구조), 안전 실행, 샌드박스, 실행용 Docker 이미지<br><br>
      <b>실시간 협업</b><br>
      IDE 에디터·파일 탐색기, 동시 편집 서버·핸드셰이크 인증, 팀 채팅, 음성 채팅, 접속 현황<br><br>
      <b>설계 · 개발 자동화</b><br>
      설계 관리 v2(실시간 편집, ERD·화면 흐름, AI 설계 초안, 설계 닥터, 코드 생성), 코드맵, Git 연동, AI 코드 어시스트<br><br>
      <b>기능 설계 · 인증 · 인프라</b><br>
      서비스 전체 기능 설계, 인증(JWT), 프로젝트 생성·초대, 게시판 백엔드 초기 구현, AWS EC2 배포, Nginx + Let's Encrypt HTTPS
    </td>
  </tr>
  <tr>
    <td width="110" align="center" valign="top">-</td>
    <td valign="top"><b>(팀원 이름)</b><br><sub>(역할)</sub><br><br>(담당)</td>
  </tr>
  <tr>
    <td width="110" align="center" valign="top">-</td>
    <td valign="top"><b>(팀원 이름)</b><br><sub>(역할)</sub><br><br>(담당)</td>
  </tr>
</table>

<br>

## 주요 기능

> 각 기능의 세부 동작은 [기능 상세 문서](./docs/FEATURES.md)에 정리했습니다.

### 개발 환경 · 실시간 협업 — AIVS (웹 IDE)

<!-- IMG-02 | docs/images/features/ide-team.png | 팀 IDE 전체 화면 (탐색기 · 에디터 · 터미널 · AI/팀 채팅 패널) -->
<!-- IMG-03 | docs/images/features/collab-edit.gif | 실시간 협업 GIF: 두 브라우저에서 같은 파일 동시 편집 (10초 내외) -->

- **8개 언어 실행 · 5개 언어 디버깅 · 웹 터미널** — 사용자 코드는 서버의 독립 Docker 컨테이너에서 실행
- **실시간 동시 편집** — Yjs(CRDT) 기반, 팀원이 편집 중인 줄 표시
- **안전 실행 · 개인 샌드박스** — 팀원의 미완성 코드는 마지막 정상 컴파일 버전으로 조립해 실행, 내 변경만 따로 실험 후 반영
- **팀 채팅 · 음성 채팅(WebRTC) · 접속 현황**, 5종 프로젝트 템플릿, 좁은 화면 패널 자동 접기

### AI 개발 지원

<!-- IMG-04 | docs/images/features/ai-final-report.png | AI 최종보고서 생성 결과 (섹션 구성이 보이도록) -->

- **AI 코드 어시스트** — IDE 안에서 프로젝트 맥락 기반 코드 질문 · 수정 제안
- **설계 AI 초안** — 프로젝트 설명으로 요구사항 · ERD 초안 생성
- **AI 최종보고서** — 요구사항 · 설계 · 개발일지를 근거로 7개 섹션 보고서 초안 생성, 개발일지에 근거가 있는 기능만 "구현"으로 서술하도록 검증

### 프로젝트 관리 · 진행 관리

<!-- IMG-05 | docs/images/features/projects.png | 프로젝트 목록 (유형 필터 · 진행률 카드) -->
<!-- IMG-06 | docs/images/features/dashboard.png | 프로젝트 대시보드 (진행률 · 오늘의 작업 · 최근 활동) -->
<!-- IMG-07 | docs/images/features/schedule-board.png | 일정 관리 보드 보기 (상태별 카드 · 담당자) -->
<!-- IMG-08 | docs/images/features/devlog.png | 개발일지 목록 + 상세 패널 (연결 일정 표시) -->

- **프로젝트** — 개인/팀 프로젝트 생성 · 팀원 초대, 설정 페이지에서 수정 · 복제 · 삭제 · 나가기
- **대시보드** — 진행률, 오늘의 작업, 팀원, 이번 달 달력, 일정 · 일지 · 설계 · Git 커밋을 합친 최근 활동
- **일정 관리** — 리스트 · 보드 · 캘린더 · 간트 4가지 보기, 드래그로 상태 · 기간 변경, 담당자 · 필터, 오늘 일정 알림
- **개발일지** — 일정을 연결해 작성하면 일정 상태가 함께 변경, 작성자만 수정 · 삭제, IDE 안에서도 작성

### 설계 · 문서 관리

<!-- IMG-09 | docs/images/features/design.png | 설계 관리 (ERD 또는 화면 흐름 탭) -->
<!-- IMG-10 | docs/images/features/archive.png | 자료실 (설계 문서 탭 + PDF 선택 출력) -->

- **설계 관리** — 요구사항 · API 명세 · ERD(DBML) · 화면 흐름을 팀원과 실시간 공동 편집
- **설계 검증 · 코드 자동 생성** — 설계 닥터로 규칙 위반 · 누락 검사, Spring · React 코드 생성
- **자료실** — 개발일지 · 설계 문서 · 최종보고서 열람, 원하는 문서만 골라 PDF 출력

### 개발 생산성 도구

<!-- IMG-11 | docs/images/features/api-tester.png | API 테스터 (요청 · 응답 시간 · 자동 탐색 목록) -->
<!-- IMG-12 | docs/images/features/codemap.png | 코드맵 다이어그램 -->

- **API 테스터** — 요청 저장 · 히스토리 · 응답 검증, 작업 폴더의 Spring Controller에서 **엔드포인트 자동 탐색**, 서버 프록시 + SSRF 방어
- **코드맵** — 클래스 · 의존 관계를 분석해 AI 요약과 함께 다이어그램으로 표시
- **Git 연동** — 브랜치별 작업 폴더(worktree), 커밋 히스토리 · 충돌 해결, GitHub OAuth Push · Pull

### 소통 · 사용자 · 서비스 관리

<!-- IMG-13 | docs/images/features/messages.png | 메시지 페이지 (받은 편지함 + DM 스레드) -->
<!-- IMG-15 | docs/images/features/mypage.png | 마이페이지 활동 히트맵 -->

- **DM · 알림** — 1:1 대화, 게시글 작성자에게 바로 DM, 9가지 유형 알림 · 헤더 알림 드롭다운
- **커뮤니티** — 게시글 검색 · HOT · 공지, 댓글, 게시글/댓글 좋아요, 스크랩, 신고
- **로그인 · 마이페이지** — JWT 인증, USER/ADMIN 분기, 서비스 활동 + GitHub 커밋을 합친 활동 히트맵, 계정 설정
- **관리자** — 관리자 전용 접근 제어, 공지 관리

### 구현 상태

| 구분 | 범위 |
|---|---|
| **서버 연동 완료** | 위에 소개한 전체 기능 (관리자 영역은 접근 제어 · 공지 관리) |
| **UI만 구현** | 관리자 **회원 관리 · 게시글 관리 · 신고 관리** 화면 — 프론트엔드 화면만 있고 코드 내 임시 데이터로 동작 (관리용 API 미연동). 사용자가 접수한 게시글 · 댓글 신고는 서버에 저장됨 |

<br>

## 기술 스택

| 분야 | 핵심 기술 |
|---|---|
| **Frontend** | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui |
| **상태 · 통신** | Redux Toolkit · Zustand · React Context · Fetch 공통 API 클라이언트 · STOMP · WebSocket |
| **에디터 · 협업** | Monaco Editor · xterm.js · Yjs (y-websocket · y-monaco) · WebRTC · React Flow |
| **Backend** | Java 17 · Spring Boot 3.3 · Spring Security · JWT · Spring Data JPA · QueryDSL |
| **Database** | MySQL |
| **Infra** | AWS EC2 · Nginx · Let's Encrypt · Docker (코드 실행) · Vercel (프론트엔드) |
| **External** | Gemini API · GitHub OAuth / API |
| **협업 도구** | Git · GitHub · IntelliJ IDEA · VS Code |

<details>
<summary><b>라이브러리별 사용 목적 보기</b></summary>

<br>

**Frontend**

| 분류 | 기술 | 프로젝트에서의 용도 |
|---|---|---|
| 프레임워크 | Next.js 16.1 (App Router), React 19.2 | 기능별 라우트 구성, `[workspaceId]` 동적 라우트로 프로젝트 단위 화면 구성 |
| 언어 | TypeScript, JavaScript | 신규 화면은 TypeScript, IDE 일부 모듈은 JavaScript |
| 스타일 · UI | Tailwind CSS 4, shadcn/ui(Radix UI), lucide-react, framer-motion | 공통 UI 컴포넌트(Button, Dialog, Tabs 등), 아이콘, 랜딩 애니메이션 |
| 상태 관리 | Redux Toolkit, Zustand, React Context | IDE 파일 시스템·샌드박스 상태 / 설계 UI·프로젝트 생성 상태 / 인증·메시지 전역 상태 |
| API 통신 | Fetch 기반 공통 API 클라이언트 | 모든 REST 요청의 공통 통로, Access Token 자동 갱신 |
| 실시간 | `@stomp/stompjs`, WebSocket, Yjs · y-websocket · y-monaco, WebRTC | 채팅·접속 현황·음성 시그널링 / 동시 편집 / 음성 채팅 |
| 에디터 · 터미널 | Monaco Editor, `@typescript/ata`, xterm.js | 코드 편집, TS 타입 자동 수집, 웹 터미널 |
| 시각화 | React Flow, react-day-picker, html-to-image | 코드맵·설계 다이어그램, 일정 날짜 선택, 화면 이미지 저장 |

**Backend · Infra**

| 분류 | 기술 | 용도 |
|---|---|---|
| Backend | Java 17, Spring Boot 3.3 | REST API 서버 |
| 인증 | Spring Security, JWT | 서버에 세션을 두지 않는 인증, Refresh Token은 쿠키 |
| 데이터 | Spring Data JPA, QueryDSL, MySQL | 엔티티 중심 개발, 게시판 동적 검색 |
| 실시간 | Spring WebSocket, STOMP | 실행·편집 스트림 / 채팅·접속 현황·음성 시그널링·DM 갱신 |
| 코드 실행 | docker-java | 사용자 코드 실행 컨테이너 생성·입출력 제어 |
| 코드 분석 · Git | JavaParser, JGit, Git CLI(`worktree`) | 코드맵·API 자동 탐색 / 브랜치별 작업 폴더 |
| 문서 | springdoc-openapi | API 문서 |
| Infra | AWS EC2, Nginx, Let's Encrypt, Docker, Vercel | 백엔드 서버·HTTPS / 프론트엔드 배포 |
| External | Gemini API, GitHub OAuth · GitHub API | AI 기능 / 계정 연결·Push·Pull·커밋 집계 |

</details>

<br>

## 시스템 아키텍처

<!-- IMG-16 (선택) | docs/images/architecture.png | Mermaid 대신 이미지로 쓸 경우 -->

```mermaid
flowchart LR
    subgraph Client["사용자 브라우저"]
        FE["Next.js 앱<br/>Monaco · Yjs · STOMP"]
    end

    V["Vercel<br/>Next.js 정적·SSR 배포"] -. 페이지 제공 .-> FE

    FE -->|"REST API (HTTPS)"| N
    FE -->|"WebSocket · STOMP (WSS)"| N
    FE <-->|"WebRTC 음성 (P2P)"| FE2["다른 팀원 브라우저"]

    subgraph EC2["AWS EC2"]
        N["Nginx<br/>TLS 종료 · 리버스 프록시"] --> S["Spring Boot"]
        S --> DB[("MySQL<br/>사용자 · 프로젝트 · 일정 · 일지<br/>설계 · 게시판 · DM · 알림")]
        S --> FS[("서버 파일 시스템<br/>프로젝트 파일 · 브랜치별 worktree")]
        S -->|docker-java| D["Docker Engine"]
        D --> C["사용자 코드 실행 컨테이너"]
    end

    S -->|"AI 어시스트 · 설계 초안 · 최종보고서"| G["Gemini API"]
    S -->|"OAuth · Push/Pull · 커밋 조회"| GH["GitHub"]
```

**통신 방식**

| 방식 | 용도 |
|---|---|
| REST API | 인증, 프로젝트·파일, 일정·개발일지, 설계 문서, 게시판, DM, 알림, API 테스터 프록시, 최종보고서 등 일반 요청 |
| WebSocket | 실행·디버그·터미널 입출력, 동시 편집(Yjs 바이너리), 파일 트리 변경 알림 |
| STOMP over WebSocket | 팀 채팅, 음성 채팅 시그널링, 접속 현황, DM 갱신 신호 |
| WebRTC | 팀원 간 음성 데이터 (STUN/TURN 설정) |

- 사용자 프로젝트 파일은 DB가 아니라 **서버 파일 시스템**에 저장하고, DB에는 사용자·프로젝트 메타데이터와 서비스 데이터를 저장합니다.
- 프론트엔드의 백엔드 주소는 `NEXT_PUBLIC_*` 환경 변수로 분리해 로컬과 배포 환경이 각자의 백엔드에 연결됩니다.
- `main` 브랜치는 Vercel Production, 그 외 브랜치는 Preview로 자동 배포됩니다.

> 데이터 모델과 엔드포인트 목록: [ERD](./docs/ERD.md) · [API 명세](./docs/API.md)

<br>

## 기술적 특징 · 트러블슈팅

> 대표 사례만 요약했습니다. 전체 7개 기술적 특징과 6개 트러블슈팅의 원인 · 해결 과정은 [기술 문서](./docs/TECHNICAL.md)에 있습니다.

**기술적 특징**

| 주제 | 핵심 내용 |
|---|---|
| 프로젝트 단위 라우팅 · 공통 앱 셸 | 모든 기능 경로를 `/{기능}/[workspaceId]?mode=` 규칙으로 통일, 앱 셸이 로그인 · 관리자 리다이렉트를 처리하고 마지막으로 본 프로젝트를 유지 |
| API 테스터 SSRF 방어 | DNS 해석 결과 기준으로 메타데이터 · link-local 주소 차단, 리다이렉트 대상 재검증, 단위 테스트로 확인 |
| 프로젝트 복제 · 삭제 무결성 | 참조 관계 순서대로 복제(일정 → 개발일지), 설계 UUID 충돌 해결, Git worktree 경로 재연결, 실패 시 사본 정리 |
| 동시 요청에 안전한 DM · 좋아요 | 사용자 쌍 · 메시지 번호 유니크 제약, 게시글 행 잠금 후 토글, DM을 JPA 구조로 전환 |

**트러블슈팅**

| 문제 | 원인 → 해결 |
|---|---|
| AI 최종보고서가 구현하지 않은 기능까지 "구현했다"고 서술 | 계획(요구사항 · 설계)과 기록(개발일지)을 구분하지 않음 → 기능별 개발일지 근거 판정 후 프롬프트 구성, 응답 검증기 · 요약 캐시 추가 |
| 개발 서버는 정상인데 Vercel Production 배포 연속 실패 | 함수 인자 변경 후 일부 호출 화면 미수정으로 프로덕션 타입 검사 실패 → 호출부 전체 수정 후 재배포, 배포 전 로컬 프로덕션 빌드 확인 |
| 시연 시 다른 PC에서 웹 미리보기 · 터미널 연결 실패 | `localhost` 고정 주소 → 접속 호스트 기준 연결, 주소를 환경 변수로 분리, 백엔드 CORS · WebSocket 허용 출처 수정 |

<br>

## 디렉터리 구조

<details>
<summary><b>프론트엔드 디렉터리 구조 보기</b></summary>

<br>

```
vside-merged
├── docs/                        # 기능 상세 · 기술 문서 · ERD · API 명세
├── app/                         # Next.js App Router 페이지
│   ├── page.tsx                 # 랜딩페이지
│   ├── app-shell.tsx            # 공통 앱 셸 (헤더 표시·로그인/권한 리다이렉트)
│   ├── auth/                    # 로그인 · 회원가입 · GitHub OAuth 콜백
│   ├── projects/                # 프로젝트 목록
│   ├── (project-wizard)/new/    # 프로젝트 생성
│   ├── dashboard/[workspaceId]/ # 대시보드 · 프로젝트 설정
│   ├── schedules/[workspaceId]/ # 일정 관리
│   ├── devlogs/[workspaceId]/   # 개발일지
│   ├── design/[workspaceId]/    # 설계 관리
│   ├── archive/[workspaceId]/   # 자료실 · AI 최종보고서
│   ├── aivs/[workspaceId]/      # AIVS 작업 폴더
│   ├── (ide)/ide/{personal,team}/  # 개인 · 팀 IDE
│   ├── (ide)/api-test/          # API 테스터
│   ├── community/               # 커뮤니티 게시판
│   ├── messages/                # DM · 팀 채팅
│   ├── notifications/           # 알림
│   ├── my/                      # 마이페이지
│   └── admin/                   # 관리자 (공지 관리 · 회원/게시글/신고 관리 화면)
│
└── src/
    ├── components/              # 기능별 UI 컴포넌트
    │   ├── ide/                 #   에디터 · 탐색기 · 터미널 · Git · 샌드박스 · 음성
    │   ├── design/              #   설계 관리 (ERD · 흐름 · API · 닥터 · 코드 생성)
    │   ├── main-dashboard/      #   대시보드
    │   ├── schedules/ devlogs/ archive/ api-test/ aivs/
    │   ├── community/ messages/ notifications/ mypage/
    │   ├── landing/ layout/     #   랜딩 · 공통 헤더 · 프로젝트 전환
    │   └── ui/                  #   shadcn/ui 공통 컴포넌트
    ├── lib/                     # 기능별 API 모듈과 유틸
    │   ├── api/                 #   공통 API 클라이언트 (토큰 갱신)
    │   ├── auth/                #   인증 클라이언트 · 토큰 저장
    │   ├── ide/                 #   IDE REST · 동시 편집 세션
    │   └── schedules/ devlog/ design/ messages/ notification/ mypage/
    ├── store/                   # Redux Toolkit 슬라이스 · Zustand 스토어
    ├── contexts/                # AuthContext · MessageContext
    ├── hooks/                   # IDE · WebRTC · 접속 현황 · 시연 모드 훅
    └── config/                  # 시연 모드 설정
```

</details>

<br>

## 설치 및 실행

### 필수 환경

| 항목 | 버전 |
|---|---|
| Node.js | 20.9 이상 (Next.js 16 요구 사항) |
| npm | Node.js 포함 버전 |
| 백엔드 | [IDEBack](https://github.com/KangMinHo1/IDEBack) — Java 17, MySQL, Docker 필요 |

### 1) 저장소 Clone 및 의존성 설치

```bash
git clone https://github.com/dlgywn2263/vside-merged.git
cd vside-merged
npm install
```

### 2) 환경 변수 설정

프로젝트 루트에 `.env.local` 파일을 만듭니다. `NEXT_PUBLIC_*` 값은 빌드 시점에 번들에 포함되며 **접속자의 브라우저가 해석**하므로, 다른 PC에서 접속한다면 `localhost` 대신 서버의 IP나 도메인을 적습니다.

```env
# 백엔드 연결 (필수)
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
NEXT_PUBLIC_WS_BASE_URL=ws://localhost:8080

# GitHub OAuth (Git Push/Pull, GitHub 계정 연결 시)
NEXT_PUBLIC_GITHUB_CLIENT_ID=your-github-oauth-client-id

# IDE 웹 미리보기 (선택, 미지정 시 접속 호스트 기준)
NEXT_PUBLIC_PREVIEW_BASE_URL=
NEXT_PUBLIC_PREVIEW_HOST=
NEXT_PUBLIC_PREVIEW_PROTOCOL=

# 음성 채팅 STUN/TURN (선택)
NEXT_PUBLIC_STUN_URLS=
NEXT_PUBLIC_TURN_URLS=
NEXT_PUBLIC_TURN_USERNAME=
NEXT_PUBLIC_TURN_CREDENTIAL=
```

### 3) 백엔드 실행

백엔드 저장소의 안내에 따라 MySQL과 Docker를 준비하고 Spring Boot 서버(기본 `localhost:8080`)를 실행합니다. DB 접속 정보, JWT Secret, Gemini API Key, GitHub OAuth Secret은 백엔드의 환경 변수로 설정합니다.

```bash
cd IDEBack/demo
./gradlew bootRun
```

### 4) 개발 서버 실행

```bash
npm run dev      # http://localhost:3000 (LAN 접속을 위해 0.0.0.0 바인딩)
```

### 5) 프로덕션 빌드

```bash
npm run build
npm run start
```

### 외부 서비스 설정

| 서비스 | 설정 위치 | 용도 |
|---|---|---|
| GitHub OAuth App | 프론트 `NEXT_PUBLIC_GITHUB_CLIENT_ID`, 백엔드 Client Secret · Callback URL | GitHub 계정 연결, Push/Pull |
| Gemini API | 백엔드 환경 변수 | AI 어시스트, 설계 초안, 최종보고서 |
| TURN 서버 (선택) | 프론트 `NEXT_PUBLIC_TURN_*` | NAT 환경의 음성 채팅 연결 |
| Vercel | 프로젝트 환경 변수 | 프론트엔드 배포 (main → Production) |

<br>

## 문서

| 문서 | 내용 |
|---|---|
| [기능 상세](./docs/FEATURES.md) | 9개 분야별 세부 기능 · 구현 특징 · 사용 기술 |
| [기술 문서](./docs/TECHNICAL.md) | 기술적 특징 7개 · 트러블슈팅 6개 (문제 · 원인 · 해결 · 결과) |
| [ERD](./docs/ERD.md) | JPA 엔티티 기준 영역별 ERD · 열거형 값 |
| [API 명세](./docs/API.md) | REST 엔드포인트 · WebSocket · STOMP 목록 |
