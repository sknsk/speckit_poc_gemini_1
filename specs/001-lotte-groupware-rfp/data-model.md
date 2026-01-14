# 데이터 모델: 롯데손해보험 그룹웨어

## 주요 엔티티

이 문서는 그룹웨어 시스템의 핵심 데이터 엔티티를 정의합니다.

### 1. 사용자 (User)

- **설명**: 그룹웨어 시스템의 모든 사용자. 직원 정보, 권한, 개인화 설정 등을 포함합니다.
- **속성**:
    - `userId` (PK, String): 사용자 ID (사번)
    - `userName` (String): 사용자 이름
    - `email` (String): 이메일 주소
    - `password` (String, Encrypted): 암호화된 비밀번호
    - `department` (String): 소속 부서
    - `position` (String): 직위
    - `role` (Enum): 역할/권한 (예: 일반사용자, 관리자)
    - `status` (Enum): 상태 (예: 재직, 휴직, 퇴사)
    - `createdAt` (DateTime): 생성일
    - `updatedAt` (DateTime): 수정일

### 2. 문서 (Document)

- **설명**: 전자결재, 게시판, 자료실 등에서 생성되고 관리되는 모든 문서.
- **속성**:
    - `docId` (PK, BigInt): 문서 ID
    - `title` (String): 문서 제목
    - `content` (Text): 문서 내용
    - `authorId` (FK, String): 작성자 ID (User 참조)
    - `docType` (Enum): 문서 유형 (예: 결재, 게시글, 공지)
    - `status` (Enum): 문서 상태 (예: 임시저장, 게시, 삭제)
    - `createdAt` (DateTime): 생성일
    - `updatedAt` (DateTime): 수정일
- **관계**:
    - A User can have many Documents.

### 3. 결재 (Approval)

- **설명**: 전자결재 프로세스에서 발생하는 모든 행위. 결재선, 의견, 상태 정보 등을 포함합니다.
- **속성**:
    - `approvalId` (PK, BigInt): 결재 ID
    - `docId` (FK, BigInt): 관련 문서 ID (Document 참조)
    - `requesterId` (FK, String): 기안자 ID (User 참조)
    - `approvalLine` (JSONB): 결재선 정보 (결재자 순서, 상태 등)
    - `status` (Enum): 결재 상태 (예: 진행중, 승인, 반려, 회수)
    - `comments` (JSONB): 결재 의견
    - `startedAt` (DateTime): 결재 시작일
    - `completedAt` (DateTime): 결재 완료일
- **관계**:
    - A Document has one Approval.
    - A User can be part of many Approval lines.

### 4. 첨부파일 (Attachment)

- **설명**: 문서나 메일에 첨부되는 파일.
- **속성**:
    - `fileId` (PK, BigInt): 파일 ID
    - `docId` (FK, BigInt, Nullable): 관련 문서 ID
    - `fileName` (String): 원본 파일 이름
    - `filePath` (String): 저장된 파일 경로 (S3 등)
    - `fileSize` (BigInt): 파일 크기
    - `uploaderId` (FK, String): 업로드한 사용자 ID
    - `createdAt` (DateTime): 업로드일
- **관계**:
    - A Document can have many Attachments.

### 5. 알림 (Notification)

- **설명**: 시스템 내 이벤트 발생 시 사용자에게 전달되는 알림.
- **속성**:
    - `notificationId` (PK, BigInt): 알림 ID
    - `userId` (FK, String): 알림을 받는 사용자 ID
    - `message` (String): 알림 메시지
    - `link` (String): 관련 컨텐츠 바로가기 링크
    - `isRead` (Boolean): 읽음 여부
    - `createdAt` (DateTime): 생성일
- **관계**:
    - A User can have many Notifications.
