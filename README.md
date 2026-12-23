# NEB Notes

A study platform for Nepal's NEB Class 11 and 12 science students: notes, chapters, past papers
and mock tests, collected by a scraper and served through an API and a web app, instead of PDFs
passed around on messaging apps.

## How it fits together

| Part | Stack | What it does |
|------|-------|--------------|
| `scraper/` | Python | Pulls material from several sources, each with its own parser, cleans it and scores its quality, and writes `data/neb_data.json`. |
| `backend/` | FastAPI | Serves and searches the collected material: subjects, chapters, search, tests. |
| `frontend` (Next.js) | TypeScript | The reader: browsing, past papers, revision and mock tests. |

## Run it

**API** (Python 3.11+):

```bash
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload --port 8000
```

The interactive API docs are then at http://localhost:8000/docs.

**Web app**:

```bash
npm install
npm run dev        # http://localhost:3000
```

Point the frontend at a non-local API by setting `ALLOWED_ORIGINS` on the backend to include its URL.

**Scraper** (only needed to rebuild the data):

```bash
python -m scraper.main
```

## Notes

- `data/neb_data.json` is the built dataset the API reads; the `data/_*.json` files are the
  scraper's own logs of what it fetched, failed on, or could not match.
- An earlier version committed Python `__pycache__`; it is now ignored.
- The content belongs to its original publishers and is collected for students' study use.
