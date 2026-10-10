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

**Betriebsart** wählt den Betriebsumfang: Automatikbetrieb, nur Boiler, nur Heizung oder Aus. Die Auswahl wird jeweils mit **Übernehmen** bestätigt. Sensorsperren werden durch diese Auswahl nicht aufgehoben.

## Wunschtemperaturen und Zeitprogramm

Tag- und Nacht-Wunschtemperaturen lassen sich in Schritten von 0,1 °C ändern. Die Webeingabe akzeptiert 5 bis 40 °C. Im selben Formular stehen die gespeicherten Tag- und Nachtbeginnzeiten als Uhrzeitfelder.

Mit **Temperaturen und Zeiten speichern** wird eine Anfrage an die Hauptschleife übergeben. Erst nach erfolgreicher Speicherung erscheint die Bestätigung. Bei einem Speicherfehler bleiben die bisherigen Wunschtemperaturen und Zeiten aktiv.

Der Tagbeginn muss vor dem Nachtbeginn liegen. Ein Tagesintervall über Mitternacht unterstützt dieses Formular nicht. Die bestehende Zeitlogik verwendet strenge Grenzen: Tagbetrieb gilt nach dem Tagbeginn und vor dem Nachtbeginn; exakt an der eingestellten Beginnminute gilt noch Nachtbetrieb. Das ist eine erhaltene Eigenschaft der Bestandslogik.

## Kachelofen

Die externe Temperatur kommt per MQTT. Die Schaltschwellen haben eine Hysterese: Aktivierung ab Einschaltgrenze, Deaktivierung bei oder unter Ausschaltgrenze. Die Einschaltgrenze muss größer als die Ausschaltgrenze sein. Die Tasten ändern die Werte in halben Gradschritten.

Bleibt länger als zehn Minuten eine gültige Temperaturmeldung aus, gilt der Kachelofen als inaktiv. In Automatik führt das zur Raumregelung. Eine manuell gewählte Regelungsart bleibt bestehen.

## Ausgangsstatus und LCD

Die fünf LEDs zeigen Brenner, Boilerpumpe, Heizungspumpe, Mischer auf und Mischer zu. Grün bedeutet Ausgang eingeschaltet, Rot ausgeschaltet, Grau keine aktuelle Webrückmeldung. Das ist keine mechanische Rückmeldung des angeschlossenen Geräts.

Die LCD-Hauptanzeige aktualisiert geänderte Zeichen gezielt. Ungültige Fühlerwerte erscheinen als großes **X**. Der Wochentag ist auf der LCD-Hauptanzeige ausgeblendet; auf der Webseite bleibt er erhalten.
