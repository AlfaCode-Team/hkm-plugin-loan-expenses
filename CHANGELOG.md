# Changelog

## 1.1.0 — 2026-12-09
### Tests

- Pin what `SqlDialect` compiles for all four drivers the kernel supports.
  MySQL, PostgreSQL and SQLite are reachable from a developer machine and the
  rest of this suite runs real SQL against them; SQL Server has no native macOS
  build, so its branch previously shipped written but never executed. Asserting
  the text is not the same as proving a server accepts it and is not offered as
  that — but it does catch a swapped argument, a dropped keyword or a lock hint
  that silently became an empty string. The paging case is the sharp one:
  `LIMIT` takes the count first and `OFFSET … FETCH NEXT` takes the offset
  first, so copying the argument order across compiles to valid SQL that
  returns the wrong page.
- The test harness no longer leaks a database when a migration fails. Between
  `CREATE DATABASE` and the end of `provision()` a throw meant the method never
  returned, so no test ever held the handle `destroy()` is called on and the
  database stayed on the server. Thirty-nine had accumulated across two servers
  this way. The created name is now dropped on the way out and the original
  error re-thrown untouched; the cleanup identifies the database positively,
  from the name this scope minted, rather than matching a pattern.

## 1.0.1 — 2026-11-14

- Remove `.git-msg`, a commit-message scratch file that was staged into the
  first commit and so shipped inside v1.0.0. No code change.

## 1.0.0 — 2026-11-14

First release. Extracted from the akasente project, where it was developed as a
local plugin, into a repository of its own so it can be versioned and installed
like any other HKM plugin.

- Solves `expenses.management`, owning 1 table
  (`expenses`) and shipping their migrations.
- Portable across all four databases the kernel supports: MySQL, PostgreSQL,
  SQLite and SQL Server. Paging and row locking go through `SqlDialect` rather
  than being written once in whichever dialect the author had to hand; booleans
  are bound rather than written as integer literals; no statement repeats a
  named placeholder.
- Verified green on SQLite, MariaDB 13.0.2 and PostgreSQL 18.7. **SQL Server is
  written for but untested** — the development machine has no `pdo_sqlsrv` and
  no server to reach.
