fulflix common-modules
=== 
![fulflix-service-architecture-Page-2](https://github.com/user-attachments/assets/0c1d1283-04f5-4946-957e-ee9c1cb9c63d)
> application 성격에 따라 공통적으로 적용되는 설정 혹은 사용되는 기능에 대한 설명과 사용법을 정리합니다.
의존성에 따라 web, app, batch, redis로 구분하였으며 기준은 아래와 같습니다.

- ### web-common : spring-web 의존성을 기반으로 application 구현에 필요한 공통 설정 혹은 기능을 제공
- ### app-common : spring-web과 spring-jpa 의존성을 기반으로 application 구현에 필요한 공통 설정 혹은 기능을 제공
- ### batch-common : spring-batch 의존성을 기반으로 application 구현에 필요한 공통 설정 혹은 기능을 제공
- ### redis-core : spring-redis 의존성을 기반으로 application 구현에 필요한 공통 설정 혹은 기능을 제공


각 모듈에 대한 상세 설명은 아래 링크에서 확인할 수 있습니다.

- ## [[web-common]]
- ## [[app-common]]
