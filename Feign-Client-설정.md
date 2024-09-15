# 개요 
Fulfliix project에서 micro-service간 통신을 위해 필요한 Feign Client의 기본 설정에 대한 가이드를 제시합니다.

# 적용 가이드
1. 각 micro-service의 entry-point에 아래와 같은 설정을 추가합니다.
```java
@EnableFeignClients(basePackages = FEIGN_CLIENT_BASE_PACKAGE)
```

2. `io.fulflix.global.client` 경로에 호출에 필요한 FeignClient를 구성합니다.

![image](https://github.com/user-attachments/assets/fc41e135-4f40-49d8-8fd7-7d48778cbb93)

```java
@FeignClient(name = DELIVERY_APP_CLIENT, configuration = FeignClientConfig.class) // FeignClientConfig configuration 적용
public interface DeliveryClient {

    String DELIVERY_APP_CLIENT = "delivery-app";
    String CREATE_DELIVERY_URI = "/delivery";
    String GET_DELIVERY_DETAIL_URI = "/delivery/{delivery_id}";

    @PostMapping(
        path = CREATE_DELIVERY_URI,
        consumes = APPLICATION_JSON_VALUE,
        produces = APPLICATION_JSON_VALUE
    )
    void createDelivery(Long hubId);

    @PostMapping(
        path = GET_DELIVERY_DETAIL_URI,
        consumes = APPLICATION_JSON_VALUE,
        produces = APPLICATION_JSON_VALUE
    )
    DeliveryDetailResponse createDelivery(Long deliveryId);
   
}
```
- 구성 시 configuration 옵션에 `FeignClientConfig.class`를 적용합니다.