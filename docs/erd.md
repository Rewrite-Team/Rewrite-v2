# Rewrite — ERD (데이터 구조 설계 v0.1)

> 기준: [requirements.md](requirements.md) v0.3, [chat-replies.md](chat-replies.md), 프로토타입 저장소 `prototype/js/core.js`(`rewrite-proto-v14`).
> 프로토타입은 계정마다 JSON 문서 하나를 localStorage에 둔다. 이 문서는 그것을 **실제 서버용 관계형 DB(PostgreSQL 기준)** 로 옮긴 설계다.

## 0. 설계 원칙

| # | 원칙 | 이유 |
|---|---|---|
| 1 | 모든 최상위 테이블에 `user_id` | "데이터는 계정마다 나뉜다" (요구사항 §5.6). 조회·권한·탈퇴 삭제를 한 열로 처리 |
| 2 | PK는 `uuid`, 시간은 `timestamptz`, 달은 `date`(그달 1일) | 프로토타입의 `'p'+6자`·로컬 문자열 대신. 표시는 사용자 시간대로 바꾼다 |
| 3 | 휴지통은 **소프트 삭제** (`deleted_at` + `trash_id`) | 프로토타입은 행을 JSON으로 복사해 옮기지만, DB에서는 같은 행에 표시만 하고 묶음(`trash_item`)으로 함께 되살린다 |
| 4 | 카드는 `version` 열로 낙관적 잠금 | 프로토타입 `rev`. 대화방 「되돌리기」·「바꾸기 전에 묻기」가 "그사이 바뀌었으면 반영하지 않는다"를 이 값으로 판단 |
| 5 | **그때의 모습**은 `jsonb` 스냅샷 | 되돌리기 전 카드, 제안의 앞뒤, 이력서 버전, 카드 칩 제목처럼 원본이 바뀌거나 사라져도 남아야 하는 것 |
| 6 | 계산할 수 있는 값은 저장하지 않는다 | 준비도, 자소서 완료 여부, 레이더, 타임라인, 오늘 답했는지 점, D-day, 휴지통 남은 날 |
| 7 | 고정 목록은 조회 테이블 | 12개 역량. AI도 사용자도 새로 만들 수 없다 |

## 1. 전체 관계도

```mermaid
erDiagram
    users ||--|| user_settings : has
    users ||--o| github_connections : connects
    users ||--o{ projects : owns
    users ||--o{ applications : owns
    users ||--|| resumes : has
    users ||--o{ trash_items : has
    users ||--o{ activity_logs : records

    projects ||--o{ project_repos : links
    projects ||--o{ experience_cards : contains
    projects ||--|{ chat_rooms : contains
    projects ||--o{ user_project_prefs : folded
    users ||--o{ user_project_prefs : remembers
    projects ||--o{ trash_items : "bundle of"

    experience_cards ||--o{ card_competencies : tagged
    competencies ||--o{ card_competencies : ""
    experience_cards ||--o{ card_source_keys : dedup
    experience_cards ||--o{ evidence_commits : cites
    experience_cards ||--o{ evidence_prs : cites
    experience_cards ||--o{ evidence_files : cites

    chat_rooms ||--o{ chat_messages : has
    chat_rooms }o--o| experience_cards : "focus / last change"
    chat_messages }o--o| experience_cards : "card / chip (weak)"
    chat_messages ||--o| card_change_proposals : "confirm"
    chat_messages |o--o| github_runs : "github"
    github_runs ||--o{ github_run_drafts : produces
    github_run_drafts }o--o| experience_cards : made

    applications ||--o{ essay_questions : has
    applications ||--o{ interview_questions : has
    essay_questions ||--o{ essay_question_cards : uses
    experience_cards ||--o{ essay_question_cards : ""
    essay_questions ||--o{ essay_question_competencies : ""
    interview_questions }o--o| experience_cards : answers_with
    interview_questions ||--o{ interview_question_competencies : ""
    competencies ||--o{ essay_question_competencies : ""
    competencies ||--o{ interview_question_competencies : ""

    resumes ||--o{ resume_entries : has
    resumes ||--o{ resume_skills : has
    resumes ||--o{ resume_versions : saves
    resume_entries }o--o| projects : imports
    resume_entries ||--o{ resume_bullets : has
    resume_bullets }o--o| experience_cards : "이력서 한 줄"
    resume_skills }o--o| experience_cards : from
```

**큰 줄기**: 계정 → 프로젝트 → (GitHub 레포 · 대화방 · 경험 카드) → 꺼내 쓰기(마스터 이력서 · 지원 기업).
대화방과 카드는 **서로 묶이지 않는다** — 메시지 단위의 약한 참조와 패널 상태(`focus`)로만 이어진다 (§5 "대화방은 카드에 묶이지 않는다").

## 2. 도메인별 테이블

표기: **PK** 기본키, **FK** 외래키, `?` 비어도 됨, ⟂ 소프트 삭제 열(`deleted_at timestamptz?`, `trash_id uuid? FK→trash_items`) 있음.

### 2.1 계정·설정

