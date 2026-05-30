# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A GitHub Skills exercise teaching GitHub Copilot. It contains a small FastAPI web application ("Mergington High School Activities") that students modify as they complete the guided exercise steps. The exercise is tracked via GitHub issue comments posted by automated workflows.

## Commands

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Run the application:**
```bash
uvicorn src.app:app --reload --reload-include "src/static/*"
```
The app serves on `http://localhost:8000`. The root redirects to the static frontend at `/static/index.html`. API docs are at `/docs`.

**Run tests:**
```bash
pytest
```
`pytest.ini` sets `pythonpath = .` so imports resolve from the repo root.

## Application Architecture

The app is a single-file FastAPI backend (`src/app.py`) with a vanilla JS/HTML/CSS frontend (`src/static/`).

**Data model:** All state is in an in-memory Python dict called `activities` — no database, no persistence. Each key is the activity name (string), and each value is a dict with `description`, `schedule`, `max_participants`, and `participants` (list of email strings).

**API surface:**
- `GET /activities` — returns the full `activities` dict
- `POST /activities/{activity_name}/signup?email=...` — appends an email to the activity's participants list; raises 404 if the activity doesn't exist

**Frontend:** `src/static/app.js` fetches `/activities` on load, renders activity cards, and posts to the signup endpoint on form submit. The backend mounts the static dir at `/static`.

## GitHub Actions Workflow System

Six sequential workflows (`0-start-exercise.yml` through `5-step.yml`) automate the exercise. Each workflow:
1. Verifies the student's work (checks branch names, file content, PR state)
2. Posts feedback as a comment on the exercise GitHub issue
3. Disables itself and enables the next workflow

Workflows are gated: only one is active at a time. Step 1 triggers on any non-`main` branch push; subsequent steps trigger on pushes to the `accelerate-with-copilot` branch. Steps 3–5 also check PR state and review activity.

The step instruction content lives in `.github/steps/` as markdown files; workflows post these as issue comments to guide students through the exercise.
