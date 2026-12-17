# 릴레이쓱쓱 교실용 웹사이트

원본 '릴레이쓱쓱'의 교실 그림 릴레이 흐름을 참고해 만든 별도 구현 예시입니다.

## 포함 파일
- `index.html` : 교사/학생 화면 및 게임 코드
- `database.rules.json` : Firebase Realtime Database 규칙 예시

## 먼저 알아둘 점
여러 기기에서 실시간으로 방과 학생 정보를 공유하려면 Firebase 프로젝트가 필요합니다.
현재 `index.html`의 `firebaseConfig`는 자리표시자이므로, 본인 Firebase 프로젝트의 웹 앱 설정으로 교체해야 합니다.
이 폴더를 GitHub Pages 등에 올리면 웹 주소로 접속할 수 있습니다.

## Firebase 설정
1. Firebase 콘솔에서 프로젝트를 만듭니다.
2. Authentication에서 익명 로그인을 사용 설정합니다.
3. Realtime Database를 만들고 `database.rules.json` 내용을 규칙에 게시합니다.
4. 웹 앱 설정은 이미 입력되어 있습니다. Authentication의 익명 로그인을 켜고 Realtime Database 규칙을 설정하세요.
5. `index.html`과 `database.rules.json`을 웹 호스팅에 배포합니다.

## 현재 구현 범위
- 교사 방 생성 및 4자리 코드 발급
- 학생 익명 입장 및 분단/자리 선택
- 분단 수, 제한 시간, 협동/전달 모드, 주제 설정
- 순서에 따른 그림 그리기 화면과 펜 색상/지우개/되돌리기
- 제출 그림 저장, 정답 제출 화면, 점수 집계 UI
- 학생이 아닌 차례에는 눈 감기 안내 화면 표시

## 참고
실제 수업에서 사용하기 전 여러 기기로 테스트하세요. 이 버전은 원본 사이트의 모든 세부 동작을 완전히 복제한 것이 아닌, 핵심 흐름을 구현한 독립형 초안입니다. Firebase 규칙은 배포 전에 인증/권한 검토가 필요합니다.
