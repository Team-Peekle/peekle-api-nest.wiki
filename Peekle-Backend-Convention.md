# Issue 및 Pull Request의 지정된 Convention의 준수

- 아래 기준에 따라 적절한 Prefix/Tag를 지정하여 주세요.

| Type | Icon | Description | Example |
| :--- | :---: | :--- | :--- |
| **Chore** | 🛠️ | 개발 환경 설정, 의존성 설치 등 기능과 직접적인 관련이 없는 작업입니다. | `-` 패키지 업데이트<br>`-` CI/CD 설정 |
| **Feature** | ✨ | 새로운 기능을 추가하는 작업입니다. | `-` 회원가입 기능<br>`-` 다크모드 추가 |
| **Fix / Bug** | 🐛 | **Fix**: 잘못된 동작을 정상으로 수정<br>**Bug**: 예상치 못한 문제나 오류 발견 | `-` 로그인 버튼 클릭 시 오류 수정<br>`-` 특정 상황에서 앱이 종료되는 현상 발견 |
| **Refactor** | 🧹 | 사용자 경험은 동일하지만, 내부 코드 구조 또는 품질을 개선하는 작업입니다. | `-` 컴포-넌트 분리<br>`-` 로직 최적화 |
| **Test** | ✅ | 테스트 코드를 작성하거나 수정하는 작업입니다. | `-` 유닛 테스트 추가<br>`-` 통합 테스트 수정 |
| **Docs** | 📝 | 문서화 관련 작업입니다. | `-` README.md 업데이트<br>`-` API 문서 수정 |


# Commit Convention

- `gitmoji`를 이용해서 Commit을 남겨주세요.
- Emoji는 `gitmohi` 기본 설정에 따라서 적절하게 붙여주시면 됩니다.

### 예외사항

- `main`이나 `develop`을 향한 Commit은 PR을 통해서만 남겨져야 합니다.
- 해당 commit은 `gitmoji`의 형식이 아닌, PR 제목의 형식과 일치하여야 합니다.
  - PR에서 Squash Merge를 입력했을 때 표시되는 Commit title 그대로 사용하시면 됩니다.

# Project Architecture

Nest.js Framework에서 권장하는 방식을 사용합니다.

`src` 하위의 `module` 폴더에 각 `module`을 기능에 따라 구분하여 위치합니다.

각 `module` 폴더 안에는 `controller` `service` `dto` `exception` 등의 폴더가 위치합니다.
`*.module.ts` 파일을 제외하고, 해당 폴더 Root에 독단적으로 존재하는 파일이 없도록 유의하여 주세요.

## File Name Convention

각 파일의 용도에 따라 `이름.용도.ts`의 형식을 기본적으로 사용해주시면 됩니다.
`이름` 부분의 경우, kebab-case를 활용해서 지어주세요.

Controller의 경우 Versioning을 중간에 붙여서, `domain-name.v1.controller.ts`과 같이 되도록 합니다.
Version Neutral Controller의 경우에는 파일명에서 versioning을 생략합니다.

# Coding Style

## 변수 명명법

- type/interface/enum은 PascalCase로 지어주세요.
    - Props, Data, Params, Payload 등 접미어를 붙여, 의미를 명확하게 해주세요.
    - **enum 자체의 명칭은 PascalCase이지만, 내부 값은 CAPITAL_SNAKE_CASE를 사용합니다.**
- 전역으로 활용되는 매직 넘버(상수)는 모두 대문자로, CAPITAL_SNAKE_CASE로 지어주세요.
    - 파일 내부에서 사용하는 지역 상수는 일반 변수명으로 취급합니다. (camelCase 활용)
- 함수명 및 변수명은 (함수형 컴포넌트 제외) camelCase로 지어주세요.
- 코드를 처음 보는 사람이라도 각자가 수행하는 역할을 알 수 있도록, **간결하고 명확하게 지어주세요**.
- 줄임말은 허용하지 않습니다. (누구나 알아볼 수 있는 단축어만 사용해주세요. ex. Documentation → Docs)

## 환경변수 명명법

- CAPITAL_SNAKE_CASE 로 작성해주세요.
- 목적이나 서비스명 등을 접두어로 붙여서 충돌을 방지해주세요.
- 환경변수 중 key, token, password 등 민감한 값은 접미어로 `*_SECRET` 등을 붙여 명시해주세요.

## ESLint & Prettier

설정된 바에 따라서 Style을 통일하여 주세요.

## import 시 절대 경로 사용 및 순서

Prettier 설정 내에 지정된 바와 같은 순서를 지켜야 합니다.
`tsconfig.json`에 지정되어 있는 절대 경로 alias를 (ex. `@module` ) 통해서 표현할 수 있는 파일의 경우, 상대경로를 사용해서 import해서는 안됩니다.


## TODO 사용 방법

코드 작성 시에 추후에 해결할 부분은 TODO 주석을 통해 명시해두어야 합니다.
TODO는 `// TODO: 내용` 과 같이 작성하여야 합니댜.

`//` 후에 띄어쓰기 한칸 후 `TODO:`, `:` 후에 공백 한 칸을 두어야 합니다.
띄어쓰기에 유의하여 주세요.

ex. `//TODO: 나중에 해결` (X) `// TODO:나중에 해결` (X) `//TODO:나중에 해결` (X) `// TODO: 나중에 해결` (O) 

