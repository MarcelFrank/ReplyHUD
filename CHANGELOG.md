# Changelog

The [Releases page](https://github.com/MarcelFrank/ReplyHUD/releases) lists public Windows downloads. Earlier development versions are included here for context.

## 0.5.3

**[Version 0.5.3 for Windows x64](https://github.com/MarcelFrank/ReplyHUD/releases/tag/v0.5.3)** · On 0.5.1 or 0.5.2, open **About → Updates → Check for updates**, then choose **Download and start**. Your saved settings, profiles and a valid Twitch sign-in carry over on the same Windows account.

- **Less work while you play.** ReplyHUD reuses chat lines that are still on screen. When both chat and its preview are hidden, it stops requesting new emotes. Once every window is hidden and the last timed message has expired, local window checks pause. Chat and viewer updates stay connected.
- **More reliable viewer checks.** Changing the interval or renewing your sign-in respects any wait Twitch has requested. A slow response finishes before the next check starts. The default is still 10 seconds.
- **No delayed viewer sounds.** Changes measured while you are muted, dictating or using zero viewer volume no longer count toward the next sound. Visual changes still work independently.
- **Safer reconnects and replies.** A revoked permission takes priority during a server switch. If Twitch limits how quickly you can post and supplies a wait time, pressing Enter again during that wait sends no new request. ReplyHUD never queues a blocked reply for later.
- **Cleaner update cancellation.** Cancel before the new EXE moves into place and ReplyHUD discards the temporary download. Your previous EXE stays available.

## 0.5.2

**[Version 0.5.2 for Windows x64](https://github.com/MarcelFrank/ReplyHUD/releases/tag/v0.5.2)** · On 0.5.1, choose **About → Updates → Check for updates**, then **Download and start**.

- **See where Enter goes.** The reply box labels a local test and a public channel differently. In public chat, Enter posts even if your stream is offline. The practice box and test messages stay local. The experimental dictation page explains why typing is safer for complete sentences.
- **Set the viewer refresh interval.** [Audio → Viewers](docs/Viewers.png) offers 10, 15, 30 and 60 seconds. The default is 10. Changing it keeps chat connected. Twitch can report delayed counts or ask the app to wait longer.
- **Find your setup faster.** [Chat overlay](docs/Overlay.png) opens first, with Quick reply directly below it. A separate save button opens Settings → Profiles. Older INI files still load. Export again to keep the new interval in a profile.
- **Upgrade without guessing which version opened.** A second copy of this version brings up settings. If a different version is running, the startup notice explains how to quit from the Windows tray and retry. The × only hides settings.
- **Portable EXE, new folder name.** The app uses `%LOCALAPPDATA%\ReplyHUD`. It renames the previous `InGameChatOverlay` profile if the new folder is absent. Existing folders are never merged. Earlier builds still look in the old location and may need a new sign-in.

## 0.5.1

**[Version 0.5.1 for Windows x64](https://github.com/MarcelFrank/ReplyHUD/releases/tag/v0.5.1)** · Upgrading from 0.4.1? Quit ReplyHUD from the tray and start 0.5.1 directly. It includes all the changes below.

- Open **Quick reply → Reply box** and click any of nine positions in the [screen preview](docs/Input.png). Resize the box and see where it fits beside chat. The preview follows your selected monitor without capturing your desktop.
- If chat occupies the chosen spot, the preview shows the nearest free space. On smaller screens it explains when chat will hide while you type.
- Try your shortcuts in **Practice**, adjust the overlay and sounds, then choose how to save your settings. Your existing Twitch connection carries over if it is still valid on this Windows account.

## 0.5.0

This was a local test build. The following features first shipped to everyone in **0.5.1**. There is no separate 0.5.0 download.

### Quick replies and focus

- **Quick reply** is now the first page. Shortcuts start unassigned. Choose an available combination for typing and, optionally, another for experimental dictation. The other actions live under **Controls**.
- **Practice** walks through choosing a sample message with Tab, reviewing the text and pressing Enter or Esc. Your shortcuts stay local while this tab is selected, even with a linked account. Leave Practice to post live.
- Set reply box width, height and position separately from chat. Nine anchors are available. If two windows would overlap, the reply box shifts to a nearby gap. If neither will fit alongside the other, chat hides while you type.
- The box needs keyboard focus. Some games pause until you finish. ReplyHUD requests the previous window when you release Enter or cancel with Esc, before waiting for Twitch. The game and Windows decide whether the switch succeeds.
- Dictation is experimental. Test your microphone in Windows and select the spoken language. Triple-tap R in an empty box, change the trigger letter, use the mic icon or assign a dedicated shortcut. Windows gets more time to recognize pauses. Only a fresh Enter sends an edited or typed draft.

### Overlay and sound

- Pick a display by position, resolution and scaling. Place chat in one click or drag it freely. Width and height have their own sliders. A measured suggestion estimates how many sample messages fit. Set up to 60 messages and text as small as 10 px. New profiles hide older lines after 60 seconds.
- **Compact** and **Spotlight** join Classic, Messenger and Console in both themes. Toggle name colors independently. Type your own preview with sample emotes. This text stays local and silent.
- Pings and voice have their own volume and filter. Speech speed goes from 0.50× to 2.00× in steps of 0.05. Reset restores 1.25×. Mute chat, viewer tones or all audio without changing the filters.
- Viewer changes can display a signed difference, pulse the eye or light the frame. The threshold affects sound only. Choose a separate sound in each direction. At ±5, going from 13 to 16 to 18 plays a single rising tone. Both sounds start off.

### Sign-in, settings and updates

- Choose **Read and write** or **Read only** when linking. The read-only choice stays selected until you opt in to posting. Existing Twitch permissions stay in place.
- Choose **Save now** or turn on automatic saving in **Settings → Profiles**. On a new installation no settings file is created until you choose. Existing settings load, with automatic saving off until you enable it. INI profiles now include the reply layout and new audio choices. Older profiles still load.
- **Settings → Capture & startup** explains OBS sources and how to start with the settings window hidden. ReplyHUD adds no Windows startup entry. **Allow capture** applies only until you quit. Every launch starts with protection on, including after an upgrade.
- Look for the new reply-arrow icon and a versioned filename. **About → Updates** can download and start a verified newer build on request. The old file remains alongside it. If the Twitch session is still valid, you can continue on the same Windows account without another sign-in.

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
