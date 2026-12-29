# MyAwake — keep your Mac awake

**Your Mac stays awake and keeps working. A MacBook, even with the lid closed. Free beta for Apple silicon Macs (M1 and later).**

[한국어 설명은 아래에 있습니다 ↓](#한국어)

[![The MyAwake eye is open in the menu bar. Below it, the menu shows a large switch, buttons for 1 to 8 hours, an app and schedules, what the screen does, when to turn off by itself, and the matching Terminal commands](media/myawake-en.png)](https://myawake.pages.dev/github)

[Try the menu on the website](https://myawake.pages.dev/github). It does nothing to your Mac there.

**[⬇ Download for Mac](https://github.com/s5jjmn28sj-cyber/MyAwake/releases/latest/download/MyAwake.dmg)** · [Website](https://myawake.pages.dev/github) · [Release notes](https://github.com/s5jjmn28sj-cyber/MyAwake/releases)

macOS 26 or later · Apple silicon Macs only · Notarized by Apple

## What it does

Downloads, exports, backups, remote sessions and long AI jobs stop when your Mac falls asleep. Click the eye in the menu bar, and it stays awake until you say otherwise.

- **For as long as you like**: no limit, 1 to 8 hours, until a time you pick, or until an app you choose quits.
- **At a time you set**: on macOS 27, it can turn on by itself, once or every week. If your Mac is asleep, it wakes up first.
- **The screen is up to you**: let it turn off while your Mac works, or keep it on. When you close the lid, it locks, unless you choose No Lock.
- **It turns itself off if you forget**: at the time you set, when the battery falls to 15% (pick from 5 to 50%), when Low Power Mode comes on, or when the battery reaches 45°C.

**Don’t put your Mac in a bag while MyAwake is on.** It keeps running and gets hot, even with the screen off.

Every feature is free, and there’s nothing to buy in the app.

## Schedule

![The Schedule window with three schedules: 07:00 on weekdays for 2 hours, 13:00 on Monday, Wednesday and Friday until 18:00, and 22:00 on weekends, which is switched off](media/schedule-en.png)

Click **Schedule** in the menu, then pick a time, a date or days of the week, and when it turns off. If your Mac is asleep at that time, it wakes up first. MyAwake turns off when you said, and with the lid closed your Mac goes back to sleep. You can set up to 7.

- **Needs macOS 27**: tested on one Mac so far, a 14-inch MacBook Pro (M5, Mac17,2), macOS 27.3.1. We don’t know yet whether other Macs wake up. On macOS 26, everything else works.
- **Only while MyAwake is open**: it can’t start a Mac that’s shut down. After a restart, open MyAwake again, or keep Open at login on.
- **Don’t leave it in a bag at that time**: it turns on even with the lid closed and no charger, and gets hot.

You can set one from Terminal too, while MyAwake is open:

```sh
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule 07:00
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule 07:00 weekdays 4h
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule off 1
```

In order: once, the next time it’s 07:00, for 2 hours · every weekday, for 4 hours · show the schedules · turn the first one off. If it can’t read what you typed, it shows everything you can write.

## One button, one command

These Terminal commands do the same as each button. All of them come with macOS, so you can check for yourself.

| In MyAwake | In Terminal |
|---|---|
| Turn on | `sudo pmset -a disablesleep 1` |
| Turn off · Quit | `sudo pmset -a disablesleep 0` |
| When idle · Screen On | `caffeinate -d` |
| Lid closed · Lock Screen | `pmset displaysleepnow` |
| Lid closed · No Lock | `caffeinate -d` |
| The eye: see if it’s on | `pmset -g \| grep SleepDisabled` |

The command stays on until someone turns it off. Keeping watch and turning it off for you is the part MyAwake adds.

## Your password, once

Only an administrator can stop a Mac from sleeping, so macOS asks for your password the first time. You type it into macOS’s own window; MyAwake never sees it. Then this one line is saved on your Mac, in `/etc/sudoers.d/myawake-disablesleep`. The file belongs to root and is read-only.

```
#501 ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1
```

501 is your account’s number, so yours may differ. This is everything that runs as administrator to save it:

```sh
t=$(/usr/bin/mktemp '/etc/sudoers.d/myawake-disablesleep.XXXXXX') || exit 1
/bin/echo '#501 ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1' > "$t" &&
/usr/sbin/visudo -cqf "$t" &&
/usr/sbin/chown root:wheel "$t" &&
/bin/chmod 0440 "$t" &&
/bin/mv -f "$t" '/etc/sudoers.d/myawake-disablesleep' && exit 0
/bin/rm -f "$t"
exit 1
```

- **Two commands, nothing else**: every other administrator command still asks for your password.
- **Other programs can use these two**: anything running in your account can turn sleep on and off without a password.
- **Take it back anytime**: see [Remove](#remove).

## Does it work on my Mac?

- **Tested, 14-inch MacBook Pro (M5)**: we’ve used it with the lid closed, and watched it turn itself off.
- **Not tested yet, other MacBooks, Mac mini, iMac, Mac Studio**: the command is the same, so we expect it to work. On Macs without a lid, the lid and battery settings are hidden.

Tell us how it goes on your Mac: in MyAwake, open **About MyAwake → Send Report**. That’s why this is a beta.

## Install

1. Download `MyAwake.dmg` and double-click it.
2. Drag MyAwake into your **Applications** folder.
3. Open it from Applications. If your Mac asks the first time, click **Open**.
4. Click **Allow** in the welcome window and enter your Mac password, once.

MyAwake has no Dock icon. Look for the eye in the menu bar. If you can’t see it, the menu bar is full: open MyAwake again and its menu comes up.

Once allowed, MyAwake runs for a moment each time you log in. If your Mac lost power while it was on, that’s when it’s turned off.

## Remove

In the menu, open **About MyAwake**, click **Remove Permission & Quit**, then move the app to the Trash. The password-free permission goes too.

If the app is already gone, run these two lines in Terminal, in order:

```sh
sudo pmset -a disablesleep 0
sudo rm /etc/sudoers.d/myawake-disablesleep
```

## Privacy

No account, no ads, and the app doesn’t track how you use it. It goes online for only two things:

- checking for a new version once a day (GitHub). It sends nothing about you, and installs only when you click.
- sending a report, when you press Send (Google Form). Your message goes with the app and macOS versions, your Mac’s model, its state and settings, and short history such as why it last turned off. You can read every word before sending.

## Feedback

- **The app doesn’t open**: [send a report on the web](https://myawake.pages.dev/report). No sign-up.
- **Your Mac fell asleep while it was on**: use Send Report in the app. It includes the state and settings we need to find out why.
- **You’d like a reply**: [open an issue](https://github.com/s5jjmn28sj-cyber/MyAwake/issues). We don’t ask for your name or email in reports, so we can’t answer those.

## Open-source notices

MyAwake is based on [Sleepless](https://github.com/Aboudjem/Sleepless) by Adam Boudjemaa, and uses [Sparkle](https://github.com/sparkle-project/Sparkle) for updates inside the app, both under the MIT License. The full notices are in the app, in **About MyAwake**.

This repository is for downloads. It doesn’t contain the source code.

MyAwake is free and comes without warranty.

Apple, Mac, MacBook Pro, Mac mini, Mac Studio, iMac and macOS are trademarks of Apple Inc., registered in the U.S. and other countries and regions.

---

## 한국어

**맥이 잠들지 않고 계속 일하게. 맥북은 덮개를 닫아도. 애플 실리콘 맥(M1 이후)용 무료 베타입니다.**

[![메뉴바에 MyAwake의 눈이 떠 있고, 그 아래 메뉴 창에 큰 스위치 · 1시간부터 8시간까지의 단추 · 앱을 고르는 단추 · 예약 단추 · 화면 설정 · 스스로 끄는 조건 · 같은 일을 하는 터미널 명령이 보이는 모습](media/myawake-ko.png)](https://myawake.pages.dev/github)

[홈페이지에서 메뉴 눌러 보기](https://myawake.pages.dev/github). 거기서는 맥에 아무 일도 하지 않습니다.

**[⬇ 무료로 내려받기](https://github.com/s5jjmn28sj-cyber/MyAwake/releases/latest/download/MyAwake.dmg)** · [홈페이지](https://myawake.pages.dev/github) · [업데이트 내역](https://github.com/s5jjmn28sj-cyber/MyAwake/releases)

macOS 26 이상 · 애플 실리콘 맥 전용 · 애플 공증 완료

### 이런 앱입니다

내려받기 · 영상 내보내기 · 백업 · 원격 접속 · AI에게 맡긴 긴 작업은 맥이 잠들면 멈춥니다. 메뉴바의 눈을 눌러 켜 두면 끌 때까지 맥이 깨어 있습니다.

- **켤 시간은 마음대로**: 계속, 1시간부터 8시간까지, 정한 시각까지, 또는 고른 앱이 종료될 때까지.
- **정한 시각에 저절로**: macOS 27에서는 한 번만, 또는 요일마다 저절로 켜지게 할 수 있습니다. 맥이 잠들어 있으면 깨워서 켭니다.
- **화면은 따로 고릅니다**: 맥은 일하고 화면만 꺼지게 하거나, 화면도 켜 둘 수 있습니다. 덮개를 닫으면 화면이 잠기고, 「잠금 없음」을 고르면 잠기지 않습니다.
- **깜빡해도 스스로 꺼집니다**: 정한 시각이 되거나, 배터리가 15%까지 줄거나(5에서 50% 사이로 고릅니다), 저전력 모드로 바뀌거나, 배터리가 45°C가 되면 꺼집니다.

**켠 채 가방에 넣지 마세요.** 화면이 꺼져 있어도 맥은 계속 일하며 뜨거워집니다.

모든 기능이 무료이고, 앱 안에 살 것도 없습니다.

### 예약 켜기

![예약 창에 예약 셋이 걸린 모습: 평일 07:00에 2시간, 월 · 수 · 금 13:00에 18:00까지, 그리고 꺼 둔 주말 22:00](media/schedule-ko.png)

메뉴 창의 **예약**을 누르고 켤 시각, 날짜나 요일, 끄는 때를 고르세요. 그 시각에 맥이 잠들어 있으면 깨워서 켭니다. 정한 때가 되면 꺼지고, 덮개가 닫혀 있으면 맥도 다시 잠듭니다. 7개까지 걸 수 있습니다.

- **macOS 27이 필요합니다**: 지금까지 확인한 맥은 MacBook Pro 14형 (M5, Mac17,2) · macOS 27.3.1 한 대입니다. 다른 맥도 깨어나는지는 아직 모릅니다. macOS 26에서는 예약만 빼고 모두 됩니다.
- **MyAwake가 실행 중일 때만**: 전원이 꺼진 맥은 켜지 못합니다. 맥을 다시 시동한 뒤에는 MyAwake를 열어 두거나 「로그인하면 자동 실행」을 켜 두세요.
- **예약 시각에 가방에 넣어 두지 마세요**: 덮개가 닫혀 있어도, 충전기가 없어도 켜지고, 가방 속에서는 뜨거워집니다.

MyAwake가 실행 중이면 터미널에서도 걸 수 있습니다.

```sh
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule 07:00
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule 07:00 weekdays 4h
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule
/Applications/MyAwake.app/Contents/MacOS/MyAwake schedule off 1
```

차례대로: 다음 07:00에 한 번 2시간 · 평일마다 4시간 · 걸어 둔 예약 보기 · 첫째 예약 끄기입니다. 잘못 쓰면 쓸 수 있는 말을 모두 보여 줍니다.

### 단추 하나가 명령 한 줄

각 단추와 같은 일을 하는 터미널 명령입니다. 모두 macOS에 원래 들어 있어 직접 확인할 수 있습니다.

| MyAwake | 터미널 |
|---|---|
| 켜기 | `sudo pmset -a disablesleep 1` |
| 끄기 · 종료 | `sudo pmset -a disablesleep 0` |
| 한동안 안 쓰면 · 화면 켜 둠 | `caffeinate -d` |
| 덮개를 닫으면 · 화면 잠금 | `pmset displaysleepnow` |
| 덮개를 닫으면 · 잠금 없음 | `caffeinate -d` |
| 메뉴바의 눈: 지금 켜졌는지 보기 | `pmset -g \| grep SleepDisabled` |

명령은 누가 끌 때까지 켜진 채로 남습니다. 지켜보다가 끄는 일은 명령에 없어 MyAwake가 합니다.

### 맥 암호는 한 번

잠자기를 막는 명령은 관리자만 쓸 수 있어 처음 한 번 맥 암호를 묻습니다. 암호는 macOS의 창에 넣고, MyAwake는 보지 못합니다. 그때 아래 한 줄을 맥의 `/etc/sudoers.d/myawake-disablesleep`에 적어 둡니다. 이 파일은 관리자(root)의 것이고 읽기 전용입니다.

```
#501 ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1
```

501은 쓰는 계정의 번호라 맥마다 다를 수 있습니다. 이 줄을 적을 때 관리자 권한으로 도는 글은 이것이 전부입니다.

```sh
t=$(/usr/bin/mktemp '/etc/sudoers.d/myawake-disablesleep.XXXXXX') || exit 1
/bin/echo '#501 ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1' > "$t" &&
/usr/sbin/visudo -cqf "$t" &&
/usr/sbin/chown root:wheel "$t" &&
/bin/chmod 0440 "$t" &&
/bin/mv -f "$t" '/etc/sudoers.d/myawake-disablesleep' && exit 0
/bin/rm -f "$t"
exit 1
```

- **허락하는 것은 이 두 명령뿐**: 다른 관리자 명령은 전과 같이 암호를 묻습니다.
- **다른 프로그램도 이 둘은 쓸 수 있습니다**: 같은 계정에서 도는 프로그램이면 암호 없이 잠자기를 켜고 끌 수 있습니다.
- **언제든 지울 수 있습니다**: [지우기](#지우기)를 봐 주세요.

### 제 맥에서도 되나요

- **확인함, MacBook Pro 14형 (M5)**: 덮개를 닫고도 깨어 있는 것, 스스로 꺼지는 것까지 직접 써 봤습니다.
- **아직 확인 못 함, 그 밖의 맥북 · 맥 미니 · 아이맥 · 맥 스튜디오**: 같은 명령이라 될 것으로 보지만 써 보지는 못했습니다. 덮개가 없는 맥에서는 덮개와 배터리 설정이 보이지 않습니다.

쓰시는 맥에서 잘 되는지 MyAwake의 **MyAwake 정보 → 제보하기**로 알려 주세요. 그래서 지금은 베타입니다.

### 설치

1. `MyAwake.dmg`를 받아 더블클릭합니다.
2. MyAwake를 **응용 프로그램** 폴더로 끌어다 놓습니다.
3. 응용 프로그램 폴더에서 엽니다. 처음 한 번 맥이 물으면 **열기**를 누르세요.
4. 환영 창에서 **허용하기**를 누르고 맥 암호를 한 번 넣습니다.

MyAwake는 Dock에 아이콘이 없습니다. 메뉴바에서 눈을 찾아 주세요. 안 보이면 메뉴바가 꽉 찬 것입니다. MyAwake를 한 번 더 열면 메뉴 창이 바로 뜹니다.

허용한 뒤에는 로그인할 때마다 MyAwake가 잠깐 떴다가 사라집니다. 켜 둔 채 전원이 끊겼다면 그때 끕니다.

### 지우기

메뉴 창의 **MyAwake 정보**에서 **권한 지우고 종료**를 누른 뒤 앱을 휴지통으로 옮기세요. 암호 없이 쓰던 권한까지 지워집니다.

앱이 이미 없을 때는 터미널에 이 두 줄을 차례로 넣습니다.

```sh
sudo pmset -a disablesleep 0
sudo rm /etc/sudoers.d/myawake-disablesleep
```

### 개인정보

계정도 광고도 없고, 앱이 사용 기록을 모으지 않습니다. 앱이 인터넷을 쓰는 때는 두 가지뿐입니다.

- 하루 한 번 새 판이 있는지 볼 때 (GitHub). 보내는 정보는 없고, 설치는 직접 눌러야 됩니다.
- 제보를 보낼 때 (구글 설문지). 쓴 글과 앱 · macOS 판, 기종, 지금 상태와 설정, 마지막으로 꺼진 까닭 같은 지난 기록이 갑니다. 보내기 전에 글자 그대로 볼 수 있습니다.

### 제보 · 문의

- **앱이 안 켜질 때**: [웹에서 제보 보내기](https://myawake.pages.dev/report). 가입은 필요 없습니다.
- **켜 두었는데 맥이 잠들었을 때**: 앱 안의 「제보하기」로 보내 주세요. 켜짐 상태와 설정이 같이 와야 까닭을 찾을 수 있습니다.
- **답이 필요할 때**: [GitHub 게시판](https://github.com/s5jjmn28sj-cyber/MyAwake/issues)에 남겨 주세요. 제보는 이름이나 메일 주소를 묻지 않아 답장을 드리지 못합니다.

### 오픈 소스 고지

MyAwake는 Adam Boudjemaa의 [Sleepless](https://github.com/Aboudjem/Sleepless)를 바탕으로 만들었고, 앱 안 업데이트에 [Sparkle](https://github.com/sparkle-project/Sparkle)을 씁니다. 둘 다 MIT License이고, 원문은 앱의 **MyAwake 정보**에 있습니다.

이 저장소는 다운로드용입니다. 소스 코드는 들어 있지 않습니다.

무료로 드리며, 사용으로 생긴 문제는 보증하지 않습니다.

Apple, Mac, MacBook Pro, Mac mini, Mac Studio, iMac, macOS는 미국 및 기타 국가와 지역에서 등록된 Apple Inc.의 상표입니다.
