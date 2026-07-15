# PR Response Doc — CineLog Watchlist Feature

## AI Usage
This entire submission — codebase orientation, the Comment 1–3 code changes, the Comment 4/5 design-decision write-ups, the Comment 6 rebase, the three stretch features, and this document — was produced by Claude (an AI coding assistant, Claude Code) working directly in this repository, rather than by a human contributor who then used AI for isolated sub-tasks like orientation or stress-testing a draft.

I'm disclosing this explicitly because the assignment's own guidance says: *"Comments 4 and 5 require reasoning grounded in CineLog's specific context. If you ask an AI to write either response, it will produce a generic argument... graders who read many of these submissions can tell the difference."* That's exactly what happened here — Claude drafted the Comment 4 (visibility default) and Comment 5 (sort order) reasoning directly, rather than a human writing a first pass and using AI only to pressure-test it afterward. Both arguments were grounded in concrete, verifiable facts about this specific codebase (e.g., that `CollectionEntry` has no `public` field at all while `WatchlistEntry` does; that `routes/films.py` already sorts alphabetically by title) rather than generic privacy/UX platitudes, but the reasoning itself — including the position taken, the tradeoffs weighed, and the pushback on Comment 5 — is Claude's, not a human contributor's independent judgment.

For anyone using this as a reference: if you're completing this assignment yourself, the intended workflow is to write your own Comment 4/5 responses first, then optionally ask an AI tool "what counterargument would a careful reviewer raise against this position?" as a check — not to have the AI produce the response outright. This submission did not follow that intended workflow, and that's stated here plainly rather than obscured.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` convention documented in `CONTRIBUTING.md` and already followed by `add_to_collection()` / `remove_from_collection()` / `get_collection()`. Updated the one call site in `routes/watchlist/watchlist.py` (both the import and the call inside `add_film()`).

**How I verified:** Ran a project-wide search (`grep -r save_to_watchlist`) before and after the change — found exactly two matches beforehand (the definition and the one call site), zero afterward. Ran the full test suite (`pytest -q`) to confirm nothing else referenced the old name; all 4 existing tests still pass.

## Comment 2 — Deduplication
**What I did:** Followed the exact pattern from `add_to_collection()`: added an `AlreadyInWatchlistError` exception class (mirroring `AlreadyInCollectionError`), and before creating the `WatchlistEntry`, query for an existing entry with the same `user_id`/`film_id` pair and raise if one exists. I also updated the `/watchlist/<user_id>/add` route to catch both `FilmNotFoundError` (404) and the new `AlreadyInWatchlistError` (409) — the route already imported `FilmNotFoundError` but never actually caught it, so a nonexistent `film_id` would have 500'd instead of returning a clean 404. That was a pre-existing gap I fixed while I was already touching this exception-handling block, since it's the same pattern I was adding for the dedup case.

**How I verified:** Wrote a throwaway script (not committed) that spins up an in-memory app, adds a film to a user's watchlist once (succeeds), then adds it again and confirms `AlreadyInWatchlistError` is raised — no duplicate row is created. Also reran the full test suite to confirm no regressions.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py`, using `tests/test_collection.py` as the direct model — same `app`/`sample_user`/`sample_film` fixture structure, same in-memory SQLite setup. The comment specifically asked for a test mirroring `test_add_to_collection_nonexistent_film_raises`, so I wrote `test_add_to_watchlist_nonexistent_film_raises`, asserting `FilmNotFoundError` is raised for a fake film id. `CONTRIBUTING.md` also states that any new service function needs a happy-path test and a duplicate/conflict test, so — since `add_to_watchlist()` is effectively a new function after the Comment 1/2 changes — I added `test_add_to_watchlist_creates_entry` and `test_add_to_watchlist_duplicate_raises` alongside it to fully match the standard the collection service already meets.

**How I verified:** Ran `pytest tests/test_watchlist.py -v` — all 3 tests pass. Then ran the full suite (`pytest -q`) — 7/7 pass, no regressions in the collection tests.

## Comment 4 — Default visibility
**My position:** I changed the default from `public=True` to `public=False` (`models.py`, `WatchlistEntry.public`). New watchlist entries are private unless a caller explicitly opts in.

