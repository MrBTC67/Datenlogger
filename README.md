# Datenlogger

ESP32 mit SHT3x misst alle 10 Minuten Temperatur, Luftfeuchte, Taupunktabstand und Akkuspannung und sendet die Werte an eine Firebase Realtime Database.

**Handy-Seite:** https://mrbtc67.github.io/Datenlogger/

Beim ersten Öffnen die Adresse der eigenen Datenbank eintragen; sie wird nur auf diesem Gerät gespeichert.

## Dateien

- `index.html` – Anzeige mit Messreihen-Auswahl, aktuellen Werten und Diagrammen
- `Datenlogger_ohne_Zugangsdaten.py` – MicroPython-Programm (ESP32). Vor dem Aufspielen WLAN-Name, Passwort und Datenbank-Adresse eintragen.
