# Security and privacy

This project is a Windows client for the broadcaster’s own channel. These notes describe the Windows preview. The source code is private. No long-term support policy has been promised for historical builds.

## Reporting a problem

Use GitHub’s [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) if enabled. If it is unavailable, ask for a private contact channel without describing the vulnerability in public. Include the version or commit, impact, Windows version and reproduction steps using invented data.

Keep OAuth codes, activation links, real chat messages, tokens, profile files and memory dumps out of issues and attachments. If you disclosed a credential, revoke access in [Twitch Connections](https://www.twitch.tv/settings/connections).

## Before running a binary

- Both Windows downloads are **unsigned**. [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may show an unfamiliar publisher or app warning. Review the origin, version and [download instructions](README.md#download). Leave an unexpected or suspicious file closed.
- Check SHA-256 against a value obtained through a trusted channel. Someone who can replace both the EXE and its checksum can make them agree. The project does not claim that a checksum proves the identity or safety of the publisher.
- The application runs with ordinary user permissions. It has no installer, driver, automatic updater, game injection or request for antivirus exclusions. Keep Windows security protections enabled.

## What you authorize

The public client ID identifies a particular registration. A build may include one. Otherwise, the registration guide asks for the public ID only. Review the application name, account and scopes on Twitch before approving. Only authorize a sign-in you started yourself. Stop recording before opening the developer console, displaying a code or using a browser on the streaming PC.

The app never opens a browser automatically. Prefer a phone and enter the code directly at [twitch.tv/activate](https://www.twitch.tv/activate). The on-screen code starts masked. Revealing it requires a deliberate click and a successful Windows capture exclusion check. It hides after 15 seconds, on navigation, on loss of focus, when opening the browser or when settings are hidden. The browser button opens only a fixed Twitch URL. The app never appends the device code or copies it to the clipboard.

| Requested scope | When | What the app uses it for |
| --- | --- | --- |
| `user:read:chat` | Always for a linked account | Display messages and apply deletions and clears on the signed-in channel. |
| `user:write:chat` | Only if enabled before sign-in | Send a message or threaded reply to the signed-in broadcaster’s channel on your behalf. |

A default or older local session cannot post. Validation checks the client ID, user ID and scopes. The app enables writing only when the grant contains the write scope **and** the local account link explicitly requested it. Reconnect with the desired option to change permissions. A separate [viewer count request](https://dev.twitch.tv/docs/api/reference/streams#get-streams) needs no additional scope.

The composer sends only on an explicit Enter or Send action. Its selected parent must still be in the local feed. Posts are public. Twitch delivers user-token messages to **all participating channels** in [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message). A lost response can leave the outcome unknown. The sender never retries a submission automatically.

## Network destinations

| Destination | Data and purpose |
| --- | --- |
| `id.twitch.tv` over HTTPS | Device authorization, token endpoint, validation, refresh and revocation. |
| `api.twitch.tv/helix` over HTTPS | Authenticated subscriptions, account-specific stream information and optional chat sends. A send contains the broadcaster and sender IDs, text and optional parent message ID. |
| `eventsub.wss.twitch.tv` over WSS | Receive messages, moderation events and session signals. Server handovers accept secure WebSocket addresses under `.twitch.tv` on the default port. |
| `static-cdn.jtvnw.net` over HTTPS | Optional static emote images, fetched by ID without an authorization header. Disable **Emotes** to keep text only. |
| `api.github.com` over HTTPS | Only **About → Check for updates** requests the latest public release for `MarcelFrank/InGameChatOverlay`. A separate client sends a fixed app name without Twitch credentials, the installed version, account ID, chat or telemetry. GitHub receives normal network information such as your IP address. |
| Default browser | Explicit clicks can open the Twitch registration console, the fixed activation page or the fixed GitHub releases page. Browser history and privacy settings apply. |

There is no project backend, analytics service, local listener, background update poll or automatic upload. The [GitHub release lookup](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) follows no redirects and accepts only stable three-part version numbers. The app ignores links and files in the server response. Downloads and installations are manual.

## Local data

- `%LOCALAPPDATA%\InGameChatOverlay\settings.json` contains preferences, language and the public client ID in plain text.
- `%LOCALAPPDATA%\InGameChatOverlay\session.dat` contains the token pair and the write preference protected with [Windows DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) for the current Windows user. Software running as that user can potentially decrypt it. The app encrypts the session before writing its temporary file.
- The app keeps recent messages, drafts and the emote cache in memory. It never writes a chat history or opens links from chat. Speech passes text to the installed Windows SAPI voice. Check the privacy policy of any third-party voice you install.
- Shortcuts use [Windows hotkey registration](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey). A reply shortcut is optional and starts unset. The assignment button listens only while focused. Only the focused message box accepts typed chat. No game memory access, global keyboard logging or simulated game input is used. Focus restoration checks window ownership and respects a switch to another application.

## Capture and audio

**Private display** starts enabled. Windows 10 version 2004 or later is required for [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). When the setting is on, a rejected request hides the overlay. Missing or unreadable preferences with an existing sign-in start hidden with private display selected. Review the setting before showing the overlay.

- The only control that allows capture of the overlay is the explicit **Allow capture** confirmation under **Controls**. This choice is saved. Turn private display back on before your next private session.
- Settings and the draft window request protection independently, including while the overlay is public. If protection is unavailable, the settings page hides account details and uses sample chat. The reply window refuses to open or closes.
- A successful Windows response means that the operating system accepted a request. Capture cards, cameras and incompatible capture methods can still reveal pixels. Other windows, tray menus, browsers, clipboard history, system sounds, speech and the game itself can also appear in a recording. Anyone with access to your desktop session may still see or interact with the app.

Check a **short local recording** of the exact scene before going live. Include chat, a draft, moving the overlay and an audio test. Use sample data and never test with an activation code. Stop capture entirely while signing in.

## Removing access

Choose **Connection → Disconnect Twitch**. This stops local processing, deletes the saved sign-in and attempts token revocation. Confirm remaining grants on [Twitch](https://www.twitch.tv/settings/connections), especially if the network was down. Quit completely before removing the settings directory. Deleting the EXE alone leaves preferences, sign-in files and the remote grant in place.
