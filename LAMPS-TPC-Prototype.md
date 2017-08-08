## 검출기 클래스
- 검출기 클래스: **LAPTpc**
- Pad-Plane 클래스: **LAPPadPlane**

## Pad Map
**LAPPadPlane**에 들어가는 pad-map은 ELPH 데이터의 경우 [LAP.padMap.ELPH.dat](https://github.com/KUNPL/KEBI/blob/master/LAMPS/macros/LAP.padMap.ELPH.dat)를 사용한다.

파라미터 파일([LAP.par](https://github.com/KUNPL/KEBI/blob/master/LAMPS/macros/LAP.padMap.ELPH.dat))에 `padMap` 이라는 이름으로 설정한다.
```
padMap s $KEBIPATH/LAMPS/macros/LAP.padMap.ELPH.dat
```

pad-map의 내용은 `<[AsAd-ID] [AGET-ID] [Channel-ID] [Pad-ID]>` 이며 모든 ID는 0부터 시작한다.

## Geometry 예제 매크로
```c++
{
  auto tpc = new LAPTpc();
  tpc -> SetParameterContainer(new KBParameterContainer("LAP.par"));
  tpc -> Init();
  tpc -> SetTransparency(80);
  gGeoManager -> GetMasterVolume() -> Draw("ogl");

  auto padplane = tpc -> GetPadPlane();
  auto hist = (TH2Poly *) padplane -> GetHist();
  for (auto bin = 0; bin < hist -> GetNcells(); bin++) hist -> SetBinContent(bin+1, bin);

  gStyle -> SetPalette(kBird);

  auto cvs = padplane -> GetCanvas();
  hist -> Draw("col");
  padplane -> DrawFrame();
}