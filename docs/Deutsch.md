# ![ReplyHUD – In-Game Chat Overlay mit Beispielchat und Zuschauerzahl](Showcase.jpg)

**Lies deinen Twitch-Chat und behalte die Zuschauerzahl im Blick.** Öffne per Tastenkürzel das Antwortfeld, tippe oder diktiere deinen Text und drücke **Enter**. ReplyHUD fordert sofort den Fokus fürs Spiel zurück.

[English](../README.md) · [Interaktive Tour](https://marcelfrank.de/replyhud/de/) · [Kurzanleitung](Quickstart.txt) · [Versionsverlauf](../CHANGELOG.md) · [Datenschutz](../SECURITY.md)

## Download

[![Für Windows herunterladen](Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/ReplyHUD.exe)

**[ReplyHUD.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/ReplyHUD.exe) · v0.4.1 · Windows x64 · kostenlos**

[SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.1/SHA256SUMS.txt) · [Alle Versionen](https://github.com/MarcelFrank/ReplyHUD/releases)

Lade die EXE herunter. Öffnet sie sich, kannst du loslegen. Fragt Windows nach .NET, installiere die **[.NET Desktop Runtime 10.0.x für Windows x64](https://dotnet.microsoft.com/de-de/download/dotnet/10.0)** von Microsoft und starte ReplyHUD erneut. Ein SDK brauchst du nicht.

Die EXE ist **nicht signiert**. SmartScreen kann eine Warnung anzeigen. Prüfe die Herkunft und [vergleiche die Prüfsumme](#download-prüfen). Lass den Windows-Schutz eingeschaltet. Öffne die Datei im Zweifel nicht.

## Die erste Runde

1. **Demo ausprobieren.** Wähle unten links **Deutsch**, dann **Overlay anzeigen** und **Positionieren**. Verschiebe das Fenster oder ziehe es größer. Nach **Fertig** erreichen deine Klicks wieder das Spiel.
2. **Eigenen Kanal verbinden.** Pausiere Stream und Aufnahme. Wähle unter [Konto verbinden](Setup-de.png) **Nur lesen** oder zum Antworten **Lesen und schreiben**. Starte die Verbindung, gib deinen eigenen Code auf [twitch.tv/activate](https://www.twitch.tv/activate) ein und prüfe Konto, App und Rechte. Du brauchst kein Entwicklerkonto.
3. **Taste festlegen.** Unter [Steuerung → Schnellantwort](QuickReply-de.png) entscheidest du, welche Taste das Eingabefeld öffnet. **Strg + F6** ist ein Vorschlag. Alle Kürzel sind anfangs frei. Probiere sie vor dem Stream im Spiel aus.

> **Wähle im Spiel randloses Vollbild oder Fenstermodus.** Im exklusiven Vollbild wird das Overlay nicht unterstützt. Ping und Vorlesen funktionieren weiter, wenn sie aktiviert sind.

![Antwortfeld mit einer Beispielnachricht](Reply.png)

**Mitten im Spiel antworten.** Drücke dein Kürzel und tippe. Zum [Diktieren](Dictation-de.png) wählst du zuerst Mikrofon und lokale Windows-Spracherkennung. Drücke im leeren Feld dreimal **R** oder klicke aufs Mikrofon. **Tab** wechselt zwischen Antworten auf einzelne Nachrichten und einer neuen Nachricht. Prüfe den Text. **Enter** sendet, **Esc** verwirft ihn. Das Feld übernimmt kurz den Fokus. Windows oder das Spiel können die Rückkehr verhindern. Nachrichten sind öffentlich, im Shared Chat auch in den beteiligten Kanälen.

## Dein Overlay

| Wunsch | Einstellung |
| --- | --- |
| Die Minikarte freihalten | [Position und Größe](Overlay-de.png) frei wählen. Die Chat-Deckkraft betrifft alles, der Hintergrund nur die Fläche hinter dem Text. [Drei Stile](Styles-de.png) gibt es in Dunkel und [Hell](Light-de.png). |
| Nur Wichtiges hören | Unter [Audio → Chat](Audio-de.png) stellst du Filter und Lautstärke für Ping und Stimme getrennt ein. Erwähnungen schließen Antworten auf dich ein. Das Vorlesen lässt sich [per Kürzel umschalten](Shortcuts-de.png). |
| Änderungen der Zuschauerzahl bemerken | Unter [Audio → Zuschauer](Viewers-de.png) wählst du die Schwelle und je einen Ton für Anstieg und Rückgang. Bei ±5 zählt auch der Weg von 13 über 15 auf 18. Twitch liefert etwa alle 30 Sekunden einen Gesamtwert. |
| Spiel wechseln | ReplyHUD speichert Änderungen automatisch. Unter [Profile](Profiles-de.png) kannst du INI-Dateien sichern und vor dem Laden prüfen. Über das Symbol neben der Uhr holst du das Overlay zurück oder beendest die App. |

## Vor dem Stream

Der [Aufnahmeschutz](Controls-de.png) ist anfangs aktiv. OBS erfasst bei Spiel- oder Fensteraufnahme meist nur das Spiel. Bei der Bildschirmaufnahme kann der ganze Desktop sichtbar sein. **Prüfe deine Szene in einer Testaufnahme**, inklusive Textentwurf und Ton. Andere Aufnahmeverfahren, Browser, Mikrofon und Desktop-Audio bleiben mögliche Risiken. Nutze Windows 11 oder ein kompatibles Windows 10 mit [Aufnahmeschutz](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) ab Version 2004.

Du meldest dich direkt bei Twitch an. ReplyHUD verschlüsselt die gespeicherte Sitzung für dein Windows-Konto und führt kein Chatprotokoll. [Zugriff und Widerruf](../SECURITY.md#what-you-authorize). Die Registrierung bei Twitch ist keine Sicherheitsprüfung der EXE.

## Download prüfen

Öffne PowerShell im Downloadordner und führe `Get-FileHash .\ReplyHUD.exe -Algorithm SHA256` aus. Vergleiche den vollständigen Wert mit der Prüfsumme oben. Der Vergleich prüft die Datei. Die Identität des Herausgebers lässt sich damit allein nicht bestätigen. Bei `dotnet --list-runtimes` erkennst du die passende Desktop Runtime an `Microsoft.WindowsDesktop.App 10.0.` mit Versionsnummer im x64-Ordner.

Unter [Über](About-de.png) prüfst du GitHub auf Wunsch auf Updates. Zum Aktualisieren beendest du ReplyHUD über das Symbol neben der Uhr und ersetzt die EXE. Die automatisch erzeugten Quellarchive auf GitHub enthalten nur öffentliche Dokumentation und Bilder.

**[Freeware-Lizenz](../LICENSE)** · Auch für monetarisierte Streams kostenlos. Teile den offiziellen Link. Der Quellcode bleibt privat. Weiterverkauf, Weitergabe und erneutes Hochladen sind nicht gestattet. Nutzung auf eigene Gefahr. Unabhängiges Projekt ohne Verbindung zu Twitch.
