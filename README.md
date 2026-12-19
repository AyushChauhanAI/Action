# Basic FastAPI + GitHub Actions

GitHub Actions seekhne ke liye ek chhota FastAPI project.
Har push / pull request par GitHub khud tests chalata hai.

## Project structure

```
app/main.py                 -> FastAPI app (endpoints)
tests/test_main.py          -> pytest tests
.github/workflows/ci.yml    -> GitHub Actions workflow
requirements.txt            -> packages
```

## Endpoints

| Method | URL                 | Kya karta hai            |
|--------|---------------------|--------------------------|
| GET    | `/`                 | Hello message            |
| GET    | `/health`           | `{"status": "ok"}`       |
| GET    | `/add?a=2&b=3`      | Do numbers ka sum        |
| POST   | `/items/{id}`       | Item banao (name, price) |
| GET    | `/items/{id}`       | Item dekho               |

## Local pe chalao (Windows PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

App start karo, phir browser mein http://127.0.0.1:8000/docs kholo:

```powershell
uvicorn app.main:app --reload
```

Tests chalao:

```powershell
pytest -v
```

## GitHub Actions kaise dekhein

1. GitHub pe naya repo banao aur ye code `main` branch pe push karo.
2. Repo mein **Actions** tab kholo - "CI" workflow chalta dikhega.
3. Green tick = sab tests pass, Red cross = koi test fail.
4. Try karo: `tests/test_main.py` mein koi test jaan-boojh ke galat karo, push karo, aur workflow fail hote dekho.
