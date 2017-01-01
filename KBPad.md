KBPad는 TPC용 데이터 컨테이너다. 저장하는 기본 값들은 아래와 같다.

|이름|타입|설명|함수|기본 값|
|----|----|----|----|----|
|fID|Int_t|검출기 상의 패드 고유 ID|GetPadID()|-1|
|fPlaneID|Int_t|검출기 면이 여러개 있을 떄 사용|GetPlaneID()|0|
|fAsAdID|Int_t|AsAd ID|GetAsAdID()|-|
|fAGETID|Int_t|AGET ID|GetAGETID()|-|
|fChannelID|Int_t|채널 ID|GetChannelID()|-|
|fI|Double_t|검출기 면 상의 위치-x|GetI()|-999|
|fJ|Double_t|검출기 면 상의 위치-y|GetJ()|-999|
|fSection|Int_t|패드 플레인상의 section|GetSection()|-999|
|fRow|Int_t|패드 플레인상의 section|GetRow()|-999|
|fLayer|Int_t|패드 플레인상의 section|GetLayer()|-999|
|fBufferRaw[512]|Short_t|Raw 데이터|Short_t *GetBufferRaw()|-|
|fBufferOut[512]|Double_t|Raw 데이터를 noise correction 한 데이터|Double_t *GetBufferRaw()|-|
|fBaseLine|Double_t|Noise correction 때 빼준 baseLine 위치|GetBaseLine()|0|
|fNoiseAmp|Double_t|Noise correction 때 구한 noise의 reference channel에 대한 amplitude ratio|GetNoiseAmplitude()|0|
