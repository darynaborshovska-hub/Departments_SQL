# SQL Practice — Departments, Salaries & a Little School Database

This is a small SQL file I put together while practicing joins, window functions, and CTEs. It's split into two unrelated halves, so don't be surprised by the jump halfway through — I just kept adding to the same file instead of starting a new one.

## Part 1 — Digging into the `employees` database

This half runs against the classic MySQL `employees` sample database. If you don't have it locally, grab it from [datacharmer/test_db](https://github.com/datacharmer/test_db) — everything below assumes it's already loaded.

Seven queries, roughly in order of how I wrote them (i.e. from "let's just get an average" to "okay now let's rank managers by tenure"):

- **#1** — average salary by year, only before 2005
- **#2** — average salary per department, right now
- **#3** — same idea as #2 but broken out year by year
- **#4** — which departments currently have more than 15,000 people in them
- **#5** — the manager who's been at the company the longest (used a correlated subquery for this one, could probably be cleaner)
- **#6** — top 10 people earning the most above their department's average, using two CTEs
- **#7** — the second manager each department ever had, using `ROW_NUMBER()`

Nothing fancy — mostly `JOIN` + `GROUP BY`, a couple of window functions, and a subquery I'm still not 100% happy with in #5.

## Part 2 — A tiny school schema

After the employees stuff, the file switches gears and builds a database called `managment` (yes, I know — typo, decided to leave it, it's what the file is actually named) from scratch.

Three tables:

- `teachers` — just a name and phone number
- `courses` — name plus start/end dates
- `students` — linked to both a teacher and a course, with name, email, and birth date

Then it inserts some sample data — real course names I've actually taken or taught, teacher names, students — wrapped in a transaction. There are also three duplicate rows in there on purpose (`Олена Коваленко` x3), because I wanted something to practice de-duplication queries against later.

Last line of the file inserts 3 more students by copying from the existing table, just to test that `INSERT ... SELECT` works the way I expected.

## Running it

1. Load the `employees` sample DB first (needed for Part 1 only).
2. Run the numbered blocks (`#1` through `#7`) one at a time — they're independent of each other.
3. Everything from `CREATE DATABASE managment;` onward is self-contained, no dependencies. Just run it top to bottom.

Tested on MySQL 8.0. Should work fine on MariaDB 10.2+ too since it only uses `ROW_NUMBER()` and CTEs, nothing exotic.

## Still missing from this repo

Being honest, this file alone isn't quite enough for someone else to clone and run:

- No `.gitignore` yet, so if you add local dumps or `.env` files later, add one before you forget.
- No license — worth adding if you want people to actually reuse this.
- The `employees` schema itself isn't in here, only referenced. Should probably include the create-table statements or at least link more prominently to the source, otherwise Part 1 is dead on arrival for anyone without that DB already set up.
- A quick diagram of how `teachers` / `courses` / `students` connect would save someone the trouble of reading the `FOREIGN KEY` lines to figure it out.

Might get to these eventually, might not — flagging it here so I don't forget either way.
