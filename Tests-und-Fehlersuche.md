# Tests und Fehlersuche

## Bestätigte Funktionstests

Der Betreiber hat im bisherigen Verlauf unter anderem bestätigt:

- Weboberfläche, MQTT-Empfang und Update-Seite erreichbar.
- Fünf angeschlossene Fühler liefern wieder Werte nach Umstellung der Gerätekennung auf direkte Einzelabfrage.
- Betriebsarten-Auswahl funktioniert.
- Wunschtemperaturen und Kachelofen-Schaltschwellen sind bedienbar; für Schaltschwellen wurde Erhalt nach Neustart bestätigt.
- Tag- und Nachtzeiten sind nach Korrektur der Platzhalter vorbefüllt.
- Mobile Kopfzeile passt auf dem iPhone.
- LCD-Darstellung ohne Wochentag passt.
- Kachelofen-Timeout fällt nach ausbleibenden Meldungen auf inaktiv und automatische Raumregelung zurück.
- Temperaturtrendpfeile passen am Gerät.

Diese Rückmeldungen sind Funktionsprüfungen, keine vollständige Abnahme aller Fehler- und Anlagenzustände.

## Empfohlene Prüfungen

### Nach einer Firmwareänderung

1. Neustart ohne wiederholte Bootschleife prüfen.
2. Alle fünf Sensorwerte auf Plausibilität prüfen.
3. Webstatus und MQTT-Historie mehrere Minuten beobachten.
4. Regelungs- und Betriebsart gezielt umschalten und Anzeige vergleichen.
5. Wunschtemperaturen und Zeiten speichern; nach Neustart auf Erhalt prüfen.
6. LCD-Menü öffnen und zurückkehren: vier vollständige Zeilen ohne Zeichenreste.

### Trendanzeige

- Bei zwei neuen steigenden Messungen Pfeil hoch prüfen.
- Bei zwei fallenden Messungen Pfeil runter prüfen.
- Bei nahezu gleichem Wert waagrechten Pfeil prüfen.
- Wiederholte Webabfragen ohne neue Messung dürfen den Trend nicht zurücksetzen.
- Bei ungültigem oder zu altem Messwert darf kein Trend stehen.

### Langzeittest

Über mehrere Tage Laufzeit, Neustarts, MQTT-Aktualisierung, Webreaktion und Fühlerfehler dokumentieren. Die grobe CPU-Schätzung allein beweist keine ausreichenden Reserven; dynamischer freier Heap und längere Blockierungen sind damit nicht vollständig erfasst. Das Projekt hat noch keine automatisierte vollständige Langzeitmessung.

## Typische Probleme

| Beobachtung | Prüfschritt |
|---|---|
| JSON im MQTT Explorer bleibt scheinbar alt | Suchfilter entfernen, Thema und Historie prüfen; Retain und aktive Verbindung unterscheiden |
| Regelungsmodus im JSON passt nicht | `atRegelung`: 0 Raum, 1 Außen, 2 Automatik; richtige Firmware prüfen |
| Web zeigt Nicht erreichbar/graue LEDs | Netzwerk, Geräteadresse und Statusabfrage prüfen |
| Sensorfehler | Separates MQTT-Sensorthema und bei Boiler die Diagnose ansehen |
| Boiler-Datenblock nur 255 | Leseweg, Verdrahtung und Sensorantwort untersuchen; Fehlerprüfung nicht einfach abschalten |
| HTTPS-Name nicht auffindbar | Lokalen DNS-Eintrag auf Proxy prüfen; VPN kann lokale Namensauflösung stören |
| HTTPS-Verbindung abgelehnt | Proxyadresse, HTTPS-Port und Container prüfen, bevor Zertifikatvertrauen geändert wird |
| Zertifikatswarnung | Name im Zertifikat, Ablauf und Vertrauen der lokalen Zertifizierungsstelle prüfen |
| Chrome scheitert, Safari funktioniert | Lokale Netzwerkfreigabe und browserbezogene DNS-/Verbindungseinstellungen prüfen |

## Bekannte Grenzen und offene Arbeiten

