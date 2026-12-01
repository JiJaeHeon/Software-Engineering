# ERD v3.1 - N:N 협업 반영본 - 아파트 AI 컴패니언 로봇 통합 플랫폼

## 1. 범위와 가정
- 공용 로봇 6종 + 세대 컴패니언으로 통일한다. ROBOT_TYPE은 7개 종류를 표현하며 ROBOT은 개별 로봇을 표현한다.
- 기존 28개 엔티티를 유지한다. 월패드는 세대 컴패니언의 대체 접점으로 별도 엔티티를 만들지 않는다.
- 로봇 내부 센서·모터 설계는 제외한다. 중앙 플랫폼을 통한 정보 교환을 대상으로 한다.
- 출입문·엘리베이터·충전기는 연동 가능한 환경을 가정하되 실제 연동은 검증되지 않았다.
- nullable FK는 선택적 관계로 표현한다. 추가 컬럼 및 상태값은 채택된 기능을 표현하기 위한 ERD 설계 결정이며 CD·SRS 담당자와 교차 검토한다.

- N:N 협업은 EVENT·TASK 및 MESSAGE를 통해 표현하며 개별 TASK의 수행 로봇은 최대 한 대이다. 기존 28개 엔티티를 유지한다.

## 2. ERD

```mermaid
erDiagram
    COMPLEX ||--o{ HOUSEHOLD : "단지 보유"
    COMPLEX ||--o{ AREA : "구역 포함"
    HOUSEHOLD ||--o{ RESIDENT : "거주"
    RESIDENT ||--o{ CONSENT : "동의"
    HOUSEHOLD ||--o{ VISIT_RESERVATION : "예약"
    VISITOR ||--o{ VISIT_RESERVATION : "예약자"
    VISITOR ||--o{ VISIT : "방문"
    HOUSEHOLD ||--o{ VISIT : "방문받음"
    VISIT_RESERVATION |o--o{ VISIT : "연결"
    ROBOT ||--o{ VISIT : "응대"
    VISIT ||--o{ ACCESS_APPROVAL : "승인요청"
    RESIDENT ||--o{ ACCESS_APPROVAL : "승인자"
    ACCESS_APPROVAL |o--o{ ACCESS_LOG : "개방요청"
    EXTERNAL_SYSTEM ||--o{ ACCESS_LOG : "대상"
    ROBOT_TYPE ||--o{ ROBOT : "분류"
    AREA ||--o{ ROBOT : "담당"
    HOUSEHOLD |o--o{ ROBOT : "세대 컴패니언"
    AREA ||--o{ AREA_CONTROL : "통제"
    ROBOT |o--o{ TASK : "수행"
    ADMIN |o--o{ TASK : "지시"
    COMPLAINT |o--o{ TASK : "유발"
    EVENT |o--o{ TASK : "유발"
    AREA ||--o{ TASK : "대상 구역"
    ROBOT ||--o{ EVENT : "발생"
    AREA ||--o{ EVENT : "위치"
    ROBOT ||--o{ MESSAGE : "발신"
    ROBOT ||--o{ MESSAGE : "수신"
    TASK |o--o{ MESSAGE : "관련"
    EVENT |o--o{ MESSAGE : "공유 원인"
    EVENT |o--o{ EVENT : "대표 이벤트"
    TASK |o--o{ TASK : "재배정 원본"
    HOUSEHOLD ||--o{ NOTIFICATION : "수신"
    ROBOT |o--o{ NOTIFICATION : "전달"
    EVENT |o--o{ NOTIFICATION : "원인"
    ROBOT ||--o{ CONVERSATION : "대화"
    RESIDENT |o--o{ CONVERSATION : "대화"
    HOUSEHOLD ||--o{ COMPLAINT : "접수"
    ROBOT |o--o{ COMPLAINT : "접수"
    ADMIN |o--o{ COMPLAINT : "담당"
    EVENT |o--o{ COMPLAINT : "제보"
    ADMIN ||--o{ NOTICE : "게시"
    RESIDENT ||--o{ ESCORT : "요청"
    TASK ||--o{ ESCORT : "작업"
    HOUSEHOLD |o--o{ VEHICLE : "소유"
    AREA ||--o{ PARKING_SPOT : "포함"
    EVENT ||--o{ PARKING_VIOLATION : "이벤트"
    VEHICLE |o--o{ PARKING_VIOLATION : "대상"
    PARKING_SPOT |o--o{ PARKING_VIOLATION : "위치"
    VEHICLE ||--o{ EV_CHARGE : "충전"
    ROBOT ||--o{ EV_CHARGE : "지원"
    HOUSEHOLD ||--o{ PARCEL : "수령"
    ROBOT |o--o{ PARCEL : "운반"
    TASK |o--o{ PARCEL : "최근 작업"
    PARCEL |o--o{ TASK : "배송 이력"
    TASK |o--o{ ACCESS_LOG : "외부 요청"
    RESIDENT |o--o{ NOTIFICATION : "확인자"
    RESIDENT |o--o{ COMPLAINT : "제출자"
    COMPLEX {
        int complex_id PK
        string name
    }
    HOUSEHOLD {
        int household_id PK
        int complex_id FK
        string building "동"
        string unit "호수"
        bool callable "호출 가능 여부"
        bool absent "부재 여부"
        string receive_pref "희망 수령 방식"
    }
    RESIDENT {
        int resident_id PK
        int household_id FK
        string name "개인정보"
        string phone "개인정보"
        string voice_profile "nullable; 개인정보, 인증 기술 미정"
        bool can_approve "출입 승인권"
    }
    CONSENT {
        int consent_id PK
        int resident_id FK
        string item "카메라/마이크/위치"
        bool agreed
        datetime updated_at
    }
    VISITOR {
        int visitor_id PK
        string name "개인정보"
        string phone "개인정보"
        string face_voice_ref "nullable; 개인정보, 목적 달성 후 삭제"
        datetime delete_after
    }
    VISIT_RESERVATION {
        int reservation_id PK
        int household_id FK
        int visitor_id FK
        datetime visit_date
        string vehicle_plate "개인정보"
    }
    VISIT {
        int visit_id PK
        int visitor_id FK
        int household_id FK
        int reservation_id FK "nullable"
        int lobby_robot_id FK
        string purpose
        datetime arrived_at
    }
    ACCESS_APPROVAL {
        int approval_id PK
        int visit_id FK
        int resident_id FK "승인 요청 대상 입주민"
        string result "대기/승인/거절/미응답/검증실패"
        datetime requested_at
        datetime expires_at "유효 시간"
        datetime decided_at "nullable; 응답 시각"
    }
    EXTERNAL_SYSTEM {
        int system_id PK
        string system_type "출입문/엘리베이터/충전기"
        string name
        bool linked "연동 가능 여부"
    }
    ACCESS_LOG {
        int log_id PK
        int approval_id FK "nullable"
        int system_id FK
        string request_type "문 개방/엘리베이터 호출/충전 요청"
        bool accepted "nullable; 미확인 NULL"
        bool succeeded "nullable; 미확인 NULL"
        datetime logged_at
        int task_id FK "nullable; 엘리베이터 등 작업 연결"
        string result_detail "nullable; 실패 또는 미확인 사유"
    }
    ROBOT_TYPE {
        int type_id PK
        string type_name "컴패니언/행정/순찰/로비/청소/주차/택배"
    }
    AREA {
        int area_id PK
        int complex_id FK
        string name "로비/복도/주차장 등"
        string map_ref "지도 정보"
    }
    AREA_CONTROL {
        int control_id PK
        int area_id FK
        string reason "공사/행사/청소/위험/통행 장애"
        datetime start_at
        datetime end_at
    }
    ROBOT {
        int robot_id PK
        int type_id FK
        int area_id FK "담당 구역"
        int household_id FK "nullable; 공용 로봇은 NULL, 컴패니언은 세대 필수"
        string status "대기/작업중/충전/오류/오프라인"
        int battery
        string location
        datetime updated_at
    }
    ADMIN {
        int admin_id PK
        string name
        string role "직원/안전담당/시스템관리자"
    }
    TASK {
        int task_id PK
        int robot_id FK "nullable; 배정 전 요청"
        int admin_id FK "nullable"
        int complaint_id FK "nullable"
        int event_id FK "nullable"
        int area_id FK
        string task_type "청소/동행/배송/순찰/충전"
        string state "요청/수락/진행/완료/중단/거절/실패"
        datetime created_at
        datetime done_at "nullable; 종료 시각"
        datetime started_at "nullable; 시작 시각"
        string result_detail "nullable; 결과·중단·실패 사유"
        int parcel_id FK "nullable; 배송 및 재배송 대상"
        int previous_task_id FK "nullable; 재배정 이전 작업"
    }
    EVENT {
        int event_id PK
        int robot_id FK
        int area_id FK
        string event_type "이상감지/오류/위반/도착/오염/통행제한/혼잡/상태변경 등"
        string severity "일반/위험/판단불가"
        string detail
        datetime occurred_at
        int canonical_event_id FK "nullable; 중복 보고의 대표 이벤트"
    }
    MESSAGE {
        int message_id PK
        int from_robot_id FK
        int to_robot_id FK
        int task_id FK "nullable"
        string content
        datetime sent_at
        int event_id FK "nullable; 공유 원인 이벤트"
        string delivery_state "대기/전달/실패"
        datetime delivered_at "nullable; 전달 확인 시각"
        string result_detail "nullable; 전달 실패 사유"
    }
    NOTIFICATION {
        int notification_id PK
        int household_id FK
        int via_robot_id FK "nullable; 월패드 또는 접점 미확인"
        int source_event_id FK "nullable"
        string category "방문객/차량/택배/안전"
        string content
        datetime sent_at
        bool confirmed "알림 확인"
        datetime confirmed_at "nullable; 확인 시각"
        string delivery_state "대기/전달/실패"
        int confirmed_by FK "nullable; 확인 입주민"
    }
    CONVERSATION {
        int conv_id PK
        int robot_id FK
        int resident_id FK "nullable"
        string content "개인정보"
        datetime talked_at
        datetime delete_after "보관 기한"
    }
    COMPLAINT {
        int complaint_id PK
        int household_id FK
        int robot_id FK "접수 로봇 nullable"
        int admin_id FK "담당 nullable"
        int event_id FK "nullable 제보"
        string category
        string content "개인정보 포함 가능"
        string state "접수/배정/처리중/완료"
        datetime received_at
        int resident_id FK "nullable; 제출 입주민"
        datetime assigned_at "nullable; 배정 시각"
        datetime completed_at "nullable; 완료 시각"
        string result_detail "nullable; 처리 결과"
    }
    NOTICE {
        int notice_id PK
        int admin_id FK
        string title
        string body
        datetime posted_at
    }
    ESCORT {
        int escort_id PK
        int resident_id FK
        int task_id FK
        string pickup_location "개인정보 위치"
        string destination_building
        string state "요청/배정/동행중/완료/이상/중단/거절/실패"
        datetime started_at "nullable"
        datetime ended_at "nullable"
    }
    VEHICLE {
        int vehicle_id PK
        int household_id FK "방문 차량은 nullable"
        string plate_no "개인정보"
        bool is_visitor
        datetime record_until "nullable; 방문 차량 보관 기한"
    }
    PARKING_SPOT {
        int spot_id PK
        int area_id FK
        string label
        bool occupied
        bool is_ev "전기차 충전 구역"
    }
    PARKING_VIOLATION {
        int violation_id PK
        int event_id FK
        int vehicle_id FK "nullable 오인식 가능"
        int spot_id FK "nullable"
        string type "이중주차 등"
        bool resolved "차량 이동 확인"
        datetime resolved_at "nullable; 실제 이동 확인 시각"
    }
    EV_CHARGE {
        int charge_id PK
        int vehicle_id FK
        int robot_id FK
        string state "요청/연결/충전중/완료/실패/중단"
        datetime requested_at
    }
    PARCEL {
        int parcel_id PK
        int household_id FK
        int robot_id FK "nullable"
        int task_id FK "nullable; 현재 또는 최근 배송 작업"
        string state "요청/운반중/도착/수령/부재/보관/실패"
        string storage_place "nullable; 지정 보관 장소"
        datetime arrived_at "nullable"
        datetime received_at "nullable"
    }
```

