# 데이터베이스 설계

[산출물 목록](README.md) · [팀 ERDCloud 원본](https://www.erdcloud.com/d/kTTyfAJtEm6TKszvf) · [Notion 설계 페이지](https://app.notion.com/p/a9466eca32158387ade7814c008ef3dc)

아래 관계도는 저장소의 Flyway V1–V20에서 생성 테이블과 외래키를 추출해 재구성한 외래키 관계 개요입니다. 상세 ERD는 팀 ERDCloud 원본을 참고합니다. 세부 컬럼·제약·변경 이력은 [마이그레이션 SQL](../../backend/src/main/resources/db/migration)을 기준으로 확인합니다.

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

## 테이블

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
