# BingsInventory

A relational **MySQL + Python (Flask & CLI)** project built around normalized multi-table schemas, database connection pooling/helpers, and full CRUD workflows. It includes:
1. **Bing's Inventory System (`app.py`)** — Tracks available stock for **Chicken**, **Rice**, **Softdrinks (`Litro` & `8oz`)**, and **Gravy** across relational tables with quick `Stock In` / `Stock Out` movements and movement logs.
2. **Studio Asset, Render & Footage Tracker (`app.py`)** — Tracks projects, assets (`RAW_FOOTAGE`, `RENDERED_CLIP`, `3D_DESIGN_FILE`) with versions (`v1`, `v2`, ...) and workflow statuses (`Pending`, `Draft`, `Review`, `Approved`, `Exported`), storage/credit consumption logs, and live studio quota thresholds (`STORAGE_GB` and `CREDITS`).
3. **Database & CLI CRUD Modules (`connect.py`, `crud.py`)** — Provides environment-driven MySQL connection handling and an interactive terminal CRUD menu.

---

## Project Structure

```text
BingsInventory/
├── .env.example        # Sample MySQL & Flask configuration variables
├── .gitignore          # Ignored files (__pycache__, .env, IDE files, etc.)
├── README.md           # Project overview, setup, and usage guide
├── requirements.txt    # Python dependencies
├── connect.py          # MySQL connection helper using environment variables
├── crud.py             # Interactive CLI CRUD menu for relational tables
└── app.py              # Flask web application with interactive UI & CRUD routes
```

---

## Prerequisites

- **Python 3.10+**
- **MySQL Server 8.0+** running locally or remotely
- `pip` for installing Python packages

---

## Installation & Setup

### 1. Clone the repository
```bash
git clone <your-repository-url> BingsInventory
cd BingsInventory
```

### 2. Create and activate a virtual environment (recommended)
```bash
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure MySQL & environment variables
Copy `.env.example` to `.env` and update the values to match your MySQL setup:
```bash
# Windows (PowerShell)
Copy-Item .env.example .env

# macOS / Linux
cp .env.example .env
```

Make sure your target MySQL database (default: `three_tb_db`) exists before running the scripts:
```sql
CREATE DATABASE IF NOT EXISTS three_tb_db;
```

---

## Running the Applications

### Run the Web App (`app.py`)
```bash
# Windows (PowerShell) — load .env or set variables directly
$env:MYSQL_HOST="127.0.0.1"
$env:MYSQL_PORT="3306"
$env:MYSQL_USER="root"
$env:MYSQL_PASSWORD="your_password"
$env:MYSQL_DATABASE="three_tb_db"
python app.py
```
Then open **`http://127.0.0.1:5000`** in your browser.

### Run the CLI CRUD Menu (`crud.py`)
```bash
python crud.py
```

---

## Key Features & Relational Design

- **Environment-Based MySQL Connection (`connect.py`)**: Reads `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DATABASE` with safe defaults (`127.0.0.1`, `3306`, `root`, `""`, `three_tb_db`).
- **Foreign Keys & Cascading Integrity**: Child tables reference parent tables with `FOREIGN KEY` constraints so related records stay consistent.
- **Transactional Updates**: Create, update, and delete actions commit atomically on success and roll back on errors.

---

## Troubleshooting

- **`ModuleNotFoundError: No module named 'connect'`**: Make sure you run commands from the repository root (`BingsInventory`) where `connect.py` is located.
- **MySQL connection error**: Verify that the MySQL service is started, `MYSQL_DATABASE` exists, and your `MYSQL_USER` / `MYSQL_PASSWORD` are correct.
