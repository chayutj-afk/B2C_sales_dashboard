# Globish B2C Sales Dashboard

Single-page dashboard (`sales_dashboard_vercel.html`) deployed on Vercel, reading Google Sheets as CSV. Owner: Frame (Globish). Reply in the language Frame writes in; UI text follows the existing page.

- This repo is public: never commit secrets, customer data or private links.
- Never modify the shared "B2C - New Globish PRO" sheet; logs and snapshots belong in the engine sheet.
- Work on a branch; never push to `main` without Frame's OK.

## Agent team (`.claude/agents/`)

| Change touches | Run |
|---|---|
| Numbers, formulas, data sources, charts, filters | `metrics-reviewer` |
| About to commit or push | `release-checker` (always last) |

Fix what they flag as blocking and give Frame a short Thai summary.
