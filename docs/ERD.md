# WAIVS ERD

> 백엔드([IDEBack](https://github.com/KangMinHo1/IDEBack))의 JPA 엔티티를 기준으로 작성했습니다. DBMS는 MySQL이며, 테이블은 `ddl-auto: update`로 엔티티에서 생성됩니다.
> 사용자 프로젝트의 소스 파일은 DB가 아니라 서버 파일 시스템에 저장되므로 이 문서에 포함되지 않습니다.

[← README로 돌아가기](../README.md) · [API 명세](./API.md)

<br>

## 목차

1. [사용자 · 프로젝트](#1-사용자--프로젝트)
2. [일정 · 개발일지 · 알림](#2-일정--개발일지--알림)
3. [설계 관리](#3-설계-관리)
4. [커뮤니티](#4-커뮤니티)
5. [메시지 · 채팅 · 음성](#5-메시지--채팅--음성)
6. [IDE 보조 · API 테스터](#6-ide-보조--api-테스터)
7. [열거형 값](#7-열거형-값)

<br>

## 전체 관계 요약

```mermaid
erDiagram
    USERS ||--o{ WORKSPACE : owns
    USERS ||--o{ WORKSPACE_MEMBERS : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBERS : has
    WORKSPACE ||--o{ PROJECT : contains
    WORKSPACE ||--o{ SCHEDULES : has
    WORKSPACE ||--o{ DEVLOGS : has
    SCHEDULES ||--o{ DEVLOGS : "linked by"
    WORKSPACE ||--o| DESIGN_DOC_SNAPSHOTS : has
    WORKSPACE ||--o{ DESIGN_REQUIREMENTS : has
    WORKSPACE ||--o{ DESIGN_API_SPECS : has
    WORKSPACE ||--o{ NOTIFICATIONS : "scoped to"
    USERS ||--o{ NOTIFICATIONS : receives
    POSTS ||--o{ COMMENTS : has
    POSTS ||--o{ POST_LIKES : has
    POSTS ||--o{ POST_SCRAPS : has
    POSTS ||--o{ POST_REPORTS : has
    DM_CONVERSATIONS ||--o{ DM_MESSAGES : has
```

<br>

## 1. 사용자 · 프로젝트

화면의 **"프로젝트"** 는 DB의 `Workspace`이고, IDE의 **"작업 폴더"** 는 `Project`입니다. 워크스페이스의 기본 키는 UUID 문자열입니다.

```mermaid
erDiagram
    USERS {
        bigint id PK
        varchar email UK
        varchar password
        varchar nickname UK
        varchar profile_image_url
        varchar github_access_token
        varchar github_username
        varchar role "USER | ADMIN"
        datetime created_at
    }
    REFRESH_TOKENS {
        bigint id PK
        bigint user_id
        varchar token_hash UK
        datetime expires_at
        boolean revoked
        datetime created_at
        datetime revoked_at
    }
    WORKSPACE {
        varchar uuid PK
        varchar name
        varchar description
        varchar path "서버 폴더 경로"
        bigint owner_id FK
        varchar type "PERSONAL | TEAM"
        datetime updated_at
    }
    WORKSPACE_MEMBERS {
        bigint id PK
        varchar workspace_id FK
        bigint user_id FK
        varchar role "OWNER | MEMBER"
        varchar status "PENDING | ACCEPTED"
    }
    PROJECT {
        bigint id PK
        varchar name "폴더명"
        varchar description
        varchar language
        varchar git_url
        varchar workspace_id FK
        datetime updated_at
    }

    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ WORKSPACE : owns
    WORKSPACE ||--o{ WORKSPACE_MEMBERS : has
    USERS ||--o{ WORKSPACE_MEMBERS : joins
    WORKSPACE ||--o{ PROJECT : contains
```

- `workspace_members`는 `(workspace_id, user_id)` 유니크 제약으로 중복 초대를 막습니다.
- Refresh Token은 원문이 아닌 해시(`token_hash`)로 저장합니다.
- Git 브랜치는 DB에 저장하지 않고, 서버의 git worktree 폴더로만 존재합니다.

<br>

## 2. 일정 · 개발일지 · 알림

```mermaid
erDiagram
    SCHEDULES {
        bigint id PK
        varchar uuid UK
        varchar workspace_uuid FK
        bigint created_by FK
        bigint assignee_user_id FK "nullable"
        varchar title
        text description
        date start_date
        date end_date
        varchar status "TODO | PROGRESS | DONE | DELAYED"
        varchar category
        datetime created_at
        datetime updated_at
        datetime completed_at
    }
    DEVLOGS {
        bigint id PK
        varchar uuid UK
        varchar workspace_uuid FK
        bigint schedule_id FK "nullable"
        bigint created_by FK
        varchar title
        text content
        date worked_date
        varchar category
        datetime created_at
        datetime updated_at
    }
    DEVLOG_TAGS {
        bigint devlog_id FK
        varchar tag
    }
    NOTIFICATIONS {
        bigint id PK
        bigint receiver_id FK
        varchar workspace_id FK "nullable"
        varchar type
        varchar title
        varchar message
        varchar target_url
        boolean is_read
        datetime created_at
        datetime read_at
    }

    WORKSPACE ||--o{ SCHEDULES : has
    USERS ||--o{ SCHEDULES : "assigned to"
    WORKSPACE ||--o{ DEVLOGS : has
    SCHEDULES ||--o{ DEVLOGS : "linked by"
    USERS ||--o{ DEVLOGS : writes
    DEVLOGS ||--o{ DEVLOG_TAGS : has
    USERS ||--o{ NOTIFICATIONS : receives
    WORKSPACE ||--o{ NOTIFICATIONS : "scoped to"
```

- 개발일지는 일정 없이도 작성할 수 있고(`schedule_id` nullable), 일정을 연결해 저장하면 선택한 값(`NONE / PROGRESS / DONE`)에 따라 연결된 일정의 `status`가 변경됩니다.
- 일정 담당자는 같은 워크스페이스의 구성원으로 제한합니다(서비스 계층 검증).
- 태그는 `@ElementCollection`으로 별도 테이블에 저장합니다.

<br>

## 3. 설계 관리

현재 설계 관리는 Yjs 문서 전체를 스냅샷으로 저장하고, 조회·검색용 데이터를 `projection_json`으로 함께 저장합니다. 요구사항·API 명세·설계 문서 테이블은 1차 설계 관리 데이터로, 자료실·대시보드 조회와 데이터 이전에 사용됩니다.

```mermaid
erDiagram
    DESIGN_DOC_SNAPSHOTS {
        bigint id PK
        varchar uuid UK
        varchar workspace_uuid FK "UK, 1:1"
        int schema_version
        bigint revision
        longtext yjs_update_base64
        longtext projection_json
        bigint doc_size
        bigint updated_by FK
        datetime updated_at
    }
    DESIGN_DOC_CHECKPOINTS {
        bigint id PK
        varchar uuid UK
        varchar workspace_uuid FK
        varchar label
        varchar summary
        longtext yjs_update_base64
        longtext projection_json
        bigint created_by FK
        datetime created_at
    }
    DESIGN_REQUIREMENTS {
        bigint id PK
        varchar uuid
        varchar workspace_uuid FK
        bigint created_by FK
        varchar category
        varchar name
        text description
    }
    DESIGN_API_SPECS {
        bigint id PK
        varchar uuid
        varchar workspace_uuid FK
        bigint created_by FK
        varchar method
        varchar endpoint
        text description
        text request_body
        text response_body
    }
    DESIGN_DOCUMENTS {
        bigint id PK
        varchar uuid UK
        varchar workspace_uuid FK "UK, 1:1"
        bigint created_by FK
        longtext erd_nodes_json
        longtext erd_edges_json
        longtext flow_nodes_json
        longtext flow_edges_json
    }

    WORKSPACE ||--o| DESIGN_DOC_SNAPSHOTS : has
    WORKSPACE ||--o{ DESIGN_DOC_CHECKPOINTS : has
    WORKSPACE ||--o{ DESIGN_REQUIREMENTS : has
    WORKSPACE ||--o{ DESIGN_API_SPECS : has
    WORKSPACE ||--o| DESIGN_DOCUMENTS : has
```

- 요구사항·API 명세는 `(workspace_uuid, uuid)` 유니크 제약을 사용합니다. 프로젝트 복제 시 사본에서 UUID가 충돌하지 않도록 워크스페이스 범위로 식별합니다.
- 프로젝트 삭제 시 설계 테이블의 외래 키를 먼저 정리한 뒤 워크스페이스를 삭제합니다.

<br>

## 4. 커뮤니티

```mermaid
erDiagram
    POSTS {
        bigint id PK
        bigint author_id
        varchar author_name
        varchar title
        text content
        varchar category
        varchar post_type "NORMAL | NOTICE"
        int view_count
        int like_count
        int scrap_count
        datetime created_at
        datetime updated_at
    }
    ATTACHMENTS {
        bigint id PK
        bigint post_id FK
        varchar name
        varchar type
        varchar url
    }
    COMMENTS {
        bigint id PK
        bigint post_id FK
        text content
        bigint author_id
        varchar author_name
        datetime created_at
    }
    POST_LIKES {
        bigint id PK
        bigint post_id FK
        bigint user_id
    }
    POST_SCRAPS {
        bigint id PK
        bigint post_id FK
        bigint user_id
    }
    COMMENT_LIKES {
        bigint id PK
        bigint comment_id
        bigint user_id
    }
    POST_REPORTS {
        bigint id PK
        bigint post_id FK
        bigint reporter_id
        varchar reason
        varchar content
        varchar status
        datetime processed_at
    }
    COMMENT_REPORTS {
        bigint id PK
        bigint comment_id
        bigint reporter_id
        varchar reason
        varchar content
        varchar status
        datetime processed_at
    }

    POSTS ||--o{ ATTACHMENTS : has
    POSTS ||--o{ COMMENTS : has
    POSTS ||--o{ POST_LIKES : has
    POSTS ||--o{ POST_SCRAPS : has
    POSTS ||--o{ POST_REPORTS : has
    COMMENTS ||--o{ COMMENT_LIKES : has
    COMMENTS ||--o{ COMMENT_REPORTS : has
```

- 좋아요·스크랩·신고는 모두 `(대상 id, user_id)` 유니크 제약으로 한 사용자가 같은 대상에 한 번만 반영되도록 합니다.
- 관리자 공지는 별도 테이블 없이 `posts.post_type = NOTICE`로 구분합니다.

<br>

## 5. 메시지 · 채팅 · 음성

```mermaid
erDiagram
    DM_CONVERSATIONS {
        bigint id PK
        bigint user_low "UK(user_low, user_high)"
        bigint user_high
        bigint source_post_id "게시글에서 시작한 경우"
        varchar source_title
        datetime created_at
        datetime updated_at
    }
    DM_MESSAGES {
        bigint id PK
        bigint conversation_id FK
        bigint sender_id
        bigint receiver_id
        varchar client_id "UK(sender_id, client_id)"
        text content
        datetime created_at
        datetime read_at
    }
    CHAT_MESSAGES {
        bigint id PK
        varchar workspace_id
        bigint sender_id
        bigint receiver_id
        varchar sender_name
        text content
        varchar type
        datetime created_at
    }
    VOICE_CHANNELS {
        bigint id PK
        varchar workspace_id
        varchar channel_id
        varchar name
        varchar icon
        bigint created_by
        boolean deleted
        int sort_order
        datetime created_at
    }

    DM_CONVERSATIONS ||--o{ DM_MESSAGES : has
```

- DM 대화방은 두 사용자 ID를 정렬해 `(user_low, user_high)`로 저장하고 유니크 제약을 두어, 같은 두 사람 사이에 대화방이 중복 생성되지 않습니다.
- 메시지는 `(sender_id, client_id)` 유니크 제약으로 재전송 시 같은 메시지가 두 번 저장되지 않습니다.

<br>

## 6. IDE 보조 · API 테스터

| 테이블 | 용도 | 주요 컬럼 |
|---|---|---|
| `code_map_cache` | 코드맵 분석 결과 캐시 | `workspace_id`, `project_name`, `branch_name`(UK), `map_data_json` |
| `code_summary` | 파일별 AI 요약 캐시 | `workspace_id`, `project_name`, `branch_name`, `file_path`(UK), `file_hash`, `summary_text` |
| `api_saved_test` | API 테스터 저장 요청 | `method`, `url`, `params_json`, `headers_json`, `body`, `body_mode`, 인증 설정, `assertions_json` |
| `api_test_history` | API 테스터 실행 기록 | `method`, `url`, `status`, `success`, `duration_ms`, `response_size`, `response_body` |

- 코드 요약은 `file_hash`로 파일 변경 여부를 판단해, 바뀐 파일만 다시 요약합니다.

<br>

## 7. 열거형 값

| 열거형 | 값 |
|---|---|
| `UserRole` | `USER`, `ADMIN` |
| `WorkspaceType` | `PERSONAL`, `TEAM` |
| `WorkspaceRole` / `JoinStatus` | `OWNER`, `MEMBER` / `PENDING`, `ACCEPTED` |
| `TemplateType` | `CONSOLE`, `SPRING_BOOT`, `REACT`, `NEXT`, `VANILLA` |
| `ScheduleStatus` | `TODO`, `PROGRESS`, `DONE`, `DELAYED` |
| `NotificationType` | `SCHEDULE`, `CHAT`, `GIT_COMMIT`, `GIT_PUSH`, `BOARD_POST`, `BOARD_COMMENT`, `DEVLOG`, `INVITE`, `SYSTEM` |
| `PostType` | `NORMAL`, `NOTICE` |
| `ReportReason` | `ABUSE`, `SPAM`, `OBSCENE`, `PERSONAL_INFO` 등 |
| `ReportStatus` | `PENDING`, `PROCESSING`, `RESOLVED` 등 |
