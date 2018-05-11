<br>

## IComponentData 속성

순수 ECS시스템에서 쓰는 컴포넌트는 IComponentData 를 상속받는 밸류타입인 Struct다. class와 struct의 차이를 모르면 많은 버그를 생성할 것이다. 간단하게 말하면 struct는 int, float와 같은 밸류타입으로서 파라미터로 넘기거나 받을때 reference포인터를 넘기지 않고 값을 카피한다.  그래서 보통 컴포넌트 데이터를 조작할때는 1.읽고 2.바꾸고 3.쓰는 형식이 된다.

```csharp
public struct ExampleComp : IComponentData {
    public float Value;
}

var comp = group.ExampleComp[index]; // 읽는다.
comp.Value += deltaTime * 0.5f; // 조작한다.
group.ExampleComp[index] = comp; // 쓴다.
```

<br>

## IComponentData 메모리 관리

IComponentData 로 선언된 모든 데이타는 가비지 콜렉션에 추적이 안되는 유니티 고유 메모리영역에 어레이로 타이트하게 붙여 관리하고 있기 때문에 c#의 메니지드 코드로 관리생성된 오브젝트의 레퍼런스를 가지지 않는게 좋다.  이렇게 모든 컴포넌트들을 스트림형태의 메모리블럭으로 관리하기 위해 각 컴포넌트는 EntityArchetype 에 링크되어 있다. EntityArchetype는 ComponentType을 관리하는 자체 어레이 구조체로서, 이를 이용해서 한번에 여러 Entity를 생성/소멸/사용 할 수도 있다.

또한 ComponentDataArray 라는 이터레이터가 있는데 보통 시스템이 컴포넌트를 관리할 때 많이 사용한다. 이것은 한 컴퍼넌트타입의 ComponentGroup조건을 만족하는 EntityArchetypes를 모두 이터레이션하여 리스트를 어레이로 관리하게 된다.

<br>

## ISharedComponentData

컴포넌트중에는 여러 Entity가 공유하는 컴포넌트도 있다. 예를 들면 같은 우주선 10개를 만든다면 각 우주선의 트랜스폼은 개별 데이터지만 메쉬나 머터리얼같은 데이터는 모두 동일한 것을 쓸 것이다.  공유콤퍼넌트를 가진 Entity들은 메모리상으로 같은 공간에 몰려 구르핑되고 레러펀스 카운트만 올라가므로 이터레이션이 빠르지만 공유데이터를 변경하면 모든 사용 엔터티가 다른 메모리블럭으로 카피될 수 있으니 자제해야 한다.

```csharp
[System.Serializable]
public struct MeshInstanceRenderer : ISharedComponentData{
    public Mesh                 mesh;
    public Material             material;
}
```
<br>

## ComponentGroup

ㅎㅎㅎㅎㅎ

<br>

## 호환성을 위한 코드

유니티에서는 호환성을 위해 기존 MonoBehavior를 컴포넌트로 쓸 수 있다. 이 경우 System은 ComponentSystem 만이 사용가능하다.
```csharp
﻿class Rotator : MonoBehaviour{
    public float Speed;
}

class RotatorSystem : ComponentSystem{
    // 이 시스템이 업데이트할 컴포넌트의 조건을 명시한다.  Rotator같은 MonoBehavior도 사용가능
    struct Group{
        Transform Transform;
        Rotator   Rotator;
    }    

    override protected OnUpdate(){
        float deltaTime = Time.deltaTime; // 캐싱

        // ComponentSystem.GetEntities<Group> 으로 조건이 맞는 모든 Entity를 가지고 온다.
        foreach (var e in GetEntities<Group>())
            e.Transform.rotation *= Quaternion.AxisAngle(e.Rotator.Speed * deltaTime, Vector3.up);
    }
}
```
