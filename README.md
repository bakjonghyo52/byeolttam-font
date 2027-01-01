# 별땀 (Byeolttam) · 게임 타이틀·자수 포스터·공연 영상용 한글 장식 폰트. 픽셀·스티치·별·코드 4종

게임 시작 화면에는 픽셀, 실로 수놓은 초대장에는 스티치, 밤 공연 포스터에는 별, 개발 행사에는 코드를 써 보세요. 네 모양 모두 굵기는 400입니다. 작은 안내 문구는 별도 본문체로 분리하세요.

Decorative Korean fonts for game titles, pixel art, embroidery and music graphics. All four webfonts cover 11,172 modern Hangul syllables. MIT licensed for commercial use.

[직접 입력해 보기](https://intorest.tech/byeolttam.html) · [Windows·macOS용 TTF 받기](https://github.com/bakjonghyo52/byeolttam-font/releases/latest/download/Byeolttam-Fonts.zip) · [npm 패키지](https://www.npmjs.com/package/byeolttam-font) · [MIT 원문](https://github.com/bakjonghyo52/byeolttam-font/blob/main/LICENSE)

**협업 문의**　[bak@intorest.tech](mailto:bak@intorest.tech)

**상업 작업에도 무료인가요?** 개인과 기업 모두 광고, 영상, 인쇄물에 무료로 사용할 수 있습니다. 파일이나 주요 부분을 재배포할 때는 저작권 표시와 MIT 허가문을 포함하세요.

**무엇을 설치하나요?** PowerPoint·Figma 등에서 글꼴을 고르려면 TTF를 설치하세요. 웹 프로젝트에는 WOFF2와 CSS가 들어 있는 npm 패키지를 사용하세요. npm 설치로 컴퓨터의 글꼴 목록이 바뀌지는 않습니다.

## 웹에서 바로 쓰기

```sh
npm install byeolttam-font
```

CSS를 처리하는 번들러에서 앱 진입 파일에 한 번 추가합니다. Next.js App Router에서는 `app/layout.tsx`에 넣으세요.

```js
import 'byeolttam-font/byeolttam.css'
```

```css
.headline {
  font-family: "Byeolttam Gung Pixel", sans-serif;
  font-weight: 400;
  font-style: normal;
  font-synthesis: none;
}
```

일반 HTML에서는 다음 한 줄을 `<head>`에 넣고 제목에 `class="headline"`과 위 CSS를 적용하세요.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/byeolttam-font@1.0.0/byeolttam.css">
```

글꼴이 보이지 않으면 CSS의 정확한 family 이름과 WOFF2 요청 성공 여부를 확인하세요. 직접 호스팅할 때는 CSS와 폰트의 상대 경로를 유지하세요.

## 한글 제목 폰트는 어떻게 고르나요?

| 필요한 화면 | 추천 서체 | 먼저 해 볼 설정 |
|---|---|---|
| 발표 표지, 브랜드 로고, 행사 포스터 | [인토레스트](https://github.com/bakjonghyo52/intorest-font) | 기본체 500 또는 바른체 600으로 한글·영문·숫자 정렬 확인 |
| 좁은 메뉴판, 가격표, 간판 | [딸깍](https://github.com/bakjonghyo52/ttalkkak-font) | 기둥 500으로 가장 긴 상품명과 가격을 한 줄에 배치 |
| 게임 타이틀, 자수, 별무늬 그래픽 | [별땀](https://github.com/bakjonghyo52/byeolttam-font) | 픽셀 또는 스티치 400으로 짧은 제목을 크게 표시 |

세 제품 모두 제목용입니다. 긴 설명이나 작은 표 안에는 Pretendard 또는 Noto Sans KR 같은 본문체를 권합니다.

[웹폰트 · npm](https://www.npmjs.com/package/byeolttam-font) · [설치용 서체](https://github.com/bakjonghyo52/byeolttam-font/releases/latest) · [디자인 키트](https://github.com/bakjonghyo52/byeolttam-design-kit) · [AI 스킬](https://github.com/bakjonghyo52/byeolttam-skill)

![별땀 견본](https://raw.githubusercontent.com/bakjonghyo52/byeolttam-font/main/preview.png)

## 컴퓨터에 설치

포토샵, 파워포인트, 피그마처럼 컴퓨터의 글꼴을 쓰는 프로그램용입니다. TTF 4종을 설치합니다. 글꼴 메뉴에는 Byeolttam Gung Pixel, Stitch, Star, Code로 나옵니다.

**AI 에이전트에게 맡기기.** Codex나 Claude Code에 붙여 넣으세요.

```text
https://github.com/bakjonghyo52/byeolttam-font 저장소의 Releases에서 설치용 ZIP을 받아 별땀 폰트를 이 컴퓨터에 설치해 줘.
```

**직접 설치하기.** 쓰는 컴퓨터에 맞는 명령을 실행하고 프로그램을 다시 여세요.

macOS

```sh
t=$(mktemp -d)
curl -fL -o "$t/fonts.zip" https://github.com/bakjonghyo52/byeolttam-font/releases/latest/download/Byeolttam-Fonts.zip
unzip -q "$t/fonts.zip" -d "$t"
mkdir -p ~/Library/Fonts
cp "$t"/Byeolttam-Fonts/TTF/*.ttf ~/Library/Fonts/
```

Windows PowerShell

```powershell
$t = Join-Path $env:TEMP "byeolttam-font"
New-Item -ItemType Directory -Force $t | Out-Null
Invoke-WebRequest https://github.com/bakjonghyo52/byeolttam-font/releases/latest/download/Byeolttam-Fonts.zip -OutFile "$t\fonts.zip"
Expand-Archive "$t\fonts.zip" $t -Force
$fonts = (New-Object -ComObject Shell.Application).Namespace(0x14)
Get-ChildItem "$t\Byeolttam-Fonts" -Recurse -Filter *.ttf | ForEach-Object { $fonts.CopyHere($_.FullName) }
```

## 네 가지 모양

| 이름 | font-family | 굵기 | 쓰임 | 권장 크기 |
|---|---|---|---|---|
| 픽셀 | `Byeolttam Gung Pixel` | 400 | 네모 칸. 게임 제목, 점수, 버튼 | 칸이 보이는 크기 |
| 스티치 | `Byeolttam Gung Stitch` | 400 | 한 칸이 X자 실땀. 공예, 패션, 초대장 | 90px |
| 별 | `Byeolttam Gung Star` | 400 | 한 칸이 작은 별. 겨울 행사, 앨범 | 90px |
| 코드 | `Byeolttam Gung Code` | 400 | 한 칸이 코드 문자. 개발 행사, 가상현실 화면 | 90px |

단어 끝의 별은 폰트에 들어 있습니다. 별을 빼려면 `font-feature-settings: "calt" 0`을 쓰세요. 굵기는 하나이므로 `font-synthesis: none`을 함께 두면 가짜 굵게를 막습니다.
