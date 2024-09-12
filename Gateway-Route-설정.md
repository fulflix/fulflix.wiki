# 개요
GW를 통한 각 micro-service로의 라우팅 설정에 대한 가이드를 제시합니다.

# GW routing 가이드
- 경로 : gateway module -> `src/main/resources/proterties/routing.yml`

``` yml
spring:
  cloud:
    gateway:
      routes:
        - id: auth-app-allows-all # 라우팅 정책 ID
          uri: lb://auth-app # 라우팅 대상 app 이름(eureka에 등록된 application.spring.name)
          predicates:
            - Path=/auth/** # 라우팅 경로
          filters:
            - AllowsAllRequestFilter # 모든 요청을 라우팅하는 경우(인증되지 않은 사용자 포함)

        - id: user-app-authenticated # 라우팅 정책 ID
          uri: lb://user-app # 라우팅 대상 app 이름(eureka에 등록된 application.spring.name)
          predicates:
            - Path=/user/** # 라우팅 경로 
          filters:
            - JwtAuthorizationFilter # 인증된 사용자의 요청만 라우팅하는 경우

        - id: hub-app-authenticated
          uri: lb://hub-app
          predicates:
            - Path=/hub/**, /hubs/**, /hub-route/**, /hub-routes/** # 복수개의 라우팅 정보 설정
          filters:
            - JwtAuthorizationFilter
```