# ![In-Game Chat Overlay for Windows with sample Twitch messages and 128 simulated viewers](docs/Showcase.jpg)

Read your Twitch chat and see how many people are watching on the same screen you play on. Press your shortcut to reply. As soon as you hit **Enter**, the app asks Windows to return focus to your game, even while Twitch is still processing the message.

[![Download for Windows](docs/Download.svg)](https://github.com/MarcelFrank/InGameChatOverlay/releases/download/v0.2.1/InGameChatOverlay.exe)

**Windows x64** · **v0.2.1 preview** · **Free for monetized streams** · **No installer**

[How to use](#how-to-use) · [Link Twitch](#link-your-channel) · [Quick replies](#reply-from-a-game) · [Private display](#streaming-and-privacy) · [Deutsch](docs/Deutsch.md) · [Changelog](CHANGELOG.md)

## Download

The main download includes .NET. Save **InGameChatOverlay.exe** in a folder you want to keep. You only need one executable. Try the demo before linking an account.

> [!IMPORTANT]
> Both downloads are **unsigned**. Windows may show **Unknown publisher** or a [SmartScreen warning](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation). Check the origin and version. Keep security protections enabled and leave the file closed if you are unsure. The app needs no administrator privileges, drivers or antivirus exceptions.

<details>
<summary>Other downloads and SHA-256 verification</summary>

Already have the [x64 .NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)? [Download InGameChatOverlay-Slim.exe](https://github.com/MarcelFrank/InGameChatOverlay/releases/download/v0.2.1/InGameChatOverlay-Slim.exe) for the same features in a smaller file. Both versions use the same local settings. Quit any running copy before switching.

Check the full SHA-256 value for your exact filename against [SHA256SUMS.txt](https://github.com/MarcelFrank/InGameChatOverlay/releases/download/v0.2.1/SHA256SUMS.txt). Run the matching line in PowerShell in your download folder.

```powershell
Get-FileHash -Algorithm SHA256 .\InGameChatOverlay.exe
Get-FileHash -Algorithm SHA256 .\InGameChatOverlay-Slim.exe
```

A matching hash confirms that the bytes match the reference. It cannot verify the publisher. Someone who can replace both downloads and hashes could make them agree.

[All releases](https://github.com/MarcelFrank/InGameChatOverlay/releases) · [Plain-text quick start](docs/Quickstart.txt) · [Security and privacy](SECURITY.md)

</details>

## How to use

1. Open your downloaded EXE. The app starts in English. Choose Deutsch, Español, Français or Italiano at the bottom left.
2. Select **Show overlay**. The first run uses sample messages and 128 simulated viewers. Use **Test message** to try alerts.
3. Choose **Window** or **Borderless fullscreen** to match your game. Select **Position**, drag the frame from the top right and resize it from either bottom corner. Click **Done** to let clicks pass through to your game. Each mode remembers its display, position and size.
4. Open **Controls → Chat reply shortcut**. Click **Not set · Assign** and press your preferred keys, or click **Use Ctrl + F6**. Try a reply in the demo. It stays on this PC.

Use Windows 11 or a compatible Windows 10 desktop. Private display, account linking and the reply box require Windows 10 version 2004 or later and working [Windows capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). Exclusive fullscreen can hide the overlay.

<details>
<summary>See the overlay settings and shortcut controls</summary>

![Settings window with the display selector, preview and adjustable appearance](docs/Overlay.png)

![Controls with private display on and the reply key unassigned](docs/Controls.png)

</details>

## Link your channel

1. Stop broadcasting and pause recording before setup. Select **Link account**.
2. If the build has no public client ID, register an application once in the [Twitch developer console](https://dev.twitch.tv/console/apps). Twitch [requires a verified email and two-factor authentication](https://dev.twitch.tv/docs/authentication/register-app/). Pick a unique name such as `InGameChatOverlay` followed by your channel name. Add `http://localhost:3000` as a redirect URL, select a category and choose **Public** as the client type. Open **Manage** and paste only the **client ID** into the app.
3. Choose your permissions, then **Connect to Twitch**. Open [twitch.tv/activate](https://www.twitch.tv/activate) on your phone, click **Show for 15 s** in the app and enter the code on Twitch. Check the account, application name and permissions before approving.

<details>
<summary>See the first-run guide with chat writing switched off</summary>

![Connection setup with registration instructions, a blank public client ID and read-only access](docs/Setup.png)

</details>

Twitch’s [device code flow](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/#device-code-grant-flow) requires no local web server. You enter the localhost URL only during registration. The app never asks for a password, token or client secret.

| Feature | Access and behavior |
| --- | --- |
| Read your chat | Default. [EventSub](https://dev.twitch.tv/docs/eventsub/reference/chat/) uses `user:read:chat` for messages, deletions and clears. |
| See your audience | [Get Streams](https://dev.twitch.tv/docs/api/reference/streams#get-streams) checks viewer count for the signed-in broadcaster roughly every 30 seconds. No extra scope. |
| Reply or post | Optional. Enable **Allow chat replies with a hotkey** before sign-in and approve `user:write:chat`. Already linked? Disconnect and link again to change the requested permissions. |

A client ID identifies a registered application. Only the account holder can authorize access. Builds with a public client ID go straight to consent. In a compact window, choose **One-time setup** for the guide, then **Link your account** to enter the ID and choose permissions.

To remove access, select **Connection → Disconnect Twitch** and check your [Twitch connections](https://www.twitch.tv/settings/connections). See [removing access](SECURITY.md#removing-access) if you disconnected while offline.

## Reply from a game

![The quick reply window with a selected sample parent message](docs/Reply.png)

The reply key starts **unassigned**. With the overlay visible, press the key you chose in **Controls**. You can also click **Write** in **Connection** after authorizing chat writing.

| Key | Action |
| --- | --- |
| Your shortcut | Open a small, focused field for a new message. |
| **Tab** | Cycle through recent incoming messages and back to a new post. A selected message becomes the parent of a threaded Twitch reply. |
| **Enter** | Send once and return to the previous window. Releasing the opening shortcut never sends a message. |
| **Esc** | Discard the draft and go back. Switching away also cancels the draft and respects the new focus. |

If a selected message is removed, explicitly pick a different target or switch back to a new message. The input temporarily takes keyboard focus. It requests focus for the original game window before contacting Twitch. [Windows](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setforegroundwindow) can deny the change and a game may pause. If delivery is uncertain, check chat before sending again.

> [!WARNING]
> Posts and threaded replies are public. In [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message), messages sent with a user token reach every participating channel. Private display affects recording only.

## Shortcuts

| Ctrl + Shift | Action |
| --- | --- |
| **F7** | Open settings |
| **F8** | Show or hide the overlay |
| **F9** | Move and resize, or lock the overlay |
| **F10** | Center and lock the overlay on your primary display |
| **F11** | Mute or unmute notification sounds and speech |

In **Controls → Other shortcuts**, switch the five shortcuts above to Ctrl + Alt or use the **Global shortcuts** switch to turn all shortcuts off. You choose the reply key separately. By default, hiding the overlay frees that key for other apps. It also stays free while you type a reply and during a read-only session.

**Ctrl + F6** is a suggestion. The app detects conflicts with other registered Windows hotkeys. In-game bindings and app-specific commands can still overlap. [Excel](https://support.microsoft.com/en-us/accessibility/excel/keyboard-shortcuts-in-excel) uses Ctrl + F6 to switch between windows. [Path of Exile 2](https://www.poe2wiki.net/wiki/Chat_command) uses **Ctrl + Enter** and **Ctrl + Shift + Enter** for different chats. Test your key in the demo before you go live.

The × button hides settings in the system tray. Open the tray icon or launch the EXE again to return. Use **Quit** in the tray menu to exit. If you have an earlier version running, quit it before starting a new build.

## Quiet channels and raids

The default overlay shows up to six messages. Each fades after 45 seconds. Set **Fade after** to **Never** to keep an occasional message in sight. For a busy chat, increase **Messages** and make the frame taller. Long messages can wrap and leave room for fewer lines.

Twitch pushes chat over a WebSocket. The chat timer stops when the inbox is empty. The app collects new events for about 95 ms and groups sustained traffic into roughly four updates per second. The viewer count stays visible during quiet periods. With the optional sound set to **All messages**, the default five-second gap helps keep a raid from triggering a string of alerts. Sounds and speech start off.

## Streaming and privacy

- **Private display is on by default.** To share the overlay, switch it off under **Controls** and confirm **Allow capture**. Settings and the draft window request separate protection even when the overlay is public.
- Check the OBS preview **and a short recording** with the exact scene you will use. Windows capture exclusion is best effort. Browsers, tray menus, unsupported capture tools, cameras, capture cards and audio can still reveal information.
- **Audio** can play a tone or use a Windows voice for mentions, replies or all incoming messages. Both start off. Hiding the overlay keeps alerts active. Mute stops them.
- Settings and the public client ID live under `%LOCALAPPDATA%\InGameChatOverlay`. Windows DPAPI protects the session for your Windows user. The app keeps no chat history on disk and sends no analytics. See [data flows and account removal](SECURITY.md).

## If the chat disappears

| Symptom | First check |
| --- | --- |
| Visible on the desktop only | Switch the game itself to windowed or borderless mode. Exclusive fullscreen can cover desktop windows. |
| Missing after a monitor change | Press **Ctrl + Shift + F10**. Check **Controls** for a shortcut conflict or a private display warning. |
| No new messages | Check the last signal in **Connection**. Try **Test message** to distinguish display problems from connection problems. Reconnect if needed. |
| No viewer count | Enable **Viewer count**. A dash means unavailable. **Offline** means the stream is offline. Zero is a live count. |

The app draws a separate Windows window. It does not inject code into a game or read game memory. Game, HDR, capture and anti-cheat compatibility vary. Please check the rules for the games you play.

## About

This repository provides [Windows releases](https://github.com/MarcelFrank/InGameChatOverlay/releases), user guides and issue tracking. The application source is private. GitHub’s automatic **Source code** archives contain the documentation repository only.

Built in C# with .NET 10 and WPF. [Twitch EventSub](https://dev.twitch.tv/docs/chat/) delivers chat messages. The Helix API supplies the viewer count and accepts optional replies. A single Windows overlay draws chat and viewers without an embedded browser or separate widget URL.

**About** shows the installed version, runtime and architecture. **Changelog** and **License** work offline. Select **Check for updates** to contact GitHub for the latest stable version. Nothing is downloaded or installed automatically. If a release is found, the **Open releases** button opens the project’s fixed [GitHub address](https://github.com/MarcelFrank/InGameChatOverlay/releases). Quit the running copy before opening another version.

<details>
<summary>See About and the update controls</summary>

![About with the installed version, manual update button, privacy summary and license tab](docs/About.png)

</details>

## Free to use

[The license](LICENSE) allows free use, including on monetized streams and in recorded videos. Share the official release link. Resale, bundling and re-uploading the software are not permitted. Use at your own risk. Please test the exact capture setup before going live. Open **About → License → Save .NET notices…** to export the license notices embedded in your EXE.

This independent project is unaffiliated with Twitch Interactive, Inc. Twitch and other third-party marks belong to their respective owners.
