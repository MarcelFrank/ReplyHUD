# ![ReplyHUD – In-Game Chat Overlay. Read chat. Reply. No Alt-Tab.](docs/Showcase.jpg)

**Keep Twitch chat and the viewer count in sight while you play.** Press your shortcut, type a reply and press **Enter**. ReplyHUD immediately asks Windows to return control to the game.

[Deutsch](docs/Deutsch.md) · [Quick guide](docs/Quickstart.txt) · [What’s new](CHANGELOG.md) · [Privacy and security](SECURITY.md)

## Download

[![Download for Windows](docs/Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/ReplyHUD-0.5.1.exe)

**[ReplyHUD-0.5.1.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/ReplyHUD-0.5.1.exe)** · Windows x64 · 3.52 MB · Freeware

[SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/SHA256SUMS.txt) · [All releases](https://github.com/MarcelFrank/ReplyHUD/releases) · [Updating from 0.4.1](#updates)

Save the EXE in a folder you can write to. **The build is unsigned.** Windows SmartScreen may show a warning. [Check the download](#check-the-download) and keep Windows protection enabled. If unsure, leave the file closed.

Open the EXE. If Windows asks for .NET, install Microsoft’s **[.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** and try again. That’s the only runtime you need.

## Your first reply

1. **Practice offline.** Open [Quick reply → Practice](docs/Practice.png) and choose **Open practice box**. Press **Tab** to pick a sample message. Type, then press **Enter** to confirm locally or **Esc** to discard. Select **End practice** before posting live.
2. **Choose your shortcut.** In [Quick reply → Shortcuts](docs/QuickReply.png), use **Ctrl + F6** or click the pencil for your own keys. Every shortcut starts unassigned. In [Reply box](docs/Input.png), click the screen preview to position the box and adjust its width and height. The preview shows where it will open if chat is in the way.
3. **Link your channel off stream.** Stop recording, then [link your account](docs/Setup.png). Choose **Read and write** to reply or keep **Read only** for chat and viewer count. Select **Connect to Twitch**. Enter only your own code at [twitch.tv/activate](https://www.twitch.tv/activate) and check the app, account and permissions.
4. **Show the overlay.** Pick your display under [Overlay → Size and position](docs/Placement.png). Choose one of nine positions or **Move freely**, then **Done**. By default, your reply key works while the overlay is visible. [Save your choices](docs/Profiles.png) under **Settings → Profiles**.

![Example reply addressed to a recent message](docs/Reply.png)

**The reply box needs keyboard focus.** Some games pause until you press Enter or Esc. Windows or the game can block the return. Test between rounds. Live messages are public, including in participating Shared Chat channels.

> Choose **windowed or borderless fullscreen** in your game. Exclusive fullscreen is unsupported for the visual overlay. Pings and read-aloud still work when enabled.

## Make it yours

| Goal | Where to go |
| --- | --- |
| Keep chat clear of the action | [Overlay](docs/Overlay.png) has [five styles](docs/Styles.png), [light and dark themes](docs/Light.png), emote previews and separate text and background controls. The size controls suggest how many messages fit. New profiles keep lines for 60 seconds. |
| Hear chat | [Audio → Chat](docs/Audio.png) has separate filters and volumes for pings and Windows speech. Set a speed from 0.50× to 2.00×. [Controls](docs/Shortcuts.png) lets you pause speech with a shortcut. |
| Notice a change in audience | [Audio → Viewers](docs/Viewers.png) shows a difference, pulse or glow on each change. The sound threshold applies only to optional rising and falling tones. At ±5, going from 13 to 16 to 18 plays one tone. The count updates about every 30 seconds. |
| Try experimental dictation | [Test your mic](https://support.microsoft.com/en-us/windows/hardware/drivers/how-to-set-up-and-test-microphones-in-windows) and [pick the input and language](docs/Dictation.png). Tap **R** three times in an empty box, use the mic icon or assign a shortcut. You can change R. Typing is more reliable. Correct the draft before pressing Enter. |
| Switch games | [Settings → Profiles](docs/Profiles.png) offers **Save now**, optional automatic saving and INI export. First launch creates no settings file. Click the tray icon to reopen settings or right-click it to quit. |

## Before you stream

[Capture protection](docs/Controls.png) turns on at every launch. **Allow capture** lasts until you quit ReplyHUD. OBS Game Capture and Window Capture usually show the selected game or window. Display Capture may include your entire desktop. **Make a short test recording** with a practice reply, desktop audio and mic. A capture card, browser or file picker can still expose information. Use Windows 11 x64 or compatible Windows 10 x64 with [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) (2004 or later).

You sign in on Twitch. ReplyHUD encrypts the session for your Windows user and keeps no chat log. You need no developer account. Twitch registration provides no security certification for this EXE. [Review permissions or revoke access](SECURITY.md#what-you-authorize).

## Updates

**Using 0.4.1?** Quit from the tray, keep your current copy and open 0.5.1 directly. A valid Twitch connection and saved settings carry over under the same Windows account. Link again if access expires, you revoke it or you want different permissions.

From 0.5.1, use [About → Updates](docs/Updates.png) when you want to check. **Download and start** verifies the file against GitHub’s size and SHA-256, asks Windows to check it, then starts the new EXE beside the current one. The old file stays as a fallback. Update any desktop shortcuts. [How updates work](SECURITY.md#manual-updates)

## Check the download

In PowerShell, run `Get-FileHash .\ReplyHUD-0.5.1.exe -Algorithm SHA256` from your download folder. Compare all 64 characters with the SHA-256 above. A match verifies file integrity. It cannot establish the publisher’s identity. To check for .NET, run `dotnet --list-runtimes` and look for `Microsoft.WindowsDesktop.App 10.0.` followed by the patch number in the x64 installation.

**[Freeware license](LICENSE)** · Free for personal and monetized streams. Please share the official download link. No resale, redistribution or re-upload. Use at your own risk. GitHub’s source archives contain the public guides and artwork. The app source is private.

Independent project. Unaffiliated with Twitch.