#### `users` — 계정
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| email | citext | 소문자로 정규화. **UNIQUE (email) WHERE NOT is_demo** — 방문자마다 복사한 예시 계정은 같은 주소를 쓴다 |
| name | varchar(50) | 프로필 이름. 프로토타입은 `account.name`·`user.name`·`resume.profile.name` 셋에 나눠 있다 → 계정 이름은 여기 하나, 이력서 프로필은 따로(§2.6) |
| password_hash | text? | 소셜 로그인이면 비어 있음 (열린 질문 §9) |
| target_job | varchar(30)? | 목표 직무 (온보딩 1단계) |
| onboarded_at | timestamptz? | 비어 있으면 `#/onboarding`으로 보낸다 |
| is_demo | boolean | 예시 계정 |
| created_at / updated_at | timestamptz | |

탈퇴: 비밀번호 확인 후 `users` 삭제 → 아래 모든 테이블 `ON DELETE CASCADE`.

#### `user_settings` — 계정마다 하나 (1:1)
| 열 | 형 | 설명 |
|---|---|---|
| user_id | uuid **PK FK→users** | |
| card_perm | enum(`auto`,`ask`) default `auto` | 「카드 바꾸기 전에 묻기」 토글. 「항상 허용」은 `auto`로 |
| timezone | varchar(40) default `Asia/Seoul` | 오늘의 질문 날짜·잔디의 "하루" 기준. 프로토타입은 브라우저 로컬 시간 |

#### `user_project_prefs` — 프로젝트별 화면 기억
| 열 | 형 | 설명 |
|---|---|---|
| user_id, project_id | **PK** (FK) | |
| timeline_folded | boolean | 타임라인 "접은 상태는 계정마다 기억" (§6) |
| chat_tree_folded | boolean | 대화방 목록 접힘 (프로토타입 `rewrite-chat-fold`) |

> 패널 너비 같은 순수 UI 값은 서버에 두지 않는다.

### 2.2 프로젝트·GitHub

#### `projects` ⟂
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| title | varchar(100) | 레포로 만들면 레포 이름 |
| summary | text | |
| role | varchar(100) | 예: "백엔드 (Spring Boot), 4인 팀" |
| period_start | date? | 달(1일) |
| period_end | date? | 진행 중이면 비움 |
| status | enum(`ongoing`,`done`) | 「프로젝트 완료」. 완료하면 시작 달이 있을 때 빈 `period_end`를 이번 달로(시작이 미래면 시작 달로), 다시 열면 비운다 |
| created_at / updated_at | timestamptz | `updated_at`은 카드·레포가 바뀌어도 갱신 (목록 정렬) |

- **유형 열 없음** — 해커톤·팀과제·알바·스터디 모두 같은 프로젝트 (§5, §8 "경험 카드 유형"도 없앰).
- CHECK: `status='done' AND period_start IS NOT NULL → period_end IS NOT NULL`, `period_end >= period_start`. 시작 달을 모르면 완료여도 끝 달이 빈다.
- 프로젝트를 만들면 같은 트랜잭션에서 **오늘의 질문 방**을 만든다 (§2.4).

#### `project_repos` — 프로젝트 ↔ GitHub 레포 연결
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | 유일성 검사용으로 함께 둔다 |
| project_id | uuid FK→projects `ON DELETE CASCADE` | |
| owner / name | varchar | |
| url | text | |
| branch | varchar default `main` | 분석 뒤 실제 기본 브랜치 |
| analyzed_at | timestamptz? | 마지막 분석 |
| commit_count / pr_count | int? | 분석 때 센 값(캐시) |

- **UNIQUE (user_id, lower(owner), lower(name))** — 한 레포는 한 계정의 한 프로젝트에만. 다른 프로젝트에 연결하면 이전 연결을 옮긴다.
- 1 프로젝트 : N 레포. 요구사항 문장은 단수지만 프로토타입은 배열이고, 프론트·백 레포를 한 프로젝트로 두는 경우가 흔하다.
- 연결을 풀어도 카드·근거는 남는다 → 카드는 이 테이블을 FK로 가리키지 않고 `repo_full_name` 문자열로만 기억한다.
- 휴지통에 있는 프로젝트의 연결 행도 유일 제약에 걸린다. 다른 프로젝트에 연결하면 **휴지통 프로젝트의 행도 옮긴다** → 그 프로젝트를 되살리면 그 레포는 빠져 있다 (프로토타입과 같은 결과).
- 「GitHub에서 가져오기」에서 "이미 연결된 프로젝트"를 찾을 때는 `projects.deleted_at IS NULL`과 조인한다. 휴지통 프로젝트를 돌려주지 않는다.

#### `github_connections` — 계정의 GitHub (1:0..1)
| 열 | 형 | 설명 |
|---|---|---|
| user_id | uuid **PK FK** | |
| login | varchar | GitHub 주소 하나로 연결 |
| account_type | enum(`user`,`org`) | 주소가 조직이면 커밋·PR을 작성자로 거르지 않는다 |
| name, url | | |
| source | enum(`github`,`sample`) | `sample` = 예시 계정 `example` |
| access_token_enc | bytea? | OAuth를 쓰게 되면 (열린 질문). 프로토타입은 토큰 없이 공개 API |
| directory | jsonb | 내 레포·소속 조직·기여한 레포 목록 캐시 `owners[{login,type,name,source?(contributed),projects[],repos[{owner,name,url,description,language,pushed_at,fork}]}]`, `warnings[]` |
| fetched_at | timestamptz | |

