# Our changes to AbyssalLib

AbyssalLib is made by DarkSoul (darksoulq) (MIT). This file lists everything ATDisc changed in it.
Anything not listed here is the author's original code. The author's code alone is on the branch `original`;
`python tools/fork.py diff AbyssalLib` in the ATDisc workspace shows the exact difference.

Each entry needs What, Why, Files (in backticks, `*` allowed), Since and Status. How it works:
`plugins/MODIFYING.md` in the workspace.

## C1: Project files

- **What:** This document, the version number, and `build/` in `.gitignore`.
- **Why:** Keeps our changes apart from the author's code and labels the build as ours.
- **Files:** `.gitignore`, `build.gradle.kts`
- **Since:** 2.5.0-mc.26.3-alpha.13
- **Status:** active

## C2: One database thread instead of an unlimited number

- **What:** Each SQLite database (statistics, blocks, energy, permissions) uses one background thread, which ends after a minute without work. Closing a database first finishes the waiting writes (15 s at most), and the statistics database is now closed when the server stops.
- **Why:** The author's version saves a statistic for every block broken and could start a new thread for each. On 2026-12-27 at 00:42 CET that used up the live server's threads, and it crashed at 00:46. Test with 400 block breaks in one tick: 514 threads before, 133 after (133 without load); 5,000 more right before a stop were all saved.
- **Files:** `src/main/java/com/github/darksoulq/abyssallib/common/database/relational/sql/Database.java`, `src/main/java/com/github/darksoulq/abyssallib/world/data/statistic/PlayerStatistics.java`, `src/main/java/com/github/darksoulq/abyssallib/bootstrap/PluginShutdown.java`
- **Since:** 2.5.0-mc.26.3-alpha.13-atdisc.1
- **Status:** active
- **When updating:** Still needed while `sql/Database.java` uses `newCachedThreadPool()`. The other database types (H2, MySQL, MongoDB and so on) still do; we don't use them.

## Updates from the author

| Date | Author's version | Our version | Notes |
| :--- | :--- | :--- | :--- |
| 2026-12-26 | 2.5.0-mc.26.3-alpha.13 | | Starting point |
