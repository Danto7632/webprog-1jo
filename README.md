# 🖥️ Windows XP 웹 데스크톱 — 1조

> **웹프로그래밍기초 기말 프로젝트**
> 2000년대 초, 한국의 어느 컴퓨터 화면을 5명이 협업으로 재현했습니다.
> 부팅 → 로그인 → 데스크톱 → 여러 프로그램 → 종료 → (전원 다시 켜기)까지, **켜고 끄는 한 바퀴(루프)**를 그대로 담았습니다.

---

## 👥 팀 & 파트 분담

| 담당 | 파트 | 폴더 | 주요 파일 |
|------|------|------|-----------|
| **정인겸** | 시스템 · 프레임 · 종료 *(기본 틀)* | `/` · `shutdown/` | `boot` · `login` · `main` · `mycomputer` · `recyclebin` · `shutdown/*` · `common.css` · `app.css` |
| **백경록** | 브라우저 (옛 IE6 / 야후) | `browser/` | `ie6.html` · `yahoo.html` |
| **가정운** | **PPT · 대본** *(발표 전담)* | 발표 자료 | `1조_발표초안.pptx` · 발표 대본 |
| **이한결** | 생산성 · 오락 | `apps/` | `calc.html` · `gallery.html` · `game.html` · `memo.html` |
| **윤희근** | 미디어 · 팀 소개 | `media/` | `video.html` · `music.html` · `team.html` · `paint.html` |

> 정인겸의 파일이 전체를 잇는 **기본 틀**이라 루트에 두고, 각 조원 파트는 폴더로 구분했습니다.
> **`help.html`** 은 특정 파트가 아닌 **공통 발표·설명 페이지**(도움말 및 지원)로, 시작 메뉴에서 열립니다.

---

## 🗺️ 화면 흐름 (수미상관 루프)

```
[boot.html]    부팅 (깃발 펄럭임 + 로딩바, 8초)
     ↓  meta refresh 자동 이동
[login.html]   사용자 선택(눈꽃·기타·나비·축구공) + 비밀번호
     ↓  폼 제출
[main.html]    바탕화면 · 시작 메뉴 · 작업표시줄 · 실시간 시계
     ↓  아이콘 클릭 → 창(iframe)으로 열림
   내 컴퓨터 · 휴지통 · 익스플로러 · 계산기 · 그림판 · 곰플레이어 · 팀 소개 …
     ↓  시작 메뉴 → 컴퓨터 끄기 → [끄기]
[shutdown/shutdown-progress.html]  "Windows를 종료하는 중..." (4초)
     ↓  meta refresh
[shutdown/shutdown.html]           꺼진 옛 컴퓨터 본체 화면
     ↓  본체 중앙 전원 버튼 클릭
[boot.html]    다시 부팅 ↻ (루프)
```

---

## 📁 폴더 구조

```
1조/
├─ boot.html · login.html · main.html        # 인겸: 부팅/로그인/데스크톱
├─ mycomputer.html · recyclebin.html          # 인겸: 기본 창 (탐색기)
├─ help.html                                   # 공통: 도움말·발표 설명 페이지
├─ common.css · app.css                        # 인겸: 공통 스타일
├─ assets/                                      # 공통 이미지 자산 (실제 XP 아이콘 등)
├─ browser/    (ie6, yahoo + icons, images)    # 경록
├─ apps/       (calc, gallery, game, memo + photo)  # 한결
├─ media/      (video, music, team, paint + media, assets)  # 희근
├─ shutdown/   (shutdown-progress, shutdown, shutdown1)     # 종료 흐름
└─ README.md
```

### 파일 역할 (발표용)
- **main.html** — XP 데스크톱 프레임 (바탕화면·시작 메뉴·작업표시줄·창 시스템)
- **iframe** — 각 조원 프로그램을 창 안에 불러오는 연결부
- **common.css** — 부팅/로그인/종료 등 전체 화면의 공통 비율·색·폰트 토큰
- **app.css** — 내 컴퓨터/휴지통 같은 탐색기 창의 공통 스타일

---

## ▶️ 실행 방법

> ⚠️ **파일 더블클릭(`file://`)으로 열면** 크롬이 보안상 iframe(창 안 내용)을 막습니다.
> 반드시 **로컬 서버**로 열어주세요.

1. 저장소를 내려받습니다 (clone 또는 ZIP).
2. 터미널에서 `1조` 폴더로 이동 후:
   ```
   python3 -m http.server 8000
   ```
   (또는 VS Code에서 `main.html` 우클릭 → **Open with Live Server**)
3. 브라우저에서 **`http://localhost:8000/boot.html`** 접속.
4. 8초 뒤 자동으로 로그인 화면으로 넘어갑니다.

> 1280×960 고정 캔버스를 화면 크기에 맞춰 축소합니다. **PC / 가로 화면**에서 가장 잘 보입니다.

---

## 🧰 사용 기술 (배운 범위 중심)

- **HTML** — 시맨틱 태그(`header`/`nav`/`footer`/`section`/`article`/`aside`/`time`), `form`, `iframe`, `table`, `dl`, `details`/`summary`, `audio`/`video`, `pre`/`code`
- **CSS** — `@keyframes` 애니메이션, `flex`/`grid`, 그라데이션, `position`, `:hover`, `transition`, `border-collapse`
- **JavaScript** — `getElementById`, `classList`, `style`, `addEventListener`, `querySelectorAll`

> 추가 학습 코드(`meta refresh`, `Date`+`setInterval` 시계, `transform: scale`)는 발표에서 별도로 설명합니다.

---

## 🚧 진행 상황

- [x] 인겸 기본 틀 (부팅 · 로그인 · 데스크톱 · 기본 창)
- [x] 각 조원 초안 통합 (파트별 폴더)
- [x] **main.html 에 조원 9개 앱 아이콘 + 창(iframe) 연결 완료**
- [x] 드라이브 아이콘(플로피·CD) 등 깨진 자산 보완
- [x] 도움말 페이지(`help.html`) + 시작 메뉴 연결
- [x] 종료 흐름 완성 (종료 중 → 꺼진 컴퓨터 → 전원 클릭 → 재부팅 루프)
- [ ] 미디어 실제 영상·음악 파일 교체 (현재 더미/placeholder)
- [ ] 발표 자료(PPT·대본) · 시연 리허설 — **가정운 전담**

---

*Windows XP는 Microsoft의 상표입니다. 본 프로젝트는 학습 목적의 비상업적 재현물입니다.*
