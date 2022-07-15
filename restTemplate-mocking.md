- service단 실제 로직
```java

  HttpHeaders headers = new HttpHeaders();

            headers.setContentType(MediaType.APPLICATION_JSON);
            headers.set("x-account-id",vmsDeviceInfo.getDeviceUserId());
            headers.set("x-account-pass",vmsDeviceInfo.getDevicePassword());
            headers.set("x-license",vmsDeviceInfo.getDevicePassword());

            HttpEntity<String> entity = new HttpEntity<>("", headers);

            ResponseEntity<String> responseEntity
                    = restTemplate.exchange(authUrl, HttpMethod.POST, entity, new ParameterizedTypeReference<>() {});


```

- mocking
  - mocking 할떄는 ArgumentMatcher 메서드로만 사용해서 모킹해야한다. 실제 코드를 넣으면 안됌
```java
   JSONObject jsonObject = ExternalAgentFixture.fileRead("C:/dev/project/ISAVER_TMS/external_agent/src/test/resources/vurix_api_response_json/api_login_success_response.json");
    when(restTemplate.exchange(
                        ArgumentMatchers.anyString(),
                        ArgumentMatchers.any(HttpMethod.class),
                        ArgumentMatchers.any(),
                        ArgumentMatchers.<ParameterizedTypeReference<String>>any()))
                .thenReturn(new ResponseEntity<String>(jsonObject.toString(), HttpStatus.OK));

```

타이트한 정책일떄
```java
   JSONObject jsonObject = ExternalAgentFixture.fileRead("C:/dev/project/ISAVER_TMS/external_agent/src/test/resources/vurix_api_response_json/api_login_success_response.json");
        when(restTemplate.exchange(
                        ArgumentMatchers.eq("http://vurix_vms/api/login"),
                        ArgumentMatchers.eq(HttpMethod.POST),
                        ArgumentMatchers.any(),
                        ArgumentMatchers.<ParameterizedTypeReference<String>>any()))
                .thenReturn(new ResponseEntity<String>(jsonObject.toString(), HttpStatus.OK));

```

 느슨한 정책일떄
```java


        JSONObject jsonObject = ExternalAgentFixture.fileRead("C:/dev/project/ISAVER_TMS/external_agent/src/test/resources/vurix_api_response_json/api_login_success_response.json");
        when(restTemplate.exchange(
                any(String.class),
                any(HttpMethod.class),
                any(),
                ArgumentMatchers.<ParameterizedTypeReference<String>>any()))
                .thenReturn(new ResponseEntity<String>(jsonObject.toString(), HttpStatus.OK));

```