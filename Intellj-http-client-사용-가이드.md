# 개요
팀 동료가 구현한 API를 용이하게 테스트 해볼 수 있는 Intellij http-client의 사용법을 제시합니다.

## http-client 환경 설정 파일
local, dev, stg, prd 등 실행 환경 별로 달라지는 host 정보의 일관된 관리와 적용을 위한 환경 설정을 구성합니다.
- 위치 : docs/client/config/http-client.env.son
```json
{
  "local": {
    "gateway": "http://localhost:8088",
    "auth-app": "http://localhost:8080",
    "user-app": "http://localhost:8081",
    "hub-app": "http://localhost:8180",
    "delivery-app": "http://localhost:8181",
    "company-app": "http://localhost:8280"
  }
}
```

## local 환경의 http-client 실행 환경 구성
http-client.env.json에 명시된 환경 설정을 적용하기 위해 아래와 같이 local 환경을 설정합니다.
![image](https://github.com/user-attachments/assets/26b3efb3-61c1-40f9-bad3-846ba2f4b2c6)


## 테스트 표현
- @name 문법을 사용하여 어떤 Test인지 표현합니다.
![image](https://github.com/user-attachments/assets/cebe4d92-4b41-4923-a374-0189088feaba)
![image](https://github.com/user-attachments/assets/e7a11bd5-433c-48f6-bf3a-3fc550990ccd)

```http
# @name 회원가입 API
POST {{gateway}}/auth/sign-up
Content-Type: application/json

{
  "username": {{username}},
  "password": {{password}},
  "name": "홍길동",
  "type": "MASTER_ADMIN"
}

###
```
