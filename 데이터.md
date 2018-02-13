`KEBI`의 데이터 파일 구조는 아래의 구성으로 이루어진다.

- 파라미터 컨테이너 (`ParameterContainer`)

- 런 헤더 (`RunHeader`)

- **런** (`TTree`)
  - 이벤트0 (엔트리, `TClonesArray`)
    - 컨테이너0 (`TObject`, `KBContainer`)
    - 컨테이너1
    - 컨테이너2
    - ...
  - 이벤트1
  - 이벤트2
   - ...

## 파라미터 컨테이너 (`ParameterContainer`)
런을 돌리기 위해서 사용한 파라미터를 담고있다. 파일에 `ParameterContainer`라는 이름으로 저장한다.

## 런 헤더 (`RunHeader`)
런을 돌릴때 사용한 KEBI 버젼, 사용자, 이름, 번호 등의 기본적인 정보를 담고있다. 파일에 `RunHeader`라는 이름으로 저장한다.

## 런 (`data`)
런은 이벤트의 묶음이다. `KEBI`에서 하나의 런은 트리(`TTree`)로 이루어 진다. 파일에 `data`라는 이름으로 저장한다.

## 이벤트
이벤트는 충돌 이벤트, 디케이 이벤트 등 사용자가 보고자 하는 현상의 한 장면(?)을 의미한다. `KEBI`의 데이터 트리는 하나의 엔트리에 하나의 이벤트를 저장한다. 따라서 트리의 branch는 여러 컨테이너를 저장할 수 있는 `TClonesArray`를 사용한다. 즉, `TClonesArray` 하나가 하나의 이벤트를 의미한다.

## 컨테이너
`TClonesArray`는 branch 별로 한 이벤트에서 나오는 트랙, 힛, 스텝 등의 정보를 배열로 담는다. `KEBI`는 이러한 트랙, 힛, 스텝 등의 `정보`를 담기 위해서 컨테이너라는 틀을 만든다.

컨테이너(container) 혹은 포멧(format)은 TClonesArray에 담겨야 하기 때문에 TObject를 상속한다.

### 컨테이너 읽기
가령 TApple 컨테이너(클래스)가 input tree의 branch로 있고 그 이름이 "apple" 이라고 할 때, KBRun에서 이 브랜치를 가져오는 방법은 다음과 같다.
```c++
auto run = KBRun::GetRun();
run -> SetInputFile("file.root");
run -> Init();
TClonesArray *applArray = run -> GetBranchA("apple");
```
위는 다음 코드와 일치한다.
```c++
auto file = new TFile("file.root");
auto tree = (TTree *) file -> Get("data");
TClonesarray *appleArray = nullptr;
tree -> SetBranchAddress("apple", &appleArray);
```

### 컨테이너 저장하기
```c++
auto run = KBRun::GetRun();
run -> SetOutputFile("file.root");
run -> Init();
TClonesArray *applArray = new TClonesArray("TApple");
run -> RegisterBranch("apple", appleArray);
```
위는 다음 코드와 일치한다.
```c++
auto file = new TFile("file.root","recreate");
auto tree = new TTree("data");
TClonesArray *applArray = new TClonesArray("TApple");
tree -> Branch("apple", &appleArray);
```