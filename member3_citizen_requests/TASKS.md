# Member 3: Citizen Request Features

## Role
You are the Citizen Features owner for the Waste Management Tracking System. You build all logged-in citizen backend routes: the personal `/dashboard`, the `/request/new` submission and validation logic, the `/request/<id>` detail view with ownership protection, and the `POST` route to cancel a `Pending` request.

## What to Learn First
- Flask routing (`@app.route`, dynamic URLs like `/request/<int:request_id>`, `methods=["GET", "POST"]`)
- Reading form inputs (`request.form.get`) and validating strings and dates (`datetime.strptime`)
- SQLite queries with `WHERE`, `ORDER BY`, `INSERT`, `JOIN`, and `DELETE` using `?` placeholders
- Authorization checks (comparing `req["user_id"]` with `session["user_id"]` and checking `session["role"]`)
- HTTP status codes (`403 Forbidden`, `404 Not Found`) and flash messages

## Step-by-Step Task List
1. **Define allowed constants:** Use `WASTE_TYPES` (`Household`, `Plastic`, `Organic / Kitchen`, `Electronic`, `Construction debris`, `Hazardous`, `Other`) and `STATUS_STEPS` (`Pending`, `In Progress`, `Collected`).
2. **Build `/dashboard` (`GET`):** Protect with `@login_required`. Query all requests where `user_id = ?` (`session["user_id"]`) ordered newest first (`ORDER BY created_at DESC, id DESC`), and count how many are `Pending`, `In Progress`, and `Collected`.
3. **Build `/request/new` (`GET`, `POST`):** Protect with `@login_required`. On `POST`, validate that `waste_type` is in `WASTE_TYPES`, `description`, `address`, and `area` are non-empty, and if `preferred_date` is provided it matches `YYYY-MM-DD`.
4. **Save valid requests:** Insert the new request into `requests` using `?` placeholders with `status = 'Pending'`, commit, flash a success message, and redirect to `/dashboard`.
5. **Build `/request/<int:request_id>` (`GET`):** Protect with `@login_required`. Fetch the request joined with `users` (`name`, `email`). Return `404` if missing. If the logged-in user is not an admin and not the request owner, return `403`. Pass `req`, `status_steps`, and `current_step_index` to the template.
6. **Build `/request/<int:request_id>/cancel` (`POST`):** Protect with `@login_required`. Fetch the request (`404` if missing), block non-owners with `403`, reject if status is not `'Pending'` (flash error), and otherwise delete the request using `?` placeholders and redirect to `/dashboard`.

## Files in the Main Project That Belong to You
- `app.py` (`WASTE_TYPES`, `STATUS_STEPS`, `dashboard`, `request_new`, `request_detail`, `cancel_request`)

## What to Hand to Other Members and When
- **First:** Wait for Member 1 (`login_required`, `session`) and Member 2 (`get_db`, `requests` table schema).
- **Once routes are drafted:** Give Member 4 the exact template variable names (`requests`, `counts`, `waste_types`, `form_data`, `req`, `status_steps`, `current_step_index`) and route URLs (`/dashboard`, `/request/new`, `/request/<id>`, `/request/<id>/cancel`).
- **When complete:** Send your finished code in `my_work/` to Member 1 for merging into `app.py`.

## You Are Done When
- [ ] All four citizen routes require login (`@login_required`).
- [ ] `/dashboard` shows only the logged-in user's requests, newest first, with status counts.
- [ ] `/request/new` rejects empty descriptions, addresses, areas, or invalid waste types.
- [ ] `/request/<id>` blocks other citizens with `403` while still letting admins view any request.
- [ ] `/request/<id>/cancel` works only via `POST`, only for the owner, and only when status is `Pending`.
- [ ] All SQL queries use `?` placeholders.

## 5 Viva Questions & Short Answers
1. **Why is cancelling a request a `POST` route instead of a `GET` route?**
   `POST` is used for actions that change or delete data so a link click or browser prefetch cannot accidentally cancel a request.
2. **How do you stop one citizen from viewing another citizen's request?**
   We compare `waste_request["user_id"]` with `session["user_id"]` and call `abort(403)` if they do not match (unless the user's role is `"admin"`).
3. **Why do we order `/dashboard` by `created_at DESC, id DESC`?**
   `DESC` puts the newest requests at the top, and `id DESC` breaks ties if two requests are created in the same second.
4. **Why do we validate waste type and date on the server even though HTML `<select>` and `required` exist?**
   HTML attributes can be bypassed by sending custom HTTP requests, so the server must always validate every input.
5. **Why does cancelling delete the row instead of setting `status = 'Cancelled'`?**
   The database `CHECK` constraint only allows `'Pending'`, `'In Progress'`, and `'Collected'`, so deleting the pending row keeps the schema valid.
