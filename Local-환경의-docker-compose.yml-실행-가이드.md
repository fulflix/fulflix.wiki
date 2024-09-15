# 개요
Local 환경에서 Jib을 이용한 Dockerizing과 Docker와 Docker Compose를 이용한 container 실행에 대한 가이드를 제시합니다.

---
## 선행사항
- [[Intellij Docker 설정]]

## 1. 전체 Application의 docker build를 진행합니다.
### 우측탭 Gradle에서 Tasks > jib > jibDockerBuild 더블 클릭
![image](https://github.com/user-attachments/assets/3cfbaa7d-00a1-473b-b3c4-ac9496dbdad4)

### 혹은, fulflix root 경로에서 아래 명령어를 입력
```shell
$ ./gradlew jibDockerBuild --parallel
```

## 2. Docker build 완료 후, 아래 명령어를 통해 각 micro-service가 docker image build에 성공했는지 확인합니다.
![image](https://github.com/user-attachments/assets/16ec167b-291a-425f-b8b2-cd8f94cb3e57)
```shell
$ docker images | grep -e app -e gateway -e eureka
```

## 3. Docker Desktop 우측 상단의 설정에서 메모리를 4G로 설정합니다.
![image](https://github.com/user-attachments/assets/4a834183-97ab-4ea4-8459-c2c960d96135)

## 4. 각 micro-service의 docker image 확인 후, 아래 docker compose 실행 명령어를 이용해 micro-service를 구동합니다.
```shell
$ docker compose up -d
```
### 실행 후, Docker desktop을 통해 docker compose에 명시된 container들이 정상적으로 실행되었는지 확인합니다.
![image](https://github.com/user-attachments/assets/628a5d85-2397-42ed-8efb-3e0e70272326)

## 5. 각 container가 정상적으로 실행되었다면, local eureka에 접속하여 micro-service의 등록 여부를 확인합니다.
![image](https://github.com/user-attachments/assets/632e4849-0da1-41ff-8a47-fb12bb71fa18)
- [Local Eureka](http://localhost:8761)

## 6. auth-app, user-app을 제외한 나머지 micro-service는 Intellij를 통해 구동합니다.
![image](https://github.com/user-attachments/assets/30f6ddeb-ff01-4a28-aea3-ef671d38c9ec)

## 7. Intellij를 통해 나머지 micro-service 구동이 완료되면 local eureka에 전체 micro-service의 등록 여부를 확인합니다.
![image](https://github.com/user-attachments/assets/df15cbde-088b-47b1-81b8-ca668e26be47)
- [Local Eureka](http://localhost:8761)