# 통합 배차 프로그램 (웹사이트)

강호 · 진우 · 정명 · 3공장 · 에프유 납품 배차를 고객사 재고 파일과 현대차 생산계획(ALC) 파일로 자동 작성합니다.

- 사이트 주소: https://hangang.cloud/ (예전 주소 https://gregwkd1000-lang.github.io/hglogics/ 는 자동으로 넘어감)
- 로그인한 사람은 모두 같은 데이터(올린 엑셀, 배차 규칙, 고친 배차)를 봅니다.
- 데이터는 이 저장소가 아니라 회사 구글 계정의 스프레드시트·드라이브(Apps Script 서버)에 저장됩니다.
- 서버 주소는 `config.js`에 있습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 프로그램 |
| `config.js` | 서버(Apps Script 웹 앱) 주소 |
| `lib/` | 엑셀 읽기·이미지 만들기 모듈 |

## 새 버전으로 바꾸기

**Add file → Upload files**에서 새 `index.html`을 올리고 **Commit changes**를 누릅니다.
같은 이름의 파일은 덮어써집니다. `config.js`는 건드리지 않습니다.
