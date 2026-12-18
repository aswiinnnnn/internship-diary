# Internship Diary

A web app for keeping a daily internship diary.

- `backend/` – Django + Django REST Framework API (PostgreSQL via `dj-database-url`, served with gunicorn)
- `frontend/` – React + TypeScript app built with Vite and Tailwind CSS

## Run locally

```bash
# backend
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# frontend
cd frontend
npm install
npm run dev
```
