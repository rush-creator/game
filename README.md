# game

휴대폰 브라우저에서 바로 실행되는 웹 게임 모음입니다. 게임마다 폴더(섹션) 하나를 씁니다.

## 게임 목록

| 섹션 | 게임 | 주소 |
|------|------|------|
| [`stress-punch/`](stress-punch/) | **스트레스 펀치**: 사진 속 얼굴을 캐릭터에 붙이고 손이나 도구로 두들기는 스트레스 해소 게임 | `https://rush-creator.github.io/game/stress-punch/` |
| [`stress-punch-3d/`](stress-punch-3d/) | **스트레스 펀치 3D**: 1인칭으로 주먹·싸대기·도구를 휘둘러 때리는 3D 버전, 배경 5종 | `https://rush-creator.github.io/game/stress-punch-3d/` |

맨 위의 `index.html`은 게임 목록을 보여 주는 첫 화면입니다.

## 폴더 구조

```text
game/
├── index.html          게임 목록 첫 화면
├── .nojekyll           GitHub Pages가 파일을 그대로 내보내게 하는 표시
├── stress-punch/       스트레스 펀치 (웹앱으로 설치 가능)
│   ├── index.html
│   ├── manifest.webmanifest
│   ├── sw.js
│   └── icon-*.png
└── stress-punch-3d/    스트레스 펀치 3D (웹앱으로 설치 가능)
    ├── index.html
    ├── manifest.webmanifest
    ├── sw.js
    ├── icon-*.png
    └── vendor/         Three.js (3D 그래픽 라이브러리, MIT 라이선스)
```

## GitHub Pages로 배포하기

1. 저장소의 **Settings → Pages**로 갑니다.
2. **Source**를 **Deploy from a branch**로 두고, 브랜치는 **main**, 폴더는 **/ (root)** 를 고른 뒤 **Save**를 누릅니다.
3. 1~2분 뒤 다음 주소에서 열립니다.
   - 게임 목록: `https://rush-creator.github.io/game/`
   - 스트레스 펀치: `https://rush-creator.github.io/game/stress-punch/`

비공개 저장소에서 Pages를 쓰려면 GitHub 유료 요금제가 필요합니다.

## 새 게임 추가하기

1. 맨 위에 게임 이름으로 폴더를 만들고 그 안에 `index.html`을 둡니다.
2. 웹앱으로 설치되게 하려면 `manifest.webmanifest`, `sw.js`, 아이콘을 함께 넣고, 경로는 모두 `./`로 시작하는 상대 경로로 씁니다.
3. 맨 위 `index.html`의 게임 목록과 이 README의 표에 한 줄씩 추가합니다.
