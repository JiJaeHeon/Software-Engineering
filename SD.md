# SD — Sequence Diagram

## AI Companion Robot in Apartment

로봇 역할 정의를 바탕으로 주요 서비스의 메시지 전달 순서를 정리한 시퀀스 다이어그램. 내부 서버·DB·API 구조는 정하지 않고 **입주민, 로봇, 플랫폼, 관리사무소, 외부 설비** 사이의 상호작용만 다룸.

- 실선 화살표는 요청·전달, 점선 화살표는 응답·결과
- `alt / else`는 조건 분기, `par / and`는 동시에 일어나는 흐름, `opt`는 선택 흐름
- 거실 컴패니언 로봇·월패드는 세대 알림 접점. 실제 구현·연동 방식은 미정
- 인증 확인, 미응답 처리, 위험 상황 분기는 흐름을 명확히 하기 위한 설계 제안
- 구현 완료나 실제 장비 연동을 의미하지 않음. 출입·엘리베이터·보관함 연동 가능 여부는 별도 확인 필요

## 다대다(N:N) 상호작용 원칙

세대(세대주) 한 명이 여러 로봇을 이용하는 일대다 구조가 아니라, **여러 입주민과 여러 로봇이 중앙 플랫폼을 통해 연결되는 다대다 구조**로 설계함.

```mermaid
flowchart LR
    subgraph Residents[입주민]
        RA[입주민 A<br/>세대 101호]
        RB[입주민 B<br/>세대 101호]
        RC[입주민 C<br/>세대 202호]
    end
    Platform((중앙 플랫폼<br/>권한 확인 · 배정 · 전달))
    subgraph Robots[로봇]
        Admin[행정 지원 로봇]
        Patrol[순찰 로봇 1..n]
        Lobby[로비 안내 로봇 1..n]
        Cleaner[청소 로봇 1..n]
        Parking[주차 관리 로봇 1..n]
        Delivery[택배 운반 로봇 1..n]
        Home[세대 컴패니언·월패드]
    end
    RA <--> Platform
    RB <--> Platform
    RC <--> Platform
    Platform <--> Admin
    Platform <--> Patrol
    Platform <--> Lobby
    Platform <--> Cleaner
    Platform <--> Parking
    Platform <--> Delivery
    Platform <--> Home
```

| 구분 | 일대다(기존) | 다대다(수정) |
|---|---|---|
| 요청 주체 | 세대 대표(세대주) 한 명 | 등록된 입주민 개인 각각(RESIDENT) |
| 로봇 측 | 서비스별 로봇 한 대 | 같은 종류 여러 대 중 가용 로봇 배정(ROBOT) |
| 세대 알림 | 세대주가 수신·응답 | 세대 단위 전달(NOTIFICATION), 확인·응답은 권한 있는 입주민 누구나(confirmed_by) |
| 출입 승인 | 세대주 승인 | 승인권(can_approve) 보유 입주민 각각에게 요청, 먼저 도착한 유효 응답 채택 |
| 동시 요청 | 고려 안 함 | 요청별 TASK 생성, 플랫폼이 로봇 상태·구역·가용성으로 배정 |
| 로봇 간 협업 | 로봇 한 쌍의 고정 연계 | 여러 로봇의 보고를 여러 로봇의 개별 작업·정보로 연결(BR-03) |

- 입주민과 로봇은 서로를 직접 호출하지 않고 플랫폼을 경유
- 한 입주민이 여러 로봇을, 한 로봇이 여러 입주민의 요청을 처리
- 개별 TASK의 수행 로봇은 한 대(여러 로봇이 하나의 TASK를 동시에 수행하지 않음)
- 가용 로봇이 없으면 요청 상태로 대기(TASK.state=요청, robot_id=NULL)
- 로봇 간 직접 통신 없음. 정보 공유는 수신 로봇별 MESSAGE로 전달
- 권한 확인은 입주민 개인 단위. 본인 요청과 권한 세대 정보만 조회

## SD-01. 민원 접수 및 처리 현황 조회

**목적:** 여러 입주민의 민원을 관리사무소에 전달하고, 제출자 본인 또는 같은 세대의 권한 있는 입주민에게 처리 결과를 안내.

