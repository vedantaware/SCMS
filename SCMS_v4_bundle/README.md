# SCMS v4 — Student Council Management System

## Run
```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Open: http://127.0.0.1:8000

## Default accounts
Student council users use password `student123`.
Faculty coordinator accounts use `admin123`.

Examples:
- rupali.tagunde@scms.local
- vedant.aware@scms.local
- samiksha.harap@scms.local
- gopinath.kalokhe@scms.local

## Official source
The PDF is included under `documents/` and served from:
`/documents/Student_Council_2026-27_Selection_Report.pdf`

The API source metadata is available at:
`/api/council-source`

## Existing frontend
The included `frontend/index.html` is the enhanced SCMS frontend. The backend serves it at `/`.


## v4.1 Lead Budget & Performance Upgrade

Every functional lead workspace now includes a live budget command center with:
- Assigned / allocated budget
- Budget used
- Pending finance requests
- Remaining budget
- Utilization percentage
- Budget allocation controls for executive/finance/faculty-authorized users
- Team expense ledger
- Expense recording with budget-overrun protection
- CSV budget export
- Live team performance metrics (tasks, events, goals, meetings, approvals, announcements, members)

Budget values are not taken from the selection PDF; the official report establishes the council/team structure, while annual monetary allocations are entered by authorized college/council users.
