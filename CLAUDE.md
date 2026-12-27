# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly is a Flask expense tracker (server-rendered Jinja templates, SQLite, no JS build step). It is a teaching scaffold: students implement features in numbered steps, and much of the backend is still a stub.

## Commands

Run from the repo root in PowerShell, using the Windows virtualenv in `venv/` (Python 3.12):

```powershell
venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py                                   # debug server on http://localhost:5001
python -m pytest                                # all tests
python -m pytest tests/test_x.py::test_name     # single test
```

pytest and pytest-flask are installed, but no tests exist yet. pytest-flask needs an `app` fixture in `conftest.py`; `app.py` exposes a module-level `app`, not an app factory. No linter is configured.

## Architecture

- `app.py` holds every route. Landing, register, login, terms and privacy render templates. Logout (Step 3), profile (Step 4), and expense add/edit/delete (Steps 7-9) return placeholder strings.
- `database/db.py` contains only comments specifying the Step 1 contract: `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`), and `seed_db()` (development sample data). The database file is expected to be `expense_tracker.db`, which is gitignored.
- The login and register forms already POST to `/login` and `/register`, but those routes accept only GET, so submitting returns 405. Both templates display an `error` variable when one is passed.
- Flask-Login and Flask-SQLAlchemy happen to be installed in the venv but are not in `requirements.txt` or used by the code. The planned data layer is plain SQLite.

## Frontend conventions

- Pages extend `templates/base.html`, which provides the `title`, `head`, `content` and `scripts` blocks.
- `static/css/style.css` is loaded on every page and defines the design tokens (colors, fonts, radii) as `:root` variables. Page-specific CSS goes in its own file loaded through the `head` block, as `landing.html` does with `landing.css` (`lp-` class prefix, its own `--lp-*` variables).
- `static/js/main.js` is an empty shared script; page-specific JS goes in the `scripts` block.
- UI copy is written for Indian users (rupees).

## Git

`venv/` is listed in `.gitignore`, but its files were committed and are still tracked, so package installs show up in `git status`. Stage files explicitly rather than using `git add -A`.
