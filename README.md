# seokpan-hybrid-infra

**「石나가는 판단(SeokPan)」 2차 프로젝트에서 AWS 인프라와 ROSA 클러스터를 구축한 Terraform 코드와 온프레미스 백업 서버의 VPN 설정을 관리합니다.**

[1차 프로젝트](https://github.com/seokpan/seokpan-infra)에서 온프레미스 Kubernetes에 구축한 실시간 투표형 오목 서비스를 AWS에 배포했습니다. 사용자 요청은 AWS에서 처리하고, 장애 시 온프레미스에 보관한 백업으로 서비스를 복구하도록 설계했습니다. 시험 일정에 맞춰 Red Hat OpenShift Service on AWS(ROSA) 클러스터를 생성하고 삭제할 수 있도록 **네트워크와 데이터베이스를 클러스터와 분리해 관리했습니다.**

[전체 서비스 구성](https://github.com/seokpan/seokpan-hybrid-docs#architecture) · [ROSA 설치와 연결 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TJUNG03_COMPLETED_RESULTS_20261016.md) · [AWS 공통 인프라와 VPN 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md)

## 인프라 구성

![Terraform의 세 관리 영역과 ROSA에서 MariaDB 및 Valkey로 연결하는 경로, 온프레미스 백업 VM에서 VPN을 통해 RDS에 접속하는 경로](docs/seokpan-hybrid-infra.svg)

[구성도 확대](docs/seokpan-hybrid-infra.svg) · [클러스터 정의](terraform/rosa/cluster.tf) · [워커 노드 접근 규칙](terraform/rosa/bindings.tf)

MariaDB와 Valkey의 보안 그룹은 `foundation`에서 관리했습니다. 클러스터를 다시 만들면 워커 노드의 보안 그룹이 달라질 수 있어 **워커 노드에서 두 서비스로의 접속을 허용하는 규칙 두 개는 `rosa`에 뒀습니다.** 클러스터 삭제 시 해당 규칙을 먼저 제거하고, 공통 네트워크와 데이터베이스는 다음 시험에 재사용할 수 있도록 구성했습니다.

> 시험에는 새 테스트 DB를 사용했습니다. [기존 데이터 이관과 운영 서비스 전환](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)은 시험 범위에서 제외했습니다. 전체 서비스의 재해 복구 목표를 달성했는지도 검증하지 못했습니다.
>
> 시험을 마친 뒤 [ROSA 클러스터와 모니터링 스냅샷 4개](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)를 삭제했습니다. [AWS 공통 인프라와 Terraform 상태 파일을 보관하던 원격 저장소](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md)도 정리했습니다.

## 담당과 역할

| 담당자 | 담당 영역 | 주요 작업 |
| --- | --- | --- |
| **정태훈** (팀장) | ROSA와 GitOps 연동 | 클러스터 생성과 삭제, 워커 노드의 데이터 접근 규칙 설정, 배포 전 연결 검사와 부하 시험 지표의 유효성 검사 자동화 |
| **이유빈** | AWS 공통 인프라, 네트워크 | `bootstrap`과 `foundation` 통합 실행, VPC와 IAM 구성, WireGuard VPN 연결 |
| **김상희** | 데이터, 백업과 복구 | MariaDB와 Valkey 구성, TLS 설정, 백업과 복원 스크립트 작성 |
| **최유준** | CI, 이미지 저장소, 측정 | ECR과 CI 권한 구성, 워커 노드의 이미지 다운로드 권한 설정, 시험 및 비용 관리 |

김상희가 작성한 RDS와 Valkey 설정, 최유준이 작성한 ECR 설정은 이유빈이 `foundation`에 통합해 적용했습니다. [담당별 작업과 인계 기준](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TEAM_WORK_AND_HANDOFF_GUIDE.md#role-navigation)

## 저장소 구조

| 경로 | 주요 내용 |
| --- | --- |
| [terraform/bootstrap](terraform/bootstrap/) | Terraform 상태 파일을 보관하는 S3 버킷과 Terraform 실행 역할 |
| [terraform/foundation](terraform/foundation/) | 네트워크, 데이터베이스, 백업용 S3, ECR, VPN 서버와 ROSA 공통 IAM 역할 |
| [terraform/rosa](terraform/rosa/) | 클러스터, OIDC 공급자, Operator별 IAM 역할과 데이터 접근 규칙 |
| [ansible](ansible/) | WireGuard 설정, 데이터 백업과 복원, OpenShift GitOps 초기 설치 |
| [scripts](scripts/) | MFA 세션 발급, ROSA 생성과 삭제, 배포 전 개별 점검 |
| [tools](tools/) | 시험 환경 점검, 부하 발생, 지표 수집과 검증 |
| [docs](docs/) | 클러스터 수명 주기, 애플리케이션 기동과 시험 절차 |
| [.github/workflows](.github/workflows/) | Terraform 코드와 실행 도구 검사 |

## Terraform State

Terraform을 독립적으로 실행하는 디렉터리(루트)를 세 개로 나눴습니다. 하나의 S3 버킷을 사용하면서 각 루트의 상태 파일과 잠금을 분리했습니다.

| 루트 | S3 저장 경로 | 관리 기준 |
| --- | --- | --- |
| [bootstrap](terraform/bootstrap/backend.tf) | `phase2/bootstrap/terraform.tfstate` | 다른 두 루트가 사용할 저장소와 실행 권한을 먼저 준비합니다. |
| [foundation](terraform/foundation/backend.tf) | `phase2/foundation/terraform.tfstate` | 클러스터를 삭제해도 VPC와 데이터베이스를 유지할 수 있습니다. |
| [rosa](terraform/rosa/backend.tf) | `phase2/rosa/terraform.tfstate` | 시험 일정에 맞춰 클러스터를 생성하고 삭제합니다. |

`rosa` 실행 역할에는 `foundation`의 상태 파일을 읽을 권한을 주지 않는 것이 원칙입니다. `foundation` 담당자가 서브넷 ID, IAM 역할 ARN, 데이터 보안 그룹 ID 등 필요한 출력값만 선별해 Git 외부에서 전달했습니다. `rosa`에서는 계정과 네트워크 정보를 대조하고, 클러스터 생성 후 실제 워커 노드에 연결된 보안 그룹을 확인해 접근 규칙을 추가했습니다.

[입력 항목과 전달 기준](terraform/rosa/INPUT_CONTRACT.md) · [입력 검사 코드](terraform/rosa/inputs.tf) · [클러스터 삭제 순서](terraform/rosa/README.md)

## 핵심 기술과 구현 영역

| 구현 영역 | 확인한 결과 | 코드와 기록 |
| --- | --- | --- |
| ROSA Classic Multi-AZ | 2026년 10월 14일 최초 설치 후 Control Plane, Infra, Compute 각 3대가 모두 Ready 상태였고 Operator 34개가 안정 상태였습니다. | [클러스터](terraform/rosa/cluster.tf) · [OIDC](terraform/rosa/oidc.tf) · [설치 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TJUNG03_COMPLETED_RESULTS_20261016.md) |
| 데이터 연결과 인증 | MariaDB와 Valkey에 TLS 1.3으로 연결하고 Valkey 인증과 PING 응답을 확인했습니다. 별도 임시 Pod에서 잘못된 CA 인증서와 호스트명으로 두 서비스에 각각 연결을 시도하고 Valkey에는 잘못된 인증 정보도 보냈습니다. 5건 모두 연결 또는 인증이 거부됐습니다. | [거부 시험 코드](scripts/rosa-independent-checks.py) · [검사 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TJUNG03_COMPLETED_RESULTS_20261016.md) |
| 하이브리드 네트워크 | 온프레미스 백업 VM에서 WireGuard를 거쳐 RDS에 로그인했습니다. 연결은 TLS로 암호화됐고, RDS에서 확인한 출발지 IP는 백업 VM의 사설 주소와 일치했습니다. | [VPN 서버](terraform/foundation/hybrid_ec2.tf) · [Ansible 설정](ansible/playbooks/vpn_onprem_configure.yml) · [접속 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md) |

### Terraform 실행 오류 후 클러스터를 유지한 과정

새 클러스터의 생성 완료를 기다리는 동안 Red Hat 인증 토큰이 만료돼 `terraform apply`가 오류를 반환했습니다. ROSA에서 확인한 클러스터는 이미 `ready` 상태였습니다. 실제 리소스와 Terraform State를 대조해 상태 기록을 바로잡은 뒤 같은 클러스터에서 배포를 이어갔습니다. 이후 프론트엔드와 백엔드 Pod가 각각 3개씩 실행되고 Argo CD가 `Synced`, `Healthy` 상태인 것을 확인했습니다.

[생성 완료 대기 설정](terraform/rosa/cluster.tf) · [10월 20일 상태 정리와 배포 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md)

### 설정값이 같은데도 RDS 변경이 계획된 원인

암호화 연결을 요구하는 `require_secure_transport` 값은 AWS와 Terraform 모두 `1`이었습니다. 차이는 적용 시점이었습니다. Terraform의 `apply_method`를 AWS에 기록된 `pending-reboot`에 맞춘 뒤, DB 재시작이나 추가 적용 없이 `foundation` 전체를 다시 점검했습니다. `terraform plan`에 남아 있던 변경 사항 1건이 사라졌습니다.

[RDS 설정](terraform/foundation/data_rds.tf) · [수정 PR](https://github.com/seokpan/seokpan-hybrid-infra/pull/63) · [재검사 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md)

### 부하 시험을 재개하기 전 오래된 관측값을 걸러낸 방법

지표 수집이 멈춰도 마지막 측정값은 파일에 남습니다. 이전 시험의 값으로 부하 시험을 재개하지 않도록 Python 스크립트로 시험 대상과 설정 해시를 대조했습니다. 두 값이 현재 시험과 일치하고 수집한 지 45초 이내인 표본만 사용했습니다. 40초 안에 유효한 표본을 확보하지 못하면 재개 절차를 중단하도록 했습니다.

[표본 검사 코드](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/tools/cloud-prestart/repair_stale_hpa_readers.py#L270-L285) · [관측 복구 PR](https://github.com/seokpan/seokpan-hybrid-infra/pull/109) · [부하 시험 결과와 한계](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/HPA_ATTEMPT04_VERIFIED_RESULTS_20261021.md)

## 실행 방법

### 버전 기준

[ROSA 버전 설정](terraform/rosa/versions.tf)에 Terraform `1.16.4`, AWS Provider `6.67.0`, RHCS Provider `1.7.7`을 고정했습니다. 각 루트의 `.terraform.lock.hcl`을 Git에서 관리하고 버전 변경은 PR로 검토합니다.

### AWS에 접속하지 않고 ROSA 코드 검사하기

새로 복제한 저장소의 최상위 디렉터리에서 아래 명령으로 서식과 Terraform 구성의 유효성을 확인할 수 있습니다. 초기화할 때 고정된 버전의 Provider를 내려받습니다. 원격 State에 연결하거나 AWS 리소스를 생성하지 않습니다.

```bash
terraform -chdir=terraform/rosa fmt -check -recursive
terraform -chdir=terraform/rosa init -backend=false -input=false -lockfile=readonly -no-color
terraform -chdir=terraform/rosa validate -json
```

[GitHub Actions](.github/workflows/rosa-static-validation.yml)에서는 Provider 스키마와 두 가지 OIDC 발급자 주소 형식도 검사합니다.

<details>
<summary>프로젝트 당시의 AWS 실행 순서와 권한 관리</summary>

아래는 프로젝트 당시의 실행 순서입니다. 시험 종료 후 원격 상태 파일을 보관하던 S3 버킷을 삭제해 당시 설정을 그대로 재실행할 수 없습니다.

1. 개인 계정에서 [MFA 세션 스크립트](scripts/tf-session.sh)를 `source`로 불러와 해당 루트의 임시 자격 증명을 발급합니다. 최초 실행 역할을 준비하거나 복구할 때는 `personal` 세션을 사용합니다. State 저장소와 Provider에 같은 세션을 사용하므로 실행 주체와 만료 시각을 먼저 확인합니다. [실행 역할](terraform/bootstrap/iam.tf)의 최대 세션 시간은 `bootstrap` 1시간, `foundation` 2시간, `rosa` 4시간입니다.
2. `bootstrap`에서 [S3 저장소](terraform/bootstrap/main.tf)와 실행 권한을 준비합니다. State 버킷에는 버전 관리, 암호화, 퍼블릭 접근 차단, HTTPS 강제와 `prevent_destroy`를 설정했습니다. `foundation`에서 [네트워크](terraform/foundation/network.tf), [MariaDB](terraform/foundation/data_rds.tf), [Valkey](terraform/foundation/data_redis.tf), [ECR](terraform/foundation/registry.tf)과 [공통 역할](terraform/foundation/rosa_iam_roles.tf)을 구성합니다.
3. [ROSA 실행 전 점검](terraform/rosa/REVIEW_AND_EXECUTION_GATES.md)을 거쳐 클러스터를 생성한 뒤 워커 노드의 접근 규칙을 적용합니다. 데이터 연결과 인증을 확인하고 [GitOps Operator 설치](ansible/CLOUD_GITOPS_BOOTSTRAP.md)와 [앱 기동](docs/FRESH_TEST_CLOUD_RUN.md)을 진행합니다.
4. 클러스터를 삭제하기 전 보존할 자료와 접근 규칙을 점검합니다. 삭제 후에는 Terraform 상태와 함께 실제 클러스터와 AWS 자원의 잔존 여부를 확인합니다. [보존과 삭제 절차](docs/ROSA_CHECKPOINT_LIFECYCLE.md) · [종료 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)

**삭제 순서** — 시험 사이에 비용을 줄이기 위한 삭제 대상은 `rosa`입니다. 공통 인프라까지 종료할 때는 팀의 명시적 승인을 받아 `rosa` → `foundation` → `bootstrap` 순으로 정리합니다. RDS 중지와 NAT 재생성 등은 Terraform 설정으로 관리하는 것이 원칙입니다.

[ROSA 공통 IAM 준비](terraform/foundation/ROSA_IAM_PREPARATION.md) · [첫 변경 계획에 필요한 조회 권한](terraform/bootstrap/ROSA_PLAN_READ_PERMISSIONS.md)

</details>

<details>
<summary>변경 승인, 비밀값과 비용 관리, 기존 운영 절차 원문</summary>

- **변경 승인** — 인프라 변경은 Issue에 등록합니다. `fmt`, `validate`, `plan`을 거쳐 삭제와 교체 대상을 확인하고 PR에 민감한 값을 제외한 계획 요약을 첨부합니다. 팀원 1명의 승인 후 병합하는 것이 원칙입니다.
- **실행 담당** — `bootstrap`과 `foundation`은 이유빈, `rosa`는 정태훈이 `apply`와 `destroy`를 담당했습니다. 최초 `bootstrap` 구성을 제외하고 `main`에서 계획을 다시 확인한 후 적용합니다. 동시 적용은 금지하며 인계 시 배정자와 실제 실행자를 기록합니다.
- **비밀값 관리** — SOPS와 age로 암호화한 비밀값은 Git 외부에 보관하고 Red Hat 토큰은 `RHCS_TOKEN` 환경변수로 주입합니다. `sensitive`로 표시한 값도 State에 남을 수 있습니다. State, 실제 입력 파일과 실행 계획은 커밋하지 않습니다. 저장한 계획은 적용 직후 삭제합니다. RDS 마스터 비밀번호는 [RDS 관리 기능](terraform/foundation/data_rds.tf)을 사용했습니다.
- **비용 관리** — AWS 지원 한도 500달러 중 450달러를 계획 기준으로 잡고 50달러를 예비비로 뒀습니다. 첫 전체 적용 전에 시간당 비용과 최대 가동 시간을 검토하도록 정했습니다. 최종 청구액은 확인하지 못했습니다.
- **백업과 복구** — [백업 타이머](ansible/data/backup-vm/seokpan-hybrid-backup.timer)를 15분 주기로 설정하고 [온프레미스 예행](ansible/data/README.md)에서 S3를 제외한 백업과 복원을 시험했습니다. 운영 환경에서의 지속적인 백업이나 전체 서비스 복구 목표 달성 여부는 검증하지 못했습니다.

[기존 README 전문](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md)에 당시의 권한표와 복구 절차를 보존했습니다. 과거 문서의 대기 항목과 명령은 작성 시점의 기록입니다. 최종 수행 범위는 [종료 기록](https://github.com/seokpan/seokpan-hybrid-docs/pull/140)과 [공통 인프라 검증 결과](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md)를 참고하세요.

[인증과 권한 복구](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L68-L231) · [버전과 Backend 설정](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L232-L262) · [기존 작업 환경 이전](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L263-L272) · [작업 및 비밀값 관리](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L273-L308) · [비용과 수동 시험](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L309-L322) · [State 버킷과 서비스 연결 역할 복구](https://github.com/seokpan/seokpan-hybrid-infra/blob/1d4d5f68a979f5ac5ba7b361626a69b30c7595bb/README.md?plain=1#L323-L353)

</details>

## 저장소 간 관계

Terraform은 AWS 자원과 ROSA 클러스터를 관리합니다. 이 저장소에서 OpenShift GitOps를 처음 설치한 후에는 GitOps가 클러스터 내부의 배포 설정을 관리합니다. 같은 리소스를 두 도구에서 중복 관리하지 않습니다.

| 저장소 | 관리 범위 |
| --- | --- |
| [seokpan-hybrid-app](https://github.com/seokpan/seokpan-hybrid-app) | 오목 서비스의 프론트엔드와 백엔드, 이미지 빌드에 필요한 소스 |
| [seokpan-hybrid-gitops](https://github.com/seokpan/seokpan-hybrid-gitops) | OpenShift GitOps가 동기화할 Deployment, Service, Route, 모니터링 설정 |
| [seokpan-hybrid-docs](https://github.com/seokpan/seokpan-hybrid-docs) | 전체 아키텍처, 설계 결정, 구현 결과와 시험 기록 |

[목표 아키텍처](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/design/02_TARGET_ARCHITECTURE.md) · [상세 설계](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/design/03_DETAILED_DESIGN.md) · [1차 온프레미스 인프라](https://github.com/seokpan/seokpan-infra) · [2차 전체 구성도](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/architecture/seokpan-hybrid-overview.svg) · [최종 시험 범위](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)
