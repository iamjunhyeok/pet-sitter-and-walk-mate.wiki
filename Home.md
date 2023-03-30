## 개요
- 1인 가구가 증가함에 따라 반려동물 시장 규모도 커지고 있다.
- 펫 시터와 산책 메이트를 매칭 시켜주는 서비스를 개발한다.
- 그뿐만 아니라 반려동물 커뮤니티, 버티컬 커머스까지도 확장해나갈 예정이고, 실제 상용화까지 목표로 한다.
- 기술적인 목표는
  - 이슈 발생 시, 원인 파악 및 문제 해결
  - 지속적인 성능 개선, 궁극적으로는 대규모 트래픽에도 견고한 애플리케이션 구현
  - 추후 커뮤니티와 커머스를 MSA 환경으로 구축

### [Architecture](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/1.-%08Architecture)
### [Skills & Environment](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/2.-Skills-&-Environment)
### [Prototype](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/3.-Prototype)
### [ERD](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/4.-ERD)
### Technical Issues
- [분산 서버 환경에서 상태 값 변경 시, 동시성 문제 발생](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/%EB%B6%84%EC%82%B0-%EC%84%9C%EB%B2%84-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-%EC%83%81%ED%83%9C-%EA%B0%92-%EB%B3%80%EA%B2%BD-%EC%8B%9C,-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C-%EB%B0%9C%EC%83%9D)

- [인증번호 관리 Redis 로 전환](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/%EC%9D%B8%EC%A6%9D%EB%B2%88%ED%98%B8-%EA%B4%80%EB%A6%AC-Redis-%EB%A1%9C-%EC%A0%84%ED%99%98)

- [이메일 유효성 검사 전, @Email 검증부터](https://github.com/iamjunhyeok/pet-sitter-and-walk-mate/wiki/%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%9C%A0%ED%9A%A8%EC%84%B1-%EA%B2%80%EC%82%AC-%EC%A0%84,-@Email-%EA%B2%80%EC%A6%9D%EB%B6%80%ED%84%B0)