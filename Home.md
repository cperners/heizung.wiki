# ESP32-Heizungssteuerung

Dieses Wiki beschreibt die bestehende Heizungssteuerung und ihre Bedienung. Die Dokumentation wurde mit dem Quellcode des Commits `4ccf22b` abgeglichen. Die geregelte Restwärmefunktion ist lokal geprüft; der vollständige Gerätetest steht aus.

Die Firmware verbindet Heizungs- und Boilerregelung, Mischersteuerung, fünf Temperaturfühler, eine lokale LCD-Anzeige und eine Weboberfläche. MQTT dient zur Übertragung von Messwerten und zur Fernbedienung. Die Uhrzeit stammt aus dem Netzwerk; eine separate Hardware-RTC wird nicht benötigt.

## Inhalt

- [[Bedienung]]: Weboberfläche, Regelungsarten, Betriebsarten und Einstellungen.
- [[Restwaermebetrieb]]: Geregelte Wärmeabfuhr in Aus, Zieltemperatur und Testablauf.
- [[Urlaubsbetrieb]]: Durchgehende Raumtemperatur, Boiler aus und MQTT-Bedienung.
- [[MQTT]]: Themen, Nachrichtenformate, Befehle und JSON-Status.
- [[Sensoren-und-Fehlerverhalten]]: Fühler, Validierung und Reaktion der Ausgänge.
- [[Installation-und-Updates]]: Konfiguration, Build, OTA und lokales HTTPS.
- [[Architektur]]: Quellcodeaufteilung, Datenübergaben und Bibliotheken.
- [[Tests-und-Fehlersuche]]: Prüfabläufe und bekannte Grenzen.

## Funktionsübersicht

| Bereich | Funktion |
|---|---|
| Messwerte | Küche/Raum, Außen, Kessel, Vorlauf, Boiler und externe Kachelofentemperatur |
| Regelung | Manuell nach Raumtemperatur, manuell nach Außentemperatur oder automatisch nach Kachelofenstatus |
| Betriebsart | Aus, Automatikbetrieb, nur Heizung, nur Boiler oder Urlaub |
| Bedienung | Weboberfläche und lokale LCD-/Tastaturbedienung |
| Zeitprogramm | Tag- und Nachtbeginn mit getrennten Wunschraumtemperaturen |
| Netzwerk | WLAN, MQTT, Netzwerkzeit und OTA-Updates |
| Diagnose | Sensorfehler, Ausgangsstatus, Laufzeit, CPU-Schätzung, Speicher-/Schleifendiagnose und NTP-Abweichungen |

## Einordnung

Das Projekt ist eine individuell angepasste Steuerung. Die eingebauten Fehlerreaktionen ersetzen keine unabhängigen Temperaturbegrenzer oder eine vollständige Prüfung der Anlage. Insbesondere die Mischer-Auffahrt bei Vorlaufsensorfehler ist eine bewusst gewählte, anlagenspezifische Funktion.

Funktionstests wurden am Testgerät und am aktiven Gerät durchgeführt. Eine vollständige Prüfung aller Fehlerkombinationen und ein dokumentierter Langzeittest stehen weiterhin aus. Einzelne Ausgänge werden als geschalteter Zustand angezeigt; eine Rückmeldung der realen Pumpenbewegung oder Brennerfunktion ist nicht vorhanden.

## Neueste Ergänzungen

Die Temperatur-Kacheln enthalten die zugehörigen Ausgangssymbole. Boiler-Solltemperatur, Einschaltdifferenz, Vorlaufmaximum und Kurvensteilheit sind auf der Webseite einstellbar. Nur Boiler begrenzt die erste Mischer-Schließfahrt auf zwei Minuten und prüft nach zehn Minuten einmalig auf fehlende Vorlauf-Abkühlung. Bedienung und noch offene Gerätetests stehen auf [[Bedienung]] und [[Tests-und-Fehlersuche]].

## Aktueller Funktionsstand

Neu ist die geregelte Restwärmeabfuhr in Aus mit Brennersperre und gespeicherter Zieltemperatur von 30 bis 40 °C (Standard 35 °C). Hinzu kommen die getrennte 30-Grad-Heizkreisfreigabe bei Außentemperaturregelung, 21 Minuten Gültigkeit für Kachelofenmeldungen sowie die WLAN-/Neustartdiagnose. Die neue Restwärmefunktion ist lokal gebaut und geprüft, der vollständige Gerätetest steht aus. Siehe [[Restwaermebetrieb]].

Die Raumregelung prüft nun auch bei fehlender Kesselfreigabe, ob ein gültiger Raumwert den Sollwert erreicht hat. Dies kann eine laufende Pumpenanforderung beenden, ohne eine zusätzliche Abschaltung allein wegen niedriger Kesseltemperatur einzuführen. Ein neuer Start benötigt weiterhin die bisherige Kesselfreigabe. Der Parallelbetrieb bleibt erhalten; Details auf [[Bedienung]].

## Raumwärmebedarf mit geregeltem Vorlauf

In Automatik und Nur Heizung bestimmt bei Raumregelung die Raumtemperatur weiterhin den Bedarf. Während die Pumpe läuft, regelt der Mischer den Vorlauf nach Heizkurve. Ein gültiger Außenfühler ist nun auch für diese Kombination erforderlich. Neue Pumpenstarts bleiben an die bisherige Kesselfreigabe gebunden. Der Parallelbetrieb mit dem Boiler bleibt erhalten.

Normale Mischerimpulse haben jetzt eine unabhängige Zeitfrist und eine Ruhezone von ±0,5 °C. Die Vorlauf-Kachel zeigt Sollwert und Ist-Soll-Differenz. Die normale Boilerladung wird bei Kesseltemperatur höchstens Boilertemperatur auch dann unterbrochen, wenn die übrige Ladeprüfung übersprungen wird. Die lokalen Tests und der Build waren erfolgreich; der vollständige Gerätetest dieser Ergänzungen ist offen.
