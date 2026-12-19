![WellWatch AI — Employee wellbeing. Thoughtful insights.](docs/images/wellwatch-banner.png)

# WellWatch AI

> **Archived fork.** This fork is no longer maintained. It preserves a local demonstration of employee check-ins, personal trends and team summaries. For the original project and its current status, see [Rupaumamahesh/wellwatch-ai](https://github.com/Rupaumamahesh/wellwatch-ai).

WellWatch AI lets employees record how they feel each day and see patterns over time. Managers can review shared trends across a team. The demo includes two fictional teams, ten employees, two managers and four weeks of synthetic check-ins.

[Explore the demo](#explore-the-demo) · [Run locally](#run-locally) · [Project history](#project-history)

## Explore the demo

| Sign in as | What to try |
| --- | --- |
| Employee | Record mood, stress, energy and sleep. Review personal history, export a CSV or change sharing preferences. |
| Manager | Manage team membership, review team trends and export an aggregate report. |
| Admin | Manage accounts, roles and teams. Review platform activity and reset account passwords. |

For a closer look at sharing, sign in as an employee and turn off sharing with the manager. Then sign in as that team's manager and check the summary. The API includes only employees who opted in. It suppresses summaries with fewer than three scores and excludes daily stress points with fewer than three check-ins. The admin dashboard reports platform-wide counts separately.

**Use fictional data only.** The demonstration model learns from synthetic examples labeled by rules. Its scores have no clinical validation and should never guide medical or employment decisions. Email password recovery and HR notifications are disabled. This archive has no supported public deployment.

## Run locally

Use Node.js 24, npm and uv with Python 3.11. Run the commands from the repository root. Keep `.env`, the `.local/` directory, backups and generated model files private.

### Windows

```powershell
./setup-local.ps1
./run-local.ps1
```

Setup downloads and verifies PostgreSQL 17.11, creates a local cluster on port 55432, installs dependencies, applies migrations, trains the demo model and seeds the accounts. If you already have a `.env` file, check its database settings before running setup.

### macOS

The [original macOS notes](MACOS_SETUP.md) use the upstream repository. To review this fork, stay in this checkout. Use a dedicated local PostgreSQL database and role, copy `.env.example` to `.env`, then set your database credentials, port and a unique Django secret. A configured `DATABASE_URL` overrides the individual database settings.

```sh
uv venv --python 3.11
source .venv/bin/activate
uv pip install -r backend/requirements.txt
python backend/manage.py migrate
python backend/manage.py train_risk_model --seed 42
python backend/manage.py seed_demo
npm ci
python backend/manage.py runserver
```

In a second terminal, run `npm run dev`.

### Sign in

Open [localhost:5173](http://localhost:5173). Choose an employee or manager from the generated `.local/demo-accounts.json` file. Each new account receives a random password. Running `seed_demo` again preserves existing passwords and check-ins.

For the optional admin view, activate the virtual environment and run `python backend/manage.py shell`. In the shell, create a separate account once and enter a unique password at the prompt.

```python
from getpass import getpass
from wellness.models import User

User.objects.create_user(
    username="demo-admin",
    email="admin@example.test",
    password=getpass("Local admin password: "),
    role="admin",
)
```

Choose **Admin** on the sign-in screen. The account's stored role determines its permissions.

## How the demo works

The React interface sends requests through Vite's `/api` proxy to Django REST Framework on port 8000. PostgreSQL stores users, teams and check-ins. The scoring code combines current signals, comment sentiment and recent history. It falls back to rules if the locally trained random forest is missing.

| Source | Purpose |
| --- | --- |
| [React components](src/components/) | Sign-in, check-ins, dashboards and settings |
| [API views](backend/wellness/views.py) | Roles, sharing preferences, reports and team summaries |
| [Scoring](backend/wellness/ml.py) | Feature calculation, model loading and fallback rules |
| [Demo seed](backend/wellness/management/commands/seed_demo.py) | Fictional teams and check-in histories |
| [Database scripts](scripts/) | Windows setup, startup, shutdown and backups |

### Checks

With the virtual environment active and the local database running, the following commands exercise the frontend and API. Django needs permission to create a separate test database.

```sh
node --test src/*.test.js
npm run lint
npm run build
python backend/manage.py test wellness
```

## Project history

Credit goes to [Rupaumamahesh and the original contributors](https://github.com/Rupaumamahesh/wellwatch-ai/graphs/contributors). This fork preserves work on local setup, fictional demo data, privacy controls, reporting and tests. It includes [upstream changes through 20791d1](https://github.com/Rupaumamahesh/wellwatch-ai/commit/20791d15cba3b050ebf9adb2644c68f72ca0e9f7) for the admin panel and team assignments. The archive notice applies only to this fork.
