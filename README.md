# 사랑하우스 비서실

디동이의 사랑하우스 비서실 — 공구·협업·정산 현황을 한눈에 보는 모바일 대시보드입니다.

- 공개 페이지: https://didongi.github.io/Sarang-office/
- 아이폰 사파리에서 위 주소를 열고 **공유 → 홈 화면에 추가**를 누르면 앱처럼 사용할 수 있습니다.
- 상단 우측 토글 버튼으로 **낮 모드 / 밤 모드**를 바꿀 수 있고, 선택은 기기에 저장됩니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 대시보드 본문 (디자인·카드 데이터·필터·테마 토글 포함) |
| `apple-touch-icon.png` | iOS 홈 화면 아이콘 (180×180) |
| `favicon.png` | 브라우저 탭 아이콘 |
| `icon-512.png` | 안드로이드/매니페스트용 아이콘 (512×512) |
| `manifest.webmanifest` | 웹앱 매니페스트 |

## 현황 업데이트 방법

`index.html`의 `ITEMS` 배열에서 해당 항목의 `status`(open / prog / reply / settle / done), `badge`, `detail`을 고치고 커밋하면 1~2분 내에 페이지에 반영됩니다.