## 3. 엔티티 정의서

### COMPLEX (단지)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| complex_id | int | PK |  |
| name | string |  |  |

### HOUSEHOLD (세대)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| household_id | int | PK |  |
| complex_id | int | FK |  |
| building | string |  | 동 |
| unit | string |  | 호수 |
| callable | bool |  | 호출 가능 여부 |
| absent | bool |  | 부재 여부 |
| receive_pref | string |  | 희망 수령 방식 |

### RESIDENT (입주민)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| resident_id | int | PK |  |
| household_id | int | FK |  |
| name | string |  | 개인정보 |
| phone | string |  | 개인정보 |
| voice_profile | string |  | nullable; 개인정보, 인증 기술 미정 |
| can_approve | bool |  | 출입 승인권 |


### CONSENT (개인정보 동의)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| consent_id | int | PK |  |
| resident_id | int | FK |  |
| item | string |  | 카메라/마이크/위치 |
| agreed | bool |  |  |
| updated_at | datetime |  |  |

### VISITOR (방문객)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| visitor_id | int | PK |  |
| name | string |  | 개인정보 |
| phone | string |  | 개인정보 |
| face_voice_ref | string |  | nullable; 개인정보, 목적 달성 후 삭제 |
| delete_after | datetime |  |  |


### VISIT_RESERVATION (사전 방문 예약)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| reservation_id | int | PK |  |
| household_id | int | FK |  |
| visitor_id | int | FK |  |
| visit_date | datetime |  |  |
| vehicle_plate | string |  | 개인정보 |

