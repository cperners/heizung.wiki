# ESP32-Heizungssteuerung

Dieses Wiki beschreibt die bestehende Heizungssteuerung und ihre Bedienung. Die Dokumentation wurde mit dem Quellcode des Commits `e2a5c61` abgeglichen; Stand: 19. Oktober 2026.

Die Firmware verbindet Heizungs- und Boilerregelung, Mischersteuerung, fünf Temperaturfühler, eine lokale LCD-Anzeige und eine Weboberfläche. MQTT dient zur Übertragung von Messwerten und zur Fernbedienung. Die Uhrzeit stammt aus dem Netzwerk; eine separate Hardware-RTC wird nicht benötigt.

## Inhalt

- [[Bedienung]]: Weboberfläche, Regelungsarten, Betriebsarten und Einstellungen.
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
