유니티 ECS에서 System 이 2가지 방식으로 나뉜다. <br>
멀티스레드 방식의 순수 ECS 시스템인 JobComponentSystem 과 <br>
레거시 코드와 호환성을 위해 만든 싱글쓰레드 방식의 ComponentSystem이다.

<br>

## 실행방식

메인스레이드에서 로직이 직접 실행되는 **ComponentSystem**같은 경우 OnUpdate() 함수에서 직접 로직이 존재하며 시스템이 필요한 컴포넌트 조건을 정의한 구조체를 [Inject] 라는 기능을 이용해서 업데이트 할 컴포넌트들을 가지고 온다.
```csharp
class MySystem : ComponentSystem
{
    // 이 시스템이 업데이트할 컴포넌트를 조건을 정의한 구조체
    public struct Group { 
        [ReadOnly]
        public ComponentDataArray<Position> Position; 
    }
    
    // 그룹으로 정의한 조건은 Inject 기능을 이용해서 자동으로 골라진다.
    [Inject] private Group m_Group; 

    // 로직이 업데이트 함수에 직접 있다.
    protected override void OnUpdate() {     
        for (int i = 0; i != m_Group.Length; i++)
            ;
    }
}
```

**JobComponentSystem** 같은 경우는 IJobProcessComponentData 인터페이스를 구현한 구조체를 이용하며, 로직은 이 구조체의 Excute()함수에 존재한다.  OnUpdate()함수에서 이 구조체를 잡스케줄러에 등록함으로서 ECS가 자동적으로 멀티스레딩 업데이트를 한다.
```csharp
class MySystem : JobComponentSystem
{
    // 이 시스템이 업데이트할 컴포넌트들 조건을 정의한 구조체
    struct RotationSpeedRotation : IJobProcessComponentData<Position, RotationSpeed>
    {
        public float dt;
        // 로직은 IJobProcessComponentData 의 Excute()에 존재
        public void Execute(ref Rotation rotation, [ReadOnly]ref RotationSpeed speed)   {
            rotation.value = math.mul(math.normalize(rotation.value), math.axisAngle(math.up(), speed.speed * dt));
        }
    }
    
    // 메인스레드는 스케줄링만 하고 실제 실행은 워크쓰레드들인 Job에서 처리된다.
    protected override JobHandle OnUpdate(JobHandle inputDeps) {
        var job = new RotationSpeedRotation() { dt = Time.deltaTime };
        return job.Schedule(this, 64, inputDeps);
    } 
}
```
<br>

## 두 시스템의 차이 

ㅎㅎㅎ