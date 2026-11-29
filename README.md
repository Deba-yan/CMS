# Conference Management System

A lightweight Flask + SQLite prototype that implements the core functional requirements of a conference management platform.

Authors can submit papers, reviewers can evaluate them, admins can manage conferences and make decisions, and participants can register and pay — all from a single web application.

---

## Features

| SRS | Requirement | Location |
|-----|-------------|----------|
| 1.1 / 1.2 | User registration & login | `/register`, `/login` |
| 1.3 | Conference creation | `/conferences` (admin) |
| 1.4 | Paper submission | `/submit` (author) |
| 1.5 | Paper review | `/reviews` (reviewer) |
| 1.6 | Paper decision + reviewer assignment | `/paper/<id>` (admin) |
| 1.7 | Participant registration | `/conferences` → Register |
| 1.8 | Payment | `/registrations` → Pay now |
| 1.9 | Schedule (with conflict detection) | `/schedule` |
| 1.10 | Notifications | Bell icon / admin broadcast |
| 1.11 | Reports | `/reports` (admin) |

---

## Tech Stack

- **Backend:** Flask
- **Database:** SQLite
- **Frontend:** Server-rendered templates 
- **Auth:** Session-based role authentication

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the application

```bash
python app.py
```

Open [CMS](https://cms-1avp.onrender.com/login) in your browser.

---

## Demo Accounts

All accounts use the password: **`demo123`**

| Role | Email |
|------|-------|
| Admin | `admin@demo.com` |
| Author | `author@demo.com` |
| Reviewer | `reviewer@demo.com` |
| Reviewer 2 | `reviewer2@demo.com` |
| Participant | `participant@demo.com` |

---

## Payment Testing

- Use **any 16-digit card number**
- Cards ending in **`0000`** simulate a payment failure
- All other cards simulate a successful payment

---

## Project Structure (typical)

```
.
├── app.py                 # Application entry point
├── requirements.txt
├── README.md
├── instance/              # SQLite database (auto-created)
├── static/                # CSS / JS / assets
└── templates/             # Jinja2 templates
```

---

## Roles & Capabilities

| Role | Capabilities |
|------|--------------|
| **Admin** | Create conferences, assign reviewers, make accept/reject decisions, send notifications, view reports |
| **Author** | Submit papers, view review status |
| **Reviewer** | Review assigned papers, submit scores/comments |
| **Participant** | Register for conferences, complete payment |

---

## Notes

- This is a **prototype** intended for demonstration and academic evaluation of the SRS.
- Data is stored in a local SQLite database and will be reset if the database file is deleted.
- No real payment gateway is integrated — payment outcomes are simulated.

---

## License

For educational / prototype use only.

Owner : [Debayan kundu](https://github.com/Deba-yan)
