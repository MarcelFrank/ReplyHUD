# ReplyHUD · In-Game Chat Overlay

Lies **Twitch-Chat** und **Zuschauerzahl** im Spiel, auch wenn du nur einen Monitor hast. Drücke dein Kürzel, tippe die Antwort und bestätige mit **Enter**. ReplyHUD fordert den Fokus fürs Spiel zurück, bevor es die Nachricht an Twitch sendet.

## Download

[![ReplyHUD für Windows x64 herunterladen](Download.svg)](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)

**[ReplyHUD-0.5.3.exe herunterladen](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)** · Windows x64 · 3,55 MB · Portable · Kostenlos, auch für monetarisierte Streams

[English](../README.md) · [SHA-256](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/SHA256SUMS.txt) · [Was ist neu?](../CHANGELOG.md) · [Alle Versionen](https://github.com/MarcelFrank/ReplyHUD/releases) · [Datenschutz](../SECURITY.md)

Speichere die EXE in einem Ordner mit Schreibzugriff und öffne sie. **ReplyHUD braucht keine Installation.** Fragt Windows nach .NET, installiere die **[.NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/de-de/download/dotnet/10.0)** von Microsoft und starte die EXE erneut. Die Datei ist unsigniert. Falls SmartScreen dich warnt, [prüfe den Download](#download-prüfen) und lass den Windows-Schutz eingeschaltet.

![Chat-Overlay mit Beispielnachrichten, Emotes und Zuschauerzahl über einer Spielszene](Overlay-de.png)

**Neu in 0.5.3** · Der Chat zeichnet sichtbare Zeilen seltener neu. Die Zuschauerabfrage hält Twitch-Wartezeiten ein. Änderungen bei stummgeschaltetem Ton lösen später kein Signal mehr aus. [Alle Änderungen](../CHANGELOG.md#053)

## Deine erste Antwort

1. **Lokal testen.** Wähle **Schnellantwort → Üben → Testfeld öffnen**. Wähle mit **Tab** eine Beispielnachricht aus, tippe eine Antwort und bestätige mit **Enter**. **Esc** bricht ab. Dafür brauchst du kein Twitch-Konto.
2. **Kürzel festlegen.** Anfangs ist alles unbelegt. Übernimm unter **Schnellantwort → Kürzel** den Vorschlag **Strg + F6**, falls er frei ist, oder wähle über den Stift deine eigenen Tasten. Beende die Übung, bevor du im Kanal antwortest.
3. **Vor dem Stream verbinden.** Wähle unter [Verbindung](Setup-de.png) **Lesen und schreiben** für Antworten oder **Nur lesen** für Chat und Zuschauerzahl. Klicke auf **Mit Twitch verbinden**. Gib deinen eigenen Code auf [twitch.tv/activate](https://www.twitch.tv/activate) ein. Prüfe App, Rechte und Konto. Halte den Code aus dem Stream.
4. **Chat einblenden.** Wähle unter [Chat-Overlay → Größe und Position](Placement-de.png) deinen Bildschirm und den Platz für den Chat. Klicke auf **Overlay anzeigen**. Dein Antwortkürzel gilt zunächst nur bei sichtbarem Overlay.

> **Schau vor Enter auf die Überschrift.** „Lokaler Test“ bleibt auf dem PC. Im Feld „Öffentlicher Chat“ postet Enter im Twitch-Kanal, **auch wenn du gerade nicht streamst**. Im Shared Chat können andere beteiligte Kanäle mitlesen. Eine Testnachricht im Chat-Overlay schaltet das normale Antwortkürzel nicht auf Üben um.

![Beispiel für eine öffentliche Antwort auf eine ausgewählte Nachricht](Reply.png)

Stelle im Spiel **Fenster oder randloses Vollbild** ein. Exklusives Vollbild unterstützt das sichtbare Overlay nicht. Ping und Vorlesen funktionieren weiter. Das Antwortfeld übernimmt die Tastatur. Manche Spiele pausieren bis Enter oder Esc. Windows kann den Fokuswechsel zurück ins Spiel blockieren. Teste das am besten zwischen zwei Runden.

## So sieht ReplyHUD aus

Die Bilder zeigen Beispieldaten. Die App spricht Deutsch, Englisch, Spanisch, Französisch und Italienisch.

### Antwortfeld platzieren

Klicke unter **Schnellantwort → Eingabefeld** auf eine von neun Positionen und stelle Breite und Höhe ein. Ist der Platz schon vom Chat belegt, siehst du in der Vorschau, wohin das Feld ausweicht. **Feld testen** öffnet einen lokalen Test.

![Vorschau mit Position, Breite und Höhe des Eingabefelds neben dem Chat](Input-de.png)

### Zuschauerzahl im Blick behalten

Unter **Audio → Zuschauer** stellst du die Abfrage ein. Voreingestellt sind **10 Sekunden**. Du kannst auch 15, 30 oder 60 Sekunden wählen. [Twitch kann Änderungen verzögert melden](https://help.twitch.tv/s/article/understanding-viewer-count-vs-users-in-chat?language=de). Der Zähler zeigt keine einzelnen Personen. Differenz, Pulsieren oder Leuchtrahmen zeigen Änderungen an. Die Schwelle gilt nur für Töne. Bei ±5 hörst du auf dem Weg von 13 über 16 auf 18 einen Ton, wenn er eingeschaltet ist.

![Zuschauerintervall, Vorschau der Effekte und getrennte Töne bei steigender und sinkender Zahl](Viewers-de.png)

### Chat lesen und hören

Wähle im **Chat-Overlay** einen von [fünf Stilen](Styles-de.png), Schriftgröße, Deckkraft und Nachrichtenlimit. Standardmäßig bleiben Zeilen 60 Sekunden sichtbar. [Audio → Chat](Audio-de.png) regelt Ping und Windows-Stimme getrennt. Das Tempo reicht von 0,50× bis 2,00×. Unter [Steuerung](Shortcuts-de.png) kannst du ein Kürzel zum Ein- und Ausschalten des Vorlesens belegen.

![Helles Design mit Chat im Messenger-Stil](Light-de.png)

**[Diktat ist experimentell](Dictation-de.png).** Windows versteht oft schon kurze Sätze falsch. Tippen ist zuverlässiger. [Teste das Mikrofon](https://support.microsoft.com/de-de/windows/hardware/drivers/how-to-set-up-and-test-microphones-in-windows), wähle die Sprache und probiere einzelne Wörter. Drücke im leeren Antwortfeld dreimal **R**, klicke aufs Mikrofon oder lege ein Kürzel fest. Den Buchstaben kannst du ändern. Prüfe den Text, bevor du Enter drückst.

## Einstellungen speichern

Klicke oben auf den Speicherhinweis oder öffne [Einstellungen → Profile](Profiles-de.png). Du entscheidest, ob du einmalig oder automatisch speicherst. Beim ersten Start entsteht keine Einstellungsdatei. Gespeicherte Einstellungen liegen unter `%LOCALAPPDATA%\ReplyHUD\settings.json`. Für verschiedene Spiele kannst du eigene INI-Profile exportieren. Alte Profile funktionieren weiter. Exportiere sie erneut, wenn auch neue Optionen wie das Zuschauerintervall enthalten sein sollen.

## Vor dem Stream

- Der [Aufnahmeschutz](Controls-de.png) ist bei jedem Start aktiv. **Aufnahme erlauben** gilt bis zum Beenden. OBS zeigt bei Spiel- und Fensteraufnahme meist nur das gewählte Spiel oder Fenster. Die Bildschirmaufnahme kann den ganzen Desktop erfassen. **Mach eine kurze Testaufnahme** mit Übungsantwort, Desktop-Ton und Mikrofon. Eine Capture-Karte, der Browser oder die Dateiauswahl können Informationen preisgeben.
- Verwende Windows 11 x64 oder ein kompatibles Windows 10 x64 mit [Aufnahmeschutz](https://learn.microsoft.com/de-de/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) ab Version 2004. Du meldest dich direkt bei Twitch an. ReplyHUD verschlüsselt die Sitzung für dein Windows-Konto und speichert keinen Chatverlauf. Du brauchst kein Entwicklerkonto. Die Registrierung bei Twitch ist keine Sicherheitsprüfung der EXE. [Rechte prüfen oder Zugriff widerrufen](../SECURITY.md#what-you-authorize).

## Updates

**Du nutzt 0.5.2?** Deine INI-Profile funktionieren weiter. Gespeicherte Einstellungen und eine gültige Twitch-Freigabe bleiben im selben Windows-Konto normalerweise erhalten.

Ab 0.5.1 wählst du **Über → Updates → Nach Updates suchen**. Erst mit **Laden und starten** lädt ReplyHUD die neue EXE, prüft Dateigröße und SHA-256 anhand der GitHub-Angaben, übergibt die Datei an Windows zur Prüfung und startet sie im selben Ordner. Die alte Datei bleibt erhalten. Passe deine Desktop-Verknüpfungen an.

![Über und Updates mit aktueller Version und der Schaltfläche für die manuelle Suche](Updates-de.png)

**Manueller Wechsel oder noch 0.4.1?** Klicke mit der rechten Maustaste auf das ReplyHUD-Symbol neben der Windows-Uhr und wähle **Beenden**. Das × blendet nur die Einstellungen aus. Öffne die neue EXE oder klicke auf **Erneut versuchen**, falls der Hinweis schon offen ist.

Seit 0.5.2 benennt die App den alten Datenordner `InGameChatOverlay` in `ReplyHUD` um, sofern das Ziel noch nicht existiert. Vorhandene Ordner werden nie zusammengeführt. Versionen bis 0.5.1 nutzen weiterhin den alten Pfad und können eine erneute Anmeldung verlangen. [Lokale Daten und Updates](../SECURITY.md#local-data)

## Download prüfen

Öffne PowerShell im Downloadordner und führe `Get-FileHash .\ReplyHUD-0.5.3.exe -Algorithm SHA256` aus. Vergleiche alle 64 Zeichen mit [SHA256SUMS.txt](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/SHA256SUMS.txt). Die Prüfsumme bestätigt den Dateiinhalt. Die Identität des Herausgebers lässt sich damit allein nicht bestätigen. Öffne die Datei bei Zweifeln nicht. Bei `dotnet --list-runtimes` erkennst du die passende Version an `Microsoft.WindowsDesktop.App 10.0.` mit anschließender Versionsnummer im x64-Ordner.

**[ReplyHUD 0.5.3 für Windows x64 herunterladen](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.5.3/ReplyHUD-0.5.3.exe)** · [Kurzanleitung](Quickstart.txt) · [Freeware-Lizenz](../LICENSE)

Kostenlos für private und monetarisierte Streams. Teile gern den offiziellen Link. Weiterverkauf, Weiterverbreitung und erneutes Hochladen sind nicht erlaubt. Nutzung auf eigene Gefahr. GitHubs Quellarchive enthalten die öffentlichen Anleitungen und Bilder. Der Quellcode der App bleibt privat.

Unabhängiges Projekt ohne Verbindung zu Twitch.
