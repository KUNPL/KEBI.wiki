## 준비
1. [ROOT](https://root.cern.ch) 버젼 6+
1. [Git](https://git-scm.com/book/ko/v1/시작하기)
1. Geant4 (옵션)

## KEBI 소스를 가져오기
```bash
> git clone https://[github-id]@github.com/KUNPL/KEBI.git
```

## 환경변수 $KEBIPATH 설정하기
```bash
> echo 'export KEBIPATH='[/path/to/KEBI]'' >> ~/.bash_profile
```
혹은 bash_profile을 열어서 KEBIPATH를 소스의 위치로 초기화 한다.
```bash
> vi ~/.bash_profile
```
```bash
export KEBIPATH='/path/to/KEBI'
```

## .rootrc 설정
```bash
> echo 'Rint.Logon: $(KEBIPATH)/macros/rootlogon.C' >> ~/.rootrc
```
혹은 .rootrc 를 열어서 아래와 같은 줄을 추가한다.
```bash
> vi ~/.rootrc
```
```bash
Rint.Logon: $(KEBIPATH)/macros/rootlogon.C
```
이 과정은 root를 실행 할 때, root logon 메크로를 불러와서 KEBI 라이브러리를 추가한다.
위 root를 실행할 때 마다 항상 KEBI 라이브러리를 불러온다. 만약에 이 과정을 제거 하려면 .rootrc에서 이 줄을 주석 처리 하거나 제거하면 된다.
```bash
#Rint.Logon: $(KEBIPATH)/macros/rootlogon.C
```

## 컴파일
build 폴더를 만들고 들어간다.
```bash
> mkdir build
> cd build
```
cmake, make:
```bash
> cmake ..
...
> make
...
[100%] Built target KEBI
```

## 확인하기
KEBI가 정상적으로 컴파일 되었다면 루트를 실행하였을 때 `"KEBI Library Loaded"`라는 메시지가 나온다.
```bash
> root
KEBI Library Loaded
root [0]
```

## 컴파일 정보
루트 명령창에서 KBRun::PrintKEBI()라고 치면 다음과 같이 컴파일 정보를 볼 수 있다.
```bash
root [0] KBRun::PrintKEBI()
=========================================================
[KEBI] Compiled Information
---------------------------------------------------------
  KEBI Version       : master.80.ccbd435
  GETDecoder Version : .
  KEBI Host Name     : nuclear.korea.ac.kr
  KEBI User Name     : lamps
  KEBI Path          : /home/lamps/KEBI
=========================================================
root [1] 
```