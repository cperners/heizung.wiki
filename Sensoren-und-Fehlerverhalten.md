# Sensoren und Fehlerverhalten

## Anschlüsse und Erkennung

Die fünf Temperaturfühler sind einzeln verdrahtet: ein Fühler pro OneWire-Anschluss. Die direkte Gerätekennungs-Abfrage setzt diesen Aufbau voraus; mehrere Fühler an einem Anschluss sind damit nicht vorgesehen.

| Fühler | GPIO im aktuellen Code | Index |
|---|---|---|
| Kessel | 32 | 0 |
| Vorlauf | 25 | 1 |
| Außen | 26 | 2 |
| Küche/Raum | 27 | 3 |
| Boiler | 33 | 4 |

Die Erkennung speichert den Sensortyp pro Fühler. Unterstützt werden die Familien DS18S20, DS18B20 und DS1822. Fehlgeschlagene Typ-Erkennung wird nach etwa 30 Sekunden erneut versucht. Der Boiler verwendet einen vollständigen OneWire-Leseweg statt der früheren Mischung aus eigener Handroutine und Bibliothek.

## Gültigkeitsprüfung

Die Messung prüft Anwesenheit, Datenblock und Prüfsumme. Komplett aus Null oder 255 bestehende Daten werden verworfen. Werte müssen endlich sein und im Bereich −55 bis 125 °C liegen. Ein Messwert gilt bei fehlerhafter Lesung oder mehr als 30 Sekunden ohne gültige Aktualisierung als ungültig.

Webseite und MQTT-Sensorthemen zeigen Sensorfehler; das LCD zeigt X. Die letzte Temperaturvariable kann intern bestehen bleiben, ist aber bei Ausfall nicht als gültiger Messwert zu interpretieren.

## Brenner

Bei ungültigem oder zu altem Kesselsensor wird der Brenner zentral gesperrt. Eine Anforderung aus einer anderen Funktion kann diese Sensorsperre nicht übergehen. Der Sperrstatus erscheint auf der Webseite und per MQTT.

## Mischer

Bei einem Vorlaufsensorfehler ist die anlagenspezifisch gewünschte Reaktion:

1. Mischer einmalig für 20 Sekunden öffnen.
2. Danach beide Stellrichtungen abschalten und weitere Bewegungen sperren.
3. Kommt vorher ein gültiger Messwert, endet die Fehler-Auffahrt und die normale Regelung wird wieder freigegeben.

Ohne Sensor startet diese Auffahrt auch nach einem Neustart. Öffnen bedeutet bei dieser Anlage mehr heißes Kesselwasser im Heizkreis. Ein unabhängiger Temperaturbegrenzer wurde vom Betreiber bestätigt. Diese Reaktion ist keine allgemeine Empfehlung für andere Anlagen; sie muss zum jeweiligen hydraulischen Aufbau passen. Die Software-Zeitbegrenzung hängt von der laufenden Hauptschleife ab.

## Pumpen

| Ausgang | Zugeordnete Sensoren |
|---|---|
| Boilerpumpe | Kessel und Boiler |
| Heizungspumpe | Kessel, Vorlauf und der zur wirksamen Raum-/Außenregelung passende Sensor |

Bei einem zugeordneten Fehler laufen **nur bereits eingeschaltete Pumpen** bis zu zehn Minuten nach. Ausgeschaltete Pumpen bleiben aus. Nach Ablauf bleibt die betroffene Pumpe gesperrt. Gültige Messwerte geben die Regelung wieder frei.

Dieser Fehlernachlauf ist von den übrigen normalen Pumpenfunktionen zu unterscheiden. Seine tatsächliche Wirkung muss am Anlagenaufbau geprüft werden, einschließlich Restwärmeabfuhr und Wechsel der Regelungsart.

## Heizkurve

Die Berechnung prüft Eingaben und Rechenergebnisse, vermeidet ungültige Divisionen und begrenzt den Vorlaufsollwert auf die eingestellte Maximaltemperatur. Eine ungültige Berechnung erzeugt keine Heizanforderung.

## Grenzen

Fehlersperren decken definierte Softwarefälle ab. Relaiskontaktfehler, falsch angeschlossene Aktoren, elektrische Störungen oder eine mechanisch blockierte Pumpe werden nicht durch eine echte Aktorrückmeldung erkannt. Für die Anlagenbewertung bleiben unabhängige Hardware-Schutzfunktionen und Prüfungen notwendig.