> 레포 목록은 GitHub에서 언제든 다시 불러오는 **캐시**라 정규화하지 않는다. 실제 연결은 `project_repos`.

### 2.3 경험 카드

#### `experience_cards` ⟂ — 서비스의 중심
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| project_id | uuid **NOT NULL** FK→projects CASCADE | "반드시 한 프로젝트에 속한다" |
| title | varchar(100) default '제목 없는 카드' | |
| title_locked | boolean | 사용자가 제목을 정함 → AI가 다시 짓지 않음 (프로토 `titled`) |
| ai_managed | boolean | 대화로 만들어진 카드 → AI가 요약·이력서 한 줄을 이어서 고침 (프로토 `auto`) |
| period_start / period_end | date? | 만들 때 프로젝트 기간을 복사, 이후 따로 |
| role | varchar(100) | 만들 때 프로젝트 역할을 복사 |
| summary | text | 한 줄 요약 |
| star_situation / star_task / star_action / star_result | text default '' | STAR. 빈칸은 빈칸 그대로 (AI는 모르는 수치를 지어내지 않는다) |
| resume_line | text | 이력서 한 줄. **마스터 이력서와 공유하는 원본** |
| resume_line_ai | text? | 사용자가 처음 고치기 전 AI 문장 (「AI 문장으로 되돌리기」) |
| resume_line_edited | boolean | 사용자가 고침 → AI가 덮어쓰지 않음 |
| retrospect | text | 회고. **AI가 만들거나 고치지 않는다**. 되돌리기·제안 반영 때도 유지 |
| source | enum(`chat`,`github`,`manual`) | 출처 배지, 잔디 집계 |
| repo_full_name | varchar? | 근거 레포 `owner/name` (연결이 풀려도 남는 약한 참조) |
| version | int default 1 | 낙관적 잠금 (프로토 `rev`). 제목·STAR·역량 직접 수정, 대화 반영, 제안 반영, **되돌리기** 때 +1. 회고·이력서 한 줄 직접 수정은 올리지 않는다. 되돌리기도 옛 값으로 돌리지 않고 +1 (옛 제안의 `base_version`이 다시 맞아 버리는 ABA를 막는다) |
| created_at / updated_at | timestamptz | |

- 카드가 보이는 모든 곳에 프로젝트 이름이 붙는다 → 목록 조회는 항상 `projects` 조인.
- 인덱스: `(user_id, updated_at desc) WHERE deleted_at IS NULL`, `(project_id)`.

#### `competencies` — 고정 12개 (조회 테이블)
| 열 | 형 | 설명 |
|---|---|---|
| id | smallint **PK** | 1–12, 표시 순서 |
| name | varchar **UNIQUE** | |
| description | text | 예: "원인을 찾고 해결책을 실행한 경험" |
| hints | text[] | AI 분류용 단서 낱말 |

| id | 이름 | id | 이름 | id | 이름 |
|---|---|---|---|---|---|
| 1 | 문제 해결력 | 5 | 커뮤니케이션 | 9 | 실행력 |
| 2 | 분석적 사고 | 6 | 의사결정 능력 | 10 | 도전정신 |
| 3 | 창의력 | 7 | 리더십 | 11 | 학습능력 |
| 4 | 기획력 | 8 | 추진력 | 12 | 협업능력 |

> 역량마다 색을 두지 않는다 (design-guide). 프로토타입의 `tone`은 옮기지 않는다.

#### `card_competencies` — 카드 ↔ 역량 (N:M)
`card_id` FK `ON DELETE CASCADE`, `competency_id` FK, **PK(card_id, competency_id)**.
카드당 **최대 3개** (트리거 또는 서비스 계층). 최소 개수는 강제하지 않는다 — 제목만 있는 새 카드(「새 카드」)도 있으므로.

#### `card_source_keys` — GitHub 초안 중복 방지
| 열 | 형 | 설명 |
|---|---|---|
| card_id | uuid FK `ON DELETE CASCADE` | |
| user_id | uuid FK→users CASCADE | |
| draft_key | varchar | `gh:<owner/name 소문자>:<규칙|pr-N|commit-sha>` |

- **UNIQUE (user_id, draft_key)** — "이미 만든 카드는 다시 만들지 않는다". 같은 이야기를 담은 대화 카드에도 키를 여러 개 붙일 수 있다 (프로토 `evidence.keys`).
- 키를 가진 카드가 휴지통에 있으면 새로 만들지 않고 **그 카드를 되살린다**. 소프트 삭제라 행이 남아 있어 유일 제약이 그대로 작동한다.
- 그 카드가 **프로젝트 묶음째** 휴지통에 있으면 카드 하나만 꺼낼 수 없다. 이때는 「휴지통의 프로젝트에 이미 있는 카드」로 알리고 만들지 않는다 (프로토타입은 같은 키로 새 카드를 만들지만, 유일 제약과 충돌하고 되살릴 때 중복이 생긴다).

