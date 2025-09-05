`auth` 도메인의 폴더 구조를 예시로 설명드리겠습니다.

```
📦auth
 ┣ 📂config
 ┃ ┣ 📜cookie.config.ts
 ┃ ┣ 📜google-oauth-config.ts
 ┃ ┣ 📜jwt.config.ts
 ┃ ┣ 📜kakao-oauth-config.ts
 ┃ ┣ 📜refresh-jwt.config.ts
 ┃ ┗ 📜register-jwt.config.ts
 ┣ 📂controllers
 ┃ ┗ 📜auth.v1.controller.ts
 ┣ 📂decorators
 ┃ ┗ 📜public.decorator.ts
 ┣ 📂exceptions
 ┃ ┗ 📜jwt.exeption.ts
 ┣ 📂guards
 ┃ ┣ 📜google-oauth.guard.ts
 ┃ ┣ 📜jwt-auth.guard.ts
 ┃ ┗ 📜register-jwt.guard.ts
 ┣ 📂schemas
 ┃ ┗ 📜validation.schema.ts
 ┣ 📂services
 ┃ ┣ 📜auth.service.ts
 ┃ ┣ 📜jwt.auth.service.ts
 ┃ ┗ 📜kakao-oauth.auth.service.ts
 ┣ 📂strategies
 ┃ ┣ 📜google-oauth.strategy.ts
 ┃ ┣ 📜jwt.strategy.ts
 ┃ ┣ 📜kakao-oauth.strategy.ts
 ┃ ┗ 📜register.jwt.strategy.ts
 ┣ 📂types
 ┃ ┣ 📜jwt.types.ts
 ┃ ┣ 📜kakao.types.ts
 ┃ ┗ 📜test.types.ts
 ┗ 📜auth.module.ts
```

기능별로 관심사를 분리하고 있습니다.

`auth`에 관련된 모든 것은 `auth.module.ts`에서 담당하고, 각 `service` `controller` 및 세부 기능들은 각각 폴더 하위에 파일들로 구분합니다.

`controller` 파일의 명칭에 version을 명시하고, 하나의 `controller` 파일은 하나의 버전을 담당하도록 합니다.

이는 코드에서

```ts
@Controller({
  version: '1',
  path: 'auth',
})
```

와 같은 Decorator를 통해서 versioning 적용이 가능합니다.