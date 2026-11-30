# QC Database Management System

QC Database is a desktop-style quality-control application built with Streamlit. It helps teams add QC records, monitor results, manage users, and download Excel reports.

## What the app does

- Records quality-control checks and their results
- Displays recent checks and summary information
- Filters records by product, market, customer, volume, date, week, month, or year
- Tracks live and dead predator and RSM counts
- Downloads filtered records to an Excel file
- Provides administrator-only user management
- Stores records in a local SQLite database

## How to use the app

### 1. Sign in

Start the app, then enter your email address and password.

The first time the app runs, it creates this administrator account:

| Email | Password |
|---|---|
| `admin@example.com` | `Password1!` |

Change the default password after signing in. The account list can be managed from **Profile Management**.

### 2. Use the pages

| Page | Purpose |
|---|---|
| **Home** | View total checks, unique products, active markets, the latest check, and recent activity |
| **QC Record** | Add a new quality-control record |
| **Dashboard** | Filter, review, or delete records and download Excel reports |
| **Profile Management** | Add, update, or delete user accounts; available to administrators only |

Use the sidebar to move between pages or sign out.

## Quick start for Windows

### Requirements

- Python 3.10 or newer
- Windows PowerShell
- Internet access for installing Python packages

### Step 1: Open the project folder

Open PowerShell and move to the project folder:

```powershell
cd "C:\Users\Nahashon.Mwaura\OneDrive - biobestgroup.com\Desktop\Data_Base"
```

Change the path if the project is stored elsewhere.

### Step 2: Create a virtual environment

A virtual environment keeps the app's Python packages separate from other projects:

```powershell
python -m venv .venv
```

### Step 3: Activate the environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell shows an activation security message, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### Step 4: Install the packages

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirement.txt
```

### Step 5: Start the app

```powershell
streamlit run app.py
```

Open the address shown in the terminal, usually:

```text
http://localhost:8501
```

## Daily use

After setup, start the app again with:

```powershell
.\.venv\Scripts\Activate.ps1
streamlit run app.py
```

Stop the app by pressing `Ctrl+C` in the terminal.

## Adding a QC record

Open **QC Record**, enter the required fields, and select **Save Record**.

Required fields include:

- Date
- Product
- Market
- Customer
- Package volume
- Benchmark

Optional fields include:

- Remarks
- Live predator count
- Dead predator count
- Live RSM count
- Dead RSM count

The app automatically:

- Calculates the ISO week from the selected date
- Calculates bulk-count percentages
- Warns if an identical record already exists

## Filtering and exporting records

Open **Dashboard** to:

1. Filter records by package volume, product, date, week, month, or year.
2. Review the matching bulk-count distribution.
3. Delete a record by first matching the filters and confirming deletion.
4. Select **Download Excel report** to export the records.

Excel reports are downloaded to the browser's normal download location.

## Managing users

Only users with the **Administrator** role can open **Profile Management**.

From that page, administrators can:

- Add a user
- Change a user's role
- Change a user's password
- Delete a user

The default `admin@example.com` account cannot be deleted.

## Database

The app uses this SQLite database:

```text
database/app.db
```

At startup, the app automatically:

- Creates the database when it is missing
- Creates the `users` and `accounts` tables
- Adds supported columns to an older database
- Creates the default administrator account when it is missing

Keep `database/app.db` in a safe backup location. Back it up before reinstalling, moving, or upgrading the app.

## Project files

```text
.
├── app.py                    Main application and login page
├── auth.py                   Login verification
├── config.py                 App title and database settings
├── database.py               Database connection and setup
├── sidebar.py                Sidebar, logo, and logout button
├── requirement.txt           Required Python packages
├── assets/
│   ├── style.py              Custom app styling
│   └── QC_Database_Logo.png  Sidebar logo
├── database/
│   └── app.db                Stored QC and account data
├── exports/
│   └── QC_Dashboard.xlsx     Export workbook location
└── pages/
    ├── Home.py               Overview page
    ├── Dashboard.py          Filters, charts, deletion, and export
    ├── Record.py             QC record entry
    └── Profile Management.py User administration
```

## Dependencies

The application uses:

- `streamlit` — web interface
- `pandas` — data handling and filtering
- `openpyxl` — Excel export
- `plotly` — charts and visualizations

## Security and deployment notes

- This app is intended for internal or trusted local use.
- The database currently stores passwords as plain text.
- Before public or production use, passwords should be hashed and secured.
- The password-reset button is currently a placeholder and does not send emails.
- Sessions automatically stop after 10 minutes of inactivity.
- Do not expose the app to the internet without adding HTTPS and stronger authentication.

## Troubleshooting

### `streamlit` is not recognized

Activate the virtual environment, then reinstall the packages:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirement.txt
```

### The virtual environment will not activate

Allow scripts for the current PowerShell process:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### The database cannot be opened

Make sure you:

- Started the app from the project folder
- Have permission to write to `database/`
- Did not open or move `database/app.db` while the app is running

### A page stops or redirects to login

Sign in again. Protected pages require an active login and, for Profile Management, an Administrator role.

### No records appear

This is normal before the first record is created. Open **QC Record** and add a new entry.

## Backup and restore

### Backup

Stop the app and copy:

```text
database/app.db
```

to a safe location.

### Restore

Stop the app, replace `database/app.db` with a backup copy, and restart the app.

## Version

QC Database v1.0.0

## License

No license has been added yet. Add a license before distributing or publishing the app.
