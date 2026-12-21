# 🐱🚀 우주 고양이 택배 대모험

> **AI로 하루 1스텝 게임 만들기** 시리즈 — HTML5 Canvas(1080×1920, 9:16 세로형)로 만드는 게임 개발 과정입니다.

우주 고양이 택배 기사가 별빛 우주를 누비며 택배 상자를 배달하는 게임을, 하루에 한 스텝씩 완성해 갑니다.

## ▶ 바로 플레이

- **Day 4 (최신)**: <https://thejmh.github.io/spacecatdelivery/day4.html>
- **Day 3**: <https://thejmh.github.io/spacecatdelivery/day3.html>
- **Day 2**: <https://thejmh.github.io/spacecatdelivery/day2.html>
- **랜딩 페이지**: <https://thejmh.github.io/spacecatdelivery/>
- **HTML 파일 다운로드** (Day 4): <https://raw.githubusercontent.com/thejmh/spacecatdelivery/main/day4.html>
  (받은 `day4.html` 파일을 PC·모바일 브라우저로 열면 바로 실행됩니다.)

### 조작법 (Day 4)
- **PC**: 방향키(`← ↑ ↓ →`) 또는 `W A S D`
- **모바일**: 화면을 터치한 채 드래그 (가상 조이스틱)
- 황금 별(+10)·보너스 택배 상자(+30)를 모으고, 운석을 피하세요. 부딪히면 하트가 1개 줄어요 (하트 3개).
- **5초마다 레벨 업**(LV.1 → LV.9) — 올라갈수록 운석이 빨라지고 스폰 간격이 짧아집니다.
- **BEST 최고 점수·MAX 최고 콤보 자동 저장**(`localStorage`) — 이전 기록을 넘으면 `NEW RECORD!`, 레벨 업 때 `SPEED UP!` 연출.
- 가만히 두면 1초 뒤 자동 데모가 시작됩니다. `day4.html?demo=1` 로 열면 처음부터 자동 데모로 시작합니다.

## 🎬 유튜브 쇼츠 시리즈

| 회차 | 내용 | 영상 |
| --- | --- | --- |
| Day 1 | 기획 · 캐릭터 시안 | <https://youtube.com/shorts/OuYMeCOrw-I> |
| Day 2 | 캐릭터 화면 이동·조작 구현 | <https://youtube.com/shorts/4clUhjbmFY8> |
| Day 3 | 황금 별 수집 & 운석 충돌 | <https://youtube.com/shorts/g-L05pC9lCQ> |
| Day 4 | 최고 점수 저장 & 난이도 상승 | <https://youtube.com/shorts/6saA7AVi4us> |

## 📅 진행 현황

| Day | 내용 | 파일 |
| --- | --- | --- |
| Day 1 | 기획·캐릭터 시안 (영상으로 공개) | — |
| Day 2 | 캐릭터 화면 이동·조작 (키보드·터치 조이스틱, 관성 이동, 자동 데모, 별·네온 도형 배경) | [`day2.html`](day2.html) |
| Day 3 | 황금 별·보너스 상자 수집, 콤보, 운석 충돌·하트·게임 오버·재시작, 효과음 | [`day3.html`](day3.html) |
| Day 4 | 최고 점수·최고 콤보 저장, 5초마다 레벨 업 난이도 상승, NEW RECORD!·SPEED UP! 연출 | [`day4.html`](day4.html) |

## 📁 구성

```
index.html      # 버전 목록 랜딩 페이지
day2.html       # Day 2 게임 (단일 HTML, 이미지 내장 — 외부 의존성 없음)
day3.html       # Day 3 게임 (단일 HTML, 이미지 내장 — 외부 의존성 없음)
day4.html       # Day 4 게임 (단일 HTML, 이미지 내장 — 외부 의존성 없음)
assets/bg.jpg   # 대표 배경 이미지 (OG 이미지 · 배경용)
README.md
```

## 🛠️ 기술 메모

- 외부 라이브러리 없이 순수 HTML5 Canvas + JavaScript로 동작하는 **단일 HTML 파일**입니다.
- 1080×1920(9:16) 캔버스를 화면 크기에 맞춰 자동 스케일링합니다.
- 이미지는 base64로 내장되어 있어 파일 하나만 있으면 오프라인에서도 실행됩니다.
- GitHub Pages로 호스팅합니다.

---

매일 한 스텝씩 업데이트됩니다. 🐾
