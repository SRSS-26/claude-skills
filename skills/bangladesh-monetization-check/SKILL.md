---
name: "bangladesh-monetization-check"
description: "Check whether an income program, platform or payment route works for a creator living in Bangladesh, using dated official sources."
---

# Bangladesh monetization eligibility check

Use when asked whether a creator program, marketplace, affiliate scheme or payout method (YouTube, TikTok, Meta, Medium, Etsy, Gumroad, Polar, Payoneer, bKash, Bilibili, etc.) is available to someone who lives in Bangladesh, or when updating the app's Monetization readiness list (`src/readiness.js`).

## Method
1. Find the program's own help or terms page (official source). Open it; a search snippet is not a source.
2. Record exactly what it says about Bangladesh: listed, not listed, or not stated. Quote the line.
3. Record requirements (thresholds, age, account type), payout methods and fees for Bangladesh, and any date on the page.
4. If only third-party pages mention it, mark the fact as third-party and say so.
5. Classify: `available` (official page lists Bangladesh), `not_available` (official list excludes it), or `unclear` (nothing official found). Never upgrade `unclear` to `available` on reports or rumours.
6. Give the check date (today) for every fact. Facts older than 90 days are stale and must be re-checked.

## Never
- Never suggest a false country of residence, a borrowed identity, someone else's account, or any workaround to restrictions.
- Never present reported pay rates (e.g. "$X per 1,000 views") as fact unless the platform publishes them.
- Never promise income.

## Output
A short table per program: status, what the official page says (quoted), requirements, payout route and fees, sources with dates (official vs third-party), and the next step. In the app, add or update the entry in `PROGRAMS` in `src/readiness.js` with `facts`, `checklist`, `sources` (third-party flagged `false`) and keep `CHECKED` current; add a test in `tests/test_m9.py`.