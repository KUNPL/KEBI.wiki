이벤트 디스플레이의 기본 매크로는 런 매크로와 동일하게 동작하며 마지막 `Run()` 대신 `RunEve([이벤트 번호])`를 사용한다. 3D 이벤트는 검출기 클래스에서 만들어주는 geometry를 사용하며 `SetGeoTransparency([투명도])`를 이용하여 투명도를 설정할 수 있다.

### 예제 매크로
```c++
{
  auto run = new KBRun();
  run -> SetInputFile("run0101.reco");
  run -> AddDetector(new LAPTpc());
  run -> Init();

  run -> SetGeoTransparency(80);
  run -> RunEve(0);
}
```