- Eine vollständige Fehlerfallprüfung aller Sensor-/Pumpen-/Mischerkombinationen fehlt.
- MQTT hat einen einzelnen Antwortpuffer; mehrere schnelle Befehle erhalten keine garantierten Einzelbestätigungen.
- JSON-Temperaturen haben keine eigene Sensor-Gültigkeitskennzeichnung.
- Das Tagintervall unterstützt keinen Verlauf über Mitternacht und besitzt strenge Beginn-/Endgrenzen.
- Historische relative MQTT-Befehle sind nicht generell gegen doppelte QoS-1-Zustellung abgesichert.
- Teilbereiche der Firmware teilen weiterhin globale Daten.
- Die CPU-Anzeige ist eine Schätzung, keine exakte Messung.

Änderungen sollten einzeln gebaut, am Testgerät geprüft und erst dann am aktiven System verwendet werden. Beim Fehlertest am aktiven Heizsystem muss die Wirkung auf reale Ausgänge berücksichtigt werden.

## Mischerabschaltung mit Restwärme

Build und lokale Ablaufprüfungen waren erfolgreich. Der Betreiber hat einen ersten Gerätetest als passend gemeldet. Damit sind nicht alle Kombinationen abschließend am Gerät geprüft.

Gezielte Prüffälle:

1. Bei Kessel über 30 °C Aus wählen: beide Mischer-Richtungen aus, keine Schließfahrt.
2. Bei gültigen 30 °C oder darunter: Schließfahrt beginnt und endet nach zwei Minuten.
3. Aus weiter aktiv lassen: keine erneute Fahrt.
4. Während der Fahrt wieder einschalten: Fahrt wird beendet; die normale Initialisierung wird wieder freigegeben.
5. Warmer oder ungültiger Kesselsensor während der Fahrt: stoppen; nach erneuter Freigabe volle Zeit neu starten.
6. Start in Aus: dieselbe Temperaturfreigabe beachten.

## Laufzeitvergleich bei langsamem Webserver

Die erste vom Betreiber gemeldete Diagnose nach etwa drei Minuten Laufzeit enthielt 133260 Bytes freien Heap, 68600 Bytes Minimum und 110580 Bytes als größten Block. Das letzte Schleifenmaximum lag bei 12,674 ms, das bisherige Maximum bei 285,588 ms mit vier Abständen über 100 ms. Das sind Ausgangswerte, kein nachgewiesener Fehler.

Beim nächsten Langsamwerden Laufzeit und dieselben Diagnosewerte vergleichen. Zuvor war die Seite nach knapp sechs Tagen langsam, MQTT kam weiterhin an und die Geräte-Laufzeit lief weiter. Eine konkrete Ursache ist bislang nicht nachgewiesen; die Diagnose stellt noch keine Behebung dar.

## Letzte Optimierungen: Prüfumfang und offene Gerätetests

Erfolgreich durchgeführt wurden der Firmware-Build, Prüfungen der echten MQTT-Modusfunktionen bei erfolgreichem/fehlgeschlagenem Speichern und Wiederholungen, Vergleich der kompletten HTML-Ausgabe bei Puffergrößen von 1 bis 1460 Bytes, Prozentzeichen-/Leerwertfälle, OTA-Callback-/Fehlerfälle sowie JavaScript-Syntaxprüfungen.

Ein lokaler Test der ArduinoJson-Speicherwiederverwendung über 10000 Zyklen zeigte nach der Aufwärmphase stabilen belegten Speicher und weniger Allokationen. Das war ein lokaler Bibliothekstest, keine 10000-Zyklen-Messung am ESP32.

Nach Upload der neuesten Optimierungen noch prüfen:

1. Hauptseite vollständig auf Desktop und Mobilgerät laden; Uhrzeit, Trends und Werte müssen weiter aktualisiert werden.
2. Betriebsarten über Web und MQTT umschalten; Urlaub separat gemäß [[Urlaubsbetrieb]] prüfen.
3. Neue Heap-Ausgangswerte nach dem Start notieren und beim nächsten Langsamwerden vergleichen.
4. Bei einem späteren OTA-Fehler die Zeile OTA oder `/ota-status` prüfen; Diagnose wird bei Neustart zurückgesetzt.

Die letzte bestätigte Auswahlreihenfolge lautet Aus, Automatikbetrieb, nur Heizung, nur Boiler, Urlaub. Der Gerätetest der neuesten Speicher-/OTA-Optimierungen und ein dokumentierter mehrtägiger Vergleich stehen noch aus.
