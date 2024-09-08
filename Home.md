fulflix system의 각 common-module이 제공하는 기능에 대한 설명과 사용법을 정리합니다.
=== 
- ## [[web-common]]
- ## [[app-common]]
## web-common : 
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

### app-common
- io.fulflix.common.app
  - context : msa 환경에서 현재 요청의 인증된 사용자 정보를 저장하기 위한 
  - jpa : jpa를 사용하는 환경에서 공통적으로 사용되는 환경 설정 부