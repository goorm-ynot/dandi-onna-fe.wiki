# 프론트엔드 컴포넌트 구조 명세서

## 1. 개요

- **작성자:** 권아영
- **작성일:** 2025.11.06
- **프로젝트명:** 단디온나
- **설명:** 페이지 및 UI 구조를 정의하여 컴포넌트 재사용성과 유지보수성을 높이기 위한 문서.

---

## 2. 폴더 구조 제안

[FE 폴더 구조도](https://www.notion.so/FE-29bc0ff4ce3180afbe42f444005afb5c?pvs=21)

## 3. 컴포넌트 구조 트리

```yaml
📦src
 ┣ 📂app
 ┃ ┣ 📂api/v1
 ┃ ┃ ┣ 📂auth (login, logout)
 ┃ ┃ ┣ 📂home/stores
 ┃ ┃ ┣ 📂order
 ┃ ┃ ┣ 📂push/tokens
 ┃ ┃ ┗ 📂seller (noshow, order, reservations)
 ┃ ┣ 📂customer
 ┃ ┃ ┣ 📂payment
 ┃ ┃ ┣ 📂store/[storeId]
 ┃ ┃ ┗ 📜layout.tsx
 ┃ ┣ 📂seller
 ┃ ┃ ┣ 📂no-show
 ┃ ┃ ┣ 📂order
 ┃ ┃ ┗ 📜layout.tsx
 ┃ ┣ 📂register
 ┃ ┗ 📜layout.tsx, providers.tsx
 ┣ 📂components
 ┃ ┣ 📂features
 ┃ ┃ ┣ 📂auth - 로그인 폼
 ┃ ┃ ┣ 📂customer - 주문, 결제, 매장 상세
 ┃ ┃ ┣ 📂dashboard - 판매자 대시보드
 ┃ ┃ ┣ 📂noshow - 노쇼 관리
 ┃ ┃ ┗ 📂order - 주문 관리
 ┃ ┣ 📂layout - 헤더, 네비게이션, 레이아웃
 ┃ ┣ 📂ui - 재사용 가능한 UI 컴포넌트
 ┃ ┗ 📂icons - 커스텀 아이콘 컴포넌트
 ┣ 📂hooks
 ┃ ┣ 📂customer - 고객 관련 커스텀 훅
 ┃ ┗ 📜seller + 기타 공통 훅들 (API, 타이머, 네비게이션 등)
 ┣ 📂store - Zustand 상태 관리
 ┣ 📂types - TypeScript 타입 정의
 ┣ 📂lib - 유틸리티 함수
 ┣ 📂services - API 클라이언트
 ┗ 📂constants - 상수 정의
```

## 4. 주요 컴포넌트 명세

### 1. Customer 페이지 컴포넌트

| 컴포넌트명 | 경로 | 용도 | 주요 Props | 특징 |
|---|---|---|---|---|
| **ReservedMenu** | ReservedMenu.tsx | 예약된 주문 카드 표시 | `image`, `storeName`, `badge`, `menuItems`, `totalPrice`, `status`, `isPriority`, `timeRemaining` | - React.memo 최적화 적용<br>- 남은 시간 타이머 표시<br>- 이미지 우선순위 로딩 지원 |
| **StoreProfile** | StoreProfile.tsx | 가게 프로필 카드 | `name`, `image`, `openTime`, `closeTime`, `distance` | - React.memo 최적화 적용<br>- 영업시간 및 거리 정보 표시<br>- Lazy loading 적용 |
| **OrderItemCard** | OrderItemCard.tsx | 주문 아이템 카드 | `menuName`, `quantity`, `maxQuantity`, `price`, `onQuantityChange`, `onRemove` | - 수량 조절 기능<br>- 삭제 기능<br>- NumberStepper 통합 |
| **StickyFooter** | StickyFooter.tsx | 하단 고정 결제/주문 정보 | `menuName`, `count`, `price`, `originalPrice`, `totalPaymentAmount`, `visitingTime`, `context`, `onOrderClick`, `onPaymentClick` | - order/payment 컨텍스트 지원<br>- 가격 요약 표시<br>- CTA 버튼 포함 |
| **NumberStepper** | NumberStepper.tsx | 수량 조절 컴포넌트 | `value`, `min`, `max`, `onChange` | - 증감 버튼<br>- 최소/최대값 제한<br>- 비활성화 상태 처리 |
| **OrderBottomSheet** | OrderBottomSheet.tsx | 주문 바텀시트 | `menuName`, `quantity`, `maxQuantity`, `onQuantityChange`, `onAddToCart`, `onClose` | - 모달 형태 UI<br>- 수량 선택<br>- 장바구니 추가 기능 |
| **ReservedMenuSkeleton** | ReservedMenuSkeleton.tsx | 예약 메뉴 로딩 스켈레톤 | 없음 | - 로딩 상태 UI<br>- animate-pulse 애니메이션 |
| **StoreProfileSkeleton** | StoreProfileSkeleton.tsx | 가게 프로필 로딩 스켈레톤 | 없음 | - 로딩 상태 UI<br>- animate-pulse 애니메이션 |

### 2. 공통 UI 컴포넌트

| 컴포넌트명 | 경로 | 용도 | 주요 Props | 특징 |
|---|---|---|---|---|
| **Chip** | Chip.tsx | 필터 칩 | `label`, `state`, `onClick` | - selected/default 상태<br>- 호버/클릭 애니메이션<br>- 커스터마이징 가능 |
| **Badge** | Badge.tsx | 상태 뱃지 | `text`, `state`, `device` | - 5가지 상태 지원 (default, expected, finished, noShow, normal)<br>- mobile/web 디바이스 대응 |
| **Button** | `components/ui/button.tsx` | 버튼 컴포넌트 | variant, size 등 | - shadcn/ui 기반<br>- 다양한 variant 제공 |

### 3. Layout 컴포넌트

| 컴포넌트명 | 경로 | 용도 | 주요 Props | 특징 |
|---|---|---|---|---|
| **Header** | Header.tsx | 상단 헤더 | `navList`, `hasNotification`, `userName` | - 네비게이션 메뉴<br>- 알림 아이콘<br>- 드롭다운 지원 |
| **ButtomNav** | ButtomNav.tsx | 하단 네비게이션 바 | 없음 | - 5개 메뉴 항목<br>- 활성 상태 표시<br>- 라우팅 통합 |
| **CustomerHeader** | `components/layout/CustomerHeader.tsx` | 고객용 헤더 | - | - 고객 전용 헤더 레이아웃 |

### 4. Seller 관리 컴포넌트

| 컴포넌트명 | 경로 | 용도 | 주요 Props | 특징 |
|---|---|---|---|---|
| **NoShowEditPanel** | NoShowEditPanel.tsx | 노쇼 게시글 편집 패널 | `noShowData`, `onDataUpdate` | - React Hook Form 통합<br>- 수량/할인/시간 선택<br>- 가격 요약 표시 |

### 5. 커스텀 Hooks

| Hook명 | 경로 | 용도 | 반환값 | 특징 |
|---|---|---|---|---|
| **useGlobalTimer** | useGlobalTimer.ts | 글로벌 타이머 관리 | `TimeRemaining` (hours, minutes, seconds) | - 싱글톤 패턴 적용<br>- 단일 setInterval로 모든 타이머 관리<br>- 자동 구독 해제<br>- 성능 최적화 |
| **useStoresActions** | `hooks/customer/useStoresManage.ts` | 가게 목록 관리 | stores, loading, actions 등 | - React Query 통합<br>- 무한 스크롤 지원<br>- 찜하기 기능 |
| **usePaymentAction** | `hooks/customer/usePaymentAction.ts` | 결제 처리 | payment 관련 함수들 | - 실시간 결제 계산<br>- 장바구니 관리<br>- API 연동 |
| **useNoShowForm** | `hooks/useNoShowForm.ts` | 노쇼 폼 관리 | form, validation 등 | - Zod 스키마 검증<br>- React Hook Form<br>- 실시간 가격 계산 |

### 6. 주요 페이지

| 페이지 | 용도 | 특징 |
|---|---|---|
| **Customer Home** | 고객 메인 페이지 | - 주문 목록 표시<br>- 가게 목록 무한스크롤<br>- 필터링 기능<br>- 성능 최적화 적용 |
| **Store Detail** | 가게 상세 페이지 | - 가게 정보 표시<br>- 메뉴 선택<br>- 장바구니 담기 |
| **Payment** | 결제 페이지 | - 주문 내역 확인<br>- 수량 조절<br>- 결제 처리 |
| **Payment Complete** | 결제 완료 페이지 | - 주문 완료 정보<br>- 주문번호 표시 |
| **Seller Dashboard** | 판매자 대시보드 | - 주문 관리<br>- 통계 정보 |
| **No-Show Management** | 노쇼 관리 페이지 | - 노쇼 게시글 관리<br>- 생성/수정/삭제 |

### 성능 최적화 적용사항

| 항목 | 적용 기술 | 위치 | 효과 |
|---|---|---|---|
| **컴포넌트 메모이제이션** | React.memo | ReservedMenu, StoreProfile, ReservedMenuWrapper | 불필요한 리렌더링 방지 |
| **이미지 최적화** | Next.js Image | 모든 이미지 컴포넌트 | - priority 속성으로 LCP 개선<br>- lazy loading으로 초기 로딩 최적화<br>- sizes 속성으로 적절한 크기 로딩 |
| **타이머 최적화** | GlobalTimerManager | useGlobalTimer | N개 setInterval → 1개로 통합, CPU 사용량 감소 |
| **로딩 스켈레톤** | Skeleton UI | ReservedMenuSkeleton, StoreProfileSkeleton | CLS 감소, UX 개선 |
| **무한스크롤** | Intersection Observer | page.tsx | 페이지네이션 대비 부드러운 경험 |

### 상태 관리

| Store | 경로 | 용도 |
|---|---|---|
| **useCartStore** | `store/useCartStore.ts` | 장바구니 상태 관리, localStorage 연동 |
| **useNoShowStore** | `store/useNoShowStore.ts` | 노쇼 게시글 상태 관리 |
| **useReservationStore** | `store/useReservationStore.ts` | 예약 상태 관리 |
| **useAlarmStore** | `store/useAlarmStore.ts` | 알림 상태 관리 |
