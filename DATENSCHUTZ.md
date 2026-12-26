# Datenschutzerklärung LinkJam

**Stand:** 22. Dezember 2026

## Verantwortlicher

Rankland, Inhaber Alexander Joannou, Schulberg 4, 61348 Bad Homburg v.d.H., info@rankland.net

## Konto

LinkJam braucht kein Konto und keine Anmeldung. Die App enthält keine Werbung und keinen Analyse- oder Tracking-Code von Drittanbietern.

## Daten auf deinem Gerät

Deine Musikbibliothek, die Analyse der Tracks (Tempo, Beatgrid, Tonart, Wellenformen), Stems, Samples, Aufnahmen und Einstellungen bleiben auf deinem Gerät. LinkJam analysiert Tracks und trennt Stems auf dem Gerät selbst, Audiodateien lädt es nicht hoch.

LinkJam fragt nach diesen Berechtigungen:

- Musikbibliothek, um Tracks zu laden.
- Mikrofon, für Audio-Eingangskanäle.
- Kamera, um dich in deinem Livestream zu zeigen oder dieses Gerät als Kamera für ein anderes deiner Geräte zu nutzen. LinkJam fragt danach, wenn du eine Kamera wählst.
- Bluetooth, um kabellose MIDI-Controller zu verbinden.
- Lokales Netzwerk, für Ableton Link, Link Audio, Sitzungen mit Geräten in der Nähe und das Bild eines zweiten Geräts von dir.

Die App schreibt technische Protokolle (Zeitverhalten des Sync, eine Liste der angeschlossenen MIDI-Geräte mit der Vorlage, die jedes nutzt) in ihren eigenen Ordner, den du in der Dateien-App öffnen kannst. Diese Dateien verlassen dein Gerät nur, wenn du sie selbst teilst oder, bei einem Auszug aus der Liste der MIDI-Geräte, wenn „Share Diagnostics“ an ist (siehe unten).

Die App merkt sich auf dem Gerät, ob es schon einmal als Gast in einer Online-Sitzung war. Das verlässt dein Gerät nur als Zähler im Bericht „Nutzung“, wenn „Share Diagnostics“ an ist.

## Ableton Link und Link Audio

Der Tempoabgleich über Ableton Link und Audio über Link Audio laufen in deinem lokalen Netzwerk direkt zwischen den Geräten. Ein Server ist nicht beteiligt.

## Livestream

Gehst du live, schickt dein Gerät Bild und Ton deines Streams direkt an den Dienst oder Server, den du auswählst, zum Beispiel YouTube oder Twitch. Ich bekomme davon nichts. Was der Dienst mit deinem Stream macht, steht in seiner eigenen Datenschutzerklärung.

Du kannst die Kamera oder den Bildschirm eines zweiten Geräts ins Bild nehmen. Dafür koppelst du die beiden Geräte einmal mit einem Code. Das Bild geht dann verschlüsselt in deinem lokalen Netzwerk von einem Gerät zum anderen. Ein Server ist nicht beteiligt.

## Online-Sitzungen

Eine Online-Sitzung verbindet dein Gerät über das Internet mit einem zweiten Gerät.

Um einen Raum zu öffnen oder ihm beizutreten, wendet sich die App an einen Signalserver, den ich bei Cloudflare betreibe. Er vergibt einen sechsstelligen Raumcode und reicht den Verbindungsaufbau zwischen den beiden Geräten weiter (Verbindungsangebote und Netzwerkkandidaten, in denen die IP-Adressen beider Geräte stehen). Er speichert diese Nachrichten nicht. Damit niemand den Server mit Anfragen überlastet, zählt er, wie oft von einem Internetanschluss Räume geöffnet und Verbindungen aufgebaut werden. Dafür speichert er bis Mitternacht (UTC) eine Prüfsumme der IP-Adresse, gebildet mit einem Zufallswert, der jeden Tag neu entsteht und mit den Zählern gelöscht wird. Die IP-Adresse selbst hält er nur im Arbeitsspeicher, um Verbindungen je Minute zu zählen. Rechtsgrundlage ist mein berechtigtes Interesse, den Dienst vor Missbrauch zu schützen (Art. 6 Abs. 1 lit. f DSGVO). Ein Raum mit weniger als zwei Geräten wird nach 30 Minuten geschlossen.

