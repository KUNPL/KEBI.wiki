## 파일
- [LAPNoiseSubtractionTask.cc](https://github.com/KUNPL/KEBI/blob/master/LAMPS/task/LAPNoiseSubtractionTask.cc)
- [LAPNoiseSubtractionTask.hh](https://github.com/KUNPL/KEBI/blob/master/LAMPS/task/LAPNoiseSubtractionTask.hh)

## 설명
"Pad" branch 가 input 파일, 혹은 이 전 task에서 저장되어있어야 하며 KBPad의 fBufferRaw의 노이즈를 제거하여 fBufferOut으로 저장한다. 이 task는 새로운 branch를 만들지 않는다.

한 이벤트에서 같은 패턴의 노이즈를 다음과 같은 과정으로 제거한다.

1. 신호가 없고 saturation이 없다고 판단되는 하나의 channel을 reference 채널로 정한다. Reference 채널의 noise-amplitude는 1로 정한다.
1. 각 채널 마다 신호가 없는 time-bucket 범위 안에서 ADC 평균 값을 구하여 baseLine으로 정하고 그만큼을 전체 분포에서 뺀다.
1. 각 채널 마다 신호가 없는 time-bucket 범위 안에서 Reference 채널의 분포로 fit을 하여 상대적인-noise amplitude를 구한다. Reference 채널에 noise amplitude만큼 나누고 그 분포만큼 뺀다. `[channel] = [channel] - [reference channel]/[noise amplitude]`
1. Raw 데이터에서 0으로 saturation 되었던 time-bucket의 ADC는 output에서도 0으로 맞춘다.
1. Output의 high limit은 `4095-baseLine`이 되며 raw 데이터에서 4095로 saturation 되었던 time-bucket의 ADC는 output에서 `4095-baseLine`으로 맞춘다.

신호가 없는 time-bucket 범위는 프로그램 자체적으로 판단이 되지 않으므로 `SetNoiseRange([tb_i], [tb_f])`로 알려준다.

## LAPNoiseSubtractionTask를 사용하여 런을 돌리는 예제 매크로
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

  auto noiseSubtraction = new LAPNoiseSubtractionTask();

  run -> Add(decoder);
  run -> Add(noiseSubtraction);

  run -> Init();
  run -> Run();
}
```