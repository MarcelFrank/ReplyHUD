# Security and privacy

ReplyHUD is an independent Windows client for the broadcaster’s own channel. It uses [Twitch’s official APIs](https://dev.twitch.tv/docs/chat/). The source code is private. Twitch registration and the consent screen provide no security certification of the Windows download. Check the file before you open it.

[Account access](#what-you-authorize) · [Network connections](#network-destinations) · [Local data](#local-data) · [Recording](#capture-and-audio) · [Revoke access](#removing-access)

## Reporting a problem

Use GitHub’s [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) if enabled. If it is unavailable, ask for a private contact channel without describing the vulnerability in public. Include the version or commit, impact, Windows version and reproduction steps using invented data.

Keep OAuth codes, activation links, real chat messages, tokens, profile files and memory dumps out of issues and attachments. If you disclosed a credential, revoke access in [Twitch Connections](https://www.twitch.tv/settings/connections).

## Before running a binary

- The Windows download is **unsigned**. [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may show an unfamiliar publisher or app warning. Review the origin, version and [download instructions](README.md#download). Leave an unexpected or suspicious file closed.
- Check SHA-256 against a value obtained through a trusted channel. Someone who can replace both the EXE and its checksum can make them agree. The project does not claim that a checksum proves the identity or safety of the publisher.
- The application needs only ordinary user permissions. It relies on the [Microsoft .NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). ReplyHUD never downloads or installs that runtime. It has no installer, driver, automatic updater, game injection or request for antivirus exclusions. Keep Windows security protections enabled.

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

Only a fresh **Enter** in the focused reply box can send. Holding Enter, pressing the reply shortcut, starting dictation and clicking the microphone cannot submit a draft. The selected parent must still be in the local feed. **Public chat** can post to your channel even while your stream is offline. Twitch delivers user-token messages to the participating channels in [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message). A lost response can leave the outcome unknown. ReplyHUD never retries a submission automatically.

**Quick reply → Practice** routes drafts to a local exercise even when the connected account can post. The reply box test and custom overlay preview also stay local. Leaving the practice tab restores the usual reply behavior. An overlay test message does not put the regular reply shortcut into practice mode. Check for **Local test** before pressing Enter on a test draft.

## Network destinations

| Destination | Data and purpose |
| --- | --- |
| `id.twitch.tv` over HTTPS | Device authorization, token endpoint, validation, refresh and revocation. |
| `api.twitch.tv/helix` over HTTPS | Authenticated subscriptions, account-specific stream information and optional chat sends. A send contains the broadcaster and sender IDs, text and optional parent message ID. |
| `eventsub.wss.twitch.tv` over WSS | Receive messages, moderation events and session signals. Server handovers accept secure WebSocket addresses under `.twitch.tv` on the default port. |
| `static-cdn.jtvnw.net` over HTTPS | Optional static emote images, fetched by ID without an authorization header. Disable **Emotes** to keep text only. |
| `api.github.com` over HTTPS | **About → Updates → Check for updates** asks for the latest stable release of `MarcelFrank/ReplyHUD`. GitHub receives a fixed app name and ordinary network information such as your IP address. This request contains no Twitch credentials, account, installed version or chat. |
| `github.com` over HTTPS and the GitHub asset hosts | Only **Download and start** requests a new EXE. The app allows one HTTPS redirect to a release file on `release-assets.githubusercontent.com` or `objects.githubusercontent.com`. The download client is separate from Twitch. |
| Default browser | Explicit clicks can open the Twitch registration console, the fixed activation page or the fixed GitHub releases page. Browser history and privacy settings apply. |

There is no project backend, analytics service, local listener, background update poll or automatic upload.

## Manual updates

The [release check](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) follows no redirects. Drafts and prereleases are excluded. The app builds the expected download address from a fixed repository and a three-part version. The in-app action requires an exact match for the release tag, asset name and URL, an expected size of at most 32 MiB and [GitHub’s SHA-256 digest](https://docs.github.com/en/rest/releases/assets). If those details are incomplete, inspect the release on GitHub yourself.

When you choose **Download and start**, finish any stream or recording first. Save changes when prompted or keep the last saved settings. ReplyHUD checks the transfer, asks [Windows Attachment Manager](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iattachmentexecute-save) to apply local policy, then verifies the file and version again. A rejection stops the switch. A checksum is useful for detecting corruption. It cannot protect against someone controlling both the publisher account and release files.

If you cancel before the move, ReplyHUD discards the temporary download. Once the move completes, the new EXE remains in the same folder even if you decline to launch it. An existing EXE is never overwritten. The current copy requests shutdown only after the new process acknowledges startup. This signal cannot guarantee that the new app will run successfully. If it fails, quit and launch your previous copy. Builds through 0.5.1 use the former data folder and may ask you to link again after a rollback. Keep your older INI export if you plan to roll back. Never move a session between Windows accounts. Avoid shared or untrusted folders. Point desktop shortcuts at the new filename yourself.

The updater never passes a token in a URL or command line. A valid grant normally survives the switch on the same PC and Windows account. Changing permissions, an expired or revoked grant, a changed registration or missing session data may require linking again.

## Local data

**Portable EXE, per-user storage.** ReplyHUD runs without an installer. Moving the EXE does not move your account. From 0.5.2, if `%LOCALAPPDATA%\ReplyHUD` does not exist, the app renames its previous `InGameChatOverlay` folder containing preferences or a saved session. Only the running owner can do this. An existing `ReplyHUD` folder always wins. The app does not combine folders. If you have used both versions separately, review and disconnect each account before deleting its data.

- `%LOCALAPPDATA%\ReplyHUD\settings.json` holds preferences in plain text, including language, display and voice identifiers, optional client ID and any configured microphone, recognizer and trigger. First launch leaves this file unwritten. In **Settings → Profiles**, **Save now** writes the current choices once. Changing automatic saving writes the current state, including that choice. With automatic saving off, later edits remain in memory until you save them.
- **Settings → Profiles** exports selected display, voice, audio, reply layout, keyboard, theme and startup options to a plain-text INI you choose. This file excludes sign-in data, client ID, capture protection, automatic saving, master mute and dictation, including its dedicated shortcut. Review imported audio and keys before applying. Choose files before streaming. OBS Display Capture can show names and folders in the Windows file picker. Exports remain after you remove the app. Older INIs still work. Importing one leaves the current viewer refresh interval intact. Export a fresh copy to capture the new fields.
- `%LOCALAPPDATA%\ReplyHUD\session.dat` contains the token pair and the write preference protected with [Windows DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) for the current Windows user. Software running as that user can potentially decrypt it. The app encrypts the session before writing its temporary file.
- The app keeps recent messages, drafts and the emote cache in memory. It never writes a chat history or opens links from chat. Speech passes plain text to the Windows voice you select. ReplyHUD lists installed SAPI and Windows OneCore voices and stores your voice selection locally. Check the privacy policy of any third-party voice you install.
- Shortcuts use [Windows hotkey registration](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey). A reply shortcut is optional and starts unset. The assignment button listens only while focused. Only the focused message box accepts typed chat. No game memory access, global keyboard logging or simulated game input is used. Focus restoration checks window ownership and respects a switch to another application.

## Experimental dictation

- **Experimental and off by default.** Choose a microphone and a local recognition language in **Quick reply → Experimental dictation**. Opening settings or a normal reply does not start listening. Click the mic, tap the chosen letter three separate times in an empty focused box, or explicitly assign a dedicated dictation hotkey. Holding a letter or pasting text cannot trigger the gesture. Select the mic-only option to disable triple taps and remove the separate dictation shortcut if you assigned one.
- ReplyHUD looks up your chosen input among [Windows audio devices](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee125450%28v%3Dvs.85%29). It uses the installed Microsoft [desktop dictation engine](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ee125477%28v%3Dvs.85%29) in its own process. If the device or language is missing, type your reply or change the selection. ReplyHUD has no cloud transcription fallback. It does not record audio files or send audio to Twitch, GitHub or the developer.
- Listening ends after a phrase and pause, on stop, when the reply closes or after 15 seconds. Only completed phrases enter the editable draft. Windows recognition can mishear chat names and words. **Check the text and press Enter yourself.** Typing is more reliable. Test the microphone in Windows Sound settings before a stream. Only confirmed text goes to Twitch. Practice stays local.
- The capture setting covers windows. Muting ReplyHUD stops its own audio output. Neither setting mutes your microphone in OBS, Discord or a game. Check your audio sources before dictating anything private.

## Capture and audio

**Hide overlay from screen capture** turns on at every launch in **Settings → Capture & startup**. Windows 10 version 2004 or later is required for [capture exclusion](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). When the setting is on, a rejected request hides the overlay. Missing or unreadable preferences with an existing sign-in start hidden with capture protection enabled. Review the setting before showing the overlay.

- The only control that allows capture of the overlay is the explicit **Allow capture** confirmation under **Settings → Capture & startup**. Permission ends when you quit ReplyHUD. Hiding settings leaves the app running. Even if you save a profile or enable automatic saving, an exception cannot carry over to a future session. Older capture exceptions are ignored on upgrade.
- Settings and the draft window request protection independently, including while the overlay is public. If protection is unavailable, the settings page hides account details and uses sample chat. The reply window refuses to open or closes.
- A successful Windows response means that the operating system accepted a request. Capture cards, cameras and incompatible capture methods can still reveal pixels. Other windows, tray menus, browsers, clipboard history, system sounds, speech and the game itself can also appear in a recording. Anyone with access to your desktop session may still see or interact with the app.

In OBS, [Game Capture](https://obsproject.com/kb/game-capture-source) and [Window Capture](https://obsproject.com/kb/window-capture-sources) usually show the selected game or window. Display Capture can show the whole desktop. **Record a short test** with your actual scene, practice reply, moving overlay, speech, notification tones and microphone before going live. Use invented data. Stop capture entirely while signing in.

## Removing access

1. **On Twitch, even if the app is gone**, open [Settings → Connections](https://www.twitch.tv/settings/connections). Under **Other Connections**, find the application name you approved and choose **Disconnect**. Twitch [invalidates the associated access tokens](https://dev.twitch.tv/docs/authentication/validate-tokens/) for your account. Other installations linked to the same account and registration may need to sign in again.
2. **On each PC**, choose **Connection → Disconnect Twitch** to stop the session and delete the saved sign-in. The app also tries to revoke the access token. If you did this offline, check Twitch Connections when you are back online.
3. **To remove preferences too**, quit the app from the tray and remove its [local data folder](#local-data). Deleting the EXE alone leaves the local files and the Twitch authorization in place.
