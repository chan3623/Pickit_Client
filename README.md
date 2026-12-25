<div align="center">

# Pickit Client

**팝업스토어 예약 플랫폼의 웹 화면**

고객은 팝업스토어를 찾아 날짜와 회차별로 예약하고, 운영자는 팝업 등록부터 방문 처리까지 관리합니다.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1-5A29E4?logo=axios&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO_Client-4-010101?logo=socketdotio&logoColor=white)

<img src="docs/images/home.jpg" width="720" alt="Pickit 홈 화면">

</div>

## 1. 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.01.28 – 2026.03.15 (약 7주) |
| 내 역할 | **프론트엔드 대부분**, 백엔드 전체 ([chan3623](https://github.com/chan3623)) |
| 규모 | 화면 8개 (고객 4개, 운영자 4개) |
| 관련 저장소 | [Pickit_Server](https://github.com/chan3623/Pickit_Server) (NestJS API) |

상세 화면 일부는 공동 작업자가 함께 만들었습니다.

## 2. 주요 기능

| 탐색 | 상세 |
| --- | --- |
| <img src="docs/images/list.jpg" alt="팝업 목록 화면"> | <img src="docs/images/detail.jpg" alt="팝업 상세 화면"> |
| **예약** | **내 예약** |
| <img src="docs/images/reservation.jpg" alt="회차 선택 화면"> | <img src="docs/images/my-reservations.jpg" alt="내 예약 화면"> |
| **예약 관리** | **실시간 알림** |
| <img src="docs/images/manage.jpg" alt="운영자 예약 관리 화면"> | <img src="docs/images/notification.jpg" alt="고객 예약과 운영자 알림 화면"> |

- **탐색**: 상태 필터와 검색을 제공하고, 스크롤하면 목록을 이어서 불러옵니다.
- **예약**: 날짜를 고르면 회차별 예약 현황을 보여 주고, 지난 시간과 마감된 회차는 선택할 수 없습니다.
- **운영자 화면**: 팝업 등록과 수정, 조기 종료, 운영 취소, 방문 처리를 제공합니다.
- **실시간 알림**: 예약이 들어오면 운영자 화면에 바로 표시됩니다.

화면의 팝업, 계정, 예약은 시연용 가상 데이터입니다.

## 3. 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 화면 | React 19, React Router 7, CSS Modules |
| 빌드 | Vite 7 |
| 통신 | Axios, Socket.IO Client |
| 배포 | GitHub Actions, GitHub Pages |

## 4. 시스템 구조

```mermaid
flowchart LR
    U["고객 화면"] --> A["Axios 인터셉터"]
    M["운영자 화면"] --> A
    A -- "REST" --> S["Pickit Server"]
    S -- "Socket.IO 알림" --> U
    S -- "Socket.IO 알림" --> M
```

고객과 운영자는 레이아웃, 로그인 상태, 토큰을 따로 관리합니다.

## 5. 문제 해결

### 토큰이 만료돼도 재발급은 한 번만

- **문제**: 한 화면에서 여러 API를 부르다 액세스 토큰(5분)이 만료되면, 요청마다 재발급을 시도할 수 있습니다.
- **해결**: 응답 인터셉터에서 첫 번째 401만 재발급을 맡고, 나머지 요청은 대기열에서 새 토큰을 기다렸다가 다시 보냅니다. 사용자는 다시 로그인하지 않고 보던 화면을 이어서 씁니다.

코드: [`src/lib/axios.js`](src/lib/axios.js)

### 검색할 때마다 요청이 나가지 않게

- **문제**: 글자를 입력할 때마다 목록을 요청하면 불필요한 호출이 늘어납니다.
- **해결**: 입력이 400ms 멈춘 뒤에 검색하고, 목록은 `IntersectionObserver`로 마지막 항목이 보일 때만 이어서 불러옵니다.

코드: [`src/components/home/HomeList.jsx`](src/components/home/HomeList.jsx)

## 6. 실행 방법

Node.js 20 이상과 실행 중인 [Pickit Server](https://github.com/chan3623/Pickit_Server)가 필요합니다.

```bash
git clone https://github.com/chan3623/Pickit_Client.git
cd Pickit_Client
npm install
```

`.env` 파일에 서버 주소를 넣습니다.

```env
VITE_API_BASE_URL=http://localhost:3000
```

```bash
npm run dev
```

브라우저에서 <http://localhost:5173/Pickit/>을 엽니다. 운영자 화면은 <http://localhost:5173/Pickit/#/manager>입니다.

## 7. 한계와 개선 계획

| 한계 | 개선 계획 |
| --- | --- |
| 빌드 경로(`/Pickit/`)와 저장소 이름이 달라 GitHub Pages 화면이 열리지 않음 | `vite.config.js`의 `base`를 저장소 이름에 맞춤 |
| 내 예약에서 취소가 실패하는 경우가 있음 | 서버가 예약 ID를 내려주도록 함께 수정 |
| 재발급에 실패하면 대기 중인 요청이 정리되지 않음 | 실패도 대기열에 전달 |
| 자동 테스트가 없음 | 예약과 로그인 흐름부터 테스트 추가 |

## 8. 상세 자료

### 화면 목록

| 주소 | 화면 | 대상 |
| --- | --- | --- |
| `#/home` | 홈, 팝업 목록 | 고객 |
| `#/detail/:id` | 팝업 상세 | 고객 |
| `#/reservation` | 날짜와 회차 예약 | 고객 |
| `#/myreservations` | 내 예약 | 고객 |
| `#/manager` | 운영 중인 팝업 목록 | 운영자 |
| `#/reservationManage` | 예약 관리 | 운영자 |
| `#/new` | 팝업 등록 | 운영자 |
| `#/edit` | 팝업 수정 | 운영자 |

### 폴더 구조

```text
src/
├─ app/         # 앱 진입점, 라우터
├─ auth/        # 고객·운영자 로그인 상태
├─ components/  # 화면별 구성 요소
├─ layouts/     # 고객·운영자 레이아웃, 알림 연결
├─ lib/         # Axios 설정, 알림창
├─ pages/       # 화면
└─ services/    # API 호출
```
