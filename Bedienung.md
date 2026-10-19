# Bedienung

## Weboberfläche

Die Kopfzeile zeigt Gerätename, Laufzeit seit Neustart, eine grobe CPU-Schätzung für beide Kerne sowie Datum und Uhrzeit. Auf schmalen Displays darf die Kopfzeile umbrechen. Laufzeit und CPU-Schätzung sind hellgelb dargestellt.

Die erste Kartenreihe enthält die fünf direkt angeschlossenen Temperaturfühler. Weitere Karten zeigen Ausgangsstatus, Gasverbrauch, Regelungsart, Betriebsart und NTP-Server. Wunschraumtemperaturen und Kachelofenfunktionen stehen gemeinsam in einer weiteren Reihe.

Die Webseite fragt einmal pro Sekunde einen gemeinsamen Status ab. Der ESP32 stellt diesen in seiner Hauptschleife zusammen. Bei einem veralteten oder nicht erreichbaren Status erscheinen die Ausgangs-LEDs grau.

### Temperaturtrend

Neben den Temperaturen einschließlich Kachelofen steht ein Trendpfeil:

| Zeichen | Bedeutung |
|---|---|
| ↑ orange | Gegenüber der vorherigen gültigen Messung mindestens etwa 0,1 °C gestiegen |
| ↓ blau | Gegenüber der vorherigen gültigen Messung mindestens etwa 0,1 °C gesunken |
| ↔ | Änderung kleiner als 0,1 °C oder erste gültige Messung |
| Kein Pfeil | Kein gültiger aktueller Messwert oder Verbindung ausgefallen |

Der Trend vergleicht aufeinanderfolgende Messungen, keine Stundenmittelwerte. Wiederholte Webabfragen desselben Messwerts verändern den Pfeil nicht. Nach einem erkannten Sensorfehler beginnt der Vergleich neu.

## Regelungsart und Betriebsart

Diese beiden Einstellungen haben unterschiedliche Aufgaben.

**Regelungsart** bestimmt, welche Temperatur für die Raumheizung maßgeblich ist:

- **Manuell Raumtemperatur:** Raumregelung bleibt ausgewählt, unabhängig vom Kachelofenstatus.
- **Manuell Außentemperatur:** Außenregelung bleibt ausgewählt, unabhängig vom Kachelofenstatus.
- **Automatik:** Bei aktivem Kachelofen wird die Außenregelung verwendet; bei inaktivem Kachelofen die Raumregelung.

**Betriebsart** wählt den Betriebsumfang: Aus, Automatikbetrieb, nur Heizung, nur Boiler oder Urlaub. Die Auswahl wird jeweils mit **Übernehmen** bestätigt. Sensorsperren werden durch diese Auswahl nicht aufgehoben.

## Wunschtemperaturen und Zeitprogramm

Tag- und Nacht-Wunschtemperaturen lassen sich in Schritten von 0,1 °C ändern. Die Webeingabe akzeptiert 5 bis 40 °C. Im selben Formular stehen die gespeicherten Tag- und Nachtbeginnzeiten als Uhrzeitfelder.

Mit **Temperaturen und Zeiten speichern** wird eine Anfrage an die Hauptschleife übergeben. Erst nach erfolgreicher Speicherung erscheint die Bestätigung. Bei einem Speicherfehler bleiben die bisherigen Wunschtemperaturen und Zeiten aktiv.

Der Tagbeginn muss vor dem Nachtbeginn liegen. Ein Tagesintervall über Mitternacht unterstützt dieses Formular nicht. Die bestehende Zeitlogik verwendet strenge Grenzen: Tagbetrieb gilt nach dem Tagbeginn und vor dem Nachtbeginn; exakt an der eingestellten Beginnminute gilt noch Nachtbetrieb. Das ist eine erhaltene Eigenschaft der Bestandslogik.

## Kachelofen

Die externe Temperatur kommt per MQTT. Die Schaltschwellen haben eine Hysterese: Aktivierung ab Einschaltgrenze, Deaktivierung bei oder unter Ausschaltgrenze. Die Einschaltgrenze muss größer als die Ausschaltgrenze sein. Die Tasten ändern die Werte in halben Gradschritten.