### VISIT (방문 기록)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| visit_id | int | PK |  |
| visitor_id | int | FK |  |
| household_id | int | FK |  |
| reservation_id | int | FK | nullable |
| lobby_robot_id | int | FK |  |
| purpose | string |  |  |
| arrived_at | datetime |  |  |

### ACCESS_APPROVAL (출입 승인)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| approval_id | int | PK |  |
| visit_id | int | FK |  |
| resident_id | int | FK | 승인 요청 대상 입주민 |
| result | string |  | 대기/승인/거절/미응답/검증실패 |
| requested_at | datetime |  |  |
| expires_at | datetime |  | 유효 시간 |
| decided_at | datetime |  | nullable; 응답 시각 |


### EXTERNAL_SYSTEM (외부 시스템)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| system_id | int | PK |  |
| system_type | string |  | 출입문/엘리베이터/충전기 |
| name | string |  |  |
| linked | bool |  | 연동 가능 여부 |

### ACCESS_LOG (문 개방·외부 요청 기록)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| log_id | int | PK |  |
| approval_id | int | FK | nullable |
| system_id | int | FK |  |
| request_type | string |  | 문 개방/엘리베이터 호출/충전 요청 |
| accepted | bool |  | nullable; 미확인 NULL |
| succeeded | bool |  | nullable; 미확인 NULL |
| logged_at | datetime |  |  |
| task_id | int | FK | nullable; 엘리베이터 등 작업 연결 |
| result_detail | string |  | nullable; 실패 또는 미확인 사유 |


