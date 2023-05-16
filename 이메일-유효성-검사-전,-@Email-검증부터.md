Spring Boot 프로젝트를 생성할 때, 유효성 검사를 위해 'spring-boot-starter-validation' 종속성을 추가했다.

이 라이브러리는 자바에서 어노테이션 하나로 유효성 검사가 가능하도록 제공해 주는 기능이다.

이런 편리하고 유용한 기능을 제공하니, 당연히 애플리케이션을 개발할 때마다 필수적으로 사용해왔다.

사실 자바 표준으로 제공하는 기능이다 보니 이 어노테이션에 대해 별다른 의심 같은건 하지 않았었다.

그런데 오늘 개발해두었던 API 를 테스트하는 과정에서 사용자 계정이 하나 더 필요할 것 같아 회원가입 API 를 호출했고, HttpStatus 200(Created) 를 return 받았다.

오타가 났었는지 이메일 형식에 맞지 않은 값으로 회원가입이 정상적으로 수행되었다.

분명히 @Email 어노테이션을 설정해놓았다는 것을 알고 있었다. 그래서 테스트 코드를 작성했다.

```java
@ParameterizedTest
@DisplayName("회원 가입 - 이메일 형식이 올바르지 않을 때")
@MethodSource
void testWhenInvalidEmail(String email) {
    // Arrange
    request.setEmail(email);

    // Act
    Set<ConstraintViolation<UserJoinRequest>> validate = validator.validate(request);

    // Assert
    assertEquals(1, validate.size());
}

static Stream<Arguments> testWhenInvalidEmail() {
    return Stream.of(
            Arguments.of("jeonjhyeokgmail.com"),
            Arguments.of("jeonjhyeok@gmailcom"),
            Arguments.of("jeonjhyeok@gmail,com"),
            Arguments.of("jeonjhyeok@gmail/com"),
            Arguments.of("jeonjhyeokgmailcom")
    );
}
```

테스트 파라미터는 모두 유효성 검사에 실패해야 하는 값들이다. @Email 어노테이션에 대한 검증이 수행되고, 유효성 검증에 실패하면 테스트는 정상적으로 통과될 것이다.

<img width="298" alt="Untitled (2)" src="https://user-images.githubusercontent.com/93698160/228877442-aa28fde3-3b9e-45db-b30f-dfb1a7132e0c.png">

점(.) 이 없어도, 또는 점이 있을 자리에 다른 특수문자가 들어가도 테스트가 통과된 것을 확인할 수 있다.

어쨌든 원인 파악은 해야 하므로 @Email 어노테이션 내부를 살펴보았다. 디버깅을 해보니  

<img width="924" alt="Untitled (3)" src="https://user-images.githubusercontent.com/93698160/228877644-a67ea6d5-255e-4d5c-8e2d-07730832c777.png">

유효성 검사할 때, @Email 어노테이션 구현체인 EmailValidator 의 isValid 메소드가 수행되었다. 조금 더 들어가 보았다.  

<img width="555" alt="Untitled (4)" src="https://user-images.githubusercontent.com/93698160/228877714-6f96020d-edab-4ac3-bc99-3a86e12db675.png">

이메일에 '@' 가 포함되어 있지 않으면 유효성 검사에 실패한다는 것은 확실히 알았다.

다음은 '@' 를 기준으로 local 과 domain 영역으로 구분하고, 유효성 검사를 수행한다.

<img width="883" alt="Untitled (5)" src="https://user-images.githubusercontent.com/93698160/228877789-8045be4f-f5ab-4b57-833f-6c8aa67327c1.png">

domain 쪽에 좀 더 중점을 두고 보았다.

<img width="840" alt="Untitled (6)" src="https://user-images.githubusercontent.com/93698160/228877839-5987c549-1ea6-41d0-9672-ae1a5906d144.png">

domain 영역의 유효성 검사를 확인하는 메소드에서는 점이 마지막 문자인지, 길이가 정해진 길이를 초과하는지, 또, IPv4, IPv6 까지도 유효성 검사를 수행한다.

여기서 정규식 패턴을 보면 TLD(Top-level domain, 일반적으로 닷컴(.com) 과 같은 형식) 가 아닌 것까지 유효하다고 판단해버린다.

이런 특수한 경우보다는 일반적으로 사용자들이 사용하는 이메일 유형에 대해서만 유효하다고 판단하면 된다. 아래와 같이 @Email 어노테이션에 정규식 패턴 속성을 설정해 주었다.

```java
@Email(regexp = "^[a-zA-Z0-9]+@[a-zA-Z0-9]+(\\.[a-zA-Z0-9]+){1,2}$")
@NotEmpty
@Size(max = 50)
private String email;
```

그리고 테스트를 실행해보면? 아래와 같이 테스트가 통과됨을 확인할 수 있었다.

<img width="490" alt="Untitled (7)" src="https://user-images.githubusercontent.com/93698160/228877924-305d2989-8a42-4e8e-80e3-4f0cbf8fd6ff.png">