#### 근거 — `evidence_commits` · `evidence_prs` · `evidence_files`
| 테이블 | 열 |
|---|---|
| evidence_commits | id, card_id FK CASCADE, sha varchar(40), message, committed_at, url, sort |
| evidence_prs | id, card_id FK CASCADE, number int, title, state enum(`merged`,`closed`,`open`), pr_date (병합 → 닫힘 → 연 날 순으로 있는 값), url, sort |
| evidence_files | id, card_id FK CASCADE, path, line_start, line_end, highlight_lines int[], url, code text?, sort |

- `evidence_files.code`는 **코드 원문 저장 여부**가 열린 질문이라 비워 둘 수 있게 했다 (비우면 url로 GitHub에서 그때 불러온다).
- 카드 화면에서 접힌 채로만 보여 주므로 JSON 한 칸으로 둘 수도 있지만, 커밋·PR을 다른 카드와 대조(중복 판단, 열린 질문 §9)하려면 행으로 두는 편이 낫다.

### 2.4 대화방

#### `chat_rooms` ⟂
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| project_id | uuid **NOT NULL** FK→projects CASCADE | 한 프로젝트에 여러 개 |
| title | varchar(60) default '새 채팅' | 사용자가 정한다. 카드 제목과 무관 |
| title_locked | boolean | 사용자가 이름을 바꿈 (프로토 `named`) |
| is_daily | boolean | 오늘의 질문 방 |
| focus_card_id | uuid? FK→experience_cards `ON DELETE SET NULL` | 오른쪽 패널에서 펼친 카드. **같은 프로젝트의 카드만** (트리거로 확인) |
| last_change_card_id | uuid? FK→experience_cards `ON DELETE SET NULL` | 「되돌리기」 대상 |
| last_change_before | jsonb? | 바뀌기 전 카드 전체. `last_change_card_id`가 있는데 이것이 비어 있으면 "이 변경이 카드를 만들었다" → 되돌리면 카드를 휴지통으로. CHECK `last_change_before IS NULL OR last_change_card_id IS NOT NULL` |
| last_change_version | int? | 바꾼 직후 카드 `version`. 지금 카드와 다르면(사용자가 그 뒤 직접 고침) 되돌리지 않는다 |
| last_message_at | timestamptz? | 마지막 메시지 시간. 대화방 목록 정렬(오늘의 질문 방은 맨 위 고정)과 홈 「이어서 대화하기」(오늘의 질문 방 제외)에 쓴다. 프로토 `updatedAt`. 새 오늘의 질문 방은 비어 있다 |
| created_at | timestamptz | |

- **UNIQUE (project_id) WHERE is_daily** — 오늘의 질문 방은 프로젝트마다 정확히 하나. 이름 바꾸기·삭제 금지(서비스 계층), 프로젝트와 함께만 휴지통으로 간다.
- 되돌리기는 **방마다 마지막 한 번**만 기억한다 (§8 "변경 기록" 없앰) → 별도 이력 테이블 없이 열 세 개로 충분.
- 카드를 휴지통으로 보내면 그 카드를 가리키는 `focus_card_id`·`last_change_*`를 비운다.

#### `chat_messages`
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| chat_id | uuid FK→chat_rooms `ON DELETE CASCADE` | |
| seq | bigint | 방 안 순서 (위에서부터 쌓인다) |
| sender | enum(`ai`,`me`) | |
| body | text | |
| kind | enum(`text`,`link_github`,`github`,`confirm`) | 글이 아닌 답의 종류 (chat-replies.md) |
| card_id | uuid? FK→experience_cards `ON DELETE SET NULL` | `me`: 이 말이 들어간 카드 / `ai`: 이 질문이 묻는 카드 |
| stage | enum(`situation`,`task`,`action`,`result`)? | AI가 물은 STAR 칸. 다음 답을 어디에 담을지 정한다 |
| feed_state | enum(`fed`,`command`,`held`)? | `me`만. 카드에 담김 / 카드에 담지 않는 말(지시·거절) / 허락 대기 |
| touch | jsonb? | **카드 칩** `{card_id, title, created, fields[]}`. `title`은 그때 제목 스냅샷 → 카드가 지워져도 칩이 남는다 |
| daily_date | date? | 오늘의 질문이면 그 날짜 (사용자 시간대) |
| trash_id | uuid? FK→trash_items `ON DELETE SET NULL` | 「휴지통으로 옮겼어요」 답에 붙는 휴지통 링크 |
| created_at | timestamptz | |

- **UNIQUE (chat_id, daily_date) WHERE daily_date IS NOT NULL** — "같은 날에는 같은 질문". 첫 조회 때 만들거나(create-on-read) 날마다 배치로 만든다.
- 칩을 누를 때 카드 상태는 계산한다: 살아 있음 → 펼치기 / `deleted_at` 있음 → 「휴지통으로 옮긴 카드예요」 / 행 없음 → 「지워진 카드예요」. 그래서 `touch.card_id`는 FK가 아닌 jsonb 안의 값이다.
- 「오늘 답했는지」 점 = `projects.status='ongoing'` ∧ 오늘 날짜의 `me` 메시지가 그 방에 없음 (저장하지 않음).
- 인덱스: `(chat_id, seq)`, `(card_id)`.

