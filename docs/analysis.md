# Analysis Notes — Recipe Box

Source: [VacantBankruptcy101/Recipe-Box](https://github.com/VacantBankruptcy101/Recipe-Box), examined as committed December 13, 2026 (14 commits, December 12–13).

## Architecture

The `recipe_box` package is organized by feature (`auth`, `recipes`), each split into routes (HTTP only), service (validation, ownership rules, password hashing; no Flask request/session imports), and data (persistence). Dependencies flow one way: routes → service → data. An application factory (`create_app()`) builds the app from environment-driven config classes (development/testing/production); testing uses in-memory SQLite. `app.py` is a thin entry point.

## Data model

- `User` — unique indexed username, password hash; relationships to recipes and ratings.
- `Recipe` — owner foreign key (indexed), title, JSON ingredients, instructions, servings, prep minutes, created_at.
- `Rating` — user and recipe foreign keys (indexed), integer score, created_at.
- Three Alembic migrations: baseline, add_recipe_created_at, add_recipe_ratings.

## Caching study (from the project's CACHING_NOTES.md)

`GET /recipes` is cached for 60 seconds with SimpleCache and `query_string=True`, so filtered variants cache separately. Measured cold 0.016089 s vs. warm ~0.0017 s (~9×). The stale-read bug was reproduced deliberately: after `POST /recipes` created recipe id=4, the cached list omitted it until the timeout while the detail endpoint was fresh. The fix is write-side invalidation — `cache.clear()` immediately after each successful write (POST/PUT/PATCH/DELETE recipes, POST rating), never before the write and never on failure. The rating summary is also cached 60 s. Documented never-cache rules: auth/permission checks, balances/payments/inventory, user-specific data, and anything needing read-your-writes.

## Limitations

- README and refactor plan lag the code: they still describe JSON-file persistence, leave the database step unchecked, and omit the ratings endpoints from the API table.
- In-memory cache and rate-limiter storage break under multi-worker deployment (each worker keeps its own).
- Production config inherits the development default `SECRET_KEY` instead of requiring an environment variable.
- Four tests cover health, auth flow, registration validation, and recipe CRUD/ownership; caching, rate limiting, and ratings are untested.
- Refactor plan steps 8–9 (frontend, production WSGI/logging) are incomplete.

Full write-up: `../research-paper.md` / `../research-paper.docx` (APA 7th edition).
