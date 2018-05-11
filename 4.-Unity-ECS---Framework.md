## World

유니티ECS는 복수개의 ECS프레임워크를 운영가능하다. 그래서 한 world는 한개의 ECS프레임워크를 의미한다. 이를 이용하면 유니티를 서버로도 개발가능하며 예제 역시 준비중이다. 

현재는 자동으로 하나의 싱글 월드가 Unity.Entities.AutomaticWorldBootstrap 에 의해 생성된다. UNITY_DISABLE_AUTOMATIC_SYSTEM_BOOTSTRAP 디파인으로 자동생성 월드를 끄고 여러개의 월드를 생성 관리할 수 있다.

<br>

## EntityManager

월드 당 하나씩 있는 Entity 관련된 모든 것을 관장하는 클래스이다. 전의 GameObject 클레스와 같이 Entity를 생성,소멸 및 컴포넌트 데이터를 할당 삭제를 관장한다.

```csharp
var entity = EntityManager.CreateEntity();

// 컴포넌트 할당,삭제
EntityManager.AddComponent(entity, new MyComponentData());
MyComponentData myData = EntityManager.GetComponentData<MyComponentData>(entity);
EntityManager.SetComponentData(entity, myData);
EntityManager.RemoveComponent<MyComponentData>(entity);

// 쿼리
bool has = EntityManager.HasComponent<MyComponentData>(entity);
bool has = EntityManager.Exists(entity);

// 생성, 소멸
var instance = EntityManager.Instantiate(entity);
EntityManager.DestroyEntity(instance);

```