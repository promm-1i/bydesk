# Bydesk PC program

The Windows program for Bydesk, the Android app that shows your own Windows PC on your phone or tablet and lets you
control it, on your home Wi-Fi or away from home.

- Download: `Bydesk-PC.zip` under [Releases](https://github.com/promm-1i/bydesk/releases/latest)
- Setup guide: https://noveriq.co.kr/bydesk/en/ (한국어: https://noveriq.co.kr/bydesk/)
- Phone app: Google Play, "Bydesk"

Windows 11, 64-bit. The PC program's screens are in Korean.

## Install

1. Unzip the file (right-click → Extract All) and run `bydesk-host.exe` in the new folder.
2. If "Windows protected your PC" appears, choose More info → Run anyway. The program is not code-signed yet.
3. Answer Yes to "이 PC에 설치할까요?" (Install on this PC?), then Yes on the Windows prompt that says the publisher is unknown.
4. The Bydesk icon appears in the notification area at the bottom right. Windows 11 hides new icons behind `^` on the
   taskbar, so click `^` if you don't see it.

Installing lets you connect while the PC is locked. If you answer No, the program runs without installing and cannot
reach the lock screen.

## Connect a phone

Click the Bydesk icon to open the number card and enter the 6-digit number (or scan the code) in the app. On an
installed PC, also press Allow (허용) on the PC. Your home network should be set to "Private" in Windows; on a
"Public" network the phone cannot reach an installed program.

To connect away from home, switch on "밖에서도 연결" in the Bydesk icon's menu. The program asks your router to open a
port (UPnP) and also tries the PC's IPv6 address. It does not work behind every router or carrier.

## Update and remove

To update, download the newer zip, unzip it and run `bydesk-host.exe`; it asks whether to replace the installed
version. Paired phones stay paired. To remove it, use Windows Settings → Apps → Installed apps → Bydesk.

## Check the download

Compare the SHA-256 with the one in the release notes. In PowerShell: `Get-FileHash .\Bydesk-PC.zip`

Only the program files are published here, not the source code.

## Privacy and contact

- Privacy policy: https://noveriq.co.kr/bydesk/privacy/
- Contact: [6gsmake@gmail.com](mailto:6gsmake@gmail.com)

## 한국어

바이데스크 폰 앱으로 내 PC를 보고 조작할 때 쓰는 PC 프로그램이에요(윈도우 11, 64비트).
`Bydesk-PC.zip` 압축을 풀고 `bydesk-host.exe` 를 실행하세요. "Windows의 PC 보호"가 뜨면 추가 정보 → 실행.
Bydesk 아이콘을 눌러 나온 번호를 폰에 넣고, 설치한 PC는 [허용]까지 눌러 주세요. 아이콘이 안 보이면 작업 표시줄의
`^` 를 눌러 보세요.

- 설치 안내: https://noveriq.co.kr/bydesk/
- 개인정보처리방침: https://noveriq.co.kr/bydesk/privacy/
- 문의: [6gsmake@gmail.com](mailto:6gsmake@gmail.com)
