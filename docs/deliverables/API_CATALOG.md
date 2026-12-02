# API 설계 목록

[산출물 목록](README.md) · [Notion 원본](https://app.notion.com/p/65e66eca321583aa97ea011e156a6eb4)

Notion에서 관리한 7개 도메인, 43개 API 설계 항목을 정리했습니다. 이 문서는 설계 기록이며, 현재 요청·응답 스키마는 서버 실행 후 `/swagger-ui.html`과 [Controller 소스](../../backend/src/main/java/com/oneloop)를 기준으로 확인합니다.

## 로봇 관리

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
|  | 로봇 목록 통계 | GET | /api/robots/stats | 로봇 목록 페이지에 상태별 로봇수 통계 조회 |
|  | 선택 로봇 최신 위치 조회 | GET | /api/robots/{robotId}/location | 선택한 로봇의 최신 위치를 조회하며, 순찰 중이면 현재 순찰 경로도 함께 반환합니다. |
|  | 순찰 중 로봇 위치 조회 | GET | /api/robots/locations | 대시보드 최초 표시에 필요한 순찰 중 로봇의 최신 위치와 현재 순찰 경로를 조회 |
| ROBOT-001 | 로봇 등록 | POST | /api/robots | QR/등록코드로 로봇을 시스템에 등록 |
| ROBOT-002 | 로봇 목록 조회 | GET | /api/robots | 등록된 로봇 전체 목록 조회 |
| ROBOT-003 | 로봇 상세 조회 | GET | /api/robots/{robot_id} | 로봇 기본정보, 상태, 배터리 등 상세 정보 조회 |
| ROBOT-004 | 로봇 정보 수정 | PATCH | /api/robots/{robot_id} | 로봇명 수정 |
| ROBOT-005 | 로봇 삭제 | DELETE | /api/robots/{robot_id} | 로봇 등록 해제 |
| ROBOT-006 | 로봇 위치 SSE 구독 | GET | /api/robots/location/events | 프론트가 새 위치를 계속 받아서 지도 위 로봇 위치와 이동 경로를 갱신하기 위한 API입니다. |
| ROBOT-007 | 로봇 장애물 이벤트 SSE 구독 | GET | /api/robots/obstacle-events | 자기 단지에 속한 로봇이 장애물을 만나거나 해제될 때마다 실시간으로 이벤트를 받음 |

## 순찰

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
|  | 순찰 상세 PDF 다운로드 | GET | /api/patrols/{patrolId}/pdf | 순찰 상세 PDF 다운로드 기능 |
|  | 순찰 종료 | POST |  | 순찰 강제 종료, 로봇 상태’대기중’으로 갱신, |
| PATROL-001 | 순찰 시작 | POST | /api/patrols | 순찰기록 생성, 로봇상태 '순찰중'으로 갱신 |
| PATROL-003 | 순찰 이력 목록 조회 | GET | /api/patrols | 로봇·기간·상태별 조건 조회 |
| PATROL-004 | 순찰 상세 조회 | GET | /api/patrols/{patrol_id} | 순찰 내용(+AI요약) 조회 |
| PATROL-005 | 순찰 이동 경로 조회 | GET | api/patrols/{patrolId}/path | 대시보드나 지도 화면 진입 시, 현재까지 이동한 경로를 한 번에 조회할 때 사용합니다. |

## 알림

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
| NOTI-001 | 알림 목록 조회 | GET | /api/notifications | 불법주차  이벤트 발생 시 해당 입주민 문자 알림 전송 이력 조회 |
| NOTI-002 | 알림 상세 정보 조회 | GET | /api/notifications/{notificationId} | 차주 관련 정보, 문자 내용 등 상세 정보 조회 |

## 인증/인가 및 사용자

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
| AUTH-001 | 로그인 | POST | /api/auth/signin | 로그인을 한다. |
| AUTH-002 | 회원가입 | POST | /api/auth/signup | 회원가입을 한다. |

## 지도

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
|  | sse연결 | GET | /api/map/mapping-sessions/{mappingSessionId}/events | 맵 스캔을 시작하면 프론트가 sse연결을 만든다.(스캔 상태를 받기위해) |
|  | 지도 구역 조회 | GET | /api/map/{mapId}/zones | 지도에 등록된 구역을 조회합니다. |
|  | 지도 이미지 조회 | GET | /api/map/files/{storedName: .+} | 지도 이미지를 조회합니다. |
| MAP-002 | 맵 스캔 | POST | /api/map/mapping-sessions | 맵 스캔 시작한다. |
| MAP-003 | 로봇의 지도 파일 전달 | POST | /api/map/mapping-sessions/{mappingSessionId}/map | 로봇이 SLAM 맵 생성을 완료한 후 백엔드에 지도 파일을 전달합니다. |
| MAP-005 | 지도 조회 | GET | /api/map/{mapId} | 지도를 조회합니다. |
| MAP-006 | 지도 구역 등록 | POST | /api/map/{mapId}/zones | 사용자가 지도에서 분리수거장, 주차장, 위험구역 등의 영역을 드래그하여 지정할 때 호출합니다. |

## 탐지이벤트

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
| EVENT-001 | 응급상황 이벤트 생성 | POST | /api/robot/events | 실시간, 발생 즉시 1건 전송 |
| EVENT-002 | 이벤트 일괄 생성 | POST | /api/robot/events/batch | 쓰레기탐지·분리수거장포화, 순찰종료 후 한번에 전송 |
| EVENT-002 | 차량 판별 이벤트 생성 | POST | /api/robot/vehicle-checks | 차량 판별 API (불법주차·미등록차량 전용, 순찰 종료 후 일괄) |
| EVENT-003 | 이벤트 증거자료 업로드 | POST | /api/events/{event_id}/evidence | 이벤트 발생 시 촬영한 이미지 파일 저장 |
| EVENT-004 | 이벤트 목록 조회 | GET | /api/events | 유형·처리상태·기간별 검색 |
| EVENT-005 | 이벤트 상세 조회 | GET | /api/events/{event_id} | 이벤트 상세 정보 조회 |
| EVENT-006 | 이벤트 처리상태 변경 | PATCH | /api/events/{event_id}/status | 상태 변경 + 처리이력 자동 기록 |
| EVENT-007 | 응급 이벤트 SSE 구독 | GET | /api/events/subscribe/emergency | 응급 이벤트 발생 알림 |
| EVENT-008 | 일반 이벤트 SSE 구독 | GET | /api/events/subscribe/general | 일반 이벤트 발생 알림(→ 순찰 종료 알림으로 변경) |

## 통계

| API ID | API 명칭 | method | 경로 | 설명 |
| --- | --- | --- | --- | --- |
| ANALY-001 | 전체 현황 요약 | GET | /api/analytics/events/overview | 전체 현황을 요약합니다 |
| ANALY-002 | 기간별 발생 추이 (일/주/월) | GET | /api/analytics/events/trend | 기간 단위(day/week/month)별 이벤트 발생 추이를 조회합니다. |
| ANALY-003 | 이벤트 유형별 통계 | GET | /api/analytics/events/by-type | 이벤트 유형별 건수, 비율, 증감 정보를 조회합니다. |
| ANALY-004 | 구역별 통계 | GET | /api/analytics/events/by-zone | 구역별 이벤트 발생량과 순찰 대비 발생 비율을 조회합니다. |
| ANALY-005 | 처리 상태별 통계 | GET | /api/analytics/events/by-status | 이벤트 처리 상태별 분포와 비율을 조회합니다. |
| ANALY-006 | 반복 발생 구역(Hotspot) | GET | /api/analytics/events/hotspots | 반복 발생 기준을 적용해 문제 다발 구역을 식별합니다. |
| ANALY-007 | 오탐 통계 | GET | /api/analytics/events/false-positive | 관리자 판정 결과를 기준으로 오탐률을 조회합니다. |
