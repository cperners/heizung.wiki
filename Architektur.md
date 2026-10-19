# Architektur

## Datenfluss

```text
Sensoren / MQTT / Webeingaben
              ↓
       Hauptschleife
              ↓
  Messwertprüfung und Regelungslogik
              ↓
 Sensorsperren / Pumpennachlauf / Mischer
              ↓
      Geschaltete Ausgänge
              ↓
 LCD / MQTT-Status / Web-Status-Snapshot
```

Die Darstellung vereinfacht den Ablauf. Netzwerk-Callbacks und NTP-Diagnose haben eigene Ausführungskontexte. Einstellaufträge werden gezielt an die Hauptschleife übergeben, um direkte konkurrierende Änderungen zu reduzieren.

## Quellcodeaufteilung

`src/main.cpp` bindet Bibliotheken, öffentliche Schnittstellen und Firmwareabschnitte ein.

| Eigenständiges Modul | Aufgabe |
|---|---|
| `src/web/page.cpp` | HTML, CSS und JavaScript |
| `src/diagnostics/cpu_load.cpp` | Grobe CPU-Schätzung je Kern |
| `src/ntp_diagnostics/ntp_diagnostics.cpp` | Separate NTP-Diagnose |

Die Dateien unter `src/firmware/` sind `.inc`-Implementierungsabschnitte: `shared_state`, `runtime_support`, `setup`, `loop`, `web_status`, `web_handlers`, `network`, `mqtt`, `clock`, `uptime`, `sensor_reading`, `sensor_bus`, `heating`, `mixer`, `lcd_menu`, `lcd_display` und `serial_console`.

Sie werden in derselben Übersetzungseinheit eingebunden und teilen weiterhin globale Variablen. Die Struktur trennt Zuständigkeiten sichtbar, ist aber noch keine vollständig unabhängige Modularchitektur. `.inc`-Dateien dürfen nicht einfach zusätzlich als `.cpp` kompiliert werden.

## Webstatus und Eingaben

Die Hauptschleife erzeugt ungefähr einmal pro Sekunde einen JSON-Snapshot. Der Webserver liefert dessen Kopie aus. Die Webseite fragt diesen einmal pro Sekunde ab; eine noch laufende Anfrage verhindert eine zweite gleichzeitige Anfrage.

Wunschtemperaturen und Zeiten werden in der Hauptschleife gespeichert. Eine Anfragekennung ordnet die Speicherbestätigung zu. Änderungen an Regelungsart und Kachelofen-Schaltschwellen werden ebenfalls kontrolliert übergeben. Die Speicherbestätigung der Wunschtemperaturen ist nicht mit der MQTT-Befehlsantwort gleichzusetzen.

## CPU-Schätzung und Laufzeit

Die Laufzeit im Web basiert auf einem 64-Bit-Zeitgeber. Die CPU-Anzeige beobachtet Leerlauf je Kern und mittelt über fünf Sekunden. Sie zeigt Abschnitte ohne beobachteten Leerlauf, keine exakte CPU-Zeitmessung. Kurze Rechenarbeit innerhalb eines Abschnitts kann unterschätzt werden. Die Framework-Laufzeitstatistik ist in diesem Build nicht aktiviert.

## Speicherung

Temperaturen, Zeitprogramm und weitere Bestandsparameter werden in EEPROM-emulierter Speicherung abgelegt. Bei ungültigen gespeicherten Einstellungen werden vorhandene Standardwerte verwendet. Die Tagesbasis des Gaszählers verwendet Preferences. Nicht jede historische MQTT-Einstellung hat dieselbe geprüfte Speichertransaktion wie das neue Webformular.

## Bibliotheken

| Bibliothek | Konfiguration |
|---|---|
| ElegantOTA | 4.0.0, asynchroner Betrieb |
| ESPAsyncWebServer | 3.12.1 |
| AsyncTCP | 3.5.0 |
| ArduinoJson | 7.4.3 |
| OneWire | 2.3.8 |
| AsyncMqttClient | Bereich `^0.9.0` |
| Keypad, Ticker | In PlatformIO ohne feste Versionsangabe |
| LCD-/I2C-Tastaturbibliotheken | Lokale Dateien mit bestehenden Hardwareanpassungen |

Diese Angaben beschreiben die Projektkonfiguration, nicht eine Aussage über die aktuell neueste Veröffentlichung jeder Bibliothek. Ungebundene Versionsangaben können bei einer Neuinstallation andere Versionen ergeben.

