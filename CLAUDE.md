# stikku — CLAUDE.md

## 프로젝트 개요
커플 전용 이모지 스티커 보드. 부여자가 1회용 링크를 생성하면 수신자가 열어서 포도알 슬롯에 스티커를 붙이는 방식.

## 기술 스택
- **프론트엔드**: 순수 HTML + CSS + JS (빌드 도구 없음)
- **백엔드**: Firebase Firestore (SDK v10.7.1 compat CDN)
- **배포**: Vercel (GitHub 연동, push 시 자동 재배포)
- **폰트**: Google Fonts — Noto Sans KR

## 실행 명령어
```bash
# 로컬 서버 (file:// 프로토콜은 Firebase 불가)
python -m http.server 8080

# 배포 (GitHub push → Vercel 자동 빌드)
git add . && git commit -m "..." && git push
```

## 디렉토리 구조
```
sticker-app/
├── index.html    — 랜딩 (보드/부여자 링크)
├── giver.html    — 부여자 페이지 (PIN 게이트 + 링크 생성)
├── board.html    — 스티커 보드 (포도알 슬롯 + 토큰 처리)
├── CLAUDE.md
└── README.md     — Firebase 연결 방법 상세
```

## Firestore 컬렉션
| 컬렉션 | 주요 필드 |
|--------|-----------|
| `tokens` | `emoji`, `used: bool`, `createdAt` |
| `stickers` | `emoji`, `grapeIndex: 0~39`, `createdAt`, `fromToken` |

## 코딩 컨벤션
- CSS/JS 전부 해당 HTML 파일 내 인라인 (`<style>`, `<script>`)
- Firebase compat API 사용 (`firebase.firestore()` 방식, 모듈형 아님)
- `firebaseConfig`는 `giver.html`과 `board.html` 각각에 직접 삽입
- 부여자 PIN은 `giver.html` 내 `GIVER_PIN` 상수로 관리 (현재 `"1004"`)
- 포도알 배열은 `board.html` 내 `ROWS = [2,3,4,5,6,6,5,4,3,2]` (총 40개)

## 현재 상태
**완료**
- [x] 3페이지 구성 (index / giver / board)
- [x] 1회용 토큰 생성 → URL 공유 → 사용 처리
- [x] 포도알 슬롯 시스템 (40개, 위에서부터 순서 배치)
- [x] 스티커 착지 애니메이션 + 스파클 오버레이
- [x] giver.html PIN 게이트 (세션 유지)
- [x] Firestore 실시간 동기화 (`onSnapshot`)
- [x] Vercel 배포 → https://stikku.vercel.app
- [x] Firebase 설정 입력 완료

**예정/미완료**
- [ ] Firestore 보안 규칙 강화 (현재 테스트 모드 30일 제한)
- [ ] 포도알 40개 초과 시 UI 처리 (현재 "꽉 찼어요" 메시지만)
- [ ] 모바일 레이아웃 세부 조정

## 주의사항
- `firebaseConfig`는 **두 파일 모두** 수정해야 함 (giver.html, board.html)
- Firebase 테스트 모드 규칙은 **30일 후 만료** → Console에서 갱신 필요
- `giver.html` PIN은 소스에 평문 노출됨 — 보안이 중요하면 Firebase Auth 도입 필요
- `grapeIndex`는 Firestore에서 중복 방지 로직 없음 (토큰 동시 사용 시 race condition 가능)
- 로컬에서 `file://`로 열면 Firebase CORS 오류 발생 → 반드시 로컬 서버 사용
