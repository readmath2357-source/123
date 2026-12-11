# 톡톡 123

떨어지는 블록을 터치해 0→1→2→3으로 올리고, 같은 숫자 3개를 터뜨리는 긴장감 낙하 퍼즐.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 게임 전체 (화면·사운드·로직·랭킹) |
| `firebase-config.js` | 랭킹 서버 연결 정보 (2단계에서 채움) |
| `firestore.rules` | 랭킹 보안 규칙 (Firebase 콘솔에 붙여넣는 용도, 사이트에는 영향 없음) |
| `manifest.webmanifest` | 폰 홈 화면에 앱처럼 설치하기 위한 정보 |
| `sw.js` | 한 번 접속하면 인터넷 없이도 게임이 열리게 해줌 |
| `icons/` | 앱 아이콘 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리게 하는 빈 파일 |

---

## 1단계: GitHub Pages로 사이트 열기 (10분)

1. GitHub 로그인 → 오른쪽 위 **+** → **New repository**
2. 이름 입력 (예: `tok123`) → **Public** → **Create repository**
3. **uploading an existing file** 클릭 → 이 폴더의 파일과 `icons` 폴더를 통째로 끌어다 놓기 → **Commit changes**
   - `.nojekyll`처럼 점으로 시작하는 파일이 안 보이면 숨김 파일 보기를 켜고 함께 올리세요.
4. 저장소 **Settings** → 왼쪽 **Pages**
5. **Source**: `Deploy from a branch` / **Branch**: `main`, `/ (root)` → **Save**
6. 1~2분 뒤 주소가 생깁니다: `https://내아이디.github.io/tok123/`

여기까지만 해도 게임은 완전히 돌아갑니다. 랭킹 화면에는 "랭킹 서버가 아직 연결되지 않았어요"라고 나옵니다.

## 2단계: 랭킹 연결하기 (Firebase, 무료 요금제로 충분)

1. https://console.firebase.google.com → **프로젝트 추가** → 이름 입력 (애널리틱스는 꺼도 됨)
2. 프로젝트 홈에서 **웹 앱 추가(</> 아이콘)** → 앱 이름 입력 → 등록
   - 화면에 나오는 `firebaseConfig = { ... }` 안의 값들을 `firebase-config.js`에 그대로 옮겨 적기
3. 왼쪽 메뉴 **Authentication** → 시작하기 → **로그인 방법**에서 **익명** 사용 설정
   - 같은 Authentication의 **설정 → 승인된 도메인**에 `내아이디.github.io` 추가
4. 왼쪽 메뉴 **Firestore Database** → 데이터베이스 만들기 → 위치는 `asia-northeast3 (서울)` 추천 → **프로덕션 모드**
5. Firestore의 **규칙** 탭 → 내용을 지우고 `firestore.rules` 파일 내용을 붙여넣기 → **게시**
6. 수정한 `firebase-config.js`를 GitHub 저장소에 다시 올리기

이제 사이트에서 게임이 끝나면 최고 기록이 랭킹에 올라갑니다. 가입 절차는 없고, 기기마다 익명 계정이 자동으로 만들어집니다.

> `firebase-config.js`의 값들은 원래 공개되는 값이라 GitHub에 올려도 괜찮습니다. 남의 기록을 고치거나 지우는 건 `firestore.rules`가 막습니다.

## 폰에 앱처럼 설치

- **안드로이드(크롬)**: 주소 접속 → 메뉴(⋮) → **홈 화면에 추가** 또는 **앱 설치**
- **아이폰(사파리)**: 주소 접속 → 공유 버튼 → **홈 화면에 추가**

## 게임을 수정했을 때

1. 저장소에서 바뀐 파일(보통 `index.html`)을 새 파일로 교체해 올리기
2. `sw.js` 맨 위 `const VERSION = 'tok123-v2';`의 숫자를 하나 올리기 (`v3`, `v4`…)
   - 안 올리면 이미 접속했던 사람에게는 예전 버전이 보일 수 있어요.

## 알아둘 점

- 랭킹 기록은 기기(브라우저)마다 따로입니다. 브라우저 데이터를 지우면 새 사람으로 취급돼요.
- 점수는 기기에서 계산해서 올리는 방식이라, 작정하고 조작하는 것까지는 막지 못합니다. 상금을 거는 랭킹이라면 서버 검증을 따로 붙여야 해요.
- 이 기기에 저장되는 것: 최고 점수, 닉네임, 볼륨·진동 설정, 튜토리얼 완료 여부.
- 배경음악과 효과음은 외부 음원 없이 브라우저에서 실시간으로 합성합니다.
- 글꼴: Anton, Black Han Sans (Google Fonts, SIL Open Font License)
