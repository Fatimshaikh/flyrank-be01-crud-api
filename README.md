# Task API

A simple in-memory to-do list API built with Python and FastAPI, as part of the FlyRank Backend Track internship (Week 2, Assignment BE-01).

## What this is

A CRUD API for managing tasks — create, read, update, and delete — with data stored in memory (no database). Includes interactive API docs via Swagger UI.

## How to run it

**Requirements:** Python 3.10+

```bash
git clone https://github.com/<your-username>/flyrank-be01-crud-api.git
cd flyrank-be01-crud-api
python -m venv venv
source venv/Scripts/activate   # Git Bash on Windows; use venv/bin/activate on Mac/Linux
pip install fastapi uvicorn
uvicorn main:app --reload
```

Server runs at `http://localhost:8000`. Interactive docs at `http://localhost:8000/docs`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | API info |
| GET | `/health` | Health check |
| GET | `/tasks` | List all tasks |
| GET | `/tasks/{id}` | Get one task |
| POST | `/tasks` | Create a task |
| PUT | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |

## Example request

```bash
curl -i http://localhost:8000/tasks/2
```

```
HTTP/1.1 200 OK
date: Thu, 16 Jul 2026 11:36:56 GMT
server: uvicorn
content-length: 37
content-type: application/json

{"id":2,"title":"string","done":true}
```
## Swagger UI

![Swagger UI](screenshots/swagger-overview.png)

## Notes

Data is stored in memory only — restarting the server resets all tasks back to the 3 seed examples. This is intentional; persistence is next week's topic.