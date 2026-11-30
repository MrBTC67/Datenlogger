# Datenlogger

ESP32 mit SHT3x misst alle 10 Minuten Temperatur, Luftfeuchte, Taupunktabstand und Akkuspannung und sendet die Werte an eine Firebase Realtime Database.

**Handy-Seite:** https://mrbtc67.github.io/Datenlogger/

Die Seite zeigt die Messdaten ohne Eingabe an, mit den Zeiträumen 1 h, 4 h, 12 h, 24 h, 3 Tage und Alles. Unter „Dateien löschen“ lassen sich Messreihen (mit Zeitstempel) einzeln oder per Häkchen mehrere auswählen und nach einer Rückfrage endgültig entfernen.

## Dateien

- `index.html` – Anzeige mit Messreihen-Auswahl, aktuellen Werten und Diagrammen
- `Datenlogger_ohne_Zugangsdaten.py` – MicroPython-Programm (ESP32). Vor dem Aufspielen WLAN-Name, Passwort und Datenbank-Adresse eintragen.
