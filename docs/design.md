# 쇼핑몰 주문 웹 서비스 아키텍처 설계 초안

- **리전:** AWS 서울 리전 `ap-northeast-2`
- **단계:** 사용자 1명(최소 구성) → 사용자 1,000명(고가용성 확장 구성)
- **목표:** 초기 비용과 운영 복잡도를 낮게 시작하고, 사용량과 가용성 요구가 커지면 애플리케이션 계층과 데이터베이스 계층의 단일 장애점을 줄인다.
- **전제:** 사용자 수는 설계 단계의 규모 구분이다. 동시 접속자 수, 초당 요청 수(RPS), 주문 피크, 데이터 크기 및 응답시간 목표가 주어지지 않았으므로 EC2 사양이나 1,000명 수용 가능 여부를 보장하지 않는다. 실제 용량은 부하 테스트와 모니터링 결과로 결정한다.

## 1. 사용자 1명 단계 — 최소 구성

### 1) 병목과 장애 범위(단일 장애점)

- 웹 애플리케이션을 EC2 인스턴스 1대에서 실행한다. 모든 동적 요청이 한 인스턴스로 집중되므로 CPU·메모리·네트워크·애플리케이션 스레드가 병목이 될 수 있다.
- EC2 또는 해당 인스턴스가 위치한 가용 영역(AZ)에 장애가 발생하면 웹 서비스 전체가 중단된다. 인스턴스 교체나 복구 전까지 대체 웹 서버가 없다.
- RDS 단일 AZ 구성에서는 DB 인스턴스 또는 AZ 장애가 발생하면 주문·결제 데이터 조회와 저장이 중단된다.
- 웹 서버와 DB가 각각 한 개이므로 웹 계층과 DB 계층 모두 단일 장애점(SPOF)이다. DB가 정상이어도 웹 서버 장애 시 서비스가 중단되고, 웹 서버가 정상이어도 DB 장애 시 주문 처리가 불가능하다.
- 단일 웹 서버의 수직 확장(인스턴스 유형 변경)은 일시적인 성능 개선책이지만, 인스턴스 자체의 장애 범위는 제거하지 못한다.

### 2) 바꿀 AWS 구성

- Route 53을 통해 서비스 도메인을 단일 EC2 웹 서버로 연결한다.
- VPC 내 가용 영역 A 하나를 사용한다.
- 퍼블릭 서브넷 A에 EC2 웹 서버 1대를 배치하고, 보안 그룹은 서비스에 필요한 HTTP/HTTPS 인바운드만 허용한다. SSH를 인터넷 전체에 개방하지 않는다.
- 프라이빗 서브넷 A에 Amazon RDS 단일 AZ 주 DB를 배치한다. DB 보안 그룹은 웹 서버 보안 그룹에서 오는 DB 포트만 허용한다.
- 정적 파일이나 상품 이미지 저장이 필요하면 S3를 별도 사용한다. 이 초안의 최소 구성 도식에서는 핵심 주문 처리 경로에 집중하기 위해 생략한다.
- 정기 백업과 CloudWatch 기본 모니터링을 설정한다.

### 3) 좋아지는 기둥과 늘어나는 비용·운영 부담

