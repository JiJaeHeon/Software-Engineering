# CD — 아파트 AI 컴패니언 로봇 통합 플랫폼

클래스 다이어그램 다대다 협업 반영본 · 2026-12-02  

## 1. 설계 목적과 범위

공용 로봇 6종과 세대 AI 컴패니언이 중앙 플랫폼을 통해 정보를 공유하고 협업하는 구조를 속성·메서드·연관·운영 제약으로 정의한다. 정보 클래스의 데이터 구조와 각 객체가 수행하는 행동, 권한 및 완료 기준을 명시한다.

설계 대상은 플랫폼과 로봇 간 정보 교환이다. 실제 장비 구현·성능 시험은 설계 범위에 포함하지 않으며 DBMS·API 규격·통신 프로토콜·AI 모델·인증 기술은 선정하지 않는다. 출입문·엘리베이터·충전기는 **연동 가능한 환경을 설계상 가정하고 실패·미확인도 설계**한다. 로봇 내부 센서·모터·주행 제어, 직접 결제·견인·과태료·시설 수리·최종 행정 판단은 범위 밖이다. 공용 로봇의 세대 내부 진입도 제외한다.

## 2. 핵심 설계 결정

| 항목 | 최종 적용 |
| --- | --- |
| 명칭·구성 | 아파트 AI 컴패니언 로봇 통합 플랫폼 / 공용 로봇 6종 + 세대 AI 컴패니언 |
| 로봇 모델 | 개별 장비는 ROBOT, 종류는 ROBOT_TYPE; 종류별 자식 클래스 추가 없음 |
| 종류 값 | 컴패니언 / 행정 / 순찰 / 로비 / 청소 / 주차 / 택배 |
| 정보 클래스 | 기준 모델은 28개 엔티티다. SRS v0.2에 필요한 논리 데이터 보완안은 4절에서 별도로 표시한다 |
| 조정 클래스 | Platform과 RobotChannel·ExternalSystemChannel 유지; 저장 엔티티가 아닌 책임·통신 인터페이스 |
| 세대 접점 | 컴패니언은 FR-107-1~13을 수행한다. 월패드는 세대 알림·승인·응답의 대체 접점이다 |
| 월패드 데이터 | 별도 클래스·엔티티 없음; NOTIFICATION.via_robot_id=NULL 가능, 전달 여부는 delivery_state로 판단 |
| 배정·협업 | 종류·담당 구역·현재 상태·가용성을 확인해 배정, 로봇 간 요청은 플랫폼 경유 |
| N:N 협업 | 여러 보고 로봇과 여러 수행 로봇은 EVENT와 개별 TASK로 연결한다. 공용 로봇 5종의 현장 정보는 Platform이 수신자별 MESSAGE로 전달한다. 개별 TASK의 수행 로봇은 최대 한 대다. |
| 위험 | 일반적이고 처리 가능한 오염만 청소 배정; 위험·판단불가는 담당자에게 전달 |
| 출입 | 권한 있는 입주민의 명시적·유효한 승인 후 요청; 접수·실제 개방·미확인 구분 |
| 주차·충전 | 이동 완료는 로봇 재확인 또는 직원 확인; 충전은 위치·요청·상태 안내만 지원 |
| 택배 | 수령인 확인과 로봇 보고로 수령 완료; 부재 시 플랫폼을 통한 문 앞 보관 요청과 실제 보관 결과 구분, 재배송은 같은 택배의 새 작업 |
| 상태·기록 | TASK 실패, 승인 대기, 알림 전달 상태, 민원·작업 결과 및 시각을 ERD와 동일하게 사용 |

### 표기와 관계 해석

- `-`는 속성, `+`는 메서드, `--`는 연관, `..>`는 의존이며 상속·합성을 사용하지 않는다.
- `1`·`0..1`·`0..*`는 각 관계 끝 객체의 개수다. 그림의 연결선에는 FK 속성명을 표시하고 Mermaid에는 관계 설명을 함께 적었다. 두 형식의 클래스·속성·관계 의미는 같다.
- `String?`, `int?`, `Boolean?`, `DateTime?`의 `?`는 NULL 허용 표시다. 특정 구현 언어의 자료형을 선택한 것은 아니다.
- `CommandResult`·`AssignmentResult`·`DeliveryReceipt`·`ComplaintStatus`·`ActorContext`·`HomeEndpoint`는 아래에서 정의하는 논리 입력·결과형이다. 저장 엔티티·추가 컬럼·선정된 API 규격이 아니다. `List`는 목록이며 메서드의 시간·evidence 등은 입력 문맥이다.
- 기준 그림에서 속성이 없는 상자는 다른 영역에 정의된 동일 클래스의 참조다. 보완 그림의 «보완안» 표시는 4절의 논리 데이터를 가리킨다. 각 정보 클래스의 전체 속성은 한 영역에만 상세 정의한다.
- 57개 FK 연관은 **해당 FK를 보유한 클래스의 영역에서 한 번씩** 표현한다. TASK↔PARCEL, 발신↔수신처럼 같은 두 클래스의 다른 FK도 별도 선으로 구분한다.
- 필수 조건은 관계선만으로 표현되지 않을 수 있다. 컴패니언 세대 연결·문 개방 승인·작업 수락 시 로봇 필수는 아래 운영 규칙을 함께 따른다.

## 3. 영역별 클래스 다이어그램

기존 6개 기능 영역의 그림은 정보 연관과 객체 협력을 보여 준다. CD-02와 CD-03D에는 보완안의 책임을 설명하는 그림을 함께 둔다. 반복된 상자는 동일 클래스다. 실선은 FK 연관, 점선은 메서드 호출·입력 사용·생성 의존이다. 각 PNG와 Mermaid 원문은 같은 클래스와 관계를 표시한다.

### CD-01. 단지·세대·사람과 플랫폼

![CD-01. 단지·세대·사람과 플랫폼](cd_images/CD_01.png)

입주민·방문객·직원·시스템 관리자의 권한은 Platform에서 대상과 행위별로 검증한다. ADMIN.role은 직원/안전담당/시스템관리자다. 인증에 등록 사용자 정보를 이용하지만 인증 기술·자격증명 저장 방식은 선정하지 않는다. Platform은 AI·등록·관제·배정·알림을 조정한다. 데이터 조회는 queryComplaint·getRobotStatus처럼 목적별 메서드로 표현하며 포괄적인 manageData 메서드는 사용하지 않는다. 두 통신 인터페이스는 논리 송수신 경계다. 서버는 실행 환경이고 관리사무소는 운영 주체이며 별도 영속 클래스·하드웨어 제품을 추가하지 않는다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class COMPLEX["단지 COMPLEX"] {
        -int complex_id
        -String name
        +getHouseholds() List
    }
    class HOUSEHOLD["세대 HOUSEHOLD"] {
        -int household_id
        -int complex_id
        -String building
        -String unit
        -Boolean callable
        -Boolean absent
        -String receive_pref
        +getNotificationRobots() List
    }
    class RESIDENT["입주민 RESIDENT"] {
        -int resident_id
        -int household_id
        -String name
        -String phone
        -String? voice_profile
        -Boolean can_approve
        +requestService(request) CommandResult
        +confirmNotification(notification_id) CommandResult
    }
    class CONSENT["개인정보 동의 CONSENT"] {
        -int consent_id
        -int resident_id
        -String item
        -Boolean agreed
        -DateTime updated_at
        +updateConsent(agreed) CommandResult
    }
    class ADMIN["관리사무소·보안 담당 ADMIN"] {
        -int admin_id
        -String name
        -String role
        +assignTask(task_id: int, candidate_robot_id: int?) AssignmentResult
        +updateComplaint(complaint_id, state) CommandResult
    }
    class Platform["중앙 통합 플랫폼 Platform"] {
        +verifyPermission(actor: ActorContext, target_id: int, action: String) Boolean
        +registerRobot(robot: ROBOT) CommandResult
        +assignTask(task_id: int, candidate_robot_id: int?) AssignmentResult
        +receiveEvent(event: EVENT) CommandResult
        +relayMessage(message: MESSAGE) DeliveryReceipt
        +ensureCleaningTask(event_id: int) TASK?
        +reassignCleaningTask(previous_task_id: int) AssignmentResult
        +shareFieldEvent(event_id: int) List
        +sendNotification(notification_id: int, endpoint: HomeEndpoint, approval: ACCESS_APPROVAL?) NOTIFICATION
        +requestAI(input: String) String
        +queryComplaint(actor: ActorContext, complaint_id: int) ComplaintStatus?
        +getRobotStatus(robot_id: int) ROBOT?
        +requestExternalSystem(log: ACCESS_LOG) ACCESS_LOG
        +requestRedelivery(parcel_id: int, area_id: int) TASK
        +escalateToStaff(event: EVENT) DeliveryReceipt
        +escalateToStaff(complaint: COMPLAINT) DeliveryReceipt
    }
    class RobotChannel["로봇·세대 접점 통신 경계 RobotChannel"] {
        <<interface>>
        +sendRequest(robot_id: int, request) DeliveryReceipt
        +sendHomeNotification(endpoint: HomeEndpoint, notification: NOTIFICATION, approval: ACCESS_APPROVAL?) DeliveryReceipt
        +receiveReport(report) CommandResult
        +checkConnection(robot_id: int) Boolean?
    }
    class ExternalSystemChannel["외부 연동 경계 ExternalSystemChannel"] {
        <<interface>>
        +sendAuthorizedRequest(log: ACCESS_LOG) ACCESS_LOG
        +receiveOperationResult(log_id: int) ACCESS_LOG?
    }
    class EXTERNAL_SYSTEM["외부 시스템 EXTERNAL_SYSTEM"]
    class ROBOT["로봇 ROBOT"]
    COMPLEX "1" -- "0..*" HOUSEHOLD : 단지 보유 / complex_id
    HOUSEHOLD "1" -- "0..*" RESIDENT : 거주 / household_id
    RESIDENT "1" -- "0..*" CONSENT : 동의 / resident_id
    RESIDENT ..> Platform : 서비스 요청·응답
    ADMIN ..> Platform : 담당 업무·운영 관리
    Platform ..> RESIDENT : 대상·행위 권한 검증
    Platform ..> CONSENT : 동의·보관 정책
    Platform ..> RobotChannel : 작업·이벤트·메시지 송수신
    RobotChannel ..> ROBOT : 공통 정보 교환
    Platform ..> EXTERNAL_SYSTEM : requestExternalSystem → requestOperation
    EXTERNAL_SYSTEM ..> ExternalSystemChannel : requestOperation → sendAuthorizedRequest
