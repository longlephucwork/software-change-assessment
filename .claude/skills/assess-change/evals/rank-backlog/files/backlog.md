# Q1 backlog candidates

1. **Fix: invoice notes with emoji are silently truncated on save.** 9 support
   tickets in the last month; reproduced locally. The rest of the note after the
   first emoji is lost. Fix is a column encoding change plus a migration, ~2 days.
2. **Dark mode.** 3 users asked for it on the feedback board. ~1 week of CSS work,
   every new screen would need both themes.
3. **Migrate SQLite to Postgres.** "For scale" — no performance problems have been
   observed; the DB is 80 MB. ~4 weeks, adds a managed DB service and ops work.
4. **Delete the legacy v1 CSV importer.** Unused since March 2024 according to
   logs, ~1,500 lines with its own test suite that breaks on every dependency
   bump. ~1 day.
