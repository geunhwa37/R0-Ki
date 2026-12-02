<div align="center">

<img src="docs/media/cover.png" alt="R0-Ki · Robot Keeper AI" width="780" />

# R0-Ki

**아파트 단지를 위한 AI 자율 순찰 로봇 & 실시간 관제 서비스**

<img src="https://img.shields.io/badge/SSAFY-공통_프로젝트_우수상-2563EB?style=flat-square" alt="SSAFY 공통 프로젝트 우수상" />

**2026.07 – 2026.08** &nbsp; | &nbsp; **7인 팀 프로젝트** &nbsp; | &nbsp; **AIoT · Web**

[소개 영상](#서비스-소개-영상) &nbsp; · &nbsp; [시연 시나리오](exec/DEMO_SCENARIO.md) &nbsp; · &nbsp; [기술 문서](docs/TECHNICAL_OVERVIEW.md)

</div>

---

## 목차

[프로젝트 소개](#프로젝트-소개) · [팀 구성](#팀-구성) · [기술 스택](#기술-스택) · [시스템 아키텍처](#시스템-아키텍처) · [주요 기능](#주요-기능) · [아키텍처 & 기술 특징](#아키텍처--기술-특징) · [프로젝트 산출물](#프로젝트-산출물)

## 프로젝트 소개

**R0-Ki는 아파트 단지의 주차 이상·쓰레기·응급상황을 탐지하는 AI 자율 순찰 로봇과 웹 관제 서비스입니다.**

로봇의 위치와 현장 영상을 실시간으로 확인하고, 탐지 이벤트 처리부터 순찰 보고서와 AI 요약까지 하나의 화면에서 관리합니다.

| 순찰 | 탐지 | 기록 |
| :---: | :---: | :---: |
| LiDAR·SLAM 지도와 Nav2 자율주행 | 차량·쓰레기·사람 자세 인식 | 이벤트 이력·순찰 보고서·AI 요약 |

## 팀 구성

<table align="center">
<tr>
<td align="center" width="210">
<img src="docs/media/team/an-seongyun.png" alt="안성윤 팀원 합성 사진" width="140" /><br />
<strong>안성윤</strong><br />
<sub>팀장 · IoT</sub>
</td>
<td align="center" width="210">
<img src="docs/media/team/hwang-hyeyoung.png" alt="황혜영 팀원 합성 사진" width="140" /><br />
<strong>황혜영</strong><br />
<sub>Backend</sub>
</td>
<td align="center" width="210">
<img src="docs/media/team/park-eunseo.png" alt="박은서 팀원 합성 사진" width="140" /><br />
<strong>박은서</strong><br />
<sub>Frontend</sub>
</td>
<td align="center" width="210">
<img src="docs/media/team/lee-geunhwa.png" alt="이근화 팀원 합성 사진" width="140" /><br />
<strong>이근화</strong><br />
<sub>Backend</sub>
</td>
</tr>
</table>

<table align="center">
<tr>
<td align="center" width="210">
<img src="docs/media/team/kim-kangmin.png" alt="김강민 팀원 합성 사진" width="140" /><br />
<strong>김강민</strong><br />
<sub>AI</sub>
</td>
<td align="center" width="210">
<img src="docs/media/team/lee-songmin.png" alt="이송민 팀원 합성 사진" width="140" /><br />
<strong>이송민</strong><br />
<sub>IoT · Infra</sub>
</td>
<td align="center" width="210">
<img src="docs/media/team/moon-seongung.png" alt="문성웅 팀원 합성 사진" width="140" /><br />
<strong>문성웅</strong><br />
<sub>Frontend · AI</sub>
</td>
</tr>
</table>

## 기술 스택

### Frontend

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" /> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />

Zustand · Three.js / React Three Fiber · Recharts

### Backend

<img src="https://img.shields.io/badge/Java%2021-E76F00?style=flat-square" alt="Java 21" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT" />

Spring Security · JPA · Flyway · JWT · SSE

### Robot · AI

<img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" /> <img src="https://img.shields.io/badge/NVIDIA%20Jetson-76B900?style=flat-square&logo=nvidia&logoColor=black" alt="NVIDIA Jetson" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />

ESP32 · YDLIDAR · SLAM Toolbox · Nav2 · YOLO26n · PaddleOCR · ONNX / TensorRT

### Infra

<img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square" alt="AWS EC2" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" /> <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI" />

Docker Compose · Mosquitto · Jetson Pull OTA

## 시스템 아키텍처

<img src="docs/media/architecture.svg" alt="R0-Ki 시스템 아키텍처: 관제 웹, API 서버, MQTT, 로봇과 엣지 AI" width="900" />

| 연결 | 역할 |
| --- | --- |
| MQTT | 로봇 명령·위치·상태·처리 결과 전달 |
| SSE | 관제 웹에 위치·상태 변화와 알림 전달 |
| REST | 관리자 기능·탐지 이벤트 저장·차량 판정 |
| MJPEG | 로봇 카메라 영상 스트리밍 |

## 주요 기능

### 01. 지도 생성 · 순찰 경로 설정

로봇으로 지도를 생성하고, 관제 웹에서 주차 구역·순찰 구역과 웨이포인트를 설정합니다. 저장한 지도와 경로를 실제 순찰에 연결합니다.

<details>
<summary>지도 설정 화면 보기</summary>

<p align="center"><img src="docs/media/screens/map-setup.svg" alt="지도와 순찰 구역 설정" width="560" /></p>

</details>

### 02. 자율 순찰 · 실시간 관제

관리자가 순찰을 시작하면 로봇이 지정된 경로를 이동합니다. 웹에서 현재 위치·배터리·동작 상태와 카메라 영상을 확인하고, 필요한 경우 순찰을 정지합니다.

<p align="center"><img src="docs/media/screens/dashboard.svg" alt="로봇 위치·상태·이벤트를 확인하는 관제 대시보드" width="560" /></p>

### 03. 차량 · 환경 · 응급상황 탐지

| 탐지 대상 | 제공 기능 |
| --- | --- |
| 차량 | 번호판 인식 후 등록 차량·주차 구역과 비교해 미등록·주차 이상 판정 |
| 쓰레기·분리수거장 | 무단 투기 쓰레기와 분리수거함 포화 탐지 |
| 사람 자세 | 쓰러진 사람 등 확인이 필요한 장면 탐지 및 긴급 이벤트 전달 |

### 04. 이벤트 확인 · 처리 · 알림

탐지한 상황을 증거 이미지·위치·시간과 함께 조회하고 처리 상태를 관리합니다. 긴급 상황은 관제 화면에 알리고, 차량 판정 결과에 따라 입주민에게 SMS를 보냅니다. 발송 내역도 확인할 수 있습니다.

<p align="center"><img src="docs/media/screens/event-detail.svg" alt="현장 증거와 이벤트 상세 정보" width="560" /></p>

<p align="center"><img src="docs/media/screens/emergency-alert.svg" alt="응급상황 긴급 알림" width="560" /></p>

### 05. 순찰 이력 · 보고서

순찰별 이동 경로, 발생 이벤트와 AI 요약을 조회합니다. 보고서를 PDF로 내려받아 순찰 기록을 공유할 수 있습니다.

<p align="center"><img src="docs/media/screens/patrol-report.svg" alt="순찰 경로·이벤트·요약을 담은 보고서" width="560" /></p>

### 06. 통계 분석 · AI 인사이트

기간·유형·구역별 이벤트 발생 추이와 처리 현황을 확인합니다. 집계된 데이터를 바탕으로 주·월 단위 AI 인사이트를 제공합니다.

<p align="center"><img src="docs/media/screens/statistics.svg" alt="기간별 이벤트 발생과 처리 현황 통계" width="560" /></p>

<details>
<summary>AI 인사이트 화면 보기</summary>

<p align="center"><img src="docs/media/screens/ai-insight.svg" alt="통계를 바탕으로 생성한 AI 인사이트" width="560" /></p>

</details>

<details>
<summary><strong>관리 기능 더 보기</strong></summary>

- 관리자 회원가입·로그인과 단지 온보딩
- 로봇 등록·정보 수정·상태 확인
- 입주민·차량 등록 정보 관리
- 지도 관리와 순찰 구역·웨이포인트 편집

</details>

## 아키텍처 & 기술 특징

### LiDAR·SLAM·Nav2 기반 자율 순찰

- LiDAR 거리 정보를 SLAM Toolbox에 연결해 주변 공간의 2D 지도와 로봇 위치 생성
- Nav2가 계획한 웨이포인트 경로를 조향·바퀴 제어로 연결해 자율 순찰 수행
- 로봇 좌표를 관제 지도에 투영해 위치·이동 경로·탐지 지점 표시

### YOLO·객체 추적·OCR 기반 현장 인식

- YOLO로 사람 자세·쓰레기·분리수거함 상태·번호판 영역을 탐지하고, 객체 추적으로 동일 대상 연결
- PaddleOCR로 번호판 문자를 인식하고, 여러 프레임의 신뢰도와 다수결을 반영해 최종 문자열 결정
- 카메라 방향·LiDAR 거리로 차량 위치를 계산하고, 서버에서 등록 차량·주차 구역과 비교

### MQTT·SSE 기반 실시간 관제

- MQTT로 서버와 로봇 사이의 순찰 명령·위치·상태·처리 결과(ACK)를 양방향 전달
- SSE로 로봇 상태 변화와 긴급 이벤트를 관제 웹에 실시간 전송
- 카메라 영상은 MJPEG 스트리밍, 탐지 이벤트 저장과 차량 판정은 REST API로 처리

### 순찰 데이터 기반 비동기 알림·AI 요약

- 순찰·탐지 이벤트를 DB에 저장하고, 트랜잭션 커밋 이후 전용 워커에서 SMS·AI 작업 실행
- 순찰별 경로와 이벤트 기록을 바탕으로 AI 요약을 생성해 보고서에 제공
- 기간·유형·구역별 통계 집계를 입력으로 주·월 단위 AI 인사이트 생성

[핵심 기술 상세](docs/TECHNICAL_OVERVIEW.md) · [탐지 모델 평가](ai/Yolo/docs/models.md) · [OCR 모델 평가](ai/Ocr/docs/models.md)

## 프로젝트 산출물

<details>
<summary><strong>발표 자료 · 시연</strong></summary>

<img src="docs/media/cover.png" alt="최종 발표 자료 표지" width="560" />

[최종 발표 PDF · 106쪽](docs/deliverables/assets/presentation.pdf)

**시연 흐름**

순찰 시작 → 차량 판정 → 쓰레기 탐지 → 긴급 이벤트 확인 → 순찰 종료 → 보고서 조회

[전체 시연 시나리오](exec/DEMO_SCENARIO.md)

</details>

[요구사항 정의서 ↗](https://app.notion.com/p/39d66eca32158024acbbc6ae3ff67a32)


<details>
<summary><strong>화면 설계 · 바로 보기</strong></summary>

<img src="docs/media/dashboard.jpg" alt="관제 화면" width="760" />

| 화면 | 역할 |
| --- | --- |
| 온보딩 | 계정·단지·로봇 등록, 지도 생성과 경로 설정 |
| 관제 대시보드 | 로봇 위치·영상·이벤트 확인, 순찰 시작·정지 |
| 이벤트 | 현장 증거·위치·시간 조회와 처리 상태 관리 |
| 순찰 이력·보고서 | 이동 경로·탐지 이벤트·AI 요약 확인 |
| 통계 | 기간·유형·구역별 집계와 AI 인사이트 |

[화면 설계 노션 원문 ↗](https://app.notion.com/p/34e66eca32158297ab0881916517b6e2) · [화면 설계 PDF](docs/deliverables/assets/wireframes.pdf)

</details>

<details>
<summary><strong>데이터베이스 설계 · 관계도 보기</strong></summary>

팀 ERD와 현재 저장소의 외래키 관계를 확인할 수 있습니다.

[팀 ERDCloud](https://www.erdcloud.com/d/kTTyfAJtEm6TKszvf)

```mermaid
flowchart LR
  apartment_complexes -->|apartment_complex_id| analytics_ai_insights
  apartment_complexes -->|apartment_complex_id| mapping_sessions
  apartment_complexes -->|apartment_complex_id| members
  apartment_complexes -->|apartment_complex_id| patrol_maps
  apartment_complexes -->|apartment_complex_id| patrol_robots
  apartment_complexes -->|apartment_complex_id| residents
  checkpoints -->|zone_id| navigation_waypoints
  checkpoints -->|checkpoint_id| patrol_checkpoint_visits
  detected_events -->|event_id| event_evidence
  detected_events -->|event_id| event_processing_history
  detected_events -->|event_id| notifications
  members -->|processing_member_id| event_processing_history
  patrol_maps -->|active_map_id| apartment_complexes
  patrol_maps -->|map_id| checkpoints
  patrol_maps -->|result_map_id| mapping_sessions
  patrol_maps -->|map_id| navigation_waypoints
  patrol_maps -->|map_id| patrols
  patrol_robots -->|robot_id| detected_events
  patrol_robots -->|robot_id| mapping_sessions
  patrol_robots -->|robot_id| patrols
  patrols -->|patrol_id| detected_events
  patrols -->|patrol_id| patrol_ai_summaries
  patrols -->|patrol_id| patrol_checkpoint_visits
  patrols -->|patrol_id| route_positions
  residents -->|recipient_resident_id| notifications
  residents -->|resident_id| registered_vehicles
```


| 테이블 | 최초 정의 |
| --- | --- |
| apartment_complexes | V1__create_initial_schema.sql |
| members | V1__create_initial_schema.sql |
| residents | V1__create_initial_schema.sql |
| registered_vehicles | V1__create_initial_schema.sql |
| patrol_maps | V1__create_initial_schema.sql |
| checkpoints | V1__create_initial_schema.sql |
| patrol_robots | V1__create_initial_schema.sql |
| patrols | V1__create_initial_schema.sql |
| route_positions | V1__create_initial_schema.sql |
| detected_events | V1__create_initial_schema.sql |
| event_evidence | V1__create_initial_schema.sql |
| event_processing_history | V1__create_initial_schema.sql |
| notifications | V1__create_initial_schema.sql |
| patrol_ai_summaries | V1__create_initial_schema.sql |
| patrol_checkpoint_visits | V5__create_patrol_checkpoint_visits.sql |
| mapping_sessions | V9__create_mapping_sessions.sql |
| analytics_ai_insights | V13__create_analytics_ai_insights.sql |
| navigation_waypoints | V15__create_navigation_waypoints.sql |


[DB 설계 상세](docs/deliverables/DATABASE.md)

</details>

[API 명세서 ↗](https://app.notion.com/p/65e66eca321583aa97ea011e156a6eb4)


[기능 테스트 시나리오·결과 ↗](https://app.notion.com/p/3b366eca3215809ba3dace62bb85b8ae)


<details>
<summary><strong>포팅 · 배포 · 운영 문서</strong></summary>

- [포팅 매뉴얼](exec/README.md)
- [외부 서비스 설정](exec/EXTERNAL_SERVICES.md)
- [운영 절차](infra/OPERATIONS.md)
- [CI/CD](infra/CICD_V2_OPERATIONS.md) · [Jetson OTA](infra/jetson/README.md)

</details>

<details>
<summary>디렉터리 구조</summary>

```text
R0-Ki/
├── frontend/   # 관제 웹
├── backend/    # API · 이벤트 · 보고서
├── robot/      # 자율주행 · 하드웨어 제어
├── ai/         # 탐지·OCR 학습과 평가
├── infra/      # 서버 배포 · CI/CD · Jetson OTA
├── exec/       # 시연 · 외부 서비스 설정
└── docs/       # 기술 문서 · 화면·영상 자료
```

</details>

## 실행 방법

<details>
<summary><strong>저장소 받기 · Web · Backend 실행</strong></summary>

### 저장소 받기

일부 AI 노트북은 Git LFS로 관리합니다. Git과 Git LFS를 준비한 뒤 내려받습니다.

```bash
git lfs install
git clone https://github.com/geunhwa37/R0-Ki.git
cd R0-Ki
git lfs pull
```

### Web

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

Backend 주소 등 로컬 설정은 [Frontend 실행 안내](frontend/README.md)를 참고합니다.

### Backend

Java 21과 MySQL·MQTT를 준비하고, [환경 변수 예시](.env.example)를 참고해 환경 변수 또는 Git에서 제외된 `application-secret.yml`로 설정을 주입합니다. 메일·GMS·SMS는 사용하는 기능에 맞는 외부 서비스 설정이 필요합니다.

```bash
cd backend
./gradlew bootRun
# Windows: gradlew.bat bootRun
```

API 문서: 서버 실행 후 `/swagger-ui.html`. [Backend 상세 안내](backend/README.md)

</details>

<details>
<summary><strong>파트별 검증 명령</strong></summary>


| 파트 | 명령 | 범위 |
| --- | --- | --- |
| Frontend | `npm run lint` / `npm run build` | 정적 검사·TypeScript·프로덕션 빌드 |
| Frontend | `npm run test:map-coordinates` / `npm run test:dashboard-25d` / `npm run test:display-geometry-25d` | 지도 좌표·대시보드·표시 기하 검사 |
| Backend | `./gradlew test` | 도메인·API·트랜잭션·연동 테스트 |
| Robot | `bash robot/scripts/test.sh` | 로봇 런타임의 자동 검사 |

Web 명령은 `frontend/`, Backend 명령은 `backend/`, Robot 명령은 저장소 루트에서 실행합니다. 실물 로봇의 센서·구동·통신 확인은 [Robot 운영 안내](robot/README.md)의 환경·절차를 따릅니다.

</details>

## 서비스 소개 영상

<p class="video-fallback" align="center">
<a href="docs/media/intro.mp4"><img src="docs/media/intro-preview.gif" alt="R0-Ki 소개 영상 미리보기 · 클릭하면 전체 영상 재생" width="640" /><br /><strong>▶ 소개 영상 재생 · 1분 38초</strong></a>
</p>
