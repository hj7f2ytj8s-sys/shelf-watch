# Publication audit

Audit with the course audit prompt, run by Claude Code (Claude Sonnet 5.5) from the project root. The audit passes changed no files and ran no project code; fixes and tests came afterwards. The same assistant helped build the project, so this is not an independent review. The repository was already public when it was audited.

## Round 1

- **Date:** 2026-11-30
- **Commit audited:** `d49df02` (`main`, before any changes)

### What was checked

- Git status, tracked and ignored files, and every file path in the history.
- Pattern search of the history for Supabase keys and URLs, other tokens, private keys, database connection strings, assigned secrets, email addresses and local user paths; commit email types.
- Read in full: `README.md`, `.gitignore`, `.env.example`, `requirements.txt`, `schema.sql`, `scraper.py` and `index.html`. The long data line in `index.html` was parsed and its fields and counts checked instead.
- Imports in `scraper.py` against `requirements.txt`; `.gitignore` rules.
- The Supabase database, read only: project status, security advisors, row level security, policies, grants, columns against `schema.sql`, row counts, and requests with the publishable key.

The only key found is the Supabase **publishable** key in `index.html`, which is meant to be public. No secret key, password or private key was found. The security advisors reported nothing, row level security was on for all five tables with read-only policies, and the columns matched `schema.sql`.

The database project was paused when the audit began. With the author's permission it was restored before the database checks. This was the only change made to it.

The secret search was later tested against fake samples. It missed an assignment to a variable named `SUPABASE_SERVICE_KEY`; the pattern was extended and the history searched again, with no further findings.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 1 | Confirmed | No Learning section: nothing about what was learned or a challenge. | `README.md` | **Fixed:** section added. |
| 2 | Confirmed | No limitations or AI assistance statement. | `README.md` | **Fixed:** section added. |
| 3 | Confirmed | No screenshot or demonstration. | `README.md` | **Fixed:** two screenshots added. |
| 4 | Confirmed | User interaction was not described. | `README.md` | **Fixed:** section added. |
| 5 | Confirmed | Setup was incomplete: no clone step, Python version or virtual environment, and no mention that `index.html` holds the author's project address and key. | `README.md`, `index.html` | **Fixed:** Setup rewritten. |
| 6 | Confirmed | No audit record. | repository root | **Fixed:** this document. |
| 7 | Confirmed | No document type, character set or viewport declaration. | `index.html` | **Fixed:** added. |
| 8 | Confirmed | Loading a simulated file with `--from-json` ignored its `simulated` field, so artificial prices could be stored as real. | `scraper.py` lines 246–255 | **Fixed:** the field is respected. |
| 9 | Confirmed | A price change was labelled with the book's latest run, not the run that observed it (visible from a third run on). | `index.html` lines 300–309 | **Fixed:** the run is matched to the change. |
| 10 | Confirmed | The database project was paused, so the page could only show its saved snapshot. | Supabase project | **Fixed:** restored. It can pause again; noted in the README. |
| 11 | Improvement | `.env.local`, virtual environments, logs and system files were not ignored. | `.gitignore` | **Fixed:** rules added; `.env.example` stays tracked. |
| 12 | Improvement | Package versions were not pinned. | `requirements.txt` | **Fixed:** pinned to the tested versions. |
| 13 | Improvement | No automated tests. | repository | **Documented:** README and test log. |
| 14 | Improvement | No `LICENSE` file. | repository root | **Open:** the choice of license is the author's. |
| 15 | Improvement | The database's public roles hold default write permissions. Row level security blocks inserts, updates and deletes; revoking them would add a second barrier. | Supabase grants | **Documented:** not changed, because database access during the audit was read only. |
| 16 | Improvement | No script regenerates the embedded snapshot. | `index.html` | **Documented** in the README. |
| 17 | Improvement | Saving a run is not one transaction, a failing listing page ends the run unsaved, and file loads stamp prices with the loading time. | `scraper.py` | **Documented** in the README. |
| 18 | Possible concern | Paged requests sorted by non-unique columns could skip or repeat rows. Three live fetches returned every row once. | `index.html` lines 236–239 | **Fixed** as a precaution: unique tie-breakers added. |
| 19 | Possible concern | The project address and publishable key are in the page. | `index.html` | **Accepted:** public by design; read-only access checked. |
| 20 | Possible concern | Opening the page contacts Supabase, Google Fonts and books.toscrape.com. | `index.html` | **Documented** in the README. |
| 21 | Possible concern | Commit metadata includes the author's name; the email is a GitHub no-reply address. | Git history | **Accepted.** |

To recommend for finding 15 (not run or tested), in the Supabase SQL Editor:

```sql
revoke insert, update, delete, truncate, references, trigger
on all tables in schema public from anon, authenticated;
```

### Checks after the fixes

Before fixing, tests on `d49df02` reproduced findings 7, 8 and 9. After the fixes, all checks in [`docs/test-log.txt`](docs/test-log.txt) passed on commit `7c67fe0`, including a full scrape of 1,000 books. Testing also found one more issue:

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 22 | Confirmed | The label "Run 2 (sim.)" was cut off in the price chart. | `index.html` | **Fixed:** the chart points were moved inward. |

## Round 2

- **Date:** 2026-11-30
- **Commit audited:** `55b6553`

### What was checked

- The same prompt, with the round 1 searches repeated on the updated history (6 commits): Git status, tracked and ignored files, history paths, secrets, email addresses and local paths, commit email types, ignore rules.
- The code changes reviewed, and the new README compared with the code.
- README section headings and relative links, image metadata, and the content of the default branch.
- Database security advisors, row level security and policies again, read only.

### Results

- No secret key, password or private key; the publishable key remains the only key. One email-like match inside the compressed pixel data of a screenshot is not text.
- No metadata chunks in the screenshots; all README links resolve.
- The database advisors reported nothing; five tables had row level security and five read-only policies.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 23 | Confirmed | The default branch does not yet contain the fixes or the new documentation. | `main` | **To resolve** by merging the pull request for this branch. |
| 24 | Confirmed | The README implied that `--from-json` needs `--db` to write to the database; it writes without it. | `README.md`, `scraper.py` | **Fixed** in the README; behaviour unchanged. |
| 25 | Improvement | The README allows Python 3.9 or newer, but only 3.9.6 was tested. | `README.md` | **Documented** in the README. |
| 26 | Possible concern | The new commits carry a private relay email address, unlike the first commit. | Git history | **Accepted:** a relay address hides the real one. |

## Final check (2026-11-30)

On a fresh clone of commit `b4b9a93`, made without a login:

- `requirements.txt` installed in a new environment, and a 5-book scrape finished without errors.
- All 6 database saving checks (stand-in client) and all 26 front end checks passed without console errors.
- The page also loaded live data with `SNAPSHOT` set to `null`, as the Setup section describes for another database; the author's database stood in.
- The repeated history search (8 commits) found nothing new.

This was not a third audit round.

## Remaining limitations and accepted risks

- No `LICENSE` file (finding 14) and no automated tests in the repository (finding 13).
- Default write permissions of the public database roles remain (finding 15).
- Scraper behaviour listed in finding 17, and no script for the snapshot (finding 16).
- The database can pause again (finding 10).
- Author name and email addresses of the relay or no-reply type in Git history (findings 21 and 26).

## Not verified

- Writing to the real database after the changes, and running `schema.sql` on a new project.
- Other Python versions, Windows, Linux and browsers other than Chrome.
- Terms of use of Supabase and Google Fonts, and rights to the cover images on the practice site.
- A pattern search and manual review cannot prove that no sensitive data or security problem exists.
