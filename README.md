# Taskly

Prosta aplikacja do zarzadzania zadaniami: frontend React/TypeScript komunikuje
sie z API FastAPI. Backend udostepnia operacje CRUD dla zadan, a dane przechowuje
w PostgreSQL.

## Wymagania

- Python zgodny z zaleznosciami backendu
- Node.js 22.12 lub nowszy i npm
- Dzialajaca baza PostgreSQL

## Uruchomienie lokalne

W pierwszym terminalu uruchom backend (PowerShell):

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:DATABASE_URL = "postgresql+psycopg://uzytkownik:haslo@localhost:5432/taskly"
uvicorn app.main:app --reload
```

Utworz baze `taskly` i podaj w `DATABASE_URL` dane swojego lokalnego PostgreSQL.
API i dokumentacja Swagger beda dostepne pod `http://127.0.0.1:8000` oraz
`http://127.0.0.1:8000/docs`.

W drugim terminalu uruchom frontend:

```powershell
cd frontend
npm install
npm run dev
```

Vite wyswietli adres strony w terminalu.

## Testy

- Backend: w katalogu `backend` uruchom `pytest`.
- Frontend: w katalogu `frontend` uruchom `npm test`.
