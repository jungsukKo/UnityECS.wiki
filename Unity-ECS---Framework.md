## World

유니티ECS는 복수개의 ECS프레임워크를 운영가능하다. 그래서 한 world는 한개의 ECS프레임워크를 의미한다. 이를 이용하면 유니티를 서버로도 개발가능 할 수 있을 것 같다.

## EntityManager

Entity 관련된 모든 것을 관장하는 클래스이다. 전의 GameObject 클레스와 같이 Entity를 생성,소멸 및 컴포넌트 데이터를 할당 삭제를 관장한다.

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