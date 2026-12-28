# 제러너스 글로벌 앱 소개 사이트

<https://zerunus01.github.io/> — 제러너스 글로벌이 만드는 앱을 소개하는 한 장짜리 사이트다.
빌드 과정이 없다. `main`에 올리면 GitHub Pages가 그대로 내보낸다.

## 구성

- `index.html` — 본문 전체. 앱 카드는 `<ul class="apps">` 안의 `<li>` 하나가 앱 하나다.
- `404.html` — 없는 주소로 들어왔을 때.
- `assets/css/site.css` — 스타일. 색은 맨 위 `:root`와 어두운 화면용 블록 두 곳에 있다.
- `assets/img/` — 앱마다 `이름-feature.webp`(1024×500)와 `이름-icon.webp`(288×288).
- 로고 — `index.html` 머리의 `<svg>`(글자 "zerunus")와 `assets/favicon.svg`(그 가운데 "z"). 회사 로고 원본(`zerunus.jpeg`)과 같은 모양을 벡터로 옮긴 것이다: Noto Sans KR Black, 자간 -47/1000em. 글꼴 파일은 쓰지 않고 윤곽만 넣었다.
- `hanip/privacy.html` — 한입필름의 개인정보처리방침. 여기서 고치지 않는다. 원본은 한입필름 저장소의 `assets/policy/privacy.json`이고, `dart run tool/build_privacy_page.dart`가 만든 `policy/privacy.html`을 그대로 옮긴 것이다. 앱과 Play Console이 이 주소를 가리키므로 옮기거나 지우지 않는다.
- `.nojekyll` — Jekyll 변환을 건너뛰게 한다.

외부 글꼴·스크립트·분석 도구를 쓰지 않는다. 더하지 않는다.

## 앱을 더하거나 고칠 때

1. 그림 두 장을 `assets/img/`에 넣는다. Play 피처 그래픽(1024×500)과 아이콘(512×512)을 WebP로 바꾼 것이다.
2. `index.html`에서 `<li>` 한 덩어리를 복사해 이름·분류·한 줄 소개·설명·링크를 고친다. 설명은 그 앱의 스토어 짧은 설명과 같은 말을 쓴다. 소개한 기능에 무료 기한이나 횟수 같은 조건이 있으면 `<p class="app__note">`로 함께 적는다 — 스토어 글의 조건이 바뀌면 여기도 고친다. 지금 살 수 없는 유료 기능은 적지 않는다. 밖으로 나가는 링크(스토어, 방침, 약관)는 새 창으로 연다(`target="_blank" rel="noopener"`).
3. 강조색이 필요하면 `site.css`의 `--sleep-ink`·`--move-ink`·`--eat-ink` 옆에 변수를 더하고 `.app--이름 { --accent: … }`를 만든다. 밝은 화면과 어두운 화면 값을 둘 다 넣는다. 작은 글자에 쓰는 색이라 흰 바탕과 칩 바탕 양쪽에서 명도 대비 4.5:1을 넘겨야 한다.
4. 출시하면 `출시 준비 중` 칩을 지우고 칩 목록 아래에 Google Play 단추(`<a class="button app__get">`)를 넣는다(한손일지 카드가 그렇게 한다). 구역 머리말의 "출시하면 이 자리에…" 문장도 함께 고친다.
5. 앱의 수가 바뀌면 첫 화면의 아이콘 묶음(`.stack`, 지금은 세 장 자리)과 큰 제목·소개 문장, `<head>`의 설명 두 줄, "만드는 앱" 아래의 문장을 함께 고친다.
6. "만드는 원칙"은 올라와 있는 모든 앱에 참인 말만 적는다. 앱을 더할 때 세 문장이 그 앱에도 맞는지 본다.

## 확인

```bash
python3 -m http.server 4173   # http://localhost:4173
```

## Google Search Console 인증 파일

Search Console이 준 `google….html` 파일은 저장소 루트에 그대로 두고 지우지 않는다. 지우면 소유 인증이 풀린다.
