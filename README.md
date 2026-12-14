# HRPayroll

An Arabic (right-to-left) HR and payroll desktop app for small companies. It covers employees, ZKTeco fingerprint attendance, leave, attendance reports and the monthly payroll. One server holds the data, and each user signs in from their own PC.

![Python](https://img.shields.io/badge/python-3.13-blue) ![PyQt6](https://img.shields.io/badge/UI-PyQt6-green) ![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)

## Features

**Employees**
- Employee records with department, salary, social-security salary, hire date and a weekly schedule. Each day can have its own start time and end time, or be a day off.
- Import employees from Excel, with a downloadable template.

**Fingerprint attendance**
- Pulls punches from ZKTeco devices over the LAN using [pyzk](https://github.com/fananimi/pyzk). The server does this every hour, and a button pulls them on demand. The app never clears the device.
- Imports punches from Excel or CSV. Manual punches can be added and corrected, and repeated pulls skip duplicates.
- The first punch of a shift counts as entry and the last as exit. Night shifts belong to the day they start.

**Leave and holidays**
- Annual, sick and unpaid leave, and paid permissions (hourly departures).
- Official holidays, and opening leave balances imported from Excel.
- Monthly accrual of 14 annual and 14 sick days a year. After five years of service, annual leave rises to 21 days.

**Payroll**
- The admin sets a pay period (from–to) for each payroll month, such as the 26th to the 25th. Later months follow the same cycle.
- The payroll covers lateness, early leave, absence, unpaid leave, overtime (×1.25) and Friday or holiday overtime (×1.50). Both factors can be changed.
- Lateness and permissions are taken from the annual leave balance first, and from salary only once the balance runs out.
- Social security (7.5%), salary advances and manual adjustments with a reason.
- Approving a payroll freezes it. The payroll exports to Excel, and payslips export to PDF or print.

**Attendance reports**
- **Morning lateness:** the first punch after the scheduled start, with the minutes late.
- **Missing punches:** single punches (missing entry or exit), punches all within 30 minutes, single punches on days off, and optionally workdays with no punches.
- **Departures during working hours:** registered permissions, exits and returns detected from the punches in the middle of a shift, and early leave. Each row shows the minutes not covered by a permission.
- Filter by date range, employee or department. Each report has a per-employee summary and Excel export.

**Multi-user**
- Client/server over the LAN. The server is the only process that opens the SQLite database.
- App accounts with permissions per user. Only the admin can approve payrolls and change settings.
- PBKDF2 password hashing, an account lockout after 5 failed attempts, and an audit log of every change.
- Automatic nightly backups that keep the last 30 copies.
- Users can save their password on their PC. It is encrypted with Windows DPAPI.

## How it works

```
 User PCs (HRPayroll.exe)  ──HTTP :8765──►  Server (HRPayrollServer.exe) ──► data.sqlite
                                                │
                                                └──► ZKTeco device :4370 (hourly sync)
```

| File | Role |
|---|---|
| `source/app.py` | PyQt6 desktop client (all screens) |
| `source/server.py` | HTTP server, hourly sync, nightly backups, serves the client exe at `/download` |
| `source/service.py` | Every server operation, with its permission check |
| `source/core.py` | Database schema, schedules and payroll calculation |
| `source/reports.py` | Attendance reports |
| `source/client.py`, `wire.py` | Client API and JSON encoding |
| `source/device.py` | ZKTeco access through pyzk |
| `source/*_import.py`, `exchange.py` | Excel and CSV import and export, payslips |

## Run from source

Requires Python 3.13.

```bash
cd source
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt      # on Linux: .venv/bin/python
.venv/Scripts/python -m unittest                              # run the tests

# start a server on a new database
.venv/Scripts/python server.py --database data/data.sqlite

# start the client (the first run on the server itself creates the admin account)
.venv/Scripts/python app.py --server 127.0.0.1
```

## Build the Windows programs

```bat
cd source
python -m pip install -r requirements.txt PyInstaller
python -m PyInstaller --noconfirm --onefile --windowed --name HRPayroll --add-data "company-logo.png:." app.py
python -m PyInstaller --noconfirm --onefile --noconsole --name HRPayrollServer server.py
```

`build.cmd` does the same with an offline kit. It needs a portable Python in `python\` and the wheels in `wheels\`, and neither is included in this repository.

## Install

1. **Server:** put `HRPayroll.exe` and `HRPayrollServer.exe` in `server-setup\`, then run `install-server.cmd` as Administrator. It installs to `C:\HRPayroll`, registers a startup task, opens port 8765, and backs up any existing data first.
2. **User PCs:** set the server address in `client-setup\install-client.ps1`, then run `install-client.cmd`. It downloads the client from the server and adds a desktop shortcut. No admin rights are needed.
3. **Updates:** the server refuses clients on a different version, so users run `install-client.cmd` again after each server update.

If the admin forgets the password:

```bat
HRPayrollServer.exe --database C:\HRPayroll\data\data.sqlite --reset-password admin NewPass123
```

## Customize

- Company name: `COMPANY_NAME` in `source/core.py`.
- Logo: replace `source/company-logo.png`.
- Default company schedule, departments and leave types: the constants at the top of `source/core.py`.
- Default fingerprint device address: `DEFAULTS` in `source/core.py`. It can also be changed in the app settings.

The full calculation rules are documented in Arabic in [docs/calculation-rules-ar.md](docs/calculation-rules-ar.md).

## Security notes

Keep port 8765 on the company network only, and don't forward it on the router. The connection is plain HTTP, which suits a trusted LAN.
