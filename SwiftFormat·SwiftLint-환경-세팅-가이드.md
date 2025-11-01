네, 여기 있습니다.

아래 내용을 복사하여 `.md` 파일에 붙여넣기 하시면 됩니다.

````markdown
# 프로젝트 코드 스타일 가이드 (SwiftFormat & SwiftLint)

## ✅ 목적

- **SwiftFormat**: 커밋 전에 자동으로 코드 스타일을 통일합니다.
- **SwiftLint**: 잠재적인 코드 스멜과 스타일 위반을 사전에 감지합니다.

이 도구들은 커밋 전에 자동 실행되도록 `.lefthook.yml`에 연결되어 있으며, 설정 파일은 프로젝트 루트에 함께 포함되어 있습니다.

---

## 📦 1. 의존성 설치 (최초 1회)

터미널에서 다음 명령어를 실행하세요:

```sh
make setup
````

이 명령어는 다음 작업을 자동으로 수행합니다:

  - `scripts/*.sh` 실행 권한 부여
  - `lefthook` 설치 및 Git 훅 연동
  - 커밋 메시지 템플릿 적용
  - `.swiftformat`, `.swiftlint.yml` 설정 적용 준비

-----

## 🧪 2. 설치 확인

다음 명령어로 정상 설치 여부를 확인할 수 있습니다.

```sh
which swiftformat
# /opt/homebrew/bin/swiftformat (또는 비슷한 경로)

which swiftlint
# /opt/homebrew/bin/swiftlint
```

만약 설치되어 있지 않다면 `Homebrew`를 통해 직접 설치합니다:

```sh
brew install swiftformat swiftlint
```

-----

## 🧹 3. SwiftFormat: 코드 스타일 자동 정리

### 자동 실행 (Pre-commit 훅)

`git commit` 시 `lefthook`에 의해 `swiftformat .` 명령이 자동으로 실행됩니다.

### 주요 포맷 규칙 (`.swiftformat`)

  - 4칸 들여쓰기 (`--indent 4`)
  - 개행은 LF로 통일 (`--linebreaks lf`)
  - 불필요한 `self.` 생략 (`--self remove`)
  - `@testable import`는 항상 맨 아래로 정렬 (`--importgrouping testable-bottom`)

### 수동 실행

필요시 다음 명령어로 프로젝트 전체 포맷을 수동으로 정리할 수 있습니다.

```sh
swiftformat .
```

-----

## 🧭 4. SwiftLint: 코드 린트 검사

### 실행 시점 (수동)

현재 `SwiftLint`는 pre-commit 훅에 연결되어 있지 않습니다.
CI 연동 또는 개발자가 직접 수동으로 실행합니다. (Xcode에 연동되어 있다면 저장 시 자동 린팅)

> 💡 SwiftLint 설정이 어렵다면 [이 글](https://www.google.com/search?q=https://github.com/orgs/DeveloperAcademy-POSTECH/discussions/93)을 참고하세요.

### 주요 룰 설정 (`.swiftlint.yml`)

  - **비활성화 규칙**: 강제 캐스팅 (`force_cast`), 강제 언래핑 (`force_unwrapping`), 한 줄당 코드 길이 제한 (`line_length`) 등
  - **활성화 (Opt-in) 규칙**:
      - `sorted_imports`: import 순서 자동 정렬
      - `indentation_width`: 4칸 들여쓰기 고정
  - **예외 폴더**: `.vscode`, `Pods/`, `.build/`, `.git` 등

### 수동 검사

터미널에서 다음 명령어로 린트 검사를 실행할 수 있습니다.

```sh
swiftlint
```

-----

## ⚠️ 5. 주요 문제 해결 (FAQ)

| 증상 | 원인 및 해결 방법 |
| :--- | :--- |
| 커밋이 중단되고 파일이 수정됨 | `swiftformat`이 자동 적용된 것입니다. <br> → 수정된 파일을 `git add` 후 다시 커밋하세요. |
| SwiftLint 관련 오류 출력 | `swiftlint` 수동 실행 → 어떤 규칙에 위배되었는지 확인 후 수정하세요. |
| `swiftformat: command not found` | SwiftFormat이 설치되지 않았습니다. <br> → `brew install swiftformat` 실행 후 다시 시도하세요. |
| `make setup` 중 `lefthook: command not found` | lefthook이 설치되지 않았습니다. <br> → `brew install lefthook` 실행 후 다시 시도하세요. |

-----

## 📚 요약

| 도구 | 역할 | 실행 시점 | 설정 파일 |
| :--- | :--- | :--- | :--- |
| **SwiftFormat** | 코드 포맷 정리 | git commit 전 자동 실행 | `.swiftformat` |
| **SwiftLint** | 코드 규칙 검사 | 수동 실행 (또는 CI) | `.swiftlint.yml` |

-----

## 📘 참고 자료

  - [SwiftFormat 공식 문서](https://github.com/nicklockwood/SwiftFormat)
  - [SwiftLint 공식 문서](https://github.com/realm/SwiftLint)
  - 현재 `.swiftformat`, `.swiftlint.yml` 파일은 프로젝트 루트에 커밋되어 있습니다.

<!-- end list -->

```
```