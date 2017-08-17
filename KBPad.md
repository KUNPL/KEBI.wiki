KBPad는 TPC용 데이터 컨테이너 이다. 데이터 Tree의 Branch 이름은 "Pad"로 약속한다. 저장하는 기본 값들은 아래와 같다.

|이름|타입|설명|함수|기본 값|
|----|----|----|----|----|
|fID|Int_t|검출기 상의 패드 고유 ID|GetPadID()|-1|
|fPlaneID|Int_t|Plane ID, 검출기 면이 여러개 있을 시 사용|GetPlaneID()|0|
|fAsAdID|Int_t|AsAd ID|GetAsAdID()|-1|
|fAGETID|Int_t|AGET ID|GetAGETID()|-1|
|fChannelID|Int_t|채널 ID|GetChannelID()|-1|
|fI|Double_t|검출기 면 상의 위치 x|GetI()|-999|
|fJ|Double_t|검출기 면 상의 위치 y|GetJ()|-999|
|fSection|Int_t|패드 플레인상의 section|GetSection()|-999|
|fRow|Int_t|패드 플레인상의 section|GetRow()|-999|
|fLayer|Int_t|패드 플레인상의 section|GetLayer()|-999|
|fBufferRaw[512]|Short_t|Raw 데이터|Short_t *GetBufferRaw()|{0}|
|fBufferOut[512]|Double_t|Raw 데이터를 noise correction 한 데이터|Double_t *GetBufferRaw()|{0}|
|fBaseLine|Double_t|Noise correction 때 빼준 baseLine 값|GetBaseLine()|0|
|fNoiseAmp|Double_t|Noise correction 때 구한 noise의 reference channel에 대한 amplitude ratio|GetNoiseAmplitude()|0|

### 패드 사용 예제 매크로
```c++
{
  auto run = new KBRun();
  run -> SetInputFile("run0101.reco");
  run -> AddDetector(new LAPTpc());
  run -> Init();

  TClonesArray *padArray = (TClonesArray *) run -> GetBranch("Pad");

  Int_t nEvents = run -> GetEntries();
  for (auto iEvent = 0; iEvent < run -> GetEntries(); iEvent++) {
    run -> GetEntry(iEvent);

    Int_t nPads = padArray -> GetEntriesFast();
    for (auto iPad = 0; iPad < nPads; iPad++) {
      auto pad = (KBPad *) padArray -> At(iPad);
      ...
    }
  }
}
```