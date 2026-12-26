# JobMatch

A two-sided hiring platform built around mutual interest.

Job seekers swipe through job postings. Recruiters review the candidates who liked their jobs and swipe on them in turn. When both sides say yes, it's a match and the recruiter gets the candidate's contact details.

> **Work in progress.** Registration, login and basic job endpoints work. Profiles, swiping, matching and the frontend are not built yet.

## How it will work

```
Seeker likes a job -> appears in that job's candidate queue
Recruiter likes the seeker back -> match -> contact details unlocked
```

- Recruiters only see candidates who liked their job, never the whole user base.
- Contact details stay hidden until there is a match.
- A profile has to be complete before you can swipe.
- One swipe per job or candidate.

## Status

| Feature | Status |
|---|---|
| Registration and login (JWT) | Working, being refined |
| Job create, read, update, delete | Working, access control not added yet |
| Profiles, picture and resume uploads | Planned |
| Swiping and matching | Planned |
| React frontend | Planned |

The job endpoints don't require a login yet, so don't expose the API publicly.

## Stack

- **Backend:** FastAPI, SQLAlchemy 2.0, PostgreSQL
- **Auth:** JWT (PyJWT), Argon2 password hashing (pwdlib)
- **Frontend (planned):** React, TypeScript, Vite, Tailwind CSS

## Running it locally

You need Python 3.12+ and PostgreSQL. The commands are for Windows PowerShell.

**1. Create the database**

```sql
CREATE DATABASE jobmatch;
```

**2. Install the dependencies**

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
```

**3. Create `backend/.env`**

```
DATABASE_URL=postgresql://postgres:<password>@localhost/jobmatch
SECRET_KEY=<your key>
ALGORITHM=HS256
TOKEN_EXPIRE_MINUTES=30
```

Generate a secret key with:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

**4. Start the server**

```powershell
cd backend
uvicorn app.main:app --reload
```

The API runs at http://127.0.0.1:8000, with interactive docs at http://127.0.0.1:8000/docs. Tables are created on startup.

## Current endpoints

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login` |
| Users | `GET /users/{id}` |
| Jobs | `GET /jobs/`, `POST /jobs/`, `GET /jobs/{id}`, `PUT /jobs/{id}`, `DELETE /jobs/{id}` |

Login takes form data, with the email in the `username` field.

## Project structure

```
backend/
├── app/
│   ├── main.py       # app setup and routers
│   ├── database.py   # engine, session, Base
│   ├── auth/         # password hashing, JWT, current user
│   ├── models/       # SQLAlchemy tables
│   ├── schemas/      # Pydantic request/response models
│   └── routes/       # one router per resource
└── requirements.txt
frontend/             # planned
```
