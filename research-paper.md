# From Monolith to Layers: Architecture, Caching, and Correctness in the Recipe Box Flask API

Daniel Fowler

December 22, 2026

## Abstract

This paper documents the key findings from an analysis of Recipe Box, a Flask JSON API for storing recipes (Fowler, 2026). Developed over 14 commits on December 12–13, 2026, the project evolved from a single-file application into a layered package in which each feature, authentication and recipes, is split into routes, service, and data layers with one-way dependencies, created through an application factory. Persistence migrated from JSON files to SQLAlchemy models for users, recipes, and ratings, with Alembic migrations recording each schema change. The project's most instructive finding concerns caching: caching the recipe list produced a measured ninefold warm-response speedup (0.016 s cold versus approximately 0.0017 s warm) but also a reproduced stale-read bug in which a successfully created recipe was missing from the list until the 60-second cache expired, because a database write does not invalidate an in-process cache entry. The fix, clearing the cache immediately after each successful write and never on a failed one, was verified with a before-and-after request sequence and generalized into explicit rules for what must never be cached. Rate limiting on authentication and rating endpoints and ownership rules on recipe modification complete the design. Documentation lag, a four-test suite, and in-memory cache and limiter storage remain limitations. Recipe Box demonstrates that small applications benefit from the same architectural discipline as large ones, provided the documentation keeps pace with the code.

*Keywords:* application factory, cache invalidation, Flask, layered architecture, rate limiting, SQLAlchemy

## From Monolith to Layers: Architecture, Caching, and Correctness in the Recipe Box Flask API

Small web applications are usually written as single files, and usually stay that way until growth makes them unmaintainable. Recipe Box, a Flask JSON API for storing recipes, took the opposite path: its repository records a deliberate, staged refactor from a monolith into a layered package, followed by a persistence migration, a caching experiment with a reproduced bug and verified fix, rate limiting, and a ratings feature, all within two days of commits (Fowler, 2026). Because the project documented its own design rules and its caching failure in unusual detail, it serves as a compact case study in how architectural discipline and correctness interact in a small system.

## Method

The repository was examined as committed on December 13, 2026: approximately 1,020 lines of Python across an application package, configuration, migrations, and tests, with 14 commits dated December 12–13, 2026. The application is created through a factory function, the pattern Flask's documentation recommends for creating multiple application instances with different configurations (Pallets, n.d.), and each feature is organized as a blueprint whose code is split into three layers with explicit rules. Routes speak HTTP only, parsing requests and translating results into status codes and JSON. Services own business logic, including validation, ownership checks, and password hashing, and never import Flask request or session objects. Data modules own persistence behind plain functions. Dependencies point one way, from routes to service to data, and a feature may import another feature's route helpers, such as the login-required decorator, but not its data layer. Configuration is environment-driven, with development, testing, and production classes, and the entry point is a thin module that only creates the app.

## Results

Table 1 summarizes the system's components and findings. The refactor plan's first six steps, package creation, feature migration, configuration extraction, thin entry point, and tests, are marked complete, and the commit history shows the plan being overtaken by its own later steps: persistence moved from JSON files to SQLAlchemy models (User, Recipe, and Rating, with foreign keys and relationships), Alembic migrations were added with a baseline revision, and subsequent schema changes, a recipe creation timestamp and the ratings table, each arrived as their own migration. The API exposes authentication (register, login, logout, current user), recipe create, read, update, and delete operations with owner-only modification, a health check, and recipe ratings with a cached summary endpoint. Passwords are hashed with Werkzeug, sessions carry authentication, and rate limits guard the sensitive endpoints: 3 requests per minute on one authentication route, 5 per minute on the other, and 10 per minute on rating submission.

**Table 1**

*Components of Recipe Box and Their Key Findings*

