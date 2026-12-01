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
| 14 | Improvement | No `LICENSE` file. | repository root | **Fixed** after round 3: the author chose the MIT License. |
| 15 | Improvement | The database's public roles hold default write permissions. Row level security blocks inserts, updates and deletes; revoking them would add a second barrier. | Supabase grants | **Fixed** after round 3: the author ran the command below; checked on 2026-11-30. |
| 16 | Improvement | No script regenerates the embedded snapshot. | `index.html` | **Documented** in the README. |
| 17 | Improvement | Saving a run is not one transaction, a failing listing page ends the run unsaved, and file loads stamp prices with the loading time. | `scraper.py` | **Documented** in the README. |
| 18 | Possible concern | Paged requests sorted by non-unique columns could skip or repeat rows. Three live fetches returned every row once. | `index.html` lines 236–239 | **Fixed** as a precaution: unique tie-breakers added. |
| 19 | Possible concern | The project address and publishable key are in the page. | `index.html` | **Accepted:** public by design; read-only access checked. |
| 20 | Possible concern | Opening the page contacts Supabase, Google Fonts and books.toscrape.com. | `index.html` | **Documented** in the README. |
| 21 | Possible concern | Commit metadata includes the author's name; the email is a GitHub no-reply address. | Git history | **Accepted.** |

Command for finding 15, run in the Supabase SQL Editor after round 3 and added to `schema.sql`:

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
| 23 | Confirmed | The default branch does not yet contain the fixes or the new documentation. | `main` | **Fixed:** merged with pull request #1 (commit `b096f9d`). |
| 24 | Confirmed | The README implied that `--from-json` needs `--db` to write to the database; it writes without it. | `README.md`, `scraper.py` | **Fixed** in the README; behaviour unchanged. |
| 25 | Improvement | The README allows Python 3.9 or newer, but only 3.9.6 was tested. | `README.md` | **Documented** in the README; after round 3 the requirement became Python 3.11.5, tested with 3.15.2. |
| 26 | Possible concern | The new commits carry a private relay email address, unlike the first commit. | Git history | **Accepted:** a relay address hides the real one. |

## Final check (2026-11-30)

On a fresh clone of commit `b4b9a93`, made without a login:

- `requirements.txt` installed in a new environment, and a 5-book scrape finished without errors.
- All 6 database saving checks (stand-in client) and all 26 front end checks passed without console errors.
- The page also loaded live data with `SNAPSHOT` set to `null`, as the Setup section describes for another database; the author's database stood in.
- The repeated history search (8 commits) found nothing new.

This was not a third audit round.

## Round 3

- **Date:** 2026-11-30
- **Commit audited:** `b096f9d` (`main`)
- **Run by:** the author submitted the course audit prompt to Claude Code in a separate session for this project.

### What was checked

Reported by that session: Git state, a secret search of all 10 commits, the published key, `.env.example`, personal data, a read-only database check, dependencies and their advisories, the README topics and the pull request text. It ran no project code and found no blocker. Its findings were then checked in the main session, which also looked up advisories for the indirect packages.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 27 | Confirmed | `requests` 2.32.5 (CVE-2026-25645) and `python-dotenv` 1.2.1 (CVE-2026-28684) had known advisories. The affected functions are not used by the project. | `requirements.txt` | **Fixed:** updated; Python 3.11.5 or newer required. |
| 28 | Confirmed | Six indirect packages (`anyio`, `h2`, `hpack`, `multidict`, `soupsieve`, `urllib3`) also had advisories. | installed packages | **Fixed:** all 36 packages updated and pinned; OSV listed no advisories for these versions on 2026-11-30. |
| 29 | Possible concern | The public roles could still `truncate`, which row level security does not cover. Not exploited or tested. | Supabase grants | **Fixed:** the author removed the permissions; the roles now hold only read permission (finding 15). |
| 30 | Possible concern | Names in commit history, with the course and school named, identify the author. | Git history, `README.md`, `scraper.py` | **Accepted:** coursework submitted under the author's name; history not rewritten. |
| 31 | Possible concern | Third-party book titles and cover images are republished; rights not verified. | `index.html`, `docs/screenshots/` | **Documented** in the README. |
| 32 | Improvement | Ignore rules missed other output files, other environment files, `env/` and assistant settings. | `.gitignore` | **Fixed.** |
| 33 | Improvement | The help text said `--simulate` needs `--db`, but it also changes the JSON file. | `scraper.py` | **Fixed.** |
| 34 | Improvement | The code and README gave different run times. | `scraper.py`, `README.md` | **Fixed.** |

The round also repeated the outdated line for finding 23 and the missing license (finding 14), both now fixed, and the missing automated tests (finding 13).

### Checks after the fixes

On commit `bc8db81`, with Python 3.15.2 and the new packages, all checks in [`docs/test-log.txt`](docs/test-log.txt) passed (2026-12-01), including a full scrape and a read of the live database. A query of the database grants on 2026-12-01 showed read permission only for the public roles.

## Remaining limitations and accepted risks

- No automated tests in the repository (finding 13).
- Scraper behaviour listed in finding 17, and no script for the snapshot (finding 16).
- The database can pause again (finding 10).
- Names and relay or no-reply email addresses in Git history (findings 21, 26 and 30).
- Rights to third-party book data and cover images (finding 31).

## Not verified

- Writing to the real database after the changes, and running `schema.sql` on a new project.
- Python versions other than 3.15.2, Windows, Linux and browsers other than Chrome.
- Terms of use of Supabase and Google Fonts, and rights to the cover images on the practice site.
- A pattern search and manual review cannot prove that no sensitive data or security problem exists.
