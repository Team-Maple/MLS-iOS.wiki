1. 모듈 구조 설계<br>
MLSDesignSystem<br>
-Soureces<br>
--MLSDesignSystem<br>
---components - 최소 단위 UI<br>
---Resources - asset / 컬러 / 폰트 <br>
---SharedViews - 여러 컴포넌트 조합 UI<br>
---Utills - 헬퍼

2. 공용 사용뷰 이전
기존 Base모듈의 SharedViews를 전부 이전
Components와는 성격이 다른데 UI에만 관련되어있으므로 designSystem에 위치시켰는데 이게 맞나?
그렇다면 이 프로젝트의 모든 View들은 다 DesignSystem에 위치시키는게 맞나?

3. 포함 기능
Presentation에서 사용될 모든 UI 컴포넌트 (기존 디자인 컴포넌트 + 공통 사용 뷰들)
폰트나 이미지 관련 리소스들
폰트나 이미지를 쉽게 불러와서 사용할 수 있는 Utill들
기타 UI 구성에 필요한 extension들

4. 의존성 분리
UI에 관련된 모든 요소를 가진 모듈로서 presentation 모듈만 해당 디자인모듈에 의존성있음
다만 기존 base 모듈의 책임 분리 여부에 따라 presenation + base 모듈이 디자인 모듈에 의존성이 있는 방향으로 수정될 수도 있음

5. 기존 코드 수정 사항
패키지형태로 분리되면서 asset에서 이미지를 불러올때 .이미지이름 이나 파일 이름으로 직접 참조하는 UIImage타입은 사용이 불가능
-> 따라서 DesignSystemAsset.image 메소드를 module에서 사용할 수 있도록 수정

6. 기존 Base 모듈의 책임 분리
presentation에서 사용되는 모든 공통뷰를 DesignSystem에 포함시키는 것이 올바른 방향이 아니라면 Base 역할을 하는 모듈이 추가로 필요할 수 있음(DesignSystem과 Presentation의 중간다리 역할)
만약 그렇게 된다면 추가로 Base 모듈에는 토스트나 커스텀 모달을 쉽게 사용할 수 있게해주는 팩토리들도 위치해야하나?
그리고 Feature간 이동을 담당하는 coordinator도 여기에 위치?? 혹은 현재 구조(모듈 분리)에 맞게 Feature간 화면 이동 방법을 새롭게 정의해야하나?
+ 기존 모든 Presentation의 컨트롤러들의 base가 되는 BaseViewController도 여기에 위치할 예정
