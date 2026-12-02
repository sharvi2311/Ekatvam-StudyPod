# LMS Portal

A modular Django learning management system base for an institute. It includes role-aware portals for administrators, teachers, students, and parents, with academic workflows and an optional AI resource service.

## Included apps

- `accounts`: user roles, profiles, dashboards, and account workflows.
- `academics`: classes, notices, resources, attendance, timetables, leave, analytics, and discussions.
- `exam_engine`: assessment authoring, timed attempts, scoring, and results.
- `ai_suggestions`: optional LLM, web search, and ChromaDB-backed resource retrieval services.
- `lms_portal`: Django settings and root URL, ASGI, and WSGI configuration.

The repository starts without an application database, uploaded files, or vector-store data. Existing migrations are retained for clean schema creation. Create institute users and records through the admin portal or the application workflows; no demo accounts or records are included.

## Requirements

- Python 3.12 or newer
- The packages in `requirements.txt`

## Local setup (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://127.0.0.1:8000/> and sign in with the superuser you created. Django creates an empty local `db.sqlite3` when migrations run. Uploaded files go under `media/` as users add them.

## Environment configuration

`.env.example` contains placeholders for `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `GROQ_API_KEY`, and `GROQ_MODEL`. Replace placeholders in your local `.env`; do not commit secrets. Local development defaults to SQLite.

## Optional AI resource search

AI resource indexing and retrieval require optional packages that are not part of the base `requirements.txt`. To initialize an empty local ChromaDB collection:

```powershell
python -m pip install chromadb
python manage.py shell -c "from ai_suggestions.services.vector_store import LMSVectorStore; LMSVectorStore()"
```

This creates an empty `chroma_db/` directory and collection. To embed or search resources, install `sentence-transformers` and configure a model cache as needed. Configure `GROQ_API_KEY` only if using the Groq-backed assistant.

## Database migrations

Migration history is preserved in `accounts/migrations/`, `academics/migrations/`, and `exam_engine/migrations/`. For a fresh local setup, apply the existing schema with `python manage.py migrate`; do not delete or recreate migration files.
