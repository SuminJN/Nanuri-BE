# 나누리 (Nanuri) - 사용하지 않는 물건 나눔 플랫폼

> **나누리**는 사용하지 않는 물건을 나눔받고 싶은 사람과 나눔해주고 싶은 사람을 연결하는 플랫폼입니다.

## 프로젝트 개요

나누리는 대학생들을 위한 물건 나눔 플랫폼으로, 사용하지 않는 물건을 효율적으로 재활용하고 공유할 수 있도록 도와주는 서비스입니다. JWT 기반 인증과 실시간 채팅, 알림 시스템을 통해 안전하고 편리한 나눔 경험을 제공합니다.

## 기술 스택

### Backend
- **Java 11**
- **Spring Boot 2.7.18**
- **Spring Security** - JWT 기반 인증
- **Spring Data JPA** - MySQL 데이터베이스 연동
- **Spring WebSocket** - 실시간 채팅
- **MongoDB** - 채팅 메시지 저장
- **Gradle** - 빌드 도구

### Database
- **MySQL 8.0** - 메인 데이터베이스
- **MongoDB** - 채팅 메시지 저장

### External Services
- **Firebase Admin SDK** - 푸시 알림
- **교내 Oauth API** - 대학 인증 시스템 연동

## 프로젝트 구조

```
src/main/java/com/walab/nanuri/
├── auth/                    # 인증 관련
│   ├── controller/         # AuthController
│   ├── dto/               # 요청/응답 DTO
│   └── service/           # 인증 서비스
├── chat/                   # 채팅 관련
│   ├── controller/        # ChatController
│   ├── entity/           # ChatRoom, ChatMessage
│   ├── service/          # 채팅 서비스
│   └── stomp/            # WebSocket 설정
├── commons/               # 공통 유틸리티
│   ├── entity/           # BaseTimeEntity
│   ├── exception/        # 커스텀 예외
│   ├── filter/           # JWT 필터
│   └── util/             # 유틸리티 클래스
├── history/               # 나눔 이력 관리
│   ├── controller/       # HistoryController
│   ├── entity/          # History
│   └── service/         # 이력 서비스
├── image/                 # 이미지 관리
│   ├── controller/      # ImageController
│   └── service/         # 이미지 업로드/다운로드
├── item/                  # 물건 관리
│   ├── controller/      # ItemController
│   ├── entity/         # Item
│   └── service/        # 물건 서비스
├── notification/          # 알림 시스템
│   ├── controller/     # NotificationController
│   ├── entity/        # Notification, FcmToken
│   ├── service/       # 알림 서비스
│   └── scheduler/     # 스케줄러
├── security/             # 보안 설정
│   ├── config/         # SecurityConfig
│   ├── filter/         # JWT 필터
│   └── util/           # JWT 유틸리티
├── user/                 # 사용자 관리
│   ├── controller/    # UserController
│   ├── entity/       # User
│   └── service/      # 사용자 서비스
├── want/                 # 원하는 물건 게시글
│   ├── controller/   # WantPostController
│   ├── entity/      # WantPost
│   └── service/     # 게시글 서비스
└── wish/                # 찜하기 기능
    ├── controller/  # WishController
    ├── entity/     # Wish
    └── service/    # 찜하기 서비스
```

## 주요 기능

### 1. 사용자 인증 및 관리
- **Hisnet 연동 로그인**: 대학 인증 시스템을 통한 안전한 로그인
- **JWT 토큰 기반 인증**: Access Token + Refresh Token 방식
- **사용자 프로필 관리**: 닉네임, MBTI, 관심 카테고리 등 설정

### 2. 물건 나눔 관리
- **물건 등록**: 제목, 설명, 카테고리, 장소, 마감일 등
- **카테고리 분류**: 전공서적, 일반도서, 디지털기기, 문구류, 운동용품 등 16개 카테고리
- **상태 관리**: 나눔중 → 거래중 → 완료/만료 상태 추적
- **검색 및 필터링**: 키워드, 카테고리별 검색 및 정렬

