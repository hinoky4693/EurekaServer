# DowaDream | Eureka Server

DowaDream 프로젝트에서 마이크로서비스의 등록 및 탐색을 담당하는 서비스 디스커버리 서버입니다.

## Tech Stack

Java 17 / Spring Boot / Spring Cloud Netflix Eureka Server / Spring Security / Actuator / Gradle

## Architecture

```mermaid
flowchart LR
    C[CustomerCare] -. register .-> E[Eureka Server]
    U[User Service] -. register .-> E
    R[Errand Service] -. register .-> E
    G[API Gateway] -. discovery .-> E
    G --> C
    G --> U
    G --> R
```

## Why Eureka?

분산된 서비스의 주소를 Gateway에 직접 고정하면 서비스 인스턴스 변경 시 라우팅 설정을 관리하기 어렵습니다. Eureka를 사용해 서비스 이름과 인스턴스 정보를 등록하고, Gateway가 이를 기반으로 대상 서비스를 탐색하도록 구성했습니다.

- 서비스 등록 및 인스턴스 상태 관리
- 서비스 이름을 통한 동적 탐색
- Gateway와 개별 마이크로서비스 간 결합도 완화

위 설명은 프로젝트의 서비스 디스커버리 구성에 관한 내용이며, 실제 운영 환경의 고가용성이나 부하 분산 성능을 검증했다는 의미는 아닙니다.

## Code Guide

- [EurekaserverApplication.java](src/main/java/com/dowadream/eurekaserver/EurekaserverApplication.java)
- [SecurityConfig.java](src/main/java/com/dowadream/eurekaserver/security/SecurityConfig.java)

## Related Services

[CustomerCare](https://github.com/hinoky4693/CustomerCare) / [API Gateway](https://github.com/hinoky4693/GateWayServer) / [Config Server](https://github.com/hinoky4693/ConfigServer)

개인 담당 기능과 주요 개발 기록은 CustomerCare 저장소에 정리되어 있습니다.
