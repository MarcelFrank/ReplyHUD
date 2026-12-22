# ReplyHUD – In-Game Chat Overlay auf Deutsch

Die Windows-App zeigt den Chat deines eigenen Twitch-Kanals und die Zuschauerzahl in einem verschiebbaren Fenster. Die erste Position ist oben rechts. Während du spielst, gelangen Mausklicks durch das Overlay zum Spiel.

> **Das Overlay unterstützt kein exklusives Vollbild.** Wähle im Spiel **Randloses Vollbild** oder **Fenstermodus**, um Chat und Zuschauerzahl zu sehen. **Ping und Vorlesen funktionieren auch im exklusiven Vollbild**, wenn du sie unter **Audio** aktivierst.

[**ReplyHUD.exe herunterladen**](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.0/ReplyHUD.exe) · Windows x64 · v0.4.0 · ca. 3 MB

**Voraussetzung ist die [Microsoft .NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/de-de/download/dotnet/10.0).** Öffnet sich ReplyHUD, hast du alles, was du brauchst. Fragt Windows nach .NET, wähle bei Microsoft **.NET Desktop Runtime 10.0.x → Windows → x64**. Installiere die Laufzeit und öffne ReplyHUD erneut.

<details>
<summary>Kann ich vorher prüfen, ob .NET installiert ist?</summary>

Öffne **Einstellungen → Apps → Installierte Apps** und suche nach `Windows Desktop Runtime`. Unter Windows 10 heißt die Liste **Apps & Features**. Achte auf **10.0.x (x64)**, zum Beispiel **10.0.16 (x64)**. Die einfache .NET Runtime allein reicht für die grafische Oberfläche nicht aus.

