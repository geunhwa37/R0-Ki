# R0-Ki — AI 순찰 로봇 관제 플랫폼

**로봇의 자율 순찰부터 이상 상황 탐지, 관리자의 확인과 대응까지 연결하는 아파트 관제 서비스입니다.**

Jetson 로봇이 LiDAR와 카메라로 단지를 순찰하고, 관리자는 웹에서 로봇의 위치·영상·탐지 이벤트를 확인합니다. 탐지 결과는 증거 이미지, 입주민 알림, 순찰 리포트로 이어집니다.

| 구분 | 내용 |
| --- | --- |
| 개발 기간 | 2026.07 – 2026.08 |
| 팀 구성 | 7인 · Frontend / Backend / IoT / AI / Infra |
| 수상 | SSAFY 공통 프로젝트 우수상 (2위) · 2026.08.10 |
| 제품 / 서버 | R0-Ki / oneloop |

[주요 기능](#주요-기능) · [전체 구조](#전체-구조) · [기술 구성](#기술-구성) · [실행과 검증](#실행과-검증) · [파트별 문서](#파트별-문서)

## 서비스 화면

![관제 웹의 지도·구역·순찰 경로 설정 화면](docs/verification/zone-editor-desktop.png)

관제 웹에서 단지 지도를 확인하고 순찰 구역과 경로를 설정합니다. 실제 로봇 운용에는 지도 생성·경로 설정·로봇 연결이 필요합니다.

## 주요 기능

| 기능 | 동작 |
| --- | --- |
| 자율 순찰·지도 생성 | LiDAR 기반 SLAM 맵핑, 구역·웨이포인트 등록, Nav2 경로 순찰 |
| 실시간 관제 | MQTT로 로봇 위치·상태를 수신하고 SSE로 웹에 반영, MJPEG 카메라 영상 제공 |
| 이상 상황 탐지 | 사람 자세·쓰레기·재활용 구역 상태·차량 번호판 탐지와 증거 이미지 기록 |
| 이벤트 처리·알림 | 관리자가 탐지 이벤트를 확인·처리하고, 차량 판정 결과에 따라 입주민에게 SMS 통지 |
| 순찰 기록·인사이트 | 순찰 이력·통계, AI 순찰 요약·주/월 인사이트, 리포트 PDF |

### 사용 흐름

1. **준비** — 관리자·단지·로봇 등록 → 맵핑 → 순찰 구역·경로 설정
2. **순찰** — 웹의 시작 요청 → 서버 명령 → 로봇 응답 → 자율 주행
3. **관제·대응** — 위치·영상 확인 → 이상 상황 탐지 → 증거·이벤트 기록 → 관리자 처리·알림
4. **종료·확인** — 실제 정지 ACK 확인 → 순찰 완료 확정 → 이력·요약 확인

## 전체 구조

```mermaid
flowchart LR
  Web["관제 웹 · React"]
  API["API 서버 · Spring Boot"]
  Broker["MQTT Broker"]
  Robot["Jetson 로봇 · ROS 2 / Nav2 / SLAM"]
  Vision["엣지 AI · YOLO / OCR"]
  DB[(MySQL)]
  External["LLM 요약 / SMS"]

  Web -->|REST · 관리자 JWT| API
  API -->|SSE 위치·이벤트| Web
  API -->|순찰·맵핑 명령| Broker
  Broker -->|command| Robot
  Robot -->|pose · status · ACK| Broker
  Broker --> API
  Robot -->|MJPEG 영상| Web
  Vision -->|ROS 탐지 결과| Robot
  Robot -->|REST · 로봇 토큰 · 탐지 이벤트| API
  API --> DB
  API --> External
```

### 파트별 역할

| 파트 | 책임 | 상세 문서 |
| --- | --- | --- |
| Frontend | 관제 대시보드·지도·영상·온보딩·통계 화면 | [Frontend README](frontend/README.md) |
| Backend | 인증·순찰 상태·이벤트·알림·실시간 연동·리포트 | [Backend README](backend/README.md) |
| IoT | 센서·구동 제어, 맵핑·주행, 명령·응답, 탐지 이벤트 전송 | [Robot README](robot/README.md) |
| AI | 엣지 객체 탐지·번호판 OCR, 서버 요약·인사이트 | [AI README](ai/README.md) |
| Infra | EC2·MQTT·서비스 배포, GitLab CI/CD, Jetson Pull OTA | [Infra README](infra/README.md) |

## 기술 구성

| 영역 | 주요 기술 |
| --- | --- |
| Web | React 18, TypeScript, Vite, Zustand, Tailwind CSS, Three.js / R3F, Recharts |
| API | Java 21, Spring Boot 4.1, Spring Security, JPA, Flyway, JWT, SSE |
| 데이터·통신 | MySQL, MQTT / Eclipse Paho, REST, MJPEG |
| Robot | Jetson Orin Nano, ESP32, YDLIDAR, ROS 2 Humble, Nav2, SLAM Toolbox |
| AI | YOLO26n, PaddleOCR, ONNX / TensorRT, GMS Chat Completions |
| 운영 | AWS EC2, Docker Compose, Nginx, Mosquitto, GitLab Runner |

모델의 학습 조건·평가 지표는 [탐지 모델 문서](ai/Yolo/docs/models.md)와 [OCR 모델 문서](ai/Ocr/docs/models.md)에 정리했습니다.

## 주요 설계

### 명령 전달과 실제 동작 완료 구분

서버의 명령 전송만으로 순찰 완료를 확정하지 않습니다. 로봇과 `commandId`가 일치하는 성공 ACK를 확인한 뒤 상태를 전환합니다. 로봇 위치·상태는 MQTT로 수집하고 SSE로 관제 화면에 전달합니다.

### 탐지 이벤트 저장과 외부 작업 분리

이벤트·알림 상태를 먼저 저장하고, 커밋 이후 전용 비동기 워커에서 SMS·AI 요약·인사이트를 처리합니다. 외부 호출 실패와 이벤트 저장을 구분해 처리 결과를 추적합니다.

### 로봇 안전 제어와 승인된 배포

로봇 런타임이 시리얼 연결을 단독으로 관리하고, 센서·AI 준비 상태와 heartbeat를 확인합니다. Robot 배포는 브랜치 병합만으로 실행하지 않으며, 버전 태그와 수동 승인 이후 Jetson이 릴리스를 검증·적용합니다.

## 실행과 검증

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

### 검증 명령

| 파트 | 명령 | 범위 |
| --- | --- | --- |
| Frontend | `npm run lint` / `npm run build` | 정적 검사·TypeScript·프로덕션 빌드 |
| Frontend | `npm run test:map-coordinates` / `npm run test:dashboard-25d` / `npm run test:display-geometry-25d` | 지도 좌표·대시보드·표시 기하 검사 |
| Backend | `./gradlew test` | 도메인·API·트랜잭션·연동 테스트 |
| Robot | `bash robot/scripts/test.sh` | 로봇 런타임의 자동 검사 |

Web 명령은 `frontend/`, Backend 명령은 `backend/`, Robot 명령은 저장소 루트에서 실행합니다. 실물 로봇의 센서·구동·통신 확인은 [Robot 운영 안내](robot/README.md)의 환경·절차를 따릅니다.

## 파트별 문서

- **서비스·API:** [Frontend](frontend/README.md), [Backend](backend/README.md)
- **로봇·AI:** [Robot](robot/README.md), [하드웨어](robot/hardware/README.md), [AI](ai/README.md), [Robot–AI ROS 계약](robot/docs/ai-ros-contract-v1.md)
- **배포·운영:** [인프라 안내](infra/README.md), [운영 절차](infra/OPERATIONS.md), [CI/CD](infra/CICD_V2_OPERATIONS.md), [Jetson 서비스·OTA](infra/jetson/README.md)
- **시연·협업:** [시연 시나리오](exec/DEMO_SCENARIO.md), [외부 서비스 설정](exec/EXTERNAL_SERVICES.md), [기존 협업 규칙](docs/collaboration.md)

## 저장소 안내

이 저장소는 SSAFY 팀 프로젝트의 전체 소스와 Git 이력을 보존해 옮긴 GitHub 사본입니다. [원본 GitLab](https://lab.ssafy.com/s15-webmobile3-sub1/S15P11E103)은 그대로 유지하며, 기존 GitLab Runner·실서버·Jetson 배포 설정은 GitHub 저장소와 자동 연결되지 않습니다.

GitHub의 일반 파일 크기 제한에 맞춰 대용량 노트북 한 경로를 Git LFS로 전환했습니다. 커밋 작성자·날짜·내용과 브랜치·태그를 보존했으며, LFS 전환에 따라 커밋 SHA는 변경됐습니다. README 정리는 이전 이력 위에 별도 커밋으로 추가했습니다.
