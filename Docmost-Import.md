# Docmost-Import

Die Dokumentation liegt ohne produktive Zugangsdaten und ohne Firmware-Dateien in zwei Varianten vor:

- [Eine zusammenhängende Markdown-Datei](https://github.com/cperners/heizung/blob/4b77fc9e655f85e7762501dca113b6dcc24dcf26/docs/docmost/ESP32-Heizung-Docmost.md): vollständiges Projekt in einer Docmost-Seite.
- [ZIP mit zwölf Markdown-Kapiteln](https://github.com/cperners/heizung/blob/4b77fc9e655f85e7762501dca113b6dcc24dcf26/docs/docmost/ESP32-Heizung-Docmost-Kapitel.zip): getrennte Seiten für Überblick, Bedienung, Anmeldung/Netzwerk, Urlaub, Restwärme, MQTT, Sensoren, Installation, Architektur und Tests.
- [Import-Anleitung](https://github.com/cperners/heizung/blob/4b77fc9e655f85e7762501dca113b6dcc24dcf26/docs/docmost/README.md).

Die Dateien auf GitHub über **Raw** beziehungsweise **Download raw file** herunterladen.
In Docmost im gewünschten Bereich neben **Pages** das Menü **… → Import pages** öffnen.
Für die Gesamtdokumentation **Markdown** wählen; für einzelne Kapitel **Import zip file**.
Nur eine Variante importieren, wenn keine doppelten Inhalte gewünscht sind.
Diese Möglichkeiten sind in der [offiziellen Docmost-Anleitung](https://docmost.com/docs/user-guide/import-export) beschrieben; die vorhandene Installation muss sie unterstützen.

Verweise zwischen Kapiteln führen zum GitHub-Wiki und werden beim Import nicht automatisch
zu Verweisen auf die neu erzeugten Docmost-Seiten. Die Dateien enthalten auch die
Hinweise zu noch offenen Gerätetests. Stand des Exports: 1. November 2026.

Die aktuellen Ergaenzungen gibt es auch separat als [Markdown-Datei](https://github.com/cperners/heizung/blob/4b77fc9e655f85e7762501dca113b6dcc24dcf26/docs/docmost/Heizkurve-und-MQTT-Schaltereignisse.md), inklusive Node-RED-Funktion.
