## common-module이 제공하는 공통 설정 
### web-common
- io.fulflix.common.web
- config.YamlPropertySourceFactory : 복수개의 application properties가 정의된 application-*.yml import
- exception
  - BusinessException : 시스템 전역에서 발생하는 예외의 일관된 형식으로 throw 
  - GlobalExceptionHandler : 
- utils
  - UriComponentUtils

### web-common testJar
- io.fulflix.common.web.config
  - base.persistence : persistence 계층 TC 구현 시 반복적으로 작성되는 공통 설정 부
  - fixture : TC 구현 시 반복적으로 생성되는 객체 생성 관련 Utils

### app-common
- io.fulflix.common.app
  - context : msa 환경에서 현재 요청의 인증된 사용자 정보를 저장하기 위한 
  - jpa : jpa를 사용하는 환경에서 공통적으로 사용되는 환경 설정 부