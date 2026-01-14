# Tasks: 롯데손해보험 그룹웨어 시스템 고도화

**Input**: Design documents from `/specs/001-lotte-groupware-rfp/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **backend**: `backend/src/main/java/com/lotte/groupware/`
- **frontend**: `frontend/src/`
- **mobile**: `mobile/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [X] T001 [P] Initialize Spring Boot project in `backend/` with Gradle and required dependencies (Spring Web, Data JPA, Security, Lombok).
- [X] T002 [P] Initialize React (Next.js) project in `frontend/` with TypeScript.
- [X] T003 [P] Initialize native Android project in `mobile/android/`.
- [X] T004 [P] Initialize native iOS project in `mobile/ios/`.
- [X] T005 [P] Configure linting and formatting tools (ESLint, Prettier) for the `frontend/` project.
- [X] T006 [P] Configure Checkstyle for the `backend/` project.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

- [ ] T007 Setup Docker Compose file in `backend/` for PostgreSQL and Redis.
- [ ] T008 Configure database connection and JPA in `backend/src/main/resources/application.yml`.
- [ ] T009 Implement JWT-based authentication and security configuration in `backend/src/main/java/com/lotte/groupware/config/SecurityConfig.java`.
- [ ] T010 Implement global exception handler in `backend/src/main/java/com/lotte/groupware/controller/GlobalExceptionHandler.java`.
- [ ] T011 Implement User entity and repository in `backend/src/main/java/com/lotte/groupware/domain/User.java` and `repository/UserRepository.java`.
- [ ] T012 Implement basic authentication service (login, token refresh) in `backend/src/main/java/com/lotte/groupware/service/AuthService.java`.
- [ ] T013 Create API client setup (axios instance) in `frontend/src/services/api.ts`.
- [ ] T014 Create a basic layout component in `frontend/src/app/layout.tsx`.

---

## Phase 3: User Story 1 - 통합 포탈 및 개인화 (Priority: P1) 🎯 MVP

**Goal**: 사용자는 개인화된 포탈을 통해 필요한 정보에 신속하게 접근하고 업무를 처리할 수 있다.
**Independent Test**: 사용자가 로그인 후, 개인화 설정에 맞게 포틀릿이 포함된 메인 대시보드 페이지를 볼 수 있는지 확인한다.

### Implementation for User Story 1

- [ ] T015 [US1] Implement login API endpoint in `backend/src/main/java/com/lotte/groupware/controller/AuthController.java`.
- [ ] T016 [US1] Create login page UI in `frontend/src/app/login/page.tsx`.
- [ ] T017 [US1] Implement login logic in `frontend/src/app/login/page.tsx` using the auth service.
- [ ] T018 [US1] Create main dashboard page UI in `frontend/src/app/dashboard/page.tsx`.
- [ ] T019 [P] [US1] Create a sample Portlet component in `frontend/src/components/Portlet.tsx`.
- [ ] T020 [US1] Implement logic to fetch user-specific layout and render portlets on the dashboard page.
- [ ] T021 [US1] Implement backend API to get/set user's portal configuration.

---

## Phase 4: User Story 2 - 전자결재 프로세스 개선 (Priority: P1)

**Goal**: 사용자는 고도화된 전자결재 시스템을 통해 다양한 결재 유형을 활용하고, 결재 문서를 효율적으로 관리할 수 있다.
**Independent Test**: 사용자가 결재 문서를 생성하고, 지정된 결재선을 통해 상신하면, 첫 결재자가 해당 문서를 조회하고 승인/반려할 수 있는지 확인한다.

### Implementation for User Story 2

- [ ] T022 [P] [US2] Create Document and Approval entities in `backend/src/main/java/com/lotte/groupware/domain/`.
- [ ] T023 [P] [US2] Create repositories for Document and Approval entities in `backend/src/main/java/com/lotte/groupware/repository/`.
- [ ] T024 [US2] Implement Document service (create, read, update) in `backend/src/main/java/com/lotte/groupware/service/DocumentService.java`.
- [ ] T025 [US2] Implement Approval service (create, approve, reject) in `backend/src/main/java/com/lotte/groupware/service/ApprovalService.java`.
- [ ] T026 [US2] Implement API endpoints for documents and approvals in `backend/src/main/java/com/lotte/groupware/controller/`.
- [ ] T027 [P] [US2] Create UI for new approval form in `frontend/src/app/approvals/new/page.tsx`.
- [ ] T028 [P] [US2] Create UI for approval document list in `frontend/src/app/approvals/page.tsx`.
- [ ] T029 [US2] Implement logic to create and submit new approvals from the frontend.

---

## Phase 5: User Story 3 - 모바일 그룹웨어 기능 강화 (Priority: P2)

**Goal**: 사용자는 모바일 기기에서 PC와 동일한 수준의 그룹웨어 기능을 사용하고, 안전하게 시스템에 접근할 수 있다.
**Independent Test**: 모바일 앱에서 생체 인증으로 로그인하고, 결재 문서를 조회하여 승인할 수 있는지 확인한다.

### Implementation for User Story 3

- [ ] T030 [P] [US3] Implement biometric login feature in `mobile/android/` and `mobile/ios/`.
- [ ] T031 [P] [US3] Implement native UI for document list screen in `mobile/android/` and `mobile/ios/`.
- [ ] T032 [P] [US3] Implement native UI for document detail screen in `mobile/android/` and `mobile/ios/`.
- [ ] T033 [US3] Implement logic to fetch and display documents from the backend API in the mobile apps.
- [ ] T034 [US3] Implement logic to approve/reject documents from the mobile apps.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T035 [P] Write unit tests for all backend services.
- [ ] T036 [P] Write component tests for all frontend components.
- [ ] T037 Review and enhance security aspects (e.g., input validation, output encoding).
- [ ] T038 Perform performance testing on critical APIs.
- [ ] T039 Validate the entire workflow as described in `quickstart.md`.

---

## Dependencies & Execution Order

- **Setup (Phase 1)** must be completed before any other phase.
- **Foundational (Phase 2)** depends on Phase 1 and blocks all user stories.
- **User Stories (Phase 3, 4, 5)** can start after Phase 2 is complete. They can be developed in parallel if resources allow, but should be prioritized as US1 -> US2 -> US3.
- **Polish (Phase 6)** should be done after all user stories are implemented.

## Implementation Strategy

The project will follow an incremental delivery model.
1.  **MVP**: Complete Phase 1, 2, and 3 to deliver the core portal and authentication functionality.
2.  **Increment 2**: Add Phase 4 to deliver the electronic approval system.
3.  **Increment 3**: Add Phase 5 to deliver the mobile application.
4.  **Finalize**: Complete Phase 6 for a production-ready release.