Audio und Daten der Sitzung gehen danach direkt zwischen den beiden Geräten und sind Ende-zu-Ende verschlüsselt (WebRTC-Datenkanäle mit DTLS). Um einen direkten Weg zu finden, fragt jedes Gerät den STUN-Server von Cloudflare nach seiner öffentlichen IP-Adresse. Ist keine direkte Verbindung möglich, leitet ein TURN-Relais von Cloudflare die verschlüsselten Pakete weiter, ohne sie lesen zu können.

Dein Partner bekommt den Ton deiner Decks, Titel, Interpret, Cover, Wellenform und Beatgrid der Tracks, die du lädst, die Samples geteilter Sampler-Pads und den DJ-Namen und die Farbe, die du wählst. Nichts davon wird auf einem Server gespeichert.

Ab Werk darf dein Partner in deiner Bibliothek blättern. Er sieht dann Playlists und Tracklisten mit Titel, Interpret und Cover, kann einen Track vorhören (LinkJam schickt ihm dafür den Ton dieses Tracks verschlüsselt über die Sitzung, ohne die Datei zu übertragen) und Tracks auf deine Decks laden, wobei LinkJam die Datei auf deinem Gerät aus deiner Bibliothek lädt. Ausschalten kannst du das jederzeit im Fenster der Online-Sitzung mit „Partner can browse my library and load my decks“.

Teilst du den Raumcode mit „Share Code“, enthält der Text einen Link auf linkjam.app/join/ mit dem Code. Öffnet jemand den Link auf einem Gerät mit LinkJam, geht die App direkt auf, ohne dass der Server beteiligt ist. Ohne LinkJam leitet linkjam.app in den App Store weiter und speichert dabei nichts.

## Nachladen der Controller-Vorlagen

Beim Start fragt LinkJam bei einem Server, den ich bei Cloudflare betreibe, nach berichtigten Controller-Vorlagen und lädt neuere herunter. Die Anfrage enthält keine Kennung. Wie jede Anfrage im Internet zeigt sie Cloudflare deine IP-Adresse und die üblichen technischen Angaben mit App- und Systemversion, die für die Antwort nötig sind. Der Server speichert davon nichts.

Das ist ab Werk eingeschaltet. Du kannst es unter Settings, Controller, MIDI Settings, „Update Controller Templates“ ausschalten. LinkJam nutzt dann weiter die Vorlagen, die es schon hat.

## Share Diagnostics

„Share Diagnostics“ ist ab Werk aus. Einmal je Installation fragt LinkJam beim Start, ob du technische Berichte teilen möchtest, und zwar erst, wenn das Startfenster geschlossen ist und kein Deck spielt. „Share“ schaltet „Share Diagnostics“ ein, „Not Now“ lässt es aus. Danach fragt LinkJam nicht wieder, und der Schalter bleibt in den Einstellungen (Settings, Privacy, „Share Diagnostics“). Deine Antwort bleibt auf deinem Gerät, in einer Online-Sitzung fragt jedes Gerät für sich.

Schaltest du es ein, willigst du ein, dass LinkJam technische Berichte an einen Server sendet, den ich bei Cloudflare betreibe. Ich nutze sie, um Controller-Vorlagen zu berichtigen, Abstürze, Audioprobleme und Plugins, die nicht laden, zu finden, die Analyse und die Stems-Trennung schneller zu machen, den Rechenbedarf auf den verschiedenen Geräten zu senken, zu entscheiden, welche Systemversionen und Geräte LinkJam unterstützt, und um zu sehen, welche Funktionen genutzt werden. Du kannst die Einwilligung jederzeit widerrufen, indem du den Schalter ausschaltest. Die App sammelt und sendet dann nichts mehr und löscht, was sie für Berichte gesammelt und noch nicht gesendet hat.

Jeder Bericht enthält App-Version, Build-Nummer und Plattform (iPad, iPhone oder Mac) und dazu eine der folgenden Arten:

