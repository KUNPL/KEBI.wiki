**KBRun**은 프로그램을 총괄하는 클래스이며 ROOT의 **TTask** 클래스를 상속받아 그 기능을 그대로 이용한다. **TTask** 기능 이외에 단순히 파일을 읽어서 이벤트를 그리거나 분석하는 용도로도 사용할 수 있다.

# 1. 생성
```c++
auto run = new KBRun();
```

# 2. 입력 값
### RunID
런 번호, 프로그램에 영향을 미치지 않으며 특정 테스크에서 사용하지 않는 한 필요하지 않다. Input 파일의 RunHeader에 RunID가 있다면 자동으로 세팅된다.
`SetRunID([번호])`로 입력하고, `GetRunID()`로 값을 받는다.
``` c++
run -> SetRunID(0);
```

### Parameter File
런에서 사용하는 파라미터 리스트를 담은 파일. Output 파일을 사용한다면 이 파라미터 리스트는 ParameterConatainer라는 KEY로 저장된다.
Input 파일을 사용한다면 ParameterContainer를 따로 생성하지 않아도 Input 파일의 ParameterContainer를 사용한다. `AddParameterFile([파일이름])`으로 파일을 넣어준다. 파일의 경로가 절대 경로가 아닌 경우 `KEBI/input/`, 다음 런을 실행하고 있는 폴더 순으로 파일을 찾는다. 저장된 Output 파일을 열어서 `ParameterContainer -> Print()`로 리스트를 확인 할 수 있다.
``` c++
run -> AddParameterFile("example.par");
```

### Input, Output 파일
Input과 Output 파일은 root 파일로, KBRun에서 런을 돌릴 때 넣어주거나 생성되는 파일이다. 기본적으로 세가지 KEY를 가지고 있다.
- **RunHeader**: 런에서 사용한 KEBI 정보와 런 정보를 가지고 있다. `RunHeader -> Print()`로 확인한다. 
- **ParameterContainer**: -
- **Data Tree**: KBRun에 넣어준 Task에서 생성된 데이터를 저장하고 있는 **TTree**. 하나의 Entry가 하나의 이벤트로 이루어져 있으며  Branch는 **TClonesArray** 형태로 저장된다.
`AddInputFile([파일이름])`, `AddOutputFile([파일이름])`으로 파일을 지정한다. 파일의 경로가 절대 경로가 아닌 경우 `KEBI/data/`에서 파일을 찾거나 생성한다. 파일이름의 `.root`를 생략할 수 있다. Input과 Output파일은 필요하지 않은경우 설정하지 않아도 된다.
```c++
run -> AddInputFile("example.in");
run -> SetOutputFile("example.out");
```
Output 파일은 RunID가 설정되어 있을 경우 OutputFile은 자동으로 생성된다. 이때 태그를 설정하여 같은 런 이지만 다른 용도의 파일을 구분 할 수 있다.
```c++
run -> SetTag("test_run");
```

### Detector
검출기 클래스는 **KBRun**의 필수 요소이다. **KBRun**는 **KBDetector**를 상속하는 검출기 클래스를 입력으로 넣어주어야 하며 `AddDetector([검출기 포인터])`를 이용한다.
```c++
run -> AddDetector(new KBDetector());
```

### Task
각 이벤트 마다 데이터를 입력받아 원하는 형태의 데이터로 저장하기 위해서 Task를 사용하며 `Add([Task 포인터])`. 넣어주는 순서에 의존적이다. 예를 들어서 `Task1`이 `data0`을 받아서 `data1`을 생성하고, `Task2`가 `data1`을 받아서 `data2`를 생성한다고 할 때 반드시 `Task1`을 `Task2`보다 먼저 추가해야 한다.
``` c++
run -> Add(new Task1());
run -> Add(new Task2());
```

# 3. 초기화
입력값을 모두 넣어주고 초기화를 할 때는 `Init()`으로 초기화를 해준다. 이때 에러가 나면 런을 실행할 수 없으므로 에러 메세지를 잘 읽고 무엇이 문제인지 파악하자. 
```c++
run -> Init();
```

# 4. 런
런은 3가지 방법으로 실행할 수 있다.
- **Run()**: Input 파일의 모든 이벤트에 대해서 런을 실행한다.
- **RunSingle([번호])**: [번호]에 해당하는 이벤트 번호만 런을 실행한다.
- **RunInRange([처음],[끝])**: [처음]에 해당하는 이벤트 번호부터 [끝]에 해당하는 이벤트 번호까지 런을 실행한다.

런이 끝나면 자동으로 ROOT가 종료되며 런 정보를 프린트 한다.


## 4-1. 런 예제
```c++
void example_run()
{
  auto run = new KBRun();

  run -> SetRunID(0);
  run -> SetInputFile("example_input.root")
  run -> SetOutputFile("example_output.root")
  run -> AddParameterFile("example.par");
  run -> AddDetector(new ExampleDetector());

  run -> Add(new ExampleTask1());
  run -> Add(new ExampleTask2());
  ...
  
  run -> Init();
  run -> Run();
}
```
(위 코드는 흐름을 설명하는 예제일 뿐이며 돌아가지 않는다.)

# 5. Input 파일 읽기
초기화 이후에 런을 실행하지 않고 Input 파일을 읽을 수 있다. Branch는 `GetBranch([Branch 이름])`로 가져오며 TObject 형태로 리턴 한다. 이벤트의 개수는 `GetEntries()`, 이벤트를 가져오는 법은 `GetEntry([이벤트 번호])`이다. 기본 TTree 와 동작방법이 같다.

## 5-1. Input 파일 읽기 예제
```c++
void read()
{
  auto run = new KBRun();

  run -> SetInputFile("example_input.root")
  run -> AddDetector(new ExampleDetector());
  run -> Init();

  auto example_array = (TClonesArray *) run -> GetBranch("branch_name");
   
  cout << "number of events: " << run -> GetEntries() << endl;
  run -> GetEntry(0);

  cout << "number of example elements: " << example_array -> GetEntries() << endl;
  auto element = (ElementClass *) example_branch -> At(19);
  ...
}
```