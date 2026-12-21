# Google Python Style Guide

원문을 4개 장, 40개 문서로 나눴습니다. 아래 목차에서 각 문서의 주제를 한국어로 확인할 수 있습니다.

- 처음부터 읽을 때는 1장에서 시작해 각 문서 끝의 **다음** 링크를 따라가세요.
- 특정 규칙을 찾을 때는 표에서 관련 문서를 열고, 본문에 연결된 예외와 예제를 확인하세요.
- 원문에 2.15와 3.9는 없습니다. 2.14 다음은 2.16, 3.8 다음은 3.10입니다.

## [1 Background](01-background/README.md)

가이드의 목적과 Vim 설정, Black·Pyink를 이용한 코드 서식을 소개합니다.

## 2 Python Language Rules

Python의 언어 기능을 언제 사용하고 어떤 경우에 피할지 설명합니다. 대부분의 소단원은 `Decision`에 적용 기준과 예외를 정리합니다.

| 소단원 | 설명 |
| --- | --- |
| [2.1 Lint](02-python-language-rules/01-lint.md) | `pylint` 실행, 경고별 비활성화 사유 기록, 사용하지 않는 인수 처리 |
| [2.2 Imports](02-python-language-rules/02-imports.md) | 모듈을 가져오는 방법, 별칭 선택, 타입 검사에 필요한 예외 |
| [2.3 Packages](02-python-language-rules/03-packages.md) | 전체 패키지 경로를 사용해 같은 이름의 모듈을 구분하는 방법 |
| [2.4 Exceptions](02-python-language-rules/04-exceptions.md) | 예외 선택, `assert`의 용도, 예외를 잡는 범위와 `finally`를 이용한 정리 |
| [2.5 Mutable Global State](02-python-language-rules/05-mutable-global-state.md) | 변경 가능한 전역 상태의 사용을 제한하고 외부 접근을 관리하는 방법 |
| [2.6 Nested/Local/Inner Classes and Functions](02-python-language-rules/06-nested-classes-and-functions.md) | 지역 변수를 참조하는 중첩 함수와 클래스를 정의할 수 있는 조건 |
| [2.7 Comprehensions & Generator Expressions](02-python-language-rules/07-comprehensions-and-generator-expressions.md) | 컴프리헨션과 제너레이터 표현식에서 반복문과 필터를 단순하게 유지하는 기준 |
| [2.8 Default Iterators and Operators](02-python-language-rules/08-default-iterators-and-operators.md) | 내장 반복자와 연산자를 사용하는 방법과 순회 중 컨테이너 변경 시 주의점 |
| [2.9 Generators](02-python-language-rules/09-generators.md) | 제너레이터의 지연 평가, `Yields` 문서화, 사용한 자원 정리 |
| [2.10 Lambda Functions](02-python-language-rules/10-lambda-functions.md) | 람다를 일반 함수나 `operator` 모듈의 함수로 바꾸는 기준 |
| [2.11 Conditional Expressions](02-python-language-rules/11-conditional-expressions.md) | 조건 표현식과 여러 줄의 `if` 문을 선택하는 기준 |
| [2.12 Default Argument Values](02-python-language-rules/12-default-argument-values.md) | 변경 가능한 기본값이 여러 호출에 걸쳐 공유되는 문제와 방지법 |
| [2.13 Properties](02-python-language-rules/13-properties.md) | 속성 접근에 `@property`를 사용할 때의 비용과 동작 기준 |
| [2.14 True/False Evaluations](02-python-language-rules/14-true-false-evaluations.md) | 빈 컬렉션, `None`, 불리언, 정수, NumPy 배열의 참·거짓 판정 |
| [2.16 Lexical Scoping](02-python-language-rules/16-lexical-scoping.md) | 중첩 함수가 바깥 범위의 이름을 찾는 방식과 예상치 못한 변수 참조 |
| [2.17 Function and Method Decorators](02-python-language-rules/17-function-and-method-decorators.md) | 데코레이터의 적용 시점, 외부 의존성, 테스트, `staticmethod`와 `classmethod`의 사용 조건 |
| [2.18 Threading](02-python-language-rules/18-threading.md) | 내장 타입의 원자성에 의존하지 않고 큐와 잠금으로 스레드를 동기화하는 방법 |
| [2.19 Power Features](02-python-language-rules/19-power-features.md) | 메타클래스와 동적 상속 등 고급 기능의 유지보수 비용과 표준 라이브러리 사용 범위 |
| [2.20 Modern Python: from `__future__` imports](02-python-language-rules/20-future-imports.md) | 지원하는 Python 버전에 따라 `from __future__ import`를 추가하거나 제거하는 기준 |
| [2.21 Type Annotated Code](02-python-language-rules/21-type-annotated-code.md) | 공개 API에 타입을 명시하고 빌드에 정적 타입 검사를 도입하는 기준 |