Bleibt länger als 16 Minuten eine gültige Temperaturmeldung aus, gilt der Kachelofen als inaktiv. In Automatik führt das zur Raumregelung. Eine manuell gewählte Regelungsart bleibt bestehen.

## Ausgangsstatus und LCD

Die fünf LEDs zeigen Brenner, Boilerpumpe, Heizungspumpe, Mischer auf und Mischer zu. Grün bedeutet Ausgang eingeschaltet, Rot ausgeschaltet, Grau keine aktuelle Webrückmeldung. Das ist keine mechanische Rückmeldung des angeschlossenen Geräts.

Die LCD-Hauptanzeige aktualisiert geänderte Zeichen gezielt. Ungültige Fühlerwerte erscheinen als großes **X**. Der Wochentag ist auf der LCD-Hauptanzeige ausgeblendet; auf der Webseite bleibt er erhalten.

## Mischer beim Ausschalten

Bei Betriebsart **Aus** werden beide Mischer-Richtungen zunächst abgeschaltet: Der Mischer bleibt in seiner Position, damit bei warmem Kessel nicht sofort zugefahren wird. Erst bei einer gültigen Kesseltemperatur von **30 °C oder darunter** beginnt die einmalige **zweiminütige Schließfahrt**. Anschließend sind beide Richtungen aus.

Die Wartephase zählt nicht zur Fahrzeit. Bei erneutem Temperaturanstieg über 30 °C oder ungültigem Kesselsensor wird eine laufende Fahrt gestoppt. Nach erneuter Freigabe beginnt die volle Schließzeit neu. Eine abgeschlossene Fahrt startet nicht erneut, solange Aus gewählt bleibt. Wiedereinschalten bricht die Fahrt ab und gibt die vorhandene Mischerinitialisierung frei. Das Verhalten gilt auch beim Gerätestart in Aus.

Diese Funktion verändert nicht den Pumpennachlauf. Sie garantiert allein keine Restwärmeabfuhr; dafür sind Pumpen, Ventilstellung und Hydraulik gemeinsam maßgeblich.

## Systemdiagnose

Eine eigene Karte zeigt freien Arbeitsspeicher, dessen bisheriges Minimum, den größten freien Speicherblock sowie Schleifenabstände. Ein Abstand umfasst alles zwischen zwei Schleifenstarts einschließlich Wartezeiten und ist keine reine CPU-Ausführungszeit. Historische Maxima und Zähler gelten seit Neustart.

Zur Fehlersuche Werte kurz nach dem Start und beim Auftreten einer Verzögerung vergleichen. Eine einzelne Momentaufnahme beweist oder widerlegt kein Speicherleck.

## LoRaWAN-Kachelofentemperatur

Die Quelle liefert alle fünf Minuten. Der Timeout von 16 Minuten überbrückt zwei ausbleibende Meldungen mit etwas Zeitreserve. Danach wird der Ofen als inaktiv behandelt. Die Temperaturmeldung ist eine reine Zahl mit Dezimalpunkt. Beim geprüften Node-RED/ioBroker-Ausgang musste der Schreibtyp auf `command` (`ack=false`) stehen, damit der MQTT-Adapter sie tatsächlich veröffentlichte. Das hängt von der Adapterkonfiguration ab; ein aktualisierter ioBroker-Datenpunkt allein bestätigt keinen MQTT-Versand.

## Urlaub und WLAN-Kachel

Urlaub hält eine eigene einstellbare Raumtemperatur durchgehend, ohne Boilerbereitung. Die Bedienung, MQTT-Befehle und Grenzen stehen auf [[Urlaubsbetrieb]]. Die normale Tag-/Nachttemperatur bleibt separat erhalten.

WLAN-Netzwerkname und Signalstärke stehen jetzt in einer gemeinsamen Kachel und werden mit dem Webstatus aktualisiert. Der unbeschriftete WLAN-Schieberegler wurde entfernt.

## OTA-Status

In der Systemdiagnose zeigt die Zeile OTA den zuletzt beobachteten Update-Zustand seit Neustart. Weitere Angaben liefert der lesende Geräte-Endpunkt `/ota-status`. Die Diagnose ist erst nach Installation der optimierten Firmware verfügbar und wird beim Neustart zurückgesetzt.