### ROBOT_TYPE (로봇 종류)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| type_id | int | PK |  |
| type_name | string |  | 컴패니언/행정/순찰/로비/청소/주차/택배 |

### AREA (구역)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| area_id | int | PK |  |
| complex_id | int | FK |  |
| name | string |  | 로비/복도/주차장 등 |
| map_ref | string |  | 지도 정보 |

### AREA_CONTROL (구역 통제)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| control_id | int | PK |  |
| area_id | int | FK |  |
| reason | string |  | 공사/행사/청소/위험/통행 장애 |
| start_at | datetime |  |  |
| end_at | datetime |  |  |

### ROBOT (로봇)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| robot_id | int | PK |  |
| type_id | int | FK |  |
| area_id | int | FK | 담당 구역 |
| household_id | int | FK | nullable; 공용 로봇은 NULL, 컴패니언은 세대 필수 |
| status | string |  | 대기/작업중/충전/오류/오프라인 |
| battery | int |  |  |
| location | string |  |  |
| updated_at | datetime |  |  |


### ADMIN (관리사무소·보안 담당)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| admin_id | int | PK |  |
| name | string |  |  |
| role | string |  | 직원/안전담당/시스템관리자 |


### TASK (작업)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| task_id | int | PK |  |
| robot_id | int | FK | nullable; 배정 전 요청 |
| admin_id | int | FK | nullable |
| complaint_id | int | FK | nullable |
| event_id | int | FK | nullable |
| area_id | int | FK |  |
| task_type | string |  | 청소/동행/배송/순찰/충전 |
| state | string |  | 요청/수락/진행/완료/중단/거절/실패 |
| created_at | datetime |  |  |
| done_at | datetime |  | nullable; 종료 시각 |
| started_at | datetime |  | nullable; 시작 시각 |
| result_detail | string |  | nullable; 결과·중단·실패 사유 |
| parcel_id | int | FK | nullable; 배송 및 재배송 대상 |
| previous_task_id | int | FK | nullable; 재배정 이전 작업 |


