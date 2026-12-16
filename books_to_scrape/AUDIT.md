# Audit: books_to_scrape

## How the audit was run
The audit prompt from the submission guidelines was run with Claude Code (coding assistant) from this folder on 2026-11-25, read-only: no files modified, no project code executed, nothing committed or pushed. Findings were reviewed, fixes applied, and the audit was run again the same day (run 2). After the README sections were completed, a third run checked the whole repository, including its full Git history (run 3). A final run on 2026-12-16 re-checked the screenshots and the redesigned apps added after run 3 (run 4).

## What was checked
- Tracked and untracked files (`git ls-files`, `git status`) and files ignored by `.gitignore`
- Pattern search for API keys, tokens, JWTs, Supabase project URLs, emails and local file paths
- Git history of this repo and of the original standalone repo for committed `.env` or `.claude` files
- `.gitignore` coverage (local config, caches, virtual envs, generated output)
- Dependencies vs. imports, setup instructions and configuration examples
- README coverage: purpose, data collection, persistence, user interaction, setup, learning, limitations

## Run 1: findings
**Confirmed issues**
| # | Location | Issue | Action needed? |
|---|---|---|---|
| 1 | `README.md` | Screenshot, Learning and Limitations sections missing | Yes |
| 2 | `AUDIT.md` | No audit record | Yes |

**Possible concerns**
| # | Location | Concern | Action needed? |
|---|---|---|---|
| 3 | `app.py` | Read-only interface used the service-role key (full write access, bypasses RLS) | Yes: least privilege |
| 4 | `schema.sql` | `create policy` fails when the script is re-run | Yes: reproducibility |
| 5 | `books.json` | Contains scraped book descriptions | No: books.toscrape.com is a sandbox built for scraping practice |
| 6 | `README.md` | Python version not stated; app's no-`.env` mode not mentioned | Recommended |

The real `.env` exists only locally and is git-ignored; it was never committed (also checked in the original repo's history). `.env.example` contains placeholders only.

## Fixes made
- 3: `app.py` now prefers the read-only `SUPABASE_ANON_KEY` (added to `.env.example`); the service key is only a local fallback.
- 4: added `drop policy if exists` before `create policy`.
- 6: README states Python 3.13 and explains that the app works without `.env`.
- 2: this file.

## Run 2: re-audit
No secrets, credentials or personal data found; `.env`, `__pycache__` and `books100.json` are ignored; all imports are listed in `requirements.txt`. Remaining item: issue 1.

## Run 3: whole-repository re-audit
Checked the full Git history of the submission repository (not only the current files) for keys, tokens, Supabase project URLs, emails, local paths and IP addresses, and for sensitive files ever committed (`.env`, `.claude/`, `.DS_Store`, caches). Nothing was found. `.env`, caches and generated output are ignored and only exist locally.

- Issue 1: Learning and Limitations/assistance sections are now written. **Still open:** screenshot.
- Imports still match `requirements.txt`; `.env.example` lists every variable the code uses.
- No new issues.

## Run 4: final re-audit before submission
Run on 2026-12-16 with the same prompt, read-only, on the pushed `main` branch. It covered the two commits made after run 3 (the redesigned app and the screenshots) and the full Git history again.

| # | Location | Finding | Action needed? | Result |
|---|---|---|---|---|
| 1 | `README.md` | Screenshot (still open after run 3) | Yes | **Resolved:** `screenshot.png` is committed and shown in the README |
| 7 | `app.py` | The redesigned app builds HTML from scraped text (`unsafe_allow_html`), which could inject markup | Checked | No action: every scraped value (title, description, category, URLs) passes through `html.escape` |
| 8 | `.streamlit/config.toml` | New file | Checked | No action: theme settings only, no secrets. `secrets.toml` is ignored |
| 9 | Commit metadata | My personal e-mail address is the author of every commit, so it is public | Possible concern | No action: a conscious decision. It is not a secret, and the repository is submitted under my name |
| 10 | Repository root | `audit-evidence.pdf` sits untracked in the root | Yes | Added to the root `.gitignore`; the PDF goes by email, not into the repository |

Rechecked: no keys, tokens, Supabase project URLs or local paths in any commit; `.env`, `books100.json` and `__pycache__/` are ignored and were never committed; all imports are in `requirements.txt`; all Python files compile. The repository opens while logged out of GitHub. No issues remain open.

## Remaining limitations
- The database was unreachable during the audit, so RLS policies were not inspected. Afterwards the project was restored: `--test` passes and `app.py` reads the 100 stored books from Supabase.
- Pattern searches cannot prove the absence of sensitive data.
