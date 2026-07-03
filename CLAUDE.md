# CLAUDE.md — 프로젝트 초기 스캐폴딩 지침

> 이 파일을 프로젝트 루트에 두면 IntelliJ의 Claude(Claude Code)가 자동으로 읽는다.

## 0. 너(Claude)의 역할 — 가장 중요

너는 이 프로젝트의 **초기 골격(scaffolding)만** 담당한다.
이후의 모든 기능 구현은 개발자가 학습 목적으로 직접 손코딩한다.

**해야 할 것**
- 모노레포 디렉터리 구조 생성, Gradle/Vite 빌드 설정
- docker-compose(PostgreSQL), application.yml, .env.example 등 설정 파일
- DB 스키마 DDL (`schema.sql`) 작성
- 도메인별 인터페이스, DTO, 엔티티의 **시그니처만** 정의 (본문은 `// TODO` 주석)
- 레이어 전체를 관통하는 **참고용 완성 예시를 딱 1개**만 구현
  (권장: `GET /api/health` + 로그인 API 뼈대 정도)
- 각 TODO에는 "무엇을, 왜, 어떤 순서로 구현해야 하는지" 한국어 주석을 남길 것

**하지 말 것**
- 비즈니스 로직 완성 구현 (승인 워크플로우, PPT 생성, 암호화 실적용 등)
- 아래 명시되지 않은 라이브러리 임의 추가
- 프론트 화면 UI 완성 (라우팅 골격과 빈 페이지 컴포넌트까지만)
- 하나의 응답에서 너무 많은 파일을 한꺼번에 생성하지 말고, 단계별로 확인받으며 진행

## 1. 프로젝트 개요

사내 인력 프로필/이력 관리 시스템.
- 권한: `USER`(일반 직원) / `MASTER`(경영관리)
- USER: 본인 개인정보 변경, 개인 이력 CRUD, 열람요청 승인 모달
- MASTER: 유저 CRUD(기본 프로필 등록), 유저목록에서 열람승인 요청 → 승인되면 일시적 열람 + PPT 다운로드
- 개인정보 다수 포함 → DB 컬럼 암호화 필수

## 2. 기술 스택 (변경 금지)

| 영역 | 선택                                                             |
|---|----------------------------------------------------------------|
| Backend | Spring Boot 4.1, Java 21, Gradle(Kotlin DSL 아님, Groovy)         |
| DB | PostgreSQL 16 (docker-compose)                                 |
| 영속성 | Spring Data JPA **와** JdbcTemplate 병행, 프로퍼티로 토글                |
| 보안 | Spring Security + JWT(access/refresh), BCrypt, AES-256-GCM     |
| PPT | Apache POI (poi-ooxml)                                         |
| Frontend | React 19 + Vite + TypeScript, react-router, axios(또는 fetch 래퍼) |
| 파일 저장 | 로컬 파일시스템 (경로는 `app.upload.dir` 프로퍼티)                           |

## 3. 디렉터리 구조

```
project-root/
├── CLAUDE.md
├── ROADMAP.md
├── docker-compose.yml          # postgres 16
├── backend/
│   ├── build.gradle
│   └── src/main/java/com/dweax/hr/
│       ├── config/             # SecurityConfig, JwtConfig, WebConfig, CryptoConfig
│       ├── auth/               # 로그인, JWT 발급/검증 필터
│       ├── user/               # 유저/프로필 도메인
│       ├── career/             # 이력(경력/프로젝트/기술/서류)
│       ├── approval/           # 열람 승인 워크플로우
│       ├── export/             # PPT export
│       ├── common/
│       │   ├── crypto/         # AES 유틸 + JPA AttributeConverter
│       │   └── exception/      # 전역 예외 처리
│       └── persistence/
│           ├── jpa/            # ***RepositoryJpaImpl
│           └── jdbc/           # ***RepositoryJdbcImpl
│   └── src/main/resources/
│       ├── application.yml
│       └── schema.sql
└── frontend/
    └── src/
        ├── api/                # axios 인스턴스(JWT 인터셉터 포함) + 도메인별 api 함수 시그니처
        ├── pages/              # Login, MyProfile, MyCareer, ApprovalModal, admin/UserList, admin/UserForm
        ├── components/
        ├── hooks/
        └── router/
```

## 4. 핵심 아키텍처 규칙

### 4-1. JDBC/JPA 토글 (이 프로젝트의 학습 포인트)
- Repository는 각 도메인 패키지에 **순수 인터페이스**로만 정의한다.
  예) `user/UserRepository.java`
- 구현체는 `persistence/jpa`, `persistence/jdbc`에 각각 두고
  `@ConditionalOnProperty(name = "app.persistence", havingValue = "jpa" | "jdbc")`로 스위칭한다.
- 서비스 레이어는 인터페이스에만 의존한다. JPA 엔티티가 서비스 밖으로 새어나가지 않도록 DTO 변환 지점을 명확히 주석으로 표시할 것.
- `application.yml`에 `app.persistence: ${PERSISTENCE_MODE:jpa}` 로 환경변수 연동.
- 스캐폴딩 단계에서는 양쪽 구현체 클래스와 메서드 시그니처 + TODO만 만든다.

