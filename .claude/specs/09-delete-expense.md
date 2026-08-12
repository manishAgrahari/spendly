# Spec: Delete Expense

## Overview
Steps 1–7 built the ability to view expense history and add new expenses, but there is still no way for a user to remove one — `/expenses/<id>/delete` is currently a placeholder `GET` route that returns the literal string `"Delete expense — coming in Step 9"`. This step replaces that placeholder with a real, protected `POST` route so a logged-in user can permanently delete one of their own expenses from the profile page's transaction list, with a confirmation prompt to guard against accidental clicks.

## Depends on
- Step 1: Database setup (`expenses` table with `id`, `user_id` columns must exist)
- Step 3: Login + Logout (session must be set; `/expenses/<id>/delete` must become a protected route)
- Step 4/5: Profile page design + backend (the page the delete action is triggered from and redirects back to)
- Step 7: Add Expense (establishes the pattern of a session-scoped, validated write to the `expenses` table)

## Routes
- `POST /expenses/<int:id>/delete` — delete the expense with the given `id`, but only if it belongs to the logged-in user, then redirect to `/profile` — logged-in only

The existing `@app.route("/expenses/<int:id>/delete")` GET route is replaced with a `POST`-only route (deleting via `GET` is unsafe — links can be prefetched or crawled and trigger an unintended delete).

## Database changes
No database changes. The `expenses` table (see `database/db.py`) already has `id` and `user_id` columns, which is all a scoped `DELETE` needs.

## Templates
- **Create:** none.
- **Modify:** `templates/profile.html` — add a small delete form/button to each row of the transactions table (`tx-table`, around line 87–94). Each row's form posts to `/expenses/<tx.id>/delete` and uses a `confirm()` prompt before submitting. This requires `_get_recent_transactions()` in `app.py` to also select the expense `id`, and the template loop to render it as a hidden action per row.

## Files to change
- `app.py`:
  - `_get_recent_transactions()` — add `id` to the `SELECT` column list so each transaction row carries its own expense id (needed by the delete form in `profile.html`)
  - `delete_expense(id)` — replace the placeholder body with a real view:
    - Change the route decorator to `methods=["POST"]`
    - Add the auth guard: `if not session.get("user_id"): return redirect(url_for("login"))`
    - Run a `DELETE FROM expenses WHERE id = ? AND user_id = ?` using `(id, session["user_id"])` so a user can never delete another user's expense, even by guessing an id
    - Redirect to `url_for("profile")` regardless of whether a row was actually deleted (no error state needed — an id that doesn't belong to the user simply deletes nothing)
- `templates/profile.html`:
  - Add a delete `<form>` (method `POST`, action `/expenses/<tx.id>/delete`) with a submit button in each transaction row, using `onsubmit="return confirm('Delete this expense?')"` for the confirmation prompt (consistent with the project's current no-JS-framework, inline-only approach — `static/js/main.js` is still an empty stub)

## Files to create
None.

## New dependencies
No new dependencies.

## Rules for implementation
- No SQLAlchemy or ORMs — raw `sqlite3` via `get_db()` only
- Parameterised queries only — the expense `id` goes through a `?` placeholder, never string-formatted into SQL
- Passwords hashed with werkzeug (unchanged, no auth logic touched in this step)
- Use CSS variables — never hardcode hex values
- All templates extend `base.html` (unchanged — only `profile.html`, which already does, is modified)
- No inline styles
- Authentication guard: check `session.get("user_id")`; if absent, `redirect(url_for("login"))`
- Delete must be scoped by `user_id` in the `WHERE` clause — never trust the `id` in the URL alone
- Delete route accepts `POST` only, not `GET` — no route in this project should perform a mutation on a `GET` request
- No new reusable abstractions (e.g. no generic "confirm modal" component, no `login_required` decorator) — keep the view as a plain conditional check, consistent with `add_expense()`'s style
- Reuse the existing delete button styling patterns already in `static/css/style.css` (e.g. `.btn-ghost`) rather than introducing a new button variant, unless nothing fits — check before adding new CSS

## Definition of done
- [ ] Sending `POST /expenses/<id>/delete` while logged out redirects to `/login`
- [ ] Visiting `/profile` while logged in shows a delete action on each row of the transactions table
- [ ] Clicking delete shows a confirmation prompt before submitting
- [ ] Confirming delete removes the expense row from the `expenses` table and redirects to `/profile`
- [ ] The deleted expense immediately disappears from `/profile`'s transaction list, total spent, and category breakdown without a server restart
- [ ] Attempting to delete an expense `id` that belongs to a different user does not delete it (row count in `expenses` unchanged) and still redirects to `/profile`
- [ ] Sending `GET /expenses/<id>/delete` no longer works (405 or route not found for `GET`)
- [ ] No hex colour values appear in the modified template markup — only CSS variables
