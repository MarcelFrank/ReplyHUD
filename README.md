# ![ReplyHUD – In-Game Chat Overlay. Read chat. Reply. No Alt-Tab.](docs/Showcase.jpg)

**See your Twitch chat and viewer count while you play.** Press your shortcut to type or dictate a reply. Hit **Enter** and ReplyHUD asks Windows to put you straight back in the game.

[Deutsch](docs/Deutsch.md) · [Interactive tour · EN / DE / ES / FR / IT](https://marcelfrank.de/replyhud/) · [Quick guide](docs/Quickstart.txt) · [What's new](CHANGELOG.md) · [Privacy](SECURITY.md)

## Download

[![Download for Windows](docs/Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/ReplyHUD.exe)

**[ReplyHUD.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/ReplyHUD.exe) · v0.4.1 · Windows x64 · Freeware**

[SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/SHA256SUMS.txt) · [All releases](https://github.com/MarcelFrank/ReplyHUD/releases)

Download the EXE. If it opens, you're ready. If Windows asks for .NET, install **[.NET Desktop Runtime 10.0.x for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** from Microsoft, then open ReplyHUD again. No SDK or installer for ReplyHUD is needed.

This build is **unsigned**. SmartScreen may warn you. Check the source and [verify the file](#check-the-download) before running it. Leave Windows protection enabled. If in doubt, keep the file closed.

## Play your first round

1. **Try the demo.** Choose **Show overlay**, then **Position**. Drag or resize the chat and click **Done** to let clicks pass through. The demo works offline.
2. **Link your own channel off stream.** Open [Link account](docs/Setup.png). Choose **Read only** for chat and viewer count, or **Read and write** for replies. Select **Connect to Twitch** and enter your own code at [twitch.tv/activate](https://www.twitch.tv/activate). Check the account, app name and permissions. You don't need a developer account.
3. **Choose a reply key.** In [Controls → Quick reply](docs/QuickReply.png), set any available shortcut. **Ctrl + F6** is a suggestion. All shortcuts start unassigned. Try them in the game before you go live.

> **Use borderless fullscreen or windowed mode in your game.** Exclusive fullscreen does not support the visual overlay. Pings and read-aloud still work when enabled.

![A quick reply in the local demo](docs/Reply.png)

**Reply without reaching for the mouse.** Press your shortcut. Type, or press **R** three times in the empty box to [dictate](docs/Dictation.png). Choose a microphone and a local Windows speech recognizer first. **Tab** cycles through recent reply targets and a new message. Review the draft, then press **Enter** to post or **Esc** to discard. The box briefly takes focus. Windows or a game can block the return. Live messages are public, including across participating Shared Chat channels.

## Make it yours

| What you want | Where to find it |
| --- | --- |
| Keep chat clear of the minimap | [Move and resize](docs/Overlay.png), adjust chat and background opacity separately and pick [Classic, Messenger or Console](docs/Styles.png) in dark or [light mode](docs/Light.png). |
| Hear just the important messages | [Audio → Chat](docs/Audio.png) has separate filters and volume for pings and local Windows voices. Mentions include replies to you. You can [toggle reading with a shortcut](docs/Shortcuts.png). |
| Notice a change in audience | [Audio → Viewers](docs/Viewers.png) shows a brief + or − and offers separate rising and falling tones. Twitch supplies a total roughly every 30 seconds. Set ±5 to hear a change from 13 to 18, even across several checks. |
| Switch games | Settings save automatically. [Profiles](docs/Profiles.png) let you export and review INI files. To recover a hidden overlay or quit, right-click the tray icon. |

## Before you stream

[Capture protection](docs/Controls.png) starts on. OBS Game Capture or a window source usually shows just the game. Display Capture can include the whole desktop. **Test a local recording** with your scene, draft and audio. Other capture methods, your browser, microphone and desktop sound may still be visible or audible. Use Windows 11 or a compatible Windows 10 system with [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) (version 2004 or later).

Sign-in happens on Twitch. The app encrypts saved tokens for your Windows user and keeps no chat log. [How access works and how to revoke it](SECURITY.md#what-you-authorize). Twitch registration does not certify the EXE.

## Check the download

Run `Get-FileHash .\ReplyHUD.exe -Algorithm SHA256` in PowerShell in your download folder. Compare the full result with the checksum above. A match checks the bytes, not the publisher's identity. To check for .NET, run `dotnet --list-runtimes` and look for `Microsoft.WindowsDesktop.App 10.0.` plus the patch number in the x64 installation.

[About → Check for updates](docs/About.png) checks GitHub when you ask. To update, quit via the tray and replace the EXE. GitHub's automatic source archives contain the public guides and artwork.

**[Freeware license](LICENSE)** · Free for personal and monetized streams. Share the official link. The application source stays private. No resale, redistribution or re-upload. Use at your own risk. Independent project, unaffiliated with Twitch.
