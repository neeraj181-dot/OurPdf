<div align="center">

# OurPDF

**A document and image workspace for editing, converting and organizing files.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Vite](https://img.shields.io/badge/Vite-Frontend-646CFF?logo=vite)](https://vite.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue)](LICENSE)

[Open the website](https://ourpdf-ochre.vercel.app/) · [Report an issue](https://github.com/neeraj181-dot/OurPdf/issues)

</div>

> The website is hosted on Vercel. The separate Python API and production storage must be configured for server-side features to work. Until the live integration is verified, use only non-sensitive sample files.

## Features

| Area | Tools |
| --- | --- |
| PDF editing | Create and edit documents, annotate, draw, sign and fill forms, watermark and add page numbers |
| PDF organization | Merge, split, reorder, rotate, duplicate, delete and crop pages |
| Conversion | Word ↔ PDF, PDF → Excel/PowerPoint, images → PDF |
| PDF utilities | Compression, OCR and text extraction, search, redaction, password protection and unlocking with an authorized password |
| Image studio | Crop, resize, rotate, flip, compress, convert formats and trace images to SVG |
| Accounts | Registration, sign-in, document storage and processing history when configured |

Some tools operate in the browser; others upload documents to the backend for processing. OCR and AI features can require additional server dependencies and API configuration. Review applicable privacy requirements before uploading confidential files.

## Architecture

```text
OurPdf/
├── frontend/       React 19 · TypeScript · Vite · Tailwind CSS
│   └── src/        UI, editors, tool workspaces, API client
├── backend/        FastAPI · Python · SQLAlchemy · Alembic
│   ├── app/        API routes, PDF services, authentication, models
│   └── requirements.txt
└── README.md
```

The Vercel frontend sends HTTP requests to the Render API. The backend uses PyMuPDF and other document-processing packages; it supports a configured PostgreSQL database and a SQLite local-development option.

## Run locally

Prerequisites: Git, Node.js (a version supported by the frontend dependencies), and Python 3.

```powershell
git clone https://github.com/neeraj181-dot/OurPdf.git
cd OurPdf
```

### 1. Backend

Open PowerShell in the repository.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env`. For an isolated **local demo only**, configure a fresh SQLite database:

```dotenv
DATABASE_URL=sqlite:///./local-dev.db
SECRET_KEY=replace_with_a_unique_random_secret
FRONTEND_URL=http://localhost:3000
ALLOWED_ORIGINS=["http://localhost:3000","http://127.0.0.1:3000"]
```

For PostgreSQL, supply your own authorized connection URL and apply the existing Alembic migrations as appropriate. Never commit your actual settings or API keys. For AI-based tools, supply an authorized `AI_API_KEY` and supported model in the backend environment.

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

API: <http://127.0.0.1:8000/docs> · Health check: <http://127.0.0.1:8000/api/health>

### 2. Frontend

Open a second terminal in the repository.

```powershell
cd frontend
npm ci
```

Set `VITE_API_URL=http://127.0.0.1:8000/api` in `frontend/.env.local`.

```powershell
npm run dev
```

Open <http://localhost:3000>.

## Deployment

Deploy the two directories as separate services.

### Render — Python backend

| Setting | Value |
| --- | --- |
| Source | This repository, `main` |
| Runtime | Python |
| Root directory | `backend` |
| Build command | `pip install -r requirements.txt` |
| Start command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |
| Health check | `/api/health` |

Configure the following environment variables in Render:

- `FRONTEND_URL`: the exact Vercel origin.
- `ALLOWED_ORIGINS`: a JSON array, e.g. `["https://ourpdf-ochre.vercel.app"]` (include only authorized frontends).
- `SECRET_KEY`: a newly generated, strong secret. **Do not use the development default.**
- `DATABASE_URL`: a database connection URL for your own PostgreSQL database, or a fresh SQLite path for a disposable demo.
- `AI_API_KEY` and `AI_MODEL_NAME`: optional; required for features using the configured AI provider.

Verify `https://<your-render-service>.onrender.com/api/health` returns `{"status":"ok"}` before connecting the frontend.

### Vercel — React frontend

| Setting | Value |
| --- | --- |
| Framework preset | Vite |
| Root directory | `frontend` |
| Build command | `npm run build` |
| Output directory | `dist` |

Set the **Production** environment variable:

```dotenv
VITE_API_URL=https://<your-render-service>.onrender.com/api
```

Redeploy the frontend after changing the variable because Vite embeds it at build time. Do not put backend secrets in any `VITE_*` environment variable.

### Production considerations

- Use persistent database and file storage before offering saved documents to real users. Temporary Render instance storage may be lost on redeploy or restart.
- Do not use the existing development database, test documents, or virtual environments as production data.
- Browser-side conversion and backend processing are distinct. Linux-specific deployment dependencies for OCR or conversion must be verified; some Word conversion paths use Windows-specific components.
- Keep service credentials private and verify a harmless sample PDF round trip before accepting real files.

## Development checks

```powershell
cd frontend
npm run lint
npm run build
```

The backend includes integration tests under `backend/test_*.py`. Run against an isolated test server and database, not a production deployment.

## Contributing and license

OurPDF is developed by [Neeraj](https://github.com/neeraj181-dot) and is licensed under the [GNU Affero General Public License, version 3](LICENSE) (AGPL-3.0-only). You may use, study, modify, and redistribute the code subject to the license conditions. Changes to the official repository go through pull requests; the protected main branch remains under the maintainer’s control.

If you distribute or operate a modified version over a network, comply with the applicable AGPL source-code and notice requirements. Third-party dependencies retain their individual licenses, including [PyMuPDF](https://pymupdf.readthedocs.io/en/latest/about.html).

[License text](LICENSE) · [Source code](https://github.com/neeraj181-dot/OurPdf)

## Deployment references

- [Deploy FastAPI on Render](https://render.com/docs/deploy-fastapi)
- [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite)
