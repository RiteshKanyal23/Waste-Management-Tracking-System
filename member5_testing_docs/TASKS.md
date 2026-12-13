# Member 5: Testing & Documentation

## Role
You are the Testing and Documentation owner for the Waste Management Tracking System. You write and run the 15 automated tests in `test_app.py` using Python's `unittest` and the Flask test client with isolated temporary databases, maintain `README.md`, and handle manual browser testing, screenshots, user manual, project report, and viva slides.

## What to Learn First
- Python `unittest` (`unittest.TestCase`, `setUp`, `tearDown`, `assertEqual`, `assertIn`, `assertIsNone`)
- Flask test client (`app.test_client()`, `.get()`, `.post()`, `follow_redirects=True`, `session_transaction`)
- Using temporary files (`tempfile.mkstemp`) so tests never touch the real database
- Markdown formatting for `README.md` and documentation

## Step-by-Step Task List
1. **Configure isolated test databases:** Before importing `app`, set `os.environ["WMTS_DATABASE"]` to a temporary file, and in `setUp()`/`tearDown()` create and delete a fresh temporary `.db` file for every test so `waste_management.db` is never touched.
2. **Write auth tests (Tests 1–6 & 15):** Test valid registration, duplicate email rejection, `< 6` character password rejection, valid login, wrong password rejection, `/dashboard` redirect when logged out, and `/logout`.
3. **Write citizen request tests (Tests 7–8, 11–13):** Test valid request creation (`Pending`), empty description rejection, blocking another citizen (`403`), cancelling a `Pending` request, and rejecting cancellation of an `In Progress` request.
4. **Write admin tests (Tests 9–10, 14):** Test admin updating status to `Collected` with a remark (and citizen seeing both), blocking citizens from `/admin` (`403`), and verifying an unused status filter shows no results.
5. **Run the automated tests:** Execute `python -m unittest -v test_app.py` and confirm all 15 tests pass with `OK`. Report any failing tests to Member 1 and the responsible owner.
6. **Write `README.md`:** Document what the project does, the tech stack, install/run instructions, demo admin credentials (`admin@wmts.com` / `admin123`), how to run tests, and the folder structure.
7. **Complete final QA & presentation docs:** Perform manual browser testing on desktop and phone sizes, take screenshots, and prepare the project report, user manual, and viva slides.

## Files in the Main Project That Belong to You
- `test_app.py`
- `README.md`
- Project documentation deliverables (screenshots, report, user manual, viva slides)

## What to Hand to Other Members and When
- **After every team merge:** Run `python -m unittest -v test_app.py` and share the pass/fail results with Member 1 (and notify Member 2, 3, or 4 if a specific feature fails).
- **Before final submission:** Hand the verified `test_app.py`, `README.md`, screenshots, report, user manual, and viva slides to Member 1 for packaging into the final zip.

## You Are Done When
- [ ] Running `python -m unittest -v test_app.py` passes all 15 tests (`OK`).
- [ ] Running the tests never modifies or creates rows in the main `waste_management.db`.
- [ ] `README.md` clearly explains installation, running the server, admin login, tests, and folder structure.
- [ ] Manual browser tests pass for citizen, admin, and `/tips` flows on desktop and mobile widths.
- [ ] Report, screenshots, user manual, and viva slides are ready.

## 5 Viva Questions & Short Answers
1. **Why do tests use a temporary database instead of `waste_management.db`?**
   So tests start clean every time, do not depend on leftover data, and never delete or corrupt real user data.
2. **What does `app.test_client()` let us do without starting a live server?**
   It simulates HTTP `GET` and `POST` requests directly against Flask routes in memory and lets us inspect status codes, HTML responses, and sessions.
3. **What is the difference between `setUp()` and `tearDown()` in `unittest`?**
   `setUp()` runs before each test method to prepare a fresh database and client, while `tearDown()` runs afterward to delete the temporary file.
4. **Why do we test both happy paths and failure cases (like wrong passwords or unauthorized access)?**
   Testing failure cases proves validation rules and security checks (`403`, redirects, flash errors) actually block invalid actions.
5. **What does `follow_redirects=True` do in test client calls?**
   It automatically follows `302` redirects so the test can check the final rendered page and flash messages.
