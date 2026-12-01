# Shake Nemo

글자가 네모 칸을 꽉 채워 제목에서 또렷하고 단단하게 보이는 디스플레이 산세리프 가변 폰트입니다. [나눔스퀘어 네오](https://campaign.naver.com/nanumsquare_neo/)의 한글과 [DINish](https://github.com/playbeing/dinish)의 영문·숫자를 한 벌로 맞췄고, 9가지 굵기(100–900)를 제공합니다.

[소개 페이지](https://fonts.shake.st/nemo)에서 직접 써 볼 수 있습니다.

## 비례와 굵기

한글은 나눔스퀘어 네오의 획 굵기를 지키면서 자소의 자리와 크기, 받침 너비를 꽉 찬 네모꼴에 맞게 다시 짰습니다.

나눔스퀘어 네오에 없는 Thin과 Black은 기존 굵기를 바탕으로 만들었습니다. Thin은 Light의 형태에서 획만 가늘게 했고, Black은 Heavy의 획을 바깥으로 굵혀 속공간과 자소 사이 간격을 지켰습니다. 영문 Black은 DINish를 따르고, Thin은 DINish의 가장 가는 굵기에서 획만 가늘게 했습니다.

## 다운로드

[최신 버전](https://github.com/shake-fonts/shake-nemo/releases/latest)

- `static/` 굵기별 TTF — Shake Nemo
- `otf/` 굵기별 OTF — Shake Nemo
- `variable/` 가변 TTF (굵기 100–900) — Shake Nemo Variable
- `woff2/` 웹용 WOFF2

가변 조정 기능이 필요하면 `variable/`의 Shake Nemo Variable을 설치하세요. Word 같은 오피스 앱에서는 정적 폰트 사용을 권장합니다.

## 웹폰트

```html
<link rel="stylesheet" href="https://fonts.shake.st/nemo/shake-nemo.css">
```

```css
h1 {
  font-family: "Shake Nemo", sans-serif;
  font-weight: 800;
}
```

웹폰트 `Shake Nemo`는 굵기 100–900 가변이라 `font-weight`에 750처럼 중간 굵기도 쓸 수 있습니다.

## 라이선스

[SIL Open Font License 1.1](OFL.txt)에 따라 상업적 용도를 포함해 자유롭게 사용·수정·재배포할 수 있습니다. 단, 폰트 파일 자체를 단독으로 판매할 수는 없습니다. 'Shake Nemo'는 예약된 폰트 이름(Reserved Font Name)이라, 고친 폰트를 배포할 때는 다른 이름을 써야 합니다. 자세한 내용은 라이선스 원문을 참고해 주세요.

한글·약물·기호는 [나눔스퀘어 네오](https://campaign.naver.com/nanumsquare_neo/)(NAVER, 산돌), 영문·숫자는 [DINish](https://github.com/playbeing/dinish) 4.007(Bert Driehuis)을 바탕으로 제작했습니다.

만든 사람: Shake · [Shake Studio](https://shake.st)