```

</details>

### CD-02. 로봇·구역·작업과 협업

![CD-02. 로봇·구역·작업과 협업](cd_images/CD_02.png)

TASK.robot_id는 배정 전 NULL이다. 로봇을 배정해도 TASK.state에 존재하지 않는 ‘배정’ 값을 만들지 않는다. 수락·진행에는 로봇 연결이 필요하다. started_at과 done_at, result_detail로 실행·종료 결과를 기록하며 실패 상태를 포함한다. TASK.parcel_id는 배송·재배송 대상이다. 메시지는 중앙 플랫폼을 경유한다. ROBOT.household_id는 공용 로봇일 때 NULL이며 컴패니언일 때 해당 세대가 필수다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class AREA["구역 AREA"] {
        -int area_id
        -int complex_id
        -String name
        -String map_ref
        +getActiveControls(now) List
    }
    class AREA_CONTROL["구역 통제 AREA_CONTROL"] {
        -int control_id
        -int area_id
        -String reason
        -DateTime start_at
        -DateTime end_at
        +isActive(now) Boolean
    }
    class ROBOT_TYPE["로봇 종류 ROBOT_TYPE"] {
        -int type_id
        -String type_name
        +matchesService(task_type) Boolean
    }
    class ROBOT["로봇 ROBOT"] {
        -int robot_id
        -int type_id
        -int area_id
        -int? household_id
        -String status
        -int battery
        -String location
        -DateTime updated_at
        +reportStatus() CommandResult
        +reportEvent(event) CommandResult
        +receiveTask(task_id) CommandResult
        +forwardNotification(notification) CommandResult
    }
    class TASK["작업 TASK"] {
        -int task_id
        -int? robot_id
        -int? admin_id
        -int? complaint_id
        -int? event_id
        -int area_id
        -String task_type
        -String state
        -DateTime created_at
        -DateTime? done_at
        -DateTime? started_at
        -String? result_detail
        -int? parcel_id
        -int? previous_task_id
        +assign(robot_id: int) CommandResult
        +accept() CommandResult
        +updateState(state: String) CommandResult
        +recordResult(state: String, result_detail: String?, now: DateTime) TASK
    }
    class EVENT["이벤트 EVENT"] {
        -int event_id
        -int robot_id
        -int area_id
        -String event_type
        -String severity
        -String detail
        -DateTime occurred_at
        -int? canonical_event_id
        +needsStaffReview() Boolean
    }
    class MESSAGE["로봇 간 메시지 MESSAGE"] {
        -int message_id
        -int from_robot_id
        -int to_robot_id
        -int? event_id
        -String delivery_state
        -DateTime? delivered_at
        -String? result_detail
        -int? task_id
        -String content
        -DateTime sent_at
        +sendViaPlatform() DeliveryReceipt
    }
    class ADMIN["관리사무소·보안 담당 ADMIN"]
    class COMPLAINT["민원 COMPLAINT"]
    class COMPLEX["단지 COMPLEX"]
    class HOUSEHOLD["세대 HOUSEHOLD"]
    class PARCEL["택배 PARCEL"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class RobotChannel["로봇·세대 접점 통신 경계 RobotChannel"]
    COMPLEX "1" -- "0..*" AREA : 구역 포함 / complex_id
    ROBOT_TYPE "1" -- "0..*" ROBOT : 분류 / type_id
    AREA "1" -- "0..*" ROBOT : 담당 / area_id
    HOUSEHOLD "0..1" -- "0..*" ROBOT : 세대 컴패니언 / household_id
    AREA "1" -- "0..*" AREA_CONTROL : 통제 / area_id
    ROBOT "0..1" -- "0..*" TASK : 수행 / robot_id
    ADMIN "0..1" -- "0..*" TASK : 지시 / admin_id
    COMPLAINT "0..1" -- "0..*" TASK : 유발 / complaint_id
    EVENT "0..1" -- "0..*" TASK : 유발 / event_id
    EVENT "0..1" -- "0..*" EVENT : 대표 보고 / canonical_event_id
    TASK "0..1" -- "0..*" TASK : 재배정 이전 작업 / previous_task_id
    EVENT "0..1" -- "0..*" MESSAGE : 공유 원인 / event_id
    AREA "1" -- "0..*" TASK : 대상 구역 / area_id
    ROBOT "1" -- "0..*" EVENT : 발생 / robot_id
    AREA "1" -- "0..*" EVENT : 위치 / area_id
    ROBOT "1" -- "0..*" MESSAGE : 발신 / from_robot_id
    ROBOT "1" -- "0..*" MESSAGE : 수신 / to_robot_id
    TASK "0..1" -- "0..*" MESSAGE : 관련 / task_id
    PARCEL "0..1" -- "0..*" TASK : 배송 이력 / parcel_id
    Platform ..> TASK : assignTask → assign / accept / recordResult
    Platform ..> MESSAGE : shareFieldEvent → 수신자별 전달 결과 기록
    Platform ..> EVENT : receiveEvent → needsStaffReview
    MESSAGE ..> Platform : sendViaPlatform → relayMessage
    Platform ..> RobotChannel : sendRequest / receiveReport
    Platform ..> ROBOT_TYPE : 배정 대상의 종류 적합성 확인
    Platform ..> AREA_CONTROL : 작업 구역 통제 확인
    Platform ..> ADMIN : escalateToStaff(event) → 위험·판단불가 전달
```

</details>

**작업 연계의 다중성.** 보고자와 수행자는 모두 ROBOT의 개별 인스턴스다. 순찰 A의 복도 보고를 청소 A가, 같은 순찰 A의 로비 보고를 청소 B가 수행할 수 있다. 순찰 B의 별도 보고를 청소 A가 맡으면, 보고자 기준과 수행자 기준 모두 상대가 여러 대다. 각 배정은 유효한 담당 구역·작업 가능 여부를 만족해야 한다.

| 작업 연계 단계 | Platform과 정보 객체의 책임 |
| --- | --- |
| 수집·중복 판정 | 보고 로봇, 오염 종류, 발생 위치·발견 시각을 EVENT에 기록한다. 동일 상황의 추가 보고는 보존하고 대표 EVENT를 직접 참조한다. 대표의 canonical_event_id는 NULL이며 자기 참조·순환을 허용하지 않는다. |
| 개별 배정 | 처리 가능한 일반 오염인지 확인하고 대표 이벤트별 활성 청소 TASK(요청·수락·진행)를 조회한다. 이미 처리가 끝난 사건의 지연·중복 보고는 결과와 연결하고 새 작업을 생성하지 않는다. 동시 보고에서도 검사·생성을 원자적으로 처리해 활성 작업을 최대 하나로 유지한다. 위치·담당 구역·배터리·현재 상태·작업 가능 여부와 통제를 확인한 뒤 한 대에 배정한다. |
| 대기·위험 | 적합한 후보가 없으면 요청 상태와 robot_id=NULL을 유지하고 사유를 기록해 관련 관리자 또는 요청자에게 알린다. 위험·판단불가는 자동 배정에서 제외하고 관리사무소에 전달한다. |
| 결과·재배정 | 진행·종료 보고를 저장하고 필요한 결과를 관련 로봇과 관리사무소에 전달한다. 실패·중단·거절 후 재배정이 필요하면 이전 결과를 보존하고 동일 대표 이벤트의 새 TASK에 previous_task_id를 설정한다. 자기 참조·순환·중복 후속 활성 작업을 방지하고 후보를 다시 검증한다. |
| 통신 장애 | 마지막 확인 상태와 오류·대기 또는 실패 사유를 기록해 관련 관리자 또는 요청자에게 알린다. 무응답만으로 작업 종료를 추정하거나 두 번째 로봇을 동시에 투입하지 않는다. |

**공용 현장 정보의 다중성.** EVENT의 보고 로봇 한 대가 여러 수신자에게 정보를 제공하고, 한 수신 로봇도 여러 발신 로봇의 EVENT를 활용한다. Platform은 업무·구역·권한에 맞는 수신자마다 MESSAGE 한 건을 생성한다. 현장 정보의 from_robot_id는 원본 EVENT.robot_id와 같다. event_id로 원본을 연결하고 작업 관련 메시지에는 task_id도 연결할 수 있다. 행정 로봇과 세대 컴패니언은 기존 운영·사용자 알림 경로를 사용한다.

| 발신 로봇 | 수신 후보 | 필요한 현장 정보 |
| --- | --- | --- |
| 순찰 | 청소·로비·택배 | 오염 위치, 위험 구역, 이동 장애물 |
| 청소 | 순찰·로비·택배 | 청소 진행 구역, 작업 완료, 일시적 통행 제한 |
| 주차 | 순찰·로비·택배 | 주차장 통행로, 차량 이동, 이동 장애물 |
| 로비 | 순찰·택배 | 로비 혼잡, 통행 제한, 이동 경로 정보 |
| 택배 | 순찰·로비·주차 | 이동 경로 장애물, 통행 불가 구역 |

발생 위치·내용·시각은 EVENT.area_id/detail/occurred_at, 마지막 로봇 상태 보고는 ROBOT.updated_at, 통제 유효기간은 AREA_CONTROL.start_at/end_at을 사용한다. 같은 사건의 중복 보고와 새로운 현장 상태를 구별하고, 오래된 보고로 최신 안내를 덮어쓰지 않는다. 이미 처리한 동일 정보의 중복 수신은 새 업무를 유발하지 않는다. 발생·갱신·실제 전달 확인 시각을 구분하며 필요한 최소 정보만 공유한다.

**CD-02 보완 · 공통 오류 처리**

