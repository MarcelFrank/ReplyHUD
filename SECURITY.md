# Security and privacy

ReplyHUD is an independent Windows client for the broadcaster’s own channel. It uses [Twitch’s official APIs](https://dev.twitch.tv/docs/chat/). The source code is private. Twitch registration and the consent screen provide no security certification of the Windows download. Check the file before you open it.

[Account access](#what-you-authorize) · [Network connections](#network-destinations) · [Local data](#local-data) · [Recording](#capture-and-audio) · [Revoke access](#removing-access)

## Reporting a problem

Use GitHub’s [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) if enabled. If it is unavailable, ask for a private contact channel without describing the vulnerability in public. Include the version or commit, impact, Windows version and reproduction steps using invented data.

Keep OAuth codes, activation links, real chat messages, tokens, profile files and memory dumps out of issues and attachments. If you disclosed a credential, revoke access in [Twitch Connections](https://www.twitch.tv/settings/connections).

## Before running a binary

- The Windows download is **unsigned**. [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may show an unfamiliar publisher or app warning. Review the origin, version and [download instructions](README.md#download). Leave an unexpected or suspicious file closed.
- Check SHA-256 against a value obtained through a trusted channel. Someone who can replace both the EXE and its checksum can make them agree. The project does not claim that a checksum proves the identity or safety of the publisher.
- The application runs with ordinary user permissions. It relies on the [Microsoft .NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). ReplyHUD never downloads or installs that runtime. It has no installer, driver, automatic updater, game injection or request for antivirus exclusions. Keep Windows security protections enabled.

## What you authorize

**Who can access my account?** You authorize the desktop app on Twitch. ReplyHUD uses a [public client ID](https://dev.twitch.tv/docs/authentication/register-app/). Anyone can read or copy it. Possessing the ID grants no account access and cannot prove which EXE you downloaded. Each person grants their own permissions. Expect **ReplyHUD** on the consent page unless you deliberately use your own registration. In that case, verify your own application name.

**Who receives my sign-in?** You sign in on Twitch. After approval, Twitch returns tokens directly to the app on your PC. It uses them to make authenticated requests to Twitch and [encrypts the saved session](#local-data) for your Windows account. The publisher receives no tokens or chat feed from the app. The publisher’s PC can be offline.

**What can Twitch see?** Twitch associates the authorization with the registered client ID, your account and the permissions you granted. You can revoke your own grant independently. Twitch can also [restrict an entire registration](https://dev.twitch.tv/docs/authentication/validate-tokens/). That can interrupt live features for everyone using that ID. The local demo needs no Twitch access.

**Why does setup mention localhost?** The registration form asks for a redirect URL. [Twitch’s example](https://dev.twitch.tv/docs/api/get-started/) uses `http://localhost:3000`. The current [device code flow](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/#device-code-grant-flow) checks for approval directly with Twitch. It never uses that redirect or listens on port 3000.

### Before you approve

Stop streaming and recording. Start the connection yourself. Only enter the code shown by your own copy of the app. On Twitch, verify the website, your account, the name you expect and the requested permissions. Cancel if something is unfamiliar. Never send anyone a code, token or screenshot of the sign-in.

The app never opens a browser automatically. Prefer a phone and enter the code directly at [twitch.tv/activate](https://www.twitch.tv/activate). The on-screen code starts masked. Revealing it requires a deliberate click and a successful Windows capture exclusion check. It hides after 15 seconds, on navigation, on loss of focus, when opening the browser or when settings are hidden. The browser button opens only a fixed Twitch URL. The app never appends the device code or copies it to the clipboard.

| Requested scope | When | What the app uses it for |
| --- | --- | --- |
| `user:read:chat` | Always for a linked account | Display messages and apply deletions and clears on the signed-in channel. |
| `user:write:chat` | Only if enabled before sign-in | Send a message or threaded reply to the signed-in broadcaster’s channel on your behalf. |

Read-only is the default. The overlay uses these [Twitch permissions](https://dev.twitch.tv/docs/authentication/scopes/) on your own channel. This channel selection is enforced by the app. Treat a token with write access as permission to post as you. Keep it private.

The app validates the token at connection time and every 55 minutes during a live session. It checks the client ID, user ID and scopes. Writing requires both the write permission from Twitch and your local choice to enable it. Disconnect and link again to change permissions. A separate [viewer count request](https://dev.twitch.tv/docs/api/reference/streams#get-streams) needs no additional scope.

The composer sends only on an explicit Enter or Send action. Its selected parent must still be in the local feed. Posts are public. Twitch delivers user-token messages to **all participating channels** in [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message). A lost response can leave the outcome unknown. The sender never retries a submission automatically.

## Network destinations

| Destination | Data and purpose |
| --- | --- |
| `id.twitch.tv` over HTTPS | Device authorization, token endpoint, validation, refresh and revocation. |
| `api.twitch.tv/helix` over HTTPS | Authenticated subscriptions, account-specific stream information and optional chat sends. A send contains the broadcaster and sender IDs, text and optional parent message ID. |
| `eventsub.wss.twitch.tv` over WSS | Receive messages, moderation events and session signals. Server handovers accept secure WebSocket addresses under `.twitch.tv` on the default port. |
| `static-cdn.jtvnw.net` over HTTPS | Optional static emote images, fetched by ID without an authorization header. Disable **Emotes** to keep text only. |
| `api.github.com` over HTTPS | Only **About → Check for updates** requests the latest public release for `MarcelFrank/ReplyHUD`. A separate client sends a fixed app name without Twitch credentials, the installed version, account ID, chat or telemetry. GitHub receives normal network information such as your IP address. |
| Default browser | Explicit clicks can open the Twitch registration console, the fixed activation page or the fixed GitHub releases page. Browser history and privacy settings apply. |

There is no project backend, analytics service, local listener, background update poll or automatic upload. The [GitHub release lookup](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) follows no redirects and accepts only stable three-part version numbers. The app ignores links and files in the server response. Downloads and installations are manual.

## Local data

- `%LOCALAPPDATA%\InGameChatOverlay\settings.json` contains preferences, language and the public client ID in plain text. If you configure dictation, this includes your selected Windows input identifier, speech language and trigger. Changes are saved automatically.
- **Controls → Profiles** lets you export a plain-text INI to a location you choose. This includes the selected voice and display identifiers, appearance, shortcuts, audio, language and startup options. It excludes your client ID, account, tokens, capture setting, master mute and dictation settings. Review the audio and shortcuts before applying a profile. The file picker can show private folder names in a recording. Deleting the app leaves exported profiles in place.
- `%LOCALAPPDATA%\InGameChatOverlay\session.dat` contains the token pair and the write preference protected with [Windows DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) for the current Windows user. Software running as that user can potentially decrypt it. The app encrypts the session before writing its temporary file.
- The app keeps recent messages, drafts and the emote cache in memory. It never writes a chat history or opens links from chat. Speech passes plain text to the Windows voice you select. ReplyHUD lists installed SAPI and Windows OneCore voices and stores your voice selection locally. Check the privacy policy of any third-party voice you install.
- Shortcuts use [Windows hotkey registration](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey). A reply shortcut is optional and starts unset. The assignment button listens only while focused. Only the focused message box accepts typed chat. No game memory access, global keyboard logging or simulated game input is used. Focus restoration checks window ownership and respects a switch to another application.

## Dictation

- **Off by default.** Choosing a microphone and a local speech language enables the feature. Opening settings or a reply box does not start recording. Only the microphone button or three separate presses of your chosen key in the empty, focused reply box can start a session. Choose **Microphone button only** to disable the gesture.
- ReplyHUD looks up your chosen input among [Windows audio devices](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee125450%28v%3Dvs.85%29). It uses the installed Microsoft [desktop dictation engine](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee125477%28v%3Dvs.85%29) in its own process. If the device or language is missing, type your reply or change the selection. ReplyHUD has no cloud transcription fallback. It does not record audio files or send audio to Twitch, GitHub or the developer.
- The microphone stops after a recognized phrase and a pause, on stop, when the reply closes or after 15 seconds. Only completed phrases enter the editable draft. **Read the text before sending.** A new Enter press or the send button is required. Twitch receives the confirmed text under the same permissions as a typed reply. The demo stays local.
- The capture setting covers windows. Muting ReplyHUD stops its own audio output. Neither setting mutes your microphone in OBS, Discord or a game. Check your audio sources before dictating anything private.

## Capture and audio

**Hide overlay from screen capture** starts enabled in **Controls → Capture & startup**. Windows 10 version 2004 or later is required for [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). When the setting is on, a rejected request hides the overlay. Missing or unreadable preferences with an existing sign-in start hidden with capture protection enabled. Review the setting before showing the overlay.

- The only control that allows capture of the overlay is the explicit **Allow capture** confirmation under **Controls**. This choice is saved. Turn protection back on before your next private session.
- Settings and the draft window request protection independently, including while the overlay is public. If protection is unavailable, the settings page hides account details and uses sample chat. The reply window refuses to open or closes.
- A successful Windows response means that the operating system accepted a request. Capture cards, cameras and incompatible capture methods can still reveal pixels. Other windows, tray menus, browsers, clipboard history, system sounds, speech and the game itself can also appear in a recording. Anyone with access to your desktop session may still see or interact with the app.

Check a **short local recording** of the exact scene before going live. Include chat, a draft, moving the overlay and an audio test. Use sample data and never test with an activation code. Stop capture entirely while signing in.

## Removing access

1. **On Twitch, even if the app is gone**, open [Settings → Connections](https://www.twitch.tv/settings/connections). Under **Other Connections**, find the application name you approved and choose **Disconnect**. Twitch [invalidates the associated access tokens](https://dev.twitch.tv/docs/authentication/validate-tokens/) for your account. Other installations linked to the same account and registration may need to sign in again.
2. **On each PC**, choose **Connection → Disconnect Twitch** to stop the session and delete the saved sign-in. The app also tries to revoke the access token. If you did this offline, check Twitch Connections when you are back online.
3. **To remove preferences too**, quit the app from the tray and remove its [local data folder](#local-data). Deleting the EXE alone leaves the local files and the Twitch authorization in place.
