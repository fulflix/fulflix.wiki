Project fulflix
===
# 개요
- 프로젝트 소개

# 담당 역할
- 수인
- 예지
- 용석

# ERD

# 사용 기술

## 🧙개발 환경

| 분류         | 상세                                       |
|------------|:-----------------------------------------|
| IDE        | IntelliJ, Datagrip                       |
| Language   | Java 17                                  |
| Framework  | Spring Boot 3.3.3, Spring Cloud 2023.0.3 |
| Repository | H2 In-memory, MySQL 8.0.35               |
| Build Tool | Gradle 8.10                              |

## 👩‍💻상세 개발 환경

### Dependencies

| Spring               | Data              | Cloud                  | Monitoring            | test           | ETC      |
|----------------------|:------------------|:-----------------------|:----------------------|----------------|----------|
| Spring Web           | Spring Data JPA   | Spring Cloud Gateway   | Micrometer Tracing    | JUnit          | Lombok   |
| Spring Validation    | Spring Data Redis | Spring Cloud Eureka    | Micrometer Openfeign  | Testcontainers | JJWT     |
| Spring Security      | Spring Kafka      | Spring Cloud OpenFeign | Micrometer Zipkin     | wireMock       | QueryDSL |
| Spring Boot Actuator |                   |                        | Micrometer Prometheus |                | Swagger  |
|                      |                   |                        |                       |                | JIB      |

### Docker compose

| Repository   | Monitoring    |
|--------------|:--------------|
| MySQL 8.0.35 | Zipkin        |
| Redis 7.4    | prometheus    |
| Kafka 3.3    | alert manager |
|              | node exporter |
|              | cadvisor      |
|              | grafana       |

# 트러블 슈팅

# 다이어그램
## 시스템 아키텍쳐
![zipkin-2024-9-20](https://github.com/user-attachments/assets/9388515f-4f3f-41e6-bb95-2f1fba3c0e51)

# 구현 API 통계
```kotlin
Fulflix API Count Summary
==========================
Module: [auth-app] - Total APIs: 4
  ├── GET: 1
  ├── POST: 3
Module: [company-app] - Total APIs: 9
  ├── GET: 6
  ├── POST: 1
  ├── PUT: 1
  └── DELETE: 1
Module: [delivery-app] - Total APIs: 13
  ├── GET: 6
  ├── POST: 3
  ├── PUT: 2
  └── DELETE: 2
Module: [hub-app] - Total APIs: 15
  ├── GET: 7
  ├── POST: 4
  ├── PUT: 2
  └── DELETE: 2
Module: [order-app] - Total APIs: 13
  ├── GET: 6
  ├── POST: 3
  ├── PUT: 3
  └── DELETE: 1
Module: [product-app] - Total APIs: 11
  ├── GET: 6
  ├── POST: 1
  ├── PUT: 3
  └── DELETE: 1
Module: [user-app] - Total APIs: 5
  ├── GET: 4
  ├── POST: 1
==========================
Overall API Count
==========================
Total APIs: 70
  ├── GET: 36
  ├── POST: 16
  ├── PUT: 11
  └── DELETE: 7
==========================
Implementation Rate: 94.59% of [70/74] designed APIs

```

# 프로젝트 구동

## 선행 사항
### - [Intellij Docker 설정](https://github.com/fulflix/fulflix/wiki/Intellij-Docker-%EC%84%A4%EC%A0%95)

## 1. docker compose 실행

```shell
docker compose up -d
```

## 2. project build

```shell
./build.sh
```

## 3. project run

```shell
./deploy.sh
```

## 4. project exit

```shell
./stop.sh
```

---

# 시나리오 테스트
- 주문 
- 최단 경로
- 모니터링 알림