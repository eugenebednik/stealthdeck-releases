---
lang: ko
guides: "StealthDeck 가이드"
unofficial: "StealthDeck은 비공식 독립 앱입니다. Roberts Space Industries나 Cloud Imperium Games가 보증하거나 지원하지 않습니다."
website: https://stealthdeck.app/ko/
title: 테마 직접 쓰기
order: 14
summary: 짧은 텍스트 파일에 테마를 쓰고, 그림을 옆에 두고, StealthDeck에 추가합니다.
translated-from: b354943a215e7c2bb87cd81846decd193467c262
---

테마는 짧은 텍스트 파일입니다. 타자 치는 것을 좋아한다면 Windows의 메모장 같은 간단한 텍스트 편집기로 직접 쓸 수 있습니다. 이 가이드는 그 방법을 알려 줍니다.

## 나오는 낱말

- **파일:** 컴퓨터에 저장된 것 하나. 사진이나 글 같은 것입니다. `theme.json` 같은 이름이 있습니다.
- **폴더:** 컴퓨터에서 파일을 넣어 두는 곳. 서랍과 같습니다.
- **JSON:** 설정을 텍스트로 적는 방식. 이름과 낱말은 "따옴표" 안에 넣고, 이름 뒤에는 `:`, 두 설정 사이에는 `,`를 쓰고, 중괄호 `{ }`로 설정을 묶습니다.

## 1단계. 폴더 만들기

1. 바탕 화면 같은 곳에 새 폴더를 만드세요. 이름은 `My Theme`으로 하세요.
2. 그 안에 `pictures`라는 폴더를 하나 더 만드세요.
3. `pictures` 폴더에 `sunset.png` 같은 배경 그림을 넣으세요.

이제 폴더는 이런 모습입니다(`theme.json`은 2단계에서 씁니다).

```
My Theme
├── theme.json        (you write this in Step 2)
└── pictures
    └── sunset.png
```

## 2단계. 테마 쓰기

이 단계는 Windows용입니다. 다른 컴퓨터에서는 텍스트 편집기만 다릅니다.

- **Mac**: **텍스트 편집기**를 열고 먼저 **포맷** › **일반 텍스트 만들기**를 클릭하세요. 아래에 나오는 테마를 쓴 다음 `My Theme` 폴더에 `theme.json`이라는 이름으로 저장하세요. 어떤 확장자를 쓸지 물으면 **.json 사용**을 클릭하세요.
- **Linux**: 아무 텍스트 편집기나 쓰고, `My Theme` 폴더에 `theme.json`이라는 이름으로 저장하세요.

Windows에서는:

1. **메모장**을 여세요.
2. 가장 작은 테마를 입력하거나 복사하세요.

   ```json
   {
     "stealthdeck": "theme",
     "name": "Hot Pink",
     "colours": { "accent": "#FF3EA5" }
   }
   ```

   테마에는 처음 두 줄만 있으면 됩니다. 적지 않은 것은 모두 StealthDeck에 들어 있는 테마 Deep Space와 같게 남습니다. 이 테마는 강조 색을 밝은 분홍색으로 바꿀 뿐입니다.
3. **파일** › **다른 이름으로 저장**을 클릭하세요.
4. `My Theme` 폴더를 여세요.
5. “파일 형식” 옆에서 **모든 파일**을 고르세요.
6. 파일 이름에 `theme.json`을 입력하세요.
7. “인코딩” 옆에서 **UTF-8**을 고르고 **저장**을 클릭하세요.

## 3단계. StealthDeck에 추가하기

1. StealthDeck에서 왼쪽의 **테마**(계기판에서는 **메뉴** 안)를 클릭하세요.
2. **새 테마**를 클릭한 다음 **파일에서 추가**를 클릭하세요.
3. `My Theme` 폴더를 열고 `theme.json`을 클릭한 다음 **열기**를 클릭하세요. **확인** 단계에 테마의 이름과, 잘못된 것이 있으면 그것도 나옵니다. 2단계와 3단계 대신 `theme.json`을 StealthDeck 창으로 끌어다 놓아도 됩니다.
4. **StealthDeck에 추가**를 클릭하세요. 이제 테마가 목록에 있습니다.

`theme.json` 옆의 폴더에 있는 그림은 StealthDeck이 스스로 찾습니다.

**Mac App Store의 StealthDeck**은 그림을 스스로 찾지 못합니다. Apple은 거기서 받은 앱이 내가 고른 파일만 열 수 있게 합니다. **확인** 단계에서 그림마다 옆에 있는 **고르기…** 버튼을 클릭하고 그림을 고르세요.

## 그림이 있는, 모두 갖춘 테마

거의 모든 것이 들어 있는 테마입니다. 값을 원하는 대로 바꾸세요.