#### `card_change_proposals` — 「카드 바꾸기 전에 묻기」 (메시지 1:0..1)
| 열 | 형 | 설명 |
|---|---|---|
| message_id | uuid **PK FK→chat_messages** CASCADE | `kind='confirm'` 메시지 |
| op | enum(`create`,`update`,`delete`) | |
| card_id | uuid | `create`는 미리 정한 id. FK 없음(아직 없거나 사라질 수 있다) |
| base_version | int? | 제안할 때 카드 `version`. 반영 때 다르면 `fail` |
| before / after | jsonb? | 바뀔 칸만 앞뒤로 보여 주기 위한 카드 스냅샷 |
| fields | text[] | 바뀌는 칸 |
| held_message_ids | uuid[] | 허락을 기다리며 붙잡아 둔 `me` 메시지 |
| command_message_id | uuid? | 「제목을 …로 바꿔 줘」 같은 지시 메시지 |
| follow_up | jsonb? | 허락 뒤 이어서 보낼 AI 말 `{text, stage, card_id, touch}` |
| status | enum(`wait`,`ok`,`no`,`fail`) | 반영 / 거절(말은 카드에 담지 않음) / 실패(그사이 카드가 바뀌었거나 휴지통) |
| decided_at | timestamptz? | |

- 「항상 허용」 = `status='ok'` + `user_settings.card_perm='auto'`를 한 트랜잭션에서.
- 반영(`update`)할 때도 지금 카드의 **회고와, 사용자가 고친 이력서 한 줄(`resume_line_edited`)은 그대로 둔다**. 이 둘은 `version`을 올리지 않으므로, 허락을 기다리는 사이 고친 값이 제안의 `after`로 덮이지 않게 하려는 것이다.

#### `github_runs` — 레포 분석 작업 (메시지 1:0..1)
화면을 떠나도 이어지므로 서버 작업으로 둔다 (프로토타입은 메모리에서 돌고 새로고침하면 「멈춤」).

| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id, project_id | uuid FK CASCADE | |
| message_id | uuid? FK→chat_messages CASCADE | 대화방에서 돌렸으면. 프로젝트 화면 「GitHub로 경험 카드 만들기」는 비어 있음 |
| repo_count / commit_count / pr_count | int? | 한 번의 분석은 프로젝트에 연결된 **레포 모두**를 읽는다. 레포는 초안의 `evidence.repo`에 있다. `connect`(아직 연결 없음)면 비어 있다 |
| status | enum(`connect`,`running`,`error`,`ready`,`empty`,`done`) | 「멈춤」은 `running`인데 작업이 살아 있지 않을 때 (계산) |
| step | smallint | 0–4: 레포 정보 → 커밋·PR → 파일 구조 → 코드 → 경험 카드로 정리 |
| error | text? | |
| source | enum(`github`,`sample`) | |
| started_at / finished_at | timestamptz | |

#### `github_run_drafts` — STAR 초안
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| run_id | uuid FK CASCADE | |
| draft_key | varchar | `card_source_keys`와 같은 키 |
| payload | jsonb | `{title, summary, star{}, competencies[], period, role, evidence}` 초안 그대로 |
| picked | boolean | 사용자가 고름 |
| made_card_id | uuid? (FK 없음) | 고른 초안으로 만든 카드 (프로토 `madeIds`). 카드 칩처럼 살아 있음 / 휴지통 / 「지워진 카드예요」를 가려야 하므로 FK로 비우지 않는다 |

- 초안은 카드가 되기 전까지만 의미가 있어 jsonb 한 칸. 카드가 되면 `experience_cards` + 근거 테이블로 풀어 쓴다.

### 2.5 지원 기업

#### `applications` ⟂
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| company | varchar(100) | 기업 테이블은 두지 않는다 (기업+직무 한 줄이 한 지원) |
| job | varchar(100) | 직무 |
| status | enum(`preparing`,`applied`,`passed`,`failed`) | 칸반: 지원 준비중 → 지원 완료 → 합격/불합격 |
| board_rank | int | 같은 칸 안 순서 (끌어서 옮기기) |
| deadline | date? | 홈 「마감이 가까운 지원 기업」 |
| posting_url | text? | 채용공고 링크 (항상 보인다) |
| posting_text | text? | 공고 본문. 핵심 역량은 이것으로 그때 계산 (역량 맵은 없앰) |
| memo | text | |
| created_at / updated_at | timestamptz | |

인덱스: `(user_id, status, board_rank)`.

#### `essay_questions` — 자소서 문항 (지원 1:N)
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| application_id | uuid FK CASCADE | |
| sort | int | |
| question | text | |
| char_limit | int? | 글자 수 제한 (기본 800) |
| answer | text | 본문 |
| note | text | |
| ai_draft | jsonb? | 마지막 「AI로 자소서 생성」 `{text, card_ids[]}`. 완료 판단에서 `[ ]` 남았는지 볼 때 |
| prev_answer / prev_ai_draft | text? / jsonb? | 생성 한 번 되돌리기 |

