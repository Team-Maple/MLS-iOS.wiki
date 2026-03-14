# MLS Micro Features 아키텍처 전환 계획

## 목차

- [1. 개요](#1-개요)
- [2. 핵심 설계 고민](#2-핵심-설계-고민)
- [3. 최종 아키텍처 설계](#3-최종-아키텍처-설계)
- [4. Feature 내부 구조](#4-feature-내부-구조)
- [5. 공통 모듈 설계](#5-공통-모듈-설계)
- [6. 코드 중복 관리 전략](#6-코드-중복-관리-전략)

---

## 1. 개요

### 1.1 배경 및 목표

현재 MLS 프로젝트는 Layered Architecture로 구성되어 있으며, 모든 Feature가 공통 Domain/Data 레이어에 의존하고 있습니다. 이로 인해 다음과 같은 문제가 발생하고 있습니다.

- Feature 변경 시 전체 프로젝트 리빌드 필요
- Feature별 독립 개발 및 테스트 어려움
- 빌드 시간 증가

**목표**: Micro Features 아키텍처로 전환하여 **완전한 Feature 독립성**을 확보합니다.

### 1.2 현재 구조 vs 목표 구조

**현재 (Layered Architecture)**:
```
MLS/
├── Domain (공유)
│   ├── DomainInterface ← 모든 Feature가 의존
│   └── Domain
├── Data (공유) ← 모든 Feature가 의존
└── Presentation
    ├── AuthFeature
    ├── DictionaryFeature
    ├── BookmarkFeature
    └── MyPageFeature

문제점:
- Domain 변경 → 모든 Feature 리빌드
- Data 변경 → 모든 Feature 리빌드
- Feature 독립 빌드 불가능
```

**목표 (Micro Features)**:
```
MLS-Workspace/
├── Shared/
│   ├── MLSCore          # Infrastructure만
│   ├── MLSNetwork       # Infrastructure만
│   └── MLSDesignSystem  # UI 컴포넌트
│
└── Features/ (완전 독립)
    ├── AuthFeature/
    │   ├── Domain/      # 자체 Domain
    │   ├── Data/        # 자체 Data
    │   └── Presentation/
    │
    ├── DictionaryFeature/
    │   ├── Domain/      # 자체 Domain
    │   ├── Data/        # 자체 Data
    │   └── Presentation/
    └── ...

개선점:
- Feature별 독립 빌드
- Feature별 독립 실행 (데모 앱)
- Feature 간 의존성 0
```

---

## 2. 핵심 설계 고민

### 2.1 문제의 시작: 공통 API를 어떻게 관리할 것인가?

Micro Features로 전환하면서 가장 큰 고민은 **여러 Feature에서 필요한 공통 Repository**를 어떻게 관리할 것인가였습니다.

**현실적인 문제**:
```
DictionaryFeature → BookmarkRepository 필요 (북마크 토글)
BookmarkFeature → BookmarkRepository 필요 (북마크 목록)
MyPageFeature → BookmarkRepository 필요 (내 북마크)

이런 공통 Repository를 어떻게 관리해야 할까?
```

이 질문에 답하기 위해 다양한 접근법을 검토했습니다.

---

### 2.2 고려한 접근법들

#### 접근법 1: Shared Repository (전통적 방식)

```
Shared/MLSRepository/
├── BookmarkRepository.swift
├── DictionaryRepository.swift
└── ProfileRepository.swift

모든 Feature → Shared/MLSRepository 의존
```

**장점**:
- 중복 코드 없음
- API 변경 시 한 곳만 수정

**치명적 단점**:
- Repository 변경 시 **모든 Feature 리빌드**
- Feature 독립 빌드 불가능
- **Micro Features의 핵심 목표 달성 불가**

**결론**: Feature 독립성을 포기해야 하므로 다른 방향을 검토했습니다.

---

#### 접근법 2: Feature별 완전 복제

```
DictionaryFeature/Data/Repository/
├── DictionaryRepositoryImpl.swift
└── BookmarkRepositoryImpl.swift     # 복제

BookmarkFeature/Data/Repository/
├── BookmarkRepositoryImpl.swift     # 복제
└── CollectionRepositoryImpl.swift

MyPageFeature/Data/Repository/
└── BookmarkRepositoryImpl.swift     # 복제
```

**장점**:
- **Feature 완전 독립** (핵심)
- Feature별 독립 빌드
- Feature 데모 앱 완벽 동작
- Shared 의존성 최소화

**단점**:
- 코드 중복
- API 변경 시 여러 Feature 수정 필요

**평가**: 유력 후보이나, 중복 관리가 관건입니다.

---

#### 접근법 3: Protocol Interface + Implementation Kit (하이브리드)

```
Shared/
├── MLSRepositoryInterface/        # Protocol만
│   └── BookmarkRepository.swift   # Protocol
│
└── MLSRepositoryKit/              # Default 구현 (선택)
    └── DefaultBookmarkRepository.swift

DictionaryFeature/Domain/
└── BookmarkRepository.swift       # Interface에서 import
```

**구조**:
- Protocol은 Shared (가벼움)
- 구현은 Kit 사용 or Feature별 자체 구현

**장점**:
- Interface는 가벼움 (Protocol만)
- 확장 시 Kit 활용 가능

**여기서 다시 한 번 고민이 생겼습니다.**

---

### 2.3 Shared Domain의 모순 발견

**질문**:
> "그런데 이러면 결국 MLSRepositoryInterface가 공용 도메인이 되는 거 아닌가?"

이것이 접근법 3의 근본적 문제였습니다.

#### 모순 분석:

```
┌─────────────────────────────────┐
│    DictionaryFeature            │
│                                 │
│  Domain/Repository/             │
│  └── BookmarkRepository.swift  │
│       ↑                         │
│       └─ import from Shared/    │  ← Domain이 Shared에 의존
│          MLSRepositoryInterface │
└─────────────────────────────────┘
```

**문제점**:
1. **Domain이 Shared에 의존** → Domain 독립성 상실
2. Shared Protocol 변경 시 → **모든 Feature Domain 리빌드**
3. Feature 데모 앱 실행 위해 → Shared 필요
4. 이러면 접근법 1과 **본질적으로 차이 없음**

#### Clean Architecture의 관점:

```
Clean Architecture의 핵심:
- Domain은 가장 안쪽 레이어
- Domain은 외부에 의존하면 안 됨
- Domain은 순수한 비즈니스 로직만

하지만:
Domain → Shared/MLSRepositoryInterface 의존
→ Domain의 순수성이 깨짐
```

#### Shared를 "Domain의 일부"로 인정하면?

**옵션**: Shared/MLSDomain으로 이름을 바꾸고, "Core Domain"으로 인정하는 방안을 고려했습니다.

**문제**:
- Shared Domain 변경 시 모든 Feature 영향
- Feature 독립 빌드 여전히 불가능
- **Micro Features의 "완전한 독립" 목표와 충돌**

**결론**: Protocol 공유는 곧 Domain 의존성 생성이므로 문제가 있다고 판단하였습니다.

---

#### 접근법 4-7 (추가 검토)

다른 방법들도 검토했습니다.

- **접근법 4**: Repository를 APIClient + Mapper로 분리 → 여전히 공유 의존성
- **접근법 5**: Repository Proxy Pattern → Factory 의존성 생성
- **접근법 6**: Code Generation (Sourcery) → 중복 해결에 유효하지만 접근법 자체는 아님
- **접근법 7**: Multi-Module Repository → 모듈 폭발, 오버엔지니어링

이들 모두 **근본적인 문제 해결에 실패**했습니다. Feature Domain의 독립성을 확보할 수 없었습니다.

---

### 2.4 최종 결론: 완전한 독립

**결정**:
- **접근법 2 (Feature별 완전 복제)를 선택**
- **Domain도 각 Feature가 소유**
- **코드 중복은 허용하되, 전략적으로 관리**

#### 왜 이 방향인가?

**1. Micro Features의 본질적 목표**:
```
"완전한 Feature 독립성"

이것이 핵심 목표라면:
- Domain도 독립이어야 함
- Protocol도 각 Feature 소유
- Shared는 Infrastructure만
```

**2. 관리 가능한 규모**:
- Feature 4개
- 공통 Repository 예상 5-10개
- 총 중복 파일 10-15개 정도
- 감당 가능한 수준

**3. 확장성**:
- Repository 20개 이상 되면?
- **그때 자동화 도입** (Sourcery)
- 점진적 전환 가능
- **YAGNI** (You Aren't Gonna Need It)

**4. Feature 독립성의 가치**:
```
코드 중복 10개 파일 < Feature 독립 빌드 가치

중복으로 인한 비용:
- 파일 10개 정도 (관리 가능)
- Find & Replace로 일괄 수정 가능

독립 빌드로 얻는 이익:
- 빌드 시간 40-50% 단축
- Feature별 독립 개발 가능
- Feature별 독립 테스트 가능
- 진정한 Micro Features 달성
```

---

## 3. 최종 아키텍처 설계

### 3.1 전체 구조

```
MLS-Workspace/
│
├── App/
│   └── MLS/                        # Main App
│       ├── Application/
│       ├── Coordinator/
│       └── Resources/
│
├── Features/
│   ├── AuthFeature/
│   │   ├── AuthFeature/            # Framework
│   │   ├── AuthFeatureTesting/     # Testing
│   │   └── AuthFeatureExample/     # Demo App
│   │
│   ├── DictionaryFeature/
│   │   ├── DictionaryFeature/
│   │   ├── DictionaryFeatureTesting/
│   │   └── DictionaryFeatureExample/
│   │
│   ├── BookmarkFeature/
│   │   ├── BookmarkFeature/
│   │   ├── BookmarkFeatureTesting/
│   │   └── BookmarkFeatureExample/
│   │
│   └── MyPageFeature/
│       ├── MyPageFeature/
│       ├── MyPageFeatureTesting/
│       └── MyPageFeatureExample/
│
└── Shared/
    ├── MLSCore/                    # DI, Extension, Common Types
    ├── MLSNetwork/                 # NetworkProvider (Infrastructure)
    └── MLSDesignSystem/            # UI Components, Tokens

주의사항:
- MLSRepositoryInterface 없음
- MLSDomain 없음
- Domain은 각 Feature 소유
```

### 3.2 Shared 모듈은 Infrastructure만

**핵심 원칙**:
```
Shared에 들어갈 수 있는 것:
- MLSCore (DI, Extension, Logger 등)
- MLSNetwork (NetworkProvider - Infrastructure)
- MLSDesignSystem (UI 컴포넌트)

Shared에 들어가면 안 되는 것:
- Domain (Entity, Repository Protocol)
- UseCase
- 비즈니스 로직

이유:
- Domain은 Feature의 핵심
- Domain 공유 = Feature 독립성 상실
```

### 3.3 의존성 방향

```
┌─────────────────────────────────────────┐
│           DictionaryFeature             │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │   Presentation (Reactor, VC)      │ │
│  └──────────────┬────────────────────┘ │
│                 │ depends on           │
│  ┌──────────────▼────────────────────┐ │
│  │   Domain                          │ │  ← Feature 소유
│  │   - Entity                        │ │
│  │   - Repository Protocol           │ │
│  └──────────────▲────────────────────┘ │
│                 │ implements           │
│  ┌──────────────┴────────────────────┐ │
│  │   Data                            │ │
│  │   - RepositoryImpl                │ │
│  │   - DTO, EndPoint                 │ │
│  └───────────────────────────────────┘ │
└─────────────────┬───────────────────────┘
                  │ depends on (Infrastructure만)
                  ▼
┌─────────────────────────────────────────┐
│   Shared/MLSNetwork (Infrastructure)    │
│   - NetworkProvider                     │
│   - Requestable                         │
└─────────────────────────────────────────┘
```

**핵심**:
- Feature는 Shared Infrastructure만 의존
- **Feature Domain은 외부 의존성 0**
- Feature 간 의존성 0 (Feature 간 통신은 별도 검토 예정)

---

## 4. Feature 내부 구조

### 4.1 표준 Feature 구조

```
Features/DictionaryFeature/
│
├── DictionaryFeature/                # Framework
│   │
│   ├── Domain/                       # Feature 소유
│   │   ├── Entity/
│   │   │   ├── DictionaryItem.swift
│   │   │   ├── DictionaryType.swift
│   │   │   └── FilterCriteria.swift
│   │   │
│   │   └── Repository/               # Protocol (Feature 소유)
│   │       ├── DictionaryRepository.swift
│   │       └── BookmarkRepository.swift  # 자체 정의
│   │
│   ├── Data/                         # Feature 소유
│   │   ├── Repository/               # 구현체
│   │   │   ├── DictionaryRepositoryImpl.swift
│   │   │   └── BookmarkRepositoryImpl.swift  # 자체 구현
│   │   │
│   │   └── Network/
│   │       ├── DTO/
│   │       │   ├── DictionaryDTO.swift
│   │       │   └── BookmarkDTO.swift
│   │       │
│   │       └── EndPoint/
│   │           ├── DictionaryEndPoint.swift
│   │           └── BookmarkEndPoint.swift
│   │
│   ├── Presentation/
│   │   ├── DictionaryMain/
│   │   │   ├── DictionaryMainViewController.swift
│   │   │   ├── DictionaryMainReactor.swift
│   │   │   └── DictionaryMainView.swift
│   │   │
│   │   └── DictionaryList/
│   │       └── ...
│   │
│   └── DI/
│       └── DictionaryDIContainer.swift
│
├── DictionaryFeatureTesting/         # Testing
│   ├── Mock/
│   │   ├── MockDictionaryRepository.swift
│   │   └── MockBookmarkRepository.swift
│   │
│   └── Stub/
│       └── StubDictionaryItem.swift
│
└── DictionaryFeatureExample/         # Demo App
    ├── App/
    │   ├── AppDelegate.swift
    │   └── SceneDelegate.swift
    │
    └── Scenes/
        └── DictionaryExampleViewController.swift
```

### 4.2 UseCase 제거 이유

**현재 문제**:
```swift
// UseCase가 Repository를 단순 래핑만 함
final class FetchDictionaryListUseCase {
    private let repository: DictionaryRepository

    func execute() -> Observable<[DictionaryItem]> {
        return repository.fetchList()  // 단순 통과
    }
}
```

**분석**:
- MLS는 CRUD 중심 (복잡한 비즈니스 로직 적음)
- UseCase가 Repository를 그대로 전달만 함
- 불필요한 추상화 레이어
- 코드 복잡도만 증가

**해결책**:
```swift
// Reactor에서 Repository 직접 사용
final class DictionaryListReactor: Reactor {
    private let repository: DictionaryRepository  // Protocol

    func mutate(action: Action) -> Observable<Mutation> {
        return repository.fetchList()  // 직접 호출
            .map { Mutation.setList($0) }
    }
}
```

**장점**:
- 간결한 코드
- 명확한 흐름 (Reactor → Repository → Network)
- 나중에 복잡해지면 UseCase 추가 가능 (확장성 유지)

### 4.3 코드 예시

#### Domain/Repository/BookmarkRepository.swift (Feature 소유)

```swift
import RxSwift

// DictionaryFeature가 소유하는 BookmarkRepository Protocol
public protocol BookmarkRepository {
    func toggleBookmark(itemId: Int, type: DictionaryItemType) -> Observable<Void>
    func fetchBookmarks(page: Int?) -> Observable<[BookmarkResponse]>
    func deleteBookmark(bookmarkId: Int) -> Completable
}
```

#### Data/Repository/BookmarkRepositoryImpl.swift (Feature 구현)

```swift
import RxSwift
import MLSNetwork  // Infrastructure만 의존

final class BookmarkRepositoryImpl: BookmarkRepository {
    private let networkProvider: NetworkProvider

    init(networkProvider: NetworkProvider) {
        self.networkProvider = networkProvider
    }

    func toggleBookmark(itemId: Int, type: DictionaryItemType) -> Observable<Void> {
        let endpoint = BookmarkEndPoint.toggle(itemId: itemId, type: type)
        return networkProvider.request(endpoint)
            .map { (_: EmptyResponse) in () }
    }

    func fetchBookmarks(page: Int?) -> Observable<[BookmarkResponse]> {
        let endpoint = BookmarkEndPoint.fetchList(page: page)
        return networkProvider.request(endpoint)
            .map { (dto: BookmarkListDTO) in dto.toDomain() }
    }

    func deleteBookmark(bookmarkId: Int) -> Completable {
        let endpoint = BookmarkEndPoint.delete(bookmarkId: bookmarkId)
        return networkProvider.request(endpoint)
            .asCompletable()
    }
}
```

#### Presentation/DictionaryListReactor.swift

```swift
import ReactorKit
import RxSwift

final class DictionaryListReactor: Reactor {
    enum Action {
        case loadList
        case toggleBookmark(DictionaryItem)
    }

    enum Mutation {
        case setList([DictionaryItem])
        case updateBookmark(Int)
    }

    struct State {
        var items: [DictionaryItem] = []
    }

    let initialState = State()

    private let dictionaryRepository: DictionaryRepository  // Protocol
    private let bookmarkRepository: BookmarkRepository      // Protocol

    init(
        dictionaryRepository: DictionaryRepository,
        bookmarkRepository: BookmarkRepository
    ) {
        self.dictionaryRepository = dictionaryRepository
        self.bookmarkRepository = bookmarkRepository
    }

    func mutate(action: Action) -> Observable<Mutation> {
        switch action {
        case .loadList:
            return dictionaryRepository.fetchList()  // 직접 호출
                .map { Mutation.setList($0) }

        case .toggleBookmark(let item):
            return bookmarkRepository.toggleBookmark(  // 직접 호출
                itemId: item.id,
                type: item.type
            )
            .map { Mutation.updateBookmark(item.id) }
        }
    }

    func reduce(state: State, mutation: Mutation) -> State {
        var newState = state
        switch mutation {
        case .setList(let items):
            newState.items = items
        case .updateBookmark(let itemId):
            if let index = newState.items.firstIndex(where: { $0.id == itemId }) {
                newState.items[index].isBookmarked.toggle()
            }
        }
        return newState
    }
}
```

#### DI/DictionaryDIContainer.swift

```swift
import MLSCore
import MLSNetwork

public final class DictionaryDIContainer {
    private let networkProvider: NetworkProvider

    public init(networkProvider: NetworkProvider) {
        self.networkProvider = networkProvider
    }

    public func registerDependencies() {
        // Repository 등록 (Protocol 타입으로)
        DIContainer.register(type: DictionaryRepository.self) {
            DictionaryRepositoryImpl(networkProvider: self.networkProvider)
        }

        DIContainer.register(type: BookmarkRepository.self) {
            BookmarkRepositoryImpl(networkProvider: self.networkProvider)
        }
    }

    public func makeDictionaryMainViewController() -> UIViewController {
        let dictionaryRepo: DictionaryRepository = DIContainer.resolve()
        let bookmarkRepo: BookmarkRepository = DIContainer.resolve()

        let reactor = DictionaryMainReactor(
            dictionaryRepository: dictionaryRepo,
            bookmarkRepository: bookmarkRepo
        )

        return DictionaryMainViewController(reactor: reactor)
    }
}
```

---

## 5. 공통 모듈 설계

### 5.1 MLSCore

**역할**: DI, Extension, 공통 타입

```swift
MLSCore/
├── DI/
│   ├── DIContainer.swift
│   └── Injectable.swift
│
├── Extension/
│   ├── String+.swift
│   ├── Int+.swift
│   ├── Date+.swift
│   └── Observable+.swift
│
└── Utility/
    ├── Logger.swift
    └── Configuration.swift
```

### 5.2 MLSNetwork

**역할**: 네트워크 Infrastructure

```swift
MLSNetwork/
├── Core/
│   ├── NetworkProvider.swift
│   ├── Requestable.swift
│   ├── Responsable.swift
│   └── HTTPMethod.swift
│
├── Interceptor/
│   ├── TokenInterceptor.swift
│   └── LoggingInterceptor.swift
│
├── Error/
│   └── NetworkError.swift
│
└── Base/
    └── BaseRepository.swift  # 공통 헬퍼
```

**BaseRepository**:
```swift
// Shared/MLSNetwork/BaseRepository.swift
open class BaseRepository {
    public let networkProvider: NetworkProvider

    public init(networkProvider: NetworkProvider) {
        self.networkProvider = networkProvider
    }

    // 공통 헬퍼 메서드
    public func request<T: Decodable>(_ endpoint: Requestable) -> Observable<T> {
        return networkProvider.request(endpoint)
    }

    public func requestEmpty(_ endpoint: Requestable) -> Observable<Void> {
        return networkProvider.request(endpoint)
            .map { (_: EmptyResponse) in () }
    }
}
```

**Feature에서 사용**:
```swift
// DictionaryFeature/Data/Repository/BookmarkRepositoryImpl.swift
import MLSNetwork

final class BookmarkRepositoryImpl: BaseRepository, BookmarkRepository {
    func toggleBookmark(itemId: Int, type: DictionaryItemType) -> Observable<Void> {
        let endpoint = BookmarkEndPoint.toggle(itemId: itemId, type: type)
        return requestEmpty(endpoint)  // Base 메서드 사용
    }
}
```

### 5.3 MLSDesignSystem

```swift
MLSDesignSystem/
├── Components/
│   ├── CommonButton.swift
│   ├── NavigationBar.swift
│   └── SearchBar.swift
│
├── Tokens/
│   ├── Color.swift
│   ├── Font.swift
│   └── Spacing.swift
│
└── Resources/
    └── Assets.xcassets
```

---

## 6. 코드 중복 관리 전략

### 6.1 중복의 실체

**예상 중복**:
```
DictionaryFeature/Domain/Repository/BookmarkRepository.swift   # Protocol
DictionaryFeature/Data/Repository/BookmarkRepositoryImpl.swift # 구현

BookmarkFeature/Domain/Repository/BookmarkRepository.swift     # Protocol (중복)
BookmarkFeature/Data/Repository/BookmarkRepositoryImpl.swift   # 구현 (중복)

MyPageFeature/Domain/Repository/BookmarkRepository.swift       # Protocol (중복)
MyPageFeature/Data/Repository/BookmarkRepositoryImpl.swift     # 구현 (중복)
```

**총 중복 예상**:
- Feature 4개
- 공통 Repository 3-5개 (Bookmark, Profile, Dictionary 일부)
- 총 중복 파일: 약 10-15개

### 6.2 왜 중복을 허용하는가?

**트레이드오프 분석**:
```
중복으로 인한 비용:
- 파일 10-15개 관리
- API 변경 시 여러 Feature 수정
- Find & Replace로 일괄 수정 가능
→ 관리 가능한 수준

완전 독립으로 얻는 이익:
- Feature별 독립 빌드 (빌드 시간 40-50% 단축)
- Feature별 독립 실행 (데모 앱)
- Feature별 독립 테스트
- 진정한 Micro Features 달성
→ 압도적으로 큰 가치
```

**판단**:

Feature 4개, Repository 10개 정도는 **수동 관리 가능**한 수준이라고 판단했습니다. Repository가 20개 이상으로 증가하면 그때 자동화를 도입할 계획입니다. **YAGNI** (You Aren't Gonna Need It) 원칙에 따라 필요할 때 도입하는 방향으로 결정했습니다.

### 6.3 현재 전략: 수동 관리 + Base Repository

**1. Base Repository로 공통 로직 추출**:
```swift
// Shared/MLSNetwork/BaseRepository.swift
open class BaseRepository {
    public let networkProvider: NetworkProvider

    public init(networkProvider: NetworkProvider) {
        self.networkProvider = networkProvider
    }

    public func request<T: Decodable>(_ endpoint: Requestable) -> Observable<T> {
        return networkProvider.request(endpoint)
    }

    public func requestEmpty(_ endpoint: Requestable) -> Observable<Void> {
        return networkProvider.request(endpoint)
            .map { (_: EmptyResponse) in () }
    }
}
```

**2. Feature는 Base 상속 + 비즈니스 로직만 작성**:
```swift
final class BookmarkRepositoryImpl: BaseRepository, BookmarkRepository {
    func toggleBookmark(itemId: Int, type: DictionaryItemType) -> Observable<Void> {
        let endpoint = BookmarkEndPoint.toggle(itemId: itemId, type: type)
        return requestEmpty(endpoint)  // 한 줄
    }
}
```

**3. 수동 복사 + Find & Replace**:
```bash
# API 변경 시
1. BookmarkRepository Protocol 수정
2. Find & Replace로 모든 Feature 일괄 수정
3. 10개 파일 정도면 충분히 관리 가능
```

**장점**:
- 간단함 (도구 의존성 없음)
- 명확함 (코드 직접 작성)
- 커스터마이징 자유로움

**단점**:
- API 변경 시 여러 파일 수동 수정
- Repository 많아지면 부담

### 6.4 미래 전략: 자동화 (Repository 20개+ 시)

**Repository가 20개 이상 되면 Sourcery 도입**:

#### Sourcery Template

```swift
// Templates/RepositoryProtocol.stencil
{% for repo in repositories %}
// sourcery:file:{{ repo.feature }}/Domain/Repository/{{ repo.name }}.swift
public protocol {{ repo.name }} {
    {% for method in repo.methods %}
    func {{ method.signature }}
    {% endfor %}
}
// sourcery:end

// sourcery:file:{{ repo.feature }}/Data/Repository/{{ repo.name }}Impl.swift
import RxSwift
import MLSNetwork

final class {{ repo.name }}Impl: BaseRepository, {{ repo.name }} {
    {% for method in repo.methods %}
    func {{ method.signature }} {
        let endpoint = {{ repo.name }}EndPoint.{{ method.endpointName }}
        return request{{ method.returnType }}(endpoint)
    }
    {% endfor %}
}
// sourcery:end
{% endfor %}
```

#### 빌드 스크립트

```bash
#!/bin/bash
# Scripts/generate_repositories.sh

echo "🔨 Generating Repositories..."

# Feature별 실행
sourcery \
  --sources Templates/ \
  --config DictionaryFeature.sourcery.yml \
  --output Features/DictionaryFeature/

sourcery \
  --sources Templates/ \
  --config BookmarkFeature.sourcery.yml \
  --output Features/BookmarkFeature/

echo "✅ Done!"
```

**장점**:
- 중복 코드 자동 생성
- Template 수정으로 일괄 변경
- Feature는 여전히 독립 (생성된 코드는 Feature 소유)

**단점**:
- Sourcery 학습 필요
- 빌드 프로세스 복잡도 증가

**도입 시점**:
```
현재: Repository 5-10개
→ 수동 관리 (충분함)

미래: Repository 20개+
→ Sourcery 도입 (효율성 확보)

점진적 전환:
1. Template 작성
2. 일부 Feature에 적용
3. 검증 후 전체 적용
```

### 6.5 중복 관리 가이드라인

**1. Protocol 변경 시**:
```bash
1. 한 Feature의 Protocol 수정
2. VS Code Find & Replace (Cmd+Shift+F)
3. 패턴: "protocol BookmarkRepository"
4. 모든 Feature 일괄 수정
```

**2. 구현 변경 시**:
```bash
# BaseRepository 활용
- 공통 로직은 Base에 추가
- Feature는 Base 메서드 사용
→ 중복 최소화
```

**3. 새 Repository 추가 시**:
```bash
1. 한 Feature에 작성
2. 테스트 및 검증
3. 다른 Feature에 복사
4. 필요 시 커스터마이징
```

---

## 부록 A: Feature Template

### 디렉토리 구조 템플릿

```
Features/[FeatureName]/
├── [FeatureName]/
│   ├── Domain/
│   │   ├── Entity/
│   │   └── Repository/
│   ├── Data/
│   │   ├── Repository/
│   │   └── Network/
│   │       ├── DTO/
│   │       └── EndPoint/
│   ├── Presentation/
│   │   └── [Scenes]/
│   └── DI/
│       └── [FeatureName]DIContainer.swift
│
├── [FeatureName]Testing/
│   ├── Mock/
│   ├── Stub/
│   └── TestHelper/
│
└── [FeatureName]Example/
    ├── App/
    ├── Scenes/
    └── Resources/
```

---

## 부록 B: 체크리스트

### Feature 마이그레이션 체크리스트

**Domain Layer**:
- [ ] Domain/Entity 정의 (Feature 소유)
- [ ] Domain/Repository Protocol 정의 (Feature 소유)

**Data Layer**:
- [ ] Data/Repository 구현체 작성
- [ ] Data/DTO 정의
- [ ] Data/EndPoint 정의
- [ ] BaseRepository 상속 확인

**Presentation Layer**:
- [ ] Presentation/Reactor → Repository 직접 사용
- [ ] UseCase 제거 확인
- [ ] ViewController 구현

**Infrastructure**:
- [ ] DI Container 설정
- [ ] Testing 모듈 생성
- [ ] Example 앱 생성 및 테스트

**통합**:
- [ ] Feature 독립 빌드 확인
- [ ] Example 앱 실행 확인
- [ ] Main App 통합
- [ ] 기존 기능 동작 확인

---

**작성일**: 2026-03-14
**버전**: 3.0 (완전 독립 설계)
**작성자**: MLS 개발팀

**설계 철학**:
> "완전한 Feature 독립성을 위해, Domain도 각 Feature가 소유합니다. 코드 중복은 전략적으로 관리하며, 확장 시 자동화를 도입합니다."
