# 출퇴근 위젯 (CommuteWidget)

PT Korea PLUG HR 사이트의 출근·퇴근·석식 버튼을 바탕화면에서 바로 누를 수 있는 macOS 위젯입니다.
총근무시간과 기준 근무시간도 함께 보여 줍니다.

## 다운로드

👉 **[CommuteWidget.zip 받기 (최신 버전)](https://github.com/hveju/commute-widget/releases/latest/download/CommuteWidget.zip)**

모든 버전: [Releases](https://github.com/hveju/commute-widget/releases)

## 설치 (처음 한 번)

1. 받은 `CommuteWidget.zip` 을 더블클릭해 풉니다.
2. `CommuteWidget` 앱을 **응용 프로그램(Applications)** 폴더로 옮깁니다.
3. 터미널을 열고 아래 한 줄을 실행합니다. (Apple 개발자 서명이 없는 앱이라 macOS 가 막는 것을 풀어 주는 것)
   ```
   xattr -dr com.apple.quarantine /Applications/CommuteWidget.app
   ```
4. 응용 프로그램 폴더에서 CommuteWidget 을 엽니다.
5. 바탕화면에 위젯이 나타나면 **우클릭 → 로그인…** 에서 본인 사원번호(T로 시작)와 PLUG 비밀번호를 입력합니다.

> 3번을 건너뛰고 열면 "확인되지 않은 개발자" 경고가 뜹니다. 그때는 **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기** 를 누르세요.
> 처음 켤 때 "키체인 항목을 사용하려고 합니다" 창이 뜨면 **항상 허용** 을 누르세요.

## 이미 예전 버전(1.0)이 깔려 있다면

위젯 우클릭 → **위젯 종료** 후, 위 설치 1~4번을 똑같이 하세요. (옮길 때 "대치") 로그인 정보와 설정은 그대로 남습니다.

## 업데이트

1.1.0 부터는 새 버전이 나오면 위젯이 알려 줍니다. **우클릭 → 업데이트 설치** 를 누르면 알아서 받아서 바꾸고 다시 켜집니다.

## 참고

- 회사 PLUG 사이트(hr.pt-korea.com)에 접속되는 네트워크에서만 동작합니다.
- 로그인 정보는 각 Mac 의 키체인에만 암호화되어 저장되며 외부로 보내지 않습니다.
- 색·새로고침 아이콘은 **우클릭 → 설정…** 에서 바꿀 수 있습니다.
- 문제가 생기면 `~/Library/Logs/CommuteWidget.log` 를 확인하세요.
