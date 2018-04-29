<br><br>
## **1. ECS ( Entity - Component - System )란**
<br>
유니티는 현재 GameObject(Entity) + MonoBehavior(Component)를 이용해서 프로그래밍을 한다.  이 방식은 상속을 통해 하나의 클래스가 오브젝트를 정의하는 전 방식에서 벗어나 객체가 컴포넌트의 구성으로 자신을 정의하며 지난 10년동안 시장에서 가장 많이 쓰인 구조였다.
하지만 Monobehavior 자체가 상속이 가능한 구조에서 기존 OOP의 단점인 코드의 난독화 및 비대화, 집중화, 변경이 어려운 점, Update관리의 어려움 등이 그대로 남아 있었다.  이런 단점을 커버하기 위해 **Entity(객체)-Component(데이터,로직) 의 2원화된 관계를 Entity(객체)- Component(데이터) - System(로직) 으로 3원화 된 관계로 변화된 것이 ECS** 이다. 

<br><br>
**[Entity]** 
> 단순한 Component들의 컨테이너이며 이름조차 없다. 그 외에 아무것도 아니다. EC에서처럼 업데이트 단위의 주체도 아니며 자신이 데이터나 로직을 가지고 있지 않다.

**[Component]** 
> 데이터 컨테이너다. EC에서는 로직과 데이터를 가지고 있는데 클래스라서 상속까지 되어 구조가 산으로 가버리는 경우가 많다. 하지만 ECS에서는 그냥 데이터 덩어리다. 아무런 데이터도 가지지 않고 이름만 가진 컴포넌트를 이용해 Entity의 Tag용으로 사용하기도 한다.  

> Unity는 이 컴포넌트에 한가지 룰을 더 추가하였는데 그건 Component는 메모리 얼라인된 구조라는 것이다. 이것은 빠른 인덱싱과 캐싱률을 높이기 위한 방법으로 데이터는 메모리 블럭이라는 것을 더욱 확고하게 한 조치이다. 그래서 c#이지만 매니지드 클래스가 아니며 오직 밸류타입인 Struct와 NativeContainers만 사용가능하다.

**[SYSTEM]** 
> EC에서는 없던 구조이다. 로직만이 존재하는 코드로 업데이트를 하는 함수만으로 구성된다. 데이터가 없고 인스턴스가 아니라서 싱글턴 인스턴스의 함수나 Static 함수라고 생각하는게 좋다. 

> 자신의 데이터나 상태가 없이 오직 입력을 Component로만 받아 처리하는 단일 조건을 가진 이런 함수 구조는 함수형 언어 (F#, 얼랭)와 닮았는데 이는 곧 한가지 방식의 강제된 디자인패턴을 의미하기도 한다. 이로 인해 ECS는 MVVM이나 MVC같은 디자인패턴이란게 없는 패러다임 쉬프트라고 한다. 그 덕분에 가독성/확장성이 좋으나 익숙해지기 전까지 로직을 짜는데 많은 연습이 필요하다.
```csharp
// EC구조에서는 오브젝트 단위로 정해진 규약만큼 여러번 Entity의 모든 컴포넌트를 업데이트 한다.
foreach( object o in list )
     o.PreUpdate()
foreach( object o in list )
     o.Update()
foreach( object o in list )
     o.LateUpdate()
```
```csharp
// ECS구조는 시스템 단위로 업데이트를 한다
foreach( System c in Systemlist )
     C.Update()

class ExampleSystem {
     void Update(){
         list l = GetEntities<Group>(); // 시스템의 조건에 맞는 모든 Entity를 가지고 온다.
         foreach (var e in l )
             ;//로직 부분
     }
}
```
**[Unity의 SYSTEM]** 
> 위에 컴포넌트와 시스템의 구조를 보면 한가지 용어가 떠오른다. 학부때 많이 배우던 SIMD (Single instruction multiple data)다. 여기서 당연히 SI에 해당하는 부분이 System이고 MD가 Component이다. 유니티는 데이터인 Component가 메모리 얼라인된 블럭이라는 조건을 강제했다. 이로 인해 옛날 OpenMP라이브러리로 for루프를 간단히 멀티쓰레딩한것과 같이 유니티는 멀티스레드로 System업데이트를 하며 이를 위해 Burst Compiler라는 것을 만들었다.  


<br><br>
## **2. EC 와 ECS 구조 비교**

| |  EC ( Entity - Component )| ECS ( Entity - Component - System )|
| ------------- |:-------------:|:-----:|
| 아키텍쳐      | OOP (Object Oriented Programming) | DoD (Data Oriented Design) |
| Entity       | 프레임워크 데이타/로직 + Component컨테이너| Component컨테이너 |
| Component |데이타 + 로직| 데이타 |
| System |-| 로직 |
| Update|오브젝트단위로 모두 여러번 호출|시스템단위로 실제돌아가는 것만 추려서 호출|
| 메모리사용 |컴포넌트 자체에 이미 방대한 데이터와 가상테이블이 붙어있으며 메모리가 여기저기 퍼져있고 Entity에 의존적이라 재사용이 힘듬|최소한의 정의한 데이터만 메모리 얼라인 되고 객체에 의존적이지 않아 재사용 용의|
| 멀티스레드|직접 만들어야하며 힘들다|엔진이 자동으로 처리|
| 프로파일링|하나하나 손으로 해야함|메모리,로직 부하 모두 자동|
| 테스트로직|객체간의 연관관계로 힘들다|로직이 데이터에만 의존적이라 쉬움|
| 장점|최조 구현이 빠르다|가독성이 높으며 변경이 쉽고 성능이 좋다|
| 단점|가독성이 낮으며 변경이 어렵고 성능이 나쁘다|최초 구현이 느리다|

<br><br>
## **3. 누가 ECS를 써야 하나**
**[프로파일링이 필요한 대형게임]** 
> 함수 하나하나 객체 하나하나 추적해가면서 만들어야 할 때 ECS의 자동 프로파일링 기능은 엄청난 효과를 발휘한다 

**[인력교체나 기획의 변경이 예상될때]** 
> ECS구조의 장점인 높은 가독성과 쉬운 변경

**[메모리와 성능 이슈가 생길때]** 
> 렌더스레드대비 메인스레드가 느리거나 메모리가 부족할 때

**[모바일]** 
> 빠른 로직처리와 적은 메모리사용은 모바일의 낮은 대역폭의 한계를 극복하고 발열로 인한 쓰로틀링을 막아준다

**[대형게임을 만드는데 경험부족]** 
> 대형 게임을 처음 만들게 되어 큰 게임을 위한 디자인패턴 경험이 없을 경우

**[코드 리뷰를 하는 팀]** 
> 데이터(선언)와 시스템(로직)만 있는 구조라서 서로 코드 리뷰가 쉽다


<br><br>
## **4. 유니티 ECS 구조**
유니티는 ECS구조를 만들면서 기존 유니티와 호환성을 위해 여러가지 하이브리드 기능을 만들었다. 물론 이 호환성을 위한 ECS기능들을 쓰면 ECS의 장점인 성능과 메모리부분은 모두 없어지지만 아직 기존 모든 시스템이 ECS로 다 옮겨가지 않았기때문에 부분적으로 호환구조를 만드는 것은 필요 불가결이다.

### [유니티ECS - Enitity](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)
### [유니티ECS - Component](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)
### [유니티ECS - System](https://github.com/jungsukKo/UnityECS/wiki/Unity-ECS%EA%B5%AC%EC%A1%B0)