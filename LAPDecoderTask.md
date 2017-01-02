[GETDecoder](https://github.com/geniejhang/GETDecoder)를 이용하여 바이너리 파일을 읽고 KBPad 형태로 저장한다. 데이터 경로를 `ReadDirectory([데이터 경로])`로 알려주면 KBRun에서 RunID를 가져와 데이터를 읽는다. `AddData([파일])`와 `LoadMetaData([이벤트 개수])`로 데이터 파일을 하나씩 넣어줄 수도 있다. 메타 데이터가 없다면 `SetNumEvents([이벤트 개수])`로 이벤트의 개수를 알려준다. KBPad를 저장할 지 안할지는 `SetPadPersistent([true/false])`로 알려준다.

**LAPDecoderTask**를 사용할 경우 KBRun에 따로 Input 데이터를 넣어줄 필요가 필요없다.

##예제 매크로
```c++
void decode(Int_t runID = 10)
{
  auto run = new KBRun();
  run -> SetRunID(runID);
  run -> SetOutputFile(Form("run%04d.reco",runID));
  run -> AddParameterFile("LAP.par");
  run -> AddDetector(new LAPTpc());

  auto decoder = new LAPDecoderTask();
  decoder -> ReadDirectory("/home/storage/LAMPS_TPC_Prototype_ELPH_data/corrected");
  decoder -> SetPadPersistent(true);
  run -> Add(decoder);
  
  run -> Init();
  run -> Run();
}
```