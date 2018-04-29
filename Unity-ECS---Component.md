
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

실제 순수 ECS시스템에서 쓰는 컴포넌트는 IComponentData 를 상속받는 Struct다.
```csharp
struct MyComponent: IComponentData
{
    flaot pos;
    float velocity;
} 
```