# ReplyHUD · In-Game Chat Overlay

Read **Twitch chat**, see the **viewer count** and reply while you play on one monitor. Press your shortcut, type and hit **Enter**. ReplyHUD asks Windows to return focus to your game before it sends the message to Twitch.

## Download

[![Download ReplyHUD for Windows x64](docs/Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)

**[Download ReplyHUD-0.5.3.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)** · Windows x64 · 3.55 MB · Portable · Free, including monetized streams

[Deutsch](docs/Deutsch.md) · [SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/SHA256SUMS.txt) · [What’s new](CHANGELOG.md) · [All releases](https://github.com/MarcelFrank/ReplyHUD/releases) · [Privacy](SECURITY.md)

Save the EXE in a writable folder and open it. **No installer.** If Windows asks for .NET, install Microsoft’s **[.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** and reopen the EXE. This build is unsigned. If SmartScreen warns you, [check the download](#check-the-download) and keep Windows protection enabled.

![ReplyHUD showing Twitch chat, emotes and the viewer count over a game scene](docs/Overlay.png)

**New in 0.5.3** · Chat reuses lines already on screen. Viewer checks respect Twitch’s retry times, and unmuting no longer triggers a sound for earlier changes. [See all fixes](CHANGELOG.md#053)

## Your first reply

1. **Try it locally.** In **Quick reply → Practice**, open the practice box. Press **Tab** to pick a sample message, type a reply and press **Enter**. **Esc** cancels. No Twitch account needed.
2. **Choose a shortcut.** All keys start unassigned. In **Quick reply → Shortcuts**, accept **Ctrl + F6** if it’s free or use the pencil to pick another key. End practice before replying to real chat.
3. **Link your own channel before streaming.** Open [Connection](docs/Setup.png), choose **Read and write** for replies or **Read only** for chat and viewer count. Select **Connect to Twitch** and enter your own code at [twitch.tv/activate](https://www.twitch.tv/activate). Check the app, permissions and account. Keep the code off stream.
4. **Show the overlay.** In [Chat overlay → Size and position](docs/Placement.png), select your display and position. Use **Show overlay**, then your shortcut. By default the shortcut works only while the overlay is visible.

> **Check the label before pressing Enter.** “Local test” stays on your PC. “Public chat” posts to your channel **even when you’re not streaming**. Shared Chat can reach other participating channels. Testing an overlay message does not switch your regular reply shortcut into practice mode.

![A public reply addressed to a sample message. Enter posts even when the stream is offline.](docs/Reply.png)

Choose **windowed or borderless fullscreen** in the game. Exclusive fullscreen does not support the visual overlay. Pings and read-aloud still work. The reply box takes keyboard focus. Some games pause until Enter or Esc, and Windows may prevent focus from returning. Try it between rounds.

## A closer look

Screenshots use sample messages. Each view is available in English, German, Spanish, French and Italian.

### Position your reply box

Click one of nine positions in **Quick reply → Reply box**. Adjust width and height independently. If chat would cover the box, the preview shows where the box will move. Use **Try reply box** to check it locally.

![Reply box position grid, chat location, width and height](docs/Input.png)

### Follow changes in your audience

**Audio → Viewers** checks the count every **10 seconds** by default. Choose 15, 30 or 60 seconds for fewer requests. [Twitch can report changes late](https://help.twitch.tv/s/article/understanding-viewer-count-vs-users-in-chat?language=en_US). The number cannot identify individual viewers. A badge, pulse or glow can show each change. Only sounds use the threshold. With ±5, going from 13 to 16 to 18 plays one rising tone if enabled.

![Viewer refresh choices, visual effects and separate sounds for rising and falling counts](docs/Viewers.png)

### Make chat easy to read and hear

Pick one of [five chat styles](docs/Styles.png) in **Chat overlay**. Set text size, opacity, message limit and fade time. New profiles keep lines for 60 seconds. [Audio → Chat](docs/Audio.png) controls pings and Windows speech separately. Choose a speed from 0.50× to 2.00× and [assign a read-aloud toggle](docs/Shortcuts.png).

![Light theme with a Messenger-style chat preview](docs/Light.png)

**[Experimental dictation](docs/Dictation.png)** uses Windows speech recognition. It can miss even short phrases. Typing is more reliable. [Test your mic](https://support.microsoft.com/en-us/windows/hardware/drivers/how-to-set-up-and-test-microphones-in-windows), select the language and try single words. Tap **R** three times in an empty reply box, use the mic icon or assign a shortcut. You can change R. Correct the draft before pressing Enter.

## Save your setup

Click the save status at the top or open [Settings → Profiles](docs/Profiles.png). Choose **Save now** or enable automatic saving. First launch creates no settings file. Saved choices live in `%LOCALAPPDATA%\ReplyHUD\settings.json` on this PC. An optional INI lets you switch between games. Older profiles still work. Export again to include new settings such as the viewer interval.

## Before you stream

- [Capture protection](docs/Controls.png) is on at every launch. **Allow capture** lasts until you quit. OBS Game Capture and Window Capture usually show the selected game or window. Display Capture may include your entire desktop. **Make a short test recording** with a practice reply, desktop audio and mic. A capture card, browser or file picker can still expose information.
- Use Windows 11 x64 or compatible Windows 10 x64 with [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) (2004 or later). You sign in directly on Twitch. ReplyHUD encrypts the session for your Windows user and keeps no chat log. You need no developer account. Twitch registration does not certify the EXE. [Review permissions or revoke access](SECURITY.md#what-you-authorize).

## Updates

**Coming from 0.5.2?** Your INI profiles still work. You can keep your settings and a valid Twitch connection on the same Windows account.

On 0.5.1 or later, open **About → Updates → Check for updates**. A separate click on **Download and start** verifies the file against GitHub’s size and SHA-256, asks Windows to check it and starts the new EXE in the same folder. The previous file stays in place. Update any desktop shortcuts.

![About and Updates with the current version and the manual check button](docs/Updates.png)

**Updating by hand or using 0.4.1?** Right-click ReplyHUD next to the Windows clock and choose **Quit**. The × only hides settings. Start the new EXE, or click **Try again** if it is waiting.

Since 0.5.2, ReplyHUD renames the old `InGameChatOverlay` data folder to `ReplyHUD` if the new folder does not exist. Existing folders are never merged. Versions through 0.5.1 use the old location and may need a fresh sign-in. [Local data and updates](SECURITY.md#local-data)

## Check the download

Run `Get-FileHash .\ReplyHUD-0.5.3.exe -Algorithm SHA256` in PowerShell in your download folder. Compare all 64 characters with [SHA256SUMS.txt](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/SHA256SUMS.txt). A match checks file integrity. It cannot establish the publisher’s identity. If unsure, leave the file closed. To check for .NET, run `dotnet --list-runtimes` and look for `Microsoft.WindowsDesktop.App 10.0.` followed by a patch number in the x64 installation.

**[Download ReplyHUD 0.5.3 for Windows x64](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)** · [Quick guide](docs/Quickstart.txt) · [Freeware license](LICENSE)

Free for personal and monetized streams. Please share the official link. No resale, redistribution or re-upload. Use at your own risk. GitHub’s source archives contain the public guides and artwork. The app source is private.

Independent project. Unaffiliated with Twitch.