![CD-02 보완 · 공통 오류 처리](cd_images/CD_02_EX.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class Platform["중앙 통합 플랫폼 Platform"]
    class ROBOT["로봇 ROBOT"]
    class EXTERNAL_SYSTEM["외부 시스템 EXTERNAL_SYSTEM"]
    class TASK["작업 TASK"]
    class ErrorContext["공통 오류 기록"] {
        <<보완안>>
        -발생시각
        -대상
        -오류유형
        -처리상태
        -처리결과
    }
    ROBOT ..> Platform : 로봇 오류 보고
    EXTERNAL_SYSTEM ..> Platform : 연동 실패 보고
    Platform ..> ErrorContext : 기록 및 정책에 따른 재시도와 실패 처리
    Platform ..> TASK : 위험 작업 중지 또는 안전 대기
```

</details>

### CD-03A. 민원·대화·공지

![CD-03A. 민원·대화·공지](cd_images/CD_03A.png)

COMPLAINT.resident_id로 제출 입주민을, admin_id로 담당 직원을 구분한다. robot_id·event_id는 선택 참조이므로 직원 직접 입력과 로봇 제보를 함께 표현한다. assigned_at·completed_at·result_detail은 실제 배정·완료 시점과 결과를 기록한다. 본인 또는 권한이 확인된 세대의 민원만 조회한다. 음성·텍스트 문의는 CONVERSATION 및 플랫폼 AI 지원으로 처리하고 최종 행정 판단은 직원이 한다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class COMPLAINT["민원 COMPLAINT"] {
        -int complaint_id
        -int household_id
        -int? robot_id
        -int? admin_id
        -int? event_id
        -String category
        -String content
        -String state
        -DateTime received_at
        -int? resident_id
        -DateTime? assigned_at
        -DateTime? completed_at
        -String? result_detail
        +submit(resident_id: int?) CommandResult
        +assignAdmin(admin_id: int, now: DateTime) CommandResult
        +updateState(state: String, result_detail: String?, now: DateTime) CommandResult
        +queryState(actor: ActorContext) ComplaintStatus?
    }
    class CONVERSATION["대화 기록 CONVERSATION"] {
        -int conv_id
        -int robot_id
        -int? resident_id
        -String content
        -DateTime talked_at
        -DateTime delete_after
        +deleteWhenExpired(now) CommandResult
    }
    class NOTICE["공지 NOTICE"] {
        -int notice_id
        -int admin_id
        -String title
        -String body
        -DateTime posted_at
        +publish() CommandResult
        +search(keyword) List
    }
    class ADMIN["관리사무소·보안 담당 ADMIN"]
    class EVENT["이벤트 EVENT"]
    class HOUSEHOLD["세대 HOUSEHOLD"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class RESIDENT["입주민 RESIDENT"]
    class ROBOT["로봇 ROBOT"]
    ROBOT "1" -- "0..*" CONVERSATION : 대화 / robot_id
    RESIDENT "0..1" -- "0..*" CONVERSATION : 대화 / resident_id
    HOUSEHOLD "1" -- "0..*" COMPLAINT : 접수 / household_id
    ROBOT "0..1" -- "0..*" COMPLAINT : 접수 / robot_id
    ADMIN "0..1" -- "0..*" COMPLAINT : 담당 / admin_id
    EVENT "0..1" -- "0..*" COMPLAINT : 제보 / event_id
    ADMIN "1" -- "0..*" NOTICE : 게시 / admin_id
    RESIDENT "0..1" -- "0..*" COMPLAINT : 제출자 / resident_id
    Platform ..> COMPLAINT : queryComplaint → queryState
    Platform ..> NOTICE : 공지 조회·등록 책임 연결
    Platform ..> CONVERSATION : requestAI → 대화 기록 책임 연결
    Platform ..> ADMIN : escalateToStaff(complaint) → 직원 연결
```

</details>

### CD-03B. 방문·승인·외부 시스템

![CD-03B. 방문·승인·외부 시스템](cd_images/CD_03B.png)

ACCESS_APPROVAL.resident_id는 실제 승인자 기록이 아니라 ‘승인 요청 대상 입주민’이다. 대기 상태와 decided_at을 반영했고 응답 문맥에서 해당 세대의 승인 권한을 확인한다. 문 개방에는 유효한 approval_id가 필수이며 엘리베이터·충전 요청에는 선택이다. ACCESS_LOG.task_id는 작업과 설비 요청을 연결한다. accepted·succeeded는 각각 true/false/NULL을 사용하며 NULL은 미확인이다. 실패·미확인 사유는 result_detail에 기록한다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class VISITOR["방문객 VISITOR"] {
        -int visitor_id
        -String name
        -String phone
        -String? face_voice_ref
        -DateTime delete_after
        +deleteExpiredReference(now) CommandResult
    }
    class VISIT_RESERVATION["사전 방문 예약 VISIT_RESERVATION"] {
        -int reservation_id
        -int household_id
        -int visitor_id
        -DateTime visit_date
        -String vehicle_plate
        +getVisitPlan() VISIT_RESERVATION
    }
    class VISIT["방문 기록 VISIT"] {
        -int visit_id
        -int visitor_id
        -int household_id
        -int? reservation_id
        -int lobby_robot_id
        -String purpose
        -DateTime arrived_at
        +requestApproval(target_resident_id: int) ACCESS_APPROVAL
    }
    class ACCESS_APPROVAL["출입 승인 ACCESS_APPROVAL"] {
        -int approval_id
        -int visit_id
        -int resident_id
        -String result
        -DateTime requested_at
        -DateTime expires_at
        -DateTime? decided_at
        +recordDecision(actor, result, now) CommandResult
        +isValid(actor, now) Boolean
    }
    class EXTERNAL_SYSTEM["외부 시스템 EXTERNAL_SYSTEM"] {
        -int system_id
        -String system_type
        -String name
        -Boolean linked
        +requestOperation(log: ACCESS_LOG, channel: ExternalSystemChannel) ACCESS_LOG
        +getOperationResult(log_id: int) ACCESS_LOG?
    }
    class ACCESS_LOG["문 개방·외부 요청 기록 ACCESS_LOG"] {
        -int log_id
        -int? approval_id
        -int system_id
        -String request_type
        -Boolean? accepted
        -Boolean? succeeded
        -DateTime logged_at
        -int? task_id
        -String? result_detail
        +recordAccepted(accepted) CommandResult
        +recordSucceeded(succeeded, result_detail) CommandResult
    }
    class ExternalSystemChannel["외부 연동 경계 ExternalSystemChannel"]
    class HOUSEHOLD["세대 HOUSEHOLD"]
    class NOTIFICATION["세대 알림 NOTIFICATION"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class RESIDENT["입주민 RESIDENT"]
    class ROBOT["로봇 ROBOT"]
    class TASK["작업 TASK"]
    HOUSEHOLD "1" -- "0..*" VISIT_RESERVATION : 예약 / household_id
    VISITOR "1" -- "0..*" VISIT_RESERVATION : 예약자 / visitor_id
    VISITOR "1" -- "0..*" VISIT : 방문 / visitor_id
    HOUSEHOLD "1" -- "0..*" VISIT : 방문받음 / household_id
    VISIT_RESERVATION "0..1" -- "0..*" VISIT : 연결 / reservation_id
    ROBOT "1" -- "0..*" VISIT : 응대 / lobby_robot_id
    VISIT "1" -- "0..*" ACCESS_APPROVAL : 승인요청 / visit_id
    RESIDENT "1" -- "0..*" ACCESS_APPROVAL : 승인 요청 대상 / resident_id
    ACCESS_APPROVAL "0..1" -- "0..*" ACCESS_LOG : 개방요청 / approval_id
    EXTERNAL_SYSTEM "1" -- "0..*" ACCESS_LOG : 대상 / system_id
    TASK "0..1" -- "0..*" ACCESS_LOG : 외부 요청 / task_id
    Platform ..> VISIT : 승인권 대상 확인 → requestApproval
    Platform ..> ACCESS_APPROVAL : isValid → 승인권·유효성 검증
    Platform ..> EXTERNAL_SYSTEM : requestExternalSystem → requestOperation
    Platform ..> ACCESS_LOG : 접수·실제 결과 기록
    EXTERNAL_SYSTEM ..> ExternalSystemChannel : sendAuthorizedRequest / receiveOperationResult
    VISIT ..> ACCESS_APPROVAL : requestApproval → 승인 요청 생성
    Platform ..> NOTIFICATION : sendNotification → 방문 승인 요청 전달
```

</details>

### CD-03C. 주차·차량·충전 지원

![CD-03C. 주차·차량·충전 지원](cd_images/CD_03C.png)

PARKING_VIOLATION은 위반 의심과 실제 이동 확인을 관리한다. resolved와 resolved_at은 로봇 재확인 또는 직원 확인 후 갱신하며 알림 확인만으로 변경하지 않는다. vehicle_id·spot_id는 미등록·오인식·위치 미확정에 대비한 선택 참조다. 충전 지원은 위치 안내·요청·상태 확인으로 제한한다. EV_CHARGE의 연결·충전중은 외부 상태 보고를 표현하며 로봇의 물리적 케이블 연결 기능을 추가하지 않는다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class VEHICLE["차량 VEHICLE"] {
        -int vehicle_id
        -int? household_id
        -String plate_no
        -Boolean is_visitor
        -DateTime? record_until
        +getNotificationHousehold() HOUSEHOLD?
    }
    class PARKING_SPOT["주차면 PARKING_SPOT"] {
        -int spot_id
        -int area_id
        -String label
        -Boolean occupied
        -Boolean is_ev
        +updateOccupied(occupied) CommandResult
    }
    class PARKING_VIOLATION["주차 위반 PARKING_VIOLATION"] {
        -int violation_id
        -int event_id
        -int? vehicle_id
        -int? spot_id
        -String type
        -Boolean resolved
        -DateTime? resolved_at
        +confirmResolved(actor, evidence, now) CommandResult
    }
    class EV_CHARGE["전기차 충전 EV_CHARGE"] {
        -int charge_id
        -int vehicle_id
        -int robot_id
        -String state
        -DateTime requested_at
        +updateState(state) CommandResult
    }
    class AREA["구역 AREA"]
    class EVENT["이벤트 EVENT"]
    class HOUSEHOLD["세대 HOUSEHOLD"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class ROBOT["로봇 ROBOT"]
    HOUSEHOLD "0..1" -- "0..*" VEHICLE : 소유 / household_id
    AREA "1" -- "0..*" PARKING_SPOT : 포함 / area_id
    EVENT "1" -- "0..*" PARKING_VIOLATION : 이벤트 / event_id
    VEHICLE "0..1" -- "0..*" PARKING_VIOLATION : 대상 / vehicle_id
    PARKING_SPOT "0..1" -- "0..*" PARKING_VIOLATION : 위치 / spot_id
    VEHICLE "1" -- "0..*" EV_CHARGE : 충전 / vehicle_id
    ROBOT "1" -- "0..*" EV_CHARGE : 지원 / robot_id
    Platform ..> PARKING_SPOT : 빈 주차면 상태 조회
    Platform ..> PARKING_VIOLATION : confirmResolved → 실제 이동 확인
    Platform ..> EV_CHARGE : 충전 요청·상태 안내
```

</details>

### CD-03D. 동행·택배·세대 알림

![CD-03D. 동행·택배·세대 알림](cd_images/CD_03D.png)

ESCORT는 TASK와 연결해 지정 만남 장소부터 거주 동 공동현관까지의 동행을 기록한다. TASK.robot_id가 선택이므로 미배정 TASK와 ESCORT를 함께 만들 수 있으며 ESCORT.task_id를 NULL로 바꾸지 않는다. PARCEL.task_id는 현재/최근 작업이고 TASK.parcel_id는 같은 택배의 배송 이력을 연결한다. 재배송은 같은 PARCEL에 대한 새 TASK다. NOTIFICATION.delivery_state와 confirmed를 분리하며 confirmed_by는 권한 있는 확인 입주민이다. 월패드 전달 시 via_robot_id가 NULL일 수 있고 별도 월패드 엔티티는 만들지 않는다.

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class ESCORT["안심 귀가 동행 ESCORT"] {
        -int escort_id
        -int resident_id
        -int task_id
        -String pickup_location
        -String destination_building
        -String state
        -DateTime? started_at
        -DateTime? ended_at
        +startEscort() CommandResult
        +recordEnd(state, now) CommandResult
    }
    class PARCEL["택배 PARCEL"] {
        -int parcel_id
        -int household_id
        -int? robot_id
        -int? task_id
        -String state
        -String? storage_place
        -DateTime? arrived_at
        -DateTime? received_at
        +recordArrival(now: DateTime) CommandResult
        +confirmReceipt(actor: ActorContext, now: DateTime) CommandResult
        +recordStorage(storage_place: String, result: Boolean) CommandResult
        +requestRedelivery(area_id: int, now: DateTime) TASK
    }
    class NOTIFICATION["세대 알림 NOTIFICATION"] {
        -int notification_id
        -int household_id
        -int? via_robot_id
        -int? source_event_id
        -String category
        -String content
        -DateTime sent_at
        -Boolean confirmed
        -DateTime? confirmed_at
        -String delivery_state
        -int? confirmed_by
        +send(endpoint: HomeEndpoint, channel: RobotChannel, approval: ACCESS_APPROVAL?) DeliveryReceipt
        +confirm(resident_id: int, now: DateTime) CommandResult
    }
    class ACCESS_APPROVAL["출입 승인 ACCESS_APPROVAL"]
    class EVENT["이벤트 EVENT"]
    class HOUSEHOLD["세대 HOUSEHOLD"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class RESIDENT["입주민 RESIDENT"]
    class ROBOT["로봇 ROBOT"]
    class RobotChannel["로봇·세대 접점 통신 경계 RobotChannel"]
    class TASK["작업 TASK"]
    HOUSEHOLD "1" -- "0..*" NOTIFICATION : 수신 / household_id
    ROBOT "0..1" -- "0..*" NOTIFICATION : 전달 / via_robot_id
    EVENT "0..1" -- "0..*" NOTIFICATION : 원인 / source_event_id
    RESIDENT "1" -- "0..*" ESCORT : 요청 / resident_id
    TASK "1" -- "0..*" ESCORT : 작업 / task_id
    HOUSEHOLD "1" -- "0..*" PARCEL : 수령 / household_id
    ROBOT "0..1" -- "0..*" PARCEL : 운반 / robot_id
    TASK "0..1" -- "0..*" PARCEL : 최근 작업 / task_id
    RESIDENT "0..1" -- "0..*" NOTIFICATION : 확인자 / confirmed_by
    Platform ..> NOTIFICATION : sendNotification → send / confirm
    NOTIFICATION ..> RobotChannel : send → sendHomeNotification
    Platform ..> PARCEL : requestRedelivery → requestRedelivery
    PARCEL ..> TASK : 재배송 작업 생성
    Platform ..> ESCORT : startEscort / recordEnd
    NOTIFICATION ..> ACCESS_APPROVAL : 승인 요청 문맥 사용 · 선택 입력
```

</details>

**CD-03D 보완 · 컴패니언 기능과 데이터**

![CD-03D 보완 · 컴패니언 기능과 데이터](cd_images/CD_03D_HOME.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
classDiagram
    direction TB
    class ROBOT["로봇 ROBOT"]
    class Platform["중앙 통합 플랫폼 Platform"]
    class RESIDENT["입주민 RESIDENT"]
    class CONSENT["개인정보 동의 CONSENT"]
    class Schedule["구성원 일정"] {
        <<보완안>>
        -구성원
        -일정내용
        -예정시각
        -알림시각
    }
    class LifeRecord["생활 기록 전송 범위"] {
        <<보완안>>
        -구성원
        -기록종류
        -기록시각
        -허용범위
    }
    class Guardian["보호자 수신 대상"] {
        <<보완안>>
        -구성원
        -보호자수신대상
        -전달결과
    }
    class HomeContext["방송 및 기기 문맥"] {
        <<보완안>>
        -방송참조와요약
        -방송시점부재여부
        -대상세대와연동기기
        -요청동작과확인결과
    }
    ROBOT ..> RESIDENT : 가족 식별과 맞춤 활동 추천
    ROBOT ..> CONSENT : 기록 전송 전 동의 확인
    ROBOT ..> Platform : 상태와 이벤트 보고 및 협력 요청
    Platform ..> ROBOT : AI 응답과 세대 메시지 및 택배 도착 안내
    ROBOT ..> Schedule : 일정 등록과 조회 및 알림
    ROBOT ..> LifeRecord : 동의 범위 안의 기록 전송
    Platform ..> Guardian : 긴급 요청 전달과 실패 시 대체 전달
    ROBOT ..> HomeContext : 방송 안내 및 스마트기기 제어 결과 확인
```

</details>

## 4. 정보 속성과 연관 제약

기준 모델의 정보 클래스는 28개, 속성은 184개다. 아래 속성은 작업·처리 결과·승인 응답·전달·이동 확인의 기록을 담당한다. NULL 허용과 조건부 필수 규칙을 함께 적용한다.

### 4.1 주요 처리·결과 속성

| 클래스 | 속성 | 역할 |
| --- | --- | --- |
| ACCESS_APPROVAL | decided_at | 승인·거절 등 실제 응답 시각; 대기·미응답에 응답 시각을 임의 입력하지 않음 |
| ACCESS_LOG | task_id, result_detail | 작업별 엘리베이터·충전 등 외부 요청 연결, 실패·미확인 사유 |
| TASK | started_at, result_detail, parcel_id | 작업 시작, 종료 결과·중단·실패 사유, 배송·재배송 대상 |
| EVENT | canonical_event_id | 중복 보고가 가리키는 대표 이벤트. 대표 자체는 NULL |
| TASK | previous_task_id | 재배정 직전의 종료 작업. 최초 작업은 NULL |
| MESSAGE | event_id, delivery_state, delivered_at, result_detail | 현장 보고와 수신자별 전달 결과. 전달 확인 시각과 실패 사유를 구분 |
| NOTIFICATION | delivery_state, confirmed_by | 전달 대기/전달/실패와 실제 확인 입주민을 분리 |
| COMPLAINT | resident_id, assigned_at, completed_at, result_detail | 제출 입주민·배정/완료 시각·처리 결과 |
| PARKING_VIOLATION | resolved_at | 실제 차량 이동 확인 시각 |

### 4.2 관계·NULL·컬럼 의미

| 참조·속성 | 반영 내용·불변 조건 |
| --- | --- |
| TASK.robot_id | ROBOT 0..1 ↔ TASK 0..*: 미배정 요청 저장 허용; 수락·진행 시 실제 배정 로봇 필요 |
| NOTIFICATION.via_robot_id | ROBOT 0..1 ↔ NOTIFICATION 0..*: 월패드 또는 접점 미확인 시 NULL 가능 |
| TASK.parcel_id | PARCEL 0..1 ↔ TASK 0..*: 한 택배의 최초 배송·재배송 작업 이력을 유지 |
| PARCEL.task_id | TASK 0..1 ↔ PARCEL 0..*: 해당 택배의 현재 또는 최근 작업; TASK.parcel_id와 일관성 필요 |
| ACCESS_LOG.task_id | TASK 0..1 ↔ ACCESS_LOG 0..*: 작업 중 설비 요청 추적 |
| NOTIFICATION.confirmed_by | RESIDENT 0..1 ↔ NOTIFICATION 0..*: 확인자와 확인 시각을 함께 기록 |
| COMPLAINT.resident_id | RESIDENT 0..1 ↔ COMPLAINT 0..*: 개인 제출자와 세대 조회 권한 구분 |
| ACCESS_APPROVAL.resident_id | 필수 FK 유지; ‘승인 요청 대상’ 의미로 명시, 단순히 승인 완료자로 해석하지 않음 |
| ACCESS_LOG.accepted/succeeded | Boolean?; true/false/NULL. NULL은 미확인이지 실패·성공의 대체 값이 아님 |
| ROBOT.household_id | 공용 로봇은 NULL, 컴패니언은 유효 세대 필수; 전체 관계는 0..1이며 종류별 제약을 별도 적용 |
| ESCORT.task_id | 필수 유지. TASK 자체가 미배정일 수 있어 동행 요청도 배정 전에 기록 가능 |
| 작업·민원·알림 시각 | 해당 행동·결과가 실제로 확인될 때 기록; 통신 단절·단순 요청 접수로 완료 시각을 만들지 않음 |

### 4.3 전체 선택 속성 목록

다음 목록은 기준 모델의 `nullable` 설명을 그대로 반영한다. PK/FK는 ERD 키 구분을 유지하며, 모든 FK의 연결은 그림과 부록에서 확인할 수 있다.

| 클래스 | NULL 허용 속성 |
| --- | --- |
| RESIDENT | voice_profile |
| VISITOR | face_voice_ref |
| VISIT | reservation_id |
| ACCESS_APPROVAL | decided_at |
| ACCESS_LOG | approval_id, accepted, succeeded, task_id, result_detail |
| ROBOT | household_id |
| TASK | robot_id, admin_id, complaint_id, event_id, done_at, started_at, result_detail, parcel_id, previous_task_id |
| EVENT | canonical_event_id |
| MESSAGE | task_id, event_id, delivered_at, result_detail |
| NOTIFICATION | via_robot_id, source_event_id, confirmed_at, confirmed_by |
| CONVERSATION | resident_id |
| COMPLAINT | robot_id, admin_id, event_id, resident_id, assigned_at, completed_at, result_detail |
| ESCORT | started_at, ended_at |
| VEHICLE | household_id, record_until |
| PARKING_VIOLATION | vehicle_id, spot_id, resolved_at |
| PARCEL | robot_id, task_id, storage_place, arrived_at, received_at |

**SRS v0.2 데이터 모델 보완안**

아래 항목은 확정된 기능을 표현하기 위해 필요한 논리 데이터다. 협업 변경분을 포함한 28개 엔티티·184개 속성·57개 FK 집계는 기준 모델에만 적용한다. 표는 보완할 정보와 연결 대상을 제시하며 실제 테이블 분리와 키 구성은 미정이다.

| 보완 대상 | 근거 | 기존 모델에서 재사용 | 추가로 표현할 정보 |
| --- | --- | --- | --- |
| ① 구성원 일정 | FR-107-2 | RESIDENT로 등록된 구성원을 참조한다. | 구성원, 일정 내용과 예정 시각, 알림 시각을 연결해 등록 후 조회와 알림이 가능해야 한다. |
| ② 동의 범위와 생활 기록 | FR-107-8 | CONSENT의 항목·동의 여부·갱신 시각과 CONVERSATION의 보관 기한을 활용한다. | 대화·생활 기록별 전송 목적과 허용 범위를 구분한다. 생활 기록에는 구성원·기록 종류·시각과 동의 범위 내 내용만 연결한다. |
| ③ 보호자 수신 대상 | FR-107-10 | RESIDENT는 요청한 구성원을 식별한다. NOTIFICATION은 세대 수신용이다. | 구성원과 알림이 허용된 보호자 수신 대상을 연결한다. 요청별 대상·전달 결과·대체 전달 결과를 구분한다. 보호자를 세대 승인권자로 간주하지 않는다. |
| ④ 공통 오류 기록 | FR-EX-1~4 | EVENT는 발생 로봇·구역이 필수이고 ACCESS_LOG는 설비 요청용이다. | 로봇 또는 연동 시스템을 대상으로 발생 시각·오류 유형·처리 상태를 기록한다. 관련 요청, 재시도·최종 결과, 영향이 있을 때 알림 대상·처리 결과를 연결한다. |
| ⑤ 방송·세대 기기 문맥 | FR-107-4·5 | HOUSEHOLD는 현재 부재 여부를, NOTICE는 게시 공지를 나타낸다. | 방송 원문 또는 참조·요약·방송 시점의 부재 여부를 해당 세대에 연결한다. 제어 요청에는 세대·연동 기기·동작·확인 결과가 필요하다. 영속 저장 범위는 미정이다. |

## 5. 상태값과 전이 규칙

### 5.1 상태·역할 값

| 클래스·속성 | 허용 값 |
| --- | --- |
| ROBOT.status | 대기 / 작업중 / 충전 / 오류 / 오프라인 |
| ROBOT_TYPE.type_name | 컴패니언 / 행정 / 순찰 / 로비 / 청소 / 주차 / 택배 |
| TASK.task_type | 청소 / 동행 / 배송 / 순찰 / 충전 |
| TASK.state | 요청 / 수락 / 진행 / 완료 / 중단 / 거절 / 실패 |
| COMPLAINT.state | 접수 / 배정 / 처리중 / 완료 |
| ACCESS_APPROVAL.result | 대기 / 승인 / 거절 / 미응답 / 검증실패 |
| ESCORT.state | 요청 / 배정 / 동행중 / 완료 / 이상 / 중단 / 거절 / 실패 |
| EV_CHARGE.state | 요청 / 연결 / 충전중 / 완료 / 실패 / 중단 |
| NOTIFICATION.delivery_state | 대기 / 전달 / 실패 |
| MESSAGE.delivery_state | 대기 / 전달 / 실패 |
| PARCEL.state | 요청 / 운반중 / 도착 / 수령 / 부재 / 보관 / 실패 |
| EVENT.severity | 일반 / 위험 / 판단불가 |
| ADMIN.role | 직원 / 안전담당 / 시스템관리자 |
| EXTERNAL_SYSTEM.system_type | 출입문 / 엘리베이터 / 충전기 |
| ACCESS_LOG.request_type | 문 개방 / 엘리베이터 호출 / 충전 요청 |
| NOTIFICATION.category | 방문객 / 차량 / 택배 / 안전 |

작업·동행·충전의 실패/중단, 승인의 대기, 시스템 관리자 역할, 알림 전달 상태를 각각의 클래스 값으로 구분한다. 로봇 종류는 ‘택배’지만 배송 작업의 task_type은 ‘배송’이며 혼용하지 않는다.

### 5.2 행동과 상태의 연결

| 대상 | 정상 흐름·예외 | 기록 원칙 |
| --- | --- | --- |
| TASK | 요청 → 수락 → 진행 → 완료; 거절·중단·실패 분기 | 로봇 연결만으로 새 ‘배정’ 상태를 만들지 않음. 시작은 started_at, 종료는 done_at·result_detail |
| COMPLAINT | 접수 → 배정 → 처리중 → 완료 | 배정에 assigned_at·admin_id, 완료에 completed_at·result_detail; 접수번호는 complaint_id |
| ACCESS_APPROVAL | 대기 → 승인/거절/미응답/검증실패 | 응답이 있을 때 decided_at 기록; 만료는 expires_at으로 판정하며 ‘만료’라는 새 상태값을 추가하지 않음 |
| ESCORT | 요청 → 배정 → 동행중 → 완료; 이상·중단·거절·실패 | 시작·종료 시각을 확인된 동행 결과로 기록. 이상 보고만으로 완료 처리하지 않음 |
| NOTIFICATION | delivery_state 대기 → 전달 또는 실패; 확인은 별도 | confirmed=true인 경우 confirmed_by·confirmed_at을 함께 기록; 전달만으로 확인하지 않음 |
| PARCEL | 요청 → 운반중 → 도착 → 수령; 부재 → 보관 또는 실패 | 수령은 수령인 확인과 로봇 보고가 필요; 보관 성공은 수령 성공이 아님 |
| 재배송 | 같은 PARCEL에 새로운 TASK 생성 | 새 TASK.state=요청, TASK.parcel_id 유지, PARCEL.task_id는 새 최근 작업으로 갱신; 기존 TASK 보존 |
| EV_CHARGE | 요청 → 연결 → 충전중 → 완료; 실패·중단 | 외부 보고 상태를 표현하며 충전 커넥터 물리 조작을 로봇 기능에 추가하지 않음 |

이 표는 결정안의 정상 경로와 예외를 메서드에 적용한 설계 규칙이다. 동일 상태의 재보고, 재시도 횟수, 모든 상세 전이·동시 응답 우선순위는 구현 기술을 정할 때 보완하되, 실패·미확인을 완료로 바꾸지 않는다.

## 6. 클래스별 책임과 메서드 계약

### 6.1 논리 입력·결과형

다음 형식은 기존 동작의 입력과 직접 결과를 구체화한 **CD의 논리 계약**이다. 요구사항에 없는 새 서비스·저장 테이블·영속 컬럼을 추가하지 않는다. 메서드 선언이 실장비 API의 존재나 특정 구현 기술의 선택을 뜻하지도 않는다.

| 논리형 | 포함 내용 | 의미·제약 | 기능 근거 |
| --- | --- | --- | --- |
| ActorContext | 등록된 RESIDENT·VISITOR·ADMIN 중 행위 주체의 식별·권한 문맥 | 인증 기술·계정 테이블을 새로 정하지 않음; 권한은 대상·행위별 확인 | FR-001·010, 사용자 권한 결정 |
| HomeEndpoint | household_id: int, kind: 컴패니언/월패드, robot_id: int? | 컴패니언은 같은 세대 ROBOT 식별자 필요, 월패드는 robot_id=NULL; 호출 시 전달되는 논리 대상이며 새 컬럼이 아님 | 컴패니언·월패드 대체 인터페이스 결정 |
| CommandResult | success: Boolean, reason: String? | 해당 메서드의 직접 변경·요청 처리 여부와 사유. true만으로 작업 완료·주민 확인·설비 성공을 의미하지 않음 | 기존 처리 성공/실패 구분을 표현한 설계 결과형 |
| AssignmentResult | task: TASK?, result: CommandResult | 배정 시도 결과. success는 후보 검증·배정 반영 여부이며 수락/완료가 아님. 대상 작업을 반환할 수 없는 권한 거절·대상 없음은 task=NULL; 가용 로봇 없음은 기존 요청 TASK와 success=false | FR-004·010, 미배정 요청 보존 |
| DeliveryReceipt | delivered: Boolean?, detail: String? | true=통신 상대의 전달 확인, false=명시적 전달 실패, NULL=결과 미확인. 사람의 확인과 실제 조치는 별개 | 알림 전달/실패·통신 장애 결정 |
| ComplaintStatus | complaint_id, state, assigned_at?, completed_at?, result_detail? | COMPLAINT의 기존 속성만 선택한 조회 결과; 허용된 민원만 반환, 확인 불가 시 반환 없음 | FR-101-3, 본인·권한 세대 민원 조회 결정 |

작업 배정은 기존 TASK와 직접 처리 결과를 묶은 `AssignmentResult`, 알림 처리는 기존 `NOTIFICATION`, 외부 요청은 기존 `ACCESS_LOG`로 반환한다. AssignmentResult 역시 저장 구조가 아닌 논리 반환형이며 새로운 TASK 속성을 만들지 않는다. 이 반환형은 업무 객체/값의 의미를 나타내며 전송용 JSON·HTTP 응답·DB 저장 방식을 정하지 않는다. `T?` 반환형은 결과 없음이 가능하다는 뜻이며 구체적 오류 코드 체계는 선정하지 않는다. AssignmentResult처럼 실패 결과를 명시한 계약은 해당 실패 결과를 반환한다. 그 외 정상 결과 형식만 정의한 메서드의 권한 거절·입력 오류는 공통 서비스 오류 문맥으로 처리하며 정상 반환 객체나 저장 성공을 만들어내지 않는다. 예외 전달의 실제 API 형식은 미선정이다.

### 6.2 주요 메서드의 입력·출력

| 메서드 | 입력·전제 | 직접 결과 | 구분해야 할 것 |
| --- | --- | --- | --- |
| Platform.assignTask | 기존 task_id, 선택 candidate_robot_id; 권한·종류·구역·현재 상태·가용성 검증 | AssignmentResult. 배정 성공이면 robot_id가 반영된 TASK와 success=true. 가용 로봇 없으면 기존 요청 TASK와 success=false·사유 | 가용성 부족만으로 TASK를 거절/실패 종료하지 않음. 미배정 요청·시각 유지, 배정·전송은 수락/완료가 아님 |
| ADMIN.assignTask | 직원 업무 권한, task_id와 선택 로봇 후보 | Platform.assignTask에 위임한 같은 AssignmentResult | 후보는 지시 입력이며 Platform 검증을 우회하는 강제 배정이 아님 |
| TASK.recordResult | 허용 state, result_detail, 보고 시각 | 상태·시작/종료 시각·결과가 반영된 TASK | 실제 보고된 결과만 반영; 미확인을 완료로 변경하지 않음 |
| Platform.queryComplaint | actor, complaint_id; 본인 또는 권한 세대 조회 검증 | ComplaintStatus 또는 결과 없음 | 조회 권한이 없는 민원 내용을 반환하지 않음 |
| Platform.getRobotStatus | 조회가 허용된 robot_id | 마지막 확인된 ROBOT 또는 결과 없음 | 반환 객체의 updated_at과 오류/오프라인을 함께 해석 |
| Platform.relayMessage | 기존 MESSAGE와 발신·수신 권한 | DeliveryReceipt | 수신 확인 시 전달·delivered_at, 실패 시 실패·result_detail, 미확인 시 대기와 사유를 기록한다. 전달 결과는 업무 완료와 별도로 관리한다 |
| Platform.ensureCleaningTask | 보고 EVENT 식별자, 자동 청소 적합성 | 대표 이벤트의 기존 활성 TASK 또는 새 요청 TASK, 위험·판단불가는 없음 | 동일 사건의 보고 보존 및 활성 작업 단일성 검증 |
| Platform.reassignCleaningTask | 실패·중단·거절한 기존 청소 TASK 식별자 | 동일 대표 EVENT를 참조하는 후속 TASK의 배정 시도 결과 | 기존 수행자·종료 결과 보존, 후속 요청 중복 생성 방지 |
| Platform.shareFieldEvent | 현장 EVENT 식별자와 현재 유효한 구역·업무 문맥 | 수신자별 MESSAGE 목록과 각 전달 결과 | 동일 건의 중복 처리 방지, 부분 실패는 해당 수신자의 결과만 갱신 |
| Platform.sendNotification | notification_id, HomeEndpoint, 선택 ACCESS_APPROVAL; 대상 세대 일치·접점·승인 요청 문맥 확인 | 전달 상태가 반영된 NOTIFICATION | 월패드라고 ROBOT 행을 새로 만들지 않음. 자동 대체 순서·재시도 정책을 정하지 않음 |
| NOTIFICATION.send | HomeEndpoint, RobotChannel, 선택 ACCESS_APPROVAL | DeliveryReceipt; 자신의 delivery_state 갱신 | 전달 확인 true→전달, false→실패, NULL→대기. confirmed·조치 완료는 변경하지 않음 |
| RobotChannel.sendHomeNotification | 같은 대상 세대의 endpoint·NOTIFICATION 및 선택 ACCESS_APPROVAL | DeliveryReceipt | 컴패니언과 월패드를 같은 호출 계약으로 전달. 실제 주소·프로토콜은 이 계약에서 미선정 |
| Platform.requestExternalSystem | Platform이 권한·연동 조건을 검증한 뒤 준비한 ACCESS_LOG와 설비·승인·작업 문맥 | 같은 요청의 ACCESS_LOG | 채널 전달 확인과 설비 accepted/succeeded를 동일시하지 않음. 설비 결과가 없으면 NULL 유지 |
| EXTERNAL_SYSTEM.requestOperation | ACCESS_LOG와 ExternalSystemChannel | 설비 응답이 반영된 ACCESS_LOG | 문 개방은 유효 승인 필수, 엘리베이터 불가이면 운반 중단·담당자 전달 |
| Platform.requestRedelivery | 기존 parcel_id, 목적 area_id; 요청 권한·세대 배송 문맥·실제 AREA 유효성 확인 | 새 TASK | 새로운 택배나 서비스를 추가하지 않고 기존 배송 정보를 재사용 |
| PARCEL.requestRedelivery | Platform이 확인한 목적 area_id, 요청 시각 | 같은 parcel_id를 가진 새 TASK와 자신의 최근 task_id 갱신 | 기존 작업 보존, 새 TASK는 요청 상태이고 수락/수령 완료가 아님 |

Platform.assignTask의 candidate_robot_id는 지정 후보가 있을 때만 사용한다. 후보가 없으면 종류·구역·상태·가용성을 기준으로 선택한다. 직원 후보도 같은 검증을 통과해야 한다. 가용 로봇이 없으면 기존 요청을 보존하며 자동 재시도·재배정 시점이나 요청 종료 정책을 새로 확정하지 않는다. AssignmentResult.result.reason은 이 시도의 사유이며 TASK.result_detail에 실제 작업 실패를 만들어 기록하지 않는다. 권한 없는 요청은 작업 객체를 반환하지 않는다.

Platform은 외부 요청 권한·대상·유효 승인·연동 조건을 검사한 뒤 같은 요청에 사용할 ACCESS_LOG를 준비한다. 준비 시 accepted·succeeded는 미확인 NULL이다. requestExternalSystem → EXTERNAL_SYSTEM.requestOperation → ExternalSystemChannel은 이 기록을 전달·갱신하며, 각 계층이 새 기록을 중복 생성하지 않는다. 문 개방 요청은 유효 승인 확인 뒤에만 준비하고, 송수신 경계가 독자적으로 승인하지 않는다. EXTERNAL_SYSTEM은 등록된 연동 대상의 정보 객체이며 실제 설비 하드웨어와 동일한 객체가 아니다.

재배송의 area_id는 요청 또는 운반 계획 문맥에서 제공한 기존 AREA 식별자다. Platform은 해당 배송 세대·목적지와의 적합성을 확인한 뒤 PARCEL.requestRedelivery에 전달한다. 현재 모델에는 HOUSEHOLD→AREA 직접 매핑이 없으므로 동·호수에서 구역을 자동 도출한다고 가정하지 않는다. 목적 구역이 미확정·부적합이면 새 TASK를 생성하지 않고 사유를 안내한다. 실패 전달의 구체적 오류 규격은 미선정이며 TASK 반환은 정상 생성 결과의 형식이다.

Platform.escalateToStaff는 EVENT를 받는 위험 전달과 COMPLAINT를 받는 직원 연결의 두 입력 계약으로 표현한다. 민원 직원 연결 때문에 허위 EVENT를 만들지 않는다. 담당 ADMIN의 역할·업무 범위를 확인해 전달하며 DeliveryReceipt는 담당자 전달 여부일 뿐 실제 조치·민원 완료의 증거가 아니다.

VISIT.requestApproval은 Platform이 방문 세대와 RESIDENT.can_approve를 확인한 target_resident_id를 받아 해당 방문의 ACCESS_APPROVAL을 생성·반환한다. target_resident_id는 승인 요청 대상이지 응답 완료자가 아니다. 여러 승인권자 중 호출 대상 선택·동시 응답 우선순위는 여기서 확정하지 않는다.

Platform의 데이터 관리 책임은 포괄적인 `manageData(operation)` 대신 목적별 조회와 각 업무 메서드의 상태 변경으로 표현한다. 저장소 클래스·DBMS·범용 데이터 API를 새로 추가하지 않는다.

### 6.3 월패드의 전달·응답 계약

1. 호출자는 대상 세대의 선택된 접점을 HomeEndpoint로 전달한다. 방문 승인 요청도 category=방문객인 NOTIFICATION과 기존 ACCESS_APPROVAL 요청 문맥을 함께 사용한다. 일반 알림의 approval 입력은 NULL이다. 방문 승인 요청이면 approval.visit_id가 가리키는 VISIT의 세대와 알림·접점 세대가 같아야 한다. 접점 선택은 기존 서비스 문맥의 입력이며, 컴패니언 우선·월패드 우선·자동 재시도 같은 우선순위는 이 설계에서 정하지 않는다.
2. Platform은 endpoint.household_id와 NOTIFICATION.household_id가 같은지 확인한다. 컴패니언이면 robot_id가 해당 세대의 컴패니언인지 검사하고 via_robot_id에 반영한다. 월패드면 via_robot_id=NULL을 사용한다.
3. Platform.sendNotification은 NOTIFICATION.send를 호출한다. NOTIFICATION은 전달받은 RobotChannel 인터페이스의 sendHomeNotification에 알림과 선택 승인 요청 문맥을 전달한다. approval_id는 이 문맥과 응답에서 같은 요청을 식별하는 기존 키이며 NOTIFICATION의 새 FK·속성으로 저장하지 않는다. 구체적인 직렬화 규격은 미선정이다. 새로운 월패드 클래스나 엔티티를 만들지 않는다.
4. DeliveryReceipt에 따라 delivery_state를 갱신한다. 실제 접점 전달을 확인한 경우만 전달이며, 결과 미확인은 대기이고 명시적 실패는 실패다. 접점이 정해지지 않았다면 채널을 호출하지 않고 성공을 표시하지 않는다.
5. 입주민 확인 응답은 기존 notification_id와 등록된 resident_id를 대상으로 권한을 검증한 뒤 NOTIFICATION.confirm에 적용한다. 출입 승인 응답은 기존 approval_id와 응답자 문맥을 ACCESS_APPROVAL.recordDecision에 전달한다. 이 식별자는 응답의 논리 입력이며 새 FK를 추가한 것이 아니다.
6. 확인 응답은 confirmed·confirmed_by·confirmed_at만, 승인 응답은 승인 상태·응답 시각만 갱신한다. 차량 이동·물품 수령·문 개방 성공은 각각 별도 실제 결과로 확인한다.

음성·텍스트 응답의 변환 방식, 세대 접점의 물리 주소·접속 설정, 메시지 직렬화와 통신 프로토콜은 선택하지 않는다. 통신 경계의 receiveReport는 로봇 상태·이벤트 및 위 확인/승인 응답을 플랫폼에 넘기는 기존 보고 책임으로 사용하며, 통신 계층이 독자적으로 승인권을 판정하지 않는다.

### 6.4 객체 협력 흐름

다음 표는 실행 순서를 설명하는 보조 설명이며, 그림의 점선은 순서가 아닌 정적 의존 관계를 나타낸다. 기존 기능의 책임을 명시한 것이며 새 서비스나 저장 구조가 아니다.

| 기능 | 협력 |
| --- | --- |
| 작업 배정 | 직원 지정 시 ADMIN.assignTask가 후보와 함께 Platform에 위임 → Platform이 권한·종류·통제·가용성을 확인 → TASK.assign → RobotChannel.sendRequest → 수락 보고 후 TASK.accept → 진행/결과 보고에 TASK.recordResult |
| 민원 접수 | COMPLAINT.submit → CommandResult.success 확인 → 성공한 COMPLAINT.complaint_id를 읽어 접수번호 안내 |
| 민원 조회 | Platform.queryComplaint에서 대상 권한 확인 → COMPLAINT.queryState → ComplaintStatus 반환 |
| 세대 알림 | Platform.sendNotification에서 세대·접점 확인 → NOTIFICATION.send → RobotChannel.sendHomeNotification → 전달 결과로 delivery_state 갱신 → 주민 확인은 confirm으로 별도 처리 |
| 방문 승인 요청 | Platform이 승인 요청 대상의 세대·승인권 확인 → VISIT.requestApproval로 ACCESS_APPROVAL 생성 → category=방문객 NOTIFICATION과 승인 요청 문맥을 같은 세대 알림 계약으로 전달 |
| 방문 승인·설비 요청 | Platform이 ACCESS_APPROVAL.isValid·연동 조건 확인 → ACCESS_LOG 준비 → requestExternalSystem → EXTERNAL_SYSTEM.requestOperation → ExternalSystemChannel → 같은 ACCESS_LOG에서 접수·실제 성공·미확인 각각 갱신 |
| 담당자 전달 | 위험 EVENT 또는 직원 연결 COMPLAINT → Platform.escalateToStaff → 담당 ADMIN 전달 확인; 실제 대응 완료와 구분 |
| 재배송 | Platform.requestRedelivery에서 요청 권한·기존 배송·목적 AREA 확인 → PARCEL.requestRedelivery → 같은 parcel_id의 새 TASK 생성 → PARCEL.task_id를 새 최근 작업으로 갱신 → 이후 작업 배정은 별도 수행 |

### 6.5 공통 선행 조건과 예외

등록 사용자와 대상·행위의 권한은 Platform.verifyPermission으로 확인한다. 엔티티 메서드는 이 권한 검증을 통과한 흐름에서 호출되며 메서드를 직접 호출한다고 권한을 우회할 수 없다.

| 클래스·메서드 | 선행 조건 | 변경·반환 | 완료·실패 기준 |
| --- | --- | --- | --- |
| Platform.verifyPermission | 등록 사용자·역할·대상 세대·행위 식별 | 허용/거절과 처리 결과 | 동·호수 입력 또는 음성 답변만으로 본인·승인권 확정하지 않음 |
| Platform.registerRobot | 시스템 관리자 권한, 고유 ID·종류·담당 구역 확인 | ROBOT 등록·조회 | 컴패니언은 세대 연결 필수, 같은 종류 여러 장비는 robot_id로 구분 |
| Platform.assignTask / TASK.assign·accept | 종류·구역·상태·작업 가능 여부·구역 통제 확인 | robot_id 연결, 로봇 수락 보고 후 state=수락 | 전송 성공을 작업 수락·완료로 간주하지 않음 |
| TASK.updateState·recordResult | 실제 실행·중단·실패 보고와 작업 식별 | started_at·done_at·state·result_detail | 결과가 확인되지 않으면 완료를 추정하지 않음 |
| Platform.receiveEvent / EVENT.needsStaffReview | 위치·event_type·severity 보고 | 일반 오염은 청소 가능 여부 확인, 위험·판단불가는 직원 전달 | 위험 물질·쓰러짐 등을 자동 청소 요청으로 처리하지 않음 |
| Platform.relayMessage / MESSAGE.sendViaPlatform | 발신·수신 로봇·관련 작업·요청 권한 확인 | 중앙 플랫폼 경유 전달 | 로봇 직접 제어 권한을 주지 않음; 중복·재시도 큐는 구현 범위 |
| Platform.queryComplaint / COMPLAINT.submit·queryState | 등록 입주민·대상 세대 권한과 제출 내용 확인 | submit은 CommandResult 반환; 성공한 객체의 complaint_id를 읽어 접수번호 안내. queryState·queryComplaint는 허용된 ComplaintStatus 반환 | 저장 실패는 접수 완료가 아님; 권한 없는 타 세대 조회 금지 |
| COMPLAINT.assignAdmin·updateState | 담당 직원 권한·배정/처리 사건 확인 | assigned_at·completed_at·result_detail 갱신 | 접수 직후 미배정 허용; 최종 행정 판단은 직원이 수행 |
| ACCESS_APPROVAL.recordDecision·isValid | 요청 대상·응답 문맥·해당 세대 승인권·유효 시간 확인 | result·decided_at 기록, 승인 효력 판정 | 거절·미응답·만료·검증실패에는 문 개방 요청 금지 |
| Platform.requestExternalSystem / EXTERNAL_SYSTEM.requestOperation | 설계상 연동 가능, 권한 확인; 문 개방은 유효 승인 필수 | 검증 후 Platform이 준비한 같은 ACCESS_LOG의 접수·실제 결과 갱신, 관련 작업은 task_id로 연결 | 엘리베이터 이용 불가는 운반 중단·담당자 전달 |
| ACCESS_LOG.recordAccepted·recordSucceeded | 해당 요청의 실제 설비 응답 | accepted·succeeded·result_detail | 접수≠실제 성공; 무응답은 NULL·미확인 사유로 유지 |
| NOTIFICATION.send·confirm | 세대 접점과 확인 입주민의 세대 권한 확인 | delivery_state, confirmed·confirmed_at·confirmed_by | 전달≠확인≠차량 이동/수령/개방; 월패드 NULL 접점도 실제 전달 결과로 판단 |
| PARKING_VIOLATION.confirmResolved | 로봇 재확인 또는 권한 있는 직원 확인 | resolved=true, resolved_at 기록 | 알림 확인만으로 이동 완료 처리하지 않음 |
| PARCEL.confirmReceipt·recordStorage | 수령인 확인·로봇 보고 또는 지정 장소 보관 결과 | state·received_at 또는 storage_place 갱신 | 도착만으로 수령 완료 금지, 보관 실패는 보관 완료가 아님 |
| Platform.requestRedelivery / PARCEL.requestRedelivery | 기존 배송·보관 정보와 재배송 요청 권한 확인 | 같은 parcel_id의 새 TASK 생성, 최근 작업 갱신 | 이전 작업을 덮어쓰거나 새 PARCEL로 이력을 끊지 않음 |
| EV_CHARGE.updateState / PARKING_SPOT.updateOccupied | 외부 상태·주차면 보고 수신 | 충전 상태 또는 빈자리·점유 상태 안내 | 견인·강제 이동·충전 결제·물리적 커넥터 제어 제외 |
| Platform.requestAI / CONVERSATION | 사용 목적·동의·접근 권한 확인 | 음성·텍스트 요청 이해·정보 안내 지원 | AI는 사람의 출입 승인·최종 행정 판단을 대신하지 않음 |
| CONSENT·개인정보 삭제 메서드 | 목적·보관기한·권한 조건 확인 | 동의 갱신, 목적 달성·기한에 따른 삭제 | 구체적 보관 기간·인증 기술·삭제 실행 기술은 미선정 |

## 7. 무결성·권한·예외 처리 규칙

1. **로봇·배정:** ROBOT_TYPE은 역할 분류다. task_type과 종류·담당 구역·가용성을 함께 검사하며 종류만 맞는다고 배정하지 않는다. 작업 수락·진행 시 robot_id는 필수다.
2. **TASK와 PARCEL:** TASK.parcel_id는 배송 대상, PARCEL.task_id는 현재/최근 작업이다. PARCEL.task_id가 가리키는 TASK의 parcel_id는 같은 PARCEL이어야 한다. 재배송은 신규 TASK로 보존한다. Platform은 권한·목적 구역 검증과 흐름을 조정하고, PARCEL.requestRedelivery가 새 TASK.parcel_id와 자신의 최근 task_id를 함께 일관되게 갱신한다. 두 참조 중 일부만 반영된 결과를 성공 반환하지 않으며 실제 저장 원자성 구현 기술은 미선정이다.
3. **문 개방 승인:** 승인 요청 대상은 ACCESS_APPROVAL.resident_id로 저장한다. 응답자의 실제 신원·해당 세대 승인권은 호출 문맥에서 검증하고 요청 대상의 의미를 바꾸지 않는다. 과거 응답자 전체 이력·다중 응답 정책은 현재 속성만으로 확정하지 않는다.
4. **조건부 필수:** ACCESS_LOG.approval_id는 일반 관계상 선택이지만 request_type=문 개방이면 필수이고 유효 승인·대상 방문을 확인한다. 엘리베이터·충전 요청은 작업 문맥에 따라 task_id를 연결한다.
5. **미확인 값:** accepted/succeeded의 NULL은 아직 확인되지 않은 결과다. false와 구분하며 accepted=true만으로 succeeded=true를 만들지 않는다. result_detail에 실제 실패·미확인 사유를 남긴다.
6. **알림:** confirmed_by는 해당 세대 권한을 가진 RESIDENT여야 하며 confirmed=true면 확인자·확인시각을 함께 기록한다. via_robot_id=NULL만으로 실패·성공을 판정하지 않고 delivery_state·실제 접점 응답을 이용한다. 논리 전달은 HomeEndpoint와 RobotChannel.sendHomeNotification으로 정의한다. 대기는 전달 확인 전 또는 결과 미확인을 포함하며 성공 증거가 아니다. DeliveryReceipt.detail은 해당 시도의 사유로서 별도 영속 전달 이력을 추가한 것이 아니다. 구체적 장치 주소·통신 방식은 통신 구현 단계에서 정한다.
7. **입주민·직원 권한:** 입주민은 본인·권한 세대, 방문객은 안내·호출·승인 요청, 직원은 담당 민원·공지·작업, 시스템 관리자는 등록·권한·설정을 관리한다. ADMIN.role 값만으로 모든 세대의 개인정보 조회를 무조건 허용하지 않는다.
8. **통신 장애:** 마지막 확인 상태·갱신 시각과 오류 보고를 관리하고 복구 후 결과를 전달한다. 단절 중 즉시 서버 전송을 가정하지 않으며 결과를 추정하지 않는다. 구체적인 재시도·중복 방지·로컬 큐는 통신 구현 설계에서 정한다.
9. **위험:** 위험·판단불가 사건은 자동 청소로 처리하지 않고 플랫폼이 위치·상황을 담당 ADMIN에게 전달한다. 로봇 내부 안전 제어 방식은 이 CD에서 설계하지 않는다.
10. **개인정보:** 이름·연락처·음성/얼굴 참조·위치·번호판뿐 아니라 부재 정보와 민원·알림·이벤트·메시지 내용도 업무 목적과 권한으로 제한한다. 원본 영상·음성 저장이나 특정 인증 방식을 새로 확정하지 않는다.
11. **시각·완료:** assigned_at·started_at·completed_at·done_at·decided_at·resolved_at·confirmed_at은 각각 다른 사건이다. 요청·알림 확인·실제 수령·실제 이동을 같은 완료로 묶지 않는다.
12. **실장비와 설계:** 외부 연동 가능 환경을 가정한 클래스 계약이며 실제 개방·운행·충전 성공을 입증한 결과가 아니다. 근거 없는 응답시간·가용성·효과 수치는 추가하지 않는다.

**SRS v0.2 공통 예외 처리**

| 요구사항 | 처리 | 플랫폼·로봇의 책임 |
| --- | --- | --- |
| FR-EX-1 | 오류 기록 | 로봇·연동 시스템에서 받은 오류마다 발생 시각, 대상, 오류 유형, 처리 상태를 기록한다. |
| FR-EX-2 | 재시도 상태 전환 | 재시도 가능한 요청은 정책에 따라 재시도한다. 재시도 불가 또는 실패 지속 시 해당 요청을 실패로 전환한다. |
| FR-EX-3 | 오류 알림 | 서비스 이용 또는 안전에 영향을 주는 오류는 관련 입주민 또는 관리 담당자에게 알리고 처리 결과를 기록한다. |
| FR-EX-4 | 안전한 종료 및 대기 | 안전한 수행이 어려우면 작업을 중지하거나 안전하게 대기한다. 복구가 확인되기 전 위험 동작을 계속하지 않는다. |

안전 대기는 실행을 보류하는 동작이다. 이를 위해 기존 TASK.state에 대기 값을 추가하지 않는다. 중단이 확인된 작업에는 기존 중단 상태를 기록한다. 일반적인 미배정 요청과 오류로 재시도에 실패한 요청은 구분한다.

## 8. 시나리오·요구사항 대응

각 서비스 흐름을 관련 클래스와 요구사항 번호에 연결한다. 보조 흐름은 기존 기능의 범위 안에서 정의한다.

| 흐름 | 관련 클래스 | SRS v0.2·사업 요구 | CD 완료·예외 기준 |
| --- | --- | --- | --- |
| SD-01 민원 | RESIDENT·HOUSEHOLD·COMPLAINT·ADMIN·CONVERSATION·NOTICE | FR-101-1~4, FR-007·010 / BR-02·04 | 개인/권한 세대 조회, 접수·배정·완료 기록, 직원 전달 |
| SD-02 귀가 | ESCORT·TASK·ROBOT·EVENT·AREA | FR-102-1~4 / BR-05·08 | 지정 만남 장소→거주 동 공동현관, 위치·진행 보고, 위험 전달 |
| SD-03 방문·출입 | VISITOR·VISIT·ACCESS_APPROVAL·ACCESS_LOG·NOTIFICATION | FR-103-1~4, FR-008·010, FR-011 / BR-07·09 | 명시적 승인·유효성·설비 접수·실제 결과 구분 |
| SD-04 순찰·청소 | EVENT·TASK·AREA_CONTROL·MESSAGE·ADMIN | FR-102-3, FR-104-1~4, FR-012 / BR-03·08 | 일반 오염만 가용성 확인 후 배정; 중단·실패 사유 기록 |
| SD-04 확장 대상 · 다수 순찰·청소 | ROBOT·EVENT·TASK·Platform | FR-012-1, FR-012-3, FR-012-4, FR-012-5 / BR-03 | 대표 이벤트당 활성 청소 작업 최대 하나, 개별 작업당 수행자 최대 한 대, 재배정 이력 보존 |
| 공용 현장 정보 공유 · SD 반영 대상 | EVENT·MESSAGE·ROBOT·AREA·AREA_CONTROL·Platform | FR-012-2, FR-012-5 / BR-03 | 수신자별 도달·실패·미확인 구분, 복수 출처의 유효 정보 활용. 신규 SD 번호는 미정 |
| SD-05 주차 알림 | VEHICLE·PARKING_VIOLATION·NOTIFICATION | FR-105-2~3 / BR-09 | 알림 확인과 로봇/직원 재확인에 의한 실제 이동 분리 |
| SD-06 택배 | PARCEL·TASK·ACCESS_LOG·NOTIFICATION | FR-106-1~4, FR-107-12~13 / BR-09 | 수령 확인·보고, 부재 보관, 엘리베이터 실패 중단 |
| 사전 예약 보조 흐름 | VISIT_RESERVATION·VISIT·VISITOR·HOUSEHOLD | FR-103-2~3 관련, 결정안·ERD | 예약 조회를 방문과 연결; 예약만으로 출입 승인하지 않음 |
| 빈자리 보조 흐름 | PARKING_SPOT·AREA | FR-105-1 | 점유 보고와 구역 정보를 기준으로 위치 안내. 빈자리가 없으면 대체 구역 또는 재조회 방법 안내 |
| 충전 지원 보조 흐름 | EV_CHARGE·EXTERNAL_SYSTEM·ACCESS_LOG | FR-105-4 | 위치 안내·요청·상태 확인, 실패·중단 구분 |
| 재배송 보조 흐름 | PARCEL·TASK | 기존 재배송 결정·팀 용어표 | 같은 배송 정보에 새 작업을 연결하고 최근 작업 참조 갱신 |
| 컴패니언 공통 | ROBOT·HOUSEHOLD·NOTIFICATION·Platform | FR-006·008·010, FR-011, FR-012, FR-107-1~13 | 세대 알림·승인 응답과 컴패니언 기능을 아래에서 개별 추적 |

대표 발표 흐름은 **순찰·청소 협업과 방문객 출입 승인**이다. 예약·빈자리·충전·재배송은 기존 설계 결정을 따른다. FR-107의 세대 기능은 SRS v0.2에 따라 최종 범위에 포함한다.

**세대 컴패니언 책임 추적**

| SRS v0.2 | 기능 | 객체 책임·검토 기준 |
| --- | --- | --- |
| FR-107-1 | 음성 대화 및 감정 표현 | ROBOT이 음성 입력을 받아 Platform.requestAI의 응답을 음성과 감정 표현으로 전달한다. |
| FR-107-2 | 일정 관리 및 알림 | ROBOT이 식별된 구성원의 일정 등록·조회를 요청하고 해당 시각에 안내한다. 보완안 ①을 사용한다. |
| FR-107-3 | 가족 식별 및 맞춤 활동 추천 | HOUSEHOLD와 RESIDENT의 소속을 확인한 뒤 해당 구성원의 문맥에서 활동을 추천한다. 식별 방식은 미정이다. |
| FR-107-4 | 스마트기기 제어 | ROBOT이 세대·연동 기기·요청 동작을 확인하고 제어 결과를 안내한다. 응답이나 결과 확인이 없으면 제어 실패로 안내한다. |
| FR-107-5 | 안내방송 요약 및 부재중 알림 | 방송 내용과 방송 시점의 세대 부재 여부로 요약·부재중 알림을 구분한다. 현재 HOUSEHOLD.absent로 과거 부재를 역추정하지 않는다. |
| FR-107-6 | 플랫폼 로봇 메시지 수신 안내 | Platform이 AI 응답·HOUSEHOLD·RESIDENT·NOTICE와 방문·택배 메시지를 대상 세대 ROBOT에 전달한다. |
| FR-107-7 | 로봇 상태 보고 | ROBOT.reportStatus와 ROBOT.updated_at을 사용한다. |
| FR-107-8 | 동의 기반 기록 전송 | ROBOT이 전송 전에 CONSENT를 확인한다. 대화는 CONVERSATION, 생활 기록과 전송 범위는 보완안 ②에 대응한다. |
| FR-107-9 | 재실 이상 감지 보고 | ROBOT.reportEvent와 Platform.receiveEvent로 EVENT를 전달한다. 재실 보고 자체를 긴급 요청으로 처리하지 않는다. |
| FR-107-10 | 긴급 보호자 알림 요청 | Platform이 구성원에 연결된 보호자 수신 대상을 확인해 전달 결과를 구분한다. 보호자 전송 실패를 기록한 뒤 가능한 대체 경로 또는 관리 담당자로 전환한다(보완안 ③·④). |
| FR-107-11 | 타 로봇 협력 요청 | MESSAGE.sendViaPlatform과 Platform.relayMessage를 사용한다. 전달과 실제 작업 결과는 따로 확인한다. |
| FR-107-12 | 택배 도착 안내 | PARCEL.recordArrival 이후 플랫폼을 통해 전달된 도착 메시지를 같은 세대 ROBOT이 음성으로 안내한다. |
| FR-107-13 | 부재 시 문 앞 보관 요청 | ROBOT → Platform → 택배 로봇 순으로 요청한다. 요청 실패는 미처리로 알린다. 실제 보관 보고가 있을 때만 PARCEL.recordStorage로 장소·결과를 반영한다. |

**품질 요구사항 추적**

| SRS v0.2 | 구분 | CD에서 확인할 기준 |
| --- | --- | --- |
| NFR-001 | 안전성 | 통신 장애의 오류 상태를 기록하고 복구를 시도한다. |
| NFR-002 | 보안 | 사용자 개인정보와 로봇 데이터를 보호한다. |
| NFR-003 | 접근성 | 음성과 터치로 서비스에 접근할 수 있어야 한다. |
| NFR-004 | 확장성 | 새 로봇 종류를 공통 플랫폼에 추가할 수 있어야 한다. |
| NFR-005 | 권한 | 사용자 권한에 따라 데이터 조회와 기능 사용을 제한한다. |
| NFR-006 | 기록 관리 | 주요 작업 및 사용자 요청 내역을 저장한다. |

### BR-01~09 추적

| BR ID | 요구 | 책임·검토 |
| --- | --- | --- |
| BR-01 | 공통 규격 송수신 | RobotChannel·Platform·ROBOT·MESSAGE의 공통 입출력; 프로토콜 미선정 |
| BR-02 | 관리사무소 처리 | ADMIN·COMPLAINT·NOTICE·TASK·EVENT의 업무 권한·기록 |
| BR-03 | 다대다 작업 연계·정보 공유 | Platform이 대표 EVENT와 개별 TASK를 연결하고 수신자별 MESSAGE로 현장 정보를 전달한다. |
| BR-04 | 동의·권한·보관 | CONSENT·권한 검증·delete_after·record_until·최소 정보 |
| BR-05 | 상태 관제 | ROBOT.status·location·battery·updated_at, 마지막 확인 상태 |
| BR-06 | 로봇 추가 | ROBOT·ROBOT_TYPE·공통 송수신 계약; 새 종류 기능은 별도 구현 필요 |
| BR-07 | 명시적 승인 후 개방 | RESIDENT.can_approve·ACCESS_APPROVAL·ACCESS_LOG·권한·유효성 |
| BR-08 | 위험·판단불가 담당자 전달 | EVENT.severity·Platform.escalateToStaff·ADMIN |
| BR-09 | 확인과 실제 조치 분리 | NOTIFICATION.confirmed·PARKING_VIOLATION.resolved·PARCEL.state·ACCESS_LOG |

## 9. 설계 검토 사례

아래는 문서·상태·정보 흐름을 검토할 사례다. 실제 장비나 프로그램의 실행 시험 결과를 뜻하지 않는다.

| ID | 검토 조건 | 기대 설계 결과 |
| --- | --- | --- |
| CD-T01 | 종류가 같은 로봇 두 대 | 별도 robot_id·상태로 관리, 상속 클래스 추가 없이 ROBOT_TYPE 사용 |
| CD-T02 | 배정 전 작업·동행 요청 | TASK.robot_id=NULL로 보존, ESCORT는 해당 TASK에 필수 연결 가능 |
| CD-T03 | 로봇 배정·수락·진행 | 배정 시 robot_id 연결; 수락·진행 시 필수; TASK에 ‘배정’ 상태를 추가하지 않음 |
| CD-T04 | 작업 중단·실패 | TASK.state·done_at·result_detail 기록, 동행·충전도 각 허용 상태 사용 |
| CD-T05 | 민원 접수·배정·완료 | 제출자·담당자·received_at·assigned_at·completed_at·결과 구분 |
| CD-T06 | 승인 대기·거절·무응답·유효시간 경과 | 대기 및 응답 시각 관리, 유효 승인 없는 개방 요청 금지 |
| CD-T07 | 설비 접수 확인, 실제 결과 무응답 | accepted=true·succeeded=NULL 및 사유 유지, 실제 성공 안내 금지 |
| CD-T08 | 일반 오염과 위험·판단불가 | 일반 오염만 가능 여부 확인, 위험·불명은 담당자 전달 |
| CD-T09 | 알림 전달 후 확인 | delivery_state·confirmed·confirmed_by·confirmed_at 구분 |
| CD-T10 | 월패드로 정상 전달 | via_robot_id=NULL 허용, 별도 엔티티 없이 대체 인터페이스 사용; NULL만으로 실패 판정 금지 |
| CD-T11 | 차량 이동 알림 확인만 존재 | resolved·resolved_at을 갱신하지 않고 재확인 보고 대기 |
| CD-T12 | 로봇·직원에 의한 실제 이동 확인 | 해당 확인 근거로 resolved·resolved_at 갱신 |
| CD-T13 | 택배 도착·수령·부재·보관 실패 | 도착을 수령으로 만들지 않음, 수령인 확인+로봇 보고 필요, 보관 실패 분리 |
| CD-T14 | 같은 택배 재배송 | 신규 TASK.parcel_id=기존 parcel_id, PARCEL.task_id는 최근 작업, 이전 작업 보존 |
| CD-T15 | 엘리베이터 이용 불가 | 운반 중단·사유 보고·담당자 전달, 완료 표시 금지 |
| CD-T16 | 예약·빈자리·충전 보조 기능 | 기존 엔티티 사용, 예약만으로 승인 없음, 충전 물리 조작·결제 없음 |
| CD-T17 | 타 세대 민원·알림·승인 응답 | 등록 사용자·세대·행위 권한 확인 후 허용/거절 |
| CD-T18 | 통신 단절·복구 | 마지막 확인 상태·오류 관리, 단절 중 결과 추정 없이 복구 보고 반영 |
| CD-T19 | 보관기한·목적 달성·개인정보 조회 | 필요한 범위·권한·삭제 조건 적용, 구체적 기간은 미확정으로 유지 |
| CD-T20 | 전체 데이터·관계 대조 | 용어표 v3.1 반영 모델 28개·속성 184개·FK 57개와 NULL·상태·그림·Mermaid 일치 |
| CD-T21 | 타 세대를 가리키는 HomeEndpoint | 채널 호출 전 거절; via_robot_id=NULL만으로 월패드 대상을 확정하지 않음 |
| CD-T22 | 전달 결과가 true·false·NULL | 각각 전달·실패·대기; confirmed·실제 조치 완료를 자동 변경하지 않음 |
| CD-T23 | 민원 조회·재배송의 직접 결과 | 허용된 민원 속성만 조회; 재배송은 기존 택배의 새 TASK를 반환하고 이전 작업 보존 |
| CD-T24 | 민원 접수 직접 결과 | submit의 CommandResult와 성공한 객체에서 읽는 complaint_id를 구분; 저장 실패 시 접수번호 성공 안내 금지 |
| CD-T25 | 외부 요청 기록 준비·응답 | 권한·승인·연동 확인 후 Platform이 준비한 같은 ACCESS_LOG를 전달·갱신, 계층별 중복 생성 금지 |
| CD-T26 | 직원 로봇 후보·가용 로봇 없음 | 후보도 Platform 검증, 불가 시 AssignmentResult.result로 사유 안내·미배정 요청 유지; TASK 실패로 자동 종료 금지 |
| CD-T27 | 위험 전달·민원 직원 연결 | 각각 EVENT·COMPLAINT 문맥으로 담당 ADMIN에게 전달, 전달을 실제 조치 완료로 처리하지 않음 |
| CD-T28 | 방문 승인 요청·타 세대 문맥 | VISIT.requestApproval 대상 확인, 알림·승인·접점의 세대 일치 검증, 기존 approval_id로 응답 연결 |
| CD-T29 | 재배송 목적 구역 불명 | HOUSEHOLD→AREA 자동 매핑 가정 금지, 구역이 미확정이면 새 TASK 생성 금지 |
| CD-T30 | 개인 일정·구성원 식별·동의 철회 | 해당 구성원의 일정만 조회·알림, 맞춤 활동 추천, 철회된 범위의 대화·생활 기록 전송 차단 |
| CD-T31 | 미응답 기기·부재중 방송·긴급 알림 실패 | 기기 제어 실패를 안내하고 방송 당시 부재 세대에 알림. 보호자 전송 실패를 기록하고 가능한 대체 경로 또는 관리 담당자로 전환 |
| CD-T32 | 문 앞 보관 요청 전달 실패 | 해당 세대의 택배 도착을 음성 안내하고 미처리를 알림. 실제 보관·수령 상태 갱신 금지 |
| CD-T33 | 로봇·연동 시스템 오류 및 안전 영향 | 발생 시각·대상·유형·상태 기록. 정책에 따른 재시도와 실패 전환, 영향 대상 알림·결과 기록, 위험 작업 중지 또는 대기 |
| CD-T34 | 다수 로봇의 서로 다른 오염 보고 | 순찰 A→청소 A·B, 순찰 B→청소 A 연계를 추적한다. 각 작업에는 수행 로봇이 최대 한 대다. |
| CD-T35 | 동일 오염의 동시 보고 | 보고별 EVENT는 남고 대표 이벤트를 공유한다. 요청·수락·진행 중인 청소 작업 수는 대표당 최대 하나다. |
| CD-T36 | 후보 없음·위험·작업 실패 | 후보 없음은 미배정 요청, 위험은 담당자 전달, 실패 후 재배정은 기존 결과와 연결된 새 작업으로 확인한다. |
| CD-T37 | 한 수신자의 복수 출처와 한 발신자의 부분 전달 실패 | 로비는 순찰·주차·청소 정보를 함께 활용한다. 한 수신자의 실패가 다른 수신자의 전달 결과를 변경하지 않는다. |
| CD-T38 | 오래된 보고·통신 단절·중복 수신 | 유효한 최신 안내를 유지하고 중복 작업을 만들지 않는다. 마지막 상태와 대기·실패 사유를 기록해 관련 관리자 또는 요청자에게 알린다. |

## 10. 구현 단계에서 구체화할 사항

| 구분 | 내용 |
| --- | --- |
| 구현 기술 | DBMS·API·통신·AI·인증, 계정·자격증명 구조는 선정하지 않는다. |
| 통신 세부 | 논리 전달 계약은 HomeEndpoint·sendHomeNotification으로 정의했다. 실제 접점 주소·전송 규격·상관키·재시도·중복·로컬 큐·동시 응답 규칙은 구현 단계에서 구체화한다. |
| 개인정보 | 수집 목적에 따른 보관 기간·삭제 실행 절차·영상/음성 수집 조건을 구체화한다. |
| 데이터 제약 | 조건부 필수·권한·현재/최근 작업 일치를 데이터 제약과 메서드 검증에 함께 적용한다. |
| 협업 모델 대조 | 용어표 v3.1의 6개 속성·3개 선택 관계를 반영했다. 수정 ERD.md 공유 후 이름·타입·NULL·FK·다중성을 재대조한다. 중복 판정 기준, 정보 유효 기간의 수치, 재시도 방식은 미정이다. |
| 처리 이력 | 업무 결과·종료 시각과 전체 상태 변경 이력·재시도 큐·승인 응답 이력을 구분한다. |

## 부록 A. 정보 클래스·키·책임 요약

부록 A·B는 기존 28개 정보 클래스의 PK·FK를 정리한다. 4절 보완안은 이 집계에서 제외한다. 실선 연관과 객체 협력 점선은 의미가 다르며, FK나 메서드 인자로 등장한다고 삭제 생명주기를 공유하는 합성 관계를 뜻하지 않는다.

| 클래스 | 영역 | PK | 주요 메서드 |
| --- | --- | --- | --- |
| COMPLEX | CD-01 | complex_id | getHouseholds |
| HOUSEHOLD | CD-01 | household_id | getNotificationRobots |
| RESIDENT | CD-01 | resident_id | requestService / confirmNotification |
| CONSENT | CD-01 | consent_id | updateConsent |
| ADMIN | CD-01 | admin_id | assignTask / updateComplaint |
| AREA | CD-02 | area_id | getActiveControls |
| AREA_CONTROL | CD-02 | control_id | isActive |
| ROBOT_TYPE | CD-02 | type_id | matchesService |
| ROBOT | CD-02 | robot_id | reportStatus / reportEvent / receiveTask / forwardNotification |
| TASK | CD-02 | task_id | assign / accept / updateState / recordResult |
| EVENT | CD-02 | event_id | needsStaffReview |
| MESSAGE | CD-02 | message_id | sendViaPlatform |
| COMPLAINT | CD-03A | complaint_id | submit / assignAdmin / updateState / queryState |
| CONVERSATION | CD-03A | conv_id | deleteWhenExpired |
| NOTICE | CD-03A | notice_id | publish / search |
| VISITOR | CD-03B | visitor_id | deleteExpiredReference |
| VISIT_RESERVATION | CD-03B | reservation_id | getVisitPlan |
| VISIT | CD-03B | visit_id | requestApproval |
| ACCESS_APPROVAL | CD-03B | approval_id | recordDecision / isValid |
| EXTERNAL_SYSTEM | CD-03B | system_id | requestOperation / getOperationResult |
| ACCESS_LOG | CD-03B | log_id | recordAccepted / recordSucceeded |
| VEHICLE | CD-03C | vehicle_id | getNotificationHousehold |
| PARKING_SPOT | CD-03C | spot_id | updateOccupied |
| PARKING_VIOLATION | CD-03C | violation_id | confirmResolved |
| EV_CHARGE | CD-03C | charge_id | updateState |
| ESCORT | CD-03D | escort_id | startEscort / recordEnd |
| PARCEL | CD-03D | parcel_id | recordArrival / confirmReceipt / recordStorage / requestRedelivery |
| NOTIFICATION | CD-03D | notification_id | send / confirm |

## 부록 B. 전체 FK 관계 대조표

‘참조 클래스 수’는 FK 한 건이 가리키는 대상의 개수이고 ‘대상별 참조 건수’는 한 대상에 연결될 수 있는 레코드 수다. 문 개방 승인과 컴패니언 세대 등의 조건부 필수 규칙은 7절도 함께 따른다.

| FK 보유 클래스.속성 | 참조 클래스 | 참조 클래스 수 | 대상별 참조 건수 | 상세 영역 |
| --- | --- | --- | --- | --- |
| HOUSEHOLD.complex_id | COMPLEX | 1 | 0..* | CD-01 |
| AREA.complex_id | COMPLEX | 1 | 0..* | CD-02 |
| RESIDENT.household_id | HOUSEHOLD | 1 | 0..* | CD-01 |
| CONSENT.resident_id | RESIDENT | 1 | 0..* | CD-01 |
| VISIT_RESERVATION.household_id | HOUSEHOLD | 1 | 0..* | CD-03B |
| VISIT_RESERVATION.visitor_id | VISITOR | 1 | 0..* | CD-03B |
| VISIT.visitor_id | VISITOR | 1 | 0..* | CD-03B |
| VISIT.household_id | HOUSEHOLD | 1 | 0..* | CD-03B |
| VISIT.reservation_id | VISIT_RESERVATION | 0..1 | 0..* | CD-03B |
| VISIT.lobby_robot_id | ROBOT | 1 | 0..* | CD-03B |
| ACCESS_APPROVAL.visit_id | VISIT | 1 | 0..* | CD-03B |
| ACCESS_APPROVAL.resident_id | RESIDENT | 1 | 0..* | CD-03B |
| ACCESS_LOG.approval_id | ACCESS_APPROVAL | 0..1 | 0..* | CD-03B |
| ACCESS_LOG.system_id | EXTERNAL_SYSTEM | 1 | 0..* | CD-03B |
| ROBOT.type_id | ROBOT_TYPE | 1 | 0..* | CD-02 |
| ROBOT.area_id | AREA | 1 | 0..* | CD-02 |
| ROBOT.household_id | HOUSEHOLD | 0..1 | 0..* | CD-02 |
| AREA_CONTROL.area_id | AREA | 1 | 0..* | CD-02 |
| TASK.robot_id | ROBOT | 0..1 | 0..* | CD-02 |
| TASK.admin_id | ADMIN | 0..1 | 0..* | CD-02 |
| TASK.complaint_id | COMPLAINT | 0..1 | 0..* | CD-02 |
| TASK.event_id | EVENT | 0..1 | 0..* | CD-02 |
| TASK.previous_task_id | TASK | 0..1 | 0..* | CD-02 |
| TASK.area_id | AREA | 1 | 0..* | CD-02 |
| EVENT.robot_id | ROBOT | 1 | 0..* | CD-02 |
| EVENT.area_id | AREA | 1 | 0..* | CD-02 |
| EVENT.canonical_event_id | EVENT | 0..1 | 0..* | CD-02 |
| MESSAGE.from_robot_id | ROBOT | 1 | 0..* | CD-02 |
| MESSAGE.to_robot_id | ROBOT | 1 | 0..* | CD-02 |
| MESSAGE.task_id | TASK | 0..1 | 0..* | CD-02 |
| MESSAGE.event_id | EVENT | 0..1 | 0..* | CD-02 |
| NOTIFICATION.household_id | HOUSEHOLD | 1 | 0..* | CD-03D |
| NOTIFICATION.via_robot_id | ROBOT | 0..1 | 0..* | CD-03D |
| NOTIFICATION.source_event_id | EVENT | 0..1 | 0..* | CD-03D |
| CONVERSATION.robot_id | ROBOT | 1 | 0..* | CD-03A |
| CONVERSATION.resident_id | RESIDENT | 0..1 | 0..* | CD-03A |
| COMPLAINT.household_id | HOUSEHOLD | 1 | 0..* | CD-03A |
| COMPLAINT.robot_id | ROBOT | 0..1 | 0..* | CD-03A |
| COMPLAINT.admin_id | ADMIN | 0..1 | 0..* | CD-03A |
| COMPLAINT.event_id | EVENT | 0..1 | 0..* | CD-03A |
| NOTICE.admin_id | ADMIN | 1 | 0..* | CD-03A |
| ESCORT.resident_id | RESIDENT | 1 | 0..* | CD-03D |
| ESCORT.task_id | TASK | 1 | 0..* | CD-03D |
| VEHICLE.household_id | HOUSEHOLD | 0..1 | 0..* | CD-03C |
| PARKING_SPOT.area_id | AREA | 1 | 0..* | CD-03C |
| PARKING_VIOLATION.event_id | EVENT | 1 | 0..* | CD-03C |
| PARKING_VIOLATION.vehicle_id | VEHICLE | 0..1 | 0..* | CD-03C |
| PARKING_VIOLATION.spot_id | PARKING_SPOT | 0..1 | 0..* | CD-03C |
| EV_CHARGE.vehicle_id | VEHICLE | 1 | 0..* | CD-03C |
| EV_CHARGE.robot_id | ROBOT | 1 | 0..* | CD-03C |
| PARCEL.household_id | HOUSEHOLD | 1 | 0..* | CD-03D |
| PARCEL.robot_id | ROBOT | 0..1 | 0..* | CD-03D |
| PARCEL.task_id | TASK | 0..1 | 0..* | CD-03D |
| TASK.parcel_id | PARCEL | 0..1 | 0..* | CD-02 |
| ACCESS_LOG.task_id | TASK | 0..1 | 0..* | CD-03B |
| NOTIFICATION.confirmed_by | RESIDENT | 0..1 | 0..* | CD-03D |
| COMPLAINT.resident_id | RESIDENT | 0..1 | 0..* | CD-03A |

## 부록 C. 발표용 설명

“공용 로봇 6종과 세대 컴패니언은 ROBOT과 ROBOT_TYPE으로 구분하고 중앙 플랫폼을 통해 협업합니다. ERD의 28개 정보 클래스를 유지하면서 미배정 작업, 민원 처리 결과, 승인 응답, 알림 전달·확인, 재배송 이력에 필요한 컬럼과 관계를 반영했습니다. 출입 승인과 실제 개방, 알림 확인과 차량 이동, 택배 도착과 수령을 구분합니다. 순찰과 청소는 여러 개별 작업을 통해 다대다로 연결되고, 현장 정보는 플랫폼이 수신 로봇별로 전달합니다. 외부 설비는 연동 가능한 환경을 가정하되 실패·미확인도 설계하고, 실제 장비 제어·성능 검증과는 구분합니다. 세대 컴패니언의 13개 기능과 공통 오류 처리는 SRS v0.2를 따르며, 필요한 데이터 보완안은 기존 ERD와 따로 표시했습니다.”
