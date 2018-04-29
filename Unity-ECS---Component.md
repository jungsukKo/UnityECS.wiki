<br>

## IComponentData 속성

순수 ECS시스템에서 쓰는 컴포넌트는 IComponentData 를 상속받는 밸류타입인 Struct다. class와 struct의 차이를 모르면 많은 버그를 생성할 것이다. 간단하게 말하면 struct는 int, float와 같은 밸류타입으로서 파라미터로 넘기거나 받을때 reference포인터를 넘기지 않고 값을 카피한다.  그래서 보통 컴포넌트 데이터를 조작할때는 1.읽고 2.바꾸고 3.쓰는 형식이 된다.

```csharp
var transform = group.transform[index]; // 읽는다.
transform.heading = playerInput.move; // 조작한다.
transform.position += deltaTime * playerInput.move * settings.playerMoveSpeed;
group.transform[index] = transform; // 쓴다.
```

<br>

## IComponentData 메모리 관리
유니티의 IComponentData 는 c#의 메니지드 코드로 관리생성된 오브젝트의 레퍼런스를 가지지 않는게 좋다. IComponentData 로 선언된 모든 데이타는 가비지 콜렉션에 추적이 안되는 유니티 고유 메모리에 있기 때문이다.

이 메모리 영역에서 같은 데이터컴포넌트끼리 어레이로 타이트하게 붙어있는다.  EntityArchetype 이라고 하여 ComponentType의 자체 어레이 구조체도 지원하는데, 이를 이용해서 한번에 여러 Entity를 생성할 수도 있다.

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
