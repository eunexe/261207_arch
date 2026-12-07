# Kubernetes 적용 참조 아키텍처

기존 EC2 웹 서버 구성을 Amazon EKS 기반 컨테이너 오케스트레이션 구조로 변경했다. 정적 콘텐츠는 CloudFront와 S3로 제공하고, 동적 요청은 ALB를 거쳐 EKS 워커 노드의 NodePort와 Kubernetes Service를 통해 복제된 Pod로 전달한다.

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[(S3 버킷)]

    User -->|DNS 조회| Route53
    Route53 -->|정적 도메인 레코드| CloudFront
    Route53 -->|서비스 도메인 레코드| ALB
    User -->|정적 콘텐츠 요청| CloudFront
    CloudFront -->|정적 파일 조회| S3

    subgraph AWS["AWS 클라우드"]
        direction LR

        subgraph VPC["VPC"]
            direction LR

            subgraph PublicSubnet["퍼블릭 서브넷"]
                ALB[Application Load Balancer]
            end

            subgraph PrivateSubnetA["프라이빗 서브넷 - AZ A"]
                direction TB
                NodeA["EKS 워커 노드 A"]
                PodA1["애플리케이션 Pod A1"]
                PodA2["애플리케이션 Pod A2"]
            end

            subgraph PrivateSubnetB["프라이빗 서브넷 - AZ B"]
                direction TB
                NodeB["EKS 워커 노드 B"]
                PodB1["애플리케이션 Pod B1"]
                PodB2["애플리케이션 Pod B2"]
            end

            subgraph DBSubnet["DB 프라이빗 서브넷"]
                direction TB
                RDSPrimary[(RDS 주 DB)]
                RDSStandby[(RDS 대기 DB)]
            end

            subgraph EKS["Amazon EKS 데이터 플레인 및 Kubernetes 리소스"]
                direction TB
                Ingress["Kubernetes Ingress"]
                Service["Kubernetes Service<br/>NodePort / ClusterIP"]
                ALBController["AWS Load Balancer Controller"]
            end

            ALB -->|HTTPS 요청 - NodePort 대상 그룹| NodeA
            ALB -->|HTTPS 요청 - NodePort 대상 그룹| NodeB
            NodeA -->|Service로 전달| Service
            NodeB -->|Service로 전달| Service
            Service -->|트래픽 분산| PodA1
            Service -->|트래픽 분산| PodA2
            Service -->|트래픽 분산| PodB1
            Service -->|트래픽 분산| PodB2

            Ingress -.->|백엔드 Service 및 경로 규칙 정의| Service
            ALBController -.->|Ingress 감시 및 ALB 구성 관리| ALB

            PodA1 -->|읽기·쓰기| RDSPrimary
            PodA2 -->|읽기·쓰기| RDSPrimary
            PodB1 -->|읽기·쓰기| RDSPrimary
            PodB2 -->|읽기·쓰기| RDSPrimary

            RDSPrimary -.->|동기 복제| RDSStandby
        end

        EKSControlPlane["Amazon EKS 관리형 컨트롤 플레인"]
        EKSControlPlane -->|클러스터 및 워커 노드 관리| NodeA
        EKSControlPlane -->|클러스터 및 워커 노드 관리| NodeB
    end

    User -->|HTTPS 동적 요청| ALB
```

## 구성 및 요청 흐름

1. **DNS 및 정적 콘텐츠**: Route 53이 정적 도메인을 CloudFront로 연결하고, CloudFront는 S3에서 정적 파일을 가져온다.
2. **동적 요청 진입**: Route 53이 서비스 도메인을 ALB로 연결한다. ALB는 퍼블릭 서브넷에 배치한다.
3. **Kubernetes 라우팅**: AWS Load Balancer Controller가 Ingress 리소스를 감시해 ALB와 대상 그룹을 구성한다. 이 다이어그램은 ALB 대상 유형을 `instance`로 가정하며, ALB는 프라이빗 서브넷의 워커 노드 NodePort로 요청을 전달한다. Kubernetes Service가 이를 Pod로 분산한다.
4. **고가용성**: EKS 워커 노드와 Pod를 서로 다른 AZ의 프라이빗 서브넷에 분산 배치한다. Pod 복제본을 통해 일부 노드나 AZ 장애에 대응한다.
5. **데이터 저장**: 애플리케이션 Pod는 프라이빗 DB 서브넷의 RDS 주 DB에 읽기·쓰기 요청을 보낸다. 대기 DB에는 동기 복제가 수행된다.

> 참고: 실제 배포에서는 Ingress의 ALB 연결 방식, AWS Load Balancer Controller의 IAM 권한, NodePort 및 보안 그룹 규칙, Pod 네트워크, RDS 접근 정책을 구성해야 한다. ALB 대상 유형을 `ip`로 선택하면 워커 노드 NodePort 대신 Pod IP를 대상으로 직접 전달하도록 설계할 수 있다.
