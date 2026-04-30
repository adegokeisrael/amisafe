# AmiSafe — Community AI Harm Reporting Platform

> Africa AI Safety Prize 2026 · Track I: Community-Level Monitoring of AI Harms in Africa

AmiSafe is a privacy-first, multilingual system that enables African internet users to capture, annotate, and anonymously report AI-generated harms — via a browser extension and a WhatsApp companion bot — feeding a structured intelligence database for researchers, civil society, and regulators.

---

## Architecture Overview

```
extension/          Browser extension (Chrome + Firefox, Manifest V3)
bot/                WhatsApp companion bot (whatsapp-web.js)
api/                REST API backend (Node.js + Express + PostgreSQL)
dashboard/          Public aggregates dashboard (React + Vite)
shared/             Harm taxonomy, language configs (shared across all packages)
```

---

## Quick Start

### Prerequisites
- Node.js ≥ 18
- Docker + Docker Compose
- A Chromium-based browser for extension development

### 1 — Clone and install
```bash
git clone https://github.com/your-org/amisafe.git
cd amisafe
npm install            # installs root workspace deps
npm run install:all    # installs deps in all packages
```

### 2 — Environment setup
```bash
cp api/.env.example api/.env
cp bot/.env.example bot/.env
# Edit both files with your credentials
```

### 3 — Start services (Docker)
```bash
docker-compose up -d
# PostgreSQL on :5432, API on :3001, Dashboard on :5173
```

### 4 — Run database migrations
```bash
npm run db:migrate
```

### 5 — Load the browser extension
1. Open `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** → select the `extension/` folder

### 6 — Start the WhatsApp bot
```bash
cd bot && npm start
# Scan the QR code with your WhatsApp
```

---

## Privacy Architecture

All reports pass through four mandatory privacy layers **before leaving the device**:

| Layer | Mechanism | What it removes |
|---|---|---|
| EXIF strip | Canvas re-render | GPS, device model, timestamp |
| NER anonymisation | Compromise NER (API-side) | Names, phone numbers, addresses |
| Pseudo-ID | AES-GCM rotating key | Link between reports and identity |
| Local encrypt | AES-256-GCM | All content encrypted at rest |

**No account, email, or phone number is required at any point.**

---

## Harm Taxonomy

Eight categories, fully localised in Hausa, Yoruba, Igbo, Swahili, Amharic, Somali, Zulu, and Nigerian Pidgin. See `shared/harm-taxonomy.json`.

| ID | English label |
|---|---|
| `deepfake` | Fake image or video |
| `misinformation` | False information |
| `discrimination` | Unfair treatment by AI |
| `harassment` | Harassment or intimidation |
| `financial_harm` | Financial harm |
| `health_misinfo` | Health misinformation |
| `privacy_violation` | Privacy violation |
| `other` | Other harm |

---

## Disclosure Levels

Users choose one of three options before any submission:

- **Keep private** — report encrypted and stored locally only; never transmitted
- **Anon research** — pseudonymous, stripped of all identifiers; contributes to the research database
- **Verified partner** — optional named share with a vetted civil society partner organisation

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/reports` | Submit a harm report |
| `GET` | `/api/reports/stats` | Aggregate statistics (public) |
| `GET` | `/api/patterns` | Clustered pattern signals |
| `GET` | `/api/patterns/:id` | Single pattern detail |
| `POST` | `/api/admin/signal` | Generate safety signal report (partner-only) |

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit with conventional commits: `git commit -m "feat: add Amharic UI strings"`
4. Open a pull request

Please read `CONTRIBUTING.md` before submitting. All contributions must comply with the Ethics Code of Conduct in `ETHICS.md`.

---

## Licence

Apache 2.0 — see `LICENSE`.

Community-generated data remains the property of the communities that produced it.
