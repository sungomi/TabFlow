---
layout: default
title: TabFlow 개인정보처리방침 / Privacy Policy
permalink: /privacy/
---

# TabFlow 개인정보처리방침

[English version below](#tabflow-privacy-policy-english)

최종 수정일: 2026년 12월 5일

이 방침은 TabFlow의 다음 구성 요소에 함께 적용됩니다.

- **TabFlow PC 프로그램** (Windows용 TabFlow.exe, 키 편집기 TabFlowEditor.exe)
- **TabFlow Chrome 확장 프로그램**
- **TabFlow 태블릿 앱** (Android)

TabFlow는 PC 옆에 둔 사용자의 태블릿을 보조 화면 겸 컨트롤 패널로 쓰게 해 줍니다. 모든 정보는 사용자의 PC와, 같은 네트워크에 있는 사용자의 태블릿 사이에서만 오갑니다. 개발자는 어떤 정보도 받지 않으며, TabFlow에는 개발자 서버, 계정, 광고, 분석 도구가 없습니다.

## 1. PC 프로그램이 처리하는 정보

PC 프로그램은 사용자의 태블릿에 보여 주거나 사용자가 고른 기능을 실행하려고, 아래 정보를 PC 안에서 읽습니다.

- **시스템 상태:** CPU · GPU · 메모리 · 디스크 · 네트워크 사용량, 실행 중인 프로세스 목록
- **재생 중인 미디어:** Windows가 알려 주는 곡·영상 제목, 아티스트, 재생 위치
- **AI 작업 기록:** 사용자의 PC에 저장된 Claude Code(`~/.claude`), Codex(`~/.codex`), Antigravity(`~/.gemini/antigravity`) 세션 파일. 세션 제목, 진행 상태, 대화 내용을 읽어 태블릿에 보여 줍니다.
- **다운로드와 알림:** 다운로드 진행 상황과, PC 프로그램으로 보내진 알림
- **설치된 프로그램:** 시작 메뉴의 프로그램 목록과 아이콘, Windows가 기록한 각 프로그램의 최근 실행 시각. 키 편집기에서 바로가기를 만들 때 목록에 보여 주는 데만 씁니다.
- **맨 앞 창 정보:** 마우스를 태블릿으로 넘길 때, 전체 화면 게임 중인지 판단하려고 맨 앞 창의 크기와 프로그램 이름을 그 순간에만 확인합니다.
- **마우스와 키보드:** 마우스 넘기기를 켜면, 커서가 태블릿 쪽에 있는 동안 마우스 움직임과 클릭을 태블릿으로 보냅니다. 태블릿에서 키를 누르면, 사용자가 정해 둔 단축키 입력이나 프로그램 실행을 PC에서 대신 합니다.
- **설정:** 연결 코드(토큰), 포트, 키 배치, 독 순서 같은 설정은 PC의 TabFlow 폴더(`tabflow.json`, `keys.json`)에만 저장됩니다.

## 2. Chrome 확장 프로그램이 처리하는 정보

- YouTube · YouTube Music 탭에서 재생 중인 영상의 ID, 재생 위치, 일시정지 여부, 재생 속도, 재생목록
- 사용자가 직접 입력한 연결 코드와 포트 번호

영상 정보는 같은 PC에서 실행 중인 TabFlow PC 프로그램(주소 127.0.0.1)으로만 보냅니다. 연결 코드와 포트 번호는 브라우저의 확장 프로그램 저장소(chrome.storage.local)에만 보관됩니다. 확장 프로그램은 다른 웹사이트의 내용, 검색 기록, 로그인 정보, 쿠키를 읽지 않습니다.

## 3. 태블릿 앱이 처리하는 정보

- PC 주소, 포트, 연결 코드: 태블릿 앱 안에만 저장됩니다.
- 기기 이름(예: "ASUS ME173X"): PC 편집기에 연결된 기기를 표시하려고 PC 프로그램으로만 보냅니다.

## 4. 정보가 오가는 곳

- PC 프로그램과 태블릿 앱은 같은 네트워크 안에서만 직접 통신하며, 연결 코드가 맞는 요청에만 응답합니다.
- **외부로 나가는 요청은 다음 두 가지뿐입니다.**
  - 재생 중인 곡의 앨범 아트를 찾으려고, PC 프로그램이 곡 제목과 아티스트 이름으로 Apple iTunes 검색 API(itunes.apple.com)를 조회할 수 있습니다.
  - YouTube 영상을 태블릿에서 이어 볼 때, 태블릿 앱이 YouTube(youtube.com, i.ytimg.com)에서 영상과 썸네일을 직접 불러옵니다.

  이 요청에는 Apple과 Google의 개인정보처리방침이 적용됩니다.
- TabFlow는 위 정보를 개발자나 그 밖의 제3자 서버로 보내지 않습니다. 정보를 판매하지 않고, 광고, 분석, 신용 평가 목적으로 쓰지 않습니다.

## 5. 보관과 삭제

- 시스템 상태, 재생 정보, AI 작업 요약은 화면에 보여 주는 동안 메모리에만 잠깐 있고, 따로 저장하지 않습니다.
- 설정 파일은 PC의 `%LOCALAPPDATA%\TabFlow` 폴더에 있으며, 이 폴더를 지우면 모두 삭제됩니다.
- Chrome 확장 프로그램을 삭제하면 저장된 연결 코드와 포트 번호도 함께 삭제됩니다.
- 태블릿 앱을 삭제하면 앱에 저장된 연결 정보도 함께 삭제됩니다.

## 6. 문의

이 방침에 대한 문의는 GitHub 저장소 [sungomi/TabFlow](https://github.com/sungomi/TabFlow)의 Issues나, Chrome 웹 스토어의 TabFlow 페이지에 적힌 개발자 연락처로 보내 주세요.

---

# TabFlow Privacy Policy (English)

Last updated: December 5, 2026

This policy covers all parts of TabFlow:

- **TabFlow PC program** (TabFlow.exe for Windows and the key editor TabFlowEditor.exe)
- **TabFlow Chrome extension**
- **TabFlow tablet app** (Android)

TabFlow turns your own tablet next to your PC into a second screen and control panel. All information moves only between your PC and your tablet on the same network. The developer receives no information. TabFlow has no developer servers, accounts, ads, or analytics.

## 1. Information the PC program handles

To show things on your tablet or run the actions you set up, the PC program reads the following on your PC:

- **System status:** CPU, GPU, memory, disk, and network usage, and the list of running processes
- **Media playing:** the title, artist, and position of the song or video Windows reports as playing
- **AI work history:** Claude Code (`~/.claude`), Codex (`~/.codex`), and Antigravity (`~/.gemini/antigravity`) session files stored on your PC. Session titles, progress, and conversation text are read to show them on your tablet.
- **Downloads and notifications:** download progress and notifications sent to the PC program
- **Installed programs:** the Start menu program list and icons, and the last-run times Windows records for them. Used only to list programs when you make a shortcut in the key editor.
- **Foreground window:** when the mouse moves toward the tablet, the size and program name of the front window are checked at that moment only, to tell whether a full-screen game is running.
- **Mouse and keyboard:** when mouse crossing is on, mouse movement and clicks are sent to the tablet while the cursor is on the tablet side. When you press a key on the tablet, the PC performs the shortcut or launches the program you assigned to it.
- **Settings:** the connection code (token), port, key layout, and dock order are stored only in the TabFlow folder on your PC (`tabflow.json`, `keys.json`).

## 2. Information the Chrome extension handles

- The video ID, playback position, paused state, playback speed, and playlist of the YouTube or YouTube Music tab that is playing
- The connection code and port number you enter yourself

Video information is sent only to the TabFlow PC program running on the same PC (address 127.0.0.1). The connection code and port number are stored only in the browser's extension storage (chrome.storage.local). The extension does not read the content of other websites, your search history, sign-in details, or cookies.

## 3. Information the tablet app handles

- PC address, port, and connection code: stored only inside the tablet app.
- Device name (for example "ASUS ME173X"): sent only to the PC program, to show which device is connected in the PC editor.

## 4. Where information goes

- The PC program and the tablet app talk to each other directly on the same network, and respond only to requests with the matching connection code.
- **The only requests that leave your network are these two.**
  - To find album art for the song playing, the PC program may query the Apple iTunes Search API (itunes.apple.com) with the song title and artist name.
  - When a YouTube video continues on the tablet, the tablet app loads the video and thumbnail directly from YouTube (youtube.com, i.ytimg.com).

  Apple's and Google's privacy policies apply to these requests.
- TabFlow does not send any of this information to the developer's or any other third party's servers. It is never sold and never used for advertising, analytics, or credit decisions.

## 5. Retention and deletion

- System status, playback information, and AI work summaries stay in memory only while shown, and are not saved.
- Settings files are in `%LOCALAPPDATA%\TabFlow` on your PC. Deleting that folder removes them all.
- Removing the Chrome extension also deletes the stored connection code and port number.
- Removing the tablet app also deletes the connection details stored in it.

## 6. Contact

For questions about this policy, open an issue on the GitHub repository [sungomi/TabFlow](https://github.com/sungomi/TabFlow), or use the developer contact listed on TabFlow's Chrome Web Store page.
