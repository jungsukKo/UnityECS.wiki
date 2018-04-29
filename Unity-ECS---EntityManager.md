Entity 관련된 모든 것을 관장할 싱글톤 인스턴스이다. 전의 GameObject 클레스와 같이 Entity를 생성,소멸 및 컴포넌트 데이터를 할당 삭제를 관장한다.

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