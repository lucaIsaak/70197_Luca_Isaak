# Audit: tvmaze_api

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
| 1 | `README.md`, `shows_sample.json` | TVmaze data is CC BY-SA licensed; no attribution while a data sample is republished | Yes |
| 2 | `README.md` | Screenshot, Learning and AI-assistance sections missing | Yes |
| 3 | `AUDIT.md` | No audit record | Yes |
| 4 | `README.md` | Referred to a working note outside the project instead of stating the limitation | Yes |

**Possible concerns**
| # | Location | Concern | Action needed? |
|---|---|---|---|
| 5 | `schema.sql` | `create policy` fails when the script is re-run | Yes |
| 6 | `load_to_supabase.py` | `--test` dummy row (id -1) left behind if read-back fails | Yes: small fix |

No API key is needed for TVmaze. No secrets, credentials or personal data found; `.env` is git-ignored and `.env.example` has placeholders only.

## Fixes made
- 1: README section "Data source and license" with TVmaze attribution and CC BY-SA 4.0 link.
- 4: limitation stated directly in the README.
- 5: added `drop policy if exists` before `create policy`.
- 6: the test row is deleted in a `finally` block.
- 3: this file.

## Run 2: re-audit
No secrets or personal data; generated `shows*.json` ignored except the committed sample; imports match `requirements.txt`. Remaining item: issue 2.

## Run 3: whole-repository re-audit
Checked the full Git history of the submission repository (not only the current files) for keys, tokens, Supabase project URLs, emails, local paths and IP addresses, and for sensitive files ever committed (`.env`, `.claude/`, `.DS_Store`, caches). Nothing was found. `.env`, caches and generated output are ignored and only exist locally.

- **New since run 2:** the Streamlit interface `app.py`. Checked: no secrets in the code, Supabase keys are read from `.env` only, `streamlit` and `pandas` were added to `requirements.txt`, and the README documents how to run it and its demo mode without Supabase.
- Possible concern: the app saves and removes shows with the service-role key, because writing needs it. It is meant to run locally; it should not be deployed publicly in this form. Documented under Limitations, no change needed.
- Issue 2: Learning and AI-assistance sections are now written. **Still open:** screenshot.
- No new issues.

## Run 4: final re-audit before submission
Run on 2026-12-16 with the same prompt, read-only, on the pushed `main` branch. It covered the two commits made after run 3 (the redesigned app and the screenshot) and the full Git history again.

| # | Location | Finding | Action needed? | Result |
|---|---|---|---|---|
| 2 | `README.md` | Screenshot (still open after run 3) | Yes | **Resolved:** `screenshot.png` is committed and shown in the README |
| 7 | `app.py` | The redesigned app builds HTML from TVmaze data (`unsafe_allow_html`), which could inject markup | Checked | No action: every API value (names, summaries, network, genres, URLs) passes through `html.escape` |
| 8 | `.streamlit/config.toml` | New file | Checked | No action: theme settings only, no secrets. `secrets.toml` is ignored |
| 9 | Commit metadata | My personal e-mail address is the author of every commit, so it is public | Possible concern | No action: a conscious decision. It is not a secret, and the repository is submitted under my name |
| 10 | Repository root | `audit-evidence.pdf` sits untracked in the root | Yes | Added to the root `.gitignore`; the PDF goes by email, not into the repository |

Rechecked: no keys, tokens, Supabase project URLs or local paths in any commit; `.env`, generated `shows*.json` and `__pycache__/` are ignored (only `shows_sample.json` is committed, with its CC BY-SA attribution); all imports are in `requirements.txt`; all Python files compile. The repository opens while logged out of GitHub. No issues remain open.

## Remaining limitations
- The database was unreachable during the audit. Afterwards the Supabase project was restored and the loader was verified end to end (`--test`, `--file`, `--top`).
- Pattern searches cannot prove the absence of sensitive data.