- **비용 최적화(Cost Optimization):** EC2와 RDS를 각각 한 개만 운영하므로 초기 컴퓨팅·DB 비용이 낮다.
- **운영 우수성(Operational Excellence):** 구성 요소가 적어 배포, 장애 원인 파악, 백업 확인이 비교적 단순하다.
- **성능 효율성(Performance Efficiency):** 단일 인스턴스 사양 안에서만 처리하므로 부하가 증가하면 CPU·메모리·DB 연결 수가 병목이 된다.
- **안정성(Reliability):** 웹 서버와 DB가 각각 단일 장애점이므로 가용성이 낮다. 장애 복구는 백업 복원이나 인스턴스 재생성 등 수동 대응에 의존할 수 있다.
- **보안(Security):** DB를 프라이빗 서브넷에 두고 웹 서버에서만 접근하도록 제한한다. 다만 웹 서버는 퍼블릭 서브넷에 있으므로 인바운드 규칙과 OS 패치 관리가 중요하다.
- **비용·운영 부담:** 비용은 낮지만 EC2와 DB 장애 시 서비스 중단 위험이 크다. 운영자는 OS 패치, 애플리케이션 배포, 백업·복구 점검, 모니터링을 직접 수행한다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U[사용자] -->|DNS 조회| R53[Amazon Route 53]

    subgraph REGION["AWS 서울 리전 · ap-northeast-2"]
      subgraph VPC["VPC · 1개 가용 영역 구성"]
        subgraph AZA["가용 영역 A"]
          subgraph PUB_A["퍼블릭 서브넷 A"]
            WEB[EC2 웹 서버 1대]
          end
          subgraph PRIV_A["프라이빗 서브넷 A"]
            DB[(Amazon RDS 주 DB · 단일 AZ)]
          end
        end
      end
    end

    R53 -->|웹 요청 전달| WEB
    WEB -->|주문 조회·저장 SQL| DB