### 3. 원하는 물건 게시글
- **WantPost 작성**: 필요한 물건을 구하는 게시글 작성
- **감정 표현**: 필요해요, 응원해요, 대단해요 버튼
- **나눔자 선택**: 여러 나눔자 중 선택 가능

### 4. 실시간 채팅
- **WebSocket 기반 채팅**: 실시간 메시지 송수신
- **채팅방 관리**: 물건별, 게시글별 채팅방 생성
- **MongoDB 저장**: 채팅 메시지 영구 저장

### 5. 나눔 이력 관리
- **신청 관리**: 나눔 신청 및 승인/거부
- **이력 추적**: 받은 나눔, 대기 중인 나눔 조회
- **완료 처리**: 나눔 완료 상태 관리

### 6. 알림 시스템
- **Firebase 푸시 알림**: 실시간 알림 전송
- **알림 타입**: 나눔 신청, 승인, 채팅 등
- **읽음 처리**: 알림 읽음 상태 관리

### 7. 이미지 관리
- **다중 이미지 업로드**: 최대 5MB, 25MB 총 용량 제한
- **이미지 조회**: 웹에서 이미지 직접 조회
- **이미지 삭제**: 선택적 이미지 삭제

## 데이터베이스 설계

### 주요 엔티티
- **User**: 사용자 정보 (닉네임, MBTI, 관심 카테고리 등)
- **Item**: 나눔 물건 정보 (제목, 설명, 카테고리, 상태 등)
- **WantPost**: 원하는 물건 게시글
- **ChatRoom**: 채팅방 정보
- **History**: 나눔 이력
- **Notification**: 알림 정보

### 상태 관리
- **ShareStatus**: NONE(나눔중) → IN_PROGRESS(거래중) → COMPLETED(완료) / EXPIRED(만료)
- **UserStatus**: 사용자 계정 상태 관리

## API 엔드포인트

### 인증 (Auth)
- `POST /api/nanuri/auth/login` - 로그인
- `POST /api/nanuri/auth/signup` - 회원가입
- `GET /api/nanuri/auth/logout` - 로그아웃

### 사용자 (User)
- `GET /api/user` - 사용자 정보 조회
- `PATCH /api/user` - 사용자 정보 수정
- `DELETE /api/user` - 사용자 탈퇴
- `GET /api/user/checkNickname` - 닉네임 중복 체크

### 물건 (Item)
- `POST /api/item` - 물건 등록
- `GET /api/items` - 물건 목록 조회
- `GET /api/item/{itemId}` - 물건 상세 조회
- `PATCH /api/item/{itemId}` - 물건 수정
- `DELETE /api/item/{itemId}` - 물건 삭제

### 원하는 물건 (WantPost)
- `POST /api/want` - 게시글 작성
- `GET /api/want/posts` - 게시글 목록 조회
- `GET /api/want/{postId}` - 게시글 상세 조회
- `PATCH /api/want/{postId}` - 게시글 수정
- `DELETE /api/want/{postId}` - 게시글 삭제

### 채팅 (Chat)
- `GET /api/chat/rooms` - 채팅방 목록 조회
- `GET /api/chat/room/{roomId}` - 채팅방 상세 조회
- `GET /api/chat/room/{roomId}/messages` - 메시지 조회

### 알림 (Notification)
- `GET /api/notification` - 알림 목록 조회
- `PATCH /api/notification/{notificationId}` - 알림 읽음 처리

## 보안

- **JWT 토큰 인증**: Access Token + Refresh Token
- **CORS 설정**: 프론트엔드 도메인 허용
- **쿠키 보안**: HttpOnly, Secure, SameSite 설정
- **학교 계정 연동**: 대학 인증 시스템을 통한 안전한 로그인


## 개발

- **Backend**: Spring Boot, JPA, WebSocket
- **Database**: MySQL, MongoDB
- **Authentication**: JWT
- **Notification**: Firebase Admin SDK

