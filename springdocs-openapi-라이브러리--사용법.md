
1. openapi를 사용하기 위한 springdocs-openapi 라이브러리

`implementation 'org.springdoc:springdoc-openapi-ui:1.6.9'`


2. gradle 명령어중 generateOpenApiDocs를 사용하기 위한 플러그인

`id "org.springdoc.openapi-gradle-plugin" version "1.3.4"`

실행방법
`./gradlew clean generateOpenApiDocs`


3. openApi 작동방식을 gradle로 설정
```gradle

openApi {
    outputDir.set(file("$buildDir/openapi"))  // 생성된 파일 저장 위치

    // json 방식 (default)
    apiDocsUrl.set("http://localhost:8080/v3/api-docs")  // 소스 코드에서 만들어진 json 내용
    outputFileName.set('openapi.json')  // json 내용으로부터 생성되는 json 파일 이름
    // yaml 방식
//    apiDocsUrl.set("http://localhost:8080/v3/api-docs.yaml")  // 소스 코드에서 만들어진 yaml 내용
//    outputFileName.set("openapi.yml")  // yaml 내용으로부터 생성되는 yaml 파일 이름
}

```