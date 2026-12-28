# 앱테크·응모 보드 (PWA 설치 패키지)

안드로이드 휴대폰 홈 화면에 앱처럼 설치해서 전체화면으로 쓸 수 있는 패키지입니다.

## 포함된 파일
- `index.html` — 메인 앱 화면 (퀴즈 정답 복사, 완료 체크, 응모 발표 D-day, 상태 전환)
- `manifest.json` — 앱 이름·아이콘·전체화면 실행 설정
- `sw.js` — 오프라인에서도 열리도록 캐시하는 서비스워커
- `icon-192.png` / `icon-512.png` — 홈 화면 앱 아이콘

## 가장 쉬운 설치 방법 (Netlify Drop, 1분)
1. PC 브라우저에서 https://app.netlify.com/drop 접속 (무료)
2. 압축을 푼 **`apptech-board-pwa` 폴더**를 그대로 화면에 드래그&드롭
3. 생성된 `https://...netlify.app` 주소를 휴대폰 **크롬(Chrome)** 으로 열기
4. 화면 상단 **`앱 설치`** 버튼(또는 크롬 메뉴 `⋮` → **`앱 설치` / `홈 화면에 추가`**) 누르기

## GitHub Pages로 올릴 때
1. GitHub 저장소를 만들고 이 폴더 안의 5개 파일을 루트에 업로드
2. Settings → Pages → Source: Deploy from a branch (`main` / `/root`)
3. 발급된 `https://<아이디>.github.io/<저장소명>/` 주소를 크롬에서 열고 앱 설치

## 참고
- 체크·상태 변경 기록은 휴대폰 브라우저(`localStorage`)에 저장됩니다.
- 피클 앱 밖에서 도는 독립 앱이므로, 이후 새 정답/응모 내역을 반영하려면 `index.html`을 교체해 다시 올리시면 됩니다.