### EVENT (이벤트)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| event_id | int | PK |  |
| robot_id | int | FK |  |
| area_id | int | FK |  |
| event_type | string |  | 이상감지/오류/위반/도착/오염/통행제한/혼잡/상태변경 등 |
| severity | string |  | 일반/위험/판단불가 |
| detail | string |  |  |
| occurred_at | datetime |  |  |
| canonical_event_id | int | FK | nullable; 중복 보고의 대표 이벤트 |


### MESSAGE (로봇 간 메시지)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| message_id | int | PK |  |
| from_robot_id | int | FK |  |
| to_robot_id | int | FK |  |
| task_id | int | FK | nullable |
| content | string |  |  |
| sent_at | datetime |  |  |
| event_id | int | FK | nullable; 공유 원인 이벤트 |
| delivery_state | string |  | 대기/전달/실패 |
| delivered_at | datetime |  | nullable; 전달 확인 시각 |
| result_detail | string |  | nullable; 전달 실패 사유 |


### NOTIFICATION (세대 알림)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| notification_id | int | PK |  |
| household_id | int | FK |  |
| via_robot_id | int | FK | nullable; 월패드 또는 접점 미확인 |
| source_event_id | int | FK | nullable |
| category | string |  | 방문객/차량/택배/안전 |
| content | string |  |  |
| sent_at | datetime |  |  |
| confirmed | bool |  | 알림 확인 |
| confirmed_at | datetime |  | nullable; 확인 시각 |
| delivery_state | string |  | 대기/전달/실패 |
| confirmed_by | int | FK | nullable; 확인 입주민 |


### CONVERSATION (대화 기록)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| conv_id | int | PK |  |
| robot_id | int | FK |  |
| resident_id | int | FK | nullable |
| content | string |  | 개인정보 |
| talked_at | datetime |  |  |
| delete_after | datetime |  | 보관 기한 |

### COMPLAINT (민원)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| complaint_id | int | PK |  |
| household_id | int | FK |  |
| robot_id | int | FK | nullable 접수 로봇(직원이 직접 입력한 민원이면 비움) |
| admin_id | int | FK | nullable 담당(접수 직후엔 미배정) |
| event_id | int | FK | nullable 제보 |
| category | string |  |  |
| content | string |  | 개인정보 포함 가능 |
| state | string |  | 접수/배정/처리중/완료 |
| received_at | datetime |  |  |
| resident_id | int | FK | nullable; 제출 입주민 |
| assigned_at | datetime |  | nullable; 배정 시각 |
| completed_at | datetime |  | nullable; 완료 시각 |
| result_detail | string |  | nullable; 처리 결과 |


### NOTICE (공지)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| notice_id | int | PK |  |
| admin_id | int | FK |  |
| title | string |  |  |
| body | string |  |  |
| posted_at | datetime |  |  |

### ESCORT (안심 귀가 동행)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| escort_id | int | PK |  |
| resident_id | int | FK |  |
| task_id | int | FK |  |
| pickup_location | string |  | 개인정보 위치 |
| destination_building | string |  |  |
| state | string |  | 요청/배정/동행중/완료/이상/중단/거절/실패 |
| started_at | datetime |  | nullable |
| ended_at | datetime |  | nullable |


### VEHICLE (차량)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| vehicle_id | int | PK |  |
| household_id | int | FK | 방문 차량은 nullable |
| plate_no | string |  | 개인정보 |
| is_visitor | bool |  |  |
| record_until | datetime |  | nullable; 방문 차량 보관 기한 |


### PARKING_SPOT (주차면)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| spot_id | int | PK |  |
| area_id | int | FK |  |
| label | string |  |  |
| occupied | bool |  |  |
| is_ev | bool |  | 전기차 충전 구역 |

### PARKING_VIOLATION (주차 위반)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| violation_id | int | PK |  |
| event_id | int | FK |  |
| vehicle_id | int | FK | nullable 오인식 가능 |
| spot_id | int | FK | nullable |
| type | string |  | 이중주차 등 |
| resolved | bool |  | 차량 이동 확인 |
| resolved_at | datetime |  | nullable; 실제 이동 확인 시각 |


### EV_CHARGE (전기차 충전)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| charge_id | int | PK |  |
| vehicle_id | int | FK |  |
| robot_id | int | FK |  |
| state | string |  | 요청/연결/충전중/완료/실패/중단 |
| requested_at | datetime |  |  |


