# ![ReplyHUD – In-Game Chat Overlay for Windows with sample Twitch messages and 128 simulated viewers](docs/Showcase.jpg)

**ReplyHUD** shows Twitch chat and your viewer count on the screen you play on. Press your shortcut to type or dictate a reply. As soon as you hit **Enter**, the app asks Windows to return focus to your game, even while Twitch is still processing the message.

> **The overlay does not support exclusive fullscreen.** Choose **borderless fullscreen** or **windowed mode** in your game to see chat and the viewer count. **Pings and text-to-speech still work in exclusive fullscreen** when enabled under **Audio**.

[![Download for Windows](docs/Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.0/ReplyHUD.exe)

**Windows x64** · **v0.4.0 preview** · **One EXE, about 3 MB** · **Free for monetized streams**

**Requires [Microsoft .NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).** If ReplyHUD opens, you’re ready. If Windows asks for .NET, choose **.NET Desktop Runtime 10.0.x → Windows → x64** on Microsoft’s page, run the installer and open ReplyHUD again.

[How to use](#how-to-use) · [Link Twitch](#link-your-channel) · [Chat styles](#make-the-chat-yours) · [Quick replies](#reply-from-a-game) · [Dictation](#dictate-a-reply) · [Audio](#sound-and-speech) · [Profiles](#profiles) · [Capture protection](#streaming-and-privacy) · [Account access](SECURITY.md#what-you-authorize) · [Deutsch](docs/Deutsch.md) · [Changelog](CHANGELOG.md)

## Download

Save **ReplyHUD.exe** in a folder you want to keep. Quit any running copy before opening the new one. Your settings stay on this PC. You can try the demo without linking an account.

<details>
<summary>How can I check for .NET before I download?</summary>

In **Windows Settings → Apps → Installed apps**, search for `Windows Desktop Runtime`. Look for **10.0.x (x64)**, for example **10.0.16 (x64)**. On Windows 10, use **Apps & features**. A different major version or the plain .NET Runtime alone won’t run this WPF app.

You can also run [`dotnet --list-runtimes`](https://learn.microsoft.com/en-us/dotnet/core/install/how-to-detect-installed-versions) in a terminal. Look for `Microsoft.WindowsDesktop.App 10.0.` followed by a patch number under `C:\Program Files\dotnet` on x64 Windows. You don’t need an SDK.

</details>

> [!IMPORTANT]
> This preview is **unsigned**. Windows may show **Unknown publisher** or a [SmartScreen warning](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation). Check the origin and version. Keep security protections enabled and leave the file closed if you are unsure. The app needs no administrator privileges, drivers or antivirus exceptions.

<details>
<summary>Verify the download with SHA-256</summary>

Compare the entire SHA-256 value with [SHA256SUMS.txt](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.0/SHA256SUMS.txt). Open PowerShell in your download folder and run the following command.

```powershell
Get-FileHash -Algorithm SHA256 .\ReplyHUD.exe
```

A matching hash confirms that the bytes match the reference. It cannot verify the publisher. Someone who can replace the file and its hash could make them agree.

[All releases](https://github.com/MarcelFrank/ReplyHUD/releases) · [Plain-text quick start](docs/Quickstart.txt) · [Security and privacy](SECURITY.md)

</details>

## How to use

1. Open your downloaded EXE. The app starts in English. Choose Deutsch, Español, Français or Italiano at the bottom left.
2. Select **Show overlay**. The first run uses sample messages and 128 simulated viewers. Switch **Emotes** off to see the text labels instead of the pictures. Use **Test message** to try alerts.
3. Select **Position**, drag the frame and resize it from either bottom corner. Click **Done** to let clicks pass through to your game. Turn off **Allow chat to overlap the taskbar** to keep the overlay clear of the taskbar. ReplyHUD remembers the size and position for each setting. Your game’s display mode stays the same.
4. Open **Controls → Quick reply**. Click **Assign shortcut** and press your preferred keys, or click **Use Ctrl + F6**. Try a reply in the demo. It stays on this PC.

Use Windows 11 or a compatible Windows 10 desktop. Capture protection, account linking and the reply box require Windows 10 version 2004 or later and working [Windows capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). Some games call their display mode “Fullscreen” even when [Windows Fullscreen Optimizations](https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/) run them in a borderless window. This explains why the overlay can appear with that setting.

<details>
<summary>See the overlay settings and shortcut controls</summary>

![Overlay preview with sample emotes, taskbar switch and appearance settings](docs/Overlay.png)

![Capture protection and startup options](docs/Controls.png)

![Quick reply with the shortcut unassigned](docs/QuickReply.png)

![Overlay shortcut groups](docs/Shortcuts.png)

</details>

## Make the chat yours

Use the **sun or moon beside the language menu** to switch between dark and light mode. The settings, reply box and overlay change together. In **Overlay**, choose a **Chat style**. Try **Classic** for a single panel, **Cards** for individual messages, **Accent** for colored bars or **Console** for compact, fixed-width text. Each works in both modes.

- **Background** adjusts the surface behind the messages. At **0%** the text sits directly over the game. For a solid surface, set both sliders to **100%**.
- **Entire chat** fades everything together, including usernames, emotes and the viewer count, from **100% to 5%**. The reply box and positioning controls stay readable.

![Four in-game styles on the same demo scene](docs/Styles.png)

<details>
<summary>See the light interface</summary>

![Light mode with the Cards style and both opacity sliders](docs/Light.png)

</details>

## Link your channel

**Read-only by default.** Your PC connects directly to [Twitch’s official APIs](https://dev.twitch.tv/docs/chat/). You sign in on Twitch. The publisher runs no login server and receives neither your tokens nor a copy of your chat. Twitch registration does not certify the EXE or imply endorsement.

1. Stop streaming and recording. Select **Link account**. ReplyHUD includes a public client ID, so you can skip the developer console.
2. Choose **Read only** for chat and viewer count, or **Read and write** to post as your Twitch account. Select **Connect to Twitch**.
3. Open [twitch.tv/activate](https://www.twitch.tv/activate) on your phone. Click **Show code for 15 s** in the overlay settings. Enter only the code from your own app. Check that Twitch shows **ReplyHUD**, your account and the permissions you chose before approving.

<details>
<summary>Advanced · using your own client ID</summary>

The public client ID identifies a [registered application](https://dev.twitch.tv/docs/authentication/register-app/). Everyone using the same ID still approves access separately. ReplyHUD remembers a custom ID from an earlier version. To switch, disconnect first. Choose **Advanced** to enter a different ID or **Advanced → Back to ReplyHUD** to return to the built-in registration. Link again to save your choice.

1. Open the [Twitch developer console](https://dev.twitch.tv/console/apps) with a verified email and two-factor authentication. Pick a unique name such as `ReplyHUD` followed by your channel name. You will see this name when you authorize access.
2. Under **OAuth Redirect URLs**, enter `http://localhost:3000` and click **Add**. Choose a suitable category, select **Public** and click **Create**.
3. Open **Manage** and copy only the **client ID** into the app. Keep passwords, client secrets and tokens out of the setup form.

Twitch uses [this example URL](https://dev.twitch.tv/docs/api/get-started/) during registration. The [device code flow](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/#device-code-grant-flow) works without a redirect. The overlay never opens port 3000. You can leave your firewall settings alone.

</details>

<details>
<summary>See the two access options before you sign in</summary>

![ReplyHUD account linking with read-only access and the Connect to Twitch button](docs/Setup.png)

</details>

| Feature | Access and behavior |
| --- | --- |
| Read your chat | Default. [EventSub](https://dev.twitch.tv/docs/eventsub/reference/chat/) uses `user:read:chat` for messages, deletions and clears. |
| See your audience | [Get Streams](https://dev.twitch.tv/docs/api/reference/streams#get-streams) checks viewer count for the signed-in broadcaster roughly every 30 seconds. No extra scope. |
| Reply or post | Choose **Read and write** and approve `user:write:chat`. To change access later, disconnect and link again. |

**You can revoke access at any time**, even without the app. Open [Twitch Connections](https://www.twitch.tv/settings/connections) → **Other Connections**, find the name you authorized and select **Disconnect**. To clear the saved sign-in on your PC, use **Connection → Disconnect Twitch**. See [what happens offline](SECURITY.md#removing-access).

## Reply from a game

![Quick reply with a sample message selected and the microphone shortcut enabled](docs/Reply.png)

The reply key starts **unassigned**. With the overlay visible, press the key you chose in **Controls**. You can also click **Write** in **Connection** after authorizing chat writing.

| Key | Action |
| --- | --- |
| Your shortcut | Open a small, focused field for a new message. |
| **Tab** | Cycle through recent incoming messages and back to a new post. A selected message becomes the parent of a threaded Twitch reply. |
| **Enter** | Send once and return to the previous window. Releasing the opening shortcut never sends a message. |
| **Esc** | Discard the draft and go back. Switching away also cancels the draft and respects the new focus. |

If a selected message is removed, explicitly pick a different target or switch back to a new message. The input temporarily takes keyboard focus. It requests focus for the original game window before contacting Twitch. [Windows](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setforegroundwindow) can deny the change and a game may pause. If delivery is uncertain, check chat before sending again.

> [!WARNING]
> Posts and threaded replies are public. In [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message), messages sent with a user token reach every participating channel. Capture protection affects recording only.

## Dictate a reply

Try this in the demo before going live. Dictation is **off until you choose a microphone**. It uses a compatible local Microsoft speech recognizer. The language you speak can differ from the interface and the chat.

1. In **Controls → Dictation**, choose a microphone and your spoken language. If there is only one supported language, it is already selected.
2. Open quick reply with your own shortcut. Use **Tab** first if you want to reply to a particular message.
3. Press **R** three times in the empty field or click the **microphone**. You can pick another letter or digit, or use the button alone. Clicking the microphone with text already in the field adds speech to the end of that draft.
4. Speak a short message and pause. Read the result and correct any names or punctuation. **Enter** sends once and requests focus for the game. **Esc** discards the reply. Recognition never posts a message by itself.

The microphone stops after a recognized phrase and a pause, or after 15 seconds at the latest. Click the square to stop early and keep completed phrases. Switching windows cancels the draft. Pings and read-aloud pause while dictating. OBS can still broadcast the microphone. Changing ReplyHUD’s audio volume, mute or capture settings does not mute your mic in OBS.

<details>
<summary>Setup, microphone access and missing languages</summary>

![Microphone, Windows recognition language and local triple-key gesture](docs/Dictation.png)

- **No microphone?** Connect the device and choose **Refresh list**. Check [Windows microphone access for desktop apps](https://support.microsoft.com/en-us/windows/privacy/turn-on-app-permissions-for-your-microphone-in-windows). A disconnected input will never be replaced with a different microphone automatically.
- **Missing language?** Check the speech features under [Windows language options](https://support.microsoft.com/en-us/windows/hardware/input-devices/manage-the-language-and-keyboard-input-layout-settings-in-windows), then refresh. A read-aloud voice or online voice typing alone cannot provide this local recognition. Available desktop recognizers vary by Windows installation. If yours is unavailable, you can still type.
- **No response to R?** Check the selected key, empty the field and press the key three separate times. Holding it down or pasting text won’t start dictation. The gesture works only inside the reply box.
- To disable dictation again, choose **Off** in the microphone list. ReplyHUD saves no audio files. Read [how speech and drafts are handled](SECURITY.md#dictation).

</details>

## Shortcuts

**All global shortcuts start unassigned.** In **Controls → Overlay shortcuts**, select **Use shortcut** beside one action or choose the pencil and press your preferred keys. **Esc** cancels. The check mark shows an active binding. **Remove** releases it.

| Suggested keys with Ctrl + Shift | Action |
| --- | --- |
| **F6** | Turn reading aloud on or off. Pings keep their own setting. |
| **F7** | Open settings |
| **F8** | Show or hide the overlay |
| **F9** | Move and resize, or lock the overlay |
| **F10** | Center and lock the overlay on your primary display |
| **F11** | Mute or unmute notification sounds and speech |

Select **Ctrl + Alt** to change the suggestions. Existing assignments stay the same. The **Keyboard shortcuts** switch pauses or resumes the keys you have chosen. You can still edit them while paused.

Set your reply key separately in **Quick reply**. By default, hiding the overlay frees that key for other apps. It also stays free while you type a reply and during a read-only session.

**Ctrl + F6** is a suggestion. The app detects conflicts with other registered Windows hotkeys. In-game bindings and app-specific commands can still overlap. [Excel](https://support.microsoft.com/en-us/accessibility/excel/keyboard-shortcuts-in-excel) uses Ctrl + F6 to switch between windows. [Path of Exile 2](https://www.poe2wiki.net/wiki/Chat_command) uses **Ctrl + Enter** and **Ctrl + Shift + Enter** for different chats. Test your key in the demo before you go live.

The × button closes settings and leaves ReplyHUD running. Click its icon by the Windows clock or reopen the EXE to return. Right-click the icon to see the current shortcuts on the right, or choose **Quit**. Only active keys appear in the tray menu. Check **Controls** if Windows couldn’t reserve a key. Under **Controls → Capture & startup**, enable **Start with the overlay only** to keep settings closed when launching ReplyHUD with a linked account. This leaves Windows startup unchanged. If you have an earlier version running, quit it before starting a new build.

## Quiet channels and raids

The default overlay shows up to six messages. Each fades after 45 seconds. Set **Fade after** to **Never** to keep an occasional message in sight. For a busy chat, increase **Visible messages** and make the frame taller. Long messages can wrap and leave room for fewer lines.

Twitch pushes chat over a WebSocket. The chat timer stops when the inbox is empty. The app collects new events for about 95 ms and groups sustained traffic into roughly four updates per second. The viewer count stays visible during quiet periods. With the optional sound set to **All messages**, the default five-second gap helps keep a raid from triggering a string of alerts. Sounds and speech start off.

### Sound and speech

![Independent audio filters and volumes, shortcut setup and speech speed](docs/Audio.png)

In **Audio**, select a tone and a Windows voice. Test each at its own volume. Switching the interface language changes the sample sentence and the word “says”. Choose a voice that speaks the language of your chat. Restart ReplyHUD after installing a Windows voice. Two entries with a similar name, such as Hedda and Hedda Desktop, can be separate Windows voices. Use the test button to compare them.

- Under **Read aloud**, click **Assign shortcut**. Accept the suggested **Ctrl + Shift + F6** or use the pencil to pick another key. Press your shortcut to stop a line immediately. Press again to resume with the last filter. Reading starts off. The first time you enable it with a shortcut, it uses **All messages** unless you chose a filter earlier. Pings stay independent and the overlay briefly shows what changed without taking focus.
- **Speech speed** applies to the test sentence and incoming messages. Choose **1×** for the voice’s normal speed. The default is about **1.25×**. The exact speed varies by voice.
- **Mentions only** covers @yourname and replies to your posts. **All messages** also covers the rest of the incoming chat. Your own posts stay silent.
- Sound and speech use separate timers with the same minimum gap. For example, try a quiet ping for all messages and read only mentions aloud. When four messages arrive in one batch, only the newest match for each filter counts.
- While the voice is speaking, new lines are skipped. There is no speech backlog. Moderation can stop speech. **Mute** silences both outputs and stays on across restarts. The reading shortcut respects mute. You can also assign a separate mute shortcut. Hiding chat leaves audio on.

## Profiles

ReplyHUD saves changes automatically on this PC. To keep different settings for different games, open **Controls → Profiles**.

1. Choose **Save INI as…** and name the file after the game. It stores both overlay positions and sizes, theme, chat style, both opacity values, sound, voice, shortcuts, language and startup settings.
2. Select **Load INI…** to review another profile. Check the audio and click the number beside **Overlay shortcuts** to review each binding before choosing **Apply profile**. **Cancel** leaves your current settings in place.
3. Save a new copy to update a profile. Later changes are saved locally and leave the INI file untouched. A missing voice falls back to the Windows default.

Profiles from 0.3.4 keep your current theme, chat style and entire-chat opacity. Use 0.4.0 or later to open the new profiles. Your Twitch login, client ID, capture protection, master mute and dictation choices stay on this PC. File dialogs can reveal folder names on stream. Choose files before going live.

<details>
<summary>See the profile controls</summary>

![Automatic settings and manual INI import and export](docs/Profiles.png)

</details>

## Streaming and privacy

- **Hide overlay from screen capture** starts on under **Controls → Capture & startup**. [OBS Game Capture](https://obsproject.com/kb/game-capture-source) and [Window Capture](https://obsproject.com/kb/window-capture-sources) usually show only the selected game. Display Capture can include the whole desktop. To share the overlay, turn off the setting and confirm **Allow capture**. Settings and the draft window request separate protection even when the overlay is public.
- A blank or missing settings window in a screenshot is expected with compatible capture tools. For help, describe the page, app version and error in words. Keep codes and account details private.
- Check the OBS preview **and a short recording** with the exact scene you will use. Windows capture exclusion is best effort. Browsers, tray menus, unsupported capture tools, cameras, capture cards and audio can still reveal information.
- OBS Desktop Audio can transmit speech and tones even when the overlay is hidden.
- Settings and the public client ID live under `%LOCALAPPDATA%\InGameChatOverlay`. Windows DPAPI protects the session for your Windows user. The app keeps no chat history on disk and sends no analytics. See [data flows and account removal](SECURITY.md).

## If the chat disappears

| Symptom | First check |
| --- | --- |
| Visible on the desktop only | The overlay does not support exclusive fullscreen. In the game, choose borderless fullscreen or windowed mode. You can still use pings and text-to-speech in exclusive fullscreen. |
| Missing after a monitor change | Right-click the icon by the clock and choose **Bring back to primary display** or use your assigned recovery shortcut. Check **Controls** for a shortcut conflict or a capture protection warning. |
| No new messages | Check the last signal in **Connection**. Try **Test message** to distinguish display problems from connection problems. Reconnect if needed. |
| No viewer count | Enable **Viewer count**. A dash means unavailable. **Offline** means the stream is offline. Zero is a live count. |

The app draws a separate Windows window. It does not inject code into a game or read game memory. Game, HDR, capture and anti-cheat compatibility vary. Please check the rules for the games you play.

## About

This repository provides [Windows releases](https://github.com/MarcelFrank/ReplyHUD/releases), user guides and issue tracking. The application source is private. GitHub’s automatic **Source code** archives contain the documentation repository only.

Built in C# with .NET 10 and WPF. [Twitch EventSub](https://dev.twitch.tv/docs/chat/) delivers chat messages. The Helix API supplies the viewer count and accepts optional replies. A single Windows overlay draws chat and viewers without an embedded browser or separate widget URL.

**About** shows the installed version, runtime and architecture. **What’s new** and **License** work offline. Select **Check for updates** to contact GitHub for the latest stable version. Nothing is downloaded or installed automatically. If a release is found, the **View on GitHub** button opens the project’s fixed [GitHub address](https://github.com/MarcelFrank/ReplyHUD/releases). Quit the running copy before opening another version.

<details>
<summary>See About and the update controls</summary>

![About with the installed version, manual update button, privacy summary and license tab](docs/About.png)

</details>

## Free to use

[The license](LICENSE) allows free use, including on monetized streams and in recorded videos. Share the official release link. Resale, bundling and re-uploading the software are not permitted. Use at your own risk. Please test the exact capture setup before going live. Open **About → License → Save .NET notices…** to export the license notices embedded in your EXE.

This independent project is unaffiliated with Twitch Interactive, Inc. Twitch and other third-party marks belong to their respective owners.