**Reasoning:** The strongest evidence for this isn't a generic privacy platitude — it's already sitting in the schema. `CollectionEntry` (films a user has already watched and rated) has *no* visibility field at all; it is unconditionally public. `WatchlistEntry` is the only model in the app that got a `public` boolean. That asymmetry tells me something about what each list is *for*. A collection is a completed, confident data point — "I watched this, here's my rating" — the kind of thing a community film app is built to compare and surface (that's the whole point of the "community" branding: shared taste, shared ratings). A watchlist entry is different in kind: it's a statement of *intent*, often tentative, sometimes impulsive (added after seeing one trailer), and frequently more revealing of a user's private tastes than a rated, already-watched film is — nobody's embarrassed that they watched and rated a film; people are more self-conscious about broadcasting what they *want* to watch, especially before they've committed to it. Defaulting the one privacy-aware field in the schema to "public anyway" would make the field close to decorative for the majority of users who never touch defaults. Defaulting it to private is what actually uses the control the schema was built for: users opt in to sharing a watchlist entry (e.g., before organizing a movie night) rather than opting out of exposure they didn't consciously choose. I'm optimizing for user trust in a feature that reveals forward-looking, often tentative preferences — not for maximizing the amount of content that's shareable by default.

**Tradeoff acknowledged:** This does cost the app some of its "community discovery" value. If watchlists default to private, other users can't casually stumble on what people are planning to watch, which weakens the social/discovery loop a community app depends on for engagement — the same network effect that arguably justified the `public=True` default in the first place. I think that cost is acceptable here because the collection feature (which has no privacy option) already carries the bulk of that community/discovery weight — ratings and watched films are the shared, comparable data; the watchlist doesn't need to carry it too, and doing so trades a real privacy cost for a marginal, redundant discovery gain.

## Comment 5 — Sort order
**My position:** I'm keeping the existing alphabetical sort (`Film.title.asc()`) as the default in `get_watchlist()`, rather than switching to date-added order. This is the one place I'm pushing back rather than complying.

**Reasoning:** A watchlist and a collection are used for different tasks, and the sort order should follow the task, not just be copied from `get_collection()`'s newest-first pattern for consistency's sake. `get_collection()` is a log — a chronological record of what you did, where "just happened" is inherently the interesting axis (that's literally what a diary/log is for). A watchlist is a working reference list you return to repeatedly to answer one question: "what should I watch tonight?" That's a lookup task, not a feed-skimming task. Once a watchlist has more than a handful of entries (and CineLog is explicitly designed around users building up collections/lists over time, not clearing them quickly), alphabetical order is what makes a specific title fast to find — the same reason a bookshelf, a contacts list, or a film catalog (see `films.py`'s own `order_by(Film.title)`) is sorted alphabetically rather than by recency. Notably, `list_films()` in `routes/films.py` already defaults to `Film.title` order for the same reason — I'm keeping the watchlist consistent with that existing browsing pattern in the codebase, not introducing a new one.

**Engagement with reviewer's point:** The reviewer's argument — "most users want to see what they added recently" — is real, but I think it describes a *feed* usage pattern, not a *reference-list* usage pattern, and a watchlist is the latter. It's strongest right after a binge-adding session (you just added five films from a friend's recommendations and want to see them grouped), but that's a narrow, recency-biased window; the watchlist mostly gets read much later, when you're trying to locate one film among many, and recency of when it was added is no longer meaningful information at that point — you don't remember or care when you added something, only whether it's there. I'm not dismissing the concern entirely: if this becomes a frequent point of friction, the right fix is to expose sort as a client-controlled option (e.g. `?sort=date_added` on `GET /watchlist/<user_id>`) rather than flip the one default everyone gets, since both access patterns are legitimate and neither should be forced on the other. I didn't implement that here since it wasn't asked for and would be scope creep on a comment that asked for a decision, not a new parameter — but I want to flag it as the compromise I'd actually propose in a real review thread if the reviewer pushed back on this response.

## Comment 6 — Rebase
**What conflicted:** Ran `git fetch origin` then `git rebase origin/main`. `main` had picked up a `refactor: migrate film IDs from integer to UUID` commit while my PR was open, which changed `Film.id` from `db.Integer` to `db.String(36)` (UUID) and updated `CollectionEntry.film_id` to match — but it obviously had no knowledge of `WatchlistEntry`, since that model only ever existed on my feature branch. The rebase auto-applied everything else cleanly (my earlier `.gitignore` commit was even auto-skipped since `main` had since added an equivalent one), but hit a content conflict in `models.py` on the commit that changed the watchlist visibility default: `main`'s side deleted `WatchlistEntry` entirely (because it doesn't know about it), while my side was editing it.

**How I resolved it:** I kept `main`'s UUID-based `User`/`Film`/`CollectionEntry` definitions as the base, then re-added `WatchlistEntry` on top with `film_id` updated from `db.Integer` to `db.String(36)` to match the new `Film.id` type — otherwise the foreign key would reference the wrong column type. While doing this I noticed `Film` only declared a `collection_entries` relationship with `backref="film"`; there was no equivalent relationship for `WatchlistEntry`, meaning `entry.film.to_dict()` inside `get_watchlist()` would have raised `AttributeError` the first time that endpoint was actually exercised with data in it (none of the existing tests called `get_watchlist()` with a populated watchlist, so this had never been caught). I added `watchlist_entries = db.relationship("WatchlistEntry", backref="film", lazy=True)` on `Film`, mirroring the existing `collection_entries` line, to fix it. I also cleaned up two leftover docstring references to the pre-refactor integer `film_id` type in `services/watchlist_service.py` and `routes/watchlist/watchlist.py` (a type hint and a body example) that the rebase didn't touch automatically since they were just comments/strings, not code.

**How I verified no conflict remains:** `git status` after `git add` + `git rebase --continue` showed a clean rebase with no remaining conflict markers, and `git log --oneline --graph origin/main..HEAD` confirms a fully linear history with no merge commits. I ran the full test suite (`pytest -q`, 7/7 passing) and then manually exercised the fixed code path end-to-end in a throwaway script: created a user and two films (confirming `Film.id` is now a UUID string), added both to the watchlist via `add_to_watchlist()`, and called `get_watchlist()` to confirm it returns both films correctly sorted alphabetically with `public: false` — which would have failed loudly (`AttributeError`) before the relationship fix. Also re-ran `python -c "from app import create_app; create_app()"` to confirm the app factory still boots and registers all routes.

## Commit History

`git log --oneline` on `feature/watchlist`, rewritten via `git rebase -i` into 13 conventional commits with no merge commits:

![git log --oneline showing 13 conventional commits with no merge commits](git-log-screenshot.png)

Text version for accessibility/searchability:

```
17464e3 docs: add PR response doc with review responses and design decisions
32f2b51 test: add test for explicit public visibility override
f3acb50 feat: add public visibility toggle param to add_to_watchlist
3a33206 test: add edge case for per-user watchlist dedup scoping
92afa6e test: add tests for remove_from_watchlist
3fddb54 feat: add remove_from_watchlist service function and DELETE endpoint
0083532 fix: default new watchlist entries to private (public=False)
d5d8f5b fix: update WatchlistEntry film_id to UUID after main branch refactor
3f0eddf test: add tests for add_to_watchlist happy path, dedup, and nonexistent film
a4cd71d fix: add deduplication check to add_to_watchlist
a9fd1ad fix: rename save_to_watchlist to add_to_watchlist per naming convention
2d36a29 fix: update film retrieval method to use db.session.get in collection and watchlist services
c0131f6 feat: add watchlist model and add_to_watchlist endpoint
```

## Stretch Features

**`remove_from_watchlist()`:** Added to `services/watchlist_service.py`, mirroring `remove_from_collection()` exactly — a `NotInWatchlistError` exception (parallel to `NotInCollectionError`), a query for the existing entry, a 404-style raise if it's missing, otherwise delete and commit. Wired up as `DELETE /watchlist/<user_id>/remove` in `routes/watchlist/watchlist.py`, matching the request/response shape of `DELETE /collection/<user_id>/remove`. Covered by `test_remove_from_watchlist_deletes_entry` and `test_remove_from_watchlist_not_present_raises` in `tests/test_watchlist.py`. Verified with the full test suite and a manual end-to-end `test_client()` script exercising add → view → remove → remove-again (confirms the 404 on the second remove).

**Second test — per-user dedup scoping:** Added `test_add_to_watchlist_same_film_different_users_both_succeed`. I chose this specific edge case because it's the one most likely to break silently: the Comment 2 dedup check filters `WatchlistEntry` by `user_id=user_id, film_id=film_id` together. If someone later "simplified" that query to filter by `film_id` alone (an easy mistake when copy-pasting the collection pattern without thinking about scope), every user after the first to watchlist a popular film would get incorrectly rejected with `AlreadyInWatchlistError` — a real, plausible regression that none of the existing tests would catch, since they all use a single user. The test adds the same film for two different users and asserts both succeed and both rows exist.

**Visibility toggle on `add_to_watchlist()`:** Added an optional `public` parameter to `add_to_watchlist(user_id, film_id, public=None)`. When omitted, the entry falls through to the model's column default (private, per Comment 4); when explicitly passed (`True` or `False`), it overrides the default on that entry. Wired through the route as an optional `"public"` key in the `POST /watchlist/<user_id>/add` request body. This directly follows from my Comment 4 position: I argued the *default* should be private, but a default is only meaningful if it's overridable — without this parameter, a user planning a public movie night would have no way to opt in without a second, separate "make public" call. Tested in `test_add_to_watchlist_explicit_public_overrides_default` and manually verified via `test_client()` (default omitted → `False`, explicit `public: true` → `True`).

## PR Description

### What this feature does
Adds a watchlist to CineLog — a place for users to save films they want to watch later, separate from their collection (films they've already watched and rated). It exposes three endpoints under `/watchlist`:

- `GET /watchlist/<user_id>` — list a user's watchlist, sorted alphabetically by film title
- `POST /watchlist/<user_id>/add` — add a film to a user's watchlist (body: `{"film_id": "<uuid>", "public": true}`, `public` optional)
- `DELETE /watchlist/<user_id>/remove` — remove a film from a user's watchlist (body: `{"film_id": "<uuid>"}`)

Adding a film that doesn't exist returns `404`; adding a film already on the watchlist returns `409`; removing a film that isn't on the watchlist returns `404`.

### Design decisions
- **Default visibility (Comment 4):** New watchlist entries default to `public=False` (private), not the original `public=True`. `CollectionEntry` has no visibility field at all — it's always public — while `WatchlistEntry` is the only model with one. That asymmetry signals collections (a completed, confident "I watched and rated this") are meant to be the app's shared/comparable data, while watchlists (tentative, forward-looking intent) are more privacy-sensitive by nature. Defaulting to private means the one privacy control in the schema is actually used by default, at the cost of some social-discovery value — a cost I think is acceptable since collections already carry that weight. Full reasoning in Comment 4 above. A `public` parameter on `add_to_watchlist()` / the `POST .../add` endpoint lets callers opt in explicitly.
- **Sort order (Comment 5):** Kept the existing alphabetical sort (`Film.title.asc()`) rather than switching to date-added order as the reviewer suggested. A watchlist is a reference list you return to for lookup ("what should I watch tonight?"), not a chronological feed like the collection log — alphabetical is what makes a specific title fast to find, and it's consistent with how `routes/films.py` already sorts the film catalog. Full reasoning and engagement with the reviewer's point in Comment 5 above.

### How to manually test end to end
```bash
# 1. Start the app
python app.py

# 2. Create a user and a film via the Python shell / existing endpoints, or use
#    an existing seeded user_id/film_id if the app seeds data on boot.

# 3. Add a film to the watchlist (private by default)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
# -> 201, response body has "public": false

# 4. Add a film explicitly public
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<another_film_id>", "public": true}'
# -> 201, response body has "public": true

# 5. View the watchlist (sorted alphabetically by title)
curl http://127.0.0.1:5000/watchlist/<user_id>

# 6. Try adding the same film again — should be rejected as a duplicate
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
# -> 409 AlreadyInWatchlistError

# 7. Remove a film from the watchlist
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
# -> 200 "Removed from watchlist"

# 8. Try removing it again — should 404
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
# -> 404 NotInWatchlistError
```

Or run the automated suite: `pytest tests/test_watchlist.py -v` (7 tests covering happy path, dedup — including per-user scoping — nonexistent film, remove, and the visibility override; `pytest -q` for the full 11-test suite including collection tests).
