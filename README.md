# JINHO LEE · Security Engineer

**숨어 있는 Linux 위협을 커널 수준에서 찾아내는 보안 엔지니어입니다.**
CERT / Red Team 성격의 보안 실무를 바탕으로, 탐지 시스템을 직접 설계하고 구현합니다.

*Security engineer building kernel-level threat detection for Linux with eBPF, Go and Java.*

`Linux Kernel` `eBPF` `Threat Detection` `KVM / VMI` `Incident Response`

---

## 대표 프로젝트

### [ActiNova](https://github.com/onlyoneprogramer/Actinova): Linux 스텔스 백도어 탐지

BPFdoor 계열 백도어는 포트를 열지 않아 포트 점검으로 드러나지 않습니다. ActiNova는 이를 **행위 지문**으로 찾아냅니다.

- **커널 센서**: raw 소켓, 소켓 필터 부착, 프로세스명 위장 등을 보는 eBPF CO-RE 센서 6종
- **회피 대응**: 이름 위장과 미끼 리슨 포트를 쓰는 회피 2종도 시뮬레이터로 탐지 확인
- **교차 검증**: VM 바깥에서 게스트의 숨긴 프로세스를 찾는 VMI 모니터 (랩 수준)
- **안전한 대응**: 프로세스 종료는 관리자 승인을 거쳐야만 실행

| 측정 항목 | 결과 | 조건 |
|---|---|---|
| 이벤트 전달 | 500 / 500, 커널 드롭 0 | 단일 호스트 |
| 폭주 중 에이전트 자원 | CPU 0.4%, 메모리 약 31 MB | raw 소켓 호출 약 30만 회/초, 1코어 기준 |
| 숨긴 프로세스 탐지 | 10.0초 | KVM 게스트 1대, 결함 주입으로 재현 |

<sub>무해 시뮬레이터로 시험했으며 실제 악성코드 샘플로는 검증하지 않았습니다. 탐지율과 오탐률은 통계적 규모로 측정하지 않았습니다.</sub>

[요약](https://github.com/onlyoneprogramer/Actinova/blob/HEAD/docs/ko/01_ActiNova_Executive_Summary.md) · [기술 백서](https://github.com/onlyoneprogramer/Actinova/blob/HEAD/docs/ko/02_ActiNova_Technical_Whitepaper.md) · [English](https://github.com/onlyoneprogramer/Actinova/blob/HEAD/docs/en/EN_01_ActiNova_Executive_Summary.md) · 소스 비공개

### [PROJECT GUARDIAN](https://github.com/onlyoneprogramer/guardian): 로컬 보안 이벤트 탐지

Windows와 Linux의 보안 이벤트를 수집하고 규칙으로 이상 징후를 기록하는 프로그램입니다. (v0.0.1 프로토타입)

- **탐지 규칙 5개**: 로그인 무차별 대입, 이벤트 로그 삭제, 새 서비스 설치, 비정상 재부팅, 프로세스 비정상 종료
- **근거 추적**: 탐지마다 원본 이벤트를 연결해 대시보드에서 바로 확인
- **보안 설계**: 외부 전송 없음, 관리자 권한을 요구하지 않음, 로컬에서만 접속

[탐지 규칙](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/detection.md) · [보안 설계](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/security.md) · [아키텍처](https://github.com/onlyoneprogramer/guardian/blob/HEAD/docs/architecture.md) · 소스 비공개

---

## 기술

| 분야 | 기술 |
|---|---|
| 보안 | 위협 탐지, 침해사고 분석·대응 협업, 웹·내부망 보안 점검 |
| 시스템 | Linux 커널 동작 분석, eBPF, KVM / VMI |
| 개발 | Go, C/C++, Java, Spring Boot, C#, Python, SQL |

## 개발 경험

- [daejin-academy](https://github.com/onlyoneprogramer/daejin-academy): 학원 홈페이지 + LMS. Spring Security로 역할별 권한 분리 **(소스 공개)**
- [portfolio](https://github.com/onlyoneprogramer/portfolio): 경력과 전체 프로젝트 정리

<sub>고객사, 기관, 사건 관련 정보는 공개하지 않습니다.</sub>