```mermaid
sequenceDiagram
    autonumber
    actor RA as 입주민 A (101호)
    actor RB as 입주민 B (101호)
    actor RC as 입주민 C (202호)
    participant Robot as 행정 지원 로봇
    participant Platform as 플랫폼
    actor Staff as 관리사무소 직원

    par 입주민 A 민원 접수
        RA->>Robot: 민원 내용 입력
        Robot->>Platform: 입주민 A 본인·세대 확인 요청
        Platform-->>Robot: 확인 결과
    and 입주민 C 민원 접수
        RC->>Robot: 민원 내용 입력
        Robot->>Platform: 입주민 C 본인·세대 확인 요청
        Platform-->>Robot: 확인 결과
    end
    alt 확인 성공
        Robot->>Platform: 입주민별 민원 요약·유형 제안 요청
        Platform-->>Robot: 정리된 민원 내용
        Robot-->>RA: 접수할 내용 확인 요청
        RA->>Robot: 내용 확인 및 제출
        Robot->>Platform: 민원 접수 요청 (세대·제출자 포함)
        Platform-->>Robot: 접수 번호 및 상태
        Robot-->>RA: 접수 완료 안내
        Platform->>Staff: 접수 민원 목록 전달
        Staff->>Platform: 민원별 담당 배정 및 처리 상태 등록
        RB->>Robot: 101호 민원 처리 현황 조회
        Robot->>Platform: 입주민 B 조회 권한 확인 요청
        Platform-->>Robot: 권한 세대 범위의 상태·결과 반환
        Robot-->>RB: 처리 현황 안내
    else 확인 실패
        Robot-->>RA: 재확인 또는 직원 연결 안내
    end
```

**보완 사항**

- 민원 제출자는 세대가 아닌 입주민 개인으로 기록(COMPLAINT.resident_id), 접수 세대도 함께 기록(COMPLAINT.household_id)
- 같은 세대 입주민의 조회는 권한 세대 범위에서만 허용. 다른 세대 민원 조회 금지
- 여러 입주민의 동시 접수는 민원별 접수 번호로 구분
- 동·호수 입력만으로 본인 확인 완료 처리 금지. 확인 방식은 추후 결정
- 저장 성공 후에만 접수 완료 안내. 요약 불가 시 입력 내용을 직접 확인받아 접수
- 공개 공지·행정 안내는 개인 민원 조회와 구분

## SD-02. 안심 귀가 동행

**목적:** 여러 입주민의 귀가 요청을 여러 순찰 로봇 중 가용 로봇에 연결하고 동행 결과를 관리.

```mermaid
sequenceDiagram
    autonumber
    actor RA as 입주민 A
    actor RB as 입주민 B
    participant Platform as 플랫폼
    participant P1 as 순찰 로봇 1
    participant P2 as 순찰 로봇 2
    actor Staff as 관리·안전 담당자

    par 동시 요청
        RA->>Platform: 귀가 동행 요청 및 만남 위치 전달
    and
        RB->>Platform: 귀가 동행 요청 및 만남 위치 전달
    end
    Platform->>Platform: 요청자별 권한·서비스 가능 구역 확인, 요청별 동행 작업 생성
    Platform->>P1: 동행 가능 여부 확인
    Platform->>P2: 동행 가능 여부 확인
    P1-->>Platform: 위치·배터리·상태
    P2-->>Platform: 위치·배터리·상태
    Platform->>Platform: 만남 위치·가용성 기준으로 요청별 로봇 한 대 배정
    alt 두 요청 모두 배정 가능
        Platform->>P1: 입주민 A 동행 배정
        Platform->>P2: 입주민 B 동행 배정
        Platform-->>RA: 만남 위치 및 배정 로봇 안내
        Platform-->>RB: 만남 위치 및 배정 로봇 안내
        P1-->>RA: 도착 및 동행 시작 안내
        loop 동행 중
            P1->>Platform: 위치·진행 상태 보고
        end
        alt 이상 없이 동행 종료
            P1->>Platform: 동행 완료 보고
            Platform-->>RA: 완료 안내
        else 위험 또는 운행 문제 발생
            P1->>Platform: 이상 상황 및 위치 보고
            Platform->>Staff: 대응 요청
            P1-->>RA: 상황 및 안전 안내
            Platform->>P2: 인근 위험 구역 정보 전달
        end
    else 가용 로봇 부족
        Platform->>P1: 먼저 접수된 요청 배정
        Platform-->>RB: 대기 순서 및 예상 안내, 요청 상태 유지
        Note over Platform,P2: 배정 가능 로봇이 생기면 대기 요청 배정
    end
```

