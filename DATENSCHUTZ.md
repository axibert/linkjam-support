# Datenschutzerklärung LinkJam

**Stand:** 9. Dezember 2026

## Verantwortlicher

Rankland, Inhaber Alexander Joannou, Schulberg 4, 61348 Bad Homburg v.d.H., info@rankland.net

## Konto

LinkJam braucht kein Konto und keine Anmeldung. Die App enthält keine Werbung und keinen Analyse- oder Tracking-Code von Drittanbietern.

## Daten auf deinem Gerät

Deine Musikbibliothek, die Analyse der Tracks (Tempo, Beatgrid, Tonart, Wellenformen), Stems, Samples, Aufnahmen und Einstellungen bleiben auf deinem Gerät. LinkJam analysiert Tracks und trennt Stems auf dem Gerät selbst, Audiodateien lädt es nicht hoch.

LinkJam fragt nach diesen Berechtigungen:

- Musikbibliothek, um Tracks zu laden.
- Mikrofon, für Audio-Eingangskanäle.
- Bluetooth, um kabellose MIDI-Controller zu verbinden.
- Lokales Netzwerk, für Ableton Link, Link Audio und Sitzungen mit Geräten in der Nähe.

Die App schreibt technische Protokolle (Zeitverhalten des Sync, eine Liste der angeschlossenen MIDI-Geräte mit der Vorlage, die jedes nutzt) in ihren eigenen Ordner, den du in der Dateien-App öffnen kannst. Diese Dateien verlassen dein Gerät nur, wenn du sie selbst teilst oder, bei einem Auszug aus der Liste der MIDI-Geräte, wenn „Share Diagnostics“ an ist (siehe unten).

## Ableton Link und Link Audio

Der Tempoabgleich über Ableton Link und Audio über Link Audio laufen in deinem lokalen Netzwerk direkt zwischen den Geräten. Ein Server ist nicht beteiligt.

## Online-Sitzungen

Eine Online-Sitzung verbindet dein Gerät über das Internet mit einem zweiten Gerät.

Um einen Raum zu öffnen oder ihm beizutreten, wendet sich die App an einen Signalserver, den ich bei Cloudflare betreibe. Er vergibt einen sechsstelligen Raumcode und reicht den Verbindungsaufbau zwischen den beiden Geräten weiter (Verbindungsangebote und Netzwerkkandidaten, in denen die IP-Adressen beider Geräte stehen). Er speichert diese Nachrichten nicht. Ein Raum mit weniger als zwei Geräten wird nach 30 Minuten geschlossen.

Audio und Daten der Sitzung gehen danach direkt zwischen den beiden Geräten und sind Ende-zu-Ende verschlüsselt (WebRTC-Datenkanäle mit DTLS). Um einen direkten Weg zu finden, fragt jedes Gerät den STUN-Server von Cloudflare nach seiner öffentlichen IP-Adresse. Ist keine direkte Verbindung möglich, leitet ein TURN-Relais von Cloudflare die verschlüsselten Pakete weiter, ohne sie lesen zu können.

Dein Partner bekommt den Ton deiner Decks, Titel, Interpret, Cover, Wellenform und Beatgrid der Tracks, die du lädst, die Samples geteilter Sampler-Pads, den DJ-Namen und die Farbe, die du wählst, und, solange er darin blättert, die Playlists und Tracklisten deiner Bibliothek. Nichts davon wird auf einem Server gespeichert.

## Nachladen der Controller-Vorlagen

Beim Start fragt LinkJam bei einem Server, den ich bei Cloudflare betreibe, nach berichtigten Controller-Vorlagen und lädt neuere herunter. Die Anfrage enthält keine Kennung. Wie jede Anfrage im Internet zeigt sie Cloudflare deine IP-Adresse und die üblichen technischen Angaben mit App- und Systemversion, die für die Antwort nötig sind. Der Server speichert davon nichts.

Das ist ab Werk eingeschaltet. Du kannst es unter Settings, MIDI, MIDI Settings, „Update Controller Templates“ ausschalten. LinkJam nutzt dann weiter die Vorlagen, die es schon hat.

## Share Diagnostics

„Share Diagnostics“ ist ab Werk aus. Schaltest du es ein (Settings, General, „Share Diagnostics“), willigst du ein, dass LinkJam technische Berichte an einen Server sendet, den ich bei Cloudflare betreibe. Ich nutze sie, um Controller-Vorlagen zu berichtigen, Abstürze und Audioprobleme zu beheben, zu entscheiden, welche Systemversionen und Geräte LinkJam unterstützt, und um zu sehen, welche Funktionen genutzt werden. Du kannst die Einwilligung jederzeit widerrufen, indem du den Schalter ausschaltest. Die App sammelt und sendet dann nichts mehr und löscht, was sie für Berichte gesammelt und noch nicht gesendet hat.

