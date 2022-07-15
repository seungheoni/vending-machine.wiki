org.mockito.exceptions.misusing.UnnecessaryStubbingException: 
Unnecessary stubbings detected.
Clean & maintainable test code requires zero unnecessary code.
Following stubbings are unnecessary (click to navigate to relevant line of code):
  1. -> at com.icent.isaver.external.fixture.ExternalAgentFixture.deviceMapperStubbing(ExternalAgentFixture.java:22)
Please remove unnecessary stubbings or use 'lenient' strictness. More info: javadoc for UnnecessaryStubbingException class.


해결방법
```java

@MockitoSettings(strictness = Strictness.LENIENT)

```