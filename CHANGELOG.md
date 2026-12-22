# Changelog

The [Releases page](https://github.com/MarcelFrank/ReplyHUD/releases) lists public Windows downloads. Earlier development versions are included here for context.

## 0.4.1

- See a brief change beside the viewer count. Choose a threshold of ±1, 5, 10, 25, 50 or 100 and optional sounds for increases and decreases under **Audio → Viewers**. The first count is silent.
- Choose **Classic**, **Messenger** or **Console** in dark or light mode. Older profiles open Cards as Messenger and Accent as Classic.
- **Chat opacity** fades the whole overlay. **Background** adjusts the area behind the text. Profiles also remember your viewer alerts.
- Find the latest changes in the app and the complete version history here.

## 0.4.0

- Type or dictate in the same quick reply box. Choose a microphone and a local Microsoft speech recognizer in **Controls → Dictation**. Press **R** three times in an empty reply or use the microphone button. Change the key or choose the button alone.
- Review the draft before sending. Pings and read-aloud pause while listening. Dictation never sends automatically and turns off when the reply closes.
- Select the sun or moon beside the language menu to switch the entire app and overlay between dark and light mode. **Classic**, **Cards**, **Accent** and **Console** affect only the in-game chat.
- Adjust background opacity from 0% to 100% and the entire chat from 5% to 100%. The editor and reply box remain readable.
- New game profiles include the theme, style and both opacity values. Existing 0.3.4 profiles still load. Your microphone, dictation language and trigger stay local.

## 0.3.4

- All global shortcuts start unassigned. Accept a suggestion, record a different combination or remove one action in **Controls**. Upgrading keeps a reply key you chose. The old F7–F11 defaults are now optional.
- Toggle reading aloud in game with your own shortcut. The suggestion is **Ctrl + Shift + F6**. Switching off stops the current line. Switching back on restores your last filter. Pings stay independent.
- Choose one of six reading speeds, from about **0.9×** to **1.55×**. The default is around **1.25×**. Pick **1×** for normal speed.
- ReplyHUD remembers your master mute after restarting. You can assign a separate key to mute both pings and speech.
- Save and preview per-game INI files in **Controls → Profiles**. Twitch credentials, the client ID, capture protection and master mute stay out of exported files.

## 0.3.3

- One Windows x64 download, about 3 MB. **ReplyHUD.exe** uses the [Microsoft .NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) installed on your PC. If Windows asks for .NET, install **Desktop Runtime 10.0.x for Windows x64** and open the app again.
- Choose **Read only** or **Read and write** when linking Twitch. The app shows the requested permission while you enter your code.
- Preview sample emotes without signing in. The taskbar switch now describes where you can place the chat.
- Manage all keyboard shortcuts with one switch in **Controls**. Check **Quick reply** for the keys to select a message, send or cancel.
- Compare Windows voices by name and language. The list shows a region when accents differ.

## 0.3.2

- The Overlay and Audio pages now explain the fullscreen limitation. The overlay supports windowed and borderless games. It does not support exclusive fullscreen. Pings and text-to-speech still work in that mode when enabled.

## 0.3.1

- Set different volumes for alerts and speech. Pick an installed Windows voice and test it separately. Existing profiles keep their previous level for both outputs.
- During bursts, a ping no longer blocks a simultaneous spoken mention. New chat lines no longer cut off an active sentence or build up in a queue.
- Choose where the overlay can go and see when to change fullscreen settings in the game. Viewer count, timestamps and emotes now sit beside their switches.
- Find capture and startup options, quick reply and the other shortcuts on separate pages. Right-click the tray icon to see current shortcuts and their availability.

## 0.3.0

- In-Game Chat Overlay is now **ReplyHUD**. Upgrading preserves your saved language, layout, hotkeys and existing account link.
- Link your channel with **Connect to Twitch** and a device code. ReplyHUD includes a public client ID. Each user approves their own access on Twitch. Writing stays off by default.
- **Advanced** lets you use your own client ID or return to the built-in registration. Connection errors leave the normal sign-in screen available.
- The manual update check and release links now point to `MarcelFrank/ReplyHUD`.

## 0.2.1

- Introduced single-file builds and the option to export .NET notices from **About → License**.
- Centered the language selector and button labels, balanced long paragraphs and added more space between controls on medium-sized windows.
- Added **About** in five languages, including the app version, WPF and .NET details, local changelog and full freeware license.
- Added a manual update check. It looks up the latest stable version on GitHub and never installs software.
- Reworked the settings window to use the available width. Controls, setup, changelog and license fit in a compact layout. Reply keys and other shortcuts have their own tabs.
- Made the app free to use on monetized streams. Please share the official link instead of re-uploading the software.
- Removed the repeated inbox check during quiet chat. Incoming events now schedule a single batch. Busy chat is grouped to reduce redraws. Reply submission still checks moderation changes immediately.
- Stopped repainting the hidden settings preview, released its illustration when leaving that page and avoided repainting the overlay for an unchanged viewer count.
- Added a small-channel test with a simulated raid and repeatable Windows process measurements.

## 0.2.0

- Named the project In-Game Chat Overlay and added an English interface with German, Spanish, French and Italian translations. Changing languages keeps the current account and any pending sign-in.
- Added optional chat writing with a user-assigned shortcut. No reply key is bound by default. Hiding the overlay normally releases it. Tab chooses a reply target, Enter sends once and Esc cancels. The input attempts to return focus before waiting for a network response.
- Added explicit write consent and scope validation. Existing read-only sessions stay read-only. Deleted reply targets and ambiguous delivery are handled without an automatic send.
- Enabled private display by default. Allowing capture takes a second confirmation. Settings and drafts request their own protection. Sign-in codes start hidden and the browser opens only on request.
- Added real Windows hotkey and foreground checks with a separate test process, simulated Twitch delivery, compact layout checks and language coverage.
- Updated the portable packages, setup guide, unsigned download notice and .NET license notices.

## 0.1.1

- Preserved intentional hiding across reconnects. Missing settings with an existing sign-in now start hidden with private display selected.
- Checked capture exclusion while dragging. Applied deletions before selecting messages for audio and reset audio cooldown on channel changes.
- Separated authentication, session state, message handling, layout, drawing and Windows integration. Dropped late callbacks from old accounts.
- Added strict build checks, a manual CI workflow and package validation.

## 0.1.0

- Introduced a Windows overlay for a broadcaster’s own Twitch chat, static emotes and viewer count.
- Added local setup, a demo, separate display profiles, optional sound and speech, global shortcuts, tray controls and private display.
- Added Windows DPAPI storage, EventSub recovery and independent stream polling.