- `essay_question_cards` (question_id, card_id, **PK 둘**) — 고른 경험 카드 N:M, **1–3장** (생성 전에 확인, 살아 있는 카드 기준). 휴지통의 카드는 남겨 두고, 완전히 지워지면 CASCADE로 빠진다.
- `essay_question_competencies` (question_id, competency_id) — 문항의 핵심 역량, 최대 3개. 같은 12개 목록.
- 자소서 **완료** = 본문 있음 ∧ `[ ]` 없음 ∧ 글자 수 안 → 계산.

#### `interview_questions` — 면접 질문 (지원 1:N)
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| application_id | uuid FK CASCADE | |
| sort | int | |
| question | text | **UNIQUE (application_id, question)** |
| source | enum(`common`,`competency`,`essay`,`user`) | AI 추천 종류 / 직접 추가 |
| card_id | uuid? FK→experience_cards `ON DELETE SET NULL` | 답에 쓸 카드 하나 |
| note | text | |
| checked | boolean | 준비 끝 |

- `interview_question_competencies` (question_id, competency_id) — 최대 3개.
- **준비도** = (완료한 문항 / 전체 문항 + `checked` 질문 / 전체 질문) / 2. 항목이 없는 쪽 비율은 0 → 계산.

### 2.6 마스터 이력서

#### `resumes` — 계정마다 하나 (1:1)
| 열 | 형 | 설명 |
|---|---|---|
| user_id | uuid **PK FK** | |
| name, headline, email, phone, github_url, blog_url | varchar | 이력서에 찍히는 프로필 (계정 정보와 따로 고칠 수 있다) |
| intro | text | |
| updated_at | timestamptz | |

#### `resume_entries` — 항목
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| section | enum(`project`,`career`,`activity`,`education`,`award`) | |
| project_id | uuid? FK→projects `ON DELETE CASCADE` | 프로젝트·경력·활동은 경험 위키의 프로젝트를 가져온다. 학력·수상은 비어 있음. 프로젝트가 완전히 지워지면 항목도 지운다 (비우면 프로젝트 없는 항목으로 다시 보이게 된다) |
| title, org, role | varchar | |
| period_start / period_end | date? | 수상은 한 달(시작=끝) |
| included | boolean | |
| sort | int | |

- **UNIQUE (user_id, project_id) WHERE project_id IS NOT NULL** — 한 프로젝트는 한 항목으로만.
- 가져온 프로젝트가 휴지통에 있으면 항목을 지우지 않고 숨긴다 (조인으로 판단).
- CHECK: `section IN ('education','award') ↔ project_id IS NULL` — 이력서의 「프로젝트 직접 쓰기」는 없앴다 (§8).

#### `resume_bullets` — 항목 안의 줄
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| entry_id | uuid FK CASCADE | |
| card_id | uuid? FK→experience_cards `ON DELETE CASCADE` | 카드에서 가져온 줄. 카드가 완전히 지워지면 줄도 지운다 |
| text | text? | **직접 쓴 줄에만**. CHECK `(card_id IS NULL) <> (text IS NULL)` |
| included | boolean | |
| sort | int | |
| added_at | timestamptz | |

- **UNIQUE (entry_id, card_id)** — 한 항목에 같은 카드는 한 번.
- 카드에서 가져온 줄은 **문장을 따로 갖지 않는다**. 항상 `experience_cards.resume_line`을 보여 주고, 이력서에서 고치면 카드의 이력서 한 줄을 고친다 — "마스터 이력서와 같은 문장을 공유한다" (§5.3). 프로토타입의 줄별 복사·`_syncLine`·`edited`는 필요 없어진다.

#### `resume_skills`
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| name | varchar | **UNIQUE (user_id, lower(name))** |
| skill_group | enum(`language`,`framework`,`db_infra`,`tool`) | 언어 / 프레임워크·라이브러리 / DB·인프라 / 도구·협업 |
| from_card_id | uuid? FK→experience_cards SET NULL | 카드에서 뽑았으면 |
| included | boolean | |
| sort | int | |

#### `resume_versions` — 버전 저장·비교·복원
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| name | varchar default '버전 N' | |
| note | text | |
| snapshot | jsonb | `{profile, skills[], entries[{…, bullets[{text, card_id, included}]}]}`. 저장 순간 **카드 문장을 글자로 굳혀** 넣는다 |
| saved_at | timestamptz | |

