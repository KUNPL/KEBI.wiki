`KBTask` 는 런을 통틀어서 처음에 한번 불러오는 `Init()`함수와 이벤트마다 한번씩 불러오는 `Exec()` 함수가 있다. 따라서 사용자는 Init() 함수에서 여러 변수와 초기 값들을 설정하고 Exec() 함수에서 한 이벤트에서 실행할 코드를 작성해야 한다.

# Init()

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
함수가 끝날 때 정상적으로 초기화 작업을 마쳤다면 `true`를 출력하고, 문제가 있었다면 `false`를 출력하여 추가 작업을 사전에 방지한다.

### Input branch
Input branch는 기본적으로 `KBRun::GetBranch("[이름]")`으로 가져온다(기본 `TClonesArray`).

### Ouput branch
Ouput branch는 `KBRun::RegisterBranch("[이름]", [전달변수], [최종 저장 여부])` 함수를 통하여 설정한다. `[최종 저장 여부]`에 따라서 Output tree에 저장을 할 지 하지 않을 지 결정한다.

# Exec()

```c++
void EXDoSomethingTask::Exec(Option_t*)
{
  fChannelArray -> Clear("C");

  auto hit = (KBChannelHit *) fChannelArray -> ConstructedAt(0);
  hit -> SetID(0);
  hit -> SetTDC(0);
  hit -> SetADC(123.987);

  hit = (KBChannelHit *) fChannelArray -> ConstructedAt(1);
  hit -> SetID(1);
  hit -> SetTDC(1.1);
  hit -> SetADC(1000);

  hit = (KBChannelHit *) fChannelArray -> ConstructedAt(2);
  hit -> SetID(2);
  hit -> SetTDC(22);
  hit -> SetADC(8);

  cout << "  [" << this -> GetName() << "] Message from this task" << endl;
}
```

`Exec()`의 처음에는 무조건 output branch를 `Clear("C")` 해준다. 이후에 `TClonesArray::ConstructedAt([색인])`으로 컨테이너를 만들고 input 데이터를 이용하여(위 코드에서는 생략) 컨테이너를 채우면된다. `Exec()`는 이벤트 단위 이기 때문에 이 전에 ```input_tree -> GetEntry(event)```, 이 후에 ```output_tree -> Fill()``` 을 한다고 생각하면 된다.