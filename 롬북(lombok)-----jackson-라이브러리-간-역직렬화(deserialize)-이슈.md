### 요약
- 현재 정의된 응답 클래스에서는 json 으로부터 객체로 만들때 예외가 발생
- message: ` Jackson에서 (no Creators, like default construct, exist) 에러 메시지`
### 원인 및 해결
1. json 으로부터 객체로 만들때, ObjectMapper 에서는 기본 생성자, 빌더 패턴의 클래스 형태가 필요하다.
2. 현재 선언된 `@AllArgsConstructor` 는 모든 필드변수 정의가 필요한 생성자 패턴을 사용하고 있어, json -> 객체 변환시 문제가 된다.
3. 응답 클래스에 기본 생성자 명시를 해주면 해결!! `@NoArgsConstructor(force = true, access = AccessLevel.PRIVATE)`

### 참고
- https://velog.io/@park2348190/Jackson-ObjectMapper%EC%97%90%EC%84%9C-%EA%B8%B0%EB%B3%B8-%EC%83%9D%EC%84%B1%EC%9E%90-%EC%97%86%EC%9D%B4-Deserialization-%ED%95%98%EA%B8%B0
- https://da-nyee.github.io/posts/woowacourse-why-the-default-constructor-is-needed/
- https://velog.io/@jin942002/jackson-%EA%B3%BC-no-argument-constructor

### 상세 에러
```
Type definition error: [simple type, class com.example.error.SimpleFieldError]; nested exception is com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of com.example.error.SimpleFieldError (no Creators, like default constructor, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
org.springframework.core.codec.CodecException: Type definition error: [simple type, class com.example.error.SimpleFieldError]; nested exception is com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of com.example.error.SimpleFieldError (no Creators, like default constructor, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
 at [Source: (io.netty.buffer.ByteBufInputStream); line: 1, column: 61] (through reference chain: com.example.error.ErrorBody["fields"]->java.util.ArrayList[0])
```
![image](https://user-images.githubusercontent.com/32861341/198825820-103a57ee-c6ff-4d05-86f2-50f03735860d.png)
