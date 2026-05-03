# 💖 커플 스티커 보드

소중한 사람에게 이모지 스티커를 선물하는 웹앱 프로토타입입니다.

## 파일 구조

```
sticker-app/
├── index.html   — 랜딩 페이지
├── giver.html   — 부여자 전용 (스티커 링크 생성)
├── board.html   — 수신자 보드 (스티커 확인 & 배치)
└── README.md
```

---

## Firebase 연결 방법

### 1. Firebase 프로젝트 생성

1. [Firebase Console](https://console.firebase.google.com/) 접속
2. **프로젝트 추가** 클릭 → 프로젝트 이름 입력 (예: `couple-sticker-board`)
3. Google Analytics는 건너뛰어도 OK

### 2. Firestore 데이터베이스 생성

1. 좌측 메뉴 → **Firestore Database** 클릭
2. **데이터베이스 만들기** 클릭
3. **테스트 모드**로 시작 (30일 후 규칙 수정 필요)
4. 위치: `asia-northeast3` (서울) 권장

### 3. 보안 규칙 설정

Firestore → **규칙** 탭에서 아래 내용으로 교체 후 게시:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tokens/{tokenId} {
      allow read, write: if true;
    }
    match /stickers/{stickerId} {
      allow read, write: if true;
    }
  }
}
```

> ⚠️ 프로토타입용 규칙입니다. 실서비스 전에 인증 기반 규칙으로 강화하세요.

### 4. 웹 앱 등록 후 설정값 복사

1. Firebase 프로젝트 설정(⚙️) → **일반** 탭 → 하단 **내 앱**
2. **웹** (`</>`) 아이콘 클릭 → 앱 닉네임 입력 후 등록
3. 표시되는 `firebaseConfig` 객체를 복사

### 5. HTML 파일에 설정값 입력

`giver.html`과 `board.html` 두 파일 모두에서 아래 부분을 찾아 실제 값으로 교체:

```js
// 여기에 Firebase 설정 입력
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",           // ← 교체
  authDomain:        "YOUR_PROJECT_ID.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

---

## 로컬 실행

`file://` 프로토콜에서는 Firebase가 동작하지 않으므로 로컬 서버를 사용하세요:

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

브라우저에서 `http://localhost:8080` 접속 후 `index.html` 열기

---

## 사용 방법

### 부여자 (스티커 주는 사람)
1. `giver.html` 북마크 (비밀 URL로 관리)
2. 원하는 이모지 선택
3. **💝 스티커 링크 만들기** 클릭
4. 생성된 링크를 상대방에게 전송 (카톡, 문자 등)

### 수신자 (스티커 받는 사람)
1. 받은 링크 클릭 → 스티커 낙하 애니메이션 재생
2. 링크는 1회용 (재사용 불가)
3. `board.html` 북마크 → 언제든 스티커 보드 확인
4. 스티커를 드래그해서 위치 자유롭게 변경
5. 스티커 위에 마우스 올리면 받은 날짜 툴팁 표시

---

## Firestore 컬렉션 구조

### `tokens`
| 필드 | 타입 | 설명 |
|------|------|------|
| `emoji` | string | 선택된 이모지 |
| `used` | boolean | 사용 여부 |
| `createdAt` | timestamp | 생성 시각 |
| `usedAt` | timestamp | 사용 시각 (used=true 시) |

### `stickers`
| 필드 | 타입 | 설명 |
|------|------|------|
| `emoji` | string | 스티커 이모지 |
| `x` | number | 보드 내 X 위치 (%) |
| `y` | number | 보드 내 Y 위치 (%) |
| `createdAt` | timestamp | 생성 시각 |
| `fromToken` | string | 원본 토큰 ID |

---

## 참고

- Firebase Spark(무료) 플랜으로 충분히 사용 가능합니다
- 스티커 위치 변경은 드래그 후 자동으로 Firestore에 저장됩니다
- 실시간 동기화: 두 기기에서 동시에 열면 변경 사항이 즉시 반영됩니다