### PARCEL (택배)
| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| parcel_id | int | PK |  |
| household_id | int | FK |  |
| robot_id | int | FK | nullable |
| task_id | int | FK | nullable; 현재 또는 최근 배송 작업 |
| state | string |  | 요청/운반중/도착/수령/부재/보관/실패 |
| storage_place | string |  | nullable; 지정 보관 장소 |
| arrived_at | datetime |  | nullable |
| received_at | datetime |  | nullable |


## 4. 요구 ↔ 엔티티 대응 (robot.md · SD 기준)
| 출처 | 플랫폼 입·출력 | 엔티티 |
|---|---|---|
| 행정 지원 | 민원 접수, 처리 상태, 직원 연결, 타 로봇 제보 | COMPLAINT, EVENT, TASK, CONVERSATION, NOTICE |
| 순찰·귀가 | 귀가 호출, 동행 완료, 이상 감지 이벤트, 위치·상태 | ESCORT, TASK, EVENT, ROBOT |
| 현관·로비 | 방문객 도착, 승인/거절 결과, 사전 예약, 최소화 얼굴·음성 | VISIT, VISITOR, VISIT_RESERVATION, ACCESS_APPROVAL, ACCESS_LOG |
| 청소 | 구역 지도, 작업 일정, 구역 통제, 완료 기록, 오류 | AREA, AREA_CONTROL, TASK, EVENT |
| 주차 | 등록 차량·세대 매핑, 주차면 상태, 위반 이벤트, 충전 | VEHICLE, PARKING_SPOT, PARKING_VIOLATION, EV_CHARGE |
| 택배 | 배송 요청, 엘리베이터 허가, 부재 여부, 수령 실패 | PARCEL, TASK, ACCESS_LOG, HOUSEHOLD(absent) |
| SD 공통 | 세대 알림, 알림 확인 ≠ 조치 완료 | NOTIFICATION(confirmed), PARKING_VIOLATION(resolved) |

| BR-03 N:N 작업 연계 | 다수 순찰 보고, 청소 배정·재배정 | ROBOT, EVENT, TASK |
| BR-03 N:N 정보 공유 | 현장 정보 공유, 수신 대상별 전달 결과 | ROBOT, EVENT, MESSAGE, AREA, AREA_CONTROL |

## 5. 개인정보 컬럼과 보관 정책 메모
| 컬럼 | 정책 |
|---|---|
| RESIDENT.name/phone/voice_profile | 동의 기반 수집, 접근 권한 제한 |
| VISITOR.face_voice_ref | 방문 목적 달성 즉시 삭제(delete_after) |
| CONVERSATION.content | 보관 기한(delete_after) 후 삭제 |
| VEHICLE.plate_no | 해당 세대·권한 있는 관리자만 열람, 방문 차량은 record_until 이후 삭제 |
| ESCORT.pickup_location | 동행 종료 후 최소 기간만 보관 |
| PARCEL | 내용물 정보는 수집하지 않음 |

## 6. 데이터 무결성 및 운영 규칙
- TASK는 배정 전 robot_id가 NULL일 수 있다. 수락·진행 시 로봇이 필요하며 종료 시각과 결과를 기록한다. 재배송은 같은 PARCEL을 참조하는 새 TASK로 생성한다. PARCEL.task_id는 최근 작업이며 두 참조는 일치해야 한다.
- ACCESS_APPROVAL.resident_id는 요청 대상이며 승인 응답은 해당 세대의 승인 권한을 검증한다. 승인·유효시간 검증 후에만 문 개방 요청을 생성한다. ACCESS_LOG.approval_id는 문 개방 시 필수, 기타 요청은 선택이다. 미확인 결과는 NULL이며 성공으로 간주하지 않는다.
- NOTIFICATION은 세대 단위이며 확인 입주민은 해당 세대 권한을 가져야 한다. 확인은 차량 이동·수령·문 개방 완료를 의미하지 않는다. 월패드 전달 시 via_robot_id는 NULL일 수 있다.
- COMPLAINT는 접수번호로 complaint_id를 사용한다. 개인 제출자 또는 권한 세대 범위에서 조회한다. 배정·완료 시각은 실제 해당 상태가 발생한 경우 기록한다.
- 로봇 상태는 마지막 갱신 시각 기준으로 관리하며 단절 중에는 결과를 추정하지 않는다. 복구 후 오류 및 결과를 반영한다.
- 동행은 지정 만남 장소부터 거주 동 공동현관까지이며 세대 내부 진입은 제외한다.
- 개인정보는 최소 수집하고 목적 달성·보관 기한에 따라 삭제한다. 세대 주소·부재 정보, 민원·알림·이벤트·메시지 내용에도 접근 제한을 적용한다.
- 인증 계정·자격증명, 통신 재시도 큐 및 전체 상태 변경 이력은 구현 설계 단계의 범위이며 현재 ERD는 업무 데이터 중심이다.

