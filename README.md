# HNG Stage 1 API

A minimal REST API built with Python/FastAPI for HNG Internship Stage 1.

## Run locally
```bash
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --reload
```

## Endpoints

| Endpoint | Method | Response |
|----------|--------|----------|
| /        | GET    | {"message": "API is running"} |
| /health  | GET    | {"message": "healthy"} |
| /me      | GET    | {"name": "...", "email": "...", "github": "..."} |

## Live URL

https://samjean.mooo.com
