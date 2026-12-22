# JINHO LEE

**Security Engineer · Linux Threat Detection**

Linux 커널에서 발생하는 행위를 근거로 은닉형 위협을 탐지하는 시스템을 설계하고 구현합니다.
CERT / Red Team 성격의 보안 실무 경험을 탐지 로직과 제품 구조에 반영합니다.

*I design and build kernel-level detection for stealthy Linux threats, from eBPF sensors to hypervisor-side verification.*

| 분야 | 내용 |
|---|---|
| **Detection Engineering** | 행위 기반 탐지 규칙, 상관 분석, 회피 대응, MITRE ATT&CK 매핑 |
| **Linux Internals** | eBPF CO-RE, fentry / tracepoint / kprobe, raw 소켓과 BPF 필터 |
| **Virtualization Security** | KVM 게스트 메모리 관측(VMI), 에이전트 교차 검증 |
| **Security Operations** | 침해사고 분석·대응 협업, 웹·내부망 보안 점검 |

---

## ActiNova

**BPFdoor 계열 Linux 스텔스 백도어 탐지 시스템** · eBPF C, Go, Python

BPFdoor 계열은 리슨 포트를 열지 않고 raw 소켓에 classic BPF 필터를 붙여 매직 패킷을 기다립니다. 포트 점검에 잘 드러나지 않으므로, ActiNova는 백도어가 숨기기 어려운 **커널 행위**를 관측합니다.

```mermaid
flowchart LR
    subgraph HOST["Linux Host / KVM Guest"]
        K["eBPF 센서 6종<br/>커널"] -->|ring buffer| A["Go 에이전트<br/>판정 · 보강 · 디스크 스풀"]
    end
    V["VMI 모니터<br/>하이퍼바이저"] -.->|게스트 메모리 관측| HOST
    A -->|TLS · HMAC 서명| O["오케스트레이터<br/>저장 · 상관 분석"]
    V -->|프로세스 목록| O
    O --> C["관리 콘솔<br/>조사 · 대응 승인"]
```

**탐지 로직**

| 행위 지문 | 관측 지점 | ATT&CK |
|---|---|---|
| raw 소켓 생성 | `security_socket_create` | T1205.002 |
| 소켓에 BPF 필터 부착 | `sk_attach_filter`, `sk_attach_bpf` | T1205.002 |
| 비정상 권한 상승 | `commit_creds` + 조상 프로세스 맥락 | T1068 |
| 커널 스레드로 이름 위장 | `__set_task_comm` | T1036 |
| 게스트 안에서 숨긴 프로세스 | VMI 관측과 에이전트 보고 비교 | T1014 |

**설계 판단**

- **이름을 믿지 않는다.** 허용 목록은 프로세스 이름이 아닌 실행 파일 경로로 판단해 `tcpdump` 위장도 탐지합니다.
- **에이전트를 믿지 않는다.** 침해된 게스트의 에이전트는 속을 수 있으므로 하이퍼바이저 쪽 관측과 비교합니다.
- **유실을 숨기지 않는다.** 이벤트 순번과 커널 드롭 카운터로 누락을 드러냅니다.
- **대응은 사람이 승인한다.** 4개 게이트를 모두 통과해야 실행되며 기본값은 dry-run입니다.

**측정 결과** (2026-12-21)

| 항목 | 결과 | 조건 |
|---|---|---|
| 이벤트 전달 | 500 / 500, 커널 드롭 0 | 단일 호스트 |
| 에이전트 자원 | CPU 0.4%, 메모리 약 31 MB | raw 소켓 호출 약 30만 회/초, 1코어 기준 |
| 시스템 콜 처리량 저하 | 0.3 ~ 6.2% | 시스템 콜만 반복하는 최악 조건 |
| 숨긴 프로세스 탐지 | 10.0초 | KVM 게스트 1대, 결함 주입으로 재현 |

> **검증 범위**: 커널 6.6 호스트와 6.8 게스트 각 1대에서 무해 시뮬레이터로 시험했습니다. 실제 악성코드 샘플은 사용하지 않았고, 탐지율과 오탐률은 통계적 규모로 측정하지 않았습니다. VMI는 랩 수준 구현입니다.

[기술 백서](https://github.com/onlyoneprogramer/Actinova/blob/HEAD/docs/ko/02_ActiNova_Technical_Whitepaper.md) · [Technical Whitepaper (EN)](https://github.com/onlyoneprogramer/Actinova/blob/HEAD/docs/en/EN_02_ActiNova_Technical_Whitepaper.md) · [저장소](https://github.com/onlyoneprogramer/Actinova) · 소스 비공개

---

## PROJECT GUARDIAN

**Windows / Linux 호스트 보안 이벤트 탐지** · Java 21, Spring Boot 4, MySQL · v0.0.1 프로토타입

| 탐지 규칙 | 근거 | ATT&CK |
|---|---|---|
| 로그인 무차별 대입 | 같은 출발지에서 10분 안에 5회 이상 실패 | T1110 |
| 이벤트 로그 삭제 | Windows System 104 | T1070.001 |
| 새 서비스 설치 | Windows System 7045 | T1543.003 |

이 밖에 비정상 재부팅과 프로세스 비정상 종료를 기록합니다.

**도구 자체가 공격 표면이 되지 않도록** 설계했습니다. 외부 통신이 없고, 대시보드는 `127.0.0.1`에만 바인딩하며, Host 검증으로 DNS 리바인딩을 막고, 이벤트 XML은 XXE를 차단한 파서로 읽습니다.

[탐지 규칙](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/detection.md) · [보안 설계](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/security.md) · [아키텍처](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/architecture.md) · 소스 비공개

---

## Technical Skills

| 분야 | 기술 |
|---|---|
| **Languages** | C/C++, Go, Java, Python, C#, SQL |
| **Kernel & Virtualization** | eBPF, KVM, QEMU |
| **Backend** | Spring Boot, Spring Security, JPA, MySQL, PostgreSQL |

## Other Work

- [daejin-academy](https://github.com/onlyoneprogramer/daejin-academy): 학원 홈페이지와 LMS. Spring Security 기반 역할별 접근 제어 (소스 공개)
- [portfolio](https://github.com/onlyoneprogramer/portfolio): 경력과 전체 프로젝트

<sub>고객사, 기관, 사건 관련 정보는 공개하지 않습니다. ATT&CK 표기 중 T1205.002와 T1068은 ActiNova 문서 기준이며, 나머지는 행위를 기준으로 분류한 것입니다.</sub>
