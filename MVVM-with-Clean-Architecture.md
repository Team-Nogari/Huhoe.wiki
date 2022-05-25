![](https://i.imgur.com/BvIKHWI.png)

### MVVM
+ MVVM을 도입하여 뷰컨트롤러와 뷰는 화면을 그리는 역할에만 집중하고, 데이터 관리, 비지니스 로직은 뷰모델에서 진행하여 역할을 명확히 하였습니다.

### Clean Architecture
+ Presentation Layer, Domain Layer, Data Layer로 역할과 영역을 분리하여 관리하였습니다.
+ Presentation Layer에는 `뷰`, `뷰컨트롤러`, `뷰모델`이 포함되어 있습니다.
+ Domain Layer에는 `Entity(모델)`, `UseCase`, `Repository(Protocol)`이 포함되어 있습니다.
+ Data Layer에는 `DTO(네트워크 모델)`, `Repository`, `Network Service`가 포함되어 있습니다.

### Input/Output Modeling
+ 뷰모델에 Input과 Output을 정의하였습니다.
+ 뷰, 뷰컨트롤러에서 들어오는 입력 값을 Input으로 정의하고 Input과 데이터를 가공하여 뷰에 보여질 데이터를 Output으로 바인딩 하였습니다.

> 향후 MVMM-C 적용 예정