### 4-2. 암호화
- 비밀번호: `BCryptPasswordEncoder` (단방향, 복호화 불가)
- 개인정보 컬럼(성명, 연령, 성별, 학력 등): AES-256-GCM 양방향 암호화
- 암복호화는 `common/crypto/AesGcmCipher` 단일 클래스로 통일하고,
  JPA는 `@Convert(converter = EncryptedStringConverter.class)`,
  JDBC 구현체는 RowMapper에서 **같은 AesGcmCipher를 호출**하게 설계한다. (로직 중복 금지)
- 암호화 키는 `APP_CRYPTO_KEY` 환경변수 주입. 코드/yml에 실제 키 하드코딩 금지, `.env.example`에 placeholder만.
- 주의: 암호화된 컬럼은 LIKE 검색 불가 → 검색이 필요한 필드는 설계 시 주석으로 명시.

### 4-3. 인증/인가
- JWT access(30분) + refresh(14일). 필터 체인에 `JwtAuthenticationFilter` 배치.
- Role: `USER`, `MASTER`. `/api/admin/**`는 MASTER 전용.
- MASTER가 유저 생성 시 초기 비밀번호는 고정값(환경변수 `APP_INITIAL_PASSWORD`)이며
  `must_change_password = true` → 첫 로그인 시 비밀번호 변경 강제 응답 코드 반환.

### 4-4. 열람 승인 워크플로우
- 배치 대신 **조회 시점 만료 검증** 방식:
  `view_approvals.expires_at`을 저장하고, 열람/다운로드 API에서 `now() < expires_at`을 검증한다.
- `approval_type`: `ONE_TIME`(1회 다운로드, 성공 시 `consumed_at` 기록) / `DAILY`(승인 후 24~48시간).
- 선택 과제로 `@Scheduled`를 이용해 만료 레코드 상태를 `EXPIRED`로 정리하는 잡 자리를 TODO로 남긴다(필수 아님).

### 4-5. 파일 업로드
- pdf/jpg/png만 허용, MIME 타입 + 확장자 이중 검증 TODO 주석.
- 저장 파일명은 UUID로 변경, 원본 파일명은 DB에만 보관. 웹 루트 밖 디렉터리에 저장.

### 4-6. 기술등급 자동 산정
- 유저의 `skills` 중 가장 높은 등급을 프로필의 대표 기술등급으로 노출 (등급 우선순위 enum으로 정의).
- 서비스 레이어 계산 로직 자리만 TODO로.

## 5. DB 스키마 (schema.sql로 작성할 것)

```
users            email(PK), password_hash, name_enc, company(기본 'DWEAX'),
                 position(직급 enum 5종), age_enc, gender_enc, education_enc,
                 role(USER|MASTER), must_change_password, created_at, updated_at

careers          id(PK), user_email(FK), career_type(COMPANY|FIELD),
                 start_date, end_date(null=재직중), gap_months(nullable)
                 ※ 근무경력은 저장하지 않고 start_date 기반 계산

projects         id(PK), user_email(FK), name, start_date, end_date,
                 role, tasks, company

skills           id(PK), user_email(FK), skill_name, grade(enum),
                 experience, note

documents        id(PK), user_email(FK), doc_type(DIPLOMA|CERTIFICATE|ETC),
                 original_filename, stored_path, mime_type, file_size, uploaded_at

view_approvals   id(PK), requester_email(FK, MASTER), target_email(FK),
                 status(PENDING|APPROVED|REJECTED|EXPIRED),
                 approval_type(ONE_TIME|DAILY),
                 requested_at, approved_at, expires_at, consumed_at
```

- `_enc` 접미사 컬럼은 암호화 저장(타입은 TEXT).
- FK는 ON DELETE CASCADE 여부를 주석으로 논점만 남길 것 (개발자가 결정).

## 6. API 골격 (컨트롤러 시그니처 + TODO까지만)

```
POST /api/auth/login, /api/auth/refresh, /api/auth/change-password
GET/PUT /api/me                                  # 내 프로필
CRUD /api/me/careers, /api/me/projects, /api/me/skills
POST/GET/DELETE /api/me/documents                # multipart 업로드
GET/POST/PUT/DELETE /api/admin/users             # MASTER
POST /api/admin/approvals                        # 열람요청
GET  /api/me/approvals  + PUT .../{id}/approve|reject   # USER 승인 모달용
GET  /api/admin/users/{email}/detail             # 승인 유효할 때만 200
GET  /api/admin/users/{email}/export?format=ppt&orientation=portrait|landscape
```

## 7. 코드 컨벤션
- 주석/TODO는 한국어. 클래스마다 상단에 "이 클래스의 책임" 한 줄 주석.
- DTO는 record 사용(Java 21). 엔티티 ↔ DTO 매퍼는 정적 팩토리 메서드로.
- 프론트는 함수형 컴포넌트 + hooks만. 상태관리 라이브러리 추가 금지(내장 훅으로).

## 8. 스캐폴딩 완료 기준 (Definition of Done)
1. `docker-compose up -d` 로 PostgreSQL 기동, schema.sql 자동 적용
2. `./gradlew bootRun` 성공, `GET /api/health` → 200
3. `PERSISTENCE_MODE=jpa` / `jdbc` 어느 쪽으로도 서버 기동 성공
4. `npm run dev` 로 프론트 기동, 로그인 페이지 라우팅 표시
5. 나머지 모든 클래스는 시그니처 + 한국어 TODO 상태
6. 완료 후 "다음에 손코딩할 순서"를 ROADMAP.md 기준으로 요약 출력
