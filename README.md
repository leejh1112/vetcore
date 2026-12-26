# VetCore: 예약 오픈 트래픽과 리전 장애에 대비한 진료 예약 서비스

> EKS에서 목표 1,200 RPS 부하를 실패 없이 처리하고, 서울 리전 장애 때 GCP로 전환하는 멀티클라우드 서비스

5명이 만든 팀 프로젝트에서 **제가 맡은 일을 정리한 저장소**입니다. 전체 코드는 팀 저장소에 있습니다: [app](https://github.com/bespin-CORE/app) · [gitops](https://github.com/bespin-CORE/gitops) · [infra](https://github.com/bespin-CORE/infra)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.11.20 ~ 12.21 |
| 인원 · 역할 | 5명 · 컨테이너·배포 구성·GKE 주담당, EKS·확장 부담당 |
| 기술 | EKS, Karpenter, KEDA, Argo CD, Argo Rollouts, Kustomize, Terraform, RDS MySQL, ElastiCache(Valkey), GKE, Cloud SQL, k6, Spring Boot, Nginx |

## 결과

| 항목 | 결과 |
|---|---|
| 설계 부하 시험 (목표 1,200 RPS) | 87분 동안 약 352만 건, **실패 0건**, p95 38ms |
| 한계 시험 (2,000 RPS까지 점진 증가) | 실패율 **2.44% → 0%**, p95 **7.45초 → 0.07초** |
| 동시 예약 (정원 20석에 100명) | 3회 모두 정확히 20건, 초과·중복 예약 0건. 대기 줄을 둔 뒤 "다시 시도" 안내를 받는 사람 **74~76명 → 0명** |
| GKE 조회 시험 (500 RPS까지 점진 증가) | 서버 오류(5xx) **0건**, p95 19ms. 요청의 0.23%는 접속 제한에 걸려 429로 거절됨 |
| DR 리허설 (팀 성과) | 장애부터 예약 재개까지 33분 20초 (전환 여부를 판단하는 대기 20분 포함) |
| 피크 때 앱 노드 비용 | 시간당 **$1.18 → $0.77** (노드 10대 → 8대). 노드 사양을 조정하고 설계 기준을 1,200 RPS로 정한 결과 |

![87분 최종 시험의 요청 수, WAS 응답 시간, 파드 수 그래프](images/load-test.png)

요청이 몰린 초반에는 응답 시간이 잠시 올랐지만, WAS가 13개까지 늘어난 뒤 안정됐습니다. 이후 파드가 줄어도 응답 시간은 30ms 안팎을 유지했습니다.

원자료: [시간별 기록](load-test/metrics.csv) · [k6 결과 요약](load-test/k6-summary.txt)

## 구성

희귀질환 반려동물 진료를 예약하는 서비스입니다. 월 1회 예약이 열리면 요청이 한꺼번에 몰리고, 서울 리전이 멈춰도 예약을 이어가야 합니다. 평소 GCP에는 데이터만 복제하고, 장애 때 앱을 켭니다(Pilot Light).

![VetCore 아키텍처: 평소에는 AWS에서 서비스하고 GCP에는 데이터만 복제](images/architecture.png)

## 제가 한 일

| 영역 | 한 일 |
|---|---|
| **컨테이너** | WEB(Nginx)과 WAS(Spring Boot) 이미지를 만들고, WAS 이미지의 용량과 배포할 때 내려받는 양을 줄였습니다. |
| **배포 구성** | Kustomize로 공통 설정과 AWS·GCP의 차이를 나눠 한 벌로 관리했습니다. EKS 초기 설치 스크립트와, PR마다 설정 파일을 검사하는 워크플로도 만들었습니다. |
| **카나리 배포** | WAS 새 버전을 25% → 50% → 전체 순서로 늘리고, 단계마다 5xx 비율을 확인하도록 구성했습니다. |
| **헬스체크** | 파드가 살아 있는지와 요청을 받을 준비가 됐는지를 나눠 확인하게 했습니다. DR 전환을 판단하는 주소(`/dr-health`)는 따로 두어 DB에 쓸 수 있는지까지 확인합니다. |
| **예약 처리** | 정원 초과를 막는 `UPDATE`는 팀원이 만들었고, 저는 100명 동시 예약 시험으로 검증했습니다. 예약이 몰려 조회까지 느려지지 않도록 WAS마다 동시에 12건까지만 처리하고, 넘친 요청은 최대 3초 동안 도착 순서대로 기다리게 했습니다. |
| **세션과 시작 속도** | 세션을 Valkey로 옮겨 파드가 바뀌어도 로그인이 유지되게 했습니다. 새 WAS는 요청을 받기 전에 주요 화면과 로그인을 미리 실행해 둡니다. |
| **자동 확장** | KEDA의 확장 기준과 속도, Karpenter 노드 종류를 부하 시험 결과에 맞춰 조정했습니다. DB에서 예약 오픈 시각을 읽어 15분 전에 파드를 미리 늘리는 작업도 만들었습니다. |
| **파드 배치와 종료** | Argo CD 같은 관리용 파드는 시스템 노드에, 앱 파드는 Karpenter가 띄우는 노드에 나눠 배치하고, 앱 파드는 여러 가용 영역에 분산했습니다. 배포 중 요청이 끊기지 않도록 파드의 종료 대기 시간과 로드밸런서의 연결 정리 시간을 맞췄습니다. |
| **GCP** | 평소에는 앱 파드를 0개로 두는 GKE 배포 구성을 만들었습니다. DR 때 늘린 파드를 Argo CD가 다시 0개로 되돌리지 않도록 예외를 두었습니다. 외부 HTTPS 로드밸런서와 공지 버킷 Terraform 모듈은 팀원과 함께 만들었습니다. |
| **AWS** | S3 버킷 3개와 수명 주기를 Terraform으로 만들고, CoreDNS 같은 시스템 파드가 노드 한 대에 몰리지 않게 나눴습니다. |
| **모니터링** | Grafana 대시보드 3개를 코드로 관리하게 하고, 로그 수집기(Fluent Bit)가 계속 재시작되던 설정 오류를 고쳤습니다. |
| **부하 시험** | k6 시험을 22차까지 반복하며 병목을 찾아 고쳤습니다. 이 결과로 설계 부하를 1,200 RPS로 정했습니다. |

> **함께 한 부분:** GKE와 IAM Terraform 모듈. 팀원이 만든 모듈에 앱 노드 격리 설정을 더하고 운영 환경에 연결했습니다.<br>
> **팀원이 맡은 부분:** 네트워크와 VPN, RDS와 복제(DMS), CI/CD, 전체 모니터링과 알람, DR 전환 절차

이 중 측정으로 원인을 찾아 고친 네 가지를 아래에 자세히 적었습니다.

### 코드 위치

코드는 팀 저장소에 있습니다. 팀원과 함께 고친 파일도 있습니다.

| 내용 | 위치 |
|---|---|
| WAS·WEB 이미지 | app [`docker/was`](https://github.com/bespin-CORE/app/tree/main/docker/was) · [`docker/web`](https://github.com/bespin-CORE/app/tree/main/docker/web) |
| 예약 동시 처리 제한, 시작 전 미리 실행 | app [`ReservationBulkhead.java`](https://github.com/bespin-CORE/app/blob/main/src/main/java/org/springframework/samples/petclinic/reservation/ReservationBulkhead.java) · [`StartupWarmup.java`](https://github.com/bespin-CORE/app/blob/main/src/main/java/org/springframework/samples/petclinic/system/StartupWarmup.java) |
| 공통 설정과 AWS·GCP별 설정 | gitops [`base`](https://github.com/bespin-CORE/gitops/tree/main/base) · [`overlays`](https://github.com/bespin-CORE/gitops/tree/main/overlays) |
| 카나리 배포 | gitops [`rollout-was.yaml`](https://github.com/bespin-CORE/gitops/blob/main/overlays/aws-prod/rollout-was.yaml) · [`analysistemplate-was.yaml`](https://github.com/bespin-CORE/gitops/blob/main/overlays/aws-prod/analysistemplate-was.yaml) |
| 파드와 노드 확장 | gitops [`scaledobject-was.yaml`](https://github.com/bespin-CORE/gitops/blob/main/overlays/aws-prod/scaledobject-was.yaml) · [`cronjob-prewarm.yaml`](https://github.com/bespin-CORE/gitops/blob/main/overlays/aws-prod/cronjob-prewarm.yaml) · [`nodepool.yaml`](https://github.com/bespin-CORE/gitops/blob/main/platform/aws/karpenter/nodepool.yaml) |
| PR 설정 검사 | gitops [`validate.yml`](https://github.com/bespin-CORE/gitops/blob/main/.github/workflows/validate.yml) |
| S3 버킷과 수명 주기 | infra [`modules/aws/traffic`](https://github.com/bespin-CORE/infra/tree/main/modules/aws/traffic) |

## 트러블슈팅

### 1. 헬스체크가 느려진 WEB을 계속 재시작해 장애를 키웠습니다

| | |
|---|---|
| **문제** | 부하를 2,000 RPS까지 올리자 WEB 파드가 14번 재시작됐고, 로드밸런서에서 5xx가 32,621건 나왔습니다. WAS가 낸 5xx는 22건뿐이었습니다. |
| **원인** | WEB의 평균 CPU는 한도(0.25코어)보다 낮았지만, 요청이 몰리는 짧은 순간마다 한도에 걸려 멈췄습니다(스로틀링 최대 76%). 그동안 Liveness 프로브에 1초 안에 답하지 못하자 쿠버네티스가 파드를 재시작했고, 남은 파드에 요청이 더 몰렸습니다. |
| **해결** | CPU 한도를 1코어로 올렸습니다. Liveness는 약 1분 동안 답이 없을 때만 재시작하게 하고(제한 시간 1초 → 5초, 실패 3회 → 6회), Readiness 제한 시간은 3초로 늘렸습니다. |
| **결과** | 재시작 **14회 → 0회**, 5xx **32,621건 → 0건** |

**배운 점:** 느린 파드와 죽은 파드는 다르게 다뤄야 합니다. 느릴 때는 Readiness로 잠시 빼고, 재시작은 정말 멈췄을 때만 해야 합니다.

### 2. GKE에서 WAS를 18개로 늘렸는데 2개만 일했습니다

| | |
|---|---|
| **문제** | WEB 12개, WAS 18개로 늘렸는데 약 600 RPS에서 더 처리하지 못했습니다. p95는 10.35초, 예약 성공률은 83.47%였습니다. |
| **원인** | GCP에서는 캐시 서버 비용을 줄이려고 세션을 WAS 메모리에 두고, 같은 WAS로 요청을 보내려고 Service에 `ClientIP` 고정을 걸었습니다. 그런데 WAS에 보이는 IP는 사용자가 아니라 WEB 파드의 IP였습니다. WEB들이 먼저 떠 있던 WAS 2개에 30분 동안 묶여 새 WAS로 나뉘지 않았습니다. |
| **해결** | 세션을 Cloud SQL에 저장해 모든 WAS가 함께 쓰게 하고 `ClientIP` 고정을 없앴습니다. 요청마다 DB 연결을 더 쓰므로 WAS당 연결 수를 10개에서 20개로 늘렸습니다. |
| **결과** | 어느 WAS가 요청을 받아도 로그인이 유지되는 구조로 바꿔, 요청이 일부 WAS에 묶이는 원인을 없앴습니다. |

**배운 점:** 파드를 늘린 뒤에는 개수만 보지 말고 파드마다 요청을 받는지 확인해야 합니다.

### 3. 바쁠 뿐인 정상 WAS가 서비스에서 연달아 빠졌습니다

| | |
|---|---|
| **문제** | 2,000 RPS까지 올리며 한계를 시험하던 중, 약 1,200 RPS를 넘자 WAS 파드가 서비스에서 빠지며 503이 급증했습니다. |
| **원인** | Readiness 프로브에 DB 연결 확인이 들어 있었습니다. 파드당 10개인 커넥션 풀이 바닥나면 검사도 커넥션을 기다리다 제한 시간 1초를 넘겼습니다. 정상 파드가 빠지면 남은 파드에 요청이 몰려 연달아 빠졌습니다.<br><br>풀을 20개로 늘려도 503은 남았습니다. RDS CPU는 48%로 여유가 있었지만, 쿼리 약 190개가 같은 일정 행의 `UPDATE`를 기다리고 있었습니다. 행 잠금은 커밋까지 유지되므로, 예약 요청들이 커넥션을 쥔 채 줄을 서서 조회까지 막았습니다. |
| **해결** | 부하 중 검사 응답이 1.8초까지 걸려 프로브 제한 시간을 1초에서 3초로 늘렸습니다. 이어서 WAS마다 동시에 처리하는 예약을 12건으로 제한하는 벌크헤드를 만들어, 예약이 커넥션을 모두 차지하지 못하게 했습니다. Readiness에서는 커넥션을 빌려 확인하는 DB 검사를 빼고, DB 연결이 30초 넘게 하나도 없을 때만 DB 문제로 보게 했습니다. |
| **결과** | 프로브 제한 시간 조정으로 5xx 비율 **1.74% → 0.83%**. 이후 최종 시험에서 87분 동안 약 352만 건, **실패 0건**<br>(최종 시험 조건: 최대 1,200 RPS, 예약 일정 3개로 분산, WAS 8개·WEB 4개로 미리 증설, RDS `db.m6i.large`) |

**배운 점:** 오류가 나타난 곳과 원인이 있는 곳은 다를 수 있습니다. 자원을 늘리기 전에 어디에서 막히는지부터 찾아야 합니다.

### 4. 노드 한 대에 WAS 4개가 몰려 그 노드만 느려졌습니다

| | |
|---|---|
| **문제** | 2,000 RPS로 급증시킨 시험에서 WAS 4개가 몰린 노드 한 대만 CPU가 100%에 닿았습니다. 이 노드에 있는 파드의 p95는 2.8초로, 다른 노드의 파드(0.06~0.07초)보다 크게 느렸습니다. |
| **원인** | WAS의 CPU 요청량을 0.75코어로 낮추자 4코어 노드(`c6i.xlarge`)에 WAS가 4개까지 들어갔습니다. 쿠버네티스는 실제 사용량이 아니라 요청량을 보고 파드를 배치하는데, 피크 때는 파드 하나가 0.9~1코어를 썼습니다. |
| **해결** | 2코어 노드(`c6i.large`)만 쓰게 해 노드 한 대에 WAS가 최대 2개만 들어가게 했습니다. 메모리 사용량이 최대 848MiB였던 기록을 근거로 WAS 메모리를 1,536MiB에서 1,280MiB로 줄여 2개가 들어갈 자리를 맞췄습니다. |
| **결과** | 한 노드에 문제가 생겨도 영향받는 WAS가 **4개 → 2개**로 줄었습니다. 1,200 RPS 급증 시험에서 노드 CPU는 72~86%, p95는 0.047초였습니다. 2,000 RPS에서는 같은 구성도 일부 노드의 CPU가 다시 한계에 닿았고, 서버 오류는 없었습니다. |

**배운 점:** 설정값 하나가 배치, 비용, 성능을 함께 바꿉니다. 숫자를 정할 때는 실측으로 근거를 확인해야 합니다.

## 기술 선택 이유

| 선택 | 이유 | 감수한 점 |
|---|---|---|
| Helm 대신 **Kustomize** (앱 배포) | 배포할 곳이 AWS와 GCP 두 곳뿐이라, 같은 YAML에 다른 값만 덧씌우는 쪽이 단순함 | 환경이 늘면 overlay도 그만큼 늘어남 |
| CPU 기준 HPA 대신 **KEDA** (WEB 확장) | WEB은 CPU가 남아도 연결 수가 먼저 한계에 닿아, 요청 수를 기준으로 늘려야 했음 | 지표 저장소가 멈추면 확장도 멈춤 |
| 분산 락 대신 **DB 조건부 UPDATE** | 관리할 구성 요소를 늘리지 않고 DB 한 문장으로 정원을 지킬 수 있음 | 인기 일정은 한 행에 줄을 서고, 누른 순서대로 예약되지는 않음 |

## 다시 한다면

- **프론트엔드와 백엔드를 먼저 나누겠습니다.** 지금은 WAS가 화면을 만드는 일부터 로그인, 예약까지 거의 모든 일을 맡아 CPU를 많이 씁니다. 화면을 따로 떼어 내면 WAS는 로그인과 예약에 집중하고, 양쪽을 필요한 만큼 따로 늘릴 수 있습니다.
- **쌓인 로그를 대시보드로 만들겠습니다.** S3에 모은 로그는 팀이 Athena로 조회할 수 있게 했지만, 볼 때마다 쿼리를 실행해야 합니다. 오류가 몰린 시간과 느린 주소를 한 화면에서 바로 볼 수 있게 하고 싶습니다.

<details>
<summary>부하 시험 조건</summary>

- 설계 부하 시험(3번 사례의 최종 시험)은 1,200 RPS로 15분, 800 RPS로 30분 유지한 뒤 단계적으로 낮췄습니다. 로그인 세션을 재사용해, 1,200 RPS 목표 구간에서 실제로는 약 1,148 RPS가 들어왔습니다. 예약은 일정 3개로 나눴고, WAS 8개와 WEB 4개를 미리 띄웠습니다. RDS는 `db.m6i.large`(Multi-AZ)였습니다.
- 한계 시험의 개선은 여러 조치를 차례로 적용한 결과입니다. 이후 비용을 줄인 구성으로 바꾸면서 설계 기준을 1,200 RPS로 정했습니다.
- 3번 사례의 5xx 비율은 2,000 RPS까지 올리는 같은 시험에서 프로브 제한 시간만 바꿔 비교했습니다. 다만 두 번째 시험은 JVM이 이미 데워진 상태로 시작했습니다.
- 최종 시험의 실패 0건은 3번 조치만이 아니라 1번 조치와 파드 사전 증설 등을 모두 적용한 결과입니다.
- GKE 조회 시험은 WEB 2개와 WAS 2개로 했습니다. 세션을 Cloud SQL로 옮기기 전이었고, DB가 읽기 전용이라 로그인과 예약은 넣지 않았습니다.
- 시간별 기록(`metrics.csv`)의 시각은 UTC입니다.

</details>
