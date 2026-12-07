# docs/ — GitHub Pages

이 폴더가 그대로 Pages 로 서빙됩니다.
**Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / 폴더 `/docs`.

공개된 페이지는 **랜딩(`index.html`) 하나**입니다. 미리보기 영상 · 창 소개 · VR(베타) · 요구 사항 ·
처음 실행/문제 해결 FAQ · 문제 신고와 다운로드 버튼(SHA256 포함)이 들어 있고, **영문 기본 · 한국어 토글**(EN/KO)입니다.
패치 노트는 같은 페이지의 `#patchnotes` 판입니다 — 다운로드 버튼과 같은 GitHub 릴리스 응답에서
본문의 `### English` / `### 한국어` 칸만 골라 그립니다(`### Download` 칸은 뺍니다). 릴리스 본문 형식을 바꾸면 여기도 보십시오.

## 주의

- **랜딩은 영어가 기본입니다.** 본문은 `.en`/`.ko` 스팬 쌍으로 나란히 들어 있고
  `html[lang]` 이 한쪽만 보여줍니다 — 문구를 고칠 때는 **두 언어를 같이** 고치십시오.
  스크립트가 만드는 글자(다운로드 버튼 · 메타 · `<title>`)는 스크립트 안 사전에 있습니다.
  선택은 `localStorage("dno-lang")` 에 저장됩니다.
- **버전 표시는 GitHub API 에서 읽습니다.** 릴리스를 내면 자동으로 따라옵니다.
  `/releases/latest` 는 프리릴리즈를 건너뛰므로 목록에서 초안 아닌 첫 항목을 씁니다.
- **웹 재현(`demo.html`)은 저장소에서 지웠습니다** (2026-11-18, 정식 출시 전까지 보류). 앱 2.0 과 모양이
  어긋나 있었습니다. 되살리려면 git 이력에서 `demo.html` · `support.js` · `_ds/` · `uploads/` ·
  `assets/logos/` · `assets/wheel.png` 와 TTF/OTF 폰트를 함께 되돌리십시오.
- **다운로드 버튼 아래 SHA256** 은 자산의 `digest`(GitHub 계산)를 먼저 쓰고, 없으면 릴리스 본문 `### Download` 줄의 `SHA256` 을 읽습니다.
- **FAQ 는 릴리스 노트에서 확인한 사실만** 씁니다(서명 없음 → SmartScreen, 2.1.4 모니터 배치 수정 등). 앱이 바뀌면 같이 고치십시오.
- **파일 이름을 바꾸지 마십시오.** `index.html` 이 `Fonts/` · `assets/` · `downloads/` 를 상대 경로로 씁니다.

## 들어 있는 것

| 경로 | 용도 |
|---|---|
| `index.html` | 랜딩. 앱 디자인 시스템(앱 저장소 `DESIGN.md`)의 블랙 테마 · 글자 세 단 · Exo 2 를 씁니다 |
| `og.png` | 링크 미리보기 카드 (1200×630, `og:image`) — 로고 + 이름. 바꿀 땐 파일 이름도 바꾸십시오(카톡 · 디스코드가 주소로 캐시합니다) |
| `assets/preview.mp4`, `assets/preview-poster.jpg` | 히어로 미리보기 영상 (8초, 960×540, H.264 1.1MB) · 첫 프레임 포스터. 옛 `preview.webp`(8.6MB)를 ffmpeg 로 다시 인코딩했습니다. 앱 모습이 바뀌면 새로 찍어 같은 이름으로 바꾸십시오 |
| `assets/app.ico`, `assets/icon-256.png` | 파비콘 · 애플 터치 아이콘 — 앱과 같은 트레이스 그래프 N 로고(앱 `src/DotNetOverlay/assets/app.ico` 그대로) |
| `downloads/` | SimHub 대시 · 플러그인 — 앱 릴리스와 따로 둔다(릴리스로 만들면 랜딩 버튼 · 앱 업데이터가 앱으로 착각한다) |
| `assets/logo-32.svg` | 랜딩 헤더 로고 — 앱 저장소 `tools/out/logo-refine/final` 의 32px 판 |
| `Fonts/` | `.woff2` — Exo 2 Tnum 400 · 600 · 700, JetBrains Mono, Pretendard(한글 범위만). 원본은 앱 저장소 `src/DotNetOverlay/Fonts`, 변환은 fontTools(`flavor='woff2'`). Exo 2 라이선스 `OFL-Exo2.txt` |
