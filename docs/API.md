# WAIVS API 명세

> 백엔드([IDEBack](https://github.com/KangMinHo1/IDEBack))의 Spring Controller와 WebSocket 설정을 기준으로 정리한 엔드포인트 목록입니다.
> 요청·응답 필드의 상세 스키마는 백엔드 실행 후 springdoc-openapi 문서(`/swagger-ui/index.html`)에서 확인할 수 있습니다.

[← README로 돌아가기](../README.md) · [ERD](./ERD.md)

<br>

## 공통 사항

| 항목 | 내용 |
|---|---|
| Base URL | 로컬 `http://localhost:8080` · 프론트엔드 환경 변수 `NEXT_PUBLIC_API_BASE_URL` |
| 인증 | 로그인 후 받은 Access Token을 `Authorization: Bearer {token}` 헤더로 전달. Access Token 만료(15분) 시 Refresh Token 쿠키(14일)로 `/api/auth/refresh` 호출 |
| 권한 확인 | 서비스 계층에서 현재 사용자와 대상(워크스페이스 구성원, 작성자, ADMIN 여부)의 관계를 검사 |
| 형식 | JSON (파일 업로드는 `multipart/form-data`) |
| 용어 | `workspaceId` = 화면의 "프로젝트"(UUID) · `projectName` = IDE의 "작업 폴더" · `branchName` = Git 브랜치 |

<br>

## 목차

1. [인증 · 사용자](#1-인증--사용자)
2. [프로젝트(워크스페이스)](#2-프로젝트워크스페이스)
3. [일정 · 개발일지](#3-일정--개발일지)
4. [대시보드 · 마이페이지](#4-대시보드--마이페이지)
5. [설계 관리](#5-설계-관리)
6. [자료실 · AI](#6-자료실--ai)
7. [IDE · 파일](#7-ide--파일)
8. [Git · GitHub](#8-git--github)
9. [안전 실행 · 샌드박스 · 동시 편집](#9-안전-실행--샌드박스--동시-편집)
10. [코드맵](#10-코드맵)
11. [API 테스터](#11-api-테스터)
12. [커뮤니티 · 관리자 공지](#12-커뮤니티--관리자-공지)
13. [DM · 채팅 · 알림](#13-dm--채팅--알림)
14. [WebSocket · STOMP](#14-websocket--stomp)

<br>

## 1. 인증 · 사용자

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/api/users` | 회원가입 |
| POST | `/api/auth/login` | 로그인 (Access Token 발급, Refresh Token 쿠키 설정, role 포함) |
| POST | `/api/auth/refresh` | Access Token 재발급 |
| POST | `/api/auth/logout` | 로그아웃 (Refresh Token 폐기) |
| GET | `/api/auth/me` | 토큰 기준 로그인 사용자 확인 |
| GET | `/api/users/me` | 내 정보 조회 |
| PUT | `/api/users/me` | 내 정보 수정 |
| PATCH | `/api/users/me/nickname` | 닉네임 변경 |
| PATCH | `/api/users/me/email` | 이메일 변경 |
| PATCH | `/api/users/me/password` | 비밀번호 변경 |
| DELETE | `/api/users/me` | 회원 탈퇴 |
| GET · PUT · DELETE | `/api/users/{userId}` | 사용자 조회 · 수정 · 삭제 |

<br>

## 2. 프로젝트(워크스페이스)

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/workspaces` · `/api/workspaces/me` | 내가 속한 프로젝트 목록 |
| POST | `/api/workspaces` | 프로젝트 생성 (개인 / 팀) |
| PATCH | `/api/workspaces/{workspaceId}` | 프로젝트 정보 수정 |
| POST | `/api/workspaces/{workspaceId}/duplicate` | 프로젝트 복제 (작업 폴더 · 팀원 · 일정 · 개발일지 · 설계 데이터) |
| DELETE | `/api/workspaces/{workspaceId}` | 프로젝트 삭제 (연관 데이터 · 서버 폴더 정리) |
| DELETE | `/api/workspaces/{workspaceId}/leave` | 프로젝트 나가기 |
| POST | `/api/workspaces/invite` | 팀원 초대 |
| GET | `/api/workspaces/invitations` | 받은 초대 목록 |
| POST | `/api/workspaces/{workspaceId}/accept` · `/reject` | 초대 수락 · 거절 |
| GET | `/api/workspaces/{workspaceId}/members` | 구성원 목록 |
| GET | `/api/projects/workspace/{workspaceId}` | 작업 폴더 목록 |
| DELETE | `/api/projects/{projectId}` | 작업 폴더 삭제 |

<br>

## 3. 일정 · 개발일지

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/workspaces/{workspaceId}/schedules` | 일정 목록 (시작일 · 종료일 조건 선택) |
| POST | `/api/workspaces/{workspaceId}/schedules` | 일정 등록 |
| PUT | `/api/schedules/{scheduleId}` | 일정 수정 |
| PATCH | `/api/schedules/{scheduleId}/status` | 상태만 변경 (보드 드래그) |
| PATCH | `/api/schedules/{scheduleId}/period` | 기간만 변경 (캘린더 · 간트 드래그) |
| DELETE | `/api/schedules/{scheduleId}` | 일정 삭제 |
| GET | `/api/workspaces/{workspaceId}/devlogs` | 개발일지 목록 (`author` 필터) |
| POST | `/api/workspaces/{workspaceId}/devlogs` | 개발일지 작성 (연결 일정 상태 변경 옵션 포함) |
| GET | `/api/devlogs/{devlogId}` | 개발일지 상세 |
| PATCH | `/api/devlogs/{devlogId}` | 개발일지 수정 (작성자만) |
| DELETE | `/api/devlogs/{devlogId}` | 개발일지 삭제 (작성자만) |
| GET | `/api/schedules/{scheduleId}/devlogs` | 일정에 연결된 개발일지 |

<br>

## 4. 대시보드 · 마이페이지

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/users/me/activity/heatmap` | 활동 히트맵 (서비스 활동 + GitHub 커밋 날짜별 집계) |
| GET | `/api/users/me/activity/recent` | 최근 활동 |
| GET | `/api/users/me/community` | 내 게시판 활동 (작성 글 · 댓글 · 스크랩 등) |

> 대시보드는 별도 API 없이 프로젝트 · 일정 · 개발일지 · 설계 · Git 히스토리 API를 조합해 구성합니다.

<br>

## 5. 설계 관리

**설계 문서 (실시간 편집 스냅샷)**

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/workspaces/{workspaceId}/design/doc` | 설계 문서 스냅샷 조회 |
| POST | `/api/workspaces/{workspaceId}/design/doc/seed` | 최초 문서 생성 |
| PUT | `/api/workspaces/{workspaceId}/design/doc/snapshot` | 스냅샷 저장 |
| GET · POST | `/api/workspaces/{workspaceId}/design/doc/checkpoints` | 체크포인트 목록 · 생성 |
| POST | `/api/workspaces/{workspaceId}/design/doc/checkpoints/{checkpointId}/restore` | 체크포인트 복원 |

**검증 · 코드 생성 · AI 초안**

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/api/workspaces/{workspaceId}/design/doctor` | 설계 검증 (규칙 위반 · 누락 검사) |
| GET | `/api/workspaces/{workspaceId}/design/codegen/targets` | 코드 생성 대상 목록 |
| POST | `/api/workspaces/{workspaceId}/design/codegen/preview` | 생성 코드 미리보기 |
| POST | `/api/workspaces/{workspaceId}/design/codegen/apply` | 생성 코드를 작업 폴더에 적용 |
| POST | `/api/workspaces/{workspaceId}/design/ai/skeleton` · `/detail` | AI 설계 초안 (골격 · 상세) |
| POST · GET · DELETE | `/api/workspaces/{workspaceId}/design/ai/draft-job` | AI 초안 비동기 작업 시작 · 조회 · 폐기 |
| GET | `/api/design/ai/status` | AI 설계 기능 사용 가능 여부 |

**요구사항 · API 명세 · 다이어그램 (1차 설계 데이터)**

| Method | Endpoint | 설명 |
|---|---|---|
| GET · POST | `/api/workspaces/{workspaceId}/design/requirements` | 요구사항 목록 · 등록 |
| PATCH · DELETE | `/api/workspaces/{workspaceId}/design/requirements/{requirementId}` | 요구사항 수정 · 삭제 |
| GET · POST | `/api/workspaces/{workspaceId}/design/apis` | API 명세 목록 · 등록 |
| PATCH · DELETE | `/api/workspaces/{workspaceId}/design/apis/{apiSpecId}` | API 명세 수정 · 삭제 |
| GET · PUT | `/api/workspaces/{workspaceId}/design/document` | ERD · 화면 흐름 다이어그램 조회 · 저장 |

<br>

## 6. 자료실 · AI

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/api/workspaces/{workspaceId}/archive/final-report/draft` | AI 최종보고서 초안 생성 (설계 · 개발일지 근거 기반, Gemini) |
| POST | `/api/ai/assist` | IDE AI 코드 어시스트 |
| POST | `/api/ai/autocomplete` | AI 코드 자동 완성 |

> 자료실 화면은 개발일지 · 설계 · 최종보고서 API를 조합해 구성하며, PDF 출력은 브라우저 인쇄 기능을 사용합니다.

<br>

## 7. IDE · 파일

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/workspaces/{workspaceId}/projects` | IDE 탐색기 루트 (작업 폴더 목록) |
| GET | `/api/workspaces/{workspaceId}/files` | 작업 폴더 · 브랜치의 파일 트리 |
| GET | `/api/workspaces/{workspaceId}/file` | 파일 내용 조회 |
| POST | `/api/workspaces/project` | 작업 폴더 생성 (언어 · 템플릿 · Git URL) |
| POST | `/api/workspaces/files` | 파일 · 폴더 생성 |
| POST | `/api/workspaces/save` | 파일 저장 |
| PUT | `/api/workspaces/files/rename` | 이름 변경 |
| DELETE | `/api/workspaces/files` | 파일 · 폴더 삭제 |
| POST | `/api/workspaces/build` | 빌드 |
| GET · POST · DELETE | `/api/system/roots` · `/api/system/folders` | 서버 폴더 선택 다이얼로그 |
| POST | `/api/files/upload` | 파일 업로드 (게시글 첨부) |

<br>

## 8. Git · GitHub

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/git/{workspaceId}/{projectName}/branches` | 브랜치 목록 |
| POST · DELETE | `/api/git/branches` | 브랜치 생성 (worktree) · 삭제 |
| POST | `/api/git/branches/merge` | 브랜치 병합 |
| GET | `/api/git/{workspaceId}/{projectName}/status` | 변경 상태 (staged · unstaged · conflicted) |
| POST | `/api/git/stage` · `/api/git/unstage` | 스테이징 · 해제 |
| POST | `/api/git/commit` | 커밋 |
| GET | `/api/git/{workspaceId}/{projectName}/history` | 커밋 히스토리 |
| POST | `/api/git/reset` · `/api/git/checkout-commit` | 커밋 리셋 · 체크아웃 |
| POST | `/api/git/merge` · `/merge/start` · `/merge/abort` | 병합 · 커밋 기준 병합 · 병합 취소 |
| POST | `/api/git/fetch` · `/push` · `/pull` | 원격 저장소 동기화 (GitHub OAuth 토큰 사용) |
| POST | `/api/git/project/git-url` | 원격 저장소 연결 |
| POST | `/api/github/link` | GitHub 계정 연결 (OAuth) |
| GET | `/api/github/status` | GitHub 연결 상태 |
| DELETE | `/api/github/link` | GitHub 연결 해제 |

<br>

## 9. 안전 실행 · 샌드박스 · 동시 편집

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/safe-run/status` | 파일별 작성자 상태 · 마지막 정상 컴파일 버전 |
| POST | `/api/sandbox/enable` · `/disable` | 샌드박스 켜기 · 끄기 |
| GET | `/api/sandbox/state` | 샌드박스 상태 (수정 파일 · 팀 변경 여부) |
| POST | `/api/sandbox/files/fork` | 팀 파일을 샌드박스로 가져와 수정 시작 |
| GET · PUT · DELETE | `/api/sandbox/file` | 샌드박스 파일 조회 · 저장 · 삭제 |
| POST | `/api/sandbox/merge` · `/pull` · `/resolve` | 반영 판정(3-way) · 팀 변경 가져오기 · 충돌 해결 완료 |
| POST | `/api/sandbox/apply-direct` · `/applied` · `/discard` | 서버 직접 반영 · 반영 완료 처리 · 버리기 |
| GET | `/api/collab/rooms/doc` | 동시 편집 방의 문서 상태 조회 |
| POST | `/api/collab/rooms/doc/seed` | 방의 최초 문서 생성 |
| PUT | `/api/collab/rooms/doc/snapshot` | 방 문서 스냅샷 저장 |

<br>

## 10. 코드맵

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/api/codemap/analyze` | 프로젝트 구조 분석 (클래스 · 의존 관계) |
| GET | `/api/codemap/summary` | 파일 AI 요약 |
| POST | `/api/codemap/components` | 컴포넌트 추가 |
| POST · DELETE | `/api/codemap/relations` | 관계 추가 · 삭제 |
| POST | `/api/codemap/generate` | 다이어그램에서 코드 생성 |

<br>

## 11. API 테스터

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/api/proxy` | 대상 API로 요청 전달 (SSRF 검증, 응답 시간 측정) |
| GET | `/api/api-tester/workspaces/{workspaceId}/endpoints` | 작업 폴더의 Spring Controller에서 엔드포인트 자동 탐색 |
| POST · GET | `/api/test` | 요청 저장 · 저장 목록 |
| DELETE | `/api/test/{id}` | 저장 요청 삭제 |
| POST · GET | `/api/history` | 실행 기록 저장 · 조회 |

<br>

## 12. 커뮤니티 · 관리자 공지

| Method | Endpoint | 설명 |
|---|---|---|
| GET · POST | `/api/posts` | 게시글 목록(검색) · 작성 |
| GET · PUT · DELETE | `/api/posts/{postId}` | 게시글 상세 · 수정 · 삭제 |
| GET · POST | `/api/posts/{postId}/comments` | 댓글 목록 · 작성 |
| PUT · DELETE | `/api/posts/{postId}/comments/{commentId}` | 댓글 수정 · 삭제 |
| POST | `/api/posts/{postId}/like` · `/scrap` | 게시글 좋아요 · 스크랩 토글 |
| GET | `/api/posts/{postId}/comments/interactions` | 댓글별 좋아요 · 신고 상태 |
| POST | `/api/posts/{postId}/comments/{commentId}/like` | 댓글 좋아요 토글 |
| POST | `/api/posts/{postId}/reports` | 게시글 신고 |
| POST | `/api/posts/{postId}/comments/{commentId}/reports` | 댓글 신고 |
| GET · POST | `/api/admin/notices` | 공지 목록 · 작성 (ADMIN) |
| GET · PUT · DELETE | `/api/admin/notices/{postId}` | 공지 상세 · 수정 · 삭제 (ADMIN) |

<br>

## 13. DM · 채팅 · 알림

| Method | Endpoint | 설명 |
|---|---|---|
| GET · POST | `/api/messages/conversations` | 대화 목록 · 대화 시작 (게시글에서 시작 가능) |
| GET | `/api/messages/conversations/{id}` | 대화 상세 |
| GET · POST | `/api/messages/conversations/{id}/messages` | 메시지 조회 · 전송 |
| POST | `/api/messages/conversations/{id}/read` | 읽음 처리 |
| GET | `/api/messages/unread` | 안 읽은 메시지 수 |
| GET | `/api/workspaces/{workspaceId}/chat` | 팀 채팅 기록 |
| GET | `/api/notifications` | 알림 목록 |
| GET | `/api/notifications/unread-count` | 안 읽은 알림 수 |
| PATCH | `/api/notifications/{notificationId}/read` | 알림 읽음 |
| PATCH | `/api/notifications/read-all` | 모두 읽음 |
| DELETE | `/api/notifications/{notificationId}` | 알림 삭제 |

<br>

## 14. WebSocket · STOMP

**WebSocket** (프론트엔드 환경 변수 `NEXT_PUBLIC_WS_BASE_URL`)

| Endpoint | 용도 |
|---|---|
| `/ws/run` | 코드 실행 입출력 스트리밍 (팀 모드는 안전 실행 정보 포함) |
| `/ws/debug` | 디버그 세션 |
| `/ws/terminal` | 웹 터미널 |
| `/ws/collab?room={workspaceId}:{project}:{branch}:{file}` | 동시 편집 (Yjs 바이너리 중계, 핸드셰이크 시 JWT · 멤버십 검증) |
| `/ws/workspace-events?room=...` | 파일 트리 변경 · 브랜치 변경 · 안전 실행 상태 알림 |

**STOMP** (메시지 브로커 `/topic`, `/queue` · 애플리케이션 prefix `/app`)

| 연결 Endpoint | 발행 | 용도 |
|---|---|---|
| `/ws/chat` | `/app/chat.sendMessage` | 팀 채팅 |
| `/ws/webrtc` | `/app/webrtc/{workspaceId}` | 음성 채팅 시그널링 (Offer · Answer · ICE) |
| `/ws/presence` | `/app/presence/{workspaceId}` | 팀원 접속 현황 |
| `/ws/messages` | 구독 `/user/queue/dm` | DM 갱신 신호 (수신 시 화면이 REST로 재조회) |
