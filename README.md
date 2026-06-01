# PhishGuard XDR

**Enterprise Email Threat Detection Platform**

---

## What Is This?

PhishGuard XDR is a multi-layered phishing email analysis platform that goes beyond simple AI classification. Instead of treating phishing detection as a binary yes/no problem, it dissects every email like a security analyst would — examining sender authentication, URL reputation, domain intelligence, and linguistic patterns — then produces an **explainable risk score** backed by concrete evidence.

## Why Does This Matter?

Phishing remains the #1 initial access vector in cyberattacks. Over 90% of successful breaches begin with a phishing email. Most detection tools return a label — *phishing* or *safe* — with no justification. Security teams need to know **why** an email is suspicious so they can act on it, triage it, and learn from it. PhishGuard XDR provides that transparency.

## How It Works

```
.eml Upload
    ↓
Email Parser (headers, body, attachments metadata)
    ↓
Analysis Engine
 ├── Header Analyzer    → SPF / DKIM / DMARC validation
 ├── URL Analyzer       → link extraction, suspicious pattern detection
 ├── Domain Analyzer    → domain age, typosquatting, TLD risk
 └── Content Analyzer   → urgency keywords, social engineering patterns
    ↓
Risk Scoring Engine → weighted score + evidence list
    ↓
PostgreSQL (persistent storage, analytics)
    ↓
React Dashboard (visualize threats, review history)
```

## Tech Stack

| Layer      | Technology          |
|------------|---------------------|
| Backend    | Python · FastAPI    |
| Frontend   | React · Tailwind CSS|
| Database   | PostgreSQL          |
| DevOps     | Docker              |

## Planned Roadmap

- **v1** — Email parsing, header analysis, URL/domain/content analysis, risk scoring, dashboard
- **v2** — Threat intelligence feed integration (OpenPhish, URLHaus), Redis caching
- **v3** — DistilBERT-based AI classification, IOC extraction, bulk analysis

## Project Structure

```
phishguard-xdr/
├── backend/         # FastAPI application, analysis engine, database models
├── frontend/        # React dashboard
├── docs/            # Architecture decisions, API specs, threat model
└── README.md
```

## License

MIT
