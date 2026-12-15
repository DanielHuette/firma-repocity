[English](README.md) · **Deutsch**

# RepoCity – so läuft die Firma

RepoCity bringt KI in kleine und mittlere Betriebe: Abläufe, die von selbst laufen, Webseiten, Sichtbarkeit bei Google und in KI-Assistenten, Marketing und Schulung. Die Firma arbeitet selbst so, wie sie es ihren Kunden anbietet.

Dieses Repository zeigt das als Organigramm: jeder Bereich der Firma mit den Abläufen, die heute tatsächlich auf dem eigenen Server laufen, und jede Stelle, an der ein Mensch entscheidet.

**Ansehen:** https://organigramm.repocity.io

[![Startbild](bilder/start-de.jpg)](https://organigramm.repocity.io)

## Kennzahlen

Stand 15.12.2026, erfasst direkt aus dem Server:

| | |
|---|---|
| Abläufe, die automatisch laufen | 38 |
| Gebaut, noch nicht eingeschaltet | 18 |
| Fehlen noch, werden umgesetzt | 8 |
| Freigaben durch einen Menschen (Human-in-the-loop) | 21 |

![Kennzahlen](bilder/kennzahlen-de.jpg)

## Organigramm

Geschäftsführung, darunter die Steuerungszentrale, darunter acht Bereiche. Goldene Strahlen zeigen, wo etwas läuft; graue Linien führen zu Bereichen, in denen noch nichts eingeschaltet ist.

![Organigramm](bilder/organigramm-de.jpg)

## Steuerungszentrale

Alle Meldungen der Firma laufen hier zusammen: am Rechner als Dashboard, unterwegs als Push-Nachricht mit Knöpfen zum Freigeben oder Ablehnen. Dazu gehören die Sprachassistentin Mia, die Telefonassistentin und die Kommandozentrale. Die Ansicht zeigt den Aufbau mit Platzhaltern, keine echten Daten.

![Steuerungszentrale](bilder/steuerungszentrale-de.jpg)

## Ein Bereich im Detail

Jeder Bereich zeigt seine Abläufe mit Stand, Auslöser und – wo ein Mensch entscheidet – dem Zeichen „Human-in-the-loop“ samt der Entscheidung, die dort fällt.

![Bereich Finanzen](bilder/bereich-finanzen-de.jpg)

## Aufbau

- **Ein eigener Server** bei Hostinger. Alles läuft dort, auch Tests; GitHub dient nur als Ablage.
- **n8n** (selbst betrieben) für Abläufe zwischen Postfach, Kundenverwaltung, Webseiten und Berichten, mit einem Fehler-Ablauf, der jede Störung meldet.
- **PostgreSQL** mit zeitgesteuerten Abläufen für Mahnwesen, Abo-Rechnungen, Nachfassen, Bewertungsanfragen und Erinnerungen.
- **Kundenverwaltung und Kundenbereich** als eigene Webanwendungen: Angebote, Verträge, Rechnungen, Freigaben durch den Kunden.
- **Freigaben** als eigene Datensätze; die Steuerungszentrale schickt sie als Push-Nachricht und nimmt die Entscheidung entgegen.
- **Telefonassistentin** mit LiveKit, Spracherkennung (Whisper) und Stimme lokal auf dem Server.
- **Diese Seite**: eine einzelne HTML-Datei mit SVG-Strahlen und einem WebGL-Wassereffekt (three.js) auf dem Logo, Deutsch und Englisch.

## Filme

| Einstiegsfilm | Mehr Zeit |
|---|---|
| [![Einstiegsfilm](filme/einstiegsfilm.jpg)](filme/einstiegsfilm.mp4) | [![Mehr Zeit](filme/mehr-zeit.jpg)](filme/mehr-zeit.mp4) |
| Ein Tag in verschiedenen Betrieben, 66 Sekunden | Mehr Zeit für Familie und Freunde, 51 Sekunden |

## Selbst starten

```bash
git clone https://github.com/DanielHuette/firma-repocity.git
cd firma-repocity/web
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.

## Lizenz

Code unter der MIT-Lizenz. Schriften Inter und JetBrains Mono unter der SIL Open Font License, three.js unter der MIT-Lizenz. Logo, Bilder und Filme gehören RepoCity.