```

### 5) draw.io AWS 아이콘 도식으로 고도화할 때의 경계·구성 요소

서울 리전 경계 안에 VPC를 그리고, VPC 안에 가용 영역 A와 퍼블릭 서브넷 A·프라이빗 서브넷 A를 구분한 뒤 Route 53, EC2 웹 서버 1대, RDS 단일 AZ 주 DB와 요청·DB 연결 흐름을 배치한다.

---

## 2. 사용자 1,000명 단계 — 다중 AZ 고가용성 확장 구성

### 1) 병목과 장애 범위(단일 장애점)

- 웹 서버 1대에 모든 요청이 집중되는 구조를 제거하고, ALB가 여러 웹 서버로 요청을 분산하도록 한다.
- EC2 웹 서버를 가용 영역 A와 B에 각각 1대 배치한다. 한 서버 또는 한 AZ에 장애가 발생해도 다른 AZ의 정상 서버가 요청을 처리할 수 있다. 다만 남은 한 대가 전체 부하를 감당할 수 있는지는 부하 테스트로 검증해야 한다.
- RDS Multi-AZ DB 인스턴스 배포를 사용해 주 DB와 다른 AZ의 대기 DB를 둔다. 주 DB의 변경 사항은 대기 DB로 동기 복제되고, 장애 시 RDS가 대기 인스턴스로 자동 장애 조치를 수행한다.
- **중요:** 일반적인 RDS Multi-AZ DB 인스턴스 배포의 대기 DB는 읽기 확장용이 아니다. 애플리케이션의 읽기·쓰기 요청은 주 DB 엔드포인트로 보내며, 대기 DB에는 애플리케이션 읽기 요청을 보내지 않는다.
- ALB는 애플리케이션 계층의 단일 진입점을 제공하지만, ALB 자체의 인프라는 여러 AZ에 걸쳐 관리된다. 대상 상태 확인(health check)을 설정해 비정상 웹 서버로의 전달을 중지한다.
- 이 설계에도 리전 전체 장애, 공통 애플리케이션 버그, 잘못된 배포, DB 자체의 용량 한계 등은 남는다. Multi-AZ는 리전 간 재해 복구 구성이 아니다.

### 2) 바꿀 AWS 구성

- Route 53의 서비스 도메인을 ALB로 연결한다.
- VPC를 가용 영역 A와 B에 걸쳐 구성하고, 각 AZ에 퍼블릭 서브넷과 프라이빗 서브넷을 각각 만든다.
- 퍼블릭 서브넷 A·B에 걸친 Application Load Balancer(ALB)를 배치한다. ALB 리스너는 HTTPS를 사용하고, 대상 그룹의 상태 확인을 활성화한다.
- 프라이빗 서브넷 A에 EC2 웹 서버 A 1대, 프라이빗 서브넷 B에 EC2 웹 서버 B 1대를 배치한다. 웹 서버 보안 그룹은 ALB 보안 그룹에서 오는 애플리케이션 포트만 허용한다.
- RDS DB 서브넷 그룹을 서로 다른 AZ의 프라이빗 서브넷으로 구성하고, RDS Multi-AZ를 활성화한다. 주 DB는 AZ A, 동기 복제용 대기 DB는 AZ B에 둔다.
- RDS 보안 그룹은 웹 서버 보안 그룹에서 오는 DB 포트만 허용한다. DB 대기 인스턴스에 대한 별도 애플리케이션 읽기 경로는 만들지 않는다.
- 프라이빗 서브넷의 인스턴스가 패치·관리 작업을 수행할 수 있도록 Systems Manager 접근 경로(필요한 VPC 엔드포인트 또는 NAT 경로)를 설계한다. NAT Gateway를 사용하면 AZ별 배치 및 데이터 처리 비용을 고려한다.
- CloudWatch에서 ALB 요청 수·대상 응답시간·HTTP 오류, EC2 CPU·메모리(에이전트 필요), RDS CPU·연결 수·스토리지 및 장애 조치 이벤트를 관찰한다.
- 2대 고정 구성은 기본 확장 설계다. 실제 피크 수요에 따라 EC2 Auto Scaling을 추가하고 최소·최대 용량과 확장 정책을 부하 테스트로 조정하는 것을 후속 과제로 둔다.

### 3) 좋아지는 기둥과 늘어나는 비용·운영 부담

- **안정성(Reliability):** 웹 서버를 두 AZ에 분산하고 RDS Multi-AZ 자동 장애 조치를 사용해 단일 서버·AZ 장애의 영향을 줄인다. 단, 리전 장애까지 보호하지는 않는다.
- **성능 효율성(Performance Efficiency):** ALB가 요청을 두 웹 서버에 분산해 단일 서버 집중을 완화한다. 실제 처리량은 EC2 사양, 애플리케이션 구조, DB 쿼리와 연결 풀에 좌우된다.
- **보안(Security):** 웹 서버를 프라이빗 서브넷에 두고 ALB에서만 접근하도록 제한한다. DB도 웹 서버 보안 그룹에서만 접근 가능하게 해 계층 간 네트워크 경계를 강화한다.
- **운영 우수성(Operational Excellence):** ALB 상태 확인, CloudWatch 경보, 자동 장애 조치로 탐지·복구를 개선할 수 있다. 대신 두 AZ의 배포·패치·로그·용량을 일관되게 관리해야 한다.
- **비용 최적화(Cost Optimization):** 장애 대비 여유 용량으로 가용성을 얻지만, EC2 1대 추가, ALB 시간·용량 요금, RDS 대기 인스턴스 및 추가 네트워크 비용이 발생한다. 사용량이 낮은 시간에도 상시 리소스 비용이 든다.
- **지속 가능성(Sustainability):** 중복 자원은 에너지·자원 사용을 늘릴 수 있으므로 수요에 맞게 인스턴스 크기를 조정하고, 이후 Auto Scaling으로 유휴 용량을 줄이는 방안을 검토한다.
- **운영 부담:** ALB 리스너·대상 그룹·상태 확인, 다중 AZ 네트워크와 보안 그룹, RDS 장애 조치 테스트, 배포 동기화, 경보 임계값 및 비용 모니터링을 추가로 관리해야 한다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U[사용자] -->|DNS 조회| R53[Amazon Route 53]
    R53 -->|ALB 별칭 레코드| ALB

    subgraph REGION["AWS 서울 리전 · ap-northeast-2"]
      subgraph VPC["VPC · 2개 가용 영역"]
        subgraph AZA["가용 영역 A"]
          subgraph PUB_A["퍼블릭 서브넷 A"]
            ALB[Application Load Balancer]
          end
          subgraph PRIV_A["프라이빗 서브넷 A"]
            WEB_A[EC2 웹 서버 A]
            DB_P[(RDS 주 DB)]
          end
        end

        subgraph AZB["가용 영역 B"]
          subgraph PUB_B["퍼블릭 서브넷 B"]
            ALB_B[ALB 노드 · 다중 AZ]
          end
          subgraph PRIV_B["프라이빗 서브넷 B"]
            WEB_B[EC2 웹 서버 B]
            DB_S[(RDS 대기 DB · 읽기 요청 없음)]
          end
        end
      end
    end

    ALB -->|상태 확인 후 요청 분산| WEB_A
    ALB -->|상태 확인 후 요청 분산| WEB_B
    WEB_A -->|주문 읽기·쓰기 SQL| DB_P
    WEB_B -->|주문 읽기·쓰기 SQL| DB_P
    DB_P -.->|동기 복제 · 장애 조치 대기| DB_S
```

