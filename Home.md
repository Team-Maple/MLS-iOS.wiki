
# 커밋 컨벤션
```
태그/이슈번호: 커밋 내용
ex) feat/#12: ViewController 이동 동작 구현
```
Tag | Description
-- | --
feat | 새로운 기능을 추가
fix | 버그 수정, 잔잔바리 수정, 병합 시 충돌 해결
style | 코드 스타일 수정, 컨벤션 적용
refactor | 프로덕션 코드 리팩토링, 파일 삭제, 네이밍 수정 및 폴더링
docs | 문서 수정, 필요한 주석 추가 및 변경
add | 파일 추가
test | 테스트 코드 추가
chore | 빌드 설정, 프로젝트 설정 등 “로직에 영향 없는” 변경
remove | 파일 삭제

# 브랜치 컨벤션
```
태그/#이슈번호-작업-이름
ex) feat/#32-home-some-...
```

# SwiftLint
Lint 적용 규칙 정해서 적으면 될듯!

# 그라운드 룰

- 상단 주석 제거
- 매직 넘버는 각 View에 enum Constant로 빼기
    - 추후 디자인 변경에 대처하기 쉽게 반복되는 값
    - 출처를 확인하기 어려운 값(ex. 392.112 이런 값)
- disposeBag의 인스턴스명을 통일
    - 추가 disposeBag이 생기면 모든 disposeBag에 기능명 추가
- 자신의 메서드나 인스턴스 가져올 때 self 표기
- 프로토콜 채택 시 Extension에서 채택
- 메서드의 순서는 호출 순서
- 변수, 함수, 객체 등등 축약어 금지
    - 숫자 대신 first, primary와 같은 형태를 지향
- Controller 풀 네이밍 지향
    - ViewController → HomeViewController
    - TabBarController → CustomTabBarController
    - CollectionViewController → CustomCollectionViewController