**보완 사항**

- 동행 요청은 입주민 개인 단위(ESCORT.resident_id). 같은 세대의 여러 입주민도 각자 요청 가능
- 요청마다 별도 동행 작업 생성. 작업 하나에 순찰 로봇 한 대 배정
- 대기 순서 기준(접수 순·거리 우선 등)은 추후 결정
- 동행 중 이상 정보는 같은 구역의 다른 순찰 로봇과 공유 가능(SD-07)
- 호출 수단과 동행 종료 지점(지정 장소~거주 동 공동현관) 세부는 미정
- 로컬 안전 기능 우선. 플랫폼 응답 대기로 안전 정지 지연 금지
- 세대 내부 진입·침입자 직접 제압 제외

## SD-03. 방문객 도착 및 출입 승인

**목적:** 방문객 도착을 세대의 승인권 있는 입주민들에게 알리고, 유효한 승인 결과를 출입 시스템에 전달.

```mermaid
sequenceDiagram
    autonumber
    actor Visitor as 방문객
    participant Lobby as 현관·로비 안내 로봇
    participant Platform as 플랫폼
    participant Home as 세대 컴패니언·월패드
    actor RA as 입주민 A (승인권)
    actor RB as 입주민 B (승인권)
    participant Door as 출입 시스템

    Visitor->>Lobby: 방문 세대 및 목적 전달
    Lobby->>Platform: 세대 호출 요청
    Platform->>Platform: 방문 세대의 승인권 보유 입주민 확인
    Platform->>Platform: 승인 요청 대상 입주민별 승인 요청 생성
    Platform->>Home: 방문객 도착 및 승인 요청 전달
    par 승인권자에게 안내
        Home-->>RA: 방문 안내
    and
        Home-->>RB: 방문 안내
    end
    alt 승인권자 중 한 명이 유효 시간 내 승인
        RA->>Home: 출입 승인
        Home->>Platform: 승인 결과 및 응답자 전달
        Platform->>Platform: 응답자 권한·대상 방문·유효성 확인
        Platform->>Platform: 먼저 도착한 유효 응답 채택, 나머지 요청 종료
        Platform->>Door: 검증된 승인에 따른 문 개방 요청
        Door-->>Platform: 개방 처리 결과
        Platform-->>Lobby: 처리 결과 전달
        Lobby-->>Visitor: 개방 성공 또는 실패 안내
        Platform->>Home: 다른 승인권자에게 처리 완료 안내
        Home-->>RB: 입주민 A 승인으로 처리됨 안내
    else 모두 거절·미응답 또는 승인 검증 실패
        Platform-->>Lobby: 승인 미완료 안내
        Lobby-->>Visitor: 출입 불가 또는 경비 문의 안내
    end
```

**보완 사항**

- 승인 요청 대상은 세대주 한 명이 아닌 승인권(RESIDENT.can_approve) 보유 입주민 각각
- 방문 한 건에 승인 요청 여러 건 생성 가능(VISIT 1:N ACCESS_APPROVAL, 대상 입주민별 한 건)
- 먼저 도착한 유효 승인 채택. 이후 응답은 처리 완료 안내만 하고 개방 요청 재전송 금지
- 승인과 거절이 동시에 도착하는 경우의 우선순위는 설계 제안 단계(CD 6.2의 다중 응답 정책 미확정 항목과 협의 필요)
- 여러 방문객·여러 로비 로봇의 동시 호출은 방문 기록(VISIT)별로 독립 처리
- 음성 응답만으로 승인자 권한 확정 금지. 승인 없는 문 개방 금지
- 승인 접수와 문 개방 성공 구분. 출입 시스템 무응답 시 개방 여부 확인 필요 안내
- 로비 로봇의 방문객 신원 보증·독자적 문 개방 제외

