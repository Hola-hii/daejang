# 대장이 맞이 준비 (GitHub Pages + Firebase 버전)

부부가 로그인 없이 링크만으로 같이 쓰는 출산 준비 체크리스트예요.
Claude 버전과 기능이 같고, 홈 화면의 **백업 복사 / 백업 불러오기**로 두 버전 사이에 데이터를 옮길 수 있어요.

## 파일
| 파일 | 용도 |
|---|---|
| index.html | 앱 본체 |
| config.js | Firebase 연결 정보 (직접 채워야 함) |
| firestore.rules | 데이터 보안 규칙 (Firebase에 붙여 넣기) |
| manifest.webmanifest, icon*.png, apple-touch-icon.png | 폰 홈 화면 아이콘(왕관 아기) |

---

## 1. Firebase 만들기 (약 7분)
1. https://console.firebase.google.com 에 구글 계정으로 들어가 **프로젝트 추가**
   - 이름: `daejang` 처럼 아무거나 / Google 애널리틱스는 **끄기**
2. 프로젝트 첫 화면에서 **웹 앱 추가(`</>` 아이콘)**
   - 앱 이름 아무거나, "Firebase 호스팅"은 체크하지 않음 → 등록
   - 화면에 나오는 `firebaseConfig = { ... }` 안의 값을 **config.js**에 그대로 옮겨 적기
3. 왼쪽 메뉴 **빌드 → Firestore Database → 데이터베이스 만들기**
   - 위치: `asia-northeast3 (서울)`
   - **프로덕션 모드**로 시작
4. Firestore 화면의 **규칙** 탭에서 기존 내용을 지우고 **firestore.rules** 내용을 붙여 넣고 **게시**

## 2. GitHub에 올리기 (약 5분)
1. GitHub에서 **New repository** → 이름 예: `daejang` → **Public** → Create
   (무료 계정에서 GitHub Pages는 Public 저장소만 돼요. 체크 내용은 저장소가 아니라 Firebase에 저장돼서 공개되지 않아요.)
2. **Add file → Upload files**로 이 폴더의 파일을 모두 끌어다 놓고 **Commit changes**
3. **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `/(root)` → Save
4. 1~2분 뒤 `https://<아이디>.github.io/daejang/` 주소가 생겨요.

> GitHub이 config.js의 apiKey를 보고 "비밀키 노출" 경고를 보낼 수 있어요. Firebase 웹 키는 원래 공개용이라 괜찮아요. 데이터는 규칙(1-4)이 지켜요.

## 3. 처음 쓰기
1. 엄마 폰 Safari에서 주소 열기 → 홈 화면 아래 **새 공유 공간 만들기**
2. 주소창이 `...?r=긴글자` 로 바뀌어요. **이 주소가 우리 집 열쇠예요.**
3. 홈 화면 **함께 쓰기 → 공유 링크 복사** → 카톡으로 남편에게 보내기
4. 두 사람 모두 **그 링크로** Safari에서 열고 → 공유 버튼 → **홈 화면에 추가** (왕관 아기 아이콘이 생겨요)
5. 각자 **이 폰 사용자 이름**에 엄마 / 아빠 입력 → 체크하면 누가 했는지 표시돼요.

## 4. Claude 버전 데이터 옮기기
1. Claude 앱(대장이 맞이 준비) 홈 → **백업 → 백업 복사**
2. GitHub 앱 홈 → **백업 불러오기** → 붙여 넣기 → **불러오기**

## 5. Claude 버전으로 되돌리기
반대로 하면 돼요: GitHub 앱에서 **백업 복사** → Claude 앱에서 **백업 불러오기**.
Claude 앱은 지우지 않고 그대로 있으니 언제든 돌아갈 수 있어요.

## 주의
- 공유 링크(`?r=...`)를 아는 사람은 누구나 보고 고칠 수 있어요. 두 분만 갖고 계세요.
- 메모 칸에 주민번호·계좌 같은 민감한 정보는 적지 마세요.
- 링크를 잃어버리면: 앱을 연 폰에는 공간이 기억돼 있어요. 홈 → 공유 링크 복사로 다시 꺼낼 수 있어요.
- 사용량은 Firebase 무료 범위(하루 읽기 5만·쓰기 2만 회)에 한참 못 미쳐요.