Jeder Bericht enthält App-Version, Build-Nummer und Plattform (iPad, iPhone oder Mac) und dazu eine der folgenden Arten:

| Bericht | Inhalt | Wie oft |
|---|---|---|
| Controller | Je angeschlossenem MIDI-Gerät: Portname, Hersteller, Modell, am Mac die USB-Kennung von Hersteller und Produkt, die Vorlage mit Version und ob sie automatisch oder von dir gewählt wurde, deine eigenen Umbelegungen, gelernte Belegungen (MIDI-Kanal, Note oder CC-Nummer, Funktion, Deck) und Bedienelemente, die die Vorlage nicht kennt, mit Anzahl | Höchstens einmal am Tag, nur bei einer Änderung |
| Versionen | Systemversion, Gerätemodell (zum Beispiel iPad13,1), Sprache der App | Einmal je App-Version |
| Audio-Ausgang | Art des Ausgangs (eingebaut, Kabel, USB, HDMI, Bluetooth, AirPlay oder anderer), sein Name nur bei eingebauten, Kabel-, USB- und HDMI-Ausgängen, Zahl der Kanäle, Abtastrate, Puffergröße, wie oft er an dem Tag genutzt wurde | Höchstens einmal am Tag |
| Abstürze und Hänger | Aus Apples MetricKit: Art (Absturz, Hänger, CPU), Gerätemodell, Systemversion, Build, Ausnahmetyp und Code, Signal, Grund des Beendens ohne Dateipfade, Name der Ausnahme ohne ihre Nachricht, Dauer oder CPU-Zeit und der Aufrufstapel als Name der Binärdatei, UUID und Versatz | Wenn das System sie liefert |
| Nutzung | Je Tag nur Anzahlen: Stems eingeschaltet, Sampler-Pads gespielt, Sitzungen begonnen, Instrumente geladen, Effekte geladen, MIDI-Geräte angesteckt | Nach Ablauf des Tages |

LinkJam sendet keine Tracks, Dateinamen, Aufnahmen, Inhalte der Bibliothek, Partner einer Sitzung, Namen von Bluetooth- oder AirPlay-Geräten und keine MIDI-Geräte aus dem Netzwerk (deren Namen sind oft die eines Rechners oder einer Person). Kein Bericht enthält eine Kennung deines Geräts, deiner Installation oder deiner Person.

Der Server speichert die Berichte ohne deine IP-Adresse und ohne die Kopfzeilen der Anfrage, mit dem Eingang auf die volle Stunde gerundet. Cloudflare sieht die IP-Adresse, während es die Anfrage zustellt. Protokolle sind für diesen Server ausgeschaltet. Die Berichte werden 12 Monate nach Eingang gelöscht.

## Auftragsverarbeiter und Übermittlung in die USA

Alle genannten Server (Signalserver, TURN-Relais, Controller-Vorlagen, Diagnose) laufen bei Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, die die Daten in meinem Auftrag nach ihrem Data Processing Addendum verarbeitet. Dabei können Daten in den USA verarbeitet werden. Cloudflare ist nach dem EU-U.S. Data Privacy Framework zertifiziert, die Übermittlung stützt sich auf den Angemessenheitsbeschluss der Europäischen Kommission zu diesem Rahmen vom 10. Juli 2023.

## Rechtsgrundlagen

- „Share Diagnostics“: deine Einwilligung (Art. 6 Abs. 1 lit. a DSGVO). Der Widerruf berührt Berichte nicht, die vorher gesendet wurden.
- Online-Sitzungen: Bereitstellung der Funktion, die du startest (Art. 6 Abs. 1 lit. b DSGVO).
- Nachladen der Controller-Vorlagen: mein berechtigtes Interesse an richtigen Controller-Vorlagen für alle, die LinkJam nutzen (Art. 6 Abs. 1 lit. f DSGVO). Du kannst jederzeit widersprechen, indem du das Nachladen ausschaltest.

## Deine Rechte

Nach der DSGVO hast du das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch sowie das Recht, dich bei einer Aufsichtsbehörde zu beschweren, zum Beispiel beim Hessischen Beauftragten für Datenschutz und Informationsfreiheit. Berichte enthalten keine Kennung. Ich kann deshalb nicht erkennen, welche von dir stammen, und sie nicht einzeln heraussuchen oder löschen (Art. 11 DSGVO). Damit keine weiteren Berichte kommen, schalte „Share Diagnostics“ aus.

## Kontakt

Für Fragen zum Datenschutz: info@rankland.net
