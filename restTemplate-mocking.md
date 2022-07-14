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
```java

    when(restTemplate.exchange(
                        ArgumentMatchers.anyString(),
                        ArgumentMatchers.any(HttpMethod.class),
                        ArgumentMatchers.any(),
                        ArgumentMatchers.<ParameterizedTypeReference<String>>any()))
                .thenReturn(new ResponseEntity<String>(jsonObject.toString(), HttpStatus.OK));

```