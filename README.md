<!-- 배너 이미지를 docs/images/banner.png 에 넣은 뒤 아래 주석을 해제하세요 -->
<!-- <p align="center"><img src="docs/images/banner.png" width="100%" alt="FLIPI Music banner"/></p> -->

<h1 align="center">FLIPI Music</h1>

<p align="center">
  <b>Feel your mood, Flip your vibe</b><br/>
  그날의 감정과 음악을 함께 기록하는 감정 일기 · 음악 추천 앱
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/>
  <img src="https://img.shields.io/badge/Retrofit-48B983?style=flat-square"/>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white"/>
</p>

<p align="center">
  🥇 <b>2025 Programming GURU2 해커톤 Android 부문 최우수상</b> · 2025.07 – 2025.08 · 24조
</p>

---

## 프로젝트 소개

**FLIPI**는 기분을 전환한다는 **Flip**과 나를 뜻하는 **i**를 합친 이름이에요.

매일 반복되는 통학길에서 음악으로 그날의 기분을 바꾸던 경험에서 출발했어요. 음악을 듣는 데서 그치지 않고, **그날의 감정과 날씨, 그리고 함께 들은 노래를 하나의 일기로 남기는 앱**을 만들었어요. 친구를 팔로우해서 서로의 플레이리스트를 구경할 수도 있어요.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 🌤 **기분 · 날씨 기반 노래 추천** | 오늘 기분과 현재 위치의 날씨(OpenWeatherMap)에 맞는 노래를 홈에서 추천 |
| 📔 **감정 일기** | 기분 아이콘과 그날의 노래를 함께 기록하고, 캘린더에서 다시 보기 |
| 🎵 **음악 검색 · 플레이리스트** | iTunes Search API로 곡을 검색하고 나만의 플레이리스트 만들기·편집 |
| 📺 **유튜브 플레이리스트 연동** | YouTube Data API로 유튜브 플레이리스트를 불러와 감상 |
| ⏱ **집중 모드** | 음악과 함께 쓰는 집중 타이머와 기간별 집중 통계 차트 |
| 👥 **소셜** | 사용자 검색, 팔로우 · 팔로워, 다른 사용자 프로필과 플레이리스트 보기 |
| 🔐 **회원 관리** | Firebase Authentication 로그인 · 회원가입, Firestore · Storage 데이터 저장 |

## 실행 화면

| 로그인 | 회원가입 | 홈 · 기분 / 날씨 추천 | 음악 검색 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/app-login.jpg" width="190"/> | <img src="docs/images/screen-signup.png" width="190"/> | <img src="docs/images/screen-home.png" width="190"/> | <img src="docs/images/screen-search.png" width="190"/> |

| 플레이리스트 보관함 | 감정 일기 | 집중 타이머 · 통계 | 다른 사용자 프로필 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/screen-storage.png" width="190"/> | <img src="docs/images/screen-diary.png" width="190"/> | <img src="docs/images/screen-focus-timer.png" width="190"/> | <img src="docs/images/screen-user-profile.png" width="190"/> |

<p align="center">
  ▶️ <a href="https://youtu.be/jn3zm9n_R8o"><b>시연 영상 보기 (YouTube)</b></a>
</p>

### 화면 설계 (Figma)

| 로그인 · 프로필 | 홈 · 사용자 화면 | 유튜브 플레이리스트 연동 |
| :---: | :---: | :---: |
| <img src="docs/images/design-login-profile.jpg" width="280"/> | <img src="docs/images/design-home-profile.jpg" width="280"/> | <img src="docs/images/design-youtube-playlist.jpg" width="280"/> |

## 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| Language | Kotlin |
| UI | XML, Material Components, Navigation Component (Safe Args) |
| Network | Retrofit2, OkHttp, Gson |
| Backend | Firebase Authentication, Cloud Firestore, Firebase Storage |
| Library | Glide, MPAndroidChart, Play Services Location |
| External API | iTunes Search API, YouTube Data API v3, OpenWeatherMap API |
| Design | Figma |

## 내 역할 · 김도연

- **팀장**으로 서비스 기획과 Git 협업 규칙, 역할 분배를 맡았어요
- 앱 **전체 UI 디자인**을 Figma로 설계했어요. 처음 맡은 앱 디자인이라 교수님과 팀원들의 피드백을 받으며 화면 구성과 이동 흐름을 다듬었어요
- **프로필 · 플레이리스트 · 일기** 기능 개발을 담당했어요

## 실행 방법

1. Android Studio에서 프로젝트 열기
2. Firebase 콘솔에서 `google-services.json`을 받아 `app/` 폴더에 넣기
3. `app/src/main/assets/secret_keys.json`에 API 키 추가
   ```json
   { "YOUTUBE_API_KEY": "YOUR_KEY", "OWM_API_KEY": "YOUR_KEY" }
   ```
4. 빌드 후 실행

---

<p align="center"><sub>원본 팀 저장소: <a href="https://github.com/ammgree/FLIPI">ammgree/FLIPI</a></sub></p>
