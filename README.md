# Python Analysis Pt. 2 — Recipe Box Flask API

Portfolio showcase by **Daniel Fowler**, part two of the Python analysis series.

This repository showcases the project at [VacantBankruptcy101/Recipe-Box](https://github.com/VacantBankruptcy101/Recipe-Box): a layered Flask JSON API for recipes with session authentication, SQLAlchemy persistence, response caching with write-side invalidation, rate limiting, and recipe ratings. It grew over 14 commits on December 12–13, 2026, from a single-file app into a routes/service/data package.

## Key findings

| Aspect | Finding |
| --- | --- |
| Architecture | Each feature (`auth`, `recipes`) split into routes (HTTP only) / service (business logic, no Flask request imports) / data (persistence); dependencies flow one way, routes → service → data |
| Application factory | `create_app()` with environment-driven config classes; testing uses in-memory SQLite |
| Persistence | SQLAlchemy `User` / `Recipe` / `Rating` models with Alembic migrations, replacing the original JSON-file storage |
| Caching win | `GET /recipes` cached 60 s (query-string aware): cold 0.016089 s vs. warm ~0.0017 s, roughly a 9× speedup |
| Caching bug found | A reproduced stale read: a newly created recipe (id=4) was missing from the cached list until timeout, while its detail endpoint was fresh |
| Caching fix | `cache.clear()` immediately after each successful write (create/update/delete recipe, add rating) — never before, never on failure |
| Never-cache rules | Auth/permission checks, balances/payments/inventory, user-specific data, anything needing read-your-writes |
| Rate limiting | Per-address limits on auth routes (3/min and 5/min) and rating submission (10/min) |
| Authorization | Only a recipe's owner can modify or delete it; passwords stored as Werkzeug hashes |
| Gaps | README/refactor plan lag the code (still describe JSON persistence, omit ratings endpoints); 4 tests cover health/auth/CRUD but not caching, ratings, or rate limits; in-memory cache/limiter storage would break under multi-worker deployment |

The central finding: caching is a correctness problem before it is a performance feature. The speedup was easy to measure; the stale-read bug only appeared because it was deliberately reproduced, and the fix belongs on the write side, after the write succeeds.

## Contents

- `research-paper.md` — APA 7th edition research paper documenting the key findings
- `research-paper.docx` — the same paper as a formatted Word document
- `docs/analysis.md` — analysis notes: architecture, API surface, caching study, limitations
- `data/api-endpoints.csv` — the API's endpoints and their protections

## Source project

- Repository: https://github.com/VacantBankruptcy101/Recipe-Box
- Stack: Python, Flask, Flask-SQLAlchemy, Flask-Migrate, Flask-Caching, Flask-Limiter
