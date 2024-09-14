1. 전체 Application의 docker build를 진행합니다.
## 우측탭 Gradle에서 Tasks > jib > jibDockerBuild 더블 클릭
![image](https://github.com/user-attachments/assets/3cfbaa7d-00a1-473b-b3c4-ac9496dbdad4)

## 혹은, fulflix root 경로에서 아래 명령어를 입력
```shell
$ ./gradlew jibDockerBuild --parallel
```

2. Docker build 완료 후, 아래 명령어를 통해 각 micro-service가 docker image build에 성공했는지 확인합니다.
![image](https://github.com/user-attachments/assets/16ec167b-291a-425f-b8b2-cd8f94cb3e57)
```shell
$ docker images | grep -e app -e gateway -e eureka
```

3. 각 micro-service의 docker image를 확인 후, 아래 docker compose 실행 명령어를 이용해 micro-service를 구동합니다.
![image](https://github.com/user-attachments/assets/628a5d85-2397-42ed-8efb-3e0e70272326)
```shell
$ docker compose up -d
```

![image](https://github.com/user-attachments/assets/632e4849-0da1-41ff-8a47-fb12bb71fa18)

![image](https://github.com/user-attachments/assets/30f6ddeb-ff01-4a28-aea3-ef671d38c9ec)

![image](https://github.com/user-attachments/assets/df15cbde-088b-47b1-81b8-ca668e26be47)