## Ergänzte Laufzeitdiagnose

`src/firmware/runtime_diagnostics.inc` erfasst Speicherzustand und Schleifenabstände. Die Hauptschleife aktualisiert die Werte; Webstatus und MQTT lesen diese Diagnose. Speicherwerte werden ungefähr einmal pro Sekunde mit derselben Heap-Kategorie `MALLOC_CAP_8BIT` abgerufen.

Die Mischerabschaltung in Aus ist ein nicht blockierender Zustand in `mixer.inc`, der in jeder Hauptschleife vor der normalen Mischerbehandlung aktualisiert wird. Restwärme-Wartephase und Fahrzeit sind getrennt. Die beiden Parameter stehen in `config.h`.

Der Kachelofen-Timeout ist aktuell noch als 16-Minuten-Konstante in `shared_state.inc` definiert. Eine spätere Auslagerung nach `config.h` wurde vorgemerkt und ist noch nicht umgesetzt.

## Optimierung von Webausgabe und MQTT

`web_page_response.inc` erzeugt eine Antwort mit festgehaltenen Platzhalterwerten. `src/web/template_stream.h` liefert die rund 23 KB große HTML-Vorlage abschnittsweise aus. Es werden ausschließlich bekannte Tokens ersetzt; Prozentzeichen in CSS, JavaScript und Werten bleiben erhalten. Eine vollständige HTML-String-Kopie pro Anfrage entfällt.

Webstatus und MQTT behalten ihre JSON-Dokumente und Variant-Speicherpools zwischen Zyklen. Bei einem Allokationsfehler wird das jeweilige Dokument zur Erholung zurückgesetzt. Das verringert Speicherbewegungen, ist aber kein Beweis, dass die Langzeitverzögerung behoben ist. Die dauerhaft gehaltenen Pools verändern die Speicher-Ausgangswerte gegenüber der Vorversion.

`ota_diagnostics.inc` beobachtet die ElegantOTA-Callbacks und ergänzt in der Hauptschleife Fehler-/Fortschrittsinformationen. Ein eigener Mutex schützt die Momentaufnahme. Es werden keine automatischen Abbrüche oder zusätzlichen Neustarts ausgelöst. Die Heizungs- und Fehlersperrlogik wurde durch diese Optimierung nicht verändert.

Betriebsarten verwenden für Web und alle sechs MQTT-Modusbefehle `applyOperatingMode()`. Die älteren LCD-Einstellwege sind damit nicht vollständig vereinheitlicht. Die Struktur bleibt eine Mischung eigenständiger Module und gemeinsam eingebundener Implementierungsabschnitte.

## Web-Einstellungen und Ausgangssymbole

Boiler-Solltemperatur/Einschaltdifferenz und Vorlaufmaximum/Kurvensteilheit werden als getrennte, begrenzte Anfragen unter dem vorhandenen kritischen Abschnitt übernommen. Die Hauptschleife speichert das jeweilige Wertepaar zuerst und ändert die Laufzeitwerte nur bei Erfolg. Bei Fehler wird der EEPROM-Puffer auf die bisherigen Werte zurückgesetzt. Anfragen nutzen eindeutige Kennungen und den bestehenden Ergebnisring mit acht Plätzen; offene Ergebnisse werden nicht überschrieben. Alte Clients können die zusätzlichen Parameter weglassen.

Die Boiler-Differenz wird nur mit zwei gültigen Sensoren angezeigt. Ausgangssymbole verwenden die vorhandenen fünf Ausgangszustände der gemeinsamen Web-Statusabfrage. Die Symbole sind lokal eingebettete SVGs; zusätzliche Icon-Abfragen werden nicht benötigt.

`updateMischerBoilerMode()` betreut in jeder Schleife die einmalige Boiler-Schließfahrt. Nach Abschluss der ersten Fahrt werden Referenztemperatur und Wartebeginn gespeichert. Nach zehn Minuten entscheidet ein einmaliger Vergleich über genau eine Nachfahrt. Der Abschluss bleibt bis zum nächsten Eintritt gespeichert, damit ein Timerüberlauf keine neue Fahrt startet. Beim Übergang nach Aus bleiben dessen bereits gesetzte Ausgänge erhalten. Sensorfehlerlogik hat Vorrang.
