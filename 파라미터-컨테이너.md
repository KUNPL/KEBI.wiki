KBParameterContainer 클래스는 <[파라미터 이름], [파라미터 값]>의 리스트로 파라미터 타입은 Bool_t, Int_t, Double_t, TString 4가지가 지원 된다. 
파라미터 파일을 `AddFile([파일 이름])`로 추가 할 수 있다. 파라미터 파일이름 또한 파라미터로 저장된다. 파라미터 파일의 형식은 다음과 같다:

```sh
#[주석]
[파라미터 이름] [타입 이니셜] [값] #[주석]
```
- **파라미터 이름**: 파라미터 이름은 스페이스 없이 입력해야 하며 다른 데이터 타입이라도 중복되는 이름은 허용되지 않는다.
- **타입 이니셜**
  + **b**(Bool_t)
  + **i**(Int_t)
  + **d**(Double_t)
  + **s**(TString)

따로 파라미터를 넣어줄 때는 `SetPar([파라미터 이름], [파라미터 값])`를 사용한다.
주석은 `#`를 사용한다.

### 예제 파일
```bash
#example parameter file
worldSize    d  1000   # [mm]
nTbs         i  512
specialFile  s  /path/to/specialFile.dat  #special
```

### 예제 매크로
```c++
void parameters()
{
  auto par = new KBParameterContainer();
  par -> AddFile("example.par");
  par -> SetPar("example_bool",true);
  par -> Print();
}
```
실행결과:
```bash
> root parameter.C 
Hello KEBI!
root [0] 
Processing parameters.C...
Adding parameter file /somewhere/example.par
[ParameterContainer] List of parameters :
  INPUT_PARAMETER_FILE0      s  /somewhere/example.par
  worldSize                  d  1000
  nTbs                       i  512
  specialFile                s  /path/to/specialFile.dat
  example_bool               b  true
root [1]
```