# API 엔드포인트 명세서

## 🔐 인증 관리 (Auth API)

- **POST** `/api/v1/auth/login` - 소비자/사장님 로그인
- **POST** `/api/v1/auth/signup` - 회원가입 (CONSUMER/OWNER/ADMIN)
- **POST** `/api/v1/auth/logout` - 로그아웃 및 토큰 무효화
- **POST** `/api/v1/auth/token/refresh` - Access 토큰 재발급

## 📱 푸시 알림 (Push API)

- **POST** `/api/v1/push/tokens` - FCM 토큰 등록/갱신
- **DELETE** `/api/v1/push/tokens` - 푸시 토큰 삭제

## 🏪 매장 관리 (Store)

- **POST** `/api/v1/stores` - 매장 등록
- **GET** `/api/v1/stores/me` - 내 매장 정보 조회
- **PATCH** `/api/v1/stores` - 매장 정보 수정
- **DELETE** `/api/v1/stores` - 매장 삭제

## 🍽️ 메뉴 관리 (Menu)

- **GET** `/owner/menus` - 메뉴 목록 조회 (페이징)
- **POST** `/owner/menus` - 메뉴 등록
- **GET** `/owner/menus/{menuId}` - 메뉴 상세 조회
- **PATCH** `/owner/menus/{menuId}` - 메뉴 수정
- **DELETE** `/owner/menus/{menuId}` - 메뉴 삭제

## 📝 노쇼 게시글 관리

### 사업자용

- **POST** `/api/v1/owner/no-show-posts/batch` - 노쇼 글 일괄 등록
- **GET** `/api/v1/owner/no-show-posts` - 내 노쇼 글 목록
- **GET** `/api/v1/owner/no-show-posts/{postId}` - 노쇼 글 상세

### 소비자용

- **GET** `/api/v1/stores/{storeId}/no-show-posts` - 매장별 노쇼 글 조회

## 🛒 주문 관리

### 소비자용

- **POST** `/api/v1/orders` - 노쇼 주문 생성

### 사업자용

- **GET** `/api/v1/owner/orders` - 주문 목록 조회 (날짜 필터)
- **GET** `/api/v1/owner/orders/{orderId}` - 주문 상세 조회
- **POST** `/api/v1/owner/orders/{orderId}/complete` - 방문 완료 처리

## 🏠 홈 화면 (Consumer)

- **GET** `/api/v1/home` - 홈 요약 (내 주문, 추천 매장)
- **GET** `/api/v1/home/stores` - 위치 기반 노쇼 가능 매장 목록

## ⭐ 즐겨찾기

- **POST** `/api/v1/favorites` - 즐겨찾기 추가
- **DELETE** `/api/v1/favorites` - 즐겨찾기 제거

## 📷 이미지 업로드

### 매장 이미지

- **POST** `/api/v1/stores/uploads/presign` - 업로드 URL 발급
- **POST** `/api/v1/stores/uploads/confirm` - 업로드 완료 확인
- **GET** `/api/v1/stores/uploads/view` - 이미지 열람 URL

### 메뉴 이미지

- **POST** `/api/v1/menus/{menuId}/uploads/presign` - 업로드 URL 발급
- **POST** `/api/v1/menus/{menuId}/uploads/confirm` - 업로드 완료 확인
- **GET** `/api/v1/menus/{menuId}/uploads/view` - 이미지 열람 URL

---

**🔒 인증**: 대부분의 API는 Bearer Token 인증 필요

**📄 페이징**: 기본값 page=0, size=10