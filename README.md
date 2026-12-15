**English** · [Deutsch](README.de.md)

# RepoCity – how the company runs

RepoCity brings AI to small and mid-sized businesses: processes that run by themselves, websites, visibility on Google and in AI assistants, marketing and training. The company itself works the way it offers its customers.

This repository shows that as an org chart: every part of the company with the processes that actually run on its own server today, and every point where a person decides.

**Live:** https://organigramm.repocity.io

[![Start screen](bilder/start-en.jpg)](https://organigramm.repocity.io)

## Key figures

As of 15 Dec 2026, taken directly from the server:

| | |
|---|---|
| Processes running automatically | 38 |
| Built, not switched on yet | 18 |
| Still missing, being built | 8 |
| Approvals by a human (human-in-the-loop) | 21 |

![Key figures](bilder/kennzahlen-en.jpg)

## Org chart

Management, then the control centre, then eight areas. Golden beams show where something is live; grey lines lead to areas where nothing is switched on yet.

![Org chart](bilder/organigramm-en.jpg)

## Control centre

Every company notification comes together here: as a dashboard at the desk, as a push notification with approve and reject buttons on the go. It includes the voice assistant Mia, the phone assistant and the command centre. The view shows the layout with placeholders, no real data.

![Control centre](bilder/steuerungszentrale-en.jpg)

## One area in detail

Each area lists its processes with status, trigger and – where a person decides – the "Human-in-the-loop" badge with the decision made there.

![Finance area](bilder/bereich-finanzen-en.jpg)

## How it is built

- **One own server** at Hostinger. Everything runs there, tests included; GitHub only holds the code.
- **n8n** (self-hosted) for processes between inbox, CRM, websites and reports, with an error workflow that reports every failure.
- **PostgreSQL** with scheduled routines for dunning, subscription invoices, follow-ups, review requests and reminders.
- **CRM and customer area** as separate web applications: quotes, contracts, invoices, approvals by the customer.
- **Approvals** as their own records; the control centre sends them as push notifications and takes the decision.
- **Phone assistant** with LiveKit, speech recognition (Whisper) and voice running locally on the server.
- **This page**: a single HTML file with SVG beams and a WebGL water effect (three.js) on the logo, in German and English.

## Films

| Intro film | More time |
|---|---|
| [![Intro film](filme/einstiegsfilm.jpg)](filme/einstiegsfilm.mp4) | [![More time](filme/mehr-zeit.jpg)](filme/mehr-zeit.mp4) |
| A day in different businesses, 66 seconds (German) | More time for family and friends, 51 seconds (German) |

## Run it yourself

```bash
git clone https://github.com/DanielHuette/firma-repocity.git
cd firma-repocity/web
python3 -m http.server 8000
```

Then open http://localhost:8000.

## License

Code under the MIT License. Fonts Inter and JetBrains Mono under the SIL Open Font License, three.js under the MIT License. Logo, images and films belong to RepoCity.
