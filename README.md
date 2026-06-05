# 🖥️ Windows XP 웹 데스크톱 — 1조

> **웹프로그래밍기초 기말 프로젝트**
> 2000년대 초, 한국의 어느 컴퓨터 화면을 5명이 협업으로 재현했습니다.
> 부팅 → 로그인 → 데스크톱 → 여러 프로그램 → 종료까지, 한 번 켜고 끄는 흐름을 그대로 담았습니다.

---

## 👥 팀 & 파트 분담

| 담당 | 파트 | 폴더 | 주요 파일 |
|------|------|------|-----------|
| **정인겸** | 시스템 · 프레임 *(기본 틀)* | `/` (루트) | `boot.html` · `login.html` · `main.html` · `mycomputer.html` · `recyclebin.html` · `common.css` · `app.css` |
| **백경록** | 브라우저 (옛 IE6 / 야후) | `browser/` | `ie6.html` · `yahoo.html` |
| **가정운** | 시스템 종료 | `shutdown/` | `shutdown1.html` |
| **이한결** | 생산성 · 오락 | `apps/` | `calc.html` · `gallery.html` · `game.html` · `memo.html` |
| **윤희근** | 미디어 · 팀 소개 | `media/` | `video.html` · `music.html` · `team.html` · `paint.html` |

> 정인겸의 파일이 전체를 잇는 **기본 틀**이라 루트에 두고, 각 조원 파트는 폴더로 구분했습니다.

---

## 🗺️ 화면 흐름

```
[boot.html]    부팅 (깃발 펄럭임 + 로딩바, 8초)
     ↓  meta refresh 자동 이동
[login.html]   사용자 선택 + 비밀번호
     ↓  폼 제출
[main.html]    바탕화면 · 시작 메뉴 · 작업표시줄 · 실시간 시계
     ↓  아이콘 클릭 → 창(iframe)으로 열림
   내 컴퓨터 · 휴지통 · 브라우저 · 계산기 · 그림판 · 곰플레이어 · 팀 소개 …
     ↓  시작 → 시스템 종료
[shutdown]     종료 화면 → 다시 부팅으로 (수미상관)
```

---

## 📁 폴더 구조

```
1조/
├─ boot.html · login.html · main.html        # 인겸: 부팅/로그인/데스크톱
├─ mycomputer.html · recyclebin.html          # 인겸: 기본 창
├─ common.css · app.css                        # 인겸: 공통 스타일
├─ assets/                                      # 공통 이미지 자산 (실제 XP 아이콘 등)
├─ browser/   (ie6, yahoo + icons, images)
├─ shutdown/       (shutdown1 + flag.png)
├─ apps/         (calc, gallery, game, memo + photo)
├─ media/     (video, music, team, paint + media)
└─ README.md
```

---

## ▶️ 실행 방법

1. 저장소를 내려받습니다 (clone 또는 ZIP).
2. **`boot.html`** 을 브라우저(크롬 권장)로 엽니다.
3. 8초 뒤 자동으로 로그인 화면으로 넘어갑니다. 사용자를 클릭하고 화살표를 누르면 데스크톱으로 진입합니다.

> 💡 1280×960 고정 캔버스를 화면 크기에 맞춰 축소합니다. **데스크톱(PC) / 가로 화면**에서 가장 잘 보입니다.

---

## 🧰 사용 기술

- **HTML** — 시맨틱 태그(`header`/`nav`/`footer`/`section`/`article`/`aside`), `form`, `iframe`, `table`, `audio`/`video`
- **CSS** — `@keyframes` 애니메이션, `flex`/`grid`, 그라데이션, `position`, `:hover`, `transition`
- **JavaScript** — 클릭 이벤트, `classList`, `style`, 화면 전환 (수업에서 배운 기초 범위 중심)

> 일부 추가 학습 코드(`meta refresh`, 실시간 시계, 미디어 제어 등)는 발표에서 별도로 설명합니다.

---

## 🚧 진행 상황

- [x] 인겸 기본 틀 (부팅 · 로그인 · 데스크톱 · 기본 창)
- [x] 각 조원 초안 통합 (파트별 폴더 구성)
- [ ] 이미지/미디어 경로 통일 (일부 파트 보완 중)
- [ ] `main.html` 에 각 파트 아이콘 + 창(iframe) 연결
- [ ] 발표 자료 · 시연 리허설

---

*Windows XP는 Microsoft의 상표입니다. 본 프로젝트는 학습 목적의 비상업적 재현물입니다.*
