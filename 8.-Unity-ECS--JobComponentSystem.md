유니티 ECS에서 System 이 2가지 방식으로 나뉜다. 멀티스레드 방식의 JobComponentSystem 과 싱글쓰레드 방식의 ComponentSystem이다.

## JobComponentSystem 이란?

JobComponentSystem 은 Burst 컴파일러의 도움으로 멀티스레드로 업데이트 된다. 당연히 사용방법과 구조가 ComponentSystem가 완전히 다르다.  ComponentSystem 같은 경우는 로직이 ComponentSystem안의 OnUpdate()에 있지만  프레임워크의 시스템인 JobComponentSystem 사용하려면 IComponentData 만 컴포넌트로 쓸 수 있다. 여기서는 JobComponentSystem만 설명하겠다.

<br>

## 동작방식

1 - JobComponentSystem 상속받아 만든 각 시스템들은 메인스레드에서 EntityManager가 관리하며 매 프레임마다 정리된 업데이트 순서대로 OnUpdate 가 한번씩 불려진다. 

2 - 각 시스템의 OnUpdate()함수에서는 수행할 로직이 있는 IJobProcessComponentData의 Excute()함수들이 Job시스템에 스케줄링 되고 내부에서 데이타들의 의존성여부와 시스템의 업데이트 순서에 따라 워크쓰레드에 해당하는 잡들에서 로직이 수행된다. 

당연히 데드락을 피하기 위해 잡을 스케줄하는 job.Schedule()과 JobHandle.Complete() 호출은 메인스레드에서만 가능하다. 결국 이 구조는 IOCP와 같이 한개의 매니징스레드와 다수의 워킹스레드를 분리한 업데이트 방식으로, 이 구조 덕분에 메인스레드는 지연없이 모든 시스템을 업데이트하는 것이다.

<br>

## Update 순서

모든 시스템의 업데이트는 기본적으로 메인스레드에서 관리하며 버스팅방식 멀티스레이드이다. 기본적으로 각 시스템의 제한과 최적화 패스에 의해서 자동 결정되는데 다음과 같은 attribute를 추가함으로서 시스템간의 업데이트 순서를 조정가능하다. 

```csharp
[UpdateBefore(typeof(OtherSystem))] 
class MySystem : JobComponentSystem
```

여러 시스템들을 그룹으로 묶어서 같이 관리할 수 도 있다. 
```csharp
public class UpdateGroup

[UpdateBefore(typeof(OtherSystem))] 
[UpdateInGroup(typeof(UpdateGroup))]
class MySystem : JobComponentSystem
```
한 시스템이 여러 그룹에 속하는 것도 가능하다.

<br>

## 자동 의존성 관리를 하는 IJobProcessComponentData

JobComponentSystem에서는 멀티스레드의 가장 큰 어려움인 의존성 및 무결성 관리를 자동적으로 하기 위한 구조가 있다. 워크쓰레드(job)를 통한 버스팅방식의 멀티스레드 업데이트이므로, 다른 시스템이 할당된 잡이라도 같은 컴포넌트데이타를 읽는 경우가 있는데 이를 안전하게 제어해야 하기 때문인다.

이를 처리하는게 이 인터페이스를 상속받은 구조체를 선언할때 Templete으로 사용 컴포넌트데이터들을 선언하고 실제 로직이 들어가는 Excute함수의 입력파라미터를 표현할때 리드만 할건지 라이팅을 할건지 선언한다. 이렇게 데이터의 접근방법을 선언하면 프레임워크가 자동적으로 정리해서 잡에 할당한다.
```csharp
public class RotationSpeedSystem : JobComponentSystem
{
    [ComputeJobOptimization]
    struct RotationSpeedRotation : IJobProcessComponentData<Rotation, RotationSpeed>
    {
        public float dt;
        public void Execute(ref Rotation rotation, [ReadOnly]ref RotationSpeed speed){
            rotation.value = math.mul(math.normalize(rotation.value), math.axisAngle(math.up(), speed.speed * dt));
        }
    }

    // Any previously scheduled jobs reading/writing from Rotation or writing to RotationSpeed 
    // will automatically be included in the inputDeps dependency.
    protected override JobHandle OnUpdate(JobHandle inputDeps)
    {
        var job = new RotationSpeedRotation() { dt = Time.deltaTime };
        return job.Schedule(this, 64, inputDeps);
    } 
}
```
<br>

## Sync 포인트

메인스레드와 실제 로직이 돌아가는 잡스레드들이 나뉘어져 있으므로 엔터티의 생성 소멸 및 콤퍼넌트를 추가하고 지우는데 동기를 위한 접점이 존재한다. 당연히 이런 로직을 막 실행하면 시스템은 모든 스케줄된 잡이 끝난다음 실행 할 수밖에 없어 랙이 발생한다. 이런 경우를 막기위에 EntityCommandBuffer를 이용해서 CreateEntity같은 랙을 발생하는 명령어는 예약해서 수행하는게 좋다.

<br>

## 디펜던시 Injection

## PlayerLoop

기본적으로 유니티는 ECS시스템과 함계 유저가 직접 업데이트관리를 할 수 있게 PlayerLoop 라는 구조를 만들고 있다. 하지만 아직 Experimental 이라서 사용을 자제하는게 좋을 것 같다. UnityEngine.Experimental.LowLevel 아래에 PlayerLoop 와 PlayerLoopSystem 이 있다. 이것을 이용하면 업데이트 구조자체도 바꿀수도 있고 내가 만들수도 있지만 완성은 조금 많이 남은 것 같다.