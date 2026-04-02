## 1. 모듈 구조 설계

DesignSystem은 Presentation 레이어에서 사용되는 UI 요소들을 한 곳에서 관리하기 위한 모듈로 구성했습니다.

```
MLSDesignSystem
 └─ Sources
    └─ MLSDesignSystem
       ├─ Components   : 최소 단위 UI 컴포넌트
       ├─ Layouts      : 여러 컴포넌트를 조합한 공통 View
       ├─ Resources    : Asset / Font / Image 등 리소스
       └─ Utils        : UI 사용을 돕는 Helper 및 Extension
```

## 2. 공용 View 이전

기존 Base 모듈에 위치하던 SharedViews를 DesignSystem으로 이전했습니다.

이전 이유: <br>
• UI 요소이면서 여러 Feature에서 재사용됨
• Presentation 레이어에서 공통으로 사용됨
• 디자인 시스템의 일부로 관리하는 것이 일관성 있음

다만 다음과 같은 고민이 있습니다: <br>
• Components와 달리 특정 기능 성격이 있는 View도 포함되는 것이 적절한지
• 모든 공용 View를 DesignSystem에 포함시키는 것이 맞는지
• DesignSystem과 별도의 Base 모듈이 필요한지


## 3. 포함 기능 범위

현재 DesignSystem에 포함되는 요소는 다음과 같습니다.
	•	Presentation에서 사용되는 UI 컴포넌트
	•	공통으로 사용되는 Layout View
	•	폰트 / 이미지 리소스
	•	리소스 접근 Helper (FontManager, Asset Helper)
	•	UI 구성 관련 Extension (UIColor, UIFont 등)

즉, Presentation 레이어의 UI 구성에 필요한 모든 요소를 포함하도록 구성했습니다.

## 4. 의존성 방향

현재 의존성 방향은 다음과 같습니다. 

Presentation → DesignSystem

DesignSystem은 UI 요소만 포함하고 있으며,
Presentation 모듈만 해당 모듈에 의존하도록 구성했습니다.

다만 Base 모듈 책임 분리에 따라 다음과 같은 구조도 고려 중입니다.

Presentation → Base → DesignSystem

## 5. 기존 코드 수정 사항

SPM 패키지로 분리되면서 Asset 접근 방식이 변경되었습니다.

기존

```
UIImage.check
UIImage(named: "check")
```

변경

```
DesignSystemAsset.image(.check)
```

SPM 모듈 내부 리소스 접근을 위해 Asset Helper를 추가하고
기존 UIImage 직접 접근 코드를 수정했습니다.


## 6. 기존 Base 모듈 책임 분리 관련 고민

DesignSystem과 Presentation 사이 역할을 담당할 Base 모듈이
추가로 필요할지 고민 중입니다.

만약 Base 모듈을 유지한다면 다음 역할을 포함할 수 있을 것으로 생각됩니다.
	•	BaseViewController
	•	Toast / Modal Factory
	•	공통 화면 구성 Helper
	•	Feature 간 화면 이동 처리
	•	Coordinator 위치

또는 현재 모듈 분리 구조에 맞게
Feature 간 이동 방식(Coordinator 구조)을 새롭게 정의해야 할지도
추가 논의가 필요해 보입니다.
