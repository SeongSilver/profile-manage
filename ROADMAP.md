# ROADMAP.md — 구현 로드맵 (손코딩 기준)

> 전제: Phase 0만 Claude에게 위임, Phase 1부터는 직접 구현.
> 백엔드 입문자 기준으로 "쉬운 것 → 어려운 것" 순서로 배치했다.
> 기간은 퇴근 후/주말 사이드프로젝트 기준의 대략치.

## Phase 0. 스캐폴딩 — Claude 위임 (1일)
- CLAUDE.md를 프로젝트 루트에 두고 아래 프롬프트로 시작:
  > "CLAUDE.md를 읽고 Phase 0 스캐폴딩을 진행해줘. 디렉터리 구조와 설정 파일부터 만들고,
  > 내 확인을 받은 뒤 schema.sql → 백엔드 골격 → 프론트 골격 순서로 단계별로 진행해."
- 산출물 검수 포인트: DoD 6개 항목(CLAUDE.md 8절)이 전부 통과하는지 직접 실행해볼 것.

## Phase 1. DB 스키마 이해 + 엔티티/DTO 채우기 (2~3일)
- schema.sql을 한 줄씩 읽고 테이블 간 관계를 종이에 그려볼 것 (FK, 1:N)
- JPA 엔티티의 매핑 어노테이션(@Entity, @Id, @Column) 학습
- 학습 포인트: 연관관계를 객체 참조로 풀지 말고 일단 email 컬럼(FK 값)으로만 들고 가는 것도 방법 — JDBC 구현과 대칭이 맞아 토글 학습에 유리

## Phase 2. 인증 — JWT 로그인 (1주)
- 로그인 API → BCrypt 비교 → access/refresh 발급 → JwtAuthenticationFilter 검증
- must_change_password 플래그 → 비밀번호 강제 변경 플로우
- 프론트: 로그인 페이지, 토큰 저장(메모리+refresh는 httpOnly 쿠키 권장), axios 인터셉터
- 학습 포인트: Spring Security 필터 체인 순서. 여기가 백엔드 입문 최대 고비이므로 시간 넉넉히.

## Phase 3. MASTER 유저 CRUD (3~4일)
- /api/admin/users CRUD (JPA 구현체 먼저)
- 초기 비밀번호, 직급 enum 5종, 소속회사 고정값 처리
- 프론트: 유저목록 테이블 + 등록/수정 폼
- 학습 포인트: @PreAuthorize / 역할 기반 인가

## Phase 4. 내 프로필 + 컬럼 암호화 (3~4일)
- GET/PUT /api/me, 비밀번호 변경
- AesGcmCipher + JPA AttributeConverter 실적용 → DB에서 직접 SELECT 해서 암호문 확인해볼 것
- 학습 포인트: 암호화 컬럼은 검색 불가라는 제약 체감

## Phase 5. 이력 CRUD + 파일 업로드 (1주)
- careers / projects / skills CRUD
- 근무경력 자동계산(start_date 기준), 기술등급 자동 산정(최고 등급)
- multipart 업로드: MIME 검증, UUID 저장, 다중 업로드
- 프론트: 이력 폼 + drag&drop 업로더 (react-dropzone 없이 native DnD로 먼저 구현해보는 것 추천)

## Phase 6. 열람 승인 워크플로우 (4~5일)
- MASTER 열람요청 → USER 승인 모달 → APPROVED + expires_at 기록
- 상세조회/다운로드 API에서 만료 검증 (배치 아님, 조회 시점 검증)
- ONE_TIME은 다운로드 성공 시 consumed 처리
- 선택: @Scheduled로 EXPIRED 상태 정리 잡 (배치 개념 맛보기)

## Phase 7. PPT Export (4~5일)
- Apache POI로 세로 포맷 먼저 → 가로 포맷은 페이지 사이즈만 바꿔 재사용되도록 리팩터링
- 승인 검증 통과 시에만 스트리밍 다운로드
- 학습 포인트: Content-Disposition, byte[] 응답

## Phase 8. JDBC 구현체 + 마무리 (1주)
- 지금까지 JPA로 만든 Repository를 JdbcTemplate으로 한 번 더 구현
- PERSISTENCE_MODE 토글로 양쪽 전부 동작 확인 → JPA가 뒤에서 해주던 일 체감
- 전역 예외 처리, 로깅, .env 정리, README 작성

## 진행 팁
- 각 Phase 완료 시 git tag를 남길 것 (phase-1, phase-2 ...)
- 막힐 때 Claude에게는 "코드 작성"이 아니라 "개념 설명 + 내 코드 리뷰"를 요청하는 것이 학습 목적에 맞음
- Phase 2와 4(보안 관련)는 완성 후 Claude에게 취약점 리뷰만 따로 요청 추천
