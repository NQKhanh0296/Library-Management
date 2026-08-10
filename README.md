# Library Management System

Demo project for a library management system built with a vanilla HTML/CSS/JavaScript frontend, a Flask REST API, and Microsoft SQL Server.

## Architecture

```text
Browser (HTML/CSS/JavaScript)
              |
              v
        Flask REST API
              |
              v
        Microsoft SQL Server
```

The frontend communicates with the backend through HTTP requests. The backend handles database access and business logic. The frontend does not connect directly to SQL Server.

## Main features

- Reader and employee registration/login
- Book, author, category, publisher, reader, and employee management
- Physical book copy management
- Book reservation and borrowing confirmation
- Partial or complete book returns
- Late-return, damage, and lost-book fines
- Violation processing and reader notifications
- Borrowing, return, inventory, and reader reports

## Project structure

```text
IT3290_Project-dev/
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── response.py
│   ├── requirements.txt
│   ├── .env.example
│   └── run.py
├── database/
│   ├── functions/
│   ├── seeds/
│   ├── stored_procedures/
│   ├── views/
│   ├── schema.sql
│   └── seed.sql
├── docs/
└── frontend/
    ├── auth/
    ├── books/
    ├── borrowing/
    ├── members/
    ├── notifications/
    ├── reports/
    ├── returns/
    ├── shared/
    └── violations/
```

## Requirements

Install the following before running the project:

- Windows
- Python 3.10 or newer
- Microsoft SQL Server
- SQL Server Management Studio or Azure Data Studio
- ODBC Driver 17 for SQL Server

The application currently uses Windows Authentication (`Trusted_Connection=yes`) to connect to SQL Server.

## 1. Set up the database

Open SQL Server Management Studio or Azure Data Studio and run the following files in this order. Run each file in the same SQL Server session or select the database created by the previous script before continuing.

```text
1. database/schema.sql
2. database/views/books_views.sql
3. database/views/auth_views.sql
4. database/views/members_views.sql
5. database/views/borrowing_views.sql
6. database/views/returns_views.sql
7. database/functions/books_functions.sql
8. database/functions/auth_functions.sql
9. database/functions/members_functions.sql
10. database/stored_procedures/books_sp.sql
11. database/stored_procedures/borrowing_sp.sql
12. database/stored_procedures/returns_sp.sql
13. database/stored_procedures/reports_sp.sql
14. database/stored_procedures/auth_sp.sql
15. database/stored_procedures/members_sp.sql
16. database/stored_procedures/notifications_sp.sql
17. database/stored_procedures/violations_sp.sql
18. database/seeds/seed_books.sql
19. database/seeds/seed_nhanvien.sql
20. database/seeds/seed_borrowing.sql
21. database/seed.sql, if you want to load the common seed data
```

`schema.sql` creates the `QuanLyThuVien` database and all core tables. If the database already exists, back up existing data before running the schema again.

After setup, you can verify the database with:

```sql
USE QuanLyThuVien;

SELECT COUNT(*) AS BookTitles FROM DauSach;
SELECT COUNT(*) AS PhysicalCopies FROM CuonSach;
EXEC sp_GetBooks;
```

## 2. Configure the backend

Open PowerShell in the project directory and move to `backend`:

```powershell
cd backend
```

Create a virtual environment and activate it:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, run PowerShell as the current user and execute:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Install the Python dependencies:

```powershell
pip install -r requirements.txt
```

Create `backend/.env` by copying `backend/.env.example`:

```powershell
Copy-Item .env.example .env
```

Update the values if your SQL Server instance is not the default local instance:

```env
DB_SERVER=localhost
DB_NAME=QuanLyThuVien
SECRET_KEY=change-this-demo-secret
FLASK_DEBUG=True
```

For a named SQL Server instance, use a value such as `localhost\SQLEXPRESS` for `DB_SERVER`.

## 3. Run the application

From the `backend` directory, start Flask:

```powershell
python run.py
```

The application will be available at:

```text
http://localhost:5000
```

The Flask backend serves the frontend files, so no separate frontend server is required. Open `http://localhost:5000` in a browser.

The API uses the `/api` prefix. For example:

```text
GET http://localhost:5000/api/health
GET http://localhost:5000/api/books
```

## Demo flow

1. Open `http://localhost:5000`.
2. Register a reader account, or use a seeded account if available.
3. Log in as a reader or employee.
4. Browse and search books.
5. Create a reservation from the borrowing page.
6. Log in as an employee and confirm the borrowing request.
7. Process a return and select the returned book condition.
8. Review fines, violations, notifications, and reports.

## API response format

Successful responses use the following format:

```json
{
  "success": true,
  "data": {}
}
```

Errors use the following format:

```json
{
  "success": false,
  "message": "Error description"
}
```

## Troubleshooting

### Cannot connect to SQL Server

- Confirm that the SQL Server service is running.
- Confirm that `DB_SERVER` and `DB_NAME` in `backend/.env` are correct.
- Confirm that ODBC Driver 17 for SQL Server is installed.
- Confirm that the Windows account running Flask has permission to access `QuanLyThuVien`.

### The page loads but API requests fail

- Make sure Flask is still running in the terminal.
- Open `http://localhost:5000/api/health` and check that it returns a successful response.
- Confirm that the database scripts and seed data were executed successfully.

### Port 5000 is already in use

Stop the process using port 5000, or update the `app.run(...)` call in `backend/run.py` to use another available port. If the port changes, open the new URL in the browser.

## Notes

- Do not commit `backend/.env`, `backend/venv/`, or `__pycache__/`.
- This project is configured for local demonstration and development.
- Database scripts should be run in the order described above before starting the backend.
