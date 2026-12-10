# Day 3 — Legacy App Baseline Requests & Setup Notes

Target repo: `gothinkster/flask-realworld-example-app` (run inside `python:3.8-slim` Docker container)

## 1. Dependency & Environment Issues Encountered

1. **Missing OS-level build libraries (`psycopg2`)**
   * **Error:** `Error: pg_config executable not found` during `pip install -r requirements/dev.txt` because `python:3.8-slim` lacks PostgreSQL headers and a C compiler to build `psycopg2` from source.
   * **Fix:** Installed system packages inside the container via `apt-get update && apt-get install -y libpq-dev gcc`.

2. **Unpinned dependency breakage (`Flask` 3.x vs 2017 `Flask-SQLAlchemy`)**
   * **Error:** `ImportError: cannot import name '_app_ctx_stack' from 'flask'` when running `flask db init`. `requirements/dev.txt` left `Flask` unpinned, so `pip` installed modern `Flask 3.0.3`, which removed internal globals expected by `Flask-SQLAlchemy==2.2`.
   * **Fix:** Extracted the original 2018 dependency versions from `Pipfile.lock` (`flask==1.0.2`, `werkzeug==0.14.1`, `flask-sqlalchemy==2.3.2`, `marshmallow==2.15.3`, etc.) and pinned them explicitly.

---

## 2. Baseline Endpoint Requests & Responses

### Request 1: Register User (`POST /api/users`)

**Payload (`register.json`):**
```json
{"user":{"username":"demo","email":"demo@example.com","password":"demo12345"}}
```

**Command:**
```cmd
curl.exe -i -X POST http://localhost:5000/api/users -H "Content-Type: application/json" -d @register.json
```

**Response:**
```http
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 510
Access-Control-Allow-Origin: [http://0.0.0.0:4000](http://0.0.0.0:4000)
Vary: Origin
Server: Werkzeug/0.14.1 Python/3.8.20
Date: Thu, 10 Dec 2026 16:03:26 GMT

{
  "user": {
    "bio": null, 
    "createdAt": "2026-12-10T16:03:26.419181+00:00", 
    "email": "demo@example.com", 
    "image": null, 
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE3OTY5MTg2MDYsIm5iZiI6MTc5NjkxODYwNiwianRpIjoiODI2NGVjMGItMmE2OS00ZTA0LWE4MzMtZDY1MjkzNTNhN2ZmIiwiZXhwIjo4ODE5NjkxODYwNiwiaWRlbnRpdHkiOjEsImZyZXNoIjpmYWxzZSwidHlwZSI6ImFjY2VzcyJ9.irMNjT12DA41HsWSZNkgkQM9fBXBQYiep-NUgI77ELo", 
    "updatedAt": "2026-12-10T16:03:26.419188+00:00", 
    "username": "demo"
  }
}
```

---

### Request 2: List Articles (`GET /api/articles`)

**Command:**
```cmd
curl.exe -i http://localhost:5000/api/articles
```

**Response:**
```http
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 44
Access-Control-Allow-Origin: [http://0.0.0.0:4000](http://0.0.0.0:4000)
Vary: Origin
Server: Werkzeug/0.14.1 Python/3.8.20
Date: Thu, 10 Dec 2026 16:03:29 GMT

{
  "articles": [], 
  "articlesCount": 0
}
```