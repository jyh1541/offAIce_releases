<img src="icon.png" width="96" alt="offAIce">

# offAIce

내 컴퓨터나 안 쓰는 안드로이드 폰을 AI 작업자들의 사무실로 만드는 프로그램입니다. 카드로 일을 맡기면 내가 로그인한 Claude Code, Codex, Antigravity가 일하고 진행과 결과를 한 화면에서 보여 줍니다.

이 저장소는 설치 파일을 나눠 주는 곳입니다. 프로그램 코드는 공개하지 않습니다.

## 내려받기

| 기기 | 파일 | 필요한 것 |
|---|---|---|
| 윈도우 | [offAIce-windows.exe](https://github.com/jyh1541/offAIce_releases/releases/latest/download/offAIce-windows.exe) | 윈도우 10이나 11 (64비트) |
| 맥 | [offAIce-mac.zip](https://github.com/jyh1541/offAIce_releases/releases/latest/download/offAIce-mac.zip) | macOS 13 이상. 실제 맥에서 충분히 시험하지 못한 시험판 |
| 안드로이드 | [offAIce-android.apk](https://github.com/jyh1541/offAIce_releases/releases/latest/download/offAIce-android.apk) | 안드로이드 8 이상 (64비트)과 저장 공간 4GB. 늘 켜 둘 안 쓰는 폰을 권합니다 |

바뀐 점과 지난 판은 [릴리즈 목록](https://github.com/jyh1541/offAIce_releases/releases)에 있습니다. 새 버전이 나오면 깔아 둔 오피스가 알려 줍니다.

## 설치

개인 개발자가 만들어 유료 인증서로 서명하지 않았습니다. 그래서 처음 열 때 운영체제가 모르는 프로그램이라고 알려 줍니다.

### 윈도우

1. 받은 파일을 엽니다.
2. Windows의 PC 보호 창이 뜨면 **추가 정보**를 누르고 **실행**을 누릅니다.
3. 화면에서 설치를 누르면 필요한 프로그램까지 차례로 깔립니다.

스마트 앱 컨트롤이 켜진 PC에서는 열 수 없습니다.

### 맥

1. zip을 풀어 `offAIce.app`을 엽니다.
2. 열 수 없다는 창이 뜨면 **완료**를 눌러 닫습니다.
3. 시스템 설정의 개인정보 보호 및 보안에서 **그래도 열기**를 누릅니다.

### 안드로이드

1. 폰에서 받은 파일을 엽니다.
2. 출처를 알 수 없는 앱이라고 나오면 설정에서 **이 출처 허용**을 켭니다.
3. 플레이 프로텍트가 알려 주면 자세히를 눌러 설치를 고릅니다.

## 알아 둘 것

- 오피스는 설치한 기기 안에서만 열립니다. 다른 기기에서 쓰려면 [Tailscale](https://tailscale.com/download)에 로그인해야 하고 설치한 사람과 같은 Tailscale 아이디로만 들어올 수 있습니다.
- AI 작업자는 내 계정의 권한으로 파일을 고치고 명령을 실행합니다. 밖으로 보내는 일은 승인함에서 먼저 묻지만 이 기능은 실수를 막는 것이지 완벽한 울타리가 아닙니다. 중요한 자료는 따로 백업해 두세요.
- Claude Code, Codex, Antigravity는 설치할 때 각 회사의 공식 주소에서 받습니다. 로그인과 요금과 약관은 쓰는 사람이 각 회사와 직접 맺습니다.

## 개인정보

만든 사람에게 보내는 정보는 없습니다. 카드와 파일과 대화는 설치한 기기에 저장됩니다. 다만 아래 기능은 다른 회사의 서버를 씁니다.

- AI에게 맡긴 일의 내용은 그 AI를 운영하는 회사로 갑니다.
- 음성 입력은 쓰는 브라우저의 음성 인식을 거칩니다. 크롬이라면 Google 서버입니다.
- 알림은 브라우저 회사의 알림 서버를 거치고 내용은 암호화됩니다.
- 설치할 때와 작업 프로그램의 새 버전을 확인할 때 각 프로그램의 공식 주소에 접속합니다.
- offAIce 새 버전이 나왔는지 하루에 네 번쯤 이 저장소의 파일 하나를 받아 봅니다. 이때 따로 보내는 정보는 없습니다.

## 받은 파일 확인하기

릴리즈마다 `SHA256SUMS.txt`가 있습니다. 윈도우는 `certutil -hashfile offAIce-windows.exe SHA256`, 맥은 `shasum -a 256 offAIce-mac.zip`으로 나온 값이 같은지 봅니다.

## 이용 조건과 라이선스

- 무료로 쓸 수 있습니다. 자세한 것은 [이용 조건](LICENSE.txt)에 있습니다.
- 안에 든 다른 프로그램은 각자의 라이선스를 따릅니다. 목록은 [NOTICE.txt](NOTICE.txt)에 있고 전문은 앱 안에서 볼 수 있습니다. 소스를 함께 내야 하는 것은 릴리즈의 `offAIce-open-source.tar.gz`에 있습니다.
- offAIce는 Anthropic, OpenAI, Google, Tailscale, Canonical이 만들거나 보증하거나 후원한 것이 아닙니다. 제품 이름과 상표는 각 권리자의 것입니다.
