EC구조에서는 기존 Entity에 해당하는 GameObject가 상당한 로직을 가지고 있었다. Component에 해당하는 Monobehavior의 컨테이너 역활만이 아니라 transfrom 같은 데이터와 미리 정의된 여러 함수와 이벤트 시스템 등의 로직까지 가지고 있어 그 자체만으로도 상당한 크기와 부하를 가지고 있었다.  하지만 ECS에서 Entity는 단지 Component들의 컨테이너 역활만을 가지며 이름조차 없는 ID이다.

#### GameObject를 Entity로 쓰기

  유니티는 호환성을 유지하기 위해 기존 GameObject역시 Entity로 사용가능하게 GameObjectEntity 라는 Monobehavior를 추가하였다. 이것을 추가한 GameObject는 OnEnable()함수에서 EntityManager에 등록되서 Entity로서 사용 가능하다.