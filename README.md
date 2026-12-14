# Stilmittel-Memory

Ein Memory-Spiel zum Lernen der rhetorischen Stilmittel (Deutsch). Du musst jeweils das Stilmittel und die passende Karte finden, also das Beispiel oder die Definition.

**Spielen:** https://sandrostr.github.io/stilmittel-memory/

## Features
- 30 Stilmittel mit eigenen Beispielen und Definitionen
- 3 Schwierigkeitsstufen: Normal, Schwer, Profi
- 6 bis 15 Paare
- Farbhilfe: Paare haben dieselbe Farbe und dasselbe Symbol
- 2 Spieler an einem Gerät
- Online-Multiplayer mit Lobby-Code, QR-Code und Einladungslink
- 3, 5 oder 7 Runden mit Scoreboard, Champion am Ende

## Online spielen
Der Host geht auf **Online spielen → Lobby erstellen** und wählt die Einstellungen. Die anderen treten dann auf eine dieser Arten bei:
- über den Link
- über den QR-Code
- über den 5-stelligen Code unter **Beitreten**

Die Lobby läuft über eine Firebase Realtime Database. Deshalb funktioniert sie auf jedem Gerät, egal ob iPhone, Android, Mac oder PC, im WLAN und mit Mobildaten. Wer die Seite neu lädt oder kurz die App wechselt, kommt automatisch wieder ins Spiel. Ist ein Spieler offline, wird er übersprungen.
