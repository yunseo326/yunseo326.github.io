# yunseo326.github.io

로보틱스 및 데이터 분석 프로젝트를 소개하는 개인 GitHub Pages 랜딩 페이지입니다.

- [3Robot Project](https://yunseo326.github.io/3robot_project/) · [Source](https://github.com/yunseo326/3robot_project)
- [Top 5 Result](https://yunseo326.github.io/top-5-result-/) · [Source](https://github.com/yunseo326/top-5-result-)
- [Breakout Report](https://yunseo326.github.io/breakout-report/) · [Source](https://github.com/yunseo326/breakout-report)
- [Data Study · Kaggle Learning](https://yunseo326.github.io/data_study_bank/) · [Source](https://github.com/yunseo326/data_study_bank)
- [H-029 · VIX Tiered Leverage](https://yunseo326.github.io/h029-report/) · 이 저장소의 [`h029-report/`](h029-report/index.html)

## 공통 스타일

사이트의 디자인은 [`styles.css`](styles.css)에서 관리합니다. 새 HTML 페이지를 만들 때 `<head>`에 아래 링크를 넣으면 같은 기본 색상과 글꼴, 버튼·태그 스타일을 사용할 수 있습니다. 하위 폴더에 페이지를 만들면 CSS까지의 상대 경로를 조정하세요.

```html
<link rel="stylesheet" href="styles.css">
```

- **색상:** 짙은 갈색 배경 `#140d0b`, 아이보리 글자 `#fffaf4`, 살구색 강조 `#ffc38d`
- **글꼴:** 본문은 산세리프, 큰 제목은 세리프 계열
- **공통 요소:** `.button`(링크 버튼), `.button.primary`(강조 버튼), `.tag`(분류 태그), `.skip-link`(본문 바로가기)
- **페이지 구성:** 넓은 여백과 최대 1240px 콘텐츠 폭, 얇은 구분선, 둥근 버튼을 기본으로 사용합니다. 작은 화면에서는 한 열 배치를 사용합니다.

새 페이지의 색상이나 글꼴을 바꿀 때는 `styles.css`의 `:root` 변수를 수정해 전체 페이지에 반영하세요. `.hero`, `.projects`, `.project` 등은 현재 메인 페이지의 섹션 디자인입니다.
