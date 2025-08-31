```ts
this.logger.log(LOG_LEVELS.ERROR, message);
this.logger.log(LOG_LEVELS.WARN, message);
this.logger.log(LOG_LEVELS.INFO, message);
this.logger.log(LOG_LEVELS.HTTP, message);
this.logger.log(LOG_LEVELS.VERBOSE, message);
this.logger.log(LOG_LEVELS.DEBUG, message);
this.logger.log(LOG_LEVELS.SILLY, message);
```

위 처럼 로그를 남기시면 됩니다.

`LOG_LEVELS`는 `src/common/constants/log-levels.constants.ts`에 정의되어 있습니다. Winston에서 제공하는 Type에 맞게 설정되어 있으니 그대로 사용하시면 됩니다.

```ts
export const LOG_LEVELS = {
  ERROR: 'error',
  WARN: 'warn',
  INFO: 'info',
  HTTP: 'http',
  VERBOSE: 'verbose',
  DEBUG: 'debug',
  SILLY: 'silly',
} as const;
```

종류는 참고하세요.

DI를 위해 받는 컨테이너는 `constructor(@Inject(WINSTON_MODULE_PROVIDER) private readonly logger: Logger) {}` 를 사용하시면 됩니다. 

Winston을 사용하면서 DI를 받을 때 `@Inject()`에 부여할 수 있는게 ` constructor(@Inject(WINSTON_MODULE_NEST_PROVIDER) private readonly logger: LoggerService) {}` 이 방식도 있는데,

Type에서 보이다 싶이 `Logger` 객체를 받는지, `LoggerService` 객체를 받는지에 대한 차이가 있습니다.

두 가지 모두 `import { WINSTON_MODULE_NEST_PROVIDER, WINSTON_MODULE_PROVIDER } from 'nest-winston';` 에서 import 하시면 됩니다.

로그했을 떄 사진은 아래처럼 나옵니다. 참고하세요.

<img width="1745" height="412" alt="image" src="https://github.com/user-attachments/assets/0eda06f5-0c7c-4154-a745-c36b95d4366a" />