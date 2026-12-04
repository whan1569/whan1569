# 이동환 | Donghwan Lee

산업용 장비 제어 소프트웨어 개발 · 엔지니어링 자동화  
데이터 엔지니어링 · 소프트웨어 시스템 개발 및 서비스 운영

[GMT Labs](https://gmt-labs.com) · [Engineering Showcase](https://github.com/whan1569/Engineering-Showcase)

## 01. 산업현장 경력 | 우진플라임

B&R Automation Studio 기반 산업용 사출기 제어 소프트웨어 개발.

- 고객사 맞춤 옵션 및 신규 기능 개발
- 산업용 장비 제어 및 현장 장애 분석
- 레거시 소프트웨어 구조 개선
- 하드웨어 통합 및 실장비 제품 검증
- 엔지니어링 자동화 도구 개발 및 사내 배포
- SVN 기반 소프트웨어 형상관리

| 개발 영역 | 구현 결과 |
|---|---|
| Dynamic Configuration | 코드 라인 24.7% 감소 |
| MHC Communication | 6개 통신 상태 및 장애 복구 구조 구현 |
| User Log | 코드 라인 24.8% 감소 및 데이터 정합성 개선 |
| CorePull | 병렬 공정 구현 및 독립 제어 모듈 개발 |
| IOForge | HW·IO 구성 업무 자동화 및 사내 배포 |
| FixMorph | 레거시 설정 데이터 이관 자동화 및 사내 배포 |
| 제품 검증 | 실장비 자동운전, Dry Cycle, TRACE 계측 |

<details>
<summary><b>1.1. 실행 환경에 따른 소프트웨어 구조 설계</b></summary>

### Dynamic Configuration

AR·IO·NC 구성 생성 로직의 실행 구조 개선.

외부 응답을 기다릴 필요가 없는 순차 처리 기능에 STEP 기반 실행 구조가 적용되어 있었습니다. 여러 실행 상태를 관리할 필요가 없는 기능이었기 때문에 함수 호출 순서로 구조를 변경하고 구성 생성, 적용, 메모리 해제의 역할을 분리했습니다.

| 측정 항목 | 개선 전 | 개선 후 |
|---|---:|---:|
| 비공백 코드 라인 | 458 | 345 |
| 주석·공백 제외 | 401 | 312 |
| STEP 참조 | 39 | 0 |
| case 구문 | 25 | 4 |

- 비공백 코드 기준 24.7% 감소
- 주석·공백 제외 코드 기준 22.2% 감소

### MHC Communication

외부 장치와의 통신은 여러 Scan에 걸쳐 실행 상태를 유지해야 했습니다. 송수신 처리와 통신 상태를 분리하고 수신 기능은 매 Scan 실행하도록 변경했습니다.

- 6개 통신 상태 구성
- 송수신 및 초기화 역할 분리
- Timeout, Retry, Watchdog 적용
- 통신 실패 시 초기화 복귀 경로 구현

장기 실장비 안정성은 별도 검증 대상으로 구분했습니다.

</details>

<details>
<summary><b>1.2. 비동기 실행 및 메모리 생명주기</b></summary>

온도카드 센서 타입 변경 시 화면 설정값과 실제 카드 적용값이 일치하지 않는 문제를 분석했습니다.

여러 Scan에 걸쳐 실행되는 비동기 기능 블록에서 함수 지역변수를 참조하고 있었습니다. 기능 블록의 실행 기간과 참조 데이터의 생명주기가 일치하지 않는 구조였습니다.

기존 센서 설정 로직을 유지하면서 참조 데이터 저장 영역을 Task 단위로 변경했습니다.

- 비동기 실행 완료까지 참조 데이터 유지
- 신규·기존 카드 타입 판별, 채널 매핑 및 센서값 변환 분리
- 신형·구형 온도 표시 및 외부 온도 표시 오류 개선

원격 적용 이후 실제 카드 설정값과 화면 설정값이 일치하는 것을 확인했습니다.

</details>

<details>
<summary><b>1.3. 하드웨어 상태를 고려한 장애 복구</b></summary>

비상정지 해제 이후 소프트웨어의 복구 판단 시점과 실제 하드웨어 복구 완료 시점이 일치하지 않는 문제를 분석했습니다.

기존 안전 조건과 재가동 절차를 유지하면서 하드웨어의 정상 상태 확인을 반영하도록 복구 처리 구조를 변경했습니다.

모터 교체 및 개선 소프트웨어 적용 이후 현장 시사출을 진행했으며, 해당 복구 조건에서 장비 전체의 전원을 다시 투입하지 않고 재가동할 수 있음을 확인했습니다.

</details>

<details>
<summary><b>1.4. 공정 시퀀스 및 독립 제어 모듈 개발</b></summary>

### CorePull 병렬 동작

기존 순차 제어 구조에서 사출과 CorePull이 병렬로 동작하도록 고객사 맞춤 기능을 구현했습니다.

상위 축 제어 상태와 실제 장비 동작의 일치를 고려해 공용 제어 구조를 분석하고 옵션의 실행 구조를 구성했습니다.

- 공용 제어 파일 3개 유지
- 1개 파일 수정
- 요청한 병렬 공정 동작 정상 확인

### 독립 CorePull 모듈

옵션 추가 시 공용 제어 코드에 의존성이 누적되는 구조를 개선하기 위해 독립 모듈을 개발했습니다.

| 구성 | 구현 내용 |
|---|---|
| 실행 환경 | 20ms Cyclic Task |
| 소스 구조 | 독립 C/H 모듈 |
| Context | 요청 시점 설정값 보존 |
| 요청 관리 | Request ID 기반 요청·응답 구분 |
| 상태 관리 | Bitmask 및 상태 기반 제어 |

GCC C90 환경에서 호스트 테스트 10/10 통과. 실제 축 제어 연결 및 실장비 구동은 별도 검증 단계입니다.

</details>

<details>
<summary><b>1.5. 데이터 처리 구조 및 정합성 개선</b></summary>

### User Log Refactoring

장비 설정값을 단위 문자열에 따라 변환한 뒤 다시 보정하는 과정에서 값이 중복 계산되는 문제를 분석했습니다.

변환 규칙 선택과 실제 계산을 분리하고 최종값과 단위를 하나의 계산 경로에서 결정하도록 변경했습니다.

| 측정 항목 | 개선 전 | 개선 후 |
|---|---:|---:|
| 비공백 코드 라인 | 721 | 542 |
| 주석·공백 제외 | 637 | 494 |

- 비공백 코드 24.8% 감소
- 주석·공백 제외 코드 22.4% 감소
- 속도 로그 스케일 오류 보정 및 중복 변환 제거
- 기존 Heater 상태 및 외부 온도·CMS 통신 기능 유지

별도로 REC·FIX 반복 저장 시 파일명 길이가 증가하여 로딩이 정체되는 문제를 수정했습니다.

</details>

<details>
<summary><b>1.6. 하드웨어 통합, 형상관리 및 제품 검증</b></summary>

### Hardware & Software Integration

- CPU 및 하드웨어 모듈 구성 정합성 확인
- 모듈과 Library 버전 호환성 및 Data Object 검토
- POWERLINK / X2X 구성 확인
- Automation Studio 4.3 → 4.12 개발 환경 분기

### SVN 형상관리

| 관리 영역 | 대상 |
|---|---|
| 소스 및 구성 | Logical, Physical |
| 프로젝트 | APJ, PKG 및 참조 파일 |
| 의존성 | Library 및 버전 정보 |
| 생성 산출물 | Binaries, Diagnosis, Temp 등 |

제품별 개발 환경의 재현을 위해 관리 대상과 재생성 가능한 산출물을 구분했습니다. TH·DL 기종군의 보존된 SVN 변경 기록 22건 중 20건의 상세 변경 내용을 정리했습니다.

### 제품 검증

- 실장비 기본 동작 및 개별 장치 제어
- 자동운전 시퀀스 및 Dry Cycle
- NEP 성능 시현 기술지원 및 PLC TRACE 기반 동작시간 계측

시험한 범위 내에서 검증 결과를 기록했습니다.

</details>


[산업현장 기술 기록](https://github.com/whan1569/Woojin_works)

### IOForge | 엔지니어링 자동화

산업용 장비의 하드웨어 및 I/O 구성 정보를 편집하고 설정 산출물을 생성하는 Windows 데스크톱 프로그램.

**Python · PySide6 · JSON · XML · CSV**

| 항목 | 구현 결과 |
|---|---|
| 집중 구현 및 실장비 시험 | 4일, 사전 정보수집 제외 |
| 생성 산출물 | HW XML, IO XML, CSV |
| 하드웨어 지원 | B&R, KEB, KEBA |
| 배포 | 2026년 9월 핵심 기능 사내 배포 |

<details>
<summary><b>시스템 아키텍처 및 도메인 모델</b></summary>

```mermaid
flowchart TD
    A["IOForge Editor"] --> C["공통 프로젝트 모델"]
    B["Admin Studio"] --> C
    C --> D["구성 검증 및 생성기"]
    D --> E["HW XML"]
    D --> F["IO XML"]
    D --> G["IO CSV"]
```

HW 구성, I/O 매핑 및 확인 문서를 동일한 프로젝트 모델을 기준으로 생성하도록 구성했습니다.

| 데이터 모델 | 관리 대상 |
|---|---|
| Controller / Node | 제어기 및 통신 구성 |
| Rack / Slot | 물리적 장착 위치 |
| Module / Card | 카드 정의 및 생성 규칙 |
| Channel / Signal | 입출력 채널 및 프로그램 변수 |
| Standard | 장비별 표준 구성 |
| Project | 개별 장비 구성 |

카드와 신호 정보를 JSON 기반으로 분리하고 내부 객체 ID와 물리 주소를 별도로 관리했습니다. 신규 카드와 신호 추가 시 핵심 프로그램 변경 범위를 줄였습니다.

</details>

<details>
<summary><b>로컬 실행 및 공유 데이터 관리</b></summary>

현장의 장비별 예외사항을 파악하기 전에 중앙 표준을 확정하면 예외가 발생할 때마다 중앙 구조를 변경해야 하는 문제가 있었습니다.

로컬에서 장비 구성을 자유롭게 편집하고 축적된 구성 중 검증된 데이터를 Standard로 등록하도록 설계했습니다.

- 서버 연결과 독립적인 편집·저장·생성
- 공유 저장소와 로컬 프로젝트 분리
- Push/Pull 기반 프로젝트 공유
- Standard 변경 이력 관리
- 기존 사용자 데이터 보존 및 레거시 생성 옵션 마이그레이션
- 백업 및 임시 파일을 활용한 저장 구조

</details>

<details>
<summary><b>생성 데이터 정합성 및 UI 성능 개선</b></summary>

### 생성 데이터 검증

동일한 모델에서 생성된 파일이 서로 일치하더라도 실제 하드웨어 구성과 일치한다는 보장은 없습니다. 실제 카드 배열, 물리적 슬롯 순서, 모션 구성 및 생성 규칙을 독립적으로 검증하도록 구성했습니다.

- 물리적 Rack·Slot 순서 기반 구성 생성
- 모션 구성 및 IO 매핑 검증
- 누락 항목과 불필요하게 생성된 항목 검사
- 기존 Standard 호환성 유지

### Qt UI Lifecycle

화면 전환 시 위젯을 반복 생성하고 Delegate가 누적되는 구조를 개선했습니다.

화면 전환과 데이터 변경을 구분하고 Qt Model의 dataChanged를 이용하여 필요한 표시 영역만 갱신하도록 변경했습니다.

기존 객체를 재사용하도록 구성했으며 회귀 테스트에는 반복 탭 전환 400회와 객체 재사용 100회 시나리오를 포함했습니다.

</details>

<details>
<summary><b>업무 처리 구조 및 배포 결과</b></summary>

| 기존 업무 구조 | 개선 업무 구조 |
|---|---|
| 현장 구성 변경 | 현장 구성 변경 |
| 전문 담당자 작업 요청 | IOForge 직접 편집 |
| 작업 대기 | 구성 검사 |
| HW·IO 파일 개별 수정 | 산출물 자동 생성 |
| 결과 전달 | 최종 Build |
| Build 및 장비 검증 | 실장비 검증 |

현장 작업자가 장비 구성 정보를 직접 입력하고 산출물을 생성하도록 변경했습니다. 반복적인 요청·대기·전달 과정을 줄이고 최종 Build 및 실장비 검증은 유지했습니다.

2026년 9월 핵심 기능 사내 배포 이후 레거시 호환성과 생성 규칙, UI 안정성을 개선했습니다.

</details>


### FixMorph | 레거시 데이터 마이그레이션

구형 산업용 모니터의 설정값을 신형 프로그램의 데이터 구조에 맞게 이관하는 Windows 데스크톱 프로그램.

**Python · PySide6 · Regex · Stack · Dictionary · CSV**

| 항목 | 구현 결과 |
|---|---|
| 회귀 테스트 기준 | 경로·자료형 일치 필드 4,951개 |
| 출력 | 변환 FIX 및 Audit CSV |
| 데이터 보호 | 원본 파일 및 신형 구조 보존 |
| 적용 | 사내 배포 및 현장 이관 지원 |

<details>
<summary><b>파싱 및 데이터 이관 구조</b></summary>

```mermaid
flowchart TD
    A["구형 FIX"] --> C["구조체 파싱"]
    B["신형 FIX"] --> C
    C --> D["전체 경로 및 자료형 비교"]
    D --> E["선택적 값 이관"]
    E --> F["변환 데이터 검증"]
    F --> G["FIX"]
    F --> H["Audit CSV"]
```

구형과 신형 프로그램은 구조체 배치, 자료형 및 신규 필드 구성이 다를 수 있기 때문에 기존 파일 전체를 복사하지 않았습니다.

중첩 구조체를 Stack 기반으로 파싱하고 전체 필드 경로와 자료형을 비교합니다. 신형 데이터를 구조 기준으로 사용하고 호환 가능한 기존 설정값만 반영하도록 구현했습니다.

</details>

<details>
<summary><b>데이터 보호 및 정합성 검증</b></summary>

| 데이터 유형 | 처리 방식 |
|---|---|
| 호환 데이터 | 기존 설정값 이관 |
| 신형 전용 데이터 | 신형 구조 및 설정 유지 |
| 하드웨어 매핑 및 보호 영역 | 신형 구성 보존 |
| 원본 파일 | 수정 및 덮어쓰기 방지 |

신형 FIX의 전체 라인을 다시 작성하지 않고 변경 대상 값만 교체하여 기존 구조를 보존했습니다.

변환된 파일과 신형 FIX의 정렬된 필드 경로 및 자료형 집합을 비교하고 불일치 시 결과 생성을 중단하도록 구성했습니다.

Audit CSV에는 변경 전후 값과 변경·유지·제외 사유를 기록합니다.

4,951개는 실제 변경 성공 수량이 아닌 샘플의 구조적 일치 필드 기대값입니다.

</details>

<details>
<summary><b>현장 적용 및 업무 처리 개선</b></summary>

구형 모니터 교체 이후 발생한 설정 데이터 호환 문제와 저장 영역 문제를 분리하여 분석했습니다.

저장 영역 정상화 및 설정 데이터 재구성 이후 반복 재부팅을 통해 초기 알람이 정리되는 것을 확인했습니다.

| 기존 처리 방식 | 개선 처리 방식 |
|---|---|
| 파일 확보 | 파일 확보 |
| 구조 및 필드 수동 비교 | 구조 자동 비교 |
| 설정값 개별 반영 | 호환 데이터 자동 이관 |
| 변경 내역 개별 확인 | Audit CSV 기반 확인 |
| 실장비 검증 | 실장비 검증 |

자동 이관 제외 항목 및 장비 사양 일치 여부는 별도로 검증합니다. 최종 생산 검증은 후속 확인 대상으로 구분했습니다.

</details>


---

## 02. GMT Labs | 데이터 엔지니어링 및 서비스 운영

금융 데이터 수집, 저장, 정제, 분석, 실시간 모니터링 및 서비스 운영 시스템.

[운영 서비스 — gmt-labs.com](https://gmt-labs.com)

| 제품 | 구현 영역 |
|---|---|
| GMT Discovery | 글로벌 기업 데이터 수집 및 분석 |
| GMT Hunt | 주식 시계열 처리 및 실시간 관측 |
| GMT Macro Hunt | 국가별 거시 데이터 및 환율 분석 |
| GMT Crypto Discovery | 가상자산 데이터 비교 분석 |
| GMT Crypto Hunt | 현물·파생상품 실시간 모니터링 |
| GMT Hub | 회원·인증·결제·라이선스·배포 |

### 주요 구현 성과

| 측정 항목 | 결과 |
|---|---|
| 글로벌 주식 수집 대상 | 16,676종목 |
| 거시 데이터 통합 범위 | 31개국 · 21통화 |
| 프로그램 구조 재편 | Python 모듈 141개 |
| JSON 전체 파싱 | 2회 → 1회 |
| 100종목 UI 처리 p95 | 20.95ms (오프라인) |
| 평가 연산 및 저장 | 24,000건 / 19.37초 (메모리 DB) |
| Hunt 자동화 테스트 | 기존 테스트 120개 통과 |
| 주식 가중치 검증 | 63,816봉 |
| 환율 파라미터 검증 | 112,841봉 · 525개 조합 |

<details>
<summary><b>2.1. 전체 시스템 아키텍처</b></summary>

```mermaid
flowchart TD
    A["외부 금융 데이터 공급처"] --> B["REST · WebSocket · Scheduler"]
    subgraph Local["Local Environment"]
        B --> C["수집 · 정제 · 검증"]
        C --> D["Parquet · SQLite · JSON"]
        D --> E["제품별 분석 엔진"]
        E --> F["PySide6 · QPainter · Plotly"]
    end
    F <-->|"인증 · 권한 · 배포"| G["GMT Hub API"]
    G --> H["PostgreSQL"]
    I["React Web Client"] --> G
```

사용자 PC에서 수행할 수 있는 금융 데이터 처리와 중앙에서 관리해야 하는 서비스 기능을 구분했습니다. 로컬은 수집·정제·저장·분석·시각화, 중앙은 회원·결제·라이선스·배포를 담당합니다.

기존 데이터 형식과 분석 수식을 유지하면서 Python 모듈 141개를 재편했습니다.

| 계층 | 역할 |
|---|---|
| Core | 도메인 데이터 및 분석 연산 |
| Application | 수집 작업 조율 및 서비스 |
| Infrastructure | 외부 API, 데이터 저장, 인증 |
| Desktop | UI, Worker 및 사용자 입력 |

</details>

<details>
<summary><b>2.2. 데이터 수집 및 처리 파이프라인</b></summary>

```mermaid
flowchart TD
    A["Universe 선정"] --> B["데이터 수집"]
    B --> C["Mapping · 정제"]
    C --> D["품질 및 적격성 검증"]
    D --> E["분석 데이터 저장"]
    E --> F["검증 결과 발행"]
```

| 국가 | 수집 대상 |
|---|---:|
| 홍콩 | 5,544종목 |
| 일본 | 3,810종목 |
| 중국 | 7,322종목 |
| 합계 | 16,676종목 |

외부 API 호출 제한과 이전 데이터 재사용을 고려해 전체 대상을 한 번에 실행 작업으로 등록하지 않고 현재 처리하는 Batch만 Future로 관리했습니다.

- 기본 100종목 Batch / 2 Worker, 사용자 환경에 따라 조절
- 수집 완료 데이터 즉시 저장 및 작업 참조 해제
- API 요청 실패와 정상적인 데이터 부재 구분
- 수집 상태, 스키마와 이전 수집 결과를 확인해 필요한 데이터만 재수집
- 인증 및 호출 제한 오류 발생 시 Worker 요청 조정

</details>

<details>
<summary><b>2.3. 데이터 저장 아키텍처</b></summary>

| 저장 방식 | 적용 영역 | 선택 근거 |
|---|---|---|
| PostgreSQL | 중앙 서비스 | 다중 사용자, 트랜잭션 및 정합성 |
| SQLite | 로컬 시계열·포트폴리오·설정 | 개별 조회·변경 및 독립 실행 |
| Parquet | 금융 분석 데이터 | 컬럼 조회, 압축 및 대량 분석 |
| JSON | 원천 데이터 및 구성 | 원본 보존, 재처리 |
| CSV | 외부 데이터 및 산출물 | 독립적인 확인 및 호환성 |

전체 시장의 동일 재무 항목을 읽고 계산할 때는 Parquet를 사용하고 개별 데이터 조회 및 변경에는 SQLite를 사용했습니다.

대량 데이터 조회에서는 50,000행 단위 Chunk 처리, 조건 Filter 및 조회 결과 재사용을 적용했습니다.

</details>

<details>
<summary><b>2.4. 데이터 정제 및 품질 관리</b></summary>

기업별 재무 데이터의 제공 항목, 기간 및 단위가 달라 원천 데이터를 그대로 분석에 사용하지 않았습니다.

- 재무 항목 Mapping, 통화 및 단위 통일
- 재무 기간 구분
- 결측값과 실제 0 구분
- 중복 제거, 출처 및 유효성 확인

일정 기간 누적되는 손익 데이터와 특정 시점의 상태를 나타내는 재무상태 데이터를 구분했습니다. 최근 4분기 데이터가 모두 확보된 경우 TTM을 계산하고, 부족한 경우 공급처 TTM 및 최근 연간 데이터를 확인합니다.

7개 품질 기준, 0~100 품질 점수, A~D 품질 등급을 통해 분석 대상과 제외 대상을 구분했습니다.

동일한 원천 JSON의 해석 결과를 재사용하도록 변경하여 전체 파싱을 2회에서 1회로 줄였습니다. 파싱 횟수 기준 50% 감소이며 전체 처리시간 감소율은 아닙니다.

</details>

<details>
<summary><b>2.5. 데이터 정합성, 스냅샷 및 복구</b></summary>

```mermaid
flowchart TD
    A["현재 데이터 V1"] --> B["기존 분석 유지"]
    C["신규 데이터 처리"] --> D["Working Dataset V2"]
    D --> E{"데이터 검증"}
    E -->|"통과"| F["CURRENT 전환"]
    E -->|"실패"| A
    F --> G["V2 발행"]
```

기존 운영 데이터를 직접 변경하면 중간 결과가 조회될 수 있어 기존 데이터와 신규 생성 데이터를 별도 세대로 관리했습니다. 필수 컬럼, 스키마, 유효 종목 및 분석 결과를 검증한 뒤 현재 데이터 참조를 변경합니다.

### Migration & Recovery

- SHA-256 기반 파일 확인 및 SQLite 데이터·스키마 비교
- 이관 대상 및 기존 데이터 상태 기록
- 검증된 Stage 생성 및 원본 보존
- Atomic Replace 및 작업 중단 이후 복구
- 업데이트 시 사용자 데이터와 설정 유지

</details>

<details>
<summary><b>2.6. 공용 데이터베이스 및 상태 관리</b></summary>

Discovery와 Hunt가 공용 로컬 데이터 영역을 활용하도록 변경하고 제품별 분석 데이터와 사용자 공용 데이터를 구분했습니다.

- 공용 포트폴리오, 종목 식별 및 메타데이터
- 기준통화 및 사용자 환경 설정
- 개별 프로그램의 분석 및 시계열 데이터
- 기존 저장 구조에서 공용 구조로의 마이그레이션

SQLite WAL 및 트랜잭션을 활용한 프로그램 간 동시 조회·변경 상황을 검증했습니다. 각 프로그램은 독립적으로 실행할 수 있으며 공용 데이터 구조가 없는 환경에서는 필요한 구조를 생성합니다.

</details>

<details>
<summary><b>2.7. 실시간 스트림 처리 및 비동기 실행</b></summary>

| 데이터 | 처리 방식 |
|---|---|
| 현재가 | 최신 상태 중심 갱신 |
| 확정 OHLCV | 시간 순서 및 확정 상태 보존 |
| 분석 결과 | Worker에서 연산 |
| 사용자 화면 | 변경 데이터 중심 갱신 |

반복적으로 유입되는 현재가 이벤트는 Coalescing을 통해 불필요한 UI 처리를 줄이고 확정 봉은 CandleBatch 단위로 순서를 유지했습니다.

```mermaid
flowchart TD
    A["REST · WebSocket"] --> B["현재가 이벤트"]
    A --> C["확정 Candle"]
    B --> D["Coalescing"]
    C --> E["CandleBatch"]
    D --> F["분석 및 상태 관리"]
    E --> F
    F --> G["UI Model 갱신"]
```

데이터 수집, 연산, 화면 실행 영역을 분리하고 외부 데이터 수신 실패와 정상적인 분석 결과를 구분하도록 구성했습니다.

</details>

<details>
<summary><b>2.8. 이종 금융 데이터 통합 및 정규화</b></summary>

### Macro

국가와 통화가 일대일로 대응하지 않는 경우를 고려해 국가 데이터와 통화 데이터를 구분했습니다.

- 31개국 거시 데이터 · 21개 통화
- 국가별 금리 및 경제 데이터
- 동일 기준통화 기반 환율 비교
- 서로 다른 시간축 및 데이터 제공 주기 처리

환율 방향을 반전할 때는 종가뿐 아니라 OHLC 전체의 변환 관계를 고려했습니다.

### Crypto

- 현물·파생상품 데이터 독립 수집
- UTC 기준 시계열 정렬
- 거래대금 기반 체결 압력 계산
- 거래대금 가중 및 균등 가중 방식 분리
- 기간별 유효 관측값 집계 및 Coverage 관리

체결 압력은 거래 방향에 따른 관측 지표이며 실제 순자금 유입액과 구분합니다.

</details>

<details>
<summary><b>2.9. 분석 엔진 및 점수 계산 구조</b></summary>

### Discovery

| Value Model | Weight |
|---|---:|
| Earnings Yield | 35% |
| FCF Yield | 30% |
| PBR | 20% |
| PSR | 15% |

| Stability Model | Weight |
|---|---:|
| 부채 안정성 | 30% |
| 현금흐름 | 25% |
| 유동성 | 20% |
| 이자보상능력 | 15% |
| ROA | 10% |

결측값을 0점으로 처리하지 않고 실제로 확보된 유효 지표의 가중치를 재정규화합니다. 가치 모델은 최소 2개, 건전성 모델은 최소 3개 유효 지표를 기준으로 계산합니다.

### Hunt

- WAVE: 가격 및 거래량 기반 관측
- Aurora: 변동성과 경계 거리 기반 관측
- 시간봉별 독립 상태 관리
- 종목별 파라미터 Override
- 공통 기준값 및 사용자별 설정
- 상태 변화에 따른 알림

점수는 시장 상태를 비교하는 관측 지표이며 예측 확률이나 매매 수익률을 의미하지 않습니다.

</details>

<details>
<summary><b>2.10. 분석 모델 및 파라미터 검증</b></summary>

### STOCK — 가중치 후보 검증

20종목의 63,816개 봉으로 17개 구성을 비교했습니다. 시간순 Train / Tune / Test 분리, 제약 로지스틱 학습 및 L2 정규화를 적용했습니다.

| 방향 | 전체 구간 | 선별 구간 | AUC |
|---|---:|---:|---:|
| BUY | 57.9% | 65.7% | 0.512 |
| SELL | 59.5% | 69.8% | 0.514 |

1 ATR 유리한 가격 움직임 관측 비율을 비교한 결과입니다. 선별 구간 비율은 높아졌으나 AUC는 독립적인 예측 모델로 사용하기에 충분하지 않았습니다. 초기 가중치 후보 평가에 활용했습니다.

### MACRO — 파라미터 검증

실제 환율 데이터 112,841봉, 가중치 및 정규화 배율 525개 조합 비교.

| 시간봉 | 기존 IC | 후보 IC |
|---|---:|---:|
| 1시간봉 | 0.05714 | 0.04984 |
| 일봉 | 0.01686 | 0.03811 |

사전 개선 조건을 충족하지 못해 기존 기본값을 유지했습니다.

[STOCK 연구 기록](https://github.com/whan1569/Engineering-Showcase/blob/main/docs/GMT_STOCK_HUNT_ML_검증.md) · [MACRO 연구 기록](https://github.com/whan1569/Engineering-Showcase/blob/main/docs/GMT_MACRO_HUNT_FX_검증.md)

</details>

<details>
<summary><b>2.11. 렌더링 및 처리 성능 최적화</b></summary>

전체 시장 분포에는 Plotly, 반복 갱신되는 실시간 관측 화면에는 PySide6 및 QPainter를 사용했습니다.

- 분석 Worker와 UI 실행 영역 분리
- 연산 결과 캐싱 및 UI Model 기반 상태 전달
- 변경된 행 및 영역 갱신
- QPainter 기반 차트·다각형 렌더링

| 측정 항목 | 10종목 | 50종목 | 100종목 |
|---|---:|---:|---:|
| 초기 처리 | 0.64초 | 2.98초 | 5.98초 |
| 연산·캐시 p95 | 24.61ms | 19.54ms | 23.59ms |
| UI 처리 p95 | 22.96ms | 20.55ms | 20.95ms |
| Python Peak Memory | 4.26MiB | 19.05MiB | 37.65MiB |
| 평가 저장 건수 | 2,400 | 12,000 | 24,000 |
| 평가 연산 및 저장 | 2.04초 | 10.81초 | 19.37초 |

Linux / Python 3.12 / Qt Offscreen, 종목별 모의 입력 240개 확정 봉 및 3개 시간봉. 평가 연산·저장은 메모리 DB 기준입니다.

Hunt 자동화 테스트 120개 통과는 기존 기록입니다. 실제 외부 API 수신 및 Windows 배포 환경 성능과 구분한 오프라인 검증입니다.

</details>

<details>
<summary><b>2.12. GMT Hub — 중앙 서비스 및 결제 시스템</b></summary>

**React · TypeScript · FastAPI · SQLAlchemy · Alembic · PostgreSQL**

```mermaid
flowchart TD
    A["Web Client"] --> C["HTTPS"]
    B["Desktop Client"] --> C
    C --> D["FastAPI"]
    D --> E["인증 · 상품 · 라이선스"]
    D --> F["결제 · 정기과금"]
    D --> G["배포 관리"]
    E --> H["PostgreSQL"]
    F --> H
    F --> I["PortOne · KCP"]
```

회원가입 및 로그인, JWT 인증, 상품별 라이선스 및 기기 관리, 구독 상태와 프로그램 이용 권한 연동, 관리자 WebAuthn 인증을 구성했습니다.

외부 결제에서 처리가 완료되었지만 서버에서 응답을 받지 못하는 경우를 고려하여 결제 실패와 결과 미확인 상태를 구분했습니다.

| 구현 구조 | 목적 |
|---|---|
| Idempotency Key | 중복 요청 처리 방지 |
| Row Lock | 동일 데이터의 동시 변경 제어 |
| SKIP LOCKED | 과금 Worker 간 작업 충돌 방지 |
| Reconciliation | 외부 결제 결과와 내부 기록 대조 |
| Audit Log | 결제 및 상태 변경 기록 |

SQLAlchemy와 Alembic으로 데이터 모델 및 스키마 변경 이력을 관리하고 SQLite 개발 환경과 PostgreSQL 서비스 구성을 구분했습니다.

</details>

<details>
<summary><b>2.13. 서버 인프라, 설치 및 배포</b></summary>

### 서버 환경

- Ubuntu 기반 서비스 환경
- HTTPS 및 Cloudflare 연결
- React / TypeScript 웹 서비스
- FastAPI 및 Uvicorn API
- 정기 과금 Worker, 데이터베이스 및 설치파일 관리

### Desktop Distribution

PyInstaller와 Inno Setup을 활용해 프로그램별 독립 설치 및 실행 환경을 구성했습니다.

- 제품 식별 코드 및 배포 버전 분리
- 프로그램별 설치파일, 라이선스 및 기기 확인
- 업데이트 버전 확인
- 기존 사용자 데이터 및 설정 유지
- 업데이트 이전 데이터 백업 및 복구

</details>

---

## 03. 기타 개발 프로젝트

### RoboSketch | 로봇 시퀀스 편집 및 제어 코드 생성

**Python · PySide6 · JSON · Node Graph · INFORM III**

로봇 동작, 실행 조건 및 리소스를 시각적으로 구성하고 제어기별 코드로 변환하는 프로그램.

<details>
<summary><b>시스템 구성 및 구현 결과</b></summary>

```mermaid
flowchart TD
    A["Sequence Editor"] --> C["Project Domain Model"]
    B["Resources"] --> C
    C --> D["Diagnostics"]
    C --> E["JSON Storage"]
    D --> F["Controller Adapter"]
    F --> G["코드 · 티칭 · 매핑 문서"]
```

| 구성 요소 | 역할 |
|---|---|
| Node / Edge | 동작 및 실행 순서 |
| Job | 독립 실행 단위 |
| Signal / Variable | 입출력 및 조건 |
| Position | 티칭 위치 참조 |
| Controller Profile | 제어기별 생성 기준 |
| Adapter | 제어 명령 변환 |

첫 번째 Adapter는 Yaskawa YRC1000 / INFORM III입니다. 실제 장비 좌표를 임의로 생성하지 않고 현장에서 티칭할 위치 참조로 관리합니다.

Node 편집, 프로젝트 JSON 저장·복원, 리소스 매핑, 진단, JBI 및 티칭 시트·매핑표 생성, GitHub Actions Windows 빌드 구성을 구현했습니다.

실제 로봇 구동 검증은 별도로 필요합니다.

</details>


### NCForge | STL 형상 처리 및 CAM 역설계

**Python · Mesh Processing · NC Parsing · Spatial Analysis**

기존 NC의 공정 구조를 분석하고 형상 기반 좌표 생성 결과를 정량적으로 검증하는 개발 프로젝트.

<details>
<summary><b>NC 구조 분석 및 형상 처리 알고리즘</b></summary>

| 분석 항목 | 데이터 규모 |
|---|---:|
| STL Triangle | 13,464 |
| Unique Vertex | 6,732 |
| NC 이동 좌표 | 약 30,825 |

형상과 직접 관계없는 반복 공정과 형상 의존 공정을 구분했습니다. 기존 NC의 공정별 분해·재조립 결과가 원본과 바이트 단위로 일치하는 것을 확인했습니다.

형상과 공구의 공간 관계를 기반으로 경로 생성 결과를 검증했습니다.

| 측정 항목 | 기존 NC | 생성 NC |
|---|---:|---:|
| 가공 Pass | 47 | 34 |
| 비교 좌표 | 3,951 | 10,539 |

| 오차 지표 | 결과 |
|---|---:|
| Mean Symmetric Error | 2.319mm |
| Mean Hausdorff Distance | 6.435mm |

Voxel Pitch 0.05mm 기준 실험 결과입니다. 기존 CAM과 동등한 가공 정확도는 확보하지 못했으며 Simulator 통과 및 실장비 가공은 검증되지 않았습니다.

</details>


### UN Comtrade Collector | 무역 데이터 수집 및 분석

**Python · REST API · Pandas · CSV · Streamlit · Plotly**

국가별 무역 데이터를 수집하고 금액, 물량, 평균 단가 및 운송 방식의 관계를 분석하는 프로그램.

<details>
<summary><b>데이터 수집 구조 및 분석 모델</b></summary>

```mermaid
flowchart TD
    A["UN Comtrade API"] --> B["Python Collector"]
    B --> C["CSV Storage"]
    C --> D["Pandas Aggregation"]
    D --> E["Streamlit · Plotly"]
```

국가 및 HS Code 기준 월별 데이터 수집, 수입·수출 및 운송 방식 구분, 완료 기간 Skip, API 호출 제한 대응 및 CSV 캐싱을 구현했습니다. 수집과 분석을 분리해 저장 데이터 조회 시 외부 API를 다시 호출하지 않도록 구성했습니다.

| 분석 데이터 | 활용 목적 |
|---|---|
| Trade Value | 거래 금액 및 시장 규모 |
| Quantity | 거래 물량 |
| USD / QTY | 평균 거래 단가 |
| Period | 기간별 변화 |
| Mode of Transport | 운송 구조 |

현재 물량과 이전 평균 단가를 기준으로 산출한 예상 물량을 비교해 거래 금액 변화가 물량 또는 단가에 얼마나 영향을 받았는지 확인합니다. 해외 시장 및 유통 상품 검토 과정에서 실제 활용하고 있습니다.

</details>


[Source Repository](https://github.com/whan1569/UN_Comtrade_Collector)

### VODiscovery | 벡터 기반 콘텐츠 추천

4인 팀 프로젝트 — PM 및 추천 알고리즘 개발 담당.

**Python · SentenceTransformer · NumPy · MySQL · React · Node.js**

<details>
<summary><b>개인 구현 영역 및 팀 서비스 구조</b></summary>

### 개인 담당

PM 및 개발 범위 관리, 추천 알고리즘 및 벡터 데이터 처리, 기술 도입 검토, 웹 개발 담당 팀원 기술지원, AWS·Docker 공동 구성.

```mermaid
flowchart TD
    A["MySQL 콘텐츠 정보"] --> B["줄거리 · 감독 · 출연진"]
    B --> C["SentenceTransformer"]
    C --> D["Vector Storage"]
    E["시청 콘텐츠"] --> F["Cosine Similarity"]
    D --> F
    F --> G["Top 5 추천 후보"]
```

| 구현 항목 | 구성 |
|---|---|
| Embedding Model | all-MiniLM-L6-v2 |
| 입력 데이터 | 줄거리 · 감독 · 출연진 |
| 배치 저장 | 1,000건 단위 |
| 벡터 식별 | asset_id |
| 검색 방식 | Cosine Similarity |
| 출력 | Top 5 유사 콘텐츠 |

ChromaDB 기반 저장·검색 구조를 설계했으며 실제 추천 실험은 Pickle과 NumPy 기반입니다.

### 팀 서비스

React 사용자 화면, Express API, MySQL 데이터 관리, JWT 인증, TMDB API, AWS EC2 및 Docker.

최종 웹은 MySQL에 저장된 추천 결과를 조회하도록 구성했습니다. 팀원 2명이 웹 구현을 담당했고 본인은 PM과 추천 개발을 담당했습니다. AWS 배포 및 최종 시연은 공동으로 진행했습니다.

ChromaDB 최종 운영 배치 및 벡터 실험 결과의 웹 DB 적재 연동은 확인 범위에 포함되지 않습니다.

</details>


---

## 04. 기술 포트폴리오 및 개발 기록

[Engineering Showcase](https://github.com/whan1569/Engineering-Showcase) · [산업현장 기술 기록](https://github.com/whan1569/Woojin_works)

<details>
<summary><b>기타 개발 및 실험 기록</b></summary>

| 프로젝트 | 구현 내용 |
|---|---|
| [Item Listup](https://github.com/whan1569/Item_listup) | 비정형 상품 정보 수집·정제·규칙 기반 분류 |
| [Car Parts Scan](https://github.com/whan1569/car_parts_scan) | YOLOv8 기반 이미지 세그멘테이션 학습 |
| [Car Parts Scan AutoML](https://github.com/whan1569/car_parts_scan-AutoML-MLflow-) | MLflow 기반 실험 추적 및 지표 비교 |
| [Fund Data Collector](https://github.com/whan1569/fund_data_collector) | 자산군별 데이터 수집 및 Parquet 저장 |
| [Coin](https://github.com/whan1569/Coin) | 가상자산 데이터 수집 및 시각화 |
| [Nara](https://github.com/whan1569/nara) | 공공조달 데이터 활용 |
| [TradingBot](https://github.com/whan1569/TradingBot) | 거래 시스템 구조 실험 |

[전체 개발 기록 및 기존 프로젝트 분류](./ARCHIVE.md)

</details>

