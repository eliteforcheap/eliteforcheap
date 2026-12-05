# EliteForCheap

**A global deal-discovery engine for AAdvantage Hotels Loyalty Points.**

Live at **[eliteforcheap.com](https://eliteforcheap.com)**

American Airlines sells Gold status for $5,000. EliteForCheap helps members earn it for about $1,000 to $1,800 in hotel stays they were going to book anyway, by ranking AAdvantage Hotels stays by Loyalty Points per dollar.

## What it does

- **Search (free):** pick a city and a night, see the hotels ranked by Loyalty Points per dollar.
- **Top Deals (members):** the highest-earning stays over the next 30 days, each checked against the hotel's own page before it is shown.
- **Tools:** Status Optimizer, Cap Splitter, Flight Bank and Status Match, for planning the cheapest path to Gold, Platinum, Platinum Pro or Executive Platinum.

## How it's built

- Node.js workers that price hotel stays every night across 2,500+ top cities
- PostgreSQL (Supabase) holding the price history, with scheduled jobs for ranking and re-checking deals
- Cloudflare Pages and Functions for the site and API
- Stripe for memberships

Built and run by a solo founder in Las Vegas. Live since June 2026.

The source code is private. Questions: hello@eliteforcheap.com

---
EliteForCheap is independent and not affiliated with American Airlines. AAdvantage is a trademark of American Airlines.