- 복원하면 현재 이력서를 스냅샷으로 바꾸고, 같은 버전이 없으면 먼저 「복원 전 이력서」를 저장한다. 문장을 공유하므로 복원은 **카드의 이력서 한 줄도 그때 문장으로 바꾼다** (프로토타입과 같음, 아래 5장 결정 #6).

### 2.7 휴지통·활동

#### `trash_items` — 휴지통 묶음
| 열 | 형 | 설명 |
|---|---|---|
| id | uuid **PK** | |
| user_id | uuid FK | |
| item_type | enum(`project`,`chat`,`card`,`application`) | 무엇을 지웠나 |
| root_id | uuid | 지운 대상 id |
| project_id | uuid? FK→projects CASCADE | 대화방·카드가 속한 프로젝트 (그 프로젝트도 휴지통일 수 있다). 지원은 비어 있다 |
| title | varchar | 목록 표시용 스냅샷 (지원은 기업 이름) |
| deleted_at | timestamptz | |
| purge_after | timestamptz | `deleted_at + 30일` |

- 지우기 = `trash_items` 한 행 + 대상 행들의 `deleted_at`·`trash_id`를 그 값으로. **프로젝트는 그 대화방·카드 중 아직 살아 있는(`deleted_at IS NULL`) 것만 같은 `trash_id`로 묶는다.** 따로 지웠던 카드·대화방은 제 묶음에 그대로 남아, 프로젝트를 되살려도 함께 돌아오지 않는다.
- 되살리기 = 같은 `trash_id`인 행들의 `deleted_at`·`trash_id`를 먼저 비우고, 그다음 `trash_items` 행을 지운다. 카드·대화방의 프로젝트가 휴지통에 있으면 **프로젝트 묶음을 먼저** 되살린다.
- FK: 각 테이블의 `trash_id → trash_items`는 `ON DELETE CASCADE` — 휴지통 행을 지우는 것이 곧 완전 삭제다. `trash_items.project_id → projects`도 CASCADE라, 프로젝트를 완전히 지우면 따로 지웠던 그 프로젝트의 묶음도 함께 지워진다.
- 완전히 지우기·「비우기」 = 행을 실제로 지운다(확인 대화상자). 프로젝트를 완전히 지우면 따로 지웠던 그 프로젝트의 카드·대화방 묶음도 함께.
- `purge_after`가 지난 묶음은 **날마다 배치**로 완전히 지운다 (프로토타입은 불러올 때 정리).
- 일반 조회는 모두 `WHERE deleted_at IS NULL` → 부분 인덱스로.
- 지운 직후 토스트의 「되돌리기」는 되살리기와 같은 API.

#### `activity_logs` — 꾸준히 기록하기(잔디) 원장 *(권장)*
| 열 | 형 | 설명 |
|---|---|---|
| id | bigint **PK** | |
| user_id | uuid FK | |
| local_date | date | 사용자 시간대의 그날 |
| kind | enum(`message`,`card`) | 내가 보낸 말 / 대화가 아닌 곳에서 만든 카드 |
| ref_id | uuid? | |

- 프로토타입은 지금 있는 메시지·카드에서 잔디를 **계산**한다. 그러면 대화방·카드를 지우는 순간 지난 기록이 사라진다. 지워도 남도록 덧붙이기만 하는 원장을 두기를 권한다.
- 연속 기록일·1년 동안 기록한 날은 `(user_id, local_date)` 집계로 계산.

## 3. 관계와 개수 요약

| 관계 | 개수 | 근거 |
|---|---|---|
| 계정 → 프로젝트·카드·대화방·지원·휴지통 | 1 : N | §5.6 데이터는 계정마다 |
| 계정 → 설정·이력서 | 1 : 1 | |
| 계정 → GitHub 연결 | 1 : 0..1 | 설정의 GitHub |
| 프로젝트 → 경험 카드 | 1 : N (카드 쪽 필수) | §5 |
| 프로젝트 → 대화방 | 1 : N, 1개 이상 (오늘의 질문 방) | §5, §5.2 |
| 프로젝트 → 레포 | 1 : N, 레포는 계정 안에서 프로젝트 하나에만 | §5.1, 프로토타입 `linkRepo` |
| 대화방 ↔ 카드 | **직접 관계 없음**. 메시지·패널·되돌리기의 약한 참조만 | §5 |
| 카드 ↔ 역량 | N : M, 카드당 0–3 | §5.3 |
| 자소서 문항 ↔ 카드 | N : M, 1개 이상 | §7 |
| 면접 질문 → 카드 | N : 0..1 | |
| 이력서 항목 → 프로젝트 | N : 0..1, 프로젝트당 항목 하나 | §7 |
| 이력서 줄 → 카드 | N : 0..1, 항목 안에서 카드당 하나 | §5.3 이력서 한 줄 공유 |

## 4. 지우기·되살리기 규칙 (FK 동작)

| 대상을 지우면 | 함께 가는 것 | 남는 것 |
|---|---|---|
| 프로젝트 (휴지통) | 살아 있던 대화방·카드 (같은 `trash_id`) | 지원 기업, 이력서 항목(숨김), 레포 연결 행 |
| 카드 (휴지통) | — | 대화방·메시지·칩, 자소서/면접 연결, 이력서 줄. 대화방의 `focus`·`last_change`만 비움 |
| 대화방 (휴지통) | 메시지 | 카드 ("대화방을 지워도 카드는 남는다") |
| 지원 기업 (휴지통) | 문항·질문 | 카드 |
| 카드 완전 삭제 | 역량·중복 키·근거·자소서 연결·이력서 줄 (CASCADE) | 메시지 `card_id`·면접 `card_id`·대화방 `focus` → `SET NULL`. 칩·만든 카드 목록은 스냅샷 제목으로 「지워진 카드예요」 |
| 레포 연결 풀기 | `project_repos` 행 | 카드와 근거 |
| 계정 탈퇴 | 전부 (CASCADE) | — |

- 오늘의 질문 방은 혼자 지우거나 이름을 바꿀 수 없다.
- 프로젝트 완전 삭제: 카드·대화방·레포 연결·이력서 항목·분석 작업까지 CASCADE. 지원 기업은 남는다 (자소서·면접의 카드 연결만 위 규칙대로).
- 대화방 「되돌리기」: `last_change_version = 카드.version`일 때만. 카드를 만든 변경이면 카드를 휴지통으로, 아니면 `last_change_before`로 되돌리되 **회고와 사용자가 고친 이력서 한 줄은 그대로**, `version`은 +1.

## 5. 결정이 필요한 것

| # | 질문 | 이 문서의 선택 |
|---|---|---|
| 1 | 요구사항 §8 "없앤 것"에 **오늘의 질문·연속 기록**이 있지만 §5.2·§6은 자세히 설명하고 최근 커밋(2beba0a)이 구현했다 | §8은 옛 「주기 질문」 시절 표현으로 보고 **둘 다 모델링**. §8 문구 정리 필요 |
| 2 | 프로젝트당 레포 1개 vs N개 | N개 (프로토타입 그대로) |
| 3 | 휴지통: 소프트 삭제 vs JSON 복사 | 소프트 삭제 + 묶음 id |
| 4 | 대화 카드와 GitHub 초안이 같은 이야기일 때 합치는 기준 (열린 질문) | `card_source_keys`에 키를 더 붙여 표시만. 합치는 규칙은 미정 |
| 5 | 코드 원문 저장 (열린 질문) | `evidence_files.code`를 비워 둘 수 있게 |
| 6 | 이력서 버전을 복원할 때 카드의 이력서 한 줄도 바꾸나 | 바꾼다. 문장을 공유한다는 요구사항(§5.3)을 따르면 피할 수 없다. 카드를 건드리지 않으려면 줄마다 덮어쓴 문장을 두는 **요구사항 변경**이 필요 |
| 7 | 지원 기업별 '제출용 이력서' (열린 질문) | 생기면 `resume_versions`에 `application_id?`를 더하는 방식이 가장 가벼움 |
| 8 | 잔디를 계산 vs 원장 | 원장(`activity_logs`) 권장 |
| 9 | 면접 질문 역량도 최대 3개인가 | 프로토타입은 질문에서 자동으로 뽑을 때만 3개로 자른다. 자소서와 맞춰 DB에서도 3개로 |
| 10 | 예시 계정: 공용 읽기 전용 vs 방문자마다 복사 | 방문자마다 시드 복사 (지우기·되돌리기를 체험해야 하므로). 이메일 유일 제약은 예시 계정을 뺀다 |
| 12 | GitHub 키를 가진 카드가 휴지통의 **프로젝트 묶음** 안에 있을 때 다시 분석하면 | 새로 만들지 않고 알린다 (프로토타입은 새로 만든다) |
| 11 | 오늘의 질문 생성: 조회 때 vs 배치 | 조회 때 만들고 UNIQUE로 중복 방지 (시간대가 사용자마다 달라서) |

## 6. 프로토타입 → 테이블 대응

| 프로토타입 (`rewrite-proto-v14`) | 테이블 |
|---|---|
| `rewrite-accounts[]`, `state.user` | `users`, `user_settings` |
| `projects[]` / `.repos[]` | `projects` / `project_repos` |
| `experiences[]` | `experience_cards` |
| `.keywords[]` | `card_competencies` |
| `.key`, `.evidence.keys[]` | `card_source_keys` |
| `.evidence.{commits,prs,files}` | `evidence_commits` · `evidence_prs` · `evidence_files` |
| `.rev`, `.titled`, `.auto`, `.aiLine` | `version`, `title_locked`, `ai_managed`, `resume_line_ai` |
| `chats[]` (`focus`, `last`, `daily`, `named`) | `chat_rooms` |
| `chats[].msgs[]` (`done`/`command`/`hold`) | `chat_messages` (`feed_state`) |
| `msg.pending` | `card_change_proposals` |
| `msg.gh` (`drafts`, `picked`, `madeIds`) | `github_runs`, `github_run_drafts` |
| `github` | `github_connections` |
| `applications[]` / `.essays[]` / `.interview[]` | `applications` / `essay_questions` (+`_cards`, `_competencies`) / `interview_questions` |
| `resume.{profile,entries,bullets,skills,versions}` (`bullet.edited`은 없앰) | `resumes`, `resume_entries`, `resume_bullets`, `resume_skills`, `resume_versions` |
| `trash[]` | `trash_items` + 각 행의 `deleted_at`·`trash_id` |
| `rewrite-tl-fold`, `rewrite-chat-fold` | `user_project_prefs` |
| `seeded`, 패널 너비, 입력 중 글 | 저장하지 않음 |
