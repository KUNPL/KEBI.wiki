### Geant4 시뮬레이션을 사용하는 방법

기본 Geant4 프로그램은 다음 가이드에서 배울 수 있다.
[Geant4 가이드](https://opentutorials.org/module/2275)

KEBI 패키지의 Geant4 시뮬레이션은 편의를 위해서 많은 부분이 자동화 되어 있다. 먼저 EventAction, TrackingAction, SteppingAction, PrimaryGeneratorAction이 __KBEventAction__, __KBTrackingAction__, __KBSteppingAction__, __KBPrimaryGeneratorAction__ 클래스로 쓰여있다. 추가로 초기 입자 input을 위한 __KBMCEventGenerator__ 클래스와 output 데이터를 위한 __KBMCDataManager__ 클래스가 있다. 나열한 6개의 클래스는 G4RunManager를 상속한 __KBG4RunManager__ 를 포함해서 하나의 세트로 움직인다. 만약에 사용자가 위 Action 클래스 중에 변경해야 할 점이 있다면 클래스 끼리 연결된 부분을 신경쓰도록 하자. 많은 부분을 변경해야 한다면 `KEBI`를 포기하자!

자동화된 부분을 제외하고 사용자가 만져야 할 클래스는 DetectorConstruction과 PhysicsList다. 하지만 PhysicsList 또한 기본 Geant4 PhysicsList를 이용할 수 있으니 간단한 시뮬레이션은 사실상 DetectorConstruction 클래스 하나만 작성하면 된다. DetectorConstruction에서 신경써야 할 부분은 사용자가 데이터 수집을 원하는 physics volume을 `KBG4RunManager::SetSensitiveDetector(volume)` 함수로 sensitive detector 설정을 해주어야 한다는 점이다. [KBDetectorConstruction 소스](https://github.com/KUNPL/KEBI/blob/master/source/geant4/KBDetectorConstruction.cc#L83)의 83번째 줄을 참고하자. 이렇게 설정이 된 볼륨안에서 생성된 스텝은 그 볼륨의 __copyNo.__ 로 분류되어 데이터가 저장된다. 따라서 최상위 월드를 포함한 모든 physical volume은 반드시 서로 다른 __copyNo.__ 를 사용해야 한다. 

Geant4 시뮬레이션을 포함하여 KEBI의 모든 런은 컴파일과 독립적인 파라미터 설정을 할 수 있다. 파라미터 설정에 대한 자세한 내용은 [파라미터 설정](https://github.com/KUNPL/KEBI/wiki/파라미터-컨테이너)을 참고하자.
Geant4 시뮬레이션을 돌리기 전에 설정해야 할 parameter set은 다음과 같다.
  1. `G4VisFile`, `G4MacroFile` _TString_
     + 사용자는 두 파라미터 중 하나만 선택 할 수 있다. __visual mode__ 로 돌릴 경우 `G4VisFile`을 visual macro 파일 이름으로, __batch mode__ 로 돌릴 경우 `G4MacroFile`를 일반 macro 파일 이름으로 설정하자.
  1. `G4InputFile` _TString_
     + 초기 입자 설정을 위한 input 파일 이름.
     + [포멧](https://github.com/KUNPL/KEBI/blob/master/source/geant4/KBMCEventGenerator.hh)
     + [예제](https://github.com/KUNPL/KEBI/blob/master/input/IQMD_short.gen)
  1. `G4OutputFile` _TString_
     + Geant4 output 파일 이름.
  1. `MCStepPersistency` _bool_
     + Geant4 시뮬레이션에서 sensitive detector에서 발생한 G4Step의 정보 저장 여부.
  1. `G4ExportGDML` _TString_
     + 이 파라미터를 설정할 시 설정한 이름으로 Geant4 geometry를 GDML 포멧으로 저장한다.

__Geant4__ 메인 프로그램은 `[project]/macros/[project].mc.cc`를 이용하면 된다. 특별한 경우가 아니면 이 파일을 고칠 일이 없다. 메인프로그램 파일 이름을 프로젝트 CMakeLists.txt에 추가 후([예제](https://github.com/KUNPL/KEBI/blob/master/macros/dummies/CMakeLists.txt#L13)) 컴파일 시 `dummy.mc.g4sim` 와 같은 실행파일이 나오며 반드시 파라미터 파일과 함께 돌려야 한다.
```sh
> ./dummy.mc.g4sim  dummy.par
```