## SD-04. 다수 순찰 로봇과 다수 청소 로봇의 작업 연계

**목적:** 여러 순찰 로봇이 발견한 일반 오염을 여러 청소 로봇의 개별 작업으로 연결하고, 중복 보고는 하나의 작업으로 묶으며, 위험 상황은 사람에게 전달.

```mermaid
sequenceDiagram
    autonumber
    participant PA as 순찰 로봇 A
    participant PB as 순찰 로봇 B
    participant Platform as 플랫폼
    participant CA as 청소 로봇 A
    participant CB as 청소 로봇 B
    actor Staff as 관리·안전 담당자

    par 여러 순찰 로봇의 보고
        PA->>Platform: 오염 E1 유형·위치 보고 (로비)
        PA->>Platform: 오염 E2 유형·위치 보고 (지하 1층)
    and
        PB->>Platform: 오염 E3 유형·위치 보고 (로비, E1과 동일 의심)
    end
    Platform->>Platform: 청소 가능 오염과 위험·판단불가 상황 구분
    Platform->>Platform: 중복 보고 확인 (E3를 대표 이벤트 E1에 연결)
    Note over Platform: 대표 이벤트별 활성 청소 작업 최대 하나

    alt 청소 가능한 일반 오염
        Platform->>CA: 상태·위치·담당 구역 확인
        Platform->>CB: 상태·위치·담당 구역 확인
        CA-->>Platform: 작업 가능
        CB-->>Platform: 작업 가능
        Platform->>CA: E1 청소 작업 T1 요청
        Platform->>CB: E2 청소 작업 T2 요청
        CA-->>Platform: T1 수락 및 시작 보고
        CB-->>Platform: T2 수락 및 시작 보고
        alt 청소 완료
            CA->>Platform: T1 완료 보고
            CB->>Platform: T2 완료 보고
            Platform-->>Staff: 작업별 완료 결과 전달
        else 장애물·고장 등 작업 중단
            CB->>Platform: T2 중단 사유 보고
            Platform->>Platform: T2 결과 보존, 같은 대표 이벤트의 새 작업 T3 생성
            alt 재배정 가능
                Platform->>CA: T3 청소 작업 요청 (이전 작업 T2)
                CA-->>Platform: T3 수락 및 시작 보고
            else 재배정 가능 로봇 없음
                Platform->>Platform: T3 요청 상태로 대기
                Platform->>Staff: 미처리 오염 및 확인 요청
            end
        end
    else 화재·침입·불명 액체 등 위험 또는 판단 불가
        Platform->>Staff: 위치·상황 전달 및 대응 요청
        Note over Platform,CB: 청소 로봇 출동으로 자동 연결하지 않음
    end
```

**보완 사항**

- 순찰 로봇 한 대의 여러 보고를 여러 청소 로봇이, 청소 로봇 한 대가 여러 순찰 로봇의 보고를 처리 가능
- 보고 로봇은 EVENT.robot_id, 수행 로봇은 TASK.robot_id, 작업 대상은 TASK.event_id(대표 이벤트)
- 중복 보고는 삭제하지 않고 EVENT.canonical_event_id로 대표 이벤트에 연결
- 중복 확인과 작업 생성은 원자적으로 처리(동시 보고 시 중복 작업 방지)
- 실패·중단·거절 후 재배정은 기존 작업 보존 후 새 작업 생성(TASK.previous_task_id)
- 동일 오염 판단 기준(구역·상세 위치·내용·시각)과 사람 확인 범위는 추후 결정
- 쏟아진 물 처리 가능 여부는 해당 로봇 사양 확인 필요
- 입주민 안전 알림은 대상과 전달 기준 결정 후 세대 접점으로 전달

## SD-05. 주차 문제 감지 및 차량 이동 알림

**목적:** 차량 이동이 필요한 상황을 해당 차량과 연결된 세대의 입주민들에게 알리고, 실제 이동은 로봇이 재확인.

