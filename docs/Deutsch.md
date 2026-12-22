# ReplyHUD – In-Game Chat Overlay auf Deutsch

Die Windows-App zeigt den Chat deines eigenen Twitch-Kanals und die Zuschauerzahl in einem verschiebbaren Fenster. Die erste Position ist oben rechts. Während du spielst, gelangen Mausklicks durch das Overlay zum Spiel.

> **Das Overlay unterstützt kein exklusives Vollbild.** Wähle im Spiel **Randloses Vollbild** oder **Fenstermodus**, um Chat und Zuschauerzahl zu sehen. **Ping und Vorlesen funktionieren auch im exklusiven Vollbild**, wenn du sie unter **Audio** aktivierst.

![Deutsche Oberfläche mit Beispielchat](Overlay-de.png)

## Ausprobieren ohne Anmeldung

Verwende eine aktuelle Windows-Version. Für den Aufnahmeschutz, die Anmeldung und das Antwortfenster muss Windows [Fenster von Aufnahmen ausnehmen](https://learn.microsoft.com/de-de/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) können. Diese Funktion gibt es ab Windows 10 Version 2004.

1. Lade [ReplyHUD.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.3.2/ReplyHUD.exe) für Windows x64 herunter. Die Datei enthält die .NET-Laufzeit. Du brauchst nur diese eine Datei.
2. Öffne die geprüfte EXE. Wähle unten links **English → Deutsch**. Die App speichert die Sprache.
3. Klicke auf **Overlay anzeigen**. Ohne Anmeldung sind die Nachrichten und die 128 Zuschauer Beispiele. Über **Testnachricht** kannst du Ton und Darstellung ausprobieren.
4. In ReplyHUD legst du mit **Taskleiste freihalten** oder **Ganzer Bildschirm** fest, wo der Chat liegen darf. Jede Auswahl merkt sich die Position und Größe. Unter **Positionieren** kannst du den Rahmen verschieben und die Größe an beiden unteren Ecken ändern. **Fertig** gibt die Maus wieder für das Spiel frei.
5. Unter **Steuerung → Schnellantwort** ist anfangs kein Kürzel belegt. Klicke auf **Kürzel festlegen** und drücke die gewünschte Kombination. Oder wähle **Strg + F6 nutzen**. Bei sichtbarem Overlay kannst du damit die Eingabe ausprobieren. Deine Demoantwort bleibt lokal.

Die Vorschauversion ist unsigniert. [Microsoft Defender SmartScreen](https://learn.microsoft.com/de-de/windows/apps/package-and-deploy/smartscreen-reputation) kann vor einer unbekannten App warnen. Lass bei Zweifeln die Datei geschlossen. Vergleiche die SHA-256-Prüfsumme mit dem Eintrag für deine Datei in [SHA256SUMS.txt](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.3.2/SHA256SUMS.txt). Eine Prüfsumme allein bestätigt keine Herausgeberidentität. Du brauchst weder Administratorrechte noch eine Ausnahme im Virenschutz.

<details>
<summary>Kleinere Datei für Rechner mit installierter .NET-Laufzeit</summary>

Wenn bereits die [x64 Desktop Runtime für .NET 10](https://dotnet.microsoft.com/de-de/download/dotnet/10.0) installiert ist, kannst du [ReplyHUD-Slim.exe](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.3.2/ReplyHUD-Slim.exe) verwenden. Beide Ausgaben haben dieselben Funktionen und nutzen dieselben Einstellungen. Die automatisch erzeugten Quellarchive bei GitHub enthalten nur die öffentliche Dokumentation.

</details>

Unter **Über** findest du die installierte Version, die Architektur, WPF, die verwendete .NET-Laufzeit sowie die Reiter **Änderungen** und **Lizenz**. Unter **Lizenz** kannst du die integrierten .NET-Hinweise als Textdatei speichern. Nur ein Klick auf **Nach Updates suchen** fragt die neueste stabile Version bei GitHub ab. Die App lädt kein Update automatisch herunter. **Releases öffnen** öffnet die feste Projektadresse im Browser. Beende eine ältere Version über **Steuerung** oder im Infobereich, bevor du eine neue EXE startest.

<details>
<summary>Wo sehe ich die Version und die Lizenz?</summary>

![Über mit Version, Update-Suche, Datenschutzhinweis und Lizenz](About-de.png)

</details>

## Deinen Twitch-Kanal verknüpfen

**Du entscheidest, was die App darf.** Die App nutzt die [offiziellen Twitch-Schnittstellen](https://dev.twitch.tv/docs/chat/). Du meldest dich direkt bei Twitch an. Dein PC ruft Chat und Zuschauerzahl selbst ab. Der Herausgeber betreibt keinen Anmeldeserver und erhält von der App weder deine Zugangstokens noch eine Kopie deines Chats. Die Registrierung bei Twitch ist kein Prüfsiegel für die EXE.

1. Stoppe Stream und Aufnahme. Wähle **Konto verbinden**. Beide Downloads enthalten die öffentliche Client-ID von ReplyHUD. Du brauchst keine eigene Entwicklerregistrierung.
2. Zum Mitlesen reicht die Vorgabe `user:read:chat`. Für die [Zuschauerzahl](https://dev.twitch.tv/docs/api/reference/streams#get-streams) ist keine weitere Freigabe nötig. Nur wenn du **Schreiben per Tastenkürzel erlauben** aktivierst, fragt die App zusätzlich `user:write:chat` an. Damit kann sie in deinem Namen öffentlich schreiben.
3. Klicke auf **Mit Twitch verbinden**. Öffne [twitch.tv/activate](https://www.twitch.tv/activate) möglichst auf deinem Handy. Klicke in der App auf **15 s anzeigen**. Gib nur den Code aus deiner eigenen App auf Twitch ein. Prüfe vor dem Bestätigen, ob Twitch **ReplyHUD**, dein Konto und die gewählten Rechte anzeigt. Gib den Code niemals weiter.

<details>
<summary>Erweitert · eigene Client-ID verwenden</summary>

Eine eigene Client-ID aus einer früheren Version bleibt erhalten. Um die Registrierung zu wechseln, trenne zuerst die Verbindung. Wähle **Erweitert** für eine eigene ID oder **Erweitert → ReplyHUD verwenden** für die mitgelieferte ID. Nach der erfolgreichen Verknüpfung speichert die App die neue Auswahl.

1. Melde dich auf der [Twitch-Entwicklerseite](https://dev.twitch.tv/console/apps) an. Bestätige deine E-Mail-Adresse und aktiviere die Zwei-Faktor-Anmeldung, falls das noch fehlt.
2. Registriere eine Anwendung mit einem eindeutigen Namen, etwa `ReplyHUD` gefolgt von deinem Kanalnamen. Lass das Wort „Twitch“ weg. Diesen Namen siehst du später bei der Freigabe.
3. Trage unter **OAuth Redirect URLs** den Wert `http://localhost:3000` ein und klicke auf **Hinzufügen**. Wähle eine passende Kategorie und den Client-Typ **Öffentlich**. Klicke auf **Erstellen**.
4. Öffne **Verwalten** und kopiere ausschließlich die **Client-ID** in die App. Passwörter, Client Secrets, Gerätecodes und Tokens gehören weder in dieses Feld noch in einen Fehlerbericht.

**Warum localhost?** [Twitch nennt diese Adresse als Beispiel](https://dev.twitch.tv/docs/api/get-started/). `localhost` bezeichnet den jeweiligen Rechner. Bei der [Anmeldung per Gerätecode](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/#device-code-grant-flow) fragt die App Twitch direkt nach der Freigabe. Die Weiterleitung bleibt ungenutzt. Du brauchst keinen Server und musst keinen Port freigeben.

</details>

**Wer kann auf mein Konto zugreifen?** Die öffentliche Client-ID kennzeichnet die Registrierung. Sie allein gewährt keinen Zugriff. Auch bei einer gemeinsamen ID erteilt jeder Nutzer seine eigene Freigabe. Twitch ordnet sie dem Konto, der Anwendung und den erlaubten Aktionen zu. [Sperrt Twitch eine Registrierung](https://dev.twitch.tv/docs/authentication/validate-tokens/), können die Live-Funktionen für alle Nutzer dieser ID ausfallen. Die Demo funktioniert weiterhin.

Du kannst deine [Freigabe jederzeit widerrufen](#abmelden). Für einen Wechsel der Schreibrechte trennst du die Verbindung und verknüpfst dein Konto mit der gewünschten Option neu.

## Im Spiel

<details>
<summary>Wo stelle ich das Antwortkürzel und den Aufnahmeschutz ein?</summary>

![Aufnahme und Start mit eingeschaltetem Aufnahmeschutz](Controls-de.png)

![Schnellantwort mit unbelegtem Kürzel](QuickReply-de.png)

![Kürzel für das Overlay](Shortcuts-de.png)

</details>

| Strg + Umschalt | Funktion |
| --- | --- |
| **F7** | Einstellungen öffnen |
| **F8** | Overlay zeigen oder verbergen |
| **F9** | Positionieren oder wieder sperren |
| **F10** | Auf dem Hauptbildschirm zentrieren und sperren |
| **F11** | Ton und Sprachausgabe stummschalten oder wieder einschalten |

Das Antwortkürzel gilt systemweit. Es wird in der Grundeinstellung frei, sobald du das Overlay ausblendest. Auch bei einer reinen Leseverbindung bleibt es frei. Die App erkennt bereits registrierte Windows-Kürzel. Tastenzuordnungen innerhalb eines Spiels oder Browsers kann sie nicht vollständig erkennen.

| Vorschlag | Möglicher Konflikt |
| --- | --- |
| **Strg + F6** | Vorschlag in der App. In [Excel](https://support.microsoft.com/de-de/accessibility/excel/keyboard-shortcuts-in-excel) wechselt die Kombination zwischen zwei Fenstern. Probiere sie in der lokalen Demo aus. |
| **Strg + Enter** | [Gmail](https://support.google.com/mail/answer/6594?hl=de) sendet eine E-Mail, [Edge](https://support.microsoft.com/de-de/edge/keyboard-shortcuts-in-microsoft-edge) vervollständigt eine Adresse. In [Path of Exile 2](https://www.poe2wiki.net/wiki/Chat_command) öffnet sich der Flüsterchat. |
| **Strg + Umschalt + Enter** | In [PowerToys Run](https://learn.microsoft.com/de-de/windows/powertoys/run) startet ein Programm als Administrator. In [Path of Exile 2](https://www.poe2wiki.net/wiki/Chat_command) öffnet sich der Gruppenchat. |

Öffne das Eingabefeld mit deinem Kürzel oder über **Verbindung → Schreiben**. Beim Schreiben wählt **Tab** eine der letzten eingehenden Nachrichten als Antwortziel oder wechselt zurück zur neuen Nachricht. **Enter** sendet einmal, **Esc** und ein Wechsel zu einer anderen Anwendung verwerfen den Entwurf. Das Eingabefeld übernimmt kurz den Tastaturfokus. Die App versucht, ihn sofort ans vorherige Spiel zurückzugeben. Ein Spiel kann dabei pausieren, und Windows kann einen Fokuswechsel ablehnen.

**Beiträge sind öffentlich.** Bei [Shared Chat](https://dev.twitch.tv/docs/api/reference/chat/#send-chat-message) erscheint die Nachricht in allen teilnehmenden Kanälen. Auch eine direkte Antwort mit Tab ist dort sichtbar. Bei unklarer Zustellung schau vor einem zweiten Sendeversuch im Chat nach.

Unter **Steuerung → Overlay-Kürzel** kannst du die fünf Kürzel für F7 bis F11 auf Strg + Alt umstellen oder alle globalen Kürzel abschalten. Das × verbirgt die Einstellungen. Klicke auf das Symbol neben der Uhr oder öffne die EXE erneut. Ein Rechtsklick auf das Symbol zeigt rechts die aktuellen Kürzel und den Befehl **Beenden**. Unter **Steuerung → Aufnahme & Start** kannst du bei verbundenem Konto die Einstellungen beim App-Start ausblenden. Der Windows-Autostart bleibt unverändert.

## Bei ruhigem Chat und Raids

Die Voreinstellung zeigt bis zu sechs Nachrichten. Jede Nachricht verschwindet nach 45 Sekunden. Die Zuschauerzahl bleibt sichtbar. Bei wenigen Nachrichten kannst du **Ausblenden nach** auf **Nie** stellen. Möchtest du nach einem Raid mehr Zeilen sehen, erhöhe **Nachrichten** und ziehe das Fenster höher. Bei langen Texten passen unter Umständen weniger Nachrichten hinein.

Twitch schickt Nachrichten direkt über eine bestehende Verbindung. Bei leerem Posteingang läuft keine wiederholte Chatabfrage. Neue Nachrichten sammelt die App zunächst etwa 95 Millisekunden lang. Bei vielen Nachrichten hintereinander bündelt die App die Anzeige auf ungefähr vier Aktualisierungen pro Sekunde. Beim Absenden mit **Enter** fordert die App sofort den Fokus für das Spiel an, bevor sie die Nachricht an Twitch schickt.

Für einen FPS-Vergleich wiederholst du denselben Benchmark im Spiel mit identischen Einstellungen, einmal mit vollständig beendeter App und einmal mit eingeblendetem Chat. Vergleiche neben dem Durchschnitt auch die langsamsten Bilder.

## Wenn du streamst

**Overlay in Bildschirmaufnahmen ausblenden** ist unter **Steuerung → Aufnahme & Start** anfangs aktiv. Die [OBS-Spielaufnahme](https://obsproject.com/kb/game-capture-source) und die [Fensteraufnahme](https://obsproject.com/kb/window-capture-sources) zeigen meist nur das gewählte Spiel. Bei der Bildschirmaufnahme kann der ganze Desktop sichtbar sein. Windows soll das Overlay aus kompatiblen Aufnahmen ausblenden. Erst wenn du den Schalter ausschaltest und **Aufnahme erlauben** bestätigst, gibst du Chat und Zuschauerzahl für Aufnahmen frei. Die App speichert diese Wahl.

**Das Einstellungsfenster fehlt im Screenshot?** Das ist bei kompatiblen Aufnahmeprogrammen beabsichtigt. Für einen Fehlerbericht reichen meist die App-Version, der Name der Seite und der Wortlaut der Meldung. Lass Anmeldecodes und Kontodaten weg.

Die Einstellungen und das Eingabefeld fordern unabhängig davon Aufnahmeschutz an. Schlägt das fehl, bleiben die Kontodetails verborgen und die Eingabe gesperrt. Prüfe mit einer kurzen OBS-Testaufnahme dein Bild **und** den Ton. Browser, Systemmenüs, Sprache und andere Töne können im Stream landen. Manche Aufnahmeverfahren, Kameras und Capture-Karten können auch geschützte Inhalte zeigen. Richte das Konto ohne laufende Aufnahme ein.

### Hinweiston und Vorlesen

![Getrennte Lautstärken, Filter und Auswahl der Windows-Stimme](Audio-de.png)

Unter **Audio** wählst und testest du Ton und Stimme getrennt. Wähle eine installierte Windows-Stimme, die zur Sprache deines Chats passt. Die Menüsprache bestimmt den Testsatz und Wörter wie „sagt“. Starte ReplyHUD nach der Installation einer neuen Stimme neu.

- **Nur Erwähnungen** reagiert auf @deinName und direkte Antworten an dich. **Alle Nachrichten** erfasst den gesamten eingehenden Chat. Deine eigenen Beiträge bleiben stumm.
- Für einen ruhigen Kanal mit gelegentlichen Raids kannst du einen leisen Ping für alle Beiträge wählen und nur Erwähnungen vorlesen lassen. Ton und Stimme zählen den Mindestabstand von anfangs fünf Sekunden getrennt.
- Kommen vier Nachrichten gleichzeitig an, zählt pro Filter die neueste passende. Während die Stimme spricht, überspringt sie weitere Beiträge. Es entsteht keine Warteschlange. Moderationsaktionen können das Vorlesen stoppen.
- Beim Ausblenden des Overlays laufen aktivierte Hinweise weiter. Mit **Strg + Umschalt + F11** schaltest du beides stumm. OBS kann über Desktop-Audio auch den Ton und die Stimme übertragen.

## Wenn der Chat verschwindet

- **Fenster weg** – Drücke Strg + Umschalt + F10. Prüfe unter **Steuerung**, ob ein Kürzel belegt ist oder Windows den Aufnahmeschutz abgelehnt hat. Bei einer gespeicherten Anmeldung mit fehlenden oder beschädigten Einstellungen bleibt das Overlay vorsichtshalber verborgen. Prüfe die Option vor dem Einblenden.
- **Nur im Spiel unsichtbar** – Das Overlay unterstützt kein exklusives Vollbild. Wähle im Spiel „Randloses Vollbild“ oder „Fenstermodus“. Ping und Vorlesen funktionieren auch im exklusiven Vollbild. Manche Spiele zeigen „Vollbild“ an, obwohl die [Windows-Vollbildoptimierung](https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/) sie intern in einem randlosen Fenster ausführt. Dann kann das Overlay sichtbar sein.
- **Keine neuen Zeilen** – Probiere **Testnachricht** aus. Unter **Verbindung** siehst du das letzte Lebenszeichen und die letzte Zuschauerabfrage. **Offline** bezieht sich auf den Stream. Eine Null ist ein gemeldeter Livewert. Ein Strich steht für einen fehlgeschlagenen Abruf.
- **Nur ältere Zeilen verschwinden** – Stelle **Ausblenden nach** ganz nach links auf **Nie**. Die Höchstzahl sichtbarer Nachrichten gilt weiterhin. Die Zuschauerzahl bleibt bei ruhigem Chat stehen.

## Abmelden

1. **Bei Twitch** kannst du die Freigabe auch ohne die App widerrufen. Öffne [Einstellungen → Verbindungen](https://www.twitch.tv/settings/connections). Suche unter **Andere Verbindungen** den Namen, den du bestätigt hast, und klicke auf **Trennen**. Das kann auch weitere Anmeldungen desselben Kontos für diese App beenden.
2. **Auf jedem PC** entfernt **Verbindung → Twitch trennen** die lokale Anmeldung und versucht, den Zugangstoken bei Twitch zu widerrufen. Warst du dabei offline, prüfe die Verbindung anschließend bei Twitch.

Das Löschen der EXE allein lässt die Freigabe und lokale Daten bestehen. In `%LOCALAPPDATA%\InGameChatOverlay` liegen die Einstellungen, die öffentliche Client-ID und die für dein Windows-Konto verschlüsselte Sitzung. Programme, die unter demselben Konto laufen, können die Sitzung unter Umständen entschlüsseln. Die App speichert keinen Chatverlauf auf der Festplatte.

## Nutzung

Die App ist kostenlos, auch auf monetarisierten Streams und in Videos. Teile bitte den offiziellen Download-Link. Weiterverkauf, Weiterverteilung und erneutes Hochladen der App sind nicht freigegeben. Der Quellcode bleibt privat. Nutzung auf eigene Gefahr im Rahmen des geltenden Rechts.

[Änderungen](../CHANGELOG.md) · [Daten und Sicherheit](../SECURITY.md) · [Lizenz](../LICENSE)
