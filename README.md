<div align="center">

<img src="frontend/src/assets/entry/ontop-logo.webp" alt="온탑 OnTop" width="300" />

# 온탑 OnTop

### 브라우저에서 들어가는 3D 공원, 함께 앉아 노는 게임 광장

캐릭터로 공원을 걷다가 테이블에 앉아 보드·카드 게임을 하고,<br />
미니게임으로 엽전을 모아 의상을 사서 꾸미는 웹 서비스입니다.

**삼성청년SW·AI아카데미(SSAFY) 15기 자율 프로젝트 · B105**

<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square" alt="WebSocket" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=20232A" alt="React" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&amp;logo=threedotjs&amp;logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Blender-E87D0D?style=flat-square&amp;logo=blender&amp;logoColor=white" alt="Blender" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker" />
</p>

[프로젝트 소개](#1-프로젝트-소개) · [팀원 구성](#2-팀원-구성) · [서비스 화면](#3-서비스-화면) · [시스템 설계](#4-시스템-설계) · [개인 기여](#5-개인-기여--이경호) · [개발 안내](#6-개발-안내)

</div>

---

## 1. 프로젝트 소개

온라인 게임 광장은 대부분 목록에서 방을 고르는 화면입니다. **온탑**은 그 목록을 공원으로 바꿨습니다. 사용자는 캐릭터로 공원을 돌아다니다 사람이 앉아 있는 테이블을 발견하고, 옆자리에 앉아 함께 게임을 하거나 구경합니다.

| 구분 | 내용 |
| --- | --- |
| 개발 기간 | 2026.10.06–2026.11.18 (6주) |
| 팀 구성 | 6명 |
| 클라이언트 | 데스크톱 웹 브라우저(3D 공원), 관리자 웹 |
| 개인 역할 | 이경호 — **Data** (행동 로그·분석 전담) · **Character** (공용 몸 캐릭터·옷장) · Frontend 보조 |
| 운영 | 2026.11.03 정식 오픈 · 첫날 가입 202명, 활성 216명 · 누적 가입 461명 · 평일 평균 일 활성 102명 · 최대 동시 접속 68명 |

> 운영 수치는 2026.11.20 오전 운영 DB 집계입니다. 사전 테스트 가입자와 팀 테스트 계정이 포함돼 있습니다.

### 주요 기능

- **3D 공원** — 이동·달리기·점프, 근거리 채팅과 감정표현, 벤치·망원경·운동기구 같은 시설. 이동은 서버가 판정합니다.
- **테이블 게임** — 테이블에 앉아 오목, 원카드, 알까기, 과일 땡 등 보드·카드 게임을 하고, 빈자리에서는 관전합니다.
- **미니게임과 엽전** — 붕어빵, 두더지, 점프맵 등으로 엽전을 벌고 판돈·상점·뽑기에 씁니다. 지급과 차감은 원장으로 관리합니다.
- **마이룸 옷장** — 머리·얼굴·옷 세 칸에 의상을 입고 벗으며 3D로 미리 봅니다.
- **이벤트** — 주간 추첨과 점프맵 대회 등 운영 이벤트.

### 사용자 흐름

**공원 입장 → 걸어서 테이블 찾기 → 착석·게임 → 엽전 획득 → 상점·뽑기 → 옷장에서 꾸미기**

아래 기능은 **팀이 함께 만든 서비스 전체**입니다. 이경호가 직접 맡은 범위는 [개인 기여](#5-개인-기여--이경호)에서 구분합니다.

---

## 2. 팀원 구성

| 최상진 | 장대산 | 장미지 | 임건애 | 박재욱 | 이경호 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [@jin2v2](https://lab.ssafy.com/jin2v2) | [@diqkraud](https://lab.ssafy.com/diqkraud) | | | | [@rudgh8182](https://lab.ssafy.com/rudgh8182) |

---

## 3. 서비스 화면

### 공원과 지도

공원 곳곳의 테이블과 시설을 걸어서 찾습니다. 지도에서 장소를 누르면 길을 안내하고, 다른 이용자를 누르면 닉네임을 보여줍니다.

| 공원 | 공원 지도 |
| :---: | :---: |
| <img src="docs/readme-assets/ontop-park.jpg" width="420" alt="공원에 서 있는 캐릭터와 돌 테이블, 주변 채팅창과 조작 안내" /> | <img src="docs/readme-assets/ontop-map.jpg" width="420" alt="번호가 매겨진 공원 지도와 장소 바로가기 목록" /> |

### 마이룸 옷장

남녀 캐릭터가 기본 체형 하나를 공유하고, 머리·얼굴·옷을 부위별로 따로 입습니다. 카드를 한 번 누르면 3D로 미리 보고, 세트는 한 번에 입습니다.

| 장군 세트 미리보기 | 사또 세트 |
| :---: | :---: |
| <img src="docs/readme-assets/ontop-wardrobe-general.jpg" width="420" alt="마이룸에서 장군 세트를 미리 보는 캐릭터와 옷장 목록" /> | <img src="docs/readme-assets/ontop-wardrobe-satto.jpg" width="420" alt="사또 의상을 입은 캐릭터와 옷장 목록" /> |

### 의상 뽑기

미니게임으로 모은 엽전으로 뽑기권을 사서 캡슐을 엽니다. 남은 보상 수가 공개되고, 이미 가진 의상이 나오면 엽전으로 돌려받습니다.

| 뽑기 화면 | 당첨 결과 |
| :---: | :---: |
| <img src="docs/readme-assets/ontop-gacha.jpg" width="420" alt="등급별 캡슐과 남은 보상 수가 보이는 의상 뽑기 화면" /> | <img src="docs/readme-assets/ontop-gacha-result.jpg" width="420" alt="A급 캡슐 당첨 결과 창" /> |

> 운영 서비스와 로컬 실행 화면에서 캡처했습니다. 화면의 닉네임과 엽전 수는 테스트 값입니다.

---

## 4. 시스템 설계

### 서비스 구성

```mermaid
flowchart LR
  U[브라우저<br/>React · Three.js] -->|정적 파일| V[Vercel]
  U -->|REST · WebSocket| N[Nginx]
  subgraph APP[PROD-APP · EC2]
    N --> B[Spring Boot<br/>게임 판정 · 물리 · 정산]
  end
  subgraph DB[PROD-DB · EC2]
    M[(MySQL 8.4)]
  end
  B -->|WireGuard 내부망| M
  J[Jenkins · DEV-CI] -->|빌드 · 테스트 · DEV 배포| APP
  P[Prometheus · Grafana] -.-> B
```

- 프론트는 Vercel, 백엔드는 EC2의 Docker Compose, 운영 DB는 별도 EC2에서 실행합니다.
- 운영 DB의 3306 포트와 앱의 8080 포트는 인터넷에 열지 않고, 앱은 WireGuard 내부 주소로 DB에 접속합니다.
- 이동·경기 결과·지급은 모두 **서버가 판정**합니다. 클라이언트 물리는 예측용입니다.

<details>
<summary><b>행동 로그 수집부터 분석까지의 데이터 흐름</b></summary>

<br />

```mermaid
flowchart LR
  G[게임 처리<br/>성공한 행동만] -->|큐에 넣기만| Q[메모리 큐]
  C[클라이언트<br/>묶음 전송 API] --> Q
  Q -->|전용 스레드<br/>1초 또는 500건| L[(행동 로그 테이블)]
  L -.->|매일 백업| BK[백업 파일]
  BK -->|SHA-256 확인 후 복원<br/>--network none| R[(격리 MySQL)]
  R --> A[분석 쿼리 39개]
  A -->|집계 JSON만| AD[관리자 집계 API]
```

운영 DB에는 직접 쿼리하지 않습니다. 백업을 네트워크가 끊긴 컨테이너에 복원해 분석하고, 팀에는 날짜·게임·수치만 담은 집계를 공유합니다.

</details>

### 프로젝트 전체 기술

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, WebSocket, Spring Security, Spring Data JPA, Flyway, Spring AI, Micrometer |
| Frontend | React 19, TypeScript, Vite, Zustand |
| 3D 및 물리 | Three.js, React Three Fiber, Rapier(클라이언트), dyn4j · Bullet(서버) |
| Database | MySQL 8.4 |
| Test | JUnit 5, Vitest, Playwright |
| Data | SQL(윈도 함수·JSON_TABLE·CTE), Python |
| Character | Blender(Python 스크립트), glTF |
| Infrastructure | AWS EC2 · S3, Docker Compose, Nginx, Vercel, Jenkins, WireGuard, Prometheus, Grafana |

팀 전체 기술 목록입니다. 개인이 직접 작성한 범위와는 구분합니다.

---

## 5. 개인 기여 — 이경호

**"사용자가 어디서 떠나고 어디에 모이는가"** 에 답할 행동 로그와 분석 체계를 혼자 맡았고, 남녀가 기본 체형 하나를 공유하는 캐릭터와 부위별 옷장을 만들었습니다.

| 영역 | 직접 수행한 작업 |
| --- | --- |
| 행동 로그 수집 | 분석 질문 9개에서 거꾸로 정한 서버 이벤트 28종, 메모리 큐 + 전용 스레드 배치 저장, 유실 사유별 지표, 이동 좌표 1초 표본, 클라이언트 묶음 수집 API |
| 분석 | 분석 쿼리 39개(깔때기·재방문·구역 통행·막힘 지점·엽전 경제·미니게임), 손 계산 정답 42건과 비교하는 검증 도구, 관리자 집계 API |
| 매크로 판별 | 미니게임 반응 시간 분포로 자동화 사용 의심 회원을 가려내는 쿼리, 게임별 신호를 한 줄로 모으는 쿼리 |
| 캐릭터·옷장 | 공용 몸 + 부위 의상 겹쳐 입기, 의상이 덮는 맨몸 숨기기, 머리·얼굴·옷 3칸 옷장, 의상 제작 Blender 스크립트 22개, 의상 3벌·NPC 2종 |
| Frontend | 마우스 시점 감도와 튀는 입력 무시, 뽑기권 여러 장 구매·키보드 조작, 울타리 모서리 점프 예측 수정 |

| 지표 | 값 |
| --- | --- |
| 직접 작성한 커밋 | 159개 (dev 비머지 커밋 1,791개 중) |
| dev에 머지된 브랜치 | 32건 |
| 추가한 테스트 | 백엔드 94개 · 프론트엔드 70개 |

### 주요 문제 해결과 검증

#### 로그를 남겨도 게임은 느려지지 않게

테이블 처리는 `synchronized` 안에서 돌고 이동 좌표는 물리 tick에서 나옵니다. 그 안에서 DB에 쓰면 모든 사용자의 처리가 함께 밀립니다. 호출부는 **메모리 큐에 넣기만** 하고 전용 스레드가 1초 또는 500건마다 묶어 저장하도록 했습니다. 큐가 80% 차면 가치가 낮은 위치 좌표부터 버리고, 버린 양은 **사유별 Micrometer 지표**로 셉니다. 로거의 예외는 게임 쪽으로 던지지 않습니다.

#### 분석 쿼리가 맞는지 확인하는 방법

쿼리는 조인이 행을 부풀리거나 시간대가 하루 밀려도 숫자를 냅니다. 빈 DB에 **백엔드의 실제 Flyway 마이그레이션**을 적용하고 작은 시나리오를 넣은 뒤, 손으로 계산한 정답 42건과 결과를 비교하는 `verify.py`를 첫날부터 함께 만들었습니다. 깔때기 쿼리의 행 부풀림, 금액 필드가 없을 때의 NULL 합계, `JSON_TABLE`과 CTE 병합 오류를 여기서 잡았습니다.

#### 점프 구간 판정 쿼리 96초 → 5.3초

위치 표본마다 그 회원의 도전 판을 훑는 `EXISTS`라 표본 수 × 판 수에 비례해 느렸습니다. 표본과 도전 시작(+1)·끝(−1)을 회원별 시간순으로 한 번 정렬하고 **누적 합이 0보다 크면 도전 중**으로 보도록 바꿨습니다. 위치 표본 50만 행·도전 1,500판에서 같은 결과로 96초가 5.3초가 됐습니다.

#### 미니게임 매크로 판별

붕어빵 고득점이 갑자기 늘었을 때, 굽기 신호 뒤 뒤집기까지의 반응 시간을 봤습니다. 150ms 미만에 뒤집은 비율이 한 회원은 90% 이상, 다른 사람들은 0~8%였고, 해당 회원이 자동화 도구 사용을 인정해 기준이 확인됐습니다. 저장소에는 회원 번호 기준 쿼리만 두고 닉네임이 들어간 상세는 올리지 않았습니다.

#### 울타리 모서리에서 점프가 거부되던 문제

클라이언트 물리는 모서리를 접지로 보는데 서버는 그 위치를 받쳐 주지 않아 점프가 거부되고 공중에 멈췄습니다. 서버를 느슨하게 하지 않고, 클라이언트가 **서버와 같은 기준**(캡슐을 0.17m 내려 걷는 면에 닿는지)으로 받침을 확인한 뒤에만 점프하도록 예측을 맞췄습니다. 접촉 기록 재생 테스트 4건을 추가했습니다.

<details>
<summary><b>검증 범위</b></summary>

- 로그 수집 기반은 단위 테스트와 DEV 적재 확인까지 했습니다. 게임 처리 지연을 부하로 측정하지는 않았습니다.
- 분석 쿼리의 정확성은 작은 시나리오의 손 계산 정답 기준입니다. 팀원 테스트 계정은 실제 데이터에서 걸러내지 않았습니다.
- 96초 → 5.3초는 당시 커밋에 기록한 같은 데이터 기준 측정입니다.
- 관리자 집계 JSON은 수동으로 만들어 게시합니다.

</details>

---

## 6. 개발 안내

### 저장소 구조

```text
backend/     Spring Boot REST · WebSocket · JPA · Flyway
frontend/    React · Vite · Three.js 공원과 게임 UI
analytics/   행동 로그 분석 쿼리와 검증 도구
tools/       캐릭터 · 의상 제작 스크립트(Blender)
infra/       DEV · PROD Compose, Nginx, Jenkins, 운영 DB, 모니터링
docs/        API와 기능별 운영 계약
exec/        포팅 매뉴얼과 시연 시나리오
```

<details>
<summary><b>Backend 로컬 개발</b></summary>

JDK 21을 사용합니다. Windows에서는 `gradlew.bat`를 사용합니다.

```bash
cd backend
./gradlew test
./gradlew bootJar
```

</details>

<details>
<summary><b>Frontend 로컬 개발</b></summary>

Node.js 24와 pnpm 11을 사용합니다.

```bash
corepack enable
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

```bash
pnpm test
pnpm typecheck
pnpm build
```

</details>

| 문서 | 내용 |
| --- | --- |
| `exec/포팅_매뉴얼.md` | 빌드, 배포와 DB 복원 |
| `exec/시연_시나리오.md` | 발표·시연 순서 |
| `docs/api/README.md` | Swagger UI와 OpenAPI 명세 |
| `docs/api/websocket.md` | WebSocket 연결·메시지 계약 |
| `docs/behavior-log.md` | 행동 로그 설계 |
| `analytics/README.md` | 분석 쿼리와 검증 도구 실행 |
| `docs/character-outfits.md` | 캐릭터와 의상 제작 |

> 이 저장소는 팀 GitLab 저장소의 사본입니다. 실제 회원 데이터가 담긴 DB 덤프(`exec/db-dumps/*.sql.gz`)와 100MB를 넘는 작업용 GLB 한 개는 전체 이력에서 제외했습니다.

---

<p align="center"><b>공원에서 만나, 테이블에서 함께 — 온탑</b></p>
