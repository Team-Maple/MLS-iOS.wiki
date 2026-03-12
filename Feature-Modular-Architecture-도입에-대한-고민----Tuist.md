# Feature Modular Architecture에 맞게 수정!

### 현재는 Clean Architecture 구조
Presentation → Domain → Data 형태로 나뉘고 각 Feature가 공통 Domain 모듈을 사용

### 현재의 문제점?
• Domain이 점점 비대<br>
• 각 Feature간의 결합도 증가<br>
• Feature가 Domain에 의존

제일 심각한 문제는 모든 UseCase가 하나의 Domain 모듈에 모여서 Domain이 여러 Feature의 의존성을 죄다 가지고있음..

### 개선 방향
각 Feature 내부를 각각 독립적인 Clean Architecture 구조로 변경

### 현재 구조

```
App

Presentation
 ├ DictionaryFeature
 ├ BookmarkFeature
 ├ AuthFeature
 └ MyPageFeature

Domain
 ├ DictionaryUseCase
 ├ BookmarkUseCase
 ├ AuthUseCase
 └ MyPageUseCase

Data
 ├ Repository
 ├ Network
 └ Storage
```

### 수정된 구조

```
App

Features
 └ Dictionary
     ├ Presentation
     ├ Domain
     ├ Data
     └ Interface

Shared
 ├ Core
 │   └ DIContainer
 │
 ├ Network
 │   ├ Network
 │   ├ Interceptor
 │   └ Endpoint
 │
 ├ Storage
 │   ├ Keychain
 │   └ UserDefaultsStorage
 │
 └ DesignSystem
```

### Shared 모듈의 역할
Shared에는 여러 Feature에서 공통으로 사용하는 기능만 포함

```
Shared
 ├ Core
 ├ Network
 ├ Storage
 └ DesignSystem
```
### 결론적으로
• 각 Feature는 독립적인 모듈<br>
• 각 Feature 마다 Clean Architecture 구조가 유지<br>
• Feature 간 직접 의존이 제거(완벽하게 가능한가? 그렇다면 지금은..?)<br>
• Shared는 공통 역할만


# Tuist 도입 검토 정리

### Tuist의 역할과 필요성
• .xcodeproj 파일 자동 생성<br>
• 모듈 의존성 관리<br>
• 모듈 생성 자동화(scaffold)<br>
• 프로젝트 설정 코드화<br>
• 충돌 감소

하지만 학습 비용 좀 필요할듯..

• Tuist 자체에 대한 이해<br>
• 기존 프로젝트를 Tuist 구조로 변환<br>
• 개발 흐름 변화

### 결론적으로
현재는 프로젝트가 이미 시작된 상태 + Feature Modular Architecture 도입 및 구조 정리 + 둘다 Tuist 경험없음<br>
-> 현재 시점에서 도입이 불가능한 것은 아니지만 반드시 필요한 건 아닌 것 같음
<br><br>
모듈 수가 더 증가하여 볼륨이 커지고 모듈 의존성 관리가 너무 힘들어지면 도입하는게 좋겠다 ㅎ