| Bericht | Inhalt | Wie oft |
|---|---|---|
| Controller | Je angeschlossenem MIDI-Gerät: Portname, Hersteller, Modell, am Mac die USB-Kennung von Hersteller und Produkt, die Vorlage mit Version und ob sie automatisch oder von dir gewählt wurde, deine eigenen Umbelegungen, gelernte Belegungen (MIDI-Kanal, Note oder CC-Nummer, Funktion, Deck) und Bedienelemente, die die Vorlage nicht kennt, mit Anzahl | Höchstens einmal am Tag, nur bei einer Änderung |
| Versionen | Systemversion, Gerätemodell (zum Beispiel iPad13,1), Sprache der App | Einmal je App-Version |
| Audio-Ausgang | Art des Ausgangs (eingebaut, Kabel, USB, HDMI, Bluetooth, AirPlay oder anderer), sein Name nur bei eingebauten, Kabel-, USB- und HDMI-Ausgängen, Zahl der Kanäle, Abtastrate, Puffergröße, wie oft er an dem Tag genutzt wurde | Höchstens einmal am Tag |
| Abstürze und Hänger | Aus Apples MetricKit: Art (Absturz, Hänger, CPU), Gerätemodell, Systemversion, Build, Ausnahmetyp und Code, Signal, Grund des Beendens ohne Dateipfade, Name der Ausnahme ohne ihre Nachricht, Dauer oder CPU-Zeit und der Aufrufstapel als Name der Binärdatei, UUID und Versatz | Wenn das System sie liefert |
| Nutzung | Je Tag nur Zahlen: wie oft du Funktionen am Bildschirm oder mit einem Controller auslöst (Hot Cues setzen, spielen und löschen, Saved Loops, Loops und Auto Loop, Loop-Länge, Beat Jump, Roll, Slicer, Sync, Key Lock, Slip, Aufnahme, Sampler-Pads, Mute und Solo je Stem-Spur, Reverb und Delay, Tasten am Deck deines Partners), wie oft du Tracks aus der Bibliothek lädst (getrennt nach Apple Music und Datei), wie oft du Ansichten wie Einstellungen, Bibliothek oder Plugin-Auswahl öffnest, wie oft du Stems einschaltest, Sitzungen beginnst (getrennt nach Gastgeber und Gast), einen Einladungslink öffnest, Instrumente und Effekte lädst und MIDI-Geräte ansteckst, wie oft du etwas kaufst (je Produkt: Pro für iPad und iPhone, für den Mac, für alle Geräte oder als Ergänzung für das jeweils andere), wie oft die Testwoche beginnt und die Kaufansicht erscheint und ob ein Kauf auf einem Gerät geschah, das schon einmal als Gast in einer Sitzung war, ob ein MIDI-Controller benutzt wurde, die höchste Zahl gleichzeitig spielender Decks und die Minuten, in denen die App im Vordergrund war, Decks spielten, eine Sitzung lief und das Gerät hochkant oder quer stand | Nach Ablauf des Tages |
| Plugins | Je Tag und Audio-Unit-Plugin (Effekt, Instrument, MIDI-Effekt): Art, die vierstelligen Kennungen des Plugins, Hersteller und Name, wie das System sie führt, Version, wie oft es geladen wurde und wie lange das Laden dauerte (Median und längster Wert), wie oft es scheiterte, mit Fehlercode | Nach Ablauf des Tages |
| Analyse | Je Tag zusammengefasst: wie viele Tracks auf Tempo und Beatgrid analysiert und wie viele in Stems getrennt wurden, wie lange das dauerte, in Sekunden und im Verhältnis zur Länge der Tracks (Median, 95. Perzentil, längster Wert), wie lange es bis zum ersten Ergebnis dauerte, über welchen Weg (Laden aufs Deck, Analyse der Bibliothek) und mit welchem Rechenweg (Neural Engine oder Ersatz auf dem Prozessor), und wie oft und aus welchem Grund es scheiterte | Nach Ablauf des Tages |
| Leistung | Gerätemodell, Systemversion und je Tag und Zahl spielender Decks die Prozessorlast der App (Median, 95. Perzentil, höchster Wert), alle zehn Sekunden abgelesen, solange die Audio-Engine läuft | Nach Ablauf des Tages |

LinkJam sendet keine Tracks, Titel, Dateinamen, Aufnahmen, Inhalte der Bibliothek, Längen einzelner Tracks, Presets oder Einstellungen von Plugins, Partner einer Sitzung, Namen von Bluetooth- oder AirPlay-Geräten und keine MIDI-Geräte aus dem Netzwerk (deren Namen sind oft die eines Rechners oder einer Person). Zahlen der Nutzung, Plugins, Analyse und Leistung tragen nur den Tag, keine Uhrzeit. Kein Bericht enthält eine Kennung deines Geräts, deiner Installation oder deiner Person.

