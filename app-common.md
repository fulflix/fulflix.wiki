app-common
===
> spring-web과 spring-jpa 의존성을 기반으로 구현되는 application에 필요한 공통 설정과 기능을 제공합니다.
> - package : io.fulflix.common.app

## context
> msa 환경에서 GW로부터 라우팅된 요청 헤더의 인증된 사용자 정보를 추출하고 application 전역에서 필요에 따라 사용 할 수 있도록 데이터를 저장하고 제공하는 전역 저장소

@CurrentUser 적용 가이드
```java

```

## jpa
> jpa를 사용하는 환경에서 공통적으로 사용되는 환경 설정 부


Auditable 적용 가이드
```java
```

## resources
> application 구동 시 필요한 공통 환경 설정 부 
- application.yml
- logback

---

# testJar
> package : io.fulflix.common.app
- base : presentation, application, persistence, domain 계층 TC 작성 시 공통적으로 적용되는 설정 모음
- config : TC 구동에 필요한 환경 설정 모음