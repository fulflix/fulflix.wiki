# 개요
![image](https://github.com/user-attachments/assets/3d714337-5423-4ace-bfa0-45c32ec73ef9)
GW를 통한 요청의 인증/인가 및 각 micro-service로의 라우팅 설정에 대한 가이드를 제시합니다.

# 요청별 허용 권한 설정 가이드
- 경로 : gateway module -> `src/main/io.fulfilix/gateway/authenticate/config/ReactiveSecurityConfig.java
```java
@Bean
    public SecurityWebFilterChain securityWebFilterChain(
        ServerHttpSecurity http,
        JwtProperties jwtProperties
    ) {
        return http
            .csrf(ServerHttpSecurity.CsrfSpec::disable)
            .formLogin(ServerHttpSecurity.FormLoginSpec::disable)
            .httpBasic(ServerHttpSecurity.HttpBasicSpec::disable)

            // TODO 권한 별 Endpoint 관리를 위한 Enum 정의
            .authorizeExchange(exchanges ->
                exchanges
                    // `POST /auth` 이하 모든 요청을 허용
                    .pathMatchers(POST, "/auth/**").permitAll() 

                    // `GET /user` 이하 모든 요청은 하나의 권한이라도 있는 경우 허용
                    .pathMatchers(GET, "/user/**").hasAnyAuthority(getAllRoles()) 

                    // `POST /user` 이하 모든 요청은 MASTER_ADMIN 만 허용
                    .pathMatchers(POST, "/user/**").hasAnyAuthority(MASTER_ADMIN.name()) 

                    .pathMatchers("/company/**").hasAnyAuthority(getAllRoles())

                    .pathMatchers("/hub/**").hasAnyAuthority(getAllRoles())
                    .pathMatchers("/hubs/**").hasAnyAuthority(getAllRoles())
                    .pathMatchers("/hub-route/**").hasAnyAuthority(getAllRoles())
                    .pathMatchers("/hub-routes/**").hasAnyAuthority(getAllRoles())

                    .pathMatchers("/delivery/**").hasAnyAuthority(getAllRoles())
                    .pathMatchers("/delivery-route/**").hasAnyAuthority(getAllRoles())

                    // 위 정책에 명시되지 않은 모든 요청은 인증을 필요로함
                    .anyExchange().authenticated() 
            )
            .securityContextRepository(securityContextRepository(jwtProperties))
            .build();
    }
```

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

        - id: user-app-authenticated 
          uri: lb://user-app 
          predicates:
            - Path=/user/** 

        - id: hub-app-authenticated
          uri: lb://hub-app
          predicates:
            - Path=/hub/**, /hubs/**, /hub-route/**, /hub-routes/** # 복수개의 라우팅 정보 설정
```