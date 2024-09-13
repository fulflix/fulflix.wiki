# 개요
신규 모듈 생성 시, fulflix 공통 정책이 적용된 모듈 의존성 사용을 위해 필요한 공통 설정을 가이드합니다.

---

## 모듈 생성
![image](https://github.com/user-attachments/assets/a7f3787f-272a-4f9c-868e-20fe12b99dfe)
- 프로젝트 root 우클릭 -> New -> Module

### 모듈 정보 입력
![image](https://github.com/user-attachments/assets/1b3f8275-b2d3-4560-9627-f2c15fcef6a9)
- Name : { app 이름 }-module ex) 
> ex) user-module
- Group : io.fulflix
- Artifact : { app 이름 } 
> ex) user
- Package name : io.fulflix.{ app 이름 }
> ex) io.fulflix.user

### 모듈 의존성 설정
![image](https://github.com/user-attachments/assets/9fb2cc96-2343-42c5-b883-78db3650947f)
- 의존성 선택 없이 Create

---
## 모듈 환경 설정
### 공통 의존성 추가
![image](https://github.com/user-attachments/assets/f4d0b053-9c72-4ee5-9693-cfba747edfbe)
- build.gradle에 공통 모듈 의존성 추가

```groovy
ext {
    APP_COMMON_MODULE = ":app-common"
}

dependencies {
    implementation project(APP_COMMON_MODULE)

    testImplementation project(path: APP_COMMON_MODULE, configuration: "archives")
    testRuntimeOnly("com.h2database:h2")
}

```
### 모듈 환경 설정 구성
![image](https://github.com/user-attachments/assets/d7896418-2ef5-462a-a09f-2eb4ee252ad9)
- eureka 연동을 위한 spring.application.name 옵션 작성
- local환경에서 port 충돌 방지를 위한 server.port 옵션 작성
```yml
spring:
  application:
    name: {service-name}-app
server:
  port: {service-port}
```
```text
고정
- 3306 - db
- 8761 - eureka
- 8088 - gateway
- 6379 - redis
- 8001 - redis-stack
- 9411 - zipkin
- 2181 - zookeeper
- 9092-9094 - broker
- 8002 - kafka-ui
- 8003 - redpanda
- 9000 - cmak

용석 : 80xx
- 8080 - auth 인증
- 8081 - user 회원
- 8082 - alert 알림

수인 : 81xx
- 8180 - hub 허브

예지 : 82xx
- 8280 - company
```

### 모듈 Entry point 설정
```java
import static io.fulflix.common.app.feign.FeignClientConfig.FEIGN_CLIENT_BASE_PACKAGE;
import static io.fulflix.common.web.utils.PropertiesCombineUtils.BASE_PACKAGE;

import io.fulflix.common.web.config.YamlPropertySourceFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;
import org.springframework.context.annotation.PropertySource;
import org.springframework.context.annotation.PropertySources;

@PropertySources({
    @PropertySource(
        name = "new-app-properties",
        value = "classpath:application-new.yml",
        factory = YamlPropertySourceFactory.class
    )
})
@EnableFeignClients(basePackages = FEIGN_CLIENT_BASE_PACKAGE) // FeignClient 사용 시 추가
@SpringBootApplication(scanBasePackages = BASE_PACKAGE)
public class NewModuleApp {

    public static void main(String[] args) {
        SpringApplication.run(NewModuleApp.class, args);
    }

}
```
- 공통 환경 설정 적용을 위한 entry-point 수정
- 초기 모듈 생성 시 *Application으로 네이밍된 entiry-point은 Application 실행 파일을 나타냄으로 *App으로 축약하여 표현

---
## 실행 확인
![image](https://github.com/user-attachments/assets/d9e705e4-7026-4aa2-b2d6-a8931ce5addc)
- server 구동 후, eureka 등록 여부 확인
