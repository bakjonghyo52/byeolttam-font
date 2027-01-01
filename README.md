# 별땀 (Byeolttam) · 무료 한글 폰트

한 땀씩 수놓은 듯한 한글 장식 서체입니다. 읽는 글보다 보는 그림에 가까워 게임 화면, 영상, 포스터의 짧은 제목에 어울립니다. 개인과 회사 모두 무료로 쓸 수 있습니다.

[**설치용 TTF 받기**](https://github.com/bakjonghyo52/byeolttam-font/releases/latest/download/Byeolttam-Fonts.zip) · [직접 입력해 보기](https://intorest.tech/byeolttam.html)

![별땀 견본](preview.png)

## 웹폰트 설치

프로젝트 폴더에서 실행하세요.

```sh
npm i github:bakjonghyo52/byeolttam-font
```

번들러를 쓰면 자바스크립트에서 불러옵니다.

```js
import 'byeolttam-font'
```

```css
h1 {
  font-family: "Byeolttam Gung Pixel", sans-serif;
  font-weight: 400;
}
```

번들러가 없으면 `byeolttam.css`와 `fonts` 폴더를 같은 위치에 두고 `<link rel="stylesheet" href="byeolttam.css">`로 연결하세요.

## 네 가지 모양

| 이름 | font-family | 굵기 | 쓰임 | 권장 크기 |
|---|---|---|---|---|
| 픽셀 | `Byeolttam Gung Pixel` | 400 | 네모 칸. 게임 제목, 점수, 버튼 | 칸이 보이는 크기 |
| 스티치 | `Byeolttam Gung Stitch` | 400 | 한 칸이 X자 실땀. 공예, 패션, 초대장 | 90px |
| 별 | `Byeolttam Gung Star` | 400 | 한 칸이 작은 별. 겨울 행사, 앨범 | 90px |
| 코드 | `Byeolttam Gung Code` | 400 | 한 칸이 코드 문자. 개발 행사, 가상현실 화면 | 90px |

단어 끝의 별은 폰트에 들어 있습니다. 별을 빼려면 `font-feature-settings: "calt" 0`을 쓰세요. 굵기는 하나이므로 `font-synthesis: none`을 함께 두면 가짜 굵게를 막습니다.

## 함께 쓰기

[폰트](https://github.com/bakjonghyo52/byeolttam-font) · [디자이너용 키트](https://github.com/bakjonghyo52/byeolttam-design-kit) · [AI 에이전트 스킬](https://github.com/bakjonghyo52/byeolttam-skill)

MIT License