```json
{
  "stealthdeck": "theme",
  "version": 1,
  "name": "Sunset Console",
  "author": "Your name",
  "about": "Raised buttons that glow pink, on my own sunset photo.",
  "colours": {
    "accent": "#FF3EA5",
    "on": "#3DF2A0",
    "off": "#FF7A93",
    "moving": "#5CD3FF",
    "caution": "#FFD23F",
    "warning": "#FF5A4E",
    "text": "#FFF4E0",
    "dim": "#B8A6D9",
    "ground": "#140A24"
  },
  "background": { "kind": "picture", "file": "pictures/sunset.png", "fit": "fill", "darken": 30 },
  "fonts": { "text": "Press Start 2P", "numbers": "DSEG7", "capitals": true },
  "tiles": {
    "surface": "solid",
    "colour": "#2A1E3F",
    "corners": 4,
    "edge": 2,
    "edgeColour": "#000000",
    "raised": 6,
    "shadow": 0,
    "light": "fill",
    "press": "sink",
    "textSize": "small"
  },
  "buttons": {
    "on": { "colour": "#FF3EA5", "textColour": "#140A24", "glow": 18 },
    "moving": { "colour": "#5CD3FF", "textColour": "#140A24" }
  },
  "readings": { "raised": 0, "surface": "outline", "edgeColour": "#B8A6D9" },
  "styles": {
    "big-red": { "colour": "#C8102E", "on": { "colour": "#FF2A44" }, "corners": 40 }
  }
}
```

각 부분의 뜻:

- **`colours`**: 아홉 가지 색. [색상 바꾸기](change-the-colours.md) 가이드를 보세요.
- **`background`**: 타일 뒤에 있는 것. `"file"`은 테마 폴더 안에 있는 그림의 이름입니다: `pictures/sunset.png`. `"darken": 30`은 그림을 30% 어둡게 합니다.
- **`fonts`**: 글자. 글꼴 이름은 [글꼴 고르기](choose-fonts.md) 가이드에 있는 그대로 적으세요.
- **`tiles`**: 모든 타일의 모습. `"surface": "solid"`는 유리를 없앱니다. `"raised": 6`은 타일을 진짜 버튼처럼 튀어나오게 합니다.
- **`buttons`**: 누를 수 있는 타일에만 적용할 것. `"on"` 안에 적은 것은 버튼이 켜져 있는 동안에만 쓰입니다.
- **`readings`**: 값만 보여 주는 타일에 적용할 것.
- **`styles`**: 이름 있는 모습. **스타일**에서 원하는 버튼에 줄 수 있습니다.

모든 키와 값, 한도는 [테마 파일의 모든 것](../../themes.md) 문서에 있습니다.

## 잊기 쉬운 규칙

- `colors`와 `color`가 아니라 `colours`와 `colour`라고 쓰세요.
- 두 설정 사이에는 `,`를 넣고, 그룹의 마지막 설정 뒤에는 넣지 마세요.
- 둥근 `“ ”`가 아니라 곧은 따옴표 `"`를 쓰세요. 메모장은 곧은 따옴표를 쓰지만, 일부 문서 편집기는 그렇지 않으니 테마를 Word로 쓰지 마세요.
- 그림 이름에서 폴더 사이에는 `/`를 쓰세요: `pictures/sunset.png`. 웹 주소나 `C:` 또는 `/`로 시작하는 위치는 절대 쓰지 마세요.
- 숫자에는 따옴표를 붙이지 않습니다: `"darken": "30"`이 아니라 `"darken": 30`입니다.

## 바꾸기

테마를 바꾸려면 텍스트 편집기에서 `theme.json`을 고쳐 저장하고 **파일에서 추가**로 다시 추가하세요. StealthDeck은 새 테마로 추가하고 이름 뒤에 “ 2”를 붙입니다. 예전 것은 **테마 삭제**로 지우세요.

나머지는 StealthDeck에서 클릭해서 바꿔도 됩니다. 이제 다른 테마와 똑같은 테마입니다.

## 도구를 좋아하는 사람에게

Visual Studio Code 같은 무료 편집기는 입력하는 동안 테마를 확인해 줄 수 있습니다. 그러려면 StealthDeck 문서에 있는 [theme.schema.json](../../theme.schema.json) 파일이 필요합니다. Visual Studio Code에서 설정을 열고 “json schemas”를 검색해서 `theme.json`을 이 파일과 연결하세요. 그러면 잘못된 곳에 밑줄이 그어지고, 마우스를 올린 설정마다 설명이 나옵니다.

## 문제가 생기면

- **잘못된 것이 있다고 나옵니다.** 테마 이름, 위치, 할 일이 나옵니다. 예를 들어 `“Sunset Console”의 buttons → on → glow 값: 60. 0부터 40까지 쓸 수 있습니다.` 같은 문장입니다. 파일에서 그곳을 고쳐 저장하고 파일을 다시 추가하세요.
- **파일이 테마가 아니거나 읽을 수 없다고 나옵니다.** 쉼표, 따옴표, 중괄호를 확인하세요. `,`가 빠졌거나 `}` 앞에 `,`가 하나 더 있는 경우가 가장 많습니다.
- **그림이 아직 없거나 읽지 못했다고 나옵니다.** 그림이 `pictures` 폴더에 있고, `theme.json`에 적은 이름이 대문자와 소문자까지 똑같은지 확인하세요. 또는 그림 옆의 **고르기…** 버튼을 클릭하고 그림을 고르세요. Mac App Store의 StealthDeck에서는 이 방법만 됩니다.
- **파일 고르는 창에 theme.json이 없습니다.** 메모장이 `theme.json.txt`로 저장했을 수 있습니다. “파일 형식”을 **모든 파일**로 하고 다시 저장하세요. Mac에서는 이름이 `.txt`로 끝날 수 있습니다. 다시 저장하고 **.json 사용**을 클릭하세요.
- **다른 문제입니다.** [문제가 생기면](if-something-goes-wrong.md) 가이드를 보세요.
