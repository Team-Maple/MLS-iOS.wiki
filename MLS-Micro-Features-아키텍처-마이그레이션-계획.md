## 목차

- [1. 개요](#1-개요)
- [2. 현재 구조 분석](#2-현재-구조-분석)
- [3. 목표 아키텍처](#3-목표-아키텍처)
- [4. Micro Feature 모듈 설계](#4-micro-feature-모듈-설계)
- [5. 공통 모듈 설계](#5-공통-모듈-설계)
- [6. Feature 간 통신 전략](#6-feature-간-통신-전략)
- [7. 마이그레이션 로드맵](#7-마이그레이션-로드맵)
- [8. 예상 효과 및 도전 과제](#8-예상-효과-및-도전-과제)

---

## 1. 개요

### 1.1 목적

MLS 프로젝트를 **Micro Features** 아키텍처로 전환하여:
- 각 Feature의 완전한 독립성 확보
- Feature별 독립적인 개발 및 테스트 환경 구축
- 팀 단위 병렬 개발 가능
- 빌드 시간 단축 및 모듈 재사용성 향상

### 1.2 핵심 원칙

1. **완전한 독립성**: 각 Feature가 자체 Domain, Data, Presentation을 포함
2. **데모 앱**: 각 Feature별로 독립 실행 가능한 데모 앱 제공
3. **DeepLink 기반 통신**: Feature 간 직접 의존성 없이 DeepLink로 통신
4. **테스트 가능성**: Feature별 Testing 모듈 및 Mock 제공

### 1.3 마이그레이션 방향

```
현재 구조 (Layered Architecture)
├── Core
├── Domain/DomainInterface
├── Data/DataMock
└── Presentation Features

                ↓ 마이그레이션

목표 구조 (Micro Features)
├── Shared Modules (Core, DesignSystem, Network 등)
└── Features (각각 독립적인 Domain/Data/Presentation 포함)
    ├── AuthFeature
    ├── DictionaryFeature
    ├── BookmarkFeature
    └── MyPageFeature
```

---

## 2. 현재 구조 분석

### 2.1 현재 모듈 구조

```
MLS/
├── Core (DIContainer)
├── Domain
│   ├── DomainInterface (70+ UseCase, 7 Repository, 40+ Entity)
│   └── Domain (UseCase 구현체, Interceptor)
├── Data
│   ├── Data (Repository 구현체, Network, DTO)
│   └── DataMock
├── Presentation
│   ├── BaseFeature
│   ├── DesignSystem
│   ├── AuthFeature + AuthFeatureInterface
│   ├── DictionaryFeature + DictionaryFeatureInterface
│   ├── BookmarkFeature + BookmarkFeatureInterface
│   └── MyPageFeature + MyPageFeatureInterface
└── MLS (Main App)
```

### 2.2 현재 구조의 문제점

| 문제점 | 설명 |
|--------|------|
| **공유 Domain 레이어** | 모든 Feature가 단일 DomainInterface에 의존, 변경 영향 범위 큼 |
| **Feature 간 강결합** | FeatureInterface를 통한 직접 의존성 |
| **빌드 시간** | 하나의 변경이 전체 Domain/Data 레이어 리빌드 유발 |
| **독립 테스트 불가** | Feature 단독 실행 및 테스트 불가능 |
| **병렬 개발 어려움** | 공유 레이어 변경 시 충돌 가능성 높음 |

### 2.3 유지할 장점

| 장점 | 유지 방안 |
|------|----------|
| **Clean Architecture** | Feature 내부에서 계층 분리 유지 |
| **ReactorKit 패턴** | 각 Feature의 Presentation에서 계속 사용 |
| **Factory 패턴** | DeepLink로 대체하되, 내부에서는 유지 |
| **DI Container** | 공유 모듈로 이동, Feature별 DI도 추가 |

---

## 3. 목표 아키텍처

### 3.1 전체 모듈 구조

```
MLS-Workspace/
├── App/
│   └── MLS (Main App)
│
├── Features/
│   ├── AuthFeature/
│   │   ├── AuthFeature (Framework)
│   │   ├── AuthFeatureInterface (Framework)
│   │   ├── AuthFeatureTesting (Framework)
│   │   └── AuthFeatureExample (App)
│   │
│   ├── DictionaryFeature/
│   │   ├── DictionaryFeature (Framework)
│   │   ├── DictionaryFeatureInterface (Framework)
│   │   ├── DictionaryFeatureTesting (Framework)
│   │   └── DictionaryFeatureExample (App)
│   │
│   ├── BookmarkFeature/
│   │   ├── BookmarkFeature (Framework)
│   │   ├── BookmarkFeatureInterface (Framework)
│   │   ├── BookmarkFeatureTesting (Framework)
│   │   └── BookmarkFeatureExample (App)
│   │
│   └── MyPageFeature/
│       ├── MyPageFeature (Framework)
│       ├── MyPageFeatureInterface (Framework)
│       ├── MyPageFeatureTesting (Framework)
│       └── MyPageFeatureExample (App)
│
└── Shared/
    ├── MLSCore (Framework)
    ├── MLSNetwork (Framework)
    ├── MLSDesignSystem (Framework)
    ├── MLSCommon (Framework)
    └── MLSRouter (Framework)
```

### 3.2 계층별 역할

#### App Layer
- **MLS (Main App)**:
  - 모든 Feature를 통합하는 메인 앱
  - DeepLink Router 설정
  - Feature 초기화 및 TabBar 구성

#### Feature Layer
- **{Feature}Feature**: 실제 구현 (Domain + Data + Presentation)
- **{Feature}FeatureInterface**: DeepLink 정의 및 Public API
- **{Feature}FeatureTesting**: Mock, Stub, Test Helpers
- **{Feature}FeatureExample**: 독립 실행 가능한 데모 앱

#### Shared Layer
- **MLSCore**: DIContainer, 공통 타입, 확장
- **MLSNetwork**: 네트워크 추상화, Interceptor
- **MLSDesignSystem**: UI 컴포넌트, 디자인 토큰
- **MLSCommon**: Utility, Extension, Base Classes
- **MLSRouter**: DeepLink 라우팅 시스템

---

## 4. Micro Feature 모듈 설계

### 4.1 단일 Feature 구조 (예: AuthFeature)

```
AuthFeature/
├── AuthFeature/                    # 메인 구현 모듈
│   ├── Domain/
│   │   ├── Entity/
│   │   │   ├── Credential.swift
│   │   │   ├── LoginResponse.swift
│   │   │   └── SignUpResponse.swift
│   │   ├── UseCase/
│   │   │   ├── LoginWithKakaoUseCase.swift
│   │   │   ├── LoginWithAppleUseCase.swift
│   │   │   ├── SignUpWithKakaoUseCase.swift
│   │   │   └── ...
│   │   └── Repository/
│   │       └── AuthRepository.swift
│   │
│   ├── Data/
│   │   ├── Repository/
│   │   │   └── AuthRepositoryImpl.swift
│   │   ├── Network/
│   │   │   ├── DTO/
│   │   │   │   ├── LoginResponseDTO.swift
│   │   │   │   └── SignUpResponseDTO.swift
│   │   │   └── EndPoint/
│   │   │       └── AuthEndPoint.swift
│   │   └── Provider/
│   │       ├── KakaoLoginProvider.swift
│   │       └── AppleLoginProvider.swift
│   │
│   ├── Presentation/
│   │   ├── Login/
│   │   │   ├── LoginViewController.swift
│   │   │   ├── LoginReactor.swift
│   │   │   └── LoginView.swift
│   │   ├── OnBoarding/
│   │   │   └── ...
│   │   └── Coordinator/
│   │       └── AuthCoordinator.swift
│   │
│   └── DI/
│       └── AuthDIContainer.swift
│
├── AuthFeatureInterface/           # Public API
│   ├── AuthFeatureBuilder.swift
│   ├── AuthDeepLink.swift
│   └── AuthFeatureProtocol.swift
│
├── AuthFeatureTesting/             # Testing Support
│   ├── Mock/
│   │   ├── MockAuthRepository.swift
│   │   └── MockLoginUseCase.swift
│   ├── Stub/
│   │   └── StubLoginResponse.swift
│   └── TestHelper/
│       └── AuthTestHelper.swift
│
└── AuthFeatureExample/             # Demo App
    ├── AppDelegate.swift
    ├── SceneDelegate.swift
    └── Info.plist
```

### 4.2 Feature 모듈별 상세 설계

#### 4.2.1 AuthFeature

**포함되는 기능**:
- 로그인 (Kakao, Apple)
- 회원가입
- 온보딩 플로우
- 약관 동의

**Domain Entities**:
- `Credential`
- `LoginResponse`
- `SignUpResponse`
- `LoginPlatform`

**UseCases** (15개):
- `LoginWithKakaoUseCase`
- `LoginWithAppleUseCase`
- `SignUpWithKakaoUseCase`
- `SignUpWithAppleUseCase`
- `CheckLoginUseCase`
- `LogoutUseCase`
- `WithdrawUseCase`
- `ReissueUseCase`
- `UpdateUserInfoUseCase`
- `PutFCMTokenUseCase`
- `CheckNotificationPermissionUseCase`
- `UpdateNotificationAgreementUseCase`
- `UpdateMarketingAgreementUseCase`
- `FetchPlatformUseCase`
- `FetchJobListUseCase`

**Repositories**:
- `AuthRepository`
- `TokenRepository` (KeyChain)

**DeepLinks**:
```swift
// AuthDeepLink.swift
enum AuthDeepLink {
    case login
    case signUp
    case onBoarding
    case logout
}
```

#### 4.2.2 DictionaryFeature

**포함되는 기능**:
- 도감 메인 (탭 전환)
- 도감 리스트 (몬스터/아이템/맵/NPC/퀘스트)
- 도감 상세 (5가지 타입별)
- 검색 및 검색 결과
- 필터링 및 정렬
- 알림 목록

**Domain Entities**:
- `DictionaryItem`
- `DictionaryType`
- `DictionaryDetailMonsterResponse`
- `DictionaryDetailItemResponse`
- `DictionaryDetailMapResponse`
- `DictionaryDetailNpcResponse`
- `DictionaryDetailQuestResponse`
- `ItemFilterCriteria`
- `SortType`

**UseCases** (23개):
- **리스트**: `FetchDictionaryAllListUseCase`, `FetchDictionaryMonsterListUseCase`, `FetchDictionaryItemListUseCase`, `FetchDictionaryMapListUseCase`, `FetchDictionaryNpcListUseCase`, `FetchDictionaryQuestListUseCase`, `FetchDictionarySearchListUseCase`
- **상세**: `FetchDictionaryDetailMonsterUseCase`, `FetchDictionaryDetailItemUseCase`, `FetchDictionaryDetailMapUseCase`, `FetchDictionaryDetailNpcUseCase`, `FetchDictionaryDetailQuestUseCase`
- **관계 데이터**: `FetchDictionaryDetailMonsterItemsUseCase`, `FetchDictionaryDetailMonsterMapUseCase`, `FetchDictionaryDetailItemDropMonsterUseCase`, `FetchDictionaryDetailMapSpawnMonsterUseCase`, `FetchDictionaryDetailMapNpcUseCase`, `FetchDictionaryDetailNpcMapUseCase`, `FetchDictionaryDetailNpcQuestUseCase`, `FetchDictionaryDetailQuestLinkedQuestsUseCase`
- **기타**: `ParseItemFilterResultUseCase`, `ToggleBookmarkUseCase`, `FetchDictionaryListCountUseCase`

**Repositories**:
- `DictionaryListRepository`
- `DictionaryDetailRepository`
- `SearchRepository` (최근 검색어)

**DeepLinks**:
```swift
// DictionaryDeepLink.swift
enum DictionaryDeepLink {
    case main(tab: DictionaryType)
    case detail(itemId: Int, type: DictionaryItemType)
    case search
    case notification
}
```

**외부 의존성**:
- BookmarkFeature로의 북마크 추가 DeepLink 호출

#### 4.2.3 BookmarkFeature

**포함되는 기능**:
- 북마크 목록
- 컬렉션 목록
- 컬렉션 상세
- 컬렉션 편집
- 북마크 추가 모달

**Domain Entities**:
- `BookmarkResponse`
- `CollectionResponse`
- `CollectionEditMenu`

**UseCases** (16개):
- **북마크**: `SetBookmarkUseCase`, `DeleteBookmarkUseCase`, `FetchBookmarkUseCase`, `FetchMonsterBookmarkUseCase`, `FetchItemBookmarkUseCase`, `FetchMapBookmarkUseCase`, `FetchNPCBookmarkUseCase`, `FetchQuestBookmarkUseCase`
- **컬렉션**: `FetchCollectionListUseCase`, `FetchCollectionUseCase`, `CreateCollectionListUseCase`, `UpdateCollectionUseCase`, `DeleteCollectionUseCase`, `AddBookmarksToCollectionUseCase`, `AddCollectionsToBookmarkUseCase`, `AddCollectionAndBookmarkUseCase`

**Repositories**:
- `BookmarkRepository`
- `CollectionRepository`

**DeepLinks**:
```swift
// BookmarkDeepLink.swift
enum BookmarkDeepLink {
    case main
    case addBookmark(itemId: Int, itemType: DictionaryItemType)
    case collectionDetail(collectionId: Int)
    case collectionEdit(collectionId: Int)
}
```

**외부 의존성**:
- DictionaryFeature로의 상세 화면 DeepLink 호출

#### 4.2.4 MyPageFeature

**포함되는 기능**:
- 프로필 설정
- 캐릭터 설정 (직업/레벨)
- 알림 설정
- 고객 지원 (공지사항/이벤트/패치노트)
- 약관 및 정책

**Domain Entities**:
- `MyPageResponse`
- `JobListResponse`
- `AlarmResponse`
- `PolicyType`

**UseCases** (10개):
- **프로필**: `FetchProfileUseCase`, `FetchJobUseCase`, `UpdateNickNameUseCase`, `UpdateProfileImageUseCase`
- **알림**: `FetchAllAlarmUseCase`, `FetchNoticesUseCase`, `FetchOngoingEventsUseCase`, `FetchOutdatedEventsUseCase`, `FetchPatchNotesUseCase`, `SetReadUseCase`

**Repositories**:
- `ProfileRepository`
- `AlarmRepository`

**DeepLinks**:
```swift
// MyPageDeepLink.swift
enum MyPageDeepLink {
    case main
    case profile
    case characterSetting
    case notificationSetting
    case announcement
    case event
    case patchNote
}
```

### 4.3 Feature 모듈 간 의존성

**핵심 원칙**: Feature는 다른 Feature의 구현체를 절대 의존하지 않음

```
Feature Dependencies (DeepLink만 사용)

AuthFeature
└── (독립)

DictionaryFeature
└── BookmarkFeature (DeepLink만)
    - 북마크 추가 시 BookmarkFeature.addBookmark() 호출

BookmarkFeature
└── DictionaryFeature (DeepLink만)
    - 북마크 아이템 클릭 시 DictionaryFeature.detail() 호출

MyPageFeature
└── (독립)
```

---

## 5. 공통 모듈 설계

### 5.1 MLSCore

**역할**: 앱 전체에서 사용하는 핵심 인프라

**포함 내용**:
```swift
MLSCore/
├── DI/
│   ├── DIContainer.swift
│   └── Injectable.swift
│
├── Types/
│   ├── Result+Extensions.swift
│   └── Common Types
│
├── Extension/
│   ├── String+.swift
│   ├── Int+.swift
│   └── Date+.swift
│
└── Utility/
    ├── Logger.swift
    └── Configuration.swift
```

**주요 타입**:
- `DIContainer` - 의존성 주입 컨테이너
- `Injectable` - 의존성 주입 프로토콜
- 공통 Extension

### 5.2 MLSNetwork

**역할**: 네트워크 레이어 추상화

**포함 내용**:
```swift
MLSNetwork/
├── Core/
│   ├── NetworkProvider.swift
│   ├── Requestable.swift
│   ├── Responsable.swift
│   └── HTTPMethod.swift
│
├── Interceptor/
│   ├── Interceptor.swift
│   ├── TokenInterceptor.swift
│   └── AuthInterceptor.swift
│
├── Error/
│   └── NetworkError.swift
│
└── DTO/
    └── APIDefaultResponseDTO.swift
```

**특징**:
- Feature에서 바로 사용 가능한 네트워크 추상화
- Token 관리는 각 Feature의 Repository에서 처리
- 공통 Interceptor 제공

### 5.3 MLSDesignSystem

**역할**: UI 디자인 시스템

**포함 내용**:
```swift
MLSDesignSystem/
├── Components/
│   ├── CommonButton.swift
│   ├── NavigationBar.swift
│   ├── SearchBar.swift
│   ├── Toast.swift
│   └── ...
│
├── Tokens/
│   ├── Color.swift
│   ├── Font.swift
│   ├── Spacing.swift
│   └── ...
│
└── Resources/
    ├── Assets.xcassets
    └── Fonts/
```

**특징**:
- 모든 Feature에서 일관된 UI 컴포넌트 사용
- 디자인 토큰 중앙 관리

### 5.4 MLSCommon

**역할**: 공통 Presentation 유틸리티

**포함 내용**:
```swift
MLSCommon/
├── Base/
│   ├── BaseViewController.swift
│   └── BaseReactor.swift
│
├── Utility/
│   ├── ImageLoader.swift
│   ├── CompositionalLayoutBuilder.swift
│   ├── ToastFactory.swift
│   ├── SnackBarFactory.swift
│   └── GuideAlertFactory.swift
│
└── Extension/
    ├── Reactive+.swift
    └── UICollectionView+.swift
```

**특징**:
- Presentation 레이어에서 공통으로 사용하는 Base 클래스
- UI 유틸리티

### 5.5 MLSRouter

**역할**: DeepLink 기반 라우팅 시스템

**포함 내용**:
```swift
MLSRouter/
├── Router/
│   ├── AppRouter.swift
│   ├── DeepLinkable.swift
│   └── RouteHandler.swift
│
├── DeepLink/
│   ├── DeepLink.swift
│   └── DeepLinkParser.swift
│
└── Coordinator/
    └── AppCoordinator.swift
```

**주요 타입**:
```swift
// DeepLinkable.swift
protocol DeepLinkable {
    static func canHandle(deepLink: DeepLink) -> Bool
    static func handle(deepLink: DeepLink, from viewController: UIViewController)
}

// DeepLink.swift
struct DeepLink {
    let scheme: String  // "mls"
    let host: String    // "dictionary", "bookmark" 등
    let path: String    // "/detail/123"
    let parameters: [String: String]
}

// AppRouter.swift
final class AppRouter {
    static func route(to deepLink: DeepLink, from viewController: UIViewController)
    static func register(handler: DeepLinkable.Type)
}
```

**사용 예시**:
```swift
// DictionaryFeature에서 북마크 추가
let deepLink = DeepLink(
    scheme: "mls",
    host: "bookmark",
    path: "/add",
    parameters: ["itemId": "123", "type": "monster"]
)
AppRouter.route(to: deepLink, from: self)

// BookmarkFeature에서 상세 화면 이동
let deepLink = DeepLink(
    scheme: "mls",
    host: "dictionary",
    path: "/detail/123",
    parameters: ["type": "monster"]
)
AppRouter.route(to: deepLink, from: self)
```

---

## 6. Feature 간 통신 전략

### 6.1 DeepLink 정의 규칙

**URL 스키마**:
```
mls://[feature]/[path]?[parameters]
```

**예시**:
```
mls://auth/login
mls://dictionary/main?tab=monster
mls://dictionary/detail/123?type=monster
mls://bookmark/add?itemId=123&type=monster
mls://bookmark/collection/456
mls://mypage/profile
```

### 6.2 Feature별 DeepLink 정의

**AuthFeature**:
```swift
enum AuthDeepLink: String {
    case login = "mls://auth/login"
    case signUp = "mls://auth/signup"
    case onBoarding = "mls://auth/onboarding"
    case logout = "mls://auth/logout"
}
```

**DictionaryFeature**:
```swift
enum DictionaryDeepLink {
    case main(tab: DictionaryType)  // mls://dictionary/main?tab=monster
    case detail(id: Int, type: DictionaryItemType)  // mls://dictionary/detail/123?type=monster
    case search  // mls://dictionary/search
    case notification  // mls://dictionary/notification

    var url: String {
        switch self {
        case .main(let tab):
            return "mls://dictionary/main?tab=\(tab.rawValue)"
        case .detail(let id, let type):
            return "mls://dictionary/detail/\(id)?type=\(type.rawValue)"
        case .search:
            return "mls://dictionary/search"
        case .notification:
            return "mls://dictionary/notification"
        }
    }
}
```

**BookmarkFeature**:
```swift
enum BookmarkDeepLink {
    case main  // mls://bookmark/main
    case add(itemId: Int, type: DictionaryItemType)  // mls://bookmark/add?itemId=123&type=monster
    case collection(id: Int)  // mls://bookmark/collection/123

    var url: String {
        switch self {
        case .main:
            return "mls://bookmark/main"
        case .add(let itemId, let type):
            return "mls://bookmark/add?itemId=\(itemId)&type=\(type.rawValue)"
        case .collection(let id):
            return "mls://bookmark/collection/\(id)"
        }
    }
}
```

**MyPageFeature**:
```swift
enum MyPageDeepLink: String {
    case main = "mls://mypage/main"
    case profile = "mls://mypage/profile"
    case characterSetting = "mls://mypage/character"
    case notificationSetting = "mls://mypage/notification"
    case announcement = "mls://mypage/announcement"
    case event = "mls://mypage/event"
    case patchNote = "mls://mypage/patchnote"
}
```

### 6.3 DeepLink Handler 구현

**각 Feature의 DeepLink Handler**:
```swift
// DictionaryFeature/DictionaryDeepLinkHandler.swift
final class DictionaryDeepLinkHandler: DeepLinkable {
    static func canHandle(deepLink: DeepLink) -> Bool {
        return deepLink.host == "dictionary"
    }

    static func handle(deepLink: DeepLink, from viewController: UIViewController) {
        switch deepLink.path {
        case "/main":
            let tab = deepLink.parameters["tab"] ?? "total"
            let vc = DictionaryMainViewController(selectedTab: tab)
            viewController.navigationController?.pushViewController(vc, animated: true)

        case let path where path.starts(with: "/detail/"):
            let id = Int(path.replacingOccurrences(of: "/detail/", with: "")) ?? 0
            let type = deepLink.parameters["type"] ?? "monster"
            let vc = makeDictionaryDetailViewController(id: id, type: type)
            viewController.navigationController?.pushViewController(vc, animated: true)

        case "/search":
            let vc = DictionarySearchViewController()
            viewController.navigationController?.pushViewController(vc, animated: true)

        default:
            break
        }
    }
}
```

### 6.4 라우팅 예시

**DictionaryFeature에서 BookmarkFeature로 라우팅**:
```swift
// DictionaryDetailReactor.swift
func mutate(action: Action) -> Observable<Mutation> {
    switch action {
    case .bookmarkButtonTapped:
        // BookmarkFeature로 DeepLink 호출
        let deepLink = BookmarkDeepLink.add(
            itemId: currentState.itemId,
            type: currentState.itemType
        )
        return .just(.routeToBookmark(deepLink.url))
    }
}

// DictionaryDetailViewController.swift
reactor.state.map { $0.routeToBookmark }
    .compactMap { $0 }
    .subscribe(onNext: { [weak self] urlString in
        guard let self = self,
              let deepLink = DeepLink.parse(urlString) else { return }
        AppRouter.route(to: deepLink, from: self)
    })
    .disposed(by: disposeBag)
```

**BookmarkFeature에서 DictionaryFeature로 라우팅**:
```swift
// BookmarkListReactor.swift
func mutate(action: Action) -> Observable<Mutation> {
    switch action {
    case .selectBookmark(let bookmark):
        let deepLink = DictionaryDeepLink.detail(
            id: bookmark.itemId,
            type: bookmark.itemType
        )
        return .just(.routeToDetail(deepLink.url))
    }
}
```

---

## 7. 마이그레이션 로드맵

### 7.1 Phase 1: 공통 모듈 분리 (1-2주)

**목표**: 공유 모듈을 Feature에서 독립시키기

**작업 내역**:
1. **MLSCore 모듈 생성**
   - DIContainer 이동
   - 공통 Extension 이동
   - 공통 타입 정의

2. **MLSNetwork 모듈 생성**
   - NetworkProvider 이동
   - Interceptor 이동
   - 공통 DTO 이동

3. **MLSDesignSystem 정리**
   - 기존 DesignSystem 모듈 리팩토링
   - 디자인 토큰 중앙화

4. **MLSCommon 모듈 생성**
   - BaseViewController 이동
   - Utility 클래스 이동

5. **MLSRouter 모듈 생성**
   - AppRouter 구현
   - DeepLink 인프라 구축

**완료 기준**:
- [ ] 5개의 Shared 모듈이 독립적으로 빌드됨
- [ ] 기존 Feature들이 Shared 모듈을 사용하도록 의존성 변경
- [ ] Main App이 정상 빌드 및 실행됨

### 7.2 Phase 2: AuthFeature 마이그레이션 (1주)

**목표**: 첫 번째 Micro Feature 완성 (파일럿)

**작업 내역**:
1. **AuthFeature 모듈 재구성**
   - Domain 레이어 생성 (Entity, UseCase, Repository)
   - Data 레이어 생성 (Repository 구현, DTO, EndPoint)
   - Presentation 레이어 정리
   - AuthDIContainer 구현

2. **AuthFeatureInterface 정의**
   - DeepLink 정의
   - Public API 정의

3. **AuthFeatureTesting 생성**
   - Mock Repository
   - Mock UseCase
   - Stub Entity
   - Test Helper

4. **AuthFeatureExample 생성**
   - 독립 실행 가능한 데모 앱
   - 모든 화면 테스트 가능

5. **DeepLink 통합**
   - AuthDeepLinkHandler 구현
   - AppRouter에 등록

**완료 기준**:
- [ ] AuthFeature가 다른 Feature 없이 독립 빌드됨
- [ ] AuthFeatureExample 앱이 실행되고 모든 화면 테스트 가능
- [ ] AuthFeatureTesting으로 단위 테스트 가능
- [ ] Main App에서 DeepLink로 AuthFeature 호출 가능

### 7.3 Phase 3: DictionaryFeature 마이그레이션 (2주)

**목표**: 가장 복잡한 Feature 마이그레이션

**작업 내역**:
1. **DictionaryFeature 모듈 재구성**
   - Domain 레이어 (23개 UseCase)
   - Data 레이어 (2개 Repository)
   - Presentation 레이어 (9개 화면)
   - DictionaryDIContainer

2. **DictionaryFeatureInterface 정의**
   - DeepLink 정의 (main, detail, search, notification)

3. **BookmarkFeature 통신**
   - 북마크 추가 시 BookmarkFeature DeepLink 호출
   - DeepLink 핸들러 구현

4. **DictionaryFeatureTesting 생성**
   - Mock Repository (List, Detail)
   - Stub Entity (Monster, Item, Map, NPC, Quest)

5. **DictionaryFeatureExample 생성**
   - 도감 리스트 테스트
   - 도감 상세 테스트
   - 검색 테스트
   - 필터/정렬 테스트

**완료 기준**:
- [ ] DictionaryFeature 독립 빌드
- [ ] DictionaryFeatureExample 실행 가능
- [ ] BookmarkFeature로 DeepLink 통신 성공
- [ ] 모든 도감 타입 (5가지) 정상 동작

### 7.4 Phase 4: BookmarkFeature 마이그레이션 (1-2주)

**목표**: 북마크/컬렉션 Feature 독립화

**작업 내역**:
1. **BookmarkFeature 모듈 재구성**
   - Domain 레이어 (16개 UseCase)
   - Data 레이어 (2개 Repository)
   - Presentation 레이어 (9개 화면)
   - BookmarkDIContainer

2. **BookmarkFeatureInterface 정의**
   - DeepLink 정의 (main, add, collection)

3. **DictionaryFeature 통신**
   - 북마크 아이템 클릭 시 DictionaryFeature DeepLink 호출

4. **BookmarkFeatureTesting 생성**
   - Mock Repository
   - Stub Entity

5. **BookmarkFeatureExample 생성**
   - 북마크 리스트 테스트
   - 컬렉션 관리 테스트

**완료 기준**:
- [ ] BookmarkFeature 독립 빌드
- [ ] BookmarkFeatureExample 실행 가능
- [ ] DictionaryFeature와 양방향 DeepLink 통신 성공

### 7.5 Phase 5: MyPageFeature 마이그레이션 (1주)

**목표**: 마이페이지 Feature 독립화

**작업 내역**:
1. **MyPageFeature 모듈 재구성**
   - Domain 레이어 (10개 UseCase)
   - Data 레이어 (2개 Repository)
   - Presentation 레이어 (6개 화면)
   - MyPageDIContainer

2. **MyPageFeatureInterface 정의**
   - DeepLink 정의

3. **MyPageFeatureTesting 생성**

4. **MyPageFeatureExample 생성**

**완료 기준**:
- [ ] MyPageFeature 독립 빌드
- [ ] MyPageFeatureExample 실행 가능

### 7.6 Phase 6: 통합 및 테스트 (1주)

**목표**: 모든 Feature 통합 및 전체 테스트

**작업 내역**:
1. **Main App 통합**
   - 모든 Feature DeepLink 등록
   - TabBar 구성
   - 초기 화면 라우팅

2. **통합 테스트**
   - Feature 간 통신 테스트
   - 전체 플로우 테스트
   - 성능 테스트

3. **문서화**
   - Feature별 README 작성
   - DeepLink 가이드 작성
   - 개발 가이드 업데이트

**완료 기준**:
- [ ] Main App이 모든 Feature를 통합하여 정상 동작
- [ ] Feature 간 DeepLink 통신 완벽 동작
- [ ] 기존 기능과 동일하게 동작
- [ ] 빌드 시간 측정 및 개선 확인

### 7.7 Phase 7: 최적화 및 정리 (1주)

**목표**: 코드 최적화 및 레거시 제거

**작업 내역**:
1. **레거시 코드 제거**
   - 기존 Domain/DomainInterface 모듈 제거
   - 기존 Data/DataMock 모듈 제거
   - 기존 FeatureInterface 모듈 제거

2. **코드 최적화**
   - 중복 코드 제거
   - 공통 모듈 최적화

3. **CI/CD 설정**
   - Feature별 빌드 스크립트
   - 병렬 테스트 설정

**완료 기준**:
- [ ] 레거시 코드 완전 제거
- [ ] 빌드 시간 30% 이상 단축
- [ ] CI/CD 파이프라인 정상 동작

---

## 8. 예상 효과 및 도전 과제

### 8.1 예상 효과

| 항목 | 현재 | 목표 | 개선율 |
|------|------|------|--------|
| **빌드 시간** | ~5분 (전체 빌드) | ~2-3분 (Feature별 1분 이하) | 40-50% |
| **Feature 독립성** | 낮음 (공유 Domain 의존) | 높음 (완전 독립) | - |
| **테스트 속도** | 느림 (전체 의존성 필요) | 빠름 (Feature 단위) | 60-70% |
| **병렬 개발** | 어려움 (충돌 가능성) | 용이 (Feature별 독립) | - |
| **코드 재사용** | 중간 (FeatureInterface) | 높음 (Shared 모듈) | - |

### 8.2 기술적 이점

1. **완전한 모듈 독립성**
   - 각 Feature가 자체 Domain/Data 보유
   - Feature 변경이 다른 Feature에 영향 없음

2. **빠른 빌드 및 테스트**
   - Feature별 개별 빌드
   - 변경된 Feature만 리빌드

3. **독립적인 개발 환경**
   - FeatureExample로 Feature 단독 실행
   - Mock 데이터로 백엔드 의존성 제거

4. **병렬 개발 가능**
   - 팀원별로 다른 Feature 개발
   - 공유 레이어 충돌 최소화

5. **테스트 용이성**
   - FeatureTesting 모듈로 테스트 지원
   - Feature별 단위 테스트

6. **코드 재사용성**
   - Shared 모듈로 공통 코드 중앙화
   - Feature 간 코드 중복 제거

### 8.3 조직적 이점

1. **명확한 책임 분리**
   - Feature별 오너십
   - 팀별 Feature 할당 가능

2. **온보딩 용이**
   - 신입 개발자가 단일 Feature만 학습
   - FeatureExample로 빠른 이해

3. **유지보수 효율**
   - Feature 단위로 버그 추적
   - 영향 범위 명확

### 8.4 도전 과제

#### 8.4.1 기술적 도전

| 도전 과제 | 해결 방안 |
|----------|----------|
| **Feature 간 데이터 공유** | Shared Entity 모듈 또는 DTO 변환 |
| **중복 코드 관리** | Shared 모듈로 공통화, 적절한 추상화 |
| **DeepLink 복잡도** | 명확한 URL 스키마 정의, 문서화 |
| **초기 설정 복잡도** | Feature Template 제공, 자동화 스크립트 |
| **의존성 그래프 관리** | 의존성 규칙 문서화, CI 검증 |

#### 8.4.2 마이그레이션 리스크

| 리스크 | 완화 방안 |
|--------|----------|
| **기능 회귀** | 단계별 마이그레이션, 통합 테스트 강화 |
| **일정 지연** | Phase별 명확한 목표, 파일럿 Feature 먼저 |
| **팀 학습 곡선** | 문서화, 페어 프로그래밍, 코드 리뷰 |
| **기존 코드와 공존** | Feature별 점진적 마이그레이션 |

### 8.5 성공 지표

1. **빌드 시간**: 전체 빌드 40% 이상 단축
2. **Feature 독립 빌드**: 모든 Feature가 독립 빌드 가능
3. **테스트 커버리지**: Feature별 80% 이상
4. **DeepLink 성공률**: 99% 이상
5. **개발 생산성**: Feature 개발 속도 30% 향상

---

## 9. 다음 단계

### 9.1 즉시 시작 가능한 작업

1. **MLSCore 모듈 생성**
   - DIContainer 이동
   - 공통 Extension 정리

2. **MLSRouter 프로토타입**
   - DeepLink 구조 설계
   - AppRouter 기본 구현

3. **AuthFeature 마이그레이션 계획 상세화**
   - 파일 목록 작성
   - 의존성 분석

### 9.2 검토 필요 사항

1. **Feature별 Entity 중복 처리 방안**
   - Shared Entity vs Feature별 Entity
   - Entity 변환 전략

2. **네트워크 레이어 공유 전략**
   - Token 관리 방법
   - API Base URL 설정

3. **테스트 전략**
   - Unit Test vs Integration Test
   - Mock 데이터 관리

### 9.3 의사결정 필요 사항

1. **Tuist 도입 여부**
   - 프로젝트 생성 자동화
   - 모듈 템플릿 관리

2. **Feature 네이밍**
   - xxxFeature vs Feature-xxx
   - 디렉토리 구조

3. **DeepLink URL 스키마**
   - 최종 URL 형식 확정
   - 파라미터 전달 방식

---

## 10. 참고 자료

### 10.1 Micro Features 아키텍처 사례

- [Uber's RIBs Architecture](https://github.com/uber/RIBs)
- [Airbnb's Epoxy](https://github.com/airbnb/epoxy)
- [Spotify's Hub Framework](https://github.com/spotify/HubFramework)

### 10.2 관련 문서

- [현재 아키텍처 문서](./ARCHITECTURE.md)
- [README](./README.md)
- [Convention](./README.md#convention)

### 10.3 유용한 도구

- [Tuist](https://tuist.io/) - 프로젝트 생성 자동화
- [SwiftLint](https://github.com/realm/SwiftLint) - 코드 스타일 검증
- [Sourcery](https://github.com/krzysztofzablocki/Sourcery) - 코드 생성

---

## 부록 A: Feature 모듈 템플릿

### AuthFeature 디렉토리 구조 (예시)

```
Features/AuthFeature/
├── AuthFeature/
│   ├── Domain/
│   │   ├── Entity/
│   │   ├── UseCase/
│   │   └── Repository/
│   ├── Data/
│   │   ├── Repository/
│   │   ├── Network/
│   │   └── Provider/
│   ├── Presentation/
│   │   ├── Login/
│   │   ├── OnBoarding/
│   │   └── Coordinator/
│   └── DI/
│       └── AuthDIContainer.swift
│
├── AuthFeatureInterface/
│   ├── AuthFeatureBuilder.swift
│   ├── AuthDeepLink.swift
│   └── AuthFeatureProtocol.swift
│
├── AuthFeatureTesting/
│   ├── Mock/
│   ├── Stub/
│   └── TestHelper/
│
└── AuthFeatureExample/
    ├── App/
    │   ├── AppDelegate.swift
    │   └── SceneDelegate.swift
    ├── Scenes/
    │   ├── LoginExampleViewController.swift
    │   └── OnBoardingExampleViewController.swift
    └── Resources/
        └── Info.plist
```

---

**작성일**: 2026-03-13
**버전**: 1.0
**작성자**: MLS 개발팀
