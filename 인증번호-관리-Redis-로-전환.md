무분별한 회원가입과 유효하지 않은 회원을 가려낼 수 있도록 사용자 본인인증은 반드시 필요하다고 생각해서 회원가입 시 핸드폰 인증 기능을 추가했다.

초기에는 인증번호를 생성해서 테이블에 관리했다.

<img width="520" alt="Untitled (1)" src="https://user-images.githubusercontent.com/93698160/228615045-b2572a74-749d-477a-b86a-0ae9bda55ac6.png"> 

사용자가 핸드폰 번호를 입력하면, 인증번호 발송 후 대기 상태로 두었다가 사용자가 유효 시간 내 (인증번호 발송 시간과 비교) 올바른 인증번호를 입력하면 인증 성공 상태로 변경해 주었다.

<br>

그런데 인증이 완료되고 나서부터는 가비지 데이터가 되어버린다. 물론 데이터양이 많거나 하지는 않아 크게 문제가 발생하진 않을 것이다.

하지만 이 부분도 조금 개선해 보고자 Redis Key-Value 타입을 사용했다.

Redis Key-Value 는 EX, EXPIRE 커맨드로 유효시간을 정해줄 수도 있고, (기존에는 쿼리로 유효한지 판단하였음) 일단 데이터베이스에 접근하지 않고 처리할 수 있기 때문에 성능 개선에 도움이 될 것이라고 생각했다.

<br>

그렇다고 Redis 를 사용하는 것이 무조건 좋다는 것은 아니고,

이런 인증번호 같은 임시 데이터를 처리하는 경우에는 지속성 (Durability) 이 크게 중요하지 않기 때문에 데이터베이스보다는 자동으로 만료되도록 유효시간 기능을 제공하고, 빠른 응답속도를 지원하는 Redis 가 좀 더 적합한 것 같아 전환을 선택했다.

<br>

악의적으로 인증번호를 계속해서 요청하면 적자가 날 수 있기 때문에 이 부분은 24시간 내 최대 3번만 요청이 가능하도록 처리했다.

핸드폰 번호와 IP 주소를 기준으로 요청 횟수를 체크하도록 했고, 이것 역시 Key-Value 타입으로 사용했다.

코드가 반복되는 듯한 느낌이 들어 Hash 타입을 사용할까 했는데, 어쨌든 Hash 를 사용하면 한 Key에서 두 필드를 관리할 수 있어서 좋긴 하겠지만, 필드 관리로 인한 오버헤드가 발생하기 때문에 Key-Value를 사용하는 것이 효율적이라고 판단했다.

<br>

```java
// 인증번호 발송
public SingleMessageSentResponse send(HttpServletRequest httpServletRequest, String phoneNumber) {
    String ipAddress = utilService.getClientIpAddress(httpServletRequest);
    log.info("핸드폰 번호와 IP 주소로 인증번호 생성 : {}, {}", phoneNumber, ipAddress);

    // 핸드폰 번호, IP 주소로 요청 횟수를 카운트
    String phoneNumberCountKey = PREFIX_SMS + phoneNumber + SUFFIX_COUNT;
    String ipAddressCountKey = PREFIX_SMS + ipAddress + SUFFIX_COUNT;

    // 기본적으로 요청 횟수를 1 증가시키고, Key 가 존재하지 않는다면 Key 생성
    incrementCountAndCheckLimit(phoneNumberCountKey, String.format("핸드폰 번호에 대한 인증번호 요청 횟수를 초과함 : %s", phoneNumberCountKey));
    incrementCountAndCheckLimit(ipAddressCountKey, String.format("IP 주소에 대한 인증번호 요청 횟수를 초과함 : %s", ipAddressCountKey));

    // 인증번호 생성
    String verificationCode = generateVerificationCode();

    // 생성한 인증번호를 Key-Value 타입으로 저장
    String key = PREFIX_SMS + phoneNumber + SUFFIX_CODE;
    RBucket<String> bucket = redissonClient.getBucket(key);
    bucket.set(verificationCode, TIME_TO_LIVE, TimeUnit.MINUTES);

    SingleMessageSentResponse response = getSingleMessageSentResponse(phoneNumber, verificationCode);
    return response;
}

// 요청 횟수 증가 및 검사
private void incrementCountAndCheckLimit(String key, String exceptionMessage) {
    // 요청 횟수를 가져 옴
    RAtomicLong count = redissonClient.getAtomicLong(key);
    // 정해진 횟수를 초과하면 예외 발생
    if (count.get() >= REQUEST_LIMIT) {
        throw new TooManyRequestsException(exceptionMessage);
    }
    // Key 가 존재하면 요청 횟수 1증가
    if (count.isExists()) {
        count.incrementAndGet();
    } else {
        // Key 가 존재하지 않으면 생성하고, 유효 시간을 24시간으로 한다.
        count.set(1);
        Instant expire = Instant.now()
                .plus(1, ChronoUnit.DAYS);
        count.expire(expire);
    }
}

// 인증번호 검증
public void verify(VerifyRequest request) {
    String phoneNumber = request.getPhoneNumber();
    log.info("인증번호 검증 요청 : {}", phoneNumber);

    String key = PREFIX_SMS + phoneNumber + SUFFIX_CODE;
    RBucket<String> bucket = redissonClient.getBucket(key);

    if (!bucket.isExists()) {
        throw new IllegalStateException(String.format("인증번호가 요청되지 않음 : %s", phoneNumber));
    } else if (!bucket.get().equals(request.getVerificationCode())) {
        throw new InvalidVerificationCodeException(String.format("인증번호가 일치하지 않음 : %s", phoneNumber));
    }
    bucket.delete();
    log.info("인증 성공 : {}", phoneNumber);
}
```