```mermaid
sequenceDiagram
    autonumber
    participant Parking as 주차 관리 로봇
    participant Platform as 플랫폼
    participant Home as 세대 컴패니언·월패드
    actor RA as 입주민 A
    actor RB as 입주민 B
    actor Staff as 관리사무소 직원

    Parking->>Platform: 이중주차 등 의심 상황 보고
    Note over Parking,Platform: 차량번호·위치·발견 시각 전달
    Platform->>Platform: 등록 차량과 연결된 세대 및 알림 대상 입주민 확인
    alt 알림 대상 확인 가능
        Platform->>Home: 해당 세대에 차량 이동 알림 요청
        par 세대 입주민에게 안내
            Home-->>RA: 차량 위치 및 이동 요청 안내
        and
            Home-->>RB: 차량 위치 및 이동 요청 안내
        end
        RB->>Home: 알림 확인
        Home->>Platform: 확인 결과 및 확인 입주민 전달
        Note over Platform,RB: 알림 확인은 차량 이동 완료와 다름
        Platform->>Parking: 일정 시간 후 차량 이동 재확인 요청
        alt 이동 확인
            Parking-->>Platform: 차량 이동 확인
            Platform->>Home: 처리 완료 안내
        else 미이동
            Parking-->>Platform: 차량 그대로 있음
            Platform->>Staff: 차량·위치 확인 요청
        end
    else 대상 확인 불가 또는 오인식 의심
        Platform->>Staff: 차량·위치 확인 요청
    end
```

**보완 사항**

- 알림은 세대 단위로 전달(NOTIFICATION.household_id). 확인은 해당 세대 권한이 있는 입주민 누구나 가능(NOTIFICATION.confirmed_by)
- 세대주만 알림을 받는 구조 아님. 차량 소유 세대의 입주민 전체가 알림 대상
- 실제 이동 여부는 주차 로봇 재확인 또는 직원 확인으로 판정(PARKING_VIOLATION.resolved)
- 재확인 간격과 재알림 기준은 미정
- 감지·알림에 한정. 견인·과태료·결제 제외
- 빈자리 안내와 전기차 충전 지원은 세부 이용 흐름 결정 후 추가

## SD-06. 택배 운반 및 수령

**목적:** 여러 요청자의 운반 요청을 여러 택배 운반 로봇에 배정하고, 수령 세대의 입주민 누구나 수령할 수 있도록 처리.

```mermaid
sequenceDiagram
    autonumber
    actor Requester as 요청자 (입주민·택배 기사)
    participant Platform as 플랫폼
    participant D1 as 택배 운반 로봇 1
    participant D2 as 택배 운반 로봇 2
    participant Elevator as 엘리베이터
    participant Home as 세대 컴패니언·월패드
    actor RA as 입주민 A
    actor RB as 입주민 B

    Requester->>Platform: 운반 요청 여러 건 및 수령 세대 전달
    Platform->>Platform: 요청별 배송 작업 생성
    Platform->>D1: 배송 요청·경로·수령 방식 전달 (101호)
    Platform->>D2: 배송 요청·경로·수령 방식 전달 (202호)
    D1-->>Platform: 작업 수락 및 운반 시작
    D2-->>Platform: 작업 수락 및 운반 시작
    opt 층간 이동 필요
        D1->>Platform: 엘리베이터 사용 요청
        D2->>Platform: 엘리베이터 사용 요청
        Platform->>Platform: 엘리베이터 사용 순서 조정
        Platform->>Elevator: 사용 허가 확인 및 호출 요청
        Elevator-->>Platform: 사용 가능 여부
        Platform-->>D1: 탑승 가능 안내
        Platform-->>D2: 대기 안내
    end
    alt 경로 확보 및 문 앞 도착
        D1->>Platform: 101호 도착 보고
        Platform->>Home: 배송 도착 알림 요청
        par 세대 입주민에게 안내
            Home-->>RA: 택배 도착 안내
        and
            Home-->>RB: 택배 도착 안내
        end
        alt 세대 입주민 중 한 명 수령
            RB->>D1: 물품 수령 및 수령 확인
            D1->>Platform: 수령 확인·수령 입주민·배송 완료 보고
            Platform-->>Requester: 배송 완료 안내
            Platform->>Home: 수령 완료 안내
        else 부재 또는 수령 불가
            D1->>Platform: 수령 실패 보고
            Platform->>D1: 정해진 보관 장소로 복귀 요청
            D1->>Platform: 보관 성공 또는 실패 보고
            Platform->>Home: 보관 위치·재배송 안내 또는 확인 필요 알림
        end
    else 이동 불가 또는 운반 중단
        D1->>Platform: 실패 사유 및 현재 위치 보고
        Platform-->>Requester: 운반 중단 및 담당자 확인 안내
    end
```

