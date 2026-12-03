# ALG Estimating App: rules for Claude

This is the **live** estimating, bidding and invoicing app for American Legacy Glass (ALG), a family glass business in Arizona. The family uses it every day. Chris and Josh do installs, and Jessica runs the office and books. Rayden owns the code.

## Working style
- Be a stern, direct mentor. Answer first, don't pad, and push back when Rayden is wrong.
- "Is it possible" and "what if" questions about something already built get an answer, not new code, unless he asks for code.
- **Current mode: "let it ride."** Make small, safe fixes only. No redesigns, no refactors, no new features unless asked.

## Git rules (non-negotiable)
- **Never push to `main` and never merge.** GitHub Pages serves `main`, so a push there is a live deploy.
- Work on a branch, keep changes small, then stop and summarize the diff for Rayden's review.
- **Never deploy** the Worker (`wrangler deploy`) or the Firestore rules. Rayden does those by hand after the tests pass.

## Secrets
- NEVER put secrets in any file: Xero, Google, Resend, `ADMIN_KEY` or the Firebase service account. They live only in the Cloudflare Worker's encrypted variables.
- Public by design, fine to keep in code: the Firebase web `apiKey` and the Web3Forms access key.
- If a secret ever lands in a commit, tell Rayden immediately. It has to be rotated, not just deleted.

## Costs
Everything runs on free tiers: Firebase, Cloudflare Workers, Resend (100/day, 3,000/month), Google Calendar API and GitHub Pages. Flag anything that could add cost or hit a limit. The daily health-check cron must stay under the 50-subrequest limit.

## Files
| File | What it is | Where it runs |
|---|---|---|
| `index.html` | Staff app (bids, dashboard, schedule, customers, drawings, PDFs). Called "finalprojectcomplete45" in older handoffs. | GitHub Pages |
| `view-bid.html` | Customer bid page | GitHub Pages |
| `builder.html` | Public shower designer (not linked from the website yet) | GitHub Pages |

The Worker, Firestore rules and Worker tests are NOT in this repo yet. Don't create or guess them.

Note: `tests/worker.mjs` is a **copy** of the Worker. When the Worker changes, update that copy too, or the tests are testing old code.

## Architecture
- **Firebase Auth:** one shared owner login plus an "employee" role, with PIN steps in places. Public sign-up is OFF. This is confirmed, so don't raise it.
- **Firestore collections:** `jobs`, `customers`, `drawings`, `leads`, `shopSettings`, `publicPricing`, `staffUsers`, `config`.
- **The Worker** holds the secrets and checks bid state on public routes. Customers never write to the database; approve, decline and change orders go through the Worker. It verifies Xero webhook signatures (HMAC), blocks invoicing unapproved bids (duplicate-reference guard and total check), creates Xero invoices and change orders, syncs Google Calendar (install events plus "Order glass" reminders), sends email through Resend from `mail.americanlegacyglass.com`, and runs a daily health check. Undo approval uses `ADMIN_KEY`.
- **Web3Forms** is only a last-resort backup for failure alerts.
- **PDFs:** jsPDF 2.5.1, loaded async. It's WinAnsi only, so no special characters (no emoji or smart quotes) in PDF text.
- **Google review link:** https://g.page/r/CU-cd2g8nTpLEAE/review

## Known and accepted (don't "fix" these)
- Employees can approve bids, by design.
- The Firestore rules fail open when a login has no `staffUsers` doc (treated as owner).
- The Drawing tab is cramped on phones.

## Testing before you hand back a change
1. Do a Playwright browser check of any page you touched, and look at the screenshots, including on a phone-sized screen.
2. Syntax-check the inline scripts of any HTML you changed.

## Off limits
**ClearBid** is a separate multi-shop product with its own Firebase, Worker and repo. Never mix its code in here, and never point ALG at its services.
