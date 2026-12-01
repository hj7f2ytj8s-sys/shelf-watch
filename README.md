# Shelf Watch: Books to Scrape price tracker

Class project for Applied Programming & AI (NOVA SBE). A Python scraper collects all 1,000 books from [books.toscrape.com](https://books.toscrape.com), a sandbox site without an API, stores them in a Supabase (Postgres) database that tracks price and stock changes over time, and shows the data in a web front end.

![Shelf Watch dashboard with summary figures, the price change table and the catalogue](docs/screenshots/1-dashboard.png)

![Catalogue filtered to changed prices, with one book's price history chart](docs/screenshots/2-price-history.png)

## Purpose

An online shop shows only the price of the moment. Shelf Watch records price and stock on every scrape run, so you can see what changed, browse the catalogue and follow one book over time.

## How it fits together

```
books.toscrape.com  →  scraper.py  →  Supabase (schema.sql)  →  index.html
     (HTML pages)      (requests +      (5 tables, 2 views,      (reads live via
                        BeautifulSoup)   read-only access)        the REST API)
```

## Data collection

`scraper.py` walks through the listing pages of books.toscrape.com and opens every book's page.

- **Fields:** UPC, title, category, star rating, description, image and product links, price in GBP, availability and stock quantity.
- **Politeness:** it waits 0.5 seconds after each page, uses a 15-second timeout and tries each page up to three times.
- **Errors:** a book page that cannot be read is logged and skipped, and the run is marked `partial`. A listing page that still fails stops the whole run.
- **Duration:** a full run reads 1,050 pages (50 listing pages and 1,000 book pages); it took about 13 to 14 minutes in testing.

The front end collects nothing about its users. Opening it sends requests to your browser's usual destinations for this page: Supabase (data), Google Fonts (typefaces) and books.toscrape.com (cover images).

## Data persistence

Stable facts about a book are stored once; everything that can change is stored as a new observation on every scrape run.

| Table | Contents |
|---|---|
| `categories` | One row per genre (50) |
| `books` | Stable attributes; UPC is the natural key |
| `scrape_runs` | One row per scraper execution (status, counts, `is_simulated` flag) |
| `price_history` | One price per book per run, append-only |
| `stock_history` | One stock level per book per run, append-only |

Views: `book_latest` (current state of every book) and `price_changes` (only the moments a price changed, using `lag()`).
Row Level Security: the public key can only read; the scraper writes with the server-side secret key. The public database roles also hold read permission only.

Two other copies of the data exist:

- `books.json`, the scraper's local output file (not tracked by Git).
- A snapshot from 28 October 2026 embedded in `index.html`, shown when the database cannot be reached.

books.toscrape.com never changes its prices, so `--simulate` creates a run with artificial price changes (about 5% of books, up to 10% up or down) to demonstrate the history tracking. Those runs are flagged `is_simulated = true`.

## User interaction

**In the browser**

| Area | What you can do |
|---|---|
| Summary | See the number of books, categories, scrape runs and price changes |
| Price changes | See the 12 largest changes; pick one to open its book card |
| Catalogue | Search titles, filter by category, sort by title, price, rating or stock, show only changed prices, load 50 more |
| Book card | See price, stock, cover and price history per run; open the book on the source site |
| Status badge | Shows whether the data is live or from the saved snapshot |

**On the command line**

| Option | Effect |
|---|---|
| `--max-books N`, `--max-pages N` | Stop early, for testing |
| `--output FILE` | Name of the JSON file (default `books.json`) |
| `--db` | Also save the run to Supabase |
| `--simulate` | Add artificial price changes (marked as simulated) |
| `--from-json FILE` | Load an earlier output file into Supabase instead of scraping. It writes to the database even without `--db` |

## Setup

**Look at the data.** Download the repository and open `index.html` in a browser. There is no build step. It reads the author's database, or shows the embedded snapshot if that is unavailable. The file can also be published with GitHub Pages.

```bash
git clone https://github.com/hj7f2ytj8s-sys/shelf-watch.git
cd shelf-watch
```

**Run the scraper.** Requires Python 3.11.5 or newer (tested with 3.15.2). Check with `python3 --version`.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python scraper.py --max-books 5    # test: 5 books, writes books.json
python scraper.py                  # full site: 1,000 books
```

**Use your own database** (optional).

1. Create a Supabase project and run `schema.sql` once in its SQL Editor.
2. Run `cp .env.example .env` and enter your project URL and secret (service role) key. Never commit `.env` or share this key.
3. In `index.html`, replace `SUPABASE_URL` and `SUPABASE_KEY` with your project URL and **publishable** key, and set `const SNAPSHOT = null;` so the author's snapshot is not shown.
4. Save runs to the database:

```bash
python scraper.py --db                                     # scrape and save
python scraper.py --from-json books.json --db --simulate   # demo run with price changes
```

**Testing.** There are no automated tests in the repository. Results of the tests run before publication are in [`docs/test-log.txt`](docs/test-log.txt).

### Project structure

```
scraper.py         collects the books and saves them
schema.sql         tables, views and read-only access rules
index.html         front end, including the data snapshot
requirements.txt   Python packages
.env.example       configuration placeholders
docs/              screenshots and test log
```

## Learning

- I learned that a scraper copies information from a website page by page, and that it should pause between pages and try again if a page does not load.
- I learned why the database adds new price and stock rows on every run instead of overwriting them: that is how a price history is kept.
- I learned that a book is identified by its UPC code, not its title, because two different books can have the same title.
- I learned that the key in the web page can only read data, while the secret key stays in a local file that is never uploaded. I ran an SQL command in Supabase myself to remove database permissions the project did not need.

### Challenge: Fake prices could be saved as real ones
- **Problem**: The practice site never changes its prices, so Shelf Watch can make up test price changes that are marked as simulated. Claude Code found that loading a saved test file could store these fake prices as if they were real.
- **Approach**: Claude Code found and fixed this, not me. I reviewed what the problem was so I could explain it.
- **Takeaway**: Test data must be kept clearly separate from real data, or the price history can no longer be trusted.

## Limitations and assistance

**Limitations**
- All price changes shown come from a simulated run, because the source site's prices do not change.
- Runs are started by hand; there is no scheduler.
- The hosted Supabase project was found paused on 30 November 2026 and was restored. While it is paused, the page shows the snapshot.
- Saving a run is not one transaction, so a failed run can leave some of its rows behind (its status is `failed`).
- Runs loaded with `--from-json` stamp prices with the loading time, not the collection time.
- The repository has no script to regenerate the embedded snapshot.
- The page downloads the whole price history each time, so it grows with every run.
- "Default" and "Add a comment" appear as categories because the source site uses them.
- Not tested: running `schema.sql` on a new project, writing to a real database after these changes, Python versions other than 3.15.2, Windows, Linux and browsers other than Chrome.

**Assistance**
- AI: the code, database schema, front end and first README were created with Claude (Anthropic) from the author's instructions. Claude Code then audited the project, fixed the issues it found, ran the tests, took the screenshots and revised this README ([`AUDIT.md`](AUDIT.md)).
- Claude (Opus 5.5, Anthropic) drafted the Learning section from a project summary written by Claude Code; I checked it and confirmed it is accurate.
- External code: the Python packages requests, Beautiful Soup, supabase and python-dotenv with the packages they depend on (all pinned in `requirements.txt`); the typefaces Bricolage Grotesque and IBM Plex from Google Fonts.
- License: the code is available under the [MIT License](LICENSE). It does not cover the book data or cover images, and reuse rights for those were not checked.
- Data: book information and cover images from books.toscrape.com, a site made for practising scraping.