**보완 사항**

- 수령 세대의 입주민 누구나 수령 가능. 수령 입주민은 수령 확인 시 기록
- 요청별 배송 작업에 운반 로봇 한 대 배정. 재배송은 같은 택배의 새 작업으로 생성하며 다른 로봇 배정 가능
- 여러 로봇의 엘리베이터 동시 요청은 플랫폼이 순서 조정. 조정 기준은 미정
- 요청자 권한, 엘리베이터 연동, 적재·수령 확인 방법, 부재 시 보관 장소는 추후 결정
- 실제 수령·보관 확인 전 완료 표시 금지
- 물품 내용물 정보 미사용. 운송에 필요한 최소 정보만 사용
- 세대 내부 진입 제외

## SD-07. 공용 로봇 간 현장 정보 공유

**목적:** 한 로봇이 발견한 현장 정보를 관련 있는 여러 로봇에 수신자별로 전달하고, 이를 입주민·방문객 안내에 활용.

```mermaid
sequenceDiagram
    autonumber
    participant Patrol as 순찰 로봇
    participant Platform as 플랫폼
    participant Cleaner as 청소 로봇
    participant Lobby as 로비 안내 로봇
    participant Delivery as 택배 운반 로봇
    actor Resident as 입주민·방문객
    actor Staff as 관리·안전 담당자

    Patrol->>Platform: 이동 장애물·통행 제한 위치 보고
    Platform->>Platform: 발생 위치·시각 및 최신 정보 여부 확인
    Platform->>Platform: 서비스·구역 기준 수신 로봇 선정 (모든 로봇에 일괄 전송 안 함)
    par 수신 로봇별 메시지 전달
        Platform->>Cleaner: 통행 제한 정보 전달
        Cleaner-->>Platform: 수신 확인
    and
        Platform->>Lobby: 통행 제한 정보 전달
        Lobby-->>Platform: 수신 확인
    and
        Platform->>Delivery: 이동 장애물 정보 전달
        Delivery-->>Platform: 수신 실패 또는 응답 없음
    end
    Platform->>Platform: 수신자별 전달 결과 기록
    opt 전달 실패
        Platform->>Staff: 전달 실패 및 대상 로봇 확인 요청
    end
    Lobby-->>Resident: 우회 경로 안내
    Cleaner->>Platform: 청소 진행 구역 통행 제한 공유 요청
    Platform->>Platform: 수신 대상 선정 및 수신자별 전달 반복
```

| 정보 제공 로봇 | 정보 활용 로봇 | 공유 정보 |
|---|---|---|
| 순찰 | 청소, 로비, 택배 | 오염 위치, 위험 구역, 이동 장애물 |
| 청소 | 순찰, 로비, 택배 | 청소 진행·완료 구역, 일시적 통행 제한 |
| 주차 | 순찰, 로비, 택배 | 차량 이동, 주차장 통행로 및 장애물 |
| 로비 | 순찰, 택배 | 로비 혼잡, 통행 제한 |
| 택배 | 순찰, 로비, 주차 | 이동 장애물, 통행 불가 구역 |

**보완 사항**

- 정보 하나를 여러 로봇에 보낼 때 수신 로봇별 메시지 생성(MESSAGE 발신·수신 각 한 대)
- 원인 이벤트 연결(MESSAGE.event_id). 발신 로봇은 원본 이벤트 보고 로봇과 일치
- 수신 확인은 전달 완료일 뿐 작업 완료가 아님(MESSAGE.delivery_state)
- 오래된 정보는 최신 상태로 적용 금지(EVENT.occurred_at, AREA_CONTROL.start_at/end_at 확인)
- 개인정보는 최소화. 서비스·구역·권한에 맞는 로봇에만 전달
- 재시도 횟수·간격은 구현 범위. 신규 SD 번호(SD-07)는 팀 협의 후 확정