## 3 Python Style Rules

코드 서식, 주석과 문서화, 이름 짓기, 실행 진입점, 타입 표기 방법을 예제로 설명합니다.

| 소단원 | 설명 |
| --- | --- |
| [3.1 Semicolons](03-python-style-rules/01-semicolons.md) | 줄 끝과 여러 문장 사이의 세미콜론 사용 규칙 |
| [3.2 Line length](03-python-style-rules/02-line-length.md) | 한 줄 80자 제한과 예외, 긴 표현식과 문자열을 나누는 방법 |
| [3.3 Parentheses](03-python-style-rules/03-parentheses.md) | 튜플, 반환문, 조건문, 줄바꿈에서 괄호를 사용하는 기준 |
| [3.4 Indentation](03-python-style-rules/04-indentation.md) | 공백 4칸 들여쓰기, 여러 줄에 걸친 인수 정렬, 마지막 쉼표 사용 기준 |
| [3.5 Blank Lines](03-python-style-rules/05-blank-lines.md) | 함수, 클래스, 메서드와 독스트링 사이에 두는 빈 줄의 수 |
| [3.6 Whitespace](03-python-style-rules/06-whitespace.md) | 괄호, 구분 기호, 연산자, 기본 인수와 타입 표기 주변의 공백 |
| [3.7 Shebang Line](03-python-style-rules/07-shebang-line.md) | 직접 실행하는 Python 파일의 첫 줄에 인터프리터 경로를 지정하는 방법 |
| [3.8 Comments and Docstrings](03-python-style-rules/08-comments-and-docstrings.md) | 모듈·클래스·함수의 독스트링과 주석 작성법, `Args`, `Returns`, `Yields`, `Raises`의 용도 |
| [3.10 Strings](03-python-style-rules/10-strings.md) | 문자열 생성과 결합, 로깅 인수 전달, 오류 메시지 작성법 |
| [3.11 Files, Sockets, and similar Stateful Resources](03-python-style-rules/11-files-and-resources.md) | 파일과 소켓의 수명을 관리하고 `with`와 `contextlib.closing`으로 닫는 방법 |
| [3.12 TODO Comments](03-python-style-rules/12-todo-comments.md) | `TODO`에 관련 이슈와 작업 내용, 해결 시점을 기록하는 방법 |
| [3.13 Imports formatting](03-python-style-rules/13-imports-formatting.md) | 파일 상단의 `import` 문 배치, 패키지별 그룹 구분과 정렬 순서 |
| [3.14 Statements](03-python-style-rules/14-statements.md) | 한 줄에 문장 하나를 쓰는 원칙과 간단한 조건문에 허용되는 예외 |
| [3.15 Getters and Setters](03-python-style-rules/15-getters-and-setters.md) | 연산 비용과 상태 변화에 따라 공개 속성, 프로퍼티, 접근 메서드를 선택하는 기준 |
| [3.16 Naming](03-python-style-rules/16-naming.md) | 패키지, 모듈, 클래스, 함수, 상수, 테스트와 파일의 명명 규칙 |
| [3.17 Main](03-python-style-rules/17-main.md) | `main()`과 `__name__` 검사로 모듈을 가져올 때 실행되는 코드를 제어하는 방법 |
| [3.18 Function length](03-python-style-rules/18-function-length.md) | 함수의 책임과 길이를 살펴 분리할 시점을 판단하는 기준 |
| [3.19 Type Annotations](03-python-style-rules/19-type-annotations.md) | 타입 표기와 줄바꿈, `None`, 별칭, 제네릭, 타입 변수, 조건부 `import`와 순환 의존성 |

## [4 Parting Words](04-parting-words/README.md)

기존 코드의 관례를 존중하면서 스타일 가이드와 일관성을 유지하는 기준을 설명합니다.

---

[통합본](google-style-guide.md) · [원본 HTML](google-style-guide.html) · [Google Python Style Guide 웹사이트](https://google.github.io/styleguide/pyguide.html)
