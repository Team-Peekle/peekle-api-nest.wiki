# OAuth 관련 로직 공유

현재 Google/Kakao 2개 방식 지원하며, 설명은 Kakao를 기반으로 되어 있습니다.
Local 개발 환경에서의 한계 때문에 해결 방안 또한 첨부하였으니 참고 바랍니다.

## OAuth Authentication Flow

1. Peekle BE의 `/v1/auth/kakao/login` 접근 -> Kakao 계정 로그인 페이지로 Redirect
2. Kakao 측에서 로그인 성공 시 Peekle BE의 `/v1/auth/kakao/callback` 으로 Kakao 측에 접근 가능한 AT/RT를 포함해서 Redirect
3. Peekle BE는 해당 Token을 이용해서 사용자의 정보를 조회, Peekle DB에 해당 사용자가 존재하는지 확인
4-1. 해당 Kakao 계정으로 회원가입이 되어 있는 사용자의 경우 Cookie로 AT/RT를 설정해줌. (끝, 하지만 한계점 존재하므로 [localhost 환경에서 개발 시에 우회하는 방법](https://github.com/Team-Peekle/peekle-api-nest/wiki/Frontend-localhost-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-Set%E2%80%90Cookie%EA%B0%80-%EB%90%98%EC%A7%80-%EC%95%8A%EB%8A%94-%ED%98%84%EC%83%81-%EC%9A%B0%ED%9A%8C-%EB%B0%A9%EB%B2%95) 반드시 확인)
4-2. 회원가입되어 있지 않은 사용자의 경우 query string으로 RegisterToken을 발행함.
5. RegisterToken은 OAuth측 정보 (사용자의 Kakao 계정 정보) 를 담고 있어, 추후 `/v1/auth/oauth/register` 로 로그인 요청을 보낼 때 사용하면 됨.
6. `/v1/auth/oauth/register` 해당 경로로 요청을 보낼 때는 **Header에 Bearer가 아닌 평문으로** `RegisterToken`을 담아서 보내면 됨.