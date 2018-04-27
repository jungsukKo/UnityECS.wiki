## **1. ECS ( Entity - Component - System )란**

유니티는 현재 GameObject(Entity) + MonoBehavior(Component)를 이용해서 프로그래밍을 한다.  이 방식은 상속을 통해 하나의 클래스가 오브젝트를 정의하는 전 방식에서 벗어나 Entity가 컴포넌트의 구성으로 자신을 정의하는 새로운 개념으로 지난 10년동안 시장에서 가장 많이 쓰인 구조였다. 하지만 컴포넌트 자체가 상속이 가능한 구조에서 기존 OOP의 단점인 코드의 난독화 및 비대화, 집중화, 변경이 어려운 점, Update관리의 어려움 등이 그대로 남아 있었다.

이런 단점을 커버하기 위해 **Entity(객체)-Component(데이터,로직) 의 2원화된 관계를 Entity(객체)- Component(데이터) - System(로직) 으로 3원화 된 관계로 변화된 것이 ECS** 이다. 

그래서 보통 ECS는 MVVM이나 MVC같은 디자인패턴이란게 없다. ECS에서 로직은 오직 System만 가지고 있으며 인풋에 의해서만 결정되는 독립 함수이다.  이런 구조는 함수형 언어 (F#, 얼랭)와 닮았는데 이는 곧 한가지 방식의 구조로 강제된 디자인패턴을 의미하기도 한다.  그 덕분에 가독성/확장성이 좋으나 익숙해지기 전까지 로직을 짜는데 많은 연습이 필요하다. 

| |  EC ( Entity - Component )| ECS ( Entity - Component - System )|
| ------------- |:-------------:|:-----:|
| 아키텍쳐      | OOP (Object Oriented Programming) | DoD (Data Oriented Design) |
| Entity       | 프레임워크 데이타/로직 + Component컨테이너| Component컨테이너 |
| Component |데이타 + 로직| 데이타 |
| System |없음| 로직 |
| Updator|정해진프레임워크| 유동적 |

<br><br>
## **2. ECS의 장점**
ECS는 2가지 이유에서 사용된다. 바로 성능, 메모리, 구조적 이점이다.

### (1) 성능
먼저 성능이 외 좋아질까? 그것은 


<br><br>


## **3. 유니티 ECS 구조**
유니티는 ECS구조를 만들면서 기존 유니티와 호환성을 위해 여러가지 부가 기능을 만들었다. 물론 이 호환성을 위한 ECS기능들을 쓰면 ECS의 장점인 성능과 메모리부분은 모두 없어지지만 아직 기존 모든 시스템이 ECS로 다 옮겨가지 않았기때문에 부분적으로 호환구조를 만드는 것은 필요 불가결이다.

### [유니티ECS - Enitity](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)
### [유니티ECS - Component](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)
### [유니티ECS - System](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)