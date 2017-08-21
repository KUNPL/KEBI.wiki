## 더미 만들기
예를 들어 사용자가 `muzi` 라는 이름과 `MZ`라는 약자를 가진 프로젝트를 시작하려고 한다고 하자.
새로운 프로젝트를 시작할 때는 가장 먼저 `master` 브랜치와 겹치지 않게 새로운 브랜치를 만든다.

```bash
> git checkout -b muzi
```

더미 폴더와 파일을 만드려면 $KEBIPATH/macros/ 의 `make_project.sh` 배쉬 매크로를 돌린다. 이때 매개변수로 프로젝트 이름과 클래스명 앞에 붙일 약자를 같이 입력한다(muzi, MZ).

```bash
> cd $KEBIPATH/macros/
> sh make_project.sh muzi MZ
```

같은 폴더에 project_muzi/ 라는 폴더가 생겼을 것이다. 이 폴더를 `$KEBIPATH/` 로 옮긴다.

```bash
> mv project_muzi $KEBIPATH
```

더미 폴더 안에는 4개의 폴더가 들어있으며 그 내용은 아래와 같다.

1. __detector/__
   - LinkDef.h
   - MZDetector.cc
   - MZDetector.hh
   - MZDetectorPlane.cc
   - MZDetectorPlane.hh
1. __geant4/__
   - MZDetectorConstruction.cc
   - MZDetectorConstruction.hh
1. __macros/__
   - doSomething.C
   - dummy.par
   - eve.C
   - muzi.mc.cc
   - run_geant4.mac
   - vis.mac
1. __task__
   - LinkDef.h
   - MZDoSomethingTask.cc
   - MZDoSomethingTask.hh


### Geant4를 사용할 경우
> 참고: [오픈튜토리얼스 Geant4 가이드](https://opentutorials.org/module/2275)

프로젝트를 시작할 때 Geant4를 사용하려면 `geant4/` 폴더안의 __MZDetectorConstruction__ 클래스를 채워야 한다. 이때 [KEBIDetectorConstruction.cc](https://github.com/KUNPL/KEBI/blob/master/source/geant4/KBDetectorConstruction.cc)의 22번째 줄 과 같이 __runManager__를 가져와서 사용자가 디텍터로 사용하고자 하는 physical volume을 `KBG4RunManager::SesitiveDetector(pvp)`로 (83번째 줄과 같이) 설정해 주어야 한다. 이렇게 설정이 된 볼륨안에서 생성된 스텝은 그 볼륨의 __copyNo.__로 분류되어 데이터가 저장된다. 따라서 최상위 월드를 포함한 모든 physical volume은 반드시 서로 다른 __copyNo.__를 사용해야 한다.

__MZDetectorConstruction__ 이 외의 클래스는 __KEBI__의 기본 클래스를 사용하면 되며 __Geant4__ 메인 프로그램은 `macros/muzi.mc.cc`에 예시로 만들어져 있다. 특별한 경우가 아니면 이 파일을 고칠 일이 없다. 시뮬레이션에 필요한 파라미터는 `vis.mac`과 `run_geant4.mac` 매크로안에서 고칠 수 있다. 빌드를 하면 `muzi.mc.g4sim` 이라는 실행파일이 나오는데 매크로 없이 돌리면 `vis.mac`을 사용하여 event display를 띄워주고 그냥 돌리려면 `run_geant4.mac` 와 같은 매크로를 사용하면 된다. 매크로에 적어야 할 __필수 설정__은 `/run/SetOutputFile`(결과 파일 이름)과 `/run/SetGeneratorFile`(이벤트 제너레이터 파일)이다. 이벤트 제너레이터 파일의 포멧은 다음 [KBMCEventGenerator 헤더](https://github.com/KUNPL/KEBI/blob/master/source/geant4/KBMCEventGenerator.hh)에 설명되어 있으며 예시로 주어진 `$KEBIPATH/input/IQMD_short.gen` 를 참고하면 된다.

## 빌드
`$KEBIPAH/CMakeList.txt` 를 열어서   
`list(APPEND KEBI_SOURCE_DIRECTORY_LIST` 아래 `project_muzi/detector`와 `project_muzi/task`를 추가 하고  
`list(APPEND KEBI_GEANT4_DIRECTORY_LIST` 아래 `project_muzi/geant4`,  
`list(APPEND KEBI_GEANT4_EXECUTABLE_LIST` 아래 `project_muzi/muzi.mc.cc` 를 추가한다.

```cmake
#---Add source directories. Directory should be under "/path/to/KEBI/"
list(APPEND KEBI_SOURCE_DIRECTORY_LIST
  ...
  project_muzi/detector
  project_muzi/task
)

#---Add geant4 source directories. Directory should be under "/path/to/KEBI/".
list(APPEND KEBI_GEANT4_DIRECTORY_LIST
  ...
  project_muzi/geant4
)

#---Add geant4 main programs. Directory should be under "/path/to/KEBI/"
list(APPEND KEBI_GEANT4_EXECUTABLE_LIST
  ...
  project_muzi/muzi.mc.cc
)
```

`cd build` -> `clean` -> `cmake` -> `make`!

- 새로운 파일을 추가할 시 `ClassImp`와 `ClassDef`를 소스와 헤더에 적고 폴더 안의 `LinkDef.h` 에 클래스 명을 추가한다. 이는 루트 매크로나 커맨드 창에서 클래스를 사용하기 위함이다. 잘 모르겠다면 이미 만들어져 있는 파일들을 참고하자.
- 새로운 폴더를 추가할 시 CMakeLists.txt에 추가하고 다시 빌드 한다.