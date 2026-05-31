# Port

This repository contains the internship tracking platform split into two main apps:

- `frontend_internship_tracking/` - the React + Vite frontend
- `Internship-Tracker_Backend/` - the Django REST backend

## Quick Start

### Frontend

```bash
cd frontend_internship_tracking
pnpm install
pnpm dev
```

Build for production:

```bash
pnpm build
```

### Backend

```bash
cd Internship-Tracker_Backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py runserver
```

## Project Structure

- `frontend_internship_tracking/src/` - frontend components, pages, services, and context
- `Internship-Tracker_Backend/core/` - main Django app with models, serializers, views, and utilities
- `Internship-Tracker_Backend/rag_assistant/` - assistant and recommendation support

## Notes

- The frontend is built with React, Vite, Tailwind, and React Router.
- The backend uses Django, Django REST Framework, and SimpleJWT.
- The frontend build has been validated successfully with `pnpm build`.