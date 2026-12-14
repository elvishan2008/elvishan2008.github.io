---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

## 한승엽 · Seungyub Han

제약·바이오 시험연구기관용 **LIMS(실험실 정보관리 시스템)** 를 개발·운영하는 백엔드 개발자입니다.
레거시 시스템을 운영하면서 구조를 개선하고, AI 에이전트로 개발·검증·배포 흐름을 자동화하는 일을 합니다.

### 하는 일

- **유지보수·운영**: 고객 요청 처리, 운영 결함 원인 추적·조치, 회차 단위 릴리즈 관리
- **구조 개선**: 단일 고객 시스템을 코어 + 고객사 모듈 구조로 전환, 도메인별 저장 로직을 공유 모듈로 분리
- **품질 관리**: 아키텍처 래칫(위반 수 증가 시 빌드 실패), 동등성 테스트 뒤 통합, 신·구 결과 섀도우 대조
- **개발 자동화**: Claude Code 훅·스킬·서브에이전트로 리뷰·빌드 판정·배포 전 점검 자동화, 무인 야간 개발과 매시 통합 빌드 운영

### 주요 사례

회사 소스는 공개하지 않고, 문제·판단·조치·결과만 익명화해 정리했습니다.

| 사례 | 키워드 |
|---|---|
| [이식 브랜치 폐지와 회차 릴리즈 전환](https://github.com/elvishan2008/engineering-notes/blob/main/cases/01-release-flow.md) | Git 브랜치 전략, 배포 |
| [단일 고객 LIMS를 다중 고객사 구조로](https://github.com/elvishan2008/engineering-notes/blob/main/cases/02-multi-customer-core.md) | 아키텍처, 멀티모듈 |
| [공유 저장 모듈 분리](https://github.com/elvishan2008/engineering-notes/blob/main/cases/03-shared-store-module.md) | 리팩토링, 포트/어댑터 |
| [입력 길이 상한을 DB 메타데이터에서 읽기](https://github.com/elvishan2008/engineering-notes/blob/main/cases/04-column-length-registry.md) | 설계, 중복 제거 |
| [인증 우회 경로 점검과 보완 절차](https://github.com/elvishan2008/engineering-notes/blob/main/cases/05-unauth-endpoint-audit.md) | 보안, 실측 검증 |
| [구조 부채를 꾸준히 줄이는 운영 규칙](https://github.com/elvishan2008/engineering-notes/blob/main/cases/06-tech-debt-operating-rules.md) | 래칫, 동등성 테스트 |
| [AI 에이전트 기반 개발 자동화](https://github.com/elvishan2008/engineering-notes/blob/main/cases/07-ai-dev-automation.md) | Claude Code, CI |

블로그 글: [Claude Code 에 퇴근 후 개발을 맡기기까지](/2026/12/14/claude-code-night-shift/)

### 기술

| 영역 | 사용 기술 |
|---|---|
| Backend | Java 8/21, Spring, MyBatis, Maven 멀티모듈 |
| Frontend | JSP, jQuery, AUIGrid, SpreadJS |
| Database | Oracle, MS SQL |
| DevOps | Git(Gitea), Jenkins, AWS(EC2·CodeDeploy, 학습) |
| Automation | Claude Code, Python, Node.js |

### 링크

- GitHub: [elvishan2008](https://github.com/elvishan2008)
- 사례 정리: [engineering-notes](https://github.com/elvishan2008/engineering-notes)
