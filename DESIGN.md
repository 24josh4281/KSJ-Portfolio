---
name: "김세진 · 컨설턴트의 AI 작업 노트"
description: "국문 AI 프로젝트 아카이브의 화면 기준. 적용 경로는 /ai-ko/."
colors:
  paper: "#f7f5ee"
  ink: "#193630"
  line: "#c6cabb"
  accent: "#924721"
  switch-surface: "#263f36"
  switch-text: "#cbd6cb"
  selected: "#d7edb1"
typography:
  display:
    fontFamily: '"Nanum Myeongjo", "Noto Serif CJK KR", Batang, serif'
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.038em"
  body:
    fontFamily: 'Inter, "Malgun Gothic", sans-serif'
    fontSize: "1rem"
    lineHeight: 1.85
rounded:
  frame: "3px"
  dialog: "4px"
spacing:
  switch-inset: "16px"
  frame-inset: "22px"
components:
  preview:
    rounded: "{rounded.frame}"
    backgroundColor: "{colors.switch-surface}"
  switch-option:
    textColor: "{colors.switch-text}"
    height: "44px"
---

## Overview

기후공시 컨설턴트가 AI를 실무에 적용한 과정과 수강생을 도울 방법을 보여 주는 국문 아카이브다. 첫 화면에서 작업 결과를 확인하고, 관심 있는 사례로 바로 이동할 수 있게 한다.

## Colors

종이색 바탕에 짙은 녹색 글자를 쓴다. 갈색은 제목의 AI와 본문 링크를 강조한다. 프로젝트 선택 영역은 짙은 녹색이며, 선택한 항목에는 종이색 바탕과 짙은 글자를 적용한다.

## Typography

페이지 제목과 사례 제목은 나눔명조, 설명과 조작 요소는 고딕체로 표시한다. 한글은 단어 단위로 줄을 바꾼다. 본문 행간은 글자 크기의 1.85배다.

## Layout

콘텐츠 너비는 화면의 90%, 최대 1,216px이다. 데스크톱에서는 이미지와 본문을 좌우에 놓는다. 760px 이하에서는 이미지, 검토 과정, 보조강사로서 도울 장면 순서로 읽는다.

## Elevation & Depth

그림자는 화면 예시와 바탕의 경계를 구분하는 데 쓴다. 사례 사이의 구분은 얇은 선과 여백으로 처리한다.

## Shapes

미리보기의 모서리는 3px, 확대 창은 4px로 둔다. 실제 장표와 도구 화면의 원래 비율을 유지한다.

## Components

- **프로젝트 선택** — 각 버튼은 높이 44px 이상의 조작 영역을 갖는다. 두 선택지를 같은 너비로 배치하고 선택한 항목은 밝은 면과 눌림 상태 속성으로 표시한다. 두 미리보기 중 하나를 선택하는 용도에 맞춰 [Apple의 분할 선택 지침](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)을 채택했다. [삼성 One UI](https://developer.samsung.com/one-ui/index.html)의 보기 영역과 조작 영역 구분도 검토했다.
- **이미지 확대** — 버튼으로 원본 비율의 이미지를 연다. 닫기 버튼 또는 Esc로 닫고 원래 버튼으로 돌아간다.
- **키보드 탐색** — 밝은 바탕은 갈색, 어두운 선택 영역은 연두색 초점 테두리를 쓴다. 동작 줄이기 설정에서는 부드러운 스크롤을 끈다.

## Do's and Don'ts

국문 사례에는 공개할 수 있는 실제 작업 화면이나 명시적으로 표시한 실습 예시를 쓴다. 새로운 사례를 추가할 때도 작업 결과, 사람이 검토한 부분, 수강생과 함께할 행동을 구체적으로 적는다.