> **도식 해석:** ALB는 두 AZ의 웹 서버를 대상으로 요청을 분산한다. 웹 서버 A와 B의 DB 읽기·쓰기 요청은 모두 RDS 주 DB로 향한다. 대기 DB는 읽기 대상이 아니며, 주 DB에서 대기 DB로 가는 점선은 동기 복제만 나타낸다. ALB는 AWS 관리형 다중 AZ 서비스이며, 그림의 ALB 노드는 별도 고객 관리 서버가 아니다.

### 5) draw.io AWS 아이콘 도식으로 고도화할 때의 경계·구성 요소

서울 리전 경계 안에 2개 AZ를 가진 VPC를 그리고 각 AZ에 퍼블릭·프라이빗 서브넷을 구분한 뒤, Route 53·다중 AZ ALB·AZ별 EC2 웹 서버·RDS 주 DB와 타 AZ 대기 DB(동기 복제 점선만)를 배치한다.

---

## 3. 단계별 비교 및 다음 검증 항목

| 항목 | 사용자 1명 단계 | 사용자 1,000명 단계 |
|---|---|---|
| 웹 진입점 | Route 53 → EC2 | Route 53 → ALB |
| 웹 서버 | EC2 1대, 단일 AZ | EC2 2대, AZ별 1대 |
| DB | RDS 단일 AZ | RDS Multi-AZ 주/대기 |
| 웹 계층 장애 | 서비스 중단 가능 | 다른 AZ 서버가 처리 가능 |
| DB 장애 | 복구 전 DB 작업 중단 | 자동 장애 조치 후 주 DB 역할 전환 |
| 주된 개선 | 낮은 초기 비용·단순성 | 안정성·분산 처리·네트워크 격리 |
| 추가 부담 | 수동 복구 위험 | ALB·추가 EC2·대기 DB·다중 AZ 운영 비용 |

### 운영 전 검증 체크리스트

- [ ] 예상 동시 접속자와 피크 RPS를 정의하고 부하 테스트를 수행한다.
- [ ] 한 웹 서버를 중지해도 다른 서버가 요청을 처리하는지 확인한다.
- [ ] 한 AZ 장애 시나리오에서 ALB 상태 확인과 대상 제외 동작을 검증한다.
- [ ] RDS 장애 조치 테스트 후 애플리케이션이 주 DB 엔드포인트로 재연결하는지 확인한다.
- [ ] RDS 대기 DB로 직접 읽기 요청을 보내는 연결·쿼리 경로가 없는지 확인한다.
- [ ] 백업 복원 테스트, CloudWatch 경보, 비용 알림을 설정한다.
- [ ] EC2 2대가 피크 부하를 감당하지 못하면 Auto Scaling 및 DB 성능 개선을 검토한다.

## 참고 자료

- [AWS Well-Architected Framework — Reliability](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html)
- [AWS Well-Architected — 다중 위치에 워크로드 배포(REL10-BP01)](https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/framework/rel10-bp01.html)
- [Amazon RDS — Multi-AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [AWS Well-Architected — 안정성 트레이드오프](https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/framework/rel-understanding-tradeoffs.html)