## 7. N:N 협업 데이터 규칙 (BR-03)

### 7-1. 다수 순찰 로봇과 다수 청소 로봇
- EVENT.robot_id는 실제 보고 로봇, TASK.robot_id는 실제 수행 로봇이다. TASK.event_id로 대표 오염 이벤트를 연결한다.
- 동일 오염으로 판단된 보고는 삭제하지 않고 EVENT.canonical_event_id로 대표 이벤트에 연결한다. 대표 이벤트는 NULL이며 자기 참조 및 순환 연결은 금지한다. 동일 여부 판단은 구역·상세 위치·오염 내용·발생 시각을 종합하며 구체적 기준은 SRS와 협의한다.
- 대표 오염 이벤트별 활성 청소 TASK(요청/수락/진행)는 최대 하나로 제한한다. 중복 검사와 생성은 원자적으로 처리한다. 위험/판단불가 이벤트는 자동 청소하지 않고 담당자에게 전달한다.
- 배정 가능 로봇이 없으면 TASK.state=요청, robot_id=NULL로 유지한다. 실패·중단·거절 후 재배정 시 기존 결과를 보존하고 동일 대표 이벤트를 참조하는 새 TASK를 생성하며 previous_task_id로 이전 작업을 연결한다. 재배정 연결은 순환 없이 동일 작업 유형·이벤트를 유지한다.

### 7-2. 여러 공용 로봇 간 정보 공유
- MESSAGE의 발신·수신은 동일 ROBOT 테이블에 대한 두 FK이다. 한 메시지 행에는 발신 로봇과 수신 로봇이 각각 한 대이며 여러 수신자에게 공유할 때 수신자별 행을 생성한다. 실제 전달은 중앙 플랫폼이 담당한다.
- 현장 정보 공유 시 MESSAGE.event_id로 원인 EVENT를 연결한다. 작업 관련 메시지는 task_id도 연결할 수 있다. 이벤트 공유의 발신 로봇은 해당 정보의 제공 로봇이며 원본 이벤트의 보고 로봇과 일치하도록 한다.
- 전달 상태는 대기/전달/실패로 구분한다. 전달 확인 시 delivered_at을 기록하며 실패 시 result_detail에 사유를 기록한다. 전달 확인은 작업 완료를 뜻하지 않는다. 통신 재시도 큐는 구현 범위이다.
- 정보의 발생 위치와 시각은 EVENT.area_id, detail, occurred_at을 사용한다. 구역 통제는 AREA_CONTROL.start_at/end_at으로 유효 기간을 관리하며 최신 정보와 종료된 통제를 구분한다. 로봇 상태는 ROBOT.updated_at을 확인한다. 오래된 메시지를 최신 상태로 적용하지 않는다.
- 정보 공유 대상은 서비스·구역·권한에 따라 결정한다. 개인정보는 최소화하고 모든 로봇에 일괄 전달하지 않는다.

### 7-3. 예시 (가상 ID)
| 보고 로봇 | EVENT | TASK | 수행 로봇 |
|---|---|---|---|
| 순찰 A | E1 | T1 | 청소 A |
| 순찰 A | E2 | T2 | 청소 B |
| 순찰 B | E3 | T3 | 청소 A |
| 순찰 B | E4 | T4 | 청소 B |

| 발신 로봇 | 원인 이벤트 | 수신 로봇 |
|---|---|---|
| 순찰 A | E1 | 청소 A |
| 순찰 A | E1 | 로비 A |
| 청소 A | E5 | 순찰 A |
| 청소 A | E5 | 로비 A |

위 예시는 여러 개별 기록을 통해 N:N 관계가 성립함을 보여준다. 하나의 TASK를 여러 로봇이 동시에 수행하는 모델은 포함하지 않는다.

## 8. 관련 파일
- ERD.png: 전체 28개 엔티티 및 관계
- ERD_요약.png: 핵심 13개 엔티티
- 팀_용어_맞추기표.md: 공통 명칭·상태값·교차 검토 사항
