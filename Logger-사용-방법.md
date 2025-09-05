```ts
// 필요한 imports
import { LoggerService } from '@nestjs/common';
import { WINSTON_MODULE_NEST_PROVIDER } from 'nest-winston';

// 생성자에서 주입 시 아래와 같이 사용
constructor(@Inject(WINSTON_MODULE_NEST_PROVIDER) private readonly logger: LoggerService) {}
```

### Logger 주입 변경

`LoggerService`에 맞추어 Wrapping된 객체를 사용하도록 합니다.
Inject Key에 이전의 `import { WINSTON_MODULE_PROVIDER } from 'nest-winston';` 를 사용하지 않도록 주의해주세요.

### How To Use Logger

```ts
this.logger.log('LOG MESSAGE');
this.logger.warn('WARN MESSAGE');
this.logger.error('ERROR MESSAGE');
this.logger.debug?.('DEBUG MESSAGE');
this.logger.verbose?.('VERBOSE MESSAGE');
```

#### 주의사항

`LoggerService`에는 `debug`와 `verbose`가 Optional로 정의되어 있어서, 사용 시에 Optional Chaining (`?.`) 을 사용하여야 합니다.

### Console Transport 시 사진

<img width="697" alt="image" src="https://github.com/user-attachments/assets/f2f9547e-9832-44f7-b73b-9b8003243e0c" />
