`KBTask` 는 런을 통틀어서 처음에 한번 불러오는 `Init()`함수와 이벤트마다 한번씩 불러오는 `Exec()` 함수가 있다. 따라서 사용자는 Init() 함수에서 여러 변수와 초기 값들을 설정하고 Exec() 함수에서 한 이벤트에서 실행할 코드를 작성해야 한다.

### Init()

```c++
bool EXDoSomethingTask::Init()
{
  auto run = KBRun::GetRun();

  auto par = run -> GetParameterContainer();
  fMyParameter = par -> GetParInt("my_parameter"); // parameter

  fStepArray = (TClonesArray *) run -> GetBranch("MCStep0"); // input

  fHitArray = new TClonesArray("KBChannelHit", 100); // output
  run -> RegisterBranch("Channelhit", fHitArray, true);

  return true;
}
```

`Init()`에서 해주어야 할 작업 보통 3가지다.
1. 파라미터 설정
1. Input branch 가져오기
1. Ouput branch 세팅하기

### Input branch
Input branch는 기본적으로 `KBRun::GetBranch("[이름]")`으로 가져온다(기본 `TClonesArray`).

### Ouput branch
Ouput branch는 `KBRun::RegisterBranch("[이름]", [전달변수], [최종 저장 여부])` 함수를 통하여 설정한다. `[최종 저장 여부]`에 따라서 Output tree에 저장을 할 지 하지 않을 지 결정한다.