| Component | Design | Key finding |
| --- | --- | --- |
| Layered package | Routes, service, data per feature; one-way dependencies | Storage swapped from JSON to SQLAlchemy behind unchanged layer rules |
| Application factory | Environment-driven config classes | Testing config uses an in-memory database |
| Data model | User, Recipe, Rating with foreign keys | Each schema change recorded as an Alembic migration |
| Caching | Recipe list and rating summary, 60-second timeout | Ninefold warm speedup; stale-read bug reproduced and fixed |
| Rate limiting | Per-address limits on auth and ratings | 3, 5, and 10 requests per minute respectively |
| Tests | Four tests: health, auth flow, validation, CRUD and ownership | Core flows covered; caching and ratings untested |

The caching work is the project's centerpiece. The recipe list endpoint is cached for 60 seconds with query-string-aware keys, so owner-filtered variants cache separately, and measured response time fell from 0.016 s cold to approximately 0.0017 s warm, a ninefold improvement. The project then deliberately reproduced the classic invalidation failure: after a recipe was created successfully, the cached list continued to serve the pre-write response, omitting the new recipe, while the detail endpoint showed it immediately. The documented lesson is precise: a successful database write does not update or expire an in-process cache entry by itself. The fix clears the cache immediately after each successful write, never before the write and never on a failed one, and the notes verify the corrected sequence request by request. The same notes generalize the experience into a never-cache list covering authentication and permission checks, account balances and payment status, user-specific data, and anything that must reflect a just-completed write, on the grounds that users read stale data as a failed save.

The limitations are equally concrete. The README and refactor plan lag the code: both still describe JSON-file persistence, the plan leaves the database step unchecked although it is done, and the API table omits the ratings endpoints. The test suite contains four tests covering health, the authentication flow, registration validation, and recipe CRUD with ownership, but nothing for caching behavior, rate limiting, or ratings, which are precisely the newest and most failure-prone features. Cache and rate-limiter storage are in-process memory, which is correct for a single-process deployment but would give each worker its own cache and counters under a multi-process production server, weakening both the invalidation fix and the limits. The production configuration also inherits a development default secret key rather than requiring one from the environment, a gap the refactor plan itself lists as future work.

## Discussion

Recipe Box's value as a case study lies in the order of its decisions. Layering came first, before the features that would have made layering painful, and it paid for itself immediately: the persistence layer was replaced wholesale, from JSON files to an ORM with migrations, without disturbing routes or services, which is exactly the swap the layer rules were designed to permit. The caching episode shows the complementary discipline. Rather than treating the stale-read bug as an embarrassment, the project reproduced it on purpose, recorded the failing request sequence, fixed it at the write side, verified the fresh sequence, and wrote down the general rule. That reproduce-fix-verify-document loop is what separates an experiment from an anecdote, and the resulting never-cache list is transferable to any system considering a cache. The documentation lag cuts the other way: a reader who trusts the README will believe data lives in JSON files and that ratings do not exist, so the project's own record understates what was built. Keeping the refactor plan's checkboxes and the API table current is cheap insurance against that drift, and adding tests for cache invalidation, rate limits, and ratings would protect the behaviors the notes worked hardest to establish.

## Conclusion

Recipe Box demonstrates that a roughly thousand-line Flask API can carry production-grade structure without production-grade complexity: an application factory, layered features with one-way dependencies, ORM persistence with migrations, ownership-aware authorization, rate limiting, and a cache whose invalidation behavior was reproduced, fixed, and verified rather than assumed. Its key finding is the caching lesson, that a successful write does not invalidate a cache and that write-side invalidation, applied only after successful writes, restores read-your-writes consistency at a ninefold warm-response speedup. Updating the documentation to match the code, extending tests to the newest features, and moving cache and limiter storage out of process memory are the natural next steps.

## References

Fowler, D. (2026). *Recipe-Box* [Computer software]. GitHub. https://github.com/VacantBankruptcy101/Recipe-Box

Pallets. (n.d.). *Application factories*. https://pallet.readthedocs.io/en/latest/patterns/appfactories.html