Der Server speichert die Berichte ohne deine IP-Adresse und ohne die Kopfzeilen der Anfrage, mit dem Eingang auf die volle Stunde gerundet. Cloudflare sieht die IP-Adresse, während es die Anfrage zustellt. Protokolle sind für diesen Server ausgeschaltet. Die Berichte werden 12 Monate nach Eingang gelöscht.

## Bericht zu einem Controller

Funktioniert ein Controller nicht richtig, kannst du ihn unter Settings, Controller, MIDI Settings, „Check Controller“ prüfen und mir das Ergebnis mit „Send Report“ schicken. LinkJam sendet genau diesen einen Bericht und nur, wenn du auf die Taste tippst, auch wenn „Share Diagnostics“ aus ist. Er enthält App-Version, Build-Nummer und Plattform, Name, Hersteller und Modell des Controllers, am Mac die USB-Kennung von Hersteller und Produkt, die Art der Verbindung, die Vorlage mit Version, deine Umbelegungen und gelernten Belegungen, welche Bedienelemente sich gemeldet haben, die MIDI-Meldungen, die die Vorlage nicht kennt, und deinen freien Text, wenn du einen schreibst. Bei Bluetooth- und Netzwerkverbindungen fehlen Name, Hersteller und Modell. E-Mail-Adressen im Text schwärzt LinkJam vor dem Senden. Schreib bitte nichts Persönliches hinein.

Der Bericht geht an denselben Server wie die Berichte aus „Share Diagnostics“, ohne Kennung deines Geräts oder deiner Person, ohne IP-Adresse und mit dem Eingang auf die volle Stunde gerundet. Er wird 12 Monate nach Eingang gelöscht. Weil nichts darin auf dich verweist, kann ich einen einzelnen Bericht später nicht wiederfinden.

## Käufe

Käufe von Pro laufen über Apple im App Store. Ich bekomme dabei weder Zahlungsdaten noch deinen Namen oder deine Apple-ID. LinkJam prüft den Stand deiner Käufe über Apples StoreKit auf dem Gerät und merkt sich den letzten Stand dort, damit Pro auch ohne Netz gilt. Wiederherstellen und Einlösen von Codes laufen ebenfalls über Apple. Für die Zahlung gilt die Datenschutzrichtlinie von Apple.

## Auftragsverarbeiter und Übermittlung in die USA

Alle genannten Server (Signalserver, TURN-Relais, Controller-Vorlagen, Diagnose, die Seite linkjam.app) laufen bei Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, die die Daten in meinem Auftrag nach ihrem Data Processing Addendum verarbeitet. Dabei können Daten in den USA verarbeitet werden. Cloudflare ist nach dem EU-U.S. Data Privacy Framework zertifiziert, die Übermittlung stützt sich auf den Angemessenheitsbeschluss der Europäischen Kommission zu diesem Rahmen vom 10. Juli 2023.

## Rechtsgrundlagen

- „Share Diagnostics“: deine Einwilligung (Art. 6 Abs. 1 lit. a DSGVO). Der Widerruf berührt Berichte nicht, die vorher gesendet wurden.
- Bericht zu einem Controller: deine Einwilligung, die du gibst, indem du auf „Send Report“ tippst (Art. 6 Abs. 1 lit. a DSGVO).
- Online-Sitzungen: Bereitstellung der Funktion, die du startest (Art. 6 Abs. 1 lit. b DSGVO).
- Käufe: Erfüllung des Kaufs (Art. 6 Abs. 1 lit. b DSGVO).
- Nachladen der Controller-Vorlagen: mein berechtigtes Interesse an richtigen Controller-Vorlagen für alle, die LinkJam nutzen (Art. 6 Abs. 1 lit. f DSGVO). Du kannst jederzeit widersprechen, indem du das Nachladen ausschaltest.

## Deine Rechte

Nach der DSGVO hast du das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch sowie das Recht, dich bei einer Aufsichtsbehörde zu beschweren, zum Beispiel beim Hessischen Beauftragten für Datenschutz und Informationsfreiheit. Berichte enthalten keine Kennung. Ich kann deshalb nicht erkennen, welche von dir stammen, und sie nicht einzeln heraussuchen oder löschen (Art. 11 DSGVO). Damit keine weiteren Berichte kommen, schalte „Share Diagnostics“ aus.

## Kontakt

Für Fragen zum Datenschutz: info@rankland.net
