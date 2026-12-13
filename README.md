# DAILY FIT v2.0

## 배포
1. 기존 v1.6에서 JSON 백업을 저장합니다.
2. ZIP을 풀고 GitHub에서 Public 저장소 daily-fit을 생성합니다.
3. index.html, manifest.json, service-worker.js, README.md, icons 폴더를 저장소 최상단에 업로드합니다.
4. Settings > Pages > Deploy from a branch > main > /(root) > Save.
5. 발급된 HTTPS 주소를 Chrome에서 열고 앱 설치 또는 홈 화면에 추가를 선택합니다.
6. 기존 백업을 복원합니다. 최초 온라인 접속 후 오프라인 실행을 확인합니다.

## PC 테스트
VS Code에서 폴더를 열고 터미널에서 `py -m http.server 8000` 실행 후 http://localhost:8000 접속 (Python 설치된 경우). 파일 직접 실행은 PWA 설치 테스트가 아닙니다.

## 업데이트
기존 저장소와 주소를 유지하고 변경 파일을 업로드합니다. service-worker.js의 CACHE 버전도 변경합니다. 앱을 닫고 다시 열어 새 버전을 확인합니다. 기록은 기기별 저장이며 자동 동기화되지 않습니다. 브라우저 데이터 삭제 전 백업하세요.

Created By OCTA
