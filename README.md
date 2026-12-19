<div align="center">

# WAIVS

**개발 · 협업 · 프로젝트 관리 · AI 지원을 하나로 묶은 웹 기반 협업 개발 플랫폼**

설치 없이 브라우저에서 코드를 작성·실행하고, 팀원과 같은 파일을 실시간으로 함께 편집하며,<br>
일정·개발일지·설계 문서·최종보고서까지 한 프로젝트 안에서 관리합니다.

<br>

[서비스 바로가기](https://waivss.vercel.app) · [백엔드 저장소](https://github.com/KangMinHo1/IDEBack) · [ERD](./docs/ERD.md) · [API 명세](./docs/API.md)

<br>

<!-- IMG-01 | docs/images/main/hero.png | 대표 화면 (팀 IDE에서 두 명이 동시 편집 중인 화면 또는 프로젝트 대시보드) -->

</div>

<br>

| 항목 | 내용 |
|---|---|
| 프로젝트 유형 | 졸업작품 · 캡스톤 디자인 |
| 개발 기간 | 2026.01 ~ 2026.11 |
| 팀 구성 | 4인 팀 (개발 2인) |
| 서비스 주소 | https://waivss.vercel.app |
| 프론트엔드 저장소 | https://github.com/dlgywn2263/vside-merged (현재 저장소) |
| 백엔드 저장소 | https://github.com/KangMinHo1/IDEBack |

<br>

## 목차

1. [개발 배경 및 목적](#1-개발-배경-및-목적)
2. [주요 기능](#2-주요-기능)
3. [기술 스택](#3-기술-스택)
4. [시스템 아키텍처](#4-시스템-아키텍처)
5. [팀 구성 및 역할](#5-팀-구성-및-역할)
6. [기술적 특징](#6-기술적-특징)
7. [트러블슈팅](#7-트러블슈팅)
8. [프론트엔드 디렉터리 구조](#8-프론트엔드-디렉터리-구조)
9. [설치 및 실행 방법](#9-설치-및-실행-방법)

<br>

## 1. 개발 배경 및 목적

팀 프로젝트를 하는 학생과 주니어 개발자는 코드는 IDE에서, 일정은 협업 툴에서, 설계는 문서 도구에서, 소통은 메신저에서, AI는 별도 브라우저 탭에서 따로 다룹니다. 도구가 나뉠수록 프로젝트 정보가 흩어지고, 개발 환경 구성과 산출물 정리에도 많은 시간이 듭니다.

WAIVS는 이 흐름을 **하나의 프로젝트 공간**으로 모은 웹 기반 협업 개발 플랫폼입니다. 단순한 웹 IDE가 아니라, 프로젝트를 만들고 → 설계하고 → 함께 개발하고 → 진행 상황을 기록하고 → 최종 산출물을 정리하는 전 과정을 지원합니다.

| 기존 개발 환경의 문제 | WAIVS의 해결 방식 |
|---|---|
| 언어·프레임워크마다 로컬 개발 환경을 따로 구성해야 함 | 서버의 **격리된 Docker 컨테이너**에서 8개 언어 · 5개 템플릿을 실행하는 **웹 IDE(AIVS)** |
| 같은 파일을 동시에 수정하면 코드 충돌이 발생 | **Yjs(CRDT)** 기반 실시간 동시 편집, 개인 **샌드박스** |
| 팀원의 미완성 코드 때문에 내 실행이 실패 | 마지막으로 정상 컴파일된 팀원 코드와 내 변경을 조립해 실행하는 **안전 실행** |
| 팀원의 작업 진행 상황을 파악하기 어려움 | 진행률·오늘의 작업·최근 활동을 모은 **대시보드**, 팀원 **접속 현황**, **알림** |
| 일정 관리와 개발 기록이 분리되어 있음 | 일정을 연결해 개발일지를 쓰면 **일정 상태가 함께 갱신**되는 일정–개발일지 연동 |
| 설계 문서와 실제 구현 코드가 따로 놂 | 설계 문서 → **설계 검증** → **Spring·React 코드 자동 생성** |
| 프로젝트 종료 후 산출물 정리에 시간이 많이 듦 | 개발일지·설계 문서를 모은 **자료실**, 기록을 근거로 작성하는 **AI 최종보고서** |
| 개발·관리·소통 도구가 분산되어 있음 | 팀 채팅·음성 채팅·DM·커뮤니티·API 테스터를 **한 서비스 안에** 통합 |

<br>

## 2. 주요 기능

| 분류 | 기능 |
|---|---|
| [개발 환경](#2-1-개발-환경--aivs-웹-ide) | 웹 IDE, 코드 실행·디버깅, 웹 터미널, 파일·폴더 관리, 프로젝트 템플릿 |
| [실시간 협업](#2-2-실시간-협업) | 실시간 동시 편집, 안전 실행, 개인 샌드박스, 팀원 접속 현황, 팀 채팅, 음성 채팅 |
| [AI 개발 지원](#2-3-ai-개발-지원) | AI 코드 어시스트, 설계 AI 초안, AI 최종보고서 |
| [프로젝트 관리](#2-4-프로젝트-관리) | 프로젝트 생성·설정·복제·삭제, 팀원 초대, 대시보드 |
| [프로젝트 진행 관리](#2-5-프로젝트-진행-관리) | 일정 관리(4가지 보기), 담당자·진행률, 개발일지, 일정–개발일지 연동 |
| [설계 및 문서 관리](#2-6-설계-및-문서-관리) | 설계 관리, 설계 검증, 코드 자동 생성, 자료실·PDF 출력 |
| [개발 생산성 도구](#2-7-개발-생산성-도구) | API 테스터(저장·히스토리·자동 탐색), 코드맵, Git 연동 |
| [사용자 소통](#2-8-사용자-소통) | DM, 알림, 커뮤니티 게시판(댓글·좋아요·스크랩·신고) |
| [사용자 및 서비스 관리](#2-9-사용자-및-서비스-관리) | 로그인·회원가입, 마이페이지(활동 히트맵·GitHub 커밋 집계), 관리자·공지 관리 |

<br>

### 2-1. 개발 환경 — AIVS (웹 IDE)

설치 없이 브라우저에서 여러 언어의 코드를 작성하고 실행·디버깅하는 웹 IDE입니다. 개인 모드와 팀 모드를 제공합니다.

<!-- IMG-02 | docs/images/features/ide-team.png | 팀 IDE 전체 화면 (탐색기 · 에디터 · 터미널 · AI/팀 채팅 패널) -->

| 세부 기능 | 설명 |
|---|---|
| 코드 편집 | Monaco Editor 기반 편집기, TypeScript/JavaScript 언어 설정, 파일 확장자별 언어 판별 |
| 코드 실행 · 디버깅 | Java · Python · JavaScript · TypeScript · C · C++ · C# · HTML 실행, 5개 언어 디버깅(Java, Python, JavaScript, C++, HTML) |
| 웹 터미널 · 미리보기 | xterm.js 기반 터미널, 실행 중인 웹 서버 미리보기 |
| 프로젝트 템플릿 | Console · Spring Boot · React · Next.js · Vanilla 템플릿, 생성 전 파일 구조·실행 방법 미리보기 |
| 작업 폴더 관리 | 프로젝트별 작업 폴더 목록·생성·삭제, 이어하기 패널, GitHub 저장소 연결 |
| 레이아웃 | 패널 크기 조절, 좁은 화면에서 패널·액티비티바 자동 접기, IDE 전용 WAIVS 이동 메뉴 |

**핵심 구현 특징**
- 사용자 코드는 백엔드가 `docker-java`로 띄우는 **독립 컨테이너**에서 실행되고, 입출력은 WebSocket으로 실시간 스트리밍됩니다.
- 언어·템플릿·디버거를 **전략 패턴**으로 분리해 새 언어·템플릿을 구현체 추가만으로 지원합니다.
- 프론트엔드는 IDE 상태(열린 파일, 활성 프로젝트·브랜치, 샌드박스 여부)를 **Redux Toolkit**으로 관리합니다.

`Monaco Editor` `xterm.js` `Redux Toolkit` `WebSocket` `Docker`

<br>

### 2-2. 실시간 협업

<!-- IMG-03 | docs/images/features/collab-edit.gif | 두 브라우저에서 같은 파일을 동시에 편집하는 GIF (커서·편집 내용 동기화) -->

| 세부 기능 | 설명 |
|---|---|
| 실시간 동시 편집 | 여러 팀원이 같은 파일을 동시에 편집, 팀원이 편집 중인 줄 표시 |
| 안전 실행 | 내가 고친 파일은 최신 내용, 팀원이 고친 파일은 선택 시에만 최신 · 아니면 **마지막으로 컴파일에 성공한 버전**으로 조립해 실행 |
| 개인 샌드박스 | 팀 공용 파일을 건드리지 않고 내 변경만 따로 실험한 뒤 반영 |
| 접속 현황 | 같은 프로젝트에 접속한 팀원 표시 |
| 팀 채팅 · 음성 채팅 | 프로젝트별 팀 채팅, WebRTC 기반 음성 채팅 |

**핵심 구현 특징**
- **Yjs(CRDT)** 로 충돌 없이 병합하며, 서버는 문서 내용을 해석하지 않고 바이너리 메시지를 중계합니다.
- WebSocket 핸드셰이크 단계에서 JWT와 워크스페이스 멤버십을 검증한 사용자만 편집 방에 입장합니다.
- 채팅·음성 시그널링·접속 현황처럼 구독/브로드캐스트가 필요한 기능은 **STOMP**, 편집 동기화·실행 출력은 순수 **WebSocket**으로 나눴습니다.

`Yjs` `y-websocket` `y-monaco` `STOMP` `WebRTC`

<br>

### 2-3. AI 개발 지원

<!-- IMG-04 | docs/images/features/ai-final-report.png | AI 최종보고서 생성 결과 화면 -->

| 기능 | 설명 |
|---|---|
| AI 코드 어시스트 | IDE 안에서 현재 프로젝트 맥락을 바탕으로 코드 질문·수정 제안 |
| 설계 AI 초안 | 프로젝트 설명으로 요구사항·ERD 등 설계 초안 생성 |
| AI 최종보고서 | 프로젝트의 요구사항·설계·개발일지를 바탕으로 7개 섹션의 최종보고서 초안 생성, 인쇄용 문서로 출력 |

**AI 최종보고서 구현 특징**
- 생성 과정을 **데이터 정리 → 프롬프트 구성 → Gemini 호출 → 결과 검증** 단계로 분리했습니다.
- 요구사항의 기능마다 **개발일지에 실제 구현 근거가 있는지 먼저 판정**한 뒤 프롬프트에 넣어, 계획만 있고 구현되지 않은 기능을 "구현했다"고 쓰는 문제를 줄였습니다.
- 응답을 그대로 쓰지 않고 섹션 구성·잘림·근거 없는 구현 서술 여부를 검사하며, 반복 생성 시 해시 기반 요약 캐시를 사용합니다.

`Gemini API` `Spring Boot`

<br>

### 2-4. 프로젝트 관리

<!-- IMG-05 | docs/images/features/projects.png | 프로젝트 목록 (유형 필터 · 진행률 카드) -->
<!-- IMG-06 | docs/images/features/dashboard.png | 프로젝트 대시보드 (팀원 · 오늘의 작업 · 최근 활동) -->

| 세부 기능 | 설명 |
|---|---|
| 프로젝트 목록 | 개인/팀 유형 필터, 일정 기반 진행률 카드, 수정·복제·삭제·나가기 |
| 프로젝트 생성 | 단일 폼 생성, 팀 프로젝트는 생성 후 입력한 팀원에게 초대 |
| 프로젝트 설정 | 기본 정보 수정, 팀원 확인·이메일 초대, 복제, 삭제를 한 페이지에서 처리 |
| 프로젝트 복제 | 작업 폴더뿐 아니라 팀원·일정·개발일지·설계 데이터까지 복제 |
| 대시보드 | 진행률, 오늘의 작업, 팀원 패널, 이번 달 일정·개발일지 달력, 일정·일지·설계·Git 커밋을 합친 최근 활동, 자료실·최종보고서 바로가기 |
| 프로젝트 전환 | 공통 헤더의 프로젝트 전환 메뉴(검색·유형 탭), 마지막으로 본 프로젝트 유지 |

`Next.js App Router` `TypeScript` `Spring Data JPA`

<br>

### 2-5. 프로젝트 진행 관리

<!-- IMG-07 | docs/images/features/schedule-views.gif | 일정 관리 4가지 보기 전환 (리스트 → 보드 → 캘린더 → 간트) -->
<!-- IMG-08 | docs/images/features/devlog.png | 개발일지 목록 + 상세 패널 -->

**일정 관리**
- 리스트 · 보드 · 캘린더 · 간트 4가지 보기가 같은 데이터와 필터 상태를 공유
- 보드에서 카드를 옮기면 상태 변경, 캘린더·간트에서 막대를 끌면 기간 변경이 바로 저장
- 담당자 지정(프로젝트 구성원으로 제한), 상태·담당자·빠른 필터(오늘 일정, 개발일지 미작성 일정), 기한 지난 일정 구분
- 매일 오전 9시 오늘 일정 알림(Spring 스케줄러)

**개발일지**
- 일지 작성·수정·삭제, 유형 탭, 작성자·기간 필터, 태그·연결 일정 검색
- **일정 연동**: 일정을 연결해 일지를 저장할 때 "변경 안 함 / 진행 중 / 완료"를 고르면 연결된 일정 상태가 함께 변경
- 작성자만 수정·삭제 가능(화면과 서버 양쪽에서 검사), IDE 안에서도 일지 패널로 작성

`PATCH 부분 수정 API` `Spring Scheduler` `Drag & Drop`

<br>

### 2-6. 설계 및 문서 관리

<!-- IMG-09 | docs/images/features/design.png | 설계 관리 작업 공간 (ERD 또는 화면 흐름 탭) -->
<!-- IMG-10 | docs/images/features/archive.png | 자료실 (설계 문서 / 개발일지 탭, PDF 선택 출력) -->

| 기능 | 설명 |
|---|---|
| 설계 관리 | 요구사항, API 명세, ERD(DBML), 화면 흐름을 팀원과 실시간으로 함께 편집 |
| 설계 검증 | 설계 문서의 규칙 위반·누락을 검사하는 설계 닥터 |
| 코드 자동 생성 | 설계 문서로부터 Spring · React 코드 생성 |
| 자료실 | 개발일지·설계 문서·최종보고서 열람, 다이어그램을 SVG로 그려 원하는 문서만 골라 PDF로 출력 |

`React Flow` `Yjs` `Zustand` `SVG`

<br>

### 2-7. 개발 생산성 도구

<!-- IMG-11 | docs/images/features/api-tester.png | API 테스터 (요청 · 응답 시간 · 자동 탐색 목록) -->
<!-- IMG-12 | docs/images/features/codemap.png | 코드맵 다이어그램 -->

**API 테스터**
- HTTP 메서드·헤더·쿼리·본문(JSON, raw, form-urlencoded, multipart 파일) 요청, 응답 시간·상태 표시
- 환경 변수 치환, 응답 검증(assertion), 요청 저장·히스토리
- **API 자동 탐색**: 현재 작업 폴더의 Spring Controller 소스를 읽어 엔드포인트 목록을 추출
- IDE에서 실행 중인 서버 주소 자동 연결, 백엔드 프록시를 통한 CORS 우회 + **SSRF 방어**

**코드맵** — Java · Spring Boot · Python · React 분석기로 클래스·의존 관계를 분석하고 AI 요약을 붙여 다이어그램으로 표시

**Git 연동** — 브랜치별 작업 폴더(`git worktree`)로 여러 브랜치를 동시에 열고 실행, 커밋 히스토리·충돌 해결, GitHub OAuth 연동 Push·Pull

`React Flow` `JavaParser` `JGit / Git CLI` `GitHub OAuth`

<br>

### 2-8. 사용자 소통

<!-- IMG-13 | docs/images/features/messages.png | 메시지 페이지 (받은 편지함 + DM 스레드) -->
<!-- IMG-14 | docs/images/features/community.png | 커뮤니티 게시글 상세 (댓글 · 좋아요 · 스크랩) -->

| 기능 | 설명 |
|---|---|
| DM | 1:1 대화 목록·스레드, 안 읽은 수, 읽음 처리, 게시글 작성자에게 바로 DM, 메시지 페이지에서 팀 채팅 조회 |
| 알림 | 일정·채팅·Git 커밋/푸시·게시판·개발일지·초대·시스템 알림, 헤더 알림 드롭다운, 알림 페이지(기간 필터) |
| 커뮤니티 | 게시글 목록·검색·작성, HOT 게시글, 공지, 댓글, 게시글/댓글 좋아요, 스크랩, 신고 |

`STOMP` `Spring Data JPA` `QueryDSL`

<br>

### 2-9. 사용자 및 서비스 관리

<!-- IMG-15 | docs/images/features/mypage.png | 마이페이지 (활동 히트맵 · 최근 활동) -->

| 기능 | 설명 |
|---|---|
| 로그인 · 회원가입 | 입력 검증, JWT 인증(Access 15분 + Refresh 14일 쿠키), USER/ADMIN 권한에 따른 이동 분기 |
| 마이페이지 | 서비스 활동 + GitHub 커밋을 합친 **활동 히트맵**, 최근 활동, 내 프로젝트·자료, 게시판 활동, 계정 설정, GitHub 계정 연결 |
| 관리자 | 관리자 전용 레이아웃·접근 제어, **공지 관리(CRUD, 서버 연동)**, 회원·게시글·신고 관리 화면(프론트엔드 화면, 임시 데이터) |

<br>

## 3. 기술 스택

### Frontend

<p>
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square" />
  <img src="https://img.shields.io/badge/Monaco_Editor-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" />
  <img src="https://img.shields.io/badge/Yjs-F7DF1E?style=flat-square" />
</p>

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

### Backend · Database · Infra

<p>
  <img src="https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/JPA_·_QueryDSL-59666C?style=flat-square&logo=hibernate&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
</p>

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

### Collaboration

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" />
</p>

<br>

## 4. 시스템 아키텍처

<!-- IMG-16 (선택) | docs/images/architecture.png | Mermaid 대신 이미지로 쓸 경우의 아키텍처 다이어그램 -->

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

> 데이터 모델과 엔드포인트 목록은 별도 문서로 분리했습니다: [ERD](./docs/ERD.md) · [API 명세](./docs/API.md)

<br>

## 5. 팀 구성 및 역할

| 이름 | 역할 | 담당 |
|---|---|---|
| **강민호**<br>[@KangMinHo1](https://github.com/KangMinHo1) | Frontend · Backend · 배포 | 서비스 전체 기능 설계<br>· 코드 실행 엔진(실행·디버깅·웹 터미널, 템플릿·언어 확장 구조, 안전 실행, 샌드박스)<br>· IDE 에디터·파일 탐색기, 실시간 협업(동시 편집 서버, 핸드셰이크 인증), 팀 채팅, 음성 채팅, 접속 현황<br>· 설계 관리 v2(실시간 편집, ERD·화면 흐름, AI 설계 초안, 설계 닥터, 코드 생성)<br>· 코드맵, 인증(JWT), Git 연동, AI 코드 어시스트, 프로젝트 생성·초대, 게시판 백엔드 초기 구현<br>· AWS EC2 배포, Nginx + Let's Encrypt HTTPS, 실행용 Docker 이미지 |
| **이효주**<br>[@dlgywn2263](https://github.com/dlgywn2263) | Frontend · Backend · UI/UX · 프론트엔드 배포 | 아래 상세 참고 |
| (팀원 이름) | (역할) | (담당) |
| (팀원 이름) | (역할) | (담당) |

<details>
<summary><b>이효주 담당 상세</b></summary>

<br>

**프론트엔드 · 백엔드 구현**
- 프로젝트 관리(목록·설정·수정·복제·삭제·나가기), 대시보드
- 일정 관리, 개발일지(일정 연동), 자료실
- 마이페이지(활동 히트맵, GitHub 커밋 집계, 계정 설정), AI 최종보고서
- API 테스터(프록시·저장·히스토리·자동 탐색) 및 SSRF 방어
- DM 및 알림, 관리자 및 공지 관리

**프론트엔드 구현**
- AIVS 전체 프론트엔드 화면 구성(작업 폴더 페이지, 생성 모달, IDE 레이아웃·반응형, IDE 내부 개발일지 패널)
- 커뮤니티 게시판 전체 UI
- 로그인·회원가입 UI와 프론트엔드 인증 상태 관리·권한 분기
- 랜딩페이지, 공통 헤더·내비게이션, 공통 디자인 시스템, 플랫폼 전체 UI/UX 리디자인
- Vercel 프론트엔드 배포 및 환경 변수 구성

**커뮤니티 백엔드 구현**
- 댓글, 신고, 좋아요, 스크랩, 게시글 작성자에게 DM 보내기

**기타**
- 설계 관리 v1 백엔드·화면 연동 개발, 설계 관리 v2 UI 디자인
- Next.js · React 프로젝트 템플릿(백엔드)
- 초기 프론트엔드 프로젝트 구축, 팀원이 구현한 IDE 에디터 통합
- 프론트엔드 GitHub 저장소·브랜치·PR 관리, 담당 기능 테스트 작성, 시연용 자동 입력 기능

</details>

<br>

## 6. 기술적 특징

### 프로젝트 단위 라우팅과 공통 앱 셸
- 대시보드·일정·설계·개발일지·자료실·AIVS 경로를 `/{기능}/[workspaceId]?mode=personal|team` 규칙으로 통일했습니다.
- 앱 셸이 주소에 따라 헤더 표시 여부를 정하고, 비로그인 사용자는 원래 주소를 `next` 값으로 붙여 로그인으로, 관리자는 `/admin`으로 보냅니다.
- 공통 헤더가 주소에서 프로젝트 ID와 모드를 읽어 메뉴 주소를 만들고, 마지막으로 본 프로젝트를 저장해 화면을 옮겨도 프로젝트 맥락이 유지됩니다.

### UI/UX 재설계와 공통 컴포넌트
- 기능별로 제각각이던 헤더·버튼·여백·상세 패널을 "프로젝트명 › 현재 기능" 헤더 구조와 작업 공간형 레이아웃(목록 + 상세 패널)으로 통일했습니다.
- shadcn/ui 기반 공통 UI 컴포넌트와 프로젝트 전환 메뉴, IDE 패널 크롬 등을 재사용 컴포넌트로 분리했습니다.

### 인증·권한을 서버에서 함께 검사
- 화면에서 버튼을 숨기는 것과 별개로, 백엔드 서비스 계층에서 현재 사용자와 요청 대상의 관계를 검사합니다.
- 일정은 프로젝트 구성원·담당자 소속, 개발일지는 작성자 일치, 공지 API는 ADMIN 권한을 확인합니다.

### API 테스터 SSRF 방어
- CORS 문제를 피하려고 도입한 서버 프록시가 내부 주소 접근 통로가 되지 않도록, 요청 주소를 DNS 해석 후 검사합니다.
- link-local(169.254.x.x), 클라우드 메타데이터 주소, any-local 주소를 차단하고 **리다이렉트 대상도 다시 검증**하며, 단위 테스트로 확인했습니다.
- IDE에서 실행한 사용자 서버를 테스트해야 하므로 loopback·사설 IP 허용 여부는 설정으로 분리했습니다.

### 프로젝트 복제·삭제의 데이터 무결성
- 복제 시 일정 → 개발일지 순으로 복사해 일지가 사본 일정에 다시 연결되도록 하고, 설계 데이터 UUID 충돌을 해결했습니다.
- Git worktree 내부 경로를 사본 위치로 재연결하고, 복제 도중 실패하면 만든 사본 폴더를 정리합니다.
- 삭제 시 설계 데이터 외래 키를 순서대로 정리하고, Windows 읽기 전용 속성 때문에 폴더가 남는 문제를 처리했습니다.

### 동시 요청에 안전한 DM·좋아요 구조
- DM은 정렬한 사용자 쌍에 유니크 제약을 두어 대화방 중복 생성을 막고, JdbcTemplate 구현을 **JPA 엔티티·Repository 구조로 전환**했습니다.
- 새 메시지는 트랜잭션 종료 후 STOMP 개인 채널로 갱신 신호만 보내고 화면이 서버 데이터를 다시 불러오며, 소켓 끊김에 대비해 주기·탭 복귀 시 재조회합니다.
- 좋아요·스크랩은 게시글 행을 잠근 뒤 토글하고 실제 개수를 다시 세어 반환합니다.

### 일정–개발일지 연동
- 일지 저장 시 `NONE / PROGRESS / DONE` 선택에 따라 백엔드가 연결된 일정 상태를 갱신하고, 일정 완료 상태가 대시보드 진행률로 이어집니다.
- 상태·기간처럼 값 하나만 바뀌는 경우는 별도 PATCH API로 분리해 드래그 앤 드롭 시 필요한 값만 전송합니다.

<br>

## 7. 트러블슈팅

<details>
<summary><b>1. 프로젝트 구조 변경 후 화면 이동이 실패하고 프로젝트 정보가 사라짐</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 하나의 프로젝트 안에 여러 작업 폴더를 두는 구조로 바뀐 뒤, 예전 경로를 쓰는 화면에서 이동이 실패하거나 다른 화면에 다녀오면 보던 프로젝트가 사라짐 |
| 원인 | 기능마다 프로젝트를 구분하는 방식과 이동 경로가 따로 만들어져 있었음 |
| 해결 | 주소에 프로젝트 식별자와 모드를 포함하도록 라우팅을 통일하고, 이동을 공통 헤더·프로젝트 전환 메뉴로 모음. 마지막으로 본 프로젝트를 저장하고 옛 주소를 가진 알림은 새 주소로 변환 |
| 결과 | 대시보드·일정·설계·개발일지·자료실·AIVS가 같은 규칙으로 프로젝트 데이터를 조회 |
| 기술 | Next.js App Router, 동적 라우트, localStorage |

</details>

<details>
<summary><b>2. 프로젝트 복제·삭제 시 데이터 참조가 깨짐</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 복제본에서 설계 UUID 충돌, 개발일지가 원본 일정을 가리킴, worktree가 원본 경로를 가리킴. 삭제 시 외래 키 오류, Windows에서 폴더 미삭제 |
| 원인 | DB 행만 고려하고 데이터 간 참조 관계와 파일 시스템·Git 설정 상태를 함께 고려하지 않음 |
| 해결 | 참조 관계 기준으로 복제 순서 재정의, 설계 UUID 충돌 해결과 기존 데이터 마이그레이션 스크립트, `GitWorktreeRelinker`로 경로 재연결, 실패 시 사본 정리, 삭제 순서 정리 |
| 결과 | 사본 프로젝트에서 일정·개발일지·설계를 그대로 이어서 사용 가능 |
| 기술 | Spring Data JPA, 트랜잭션, Git worktree |

</details>

<details>
<summary><b>3. API 프록시가 서버 내부 주소에 접근할 수 있는 문제 (SSRF)</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 브라우저 CORS 제한을 피하려고 만든 프록시로 서버 내부·메타데이터 주소 요청이 가능 |
| 원인 | 요청 대상 주소를 검증하지 않고, 리다이렉트를 그대로 따라감 |
| 해결 | DNS 해석 결과 기준 주소 검증, 메타데이터·link-local 차단, 리다이렉트 대상 재검증, 사설 IP 허용 여부 설정화 |
| 결과 | 차단 규칙을 단위 테스트(`ProxyServiceSsrfTest`)로 확인 |
| 기술 | Spring Boot, HttpClient, JUnit |

</details>

<details>
<summary><b>4. AI 최종보고서가 구현하지 않은 기능까지 "구현했다"고 작성</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 설계·개발일지를 그대로 전달하자 데이터가 많을수록 생성이 오래 걸리고, 요구사항에만 있는 기능도 구현했다고 서술 |
| 원인 | 계획(요구사항·설계)과 실제 기록(개발일지)을 구분하지 않고 AI에 전달 |
| 해결 | 생성 단계를 데이터 정리·프롬프트 구성·AI 호출·결과 검증으로 분리, 기능별 개발일지 근거 판정, 해시 기반 요약 캐시, 응답 검증기 추가, 단계별 소요 시간 기록 |
| 결과 | 근거 없는 구현 서술과 섹션 누락을 검증 단계에서 확인. 생성 시간은 데이터 양과 AI 응답 환경에 따라 달라짐 |
| 기술 | Gemini API, 프롬프트 설계, 응답 검증 |

</details>

<details>
<summary><b>5. 개발 서버에서는 정상인데 Vercel Production 배포가 연속 실패</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 개발일지 이동 주소 함수에 모드 인자를 추가한 뒤 개발 서버에서는 화면이 보였지만 Production 배포가 연속으로 실패 |
| 원인 | 함수를 호출하는 일부 화면을 함께 수정하지 않아 프로덕션 빌드의 타입 검사에서 실패 |
| 해결 | 호출 화면을 모두 찾아 수정 후 재배포, 이후 로컬에서도 프로덕션 빌드로 사전 확인 |
| 결과 | 이후 배포 정상 완료 |
| 기술 | Next.js build, TypeScript, Vercel |

</details>

<details>
<summary><b>6. 시연 시 다른 PC에서 웹 미리보기·터미널이 연결되지 않음</b></summary>

| 항목 | 내용 |
|---|---|
| 문제 | 여러 PC가 같은 서버에 접속하자 localhost 기준으로 만든 웹 미리보기·터미널 연결이 다른 PC에서 실패 |
| 원인 | 연결 주소가 `localhost`로 고정되어 접속자 브라우저 기준으로 해석됨 |
| 해결 | 접속한 호스트 IP 기준으로 연결하도록 변경, 연결 주소를 환경 변수로 분리, 백엔드 CORS·WebSocket 허용 출처 수정 |
| 결과 | LAN 환경의 여러 PC에서 동시 시연 가능 |
| 기술 | 환경 변수(`NEXT_PUBLIC_*`), CORS, WebSocket |

</details>

<br>

## 8. 프론트엔드 디렉터리 구조

```
vside-merged
├── docs/                        # ERD · API 명세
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

<br>

## 9. 설치 및 실행 방법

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
