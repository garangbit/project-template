# project-template

새로운 소프트웨어 프로젝트의 초기 구성에 사용하는 공통 템플릿입니다.

Git을 기본으로 사용하며 프로젝트에 필요한 설정을 선택하여 조합할 수 있습니다. Codex, Claude Code, Antigravity 등 AI 코딩 도구를 활용한 작업을 고려하여 구성했습니다.

## 구성

| 디렉터리 | 설명 |
|---|---|
| `templates/base/` | 모든 프로젝트에 적용하는 공통 설정 |
| `templates/github/` | GitHub 사용 시 추가하는 설정과 작성 양식 |
| `templates/local/` | 선택적으로 적용하는 개인 작업 지침 |
| `templates/node/` | JavaScript 및 Node.js 프로젝트에 추가하는 작업 지침 |

저장소 최상단의 파일은 이 프로젝트 자체를 관리하기 위한 설정입니다. 새로운 프로젝트를 구성할 때는 `templates/` 아래의 파일을 사용합니다.

## 사용 방법

### 1. 프로젝트 초기화

프로젝트에 필요한 개발 환경과 기술을 선택하여 초기화합니다. 이미 초기화된 프로젝트가 있다면 해당 프로젝트에 공통 설정을 적용할 수 있습니다.

기술별 초기화 방법은 [기술별 구성](#기술별-구성)을 참조합니다.

### 2. 기본 구성

- `templates/base/`의 내용을 대상 프로젝트 루트에 적용합니다.
- 파일 이름의 `.template` 접미사를 제거합니다.
- 기존 파일이 있으면 내용을 보존하고 누락된 공통 설정을 추가합니다.
- 기존 설정과 공통 설정이 충돌하면 적용할 내용을 확인합니다.
- `README.md`에 프로젝트 이름, 소개, 실행 및 테스트 방법을 작성합니다.
- 커밋 메시지 언어를 선택합니다. 기본값은 한국어이며 영어를 선택하면 관련 작성 지침도 함께 변경합니다.

#### 프로젝트 문서

`docs/`는 프로젝트의 구조, 설계 결정, 제약 등을 기록하고 관리하는 디렉터리입니다.

| 경로 | 용도 |
|---|---|
| `docs/README.md` | 프로젝트 문서의 구성과 관리 원칙 |
| `docs/known-issues/` | 알려진 문제와 수용한 제약, 판단 근거 및 재검토 조건 |

프로젝트에 필요한 문서는 `docs/` 아래에 추가하고 `docs/README.md`의 목록을 갱신합니다.

### 3. GitHub 설정

GitHub를 사용하는 경우에만 적용합니다.

- `templates/github/.github/`를 대상 프로젝트 루트에 적용합니다.
- `templates/github/AGENTS.md.template`의 내용을 대상 프로젝트의 `AGENTS.md` 끝에 추가합니다.
- GitHub 작성 언어는 커밋 메시지 언어와 동일하게 적용합니다.

### 4. 개인 지침

개인 지침은 기본적으로 생성하며 필요하지 않으면 생략할 수 있습니다.

- `templates/local/AGENTS.md.template`을 대상 프로젝트의 `.local/AGENTS.md`로 복사합니다.
- 기존 개인 지침이 있으면 보존합니다.
- 개인 지침은 Git 추적 대상에서 제외됩니다.

### 5. Git 초기화

대상 프로젝트에 Git 저장소가 없는 경우 기본 브랜치를 `main`으로 초기화합니다.

    git init -b main

## 기술별 구성

### Java

IntelliJ IDEA를 사용하여 일반 Java 또는 Spring Boot 프로젝트로 초기화합니다.

#### 기본 설정

| 항목 | 설정 |
|---|---|
| 프로젝트 구성 | 일반 Java 또는 Spring Boot |
| Java 버전 | 25 |
| JDK 배포판 | 사용자 자율 |
| 빌드 도구 | Gradle |
| Gradle DSL | 초기화 도구의 설정 |
| Gradle 버전 | 초기화 도구의 설정 |
| Gradle Wrapper | 기본 사용 |
| Java Toolchain | 25 |

#### 프로젝트 초기화

- 일반 Java와 Spring Boot 중 사용할 구성을 선택합니다.
- 프로젝트 이름을 지정합니다.
- JDK 25를 준비하고 빌드 도구로 Gradle을 선택합니다.
- 일반 Java는 IntelliJ IDEA의 Java 프로젝트 생성 기능을 사용합니다.
- Spring Boot는 IntelliJ IDEA의 Spring Boot 프로젝트 생성 기능을 사용합니다.
- Group ID, Artifact ID, 기본 패키지명, 프로젝트 버전 및 디렉터리 구조는 초기화 도구의 설정을 따릅니다.

#### Gradle 설정

- Gradle DSL은 초기화 도구의 설정을 따르며 Kotlin DSL과 Groovy DSL을 모두 지원합니다.
- Gradle 버전은 초기화 도구의 설정을 따릅니다.
- Java 25 Toolchain을 지원하는 Gradle 버전인지 확인합니다.
- Spring Boot를 사용하는 경우 해당 Spring Boot 버전과의 호환성도 확인합니다.
- 기존 프로젝트의 Gradle 버전을 임의로 변경하지 않습니다.

#### Gradle Wrapper

Gradle Wrapper를 기본으로 사용하며 초기화 도구가 생성한 다음 파일을 Git으로 관리합니다.

- `gradlew`
- `gradlew.bat`
- `gradle/wrapper/gradle-wrapper.jar`
- `gradle/wrapper/gradle-wrapper.properties`

빌드 및 테스트에는 프로젝트의 Gradle Wrapper를 사용합니다.

| 작업 | macOS 및 Linux | Windows PowerShell |
|---|---|---|
| 빌드 | `./gradlew build` | `.\gradlew.bat build` |
| 테스트 | `./gradlew test` | `.\gradlew.bat test` |

기존 프로젝트에 Gradle Wrapper가 없는 경우 임의로 생성하지 않습니다.

#### Java Toolchain

빌드 설정에 다음과 같이 Java Toolchain을 지정합니다.

```
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

- JDK 배포판을 지정하지 않습니다.
- JDK 자동 다운로드를 위한 설정을 추가하지 않습니다.
- 별도의 Java 버전 관리 파일을 생성하지 않습니다.
- 컴파일 대상 버전 및 문자 인코딩은 별도로 설정하지 않습니다.

#### 공통 설정 적용

- `.editorconfig`는 공통 설정을 그대로 사용합니다.
- 초기화 도구가 생성한 `.gitignore`를 보존하고 누락된 공통 설정을 추가합니다.
- `README.md`의 실행 항목에 JDK 요구 버전과 실행 방법을 작성합니다.
- `README.md`의 테스트 항목에 테스트 방법을 작성합니다.
- 실행 및 테스트 방법은 실제 프로젝트에서 사용할 수 있는 내용을 기준으로 작성합니다.

### JavaScript 및 Node.js

Node.js를 실행 환경 또는 개발·빌드·테스트 환경으로 사용하는 프로젝트에 적용합니다. 원하는 도구와 방식으로 프로젝트를 초기화하고 기존 설정을 보존하면서 필요한 항목을 구성합니다.

#### 기본 설정

| 항목 | 설정 |
|---|---|
| 언어 | TypeScript 기본, JavaScript 선택 |
| 프로젝트 구조 | 단일 패키지 기본, 모노레포 선택 |
| Node.js | 프로젝트 구성 시점의 최신 LTS |
| 패키지 관리자 | npm |
| 모듈 시스템 | ESM |
| 패키지 공개 | 비공개 기본 |

#### Node.js 및 npm

- 프로젝트 구성 시점의 최신 Node.js LTS를 기본으로 사용하고 호환성에 따라 다른 지원 중인 LTS를 선택할 수 있습니다.
- `package.json`의 `engines.node`에 사용할 메이저 버전을 `<major>.x` 형식으로 지정합니다. 필요한 경우 버전 범위를 조정합니다.
- Node.js에 포함된 npm을 사용하며 특정 버전 관리 도구나 별도의 버전 강제 설정을 요구하지 않습니다.
- 동일한 프로젝트에서 패키지 관리자를 혼용하지 않습니다.
- `.npmrc`는 프로젝트 공통 설정이 필요한 경우에만 구성합니다.

#### 패키지 및 의존성

- 패키지 이름은 `kebab-case`를 권장합니다. 버전은 초기화 도구의 설정을 따르고 라이선스는 프로젝트의 목적에 맞게 확인합니다.
- 신규 프로젝트는 `package.json`에 `"private": true`와 `"type": "module"`을 기본으로 지정합니다. 패키지 배포나 CommonJS 사용이 필요한 경우 조정합니다.
- `main`, `exports`, `bin`, `types` 등의 진입점 설정은 필요한 경우에만 추가합니다.
- 실행에 필요한 의존성은 `dependencies`, 개발·빌드·테스트에만 필요한 의존성은 `devDependencies`에 선언합니다.
- 의존성 버전은 npm의 기본 지정 방식을 따르고 필요한 경우 개별 패키지의 버전을 별도로 지정합니다.
- npm이 생성한 루트 `package-lock.json`을 Git으로 관리합니다.

| 상황 | 명령 |
|---|---|
| 신규 프로젝트의 최초 설치 및 의존성 변경 | `npm install` |
| Lockfile이 있는 저장소 복제 후 최초 설치 및 CI | `npm ci` |

기존 의존성이 정상적으로 동작하면 불필요하게 재설치하지 않습니다. 의존성이나 Lockfile에 문제가 있으면 원인을 먼저 확인합니다.

#### 프로젝트 구조

- 일반적인 소스 코드는 `src/`, 테스트는 `test/`, 보조 스크립트는 `scripts/`를 권장합니다.
- 초기화 도구와 프레임워크에서 제공하는 구조를 우선하며 사용하지 않는 디렉터리는 미리 생성하지 않습니다.
- 모노레포는 npm workspaces를 활용하고 애플리케이션은 `apps/`, 내부 라이브러리는 `packages/` 아래에 배치하는 것을 권장합니다.
- 각 워크스페이스는 자체 `package.json`을 사용하며 내부 패키지는 의존성에 선언하고 패키지 이름으로 참조합니다.
- 모노레포의 공통 개발 도구와 Lockfile은 루트에서 관리합니다.

#### TypeScript

- TypeScript를 사용하는 경우 개발 도구와 호환되는 최신 안정 버전을 프로젝트의 개발 의존성으로 설치합니다.
- 초기화 도구의 설정을 활용하고 필요한 경우 `tsc --init`으로 설정을 생성합니다.
- `tsconfig.json` 하나를 기본으로 사용하고 실행 환경이나 검사 대상에 따라 설정을 분리합니다. 공통 설정이 필요하면 `extends`를 활용합니다.
- 일반 Node.js 프로젝트에서는 `NodeNext` 모듈 설정을 권장합니다. 번들러를 사용하는 경우 해당 도구의 권장 설정을 따릅니다.
- `target`, `lib`, `types`는 실행 환경에 맞게 구성하고 필요한 경우 Node.js 메이저 버전에 맞는 `@types/node`를 개발 의존성으로 설치합니다.
- 엄격 모드와 신규 ESM 프로젝트의 `verbatimModuleSyntax` 활성화를 권장합니다. 추가 검사 옵션은 필요에 따라 선택합니다.
- Node.js 직접 실행, `tsc` 컴파일, 번들러 및 프레임워크 활용 등 프로젝트에 적합한 실행 방식을 선택합니다.
- 타입 검사만 수행할 때는 `noEmit: true`를 사용합니다. `tsc`로 JavaScript를 생성할 때는 `dist/` 출력과 `noEmitOnError: true`를 권장합니다.
- 패키지 내부에서는 상대 경로를 기본으로 사용합니다. 경로 별칭이 필요한 경우 실행 환경의 모듈 해석 방식과 일치하도록 구성합니다.

#### 코드 품질 및 테스트

- 린터와 포매터 사용을 권장하며 초기화 도구의 설정과 선택한 도구의 권장 규칙을 활용합니다.
- ESLint, Prettier, Biome 등 프로젝트에 적합한 도구를 선택하고 중복되거나 충돌하는 규칙을 피합니다.
- 공통 `.editorconfig`와 포매터 설정의 일관성을 유지하고 세부 코드 스타일은 프로젝트에서 결정합니다.
- 일반 Node.js 프로젝트에서는 `node:test`를 우선 고려하고 Vite 기반 프로젝트에서는 Vitest 등을 활용할 수 있습니다.
- 테스트 파일 이름은 `<name>.test.<extension>` 형식을 권장합니다. 프로젝트에 따라 소스 파일과 같은 위치에 테스트를 배치할 수 있습니다.
- 테스트 유형별 분리, Watch 모드 및 커버리지 측정은 필요한 경우 구성합니다.

#### 실행 및 검증 명령

프로젝트에 필요한 명령만 `package.json`의 `scripts`에 구성합니다. 초기화 도구가 제공하는 기존 명령을 존중하며 다음 이름과 역할을 권장합니다.

| 명령 | 용도 | 소스 자동 수정 |
|---|---|---|
| `npm run dev` | 개발 환경 실행 | 없음 |
| `npm start` | 애플리케이션 실행 | 없음 |
| `npm run build` | 빌드 결과물 생성 | 없음 |
| `npm run preview` | 빌드 결과물 로컬 미리보기 | 없음 |
| `npm run lint` | 린트 검사 | 없음 |
| `npm run lint:fix` | 린트 오류 자동 수정 | 있음 |
| `npm run format` | 코드 포맷 적용 | 있음 |
| `npm run format:check` | 코드 포맷 검사 | 없음 |
| `npm run typecheck` | 타입 검사 | 없음 |
| `npm test` | 테스트 단발성 실행 | 없음 |
| `npm run test:watch` | 테스트 변경 감지 및 재실행 | 없음 |
| `npm run test:coverage` | 테스트 커버리지 측정 | 없음 |
| `npm run check` | 프로젝트 통합 검증 | 없음 |

- 프로젝트에 설치한 도구와 Node.js 내장 기능을 활용하고 운영체제 독립성을 고려합니다.
- 검사 명령과 자동 수정 명령을 구분합니다. 검사 과정에서 필요한 생성물과 캐시는 만들어질 수 있습니다.
- 여러 검증 작업을 통합할 필요가 있으면 `npm run check`를 제공합니다. 린트, 포맷 검사, 타입 검사, 테스트 및 프로젝트 고유 검사를 포함하고 필요한 경우 빌드와 결과물 검증을 추가합니다.
- 검증 명령은 작업 간 의존성을 고려하여 `&&`를 통한 순차 실행을 우선합니다. 실패 시 후속 작업을 중단하고 실패 종료 코드를 유지합니다.
- 통합 검증에 의존성 설치, 소스 코드 자동 수정 및 지속적으로 실행되는 명령을 포함하지 않습니다.
- 로컬과 CI에서 동일한 검증 명령을 활용하는 것을 권장합니다.

#### 환경 변수

- 일반 Node.js 프로젝트에서는 내장 환경 변수 기능을 우선 활용하고 프레임워크를 사용하는 경우 해당 도구의 환경 변수 처리 방식을 따릅니다.
- 환경 변수 설정 안내가 필요한 경우 `.env.example`을 제공하고 Git으로 관리합니다.
- 실제 환경 변수 파일은 Git 추적에서 제외합니다. 예제 파일과 클라이언트 코드에 민감한 정보를 포함하지 않습니다.
- 필요한 환경 변수의 용도, 필수 여부 및 설정 방법을 안내합니다.

#### 공통 설정 적용

- `.editorconfig`와 `.gitattributes`는 공통 설정을 그대로 사용합니다.
- 초기화 도구가 생성한 `.gitignore`를 보존하고 누락된 공통 설정과 `node_modules/` 제외 규칙을 추가합니다.
- 빌드 결과물, TypeScript 빌드 정보, 커버리지, 프레임워크 생성물 및 캐시는 실제 구성에 따라 Git 추적에서 제외합니다.
- `templates/node/AGENTS.md.template`의 내용을 대상 프로젝트의 `AGENTS.md` 끝에 추가합니다.
- `README.md`의 실행 항목에 Node.js 요구 버전, 의존성 설치 및 실행 방법을 작성합니다.
- `README.md`의 테스트 항목에 실제 프로젝트에서 사용할 수 있는 테스트 및 검증 방법을 작성합니다.

## AI를 활용한 프로젝트 생성

AI 코딩 도구에 이 문서를 읽고 필요한 설정을 조합하도록 요청할 수 있습니다.

### 기본 프로젝트

> 이 저장소의 README.md와 templates 디렉터리를 참고하여 새로운 프로젝트를 구성해줘. 프로젝트 이름은 my-project이고 GitHub를 사용할 예정이야. 커밋 메시지는 한국어로 작성하고 기본 개인 지침도 포함해줘.

### Java 프로젝트

> IntelliJ IDEA에서 초기화한 Java 프로젝트에 이 저장소의 README.md와 templates 디렉터리를 참고하여 공통 설정을 적용해줘. 기존 프로젝트 설정을 보존하고 Java 및 Gradle 설정도 확인해줘. GitHub 설정과 기본 개인 지침도 포함해줘.