Alternativ zeigt [`dotnet --list-runtimes`](https://learn.microsoft.com/de-de/dotnet/core/install/how-to-detect-installed-versions) im Terminal die installierten Laufzeiten. Suche auf einem x64-PC nach `Microsoft.WindowsDesktop.App 10.0.` mit einer Versionsnummer dahinter und dem Pfad `C:\Program Files\dotnet`. Für ReplyHUD brauchst du kein Entwicklerpaket (SDK).

</details>

![Deutsche Oberfläche mit Beispielchat und Emotes](Overlay-de.png)

## Ausprobieren ohne Anmeldung

Verwende eine aktuelle Windows-Version. Für den Aufnahmeschutz, die Anmeldung und das Antwortfenster muss Windows [Fenster von Aufnahmen ausnehmen](https://learn.microsoft.com/de-de/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) können. Diese Funktion gibt es ab Windows 10 Version 2004.

1. Speichere **ReplyHUD.exe** dort, wo du sie behalten möchtest. Falls eine ältere Version läuft, beende sie über das Symbol neben der Uhr. Deine Einstellungen bleiben erhalten.
2. Öffne die geprüfte EXE. Wähle unten links **English → Deutsch**. Die App speichert die Sprache.
3. Klicke auf **Overlay anzeigen**. Ohne Anmeldung sind die Nachrichten und die 128 Zuschauer Beispiele. Über **Testnachricht** kannst du Ton und Darstellung ausprobieren. Schaltest du **Emotes** aus, erscheinen ihre Namen als Text.
4. Klicke auf **Positionieren**, verschiebe den Rahmen und ziehe an einer unteren Ecke, um die Größe zu ändern. Mit **Fertig** geht die Maus zurück ans Spiel. Soll der Chat oberhalb der Taskleiste bleiben, schalte **Chat darf die Taskleiste überdecken** aus. ReplyHUD merkt sich Größe und Position für beide Einstellungen. Die Anzeige im Spiel bleibt unverändert.
5. Unter **Steuerung → Schnellantwort** ist anfangs kein Kürzel belegt. Klicke auf **Kürzel festlegen** und drücke die gewünschte Kombination. Oder wähle **Strg + F6 nutzen**. Bei sichtbarem Overlay kannst du damit die Eingabe ausprobieren. Deine Demoantwort bleibt lokal.

Die Vorschauversion ist unsigniert. [Microsoft Defender SmartScreen](https://learn.microsoft.com/de-de/windows/apps/package-and-deploy/smartscreen-reputation) kann vor einer unbekannten App warnen. Lass bei Zweifeln die Datei geschlossen. Vergleiche die SHA-256-Prüfsumme mit dem Eintrag für deine Datei in [SHA256SUMS.txt](https://github.com/MarcelFrank/ReplyHUD/releases/download/v0.4.0/SHA256SUMS.txt). Eine Prüfsumme allein bestätigt keine Herausgeberidentität. ReplyHUD selbst braucht weder Administratorrechte noch eine Ausnahme im Virenschutz.

Unter **Über** findest du die installierte Version, die Architektur, WPF, die verwendete .NET-Laufzeit sowie die Reiter **Was ist neu?** und **Lizenz**. Unter **Lizenz** kannst du die integrierten .NET-Hinweise als Textdatei speichern. Nur ein Klick auf **Nach Updates suchen** fragt die neueste stabile Version bei GitHub ab. Die App lädt kein Update automatisch herunter. **Auf GitHub ansehen** öffnet die feste Projektadresse im Browser. Beende eine ältere Version über **Steuerung** oder im Infobereich, bevor du eine neue EXE startest.

<details>
<summary>Wo sehe ich die Version und die Lizenz?</summary>

![Über mit Version, Update-Suche, Datenschutzhinweis und Lizenz](About-de.png)

</details>

## Design und Deckkraft

Mit der **Sonne oder dem Mond neben der Sprachauswahl** wechselst du zwischen hellem und dunklem Design. Die App, das Antwortfeld und der Chat wechseln gemeinsam. Unter **Overlay → Chat-Stil** stellst du nur den eingeblendeten Chat um. **Klassisch** fasst alles in einem Fenster zusammen. **Karten** gibt jeder Nachricht eine eigene Fläche. **Akzent** markiert die Zeilen mit Farbbalken. **Konsole** zeigt den Chat in einer kompakten Schreibmaschinenschrift.

- **Hintergrund** regelt die Fläche hinter dem Text. Bei **0 %** siehst du das Spiel direkt hinter den Nachrichten. Bei **100 %** ist die Fläche deckend.
- **Gesamter Chat** regelt die Deckkraft von Text, Emotes, Zuschauerzahl und Hintergrund gemeinsam. Bei **5 %** ist der Chat nur noch schwach sichtbar. Für eine ganz deckende Anzeige stellst du beide Regler auf **100 %**. Eingabe und Positionierhilfen bleiben gut lesbar.

![Vier Chat-Stile vor derselben Spielszene](Styles-de.png)

<details>
<summary>So sieht die App im hellen Design aus</summary>

![Helle Oberfläche mit Karten und beiden Deckkraftreglern](Light-de.png)

</details>

## Deinen Twitch-Kanal verknüpfen

**Du entscheidest, was die App darf.** Die App nutzt die [offiziellen Twitch-Schnittstellen](https://dev.twitch.tv/docs/chat/). Du meldest dich direkt bei Twitch an. Dein PC ruft Chat und Zuschauerzahl selbst ab. Der Herausgeber betreibt keinen Anmeldeserver und erhält von der App weder deine Zugangstokens noch eine Kopie deines Chats. Die Registrierung bei Twitch ist kein Prüfsiegel für die EXE.

1. Stoppe Stream und Aufnahme. Wähle **Konto verbinden**. ReplyHUD enthält bereits die öffentliche Client-ID. Du brauchst keine eigene Entwicklerregistrierung.
2. Wähle **Nur lesen** für Chat und [Zuschauerzahl](https://dev.twitch.tv/docs/api/reference/streams#get-streams). Dafür reicht `user:read:chat`. Mit **Lesen und schreiben** erteilst du zusätzlich `user:write:chat` und kannst über ReplyHUD öffentlich in deinem Namen antworten.
3. Klicke auf **Mit Twitch verbinden**. Öffne [twitch.tv/activate](https://www.twitch.tv/activate) möglichst auf deinem Handy. Klicke in der App auf **Code 15 s anzeigen**. Gib nur den Code aus deiner eigenen App auf Twitch ein. Prüfe vor dem Bestätigen, ob Twitch **ReplyHUD**, dein Konto und die gewählten Rechte anzeigt. Gib den Code niemals weiter.

<details>
<summary>So sieht die Auswahl vor der Anmeldung aus</summary>

![Die Verbindung startet mit „Nur lesen“. „Lesen und schreiben“ ist freiwillig.](Setup-de.png)

</details>

<details>
<summary>Erweitert · eigene Client-ID verwenden</summary>

Eine eigene Client-ID aus einer früheren Version bleibt erhalten. Um die Registrierung zu wechseln, trenne zuerst die Verbindung. Wähle **Erweitert** für eine eigene ID oder **Erweitert → Zurück zu ReplyHUD** für die mitgelieferte ID. Nach der erfolgreichen Verknüpfung speichert die App die neue Auswahl.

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

**Alle globalen Kürzel sind anfangs frei.** Unter **Steuerung → Overlay-Kürzel** aktivierst du mit **Übernehmen** genau eine vorgeschlagene Kombination. Für eigene Tasten klickst du auf den Stift und drückst dein Wunschkürzel. **Esc** bricht ab. Ein Häkchen zeigt aktive Kürzel an. Mit **Entfernen** gibst du die Tasten wieder frei.

| Vorschlag mit Strg + Umschalt | Funktion |
| --- | --- |
| **F6** | Vorlesen ein- oder ausschalten. Der Ping bleibt unverändert. |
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

Mit **Strg + Alt** änderst du die Vorschläge. Deine bisherigen Belegungen bleiben erhalten. Über **Tastenkürzel** oben in der **Steuerung** kannst du alle gewählten Kürzel gemeinsam pausieren und wieder aktivieren. Auch während einer Pause kannst du sie bearbeiten.

Mit **×** schließt du die Einstellungen. ReplyHUD läuft weiter. Ein Klick auf das Symbol neben der Windows-Uhr öffnet die Einstellungen wieder. Per Rechtsklick siehst du die aktiven Kürzel und kannst die App **beenden**. Wenn du unter **Aufnahme & Start** die Option **Beim Start nur den Chat anzeigen** einschaltest, bleiben die Einstellungen beim nächsten Start mit verbundenem Konto geschlossen. Der Windows-Autostart bleibt unverändert.

## Eine Antwort diktieren

Probier es zuerst in der Demo. Das Diktat ist **anfangs aus** und nutzt die lokale Microsoft-Spracherkennung. Du kannst zum Beispiel die App auf Englisch bedienen und auf Deutsch sprechen.

1. Wähle unter **Steuerung → Diktat** dein Mikrofon und die Sprache, die du sprichst. Falls Windows nur eine passende Sprache anbietet, ist sie bereits ausgewählt.
2. Öffne mit deinem Kürzel die Schnellantwort. Mit **Tab** kannst du zuerst eine bestimmte Nachricht zum Antworten auswählen.
3. Drücke im leeren Feld **dreimal R** oder klicke aufs **Mikrofon**. Du kannst einen anderen Buchstaben, eine Ziffer oder **Nur Mikrofonsymbol** wählen. Hast du schon etwas getippt, fügt das Mikrofon den gesprochenen Text am Ende an.
4. Sprich einen kurzen Satz und mach eine Pause. Prüfe den erkannten Text, besonders Namen und Satzzeichen. **Enter** sendet einmal und gibt den Fokus nach Möglichkeit zurück ans Spiel. **Esc** verwirft den Entwurf. Das Diktat sendet nie automatisch.

Sobald ReplyHUD einen Satz erkannt hat und du kurz innehältst, stoppt die Aufnahme. Nach spätestens 15 Sekunden endet sie von selbst. Mit dem Quadrat stoppst du früher und behältst die bereits erkannten Sätze. Ein Fensterwechsel verwirft die Antwort. Ping und Vorlesen pausieren beim Diktieren. **OBS kann deine Stimme trotzdem übertragen**, selbst wenn du ReplyHUD stummschaltest oder den Chat vor Aufnahmen schützt.

<details>
<summary>Einrichtung, Mikrofon und fehlende Sprachen</summary>

![Mikrofon, Sprache und frei wählbare Dreifachtaste](Dictation-de.png)

- **Kein Mikrofon verfügbar?** Schließe es an und klicke auf **Liste aktualisieren**. Prüfe in Windows den [Mikrofonzugriff für Desktop-Apps](https://support.microsoft.com/de-de/windows/privacy/turn-on-app-permissions-for-your-microphone-in-windows). ReplyHUD wechselt nie von selbst zu einem anderen Mikrofon.
- **Englisch fehlt?** Prüfe in den [Windows-Sprachoptionen](https://support.microsoft.com/de-de/windows/hardware/input-devices/manage-the-language-and-keyboard-input-layout-settings-in-windows) die Spracherkennung der gewünschten Sprache. Aktualisiere anschließend die Liste. Eine Vorlesestimme oder die Online-Spracheingabe allein reichen dafür nicht. Welche lokalen Erkennungsmodule es gibt, hängt von der Windows-Installation ab. Tippen geht weiterhin.
- **Dreimal R reagiert nicht?** Prüfe die gewählte Taste und drücke sie im leeren Feld dreimal einzeln. Gedrückthalten und Einfügen aus der Zwischenablage starten das Diktat nicht.
- Wähle beim Mikrofon wieder **Aus**, um die Funktion abzuschalten. ReplyHUD speichert keine Audiodateien. [Mehr zu Diktat und Datenschutz](../SECURITY.md#dictation).

</details>

## Bei ruhigem Chat und Raids

Die Voreinstellung zeigt bis zu sechs Nachrichten. Jede Nachricht verschwindet nach 45 Sekunden. Die Zuschauerzahl bleibt sichtbar. Bei wenigen Nachrichten kannst du **Ausblenden nach** auf **Nie** stellen. Möchtest du nach einem Raid mehr Zeilen sehen, erhöhe **Nachrichten** und ziehe das Fenster höher. Bei langen Texten passen unter Umständen weniger Nachrichten hinein.

Twitch schickt Nachrichten direkt über eine bestehende Verbindung. Bei leerem Posteingang läuft keine wiederholte Chatabfrage. Neue Nachrichten sammelt die App zunächst etwa 95 Millisekunden lang. Bei vielen Nachrichten hintereinander bündelt die App die Anzeige auf ungefähr vier Aktualisierungen pro Sekunde. Beim Absenden mit **Enter** fordert die App sofort den Fokus für das Spiel an, bevor sie die Nachricht an Twitch schickt.

Für einen FPS-Vergleich wiederholst du denselben Benchmark im Spiel mit identischen Einstellungen, einmal mit vollständig beendeter App und einmal mit eingeblendetem Chat. Vergleiche neben dem Durchschnitt auch die langsamsten Bilder.

## Wenn du streamst

**Overlay in Bildschirmaufnahmen ausblenden** ist unter **Steuerung → Aufnahme & Start** anfangs aktiv. Die [OBS-Spielaufnahme](https://obsproject.com/kb/game-capture-source) und die [Fensteraufnahme](https://obsproject.com/kb/window-capture-sources) zeigen meist nur das gewählte Spiel. Bei der Bildschirmaufnahme kann der ganze Desktop sichtbar sein. Windows soll das Overlay aus kompatiblen Aufnahmen ausblenden. Erst wenn du den Schalter ausschaltest und **Aufnahme erlauben** bestätigst, gibst du Chat und Zuschauerzahl für Aufnahmen frei. Die App speichert diese Wahl.

**Das Einstellungsfenster fehlt im Screenshot?** Das ist bei kompatiblen Aufnahmeprogrammen beabsichtigt. Für einen Fehlerbericht reichen meist die App-Version, der Name der Seite und der Wortlaut der Meldung. Lass Anmeldecodes und Kontodaten weg.

Die Einstellungen und das Eingabefeld fordern unabhängig davon Aufnahmeschutz an. Schlägt das fehl, bleiben die Kontodetails verborgen und die Eingabe gesperrt. Prüfe mit einer kurzen OBS-Testaufnahme dein Bild **und** den Ton. Browser, Systemmenüs, Sprache und andere Töne können im Stream landen. Manche Aufnahmeverfahren, Kameras und Capture-Karten können auch geschützte Inhalte zeigen. Richte das Konto ohne laufende Aufnahme ein.

### Hinweiston und Vorlesen

![Filter, Lautstärken, Sprechtempo und Zugang zur Kürzelwahl](Audio-de.png)

Unter **Audio** wählst und testest du Ton und Stimme getrennt. Wähle eine installierte Windows-Stimme, die zur Sprache deines Chats passt. Die Menüsprache bestimmt den Testsatz und Wörter wie „sagt“. Starte ReplyHUD nach der Installation einer neuen Stimme neu. Ähnlich benannte Stimmen wie „Hedda“ und „Hedda Desktop“ sind getrennte Einträge in Windows. Über die Hörprobe kannst du sie vergleichen.

- Klicke unter **Vorlesen** auf **Kürzel festlegen**. Übernimm den Vorschlag **Strg + Umschalt + F6** oder wähle mit dem Stift eigene Tasten. Dein Kürzel stoppt das Vorlesen sofort und lässt den Ping unverändert. Beim nächsten Tastendruck gilt wieder dein letzter Filter. Beim ersten Start ist das Vorlesen aus. Hast du noch keinen Filter gewählt, schaltet das Kürzel **Alle Nachrichten** ein. Das Overlay zeigt den Wechsel kurz an. Der Fokus bleibt beim Spiel.
- **Sprechtempo** gilt für die Hörprobe und für den Chat. Voreingestellt ist etwa **1,25×**. Das genaue Tempo hängt von der Stimme ab. Mit **1×** hörst du die normale Geschwindigkeit.
- **Nur Erwähnungen** reagiert auf @deinName und direkte Antworten an dich. **Alle Nachrichten** erfasst den gesamten eingehenden Chat. Deine eigenen Beiträge bleiben stumm.
- Für einen ruhigen Kanal mit gelegentlichen Raids kannst du einen leisen Ping für alle Beiträge wählen und nur Erwähnungen vorlesen lassen. Ton und Stimme zählen den Mindestabstand von anfangs fünf Sekunden getrennt.
- Kommen vier Nachrichten gleichzeitig an, zählt pro Filter die neueste passende. Während die Stimme spricht, überspringt sie weitere Beiträge. Es entsteht keine Warteschlange. Moderationsaktionen können das Vorlesen stoppen.
- Beim Ausblenden des Overlays laufen aktivierte Hinweise weiter. **Stummschalten** stoppt Ton und Stimme gemeinsam. Auch dafür kannst du ein Kürzel belegen. Die Stummschaltung bleibt auch nach einem Neustart aktiv und hat Vorrang vor dem Vorlesekürzel. OBS kann über Desktop-Audio auch den Ton und die Stimme übertragen.

## Profile für deine Spiele

ReplyHUD speichert Änderungen automatisch auf diesem PC. Möchtest du für verschiedene Spiele eigene Einstellungen behalten, öffne **Steuerung → Profile**.

1. Klicke auf **INI speichern unter …** und gib der Datei den Namen des Spiels. Die Datei enthält beide Overlay-Positionen und -Größen, Design, Chat-Stil, beide Deckkraftwerte, Ton, Stimme, Kürzel, Sprache und Startverhalten.
2. Wähle **INI laden …** und prüfe in der Vorschau vor allem Ton und Kürzel. Mit einem Klick auf die Zahl neben **Overlay-Kürzel** siehst du jede Belegung. Erst **Übernehmen** ändert deine Einstellungen. Mit **Abbrechen** bleibt alles wie zuvor.
3. Um eine INI zu aktualisieren, speichere sie erneut. Sonst bleiben spätere Änderungen nur auf diesem PC. Fehlt auf einem anderen PC die gewählte Stimme, verwendet ReplyHUD die Windows-Standardstimme.

Profile aus 0.3.4 lassen das aktuelle Design, den Chat-Stil und die Gesamtdeckkraft unverändert. Für neue Profile brauchst du 0.4.0 oder neuer. Deine Anmeldung, die Twitch-Client-ID, der Aufnahmeschutz, die Stummschaltung und die Diktateinstellungen bleiben beim Profilwechsel erhalten. Die Windows-Dateiauswahl kann Ordnernamen im Stream zeigen. Wähle das Profil am besten vor dem Stream.

<details>
<summary>So sieht die Profilverwaltung aus</summary>

![Automatische Speicherung und Schaltflächen für INI-Dateien](Profiles-de.png)

</details>

## Wenn der Chat verschwindet

- **Fenster weg** – Klicke mit der rechten Maustaste auf das Symbol neben der Uhr und wähle **Auf Hauptbildschirm zurückholen**. Alternativ nutze das dafür belegte Kürzel. Prüfe unter **Steuerung**, ob ein Kürzel belegt ist oder Windows den Aufnahmeschutz abgelehnt hat. Bei einer gespeicherten Anmeldung mit fehlenden oder beschädigten Einstellungen bleibt das Overlay vorsichtshalber verborgen. Prüfe die Option vor dem Einblenden.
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
