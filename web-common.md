web-common
===
spring-web 의존성을 기반으로 구현되는 application에 필요한 공통 설정과 기능을 제공합니다.

> package : io.fulflix.common.web

### config.YamlPropertySourceFactory
>
  - YamlPropertySourceFactory : 복수개의 application properties가 정의된 application-*.yml import
app-common 의존성이 추가되는 각 service-module은 entry-point에 아래와 같은 방법으로 app-common에 작성된 yml 기반의 공통 환경 설정을 주입할 수 있습니다.
```java
@PropertySources({
    @PropertySource(
        name = "{service}-app-properties",
        value = "classpath:application-{service}.yml",
        factory = YamlPropertySourceFactory.class
    )
})
```

- exception
  - BusinessException : 시스템 전역에서 발생하는 예외의 일관된 형식으로 throw 
  - GlobalExceptionHandler : 
- utils
  - UriComponentUtils

## web-common testJar
> package : io.fulflix.common.web
- config
  - base.persistence : persistence 계층 TC 구현 시 반복적으로 작성되는 공통 설정 부
  - fixture : TC 구현 시 반복적으로 생성되는 객체 생성 관련 Utils