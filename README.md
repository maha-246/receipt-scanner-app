# Receipt Tracker

A simple full-stack app for keeping track of receipts. You enter a receipt's merchant, date, total and line items in a Flutter app, and a FastAPI backend saves it in a SQLite database. You can then view, update and delete your saved receipts.

> **Note:** Despite the repo name, the app does not scan receipt images yet. Receipts are entered by hand. Scanning (OCR) is a planned next step.

## Features

- **Add a receipt:** merchant name, date, total amount, currency, and any number of line items (name and price)
- **See all receipts:** a list of saved receipts, newest first
- **Receipt details:** open a receipt to see its total and line items
- **Delete a receipt:** with a confirmation step so nothing is deleted by mistake
- **REST API:** full create, read, update and delete (CRUD) routes for receipts

## Tech stack

| Part | Tools |
|---|---|
| Frontend | Flutter (Dart), `http` package |
| Backend | Python, FastAPI, Uvicorn |
| Database | SQLite with SQLAlchemy (ORM) |
| Data validation | Pydantic |

## Project structure

```
receipt-scanner-app/
├── backend/
│   └── app/
│       ├── main.py        # FastAPI app and API routes
│       ├── database.py    # SQLite connection and sessions
│       ├── models.py      # Database tables: Document and LineItem
│       ├── schemas.py     # Pydantic schemas for API input and output
│       └── crud.py        # Create, read, update and delete logic
├── front_end/
│   └── lib/
│       ├── main.dart                     # App entry point and theme
│       ├── models/document.dart          # Receipt data model
│       ├── services/api_service.dart     # Calls the backend API
│       └── screens/
│           ├── home_screen.dart          # List of receipts
│           ├── add_receipt_screen.dart   # Form to add a receipt
│           └── receipt_detail_screen.dart# Receipt details and delete
└── requirements.txt       # Python packages for the backend
```

## API routes

| Method | Route | What it does |
|---|---|---|
| GET | `/` | Shows that the API is running |
| GET | `/health` | Health check |
| POST | `/documents` | Add a new receipt with its line items |
| GET | `/documents` | List saved receipts (newest first, up to 50) |
| PUT | `/documents/{id}` | Update a receipt and replace its line items |
| DELETE | `/documents/{id}` | Delete a receipt |

Once the backend is running, you can try every route at **http://127.0.0.1:8000/docs**.

## How to run it

### 1. Start the backend

```bash
# from the project root
python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt

cd backend
uvicorn app.main:app --reload
```

The API runs at `http://127.0.0.1:8000`. The database file (`receipts.db`) is created automatically the first time.

### 2. Start the Flutter app

```bash
cd front_end
flutter pub get
flutter run -d chrome
```

The app talks to the backend at `http://127.0.0.1:8000` (set in `lib/services/api_service.dart`). If you run it on a phone or emulator, change this address to your computer's IP address.

## Database design

- **Document:** one receipt, with merchant name, date, total, currency, optional raw text and image path, and when it was created
- **LineItem:** one item on a receipt (name and price), linked to its Document

Deleting a receipt also deletes its line items.

## What's next

- Scan receipt photos with OCR and fill in the form automatically
- Add an edit screen in the app (the backend already supports updates)
- Search and filter receipts by merchant or date
- Monthly spending totals
