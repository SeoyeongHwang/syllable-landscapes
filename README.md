# syllable-landscapes

한글 크로매틱 타자기. 한글을 타이핑하면 글자 대신 색 블록이 찍힙니다.
Katy Gero의 [Chromatic Typewriter](https://www.katygero.com/digitalpoetry/chromatic-typewriter/)에서 출발했습니다.

## 규칙

- 한 음절 = 정사각형 하나. 타이핑하며 조합되는 대로 실시간으로 다시 그려집니다.
- 초성, 중성(모음), 종성마다 색이 있고, 정사각형 안의 자리는 모아쓰기 구조를 따릅니다.
- 모음 영역의 너비는 모두 한 변의 1/3로 고정입니다.
- 받침이 있으면 아래쪽 1/3 띠가 종성 자리입니다.
- 겹받침
  - 가로모음: 종성 띠를 좌우로 나눠 순서대로 배치
  - 세로모음: 첫 자음은 아래 띠 왼쪽, 둘째 자음은 오른쪽 아래 모서리
- 띄어쓰기는 정사각형 하나 너비(기본값, 끌 수 있음).

## 색 조합

봄, 여름, 가을, 겨울, 공원, 해변, 지중해.
팔레트 칸을 눌러 색을 바꾸면 브라우저에 저장되고, `색 초기화`로 되돌릴 수 있습니다.
기본 팔레트는 `index.html` 스크립트의 `PRESET`에 있습니다.

## 저장

`SVG 저장`은 블록을 사각형 벡터로, `PNG 저장`은 화면 크기 그대로 저장합니다.

## 배포 (GitHub Pages)

Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
몇 분 뒤 `https://seoyeonghwang.github.io/syllable-landscapes/` 에서 열립니다.
