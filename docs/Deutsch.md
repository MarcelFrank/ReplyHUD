# ![ReplyHUD – In-Game Chat Overlay mit Beispielchat und Zuschauerzahl](Showcase.jpg)

**Lies deinen Twitch-Chat und behalte die Zuschauerzahl im Blick, während du spielst.** Öffne das Antwortfeld per Kürzel, tippe und drücke **Enter**. ReplyHUD fordert sofort den Fokus fürs Spiel zurück.

[English](../README.md) · [Kurzanleitung](Quickstart.txt) · [Versionsverlauf](../CHANGELOG.md) · [Datenschutz und Sicherheit](../SECURITY.md)

## Download

[![Für Windows herunterladen](Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/ReplyHUD-0.5.1.exe)

**[ReplyHUD-0.5.1.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/ReplyHUD-0.5.1.exe)** · Windows x64 · 3,52 MB · kostenlos

[SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.1/SHA256SUMS.txt) · [Alle Versionen](https://github.com/MarcelFrank/ReplyHUD/releases) · [Von 0.4.1 wechseln](#updates)

Speichere die EXE in einem Ordner mit Schreibzugriff. **Die Datei ist unsigniert.** Windows SmartScreen kann eine Warnung anzeigen. [Prüfe den Download](#download-prüfen) und lass den Windows-Schutz eingeschaltet. Öffne die Datei bei Zweifeln nicht.

Starte die EXE. Fragt Windows nach .NET, installiere die **[.NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/de-de/download/dotnet/10.0)** von Microsoft und starte ReplyHUD erneut. Ein SDK brauchst du nicht.

## Deine erste Antwort

1. **Offline üben.** Wähle [Schnellantwort → Üben](Practice-de.png) und **Testfeld öffnen**. Mit **Tab** wählst du eine Beispielnachricht. Tippe deine Antwort. **Enter** bestätigt den Test lokal, **Esc** verwirft den Text. Klicke vor dem echten Einsatz auf **Übung beenden**.
2. **Kürzel festlegen.** Unter [Schnellantwort → Kürzel](QuickReply-de.png) kannst du **Strg + F6** übernehmen oder mit dem Stift eigene Tasten wählen. Anfangs ist alles unbelegt. Klicke unter [Eingabefeld](Input-de.png) in die Vorschau und passe Breite und Höhe an. Du siehst sofort, wohin das Feld ausweicht, wenn dort der Chat liegt.
3. **Konto verbinden.** Stoppe Stream und Aufnahme. Wähle bei der [Twitch-Verbindung](Setup-de.png) **Lesen und schreiben** zum Antworten oder **Nur lesen** für Chat und Zuschauerzahl. Klicke auf **Mit Twitch verbinden**. Gib bei [twitch.tv/activate](https://www.twitch.tv/activate) nur deinen eigenen Code ein. Prüfe App, Konto und Rechte.
4. **Overlay anzeigen.** Wähle unter [Overlay → Größe und Position](Placement-de.png) Bildschirm und Position. Alternativ klickst du auf **Frei platzieren** und danach auf **Fertig**. Das Antwortkürzel gilt zunächst bei sichtbarem Chat. [Speichere deine Auswahl](Profiles-de.png) unter **Einstellungen → Profile**.

![Beispiel einer direkten Antwort auf eine frühere Nachricht](Reply.png)

**Das Eingabefeld übernimmt die Tastatur.** Manche Spiele pausieren bis Enter oder Esc. Windows oder das Spiel können den Wechsel zurück verhindern. Probiere das zwischen zwei Runden aus. Deine Nachrichten sind öffentlich. Im Shared Chat können alle beteiligten Kanäle mitlesen.

> Wähle im Spiel **Fenstermodus oder randloses Vollbild**. Das visuelle Overlay unterstützt kein exklusives Vollbild. Eingeschaltete Hinweistöne und das Vorlesen funktionieren weiter.

## An deine Spiele anpassen

| Ziel | Einstellung |
| --- | --- |
| Platz fürs Spiel lassen | Unter [Overlay](Overlay-de.png) findest du [fünf Stile](Styles-de.png), ein [helles und dunkles Design](Light-de.png) und eine Emote-Vorschau. Die Empfehlung für die Nachrichtenanzahl richtet sich nach dem Platz im Chat. Neue Profile blenden Beiträge nach 60 Sekunden aus. |
| Nachrichten hören | Unter [Audio → Chat](Audio-de.png) wählst du Filter und Lautstärke für Ping und Stimme getrennt. Das Tempo reicht von 0,50× bis 2,00×. Unter [Steuerung](Shortcuts-de.png) kannst du ein Kürzel zum Pausieren des Vorlesens festlegen. |
| Zuschauerzahl verfolgen | Unter [Audio → Zuschauer](Viewers-de.png) wählst du Differenz, Pulsieren oder Leuchtrahmen. Nur für die optionalen Töne gilt die Schwelle. Bei ±5 hörst du auf dem Weg von 13 über 16 auf 18 einen Ton. Die Zahl wird etwa alle 30 Sekunden abgefragt. |
| Experimentelles Diktat testen | [Teste dein Mikrofon](https://support.microsoft.com/de-de/windows/hardware/drivers/how-to-set-up-and-test-microphones-in-windows) und [wähle Gerät und Sprache](Dictation-de.png). Drücke im leeren Feld dreimal **R**, klicke aufs Mikrofon oder lege ein Kürzel fest. Du kannst R ändern. Tippen ist zuverlässiger. Korrigiere den Text vor dem Senden mit Enter. |
| Spiel wechseln | Unter [Einstellungen → Profile](Profiles-de.png) kannst du **Jetzt speichern**, automatisches Speichern aktivieren oder eine INI exportieren. Beim ersten Start entsteht noch keine Einstellungsdatei. Das Symbol neben der Uhr öffnet die Einstellungen. Per Rechtsklick kannst du ReplyHUD beenden. |

## Vor dem Stream

Der [Aufnahmeschutz](Controls-de.png) ist bei jedem Start aktiv. **Aufnahme erlauben** gilt bis zum Beenden von ReplyHUD. OBS zeigt bei Spiel- und Fensteraufnahme meist nur das gewählte Spiel oder Fenster. Die Bildschirmaufnahme kann den ganzen Desktop erfassen. **Mach eine kurze Testaufnahme** mit Übungsantwort, Desktop-Ton und Mikrofon. Andere Aufnahmeverfahren, Browser oder Dateiauswahl können Informationen preisgeben. Verwende Windows 11 x64 oder ein kompatibles Windows 10 x64 mit [Aufnahmeschutz](https://learn.microsoft.com/de-de/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) ab Version 2004.

Du meldest dich bei Twitch an. ReplyHUD verschlüsselt die Sitzung für dein Windows-Konto und führt kein Chatprotokoll. Ein Entwicklerkonto brauchst du nicht. Die Twitch-Registrierung ist keine Sicherheitsprüfung der EXE. [Berechtigungen prüfen oder widerrufen](../SECURITY.md#what-you-authorize)

## Updates

**Du nutzt 0.4.1?** Beende ReplyHUD über das Symbol neben der Uhr, behalte die alte Datei und starte direkt 0.5.1. Im selben Windows-Konto bleiben deine gespeicherten Einstellungen und eine gültige Twitch-Freigabe erhalten. Verbinde Twitch erneut, wenn die Freigabe erlischt, du sie widerrufst oder andere Rechte möchtest.

Ab 0.5.1 suchst du unter [Über → Updates](Updates-de.png) selbst nach einer neuen Version. Mit **Laden und starten** prüft ReplyHUD Größe und SHA-256 anhand der GitHub-Angaben, übergibt die Datei zur Prüfung an Windows und startet die neue EXE im selben Ordner. Die bisherige Datei bleibt als Reserve. Passe deine Desktop-Verknüpfungen an.

## Download prüfen

Öffne PowerShell im Downloadordner und führe `Get-FileHash .\ReplyHUD-0.5.1.exe -Algorithm SHA256` aus. Vergleiche alle 64 Zeichen mit der Prüfsumme oben. Der Vergleich prüft den Dateiinhalt. Die Identität des Herausgebers lässt sich damit allein nicht bestätigen. Bei `dotnet --list-runtimes` erkennst du die passende Version an `Microsoft.WindowsDesktop.App 10.0.` mit anschließender Versionsnummer im x64-Ordner.

**[Freeware-Lizenz](../LICENSE)** · Kostenlos für private und monetarisierte Streams. Teile den offiziellen Downloadlink. Weiterverkauf, Weitergabe und erneutes Hochladen sind ausgeschlossen. Nutzung auf eigene Gefahr. Die automatisch erzeugten GitHub-Archive enthalten Anleitungen und Bilder. Der Quellcode der App bleibt privat.

Ein unabhängiges Projekt ohne Verbindung zu Twitch Interactive, Inc.
