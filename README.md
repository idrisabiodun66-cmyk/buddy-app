# Buddy — Find Your People. Do More Things.

Buddy is a social activity-matching app with a fintech layer. Users post activities (restaurants, films, hikes, travel), others join, and Buddy matches them. It includes Buddy Wallet (virtual card, split payments), a Circle feature (friends-only stories with affiliate links), and a coin reward system with a planned Solana memecoin ($BUDDY).

**Founder:** Idris Olaniyan — Birmingham, UK  
**Current version:** V5 (March 2026)  
**Target:** 50 real signups by 1 June 2026

---

## Stack

- Single `index.html` — no framework, no build step, no npm
- PWA (installable on iOS & Android)
- Supabase (waitlist + auth + database)
- Vercel (hosting + auto-deploy)
- Stripe (Buddy+ subscriptions + Activity Boosts)

---

## Deploy to Vercel (drag & drop)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `buddy-app` folder onto the page
3. Click **Deploy** — live in ~60 seconds
4. Add your Supabase env vars in Vercel → Settings → Environment Variables

## Deploy via GitHub (recommended — auto-deploys on push)

```bash
# First time
git init
git add .
git commit -m "V5 initial commit"
gh repo create buddy-app --public --source=. --push

# Connect to Vercel
npx vercel --prod

# Every update after that
git add .
git commit -m "V6 — [what changed]"
git push   # → Vercel auto-deploys in ~30s
```

---

## Supabase Setup

Run this SQL in your Supabase dashboard (SQL Editor):

```sql
create table waitlist (
  id uuid default gen_random_uuid() primary key,
  email text not null unique,
  created_at timestamp with time zone default now(),
  source text default 'app'
);
```

Then add your Supabase URL and anon key into `index.html` where marked.

---

## Next Steps

- [ ] Wire Supabase waitlist (add your URL + anon key)
- [ ] Connect Stripe Payment Links (Buddy+ and Activity Boost)
- [ ] Real auth flow (Supabase Auth)
- [ ] Live activity database (real posts)
- [ ] Push notifications
- [ ] In-app chat (Stream.io free tier)
- [ ] Map / explore view
- [ ] Photo/video upload for Circle
- [ ] $BUDDY memecoin airdrop mechanic at $100K revenue

---

*V5 — March 2026 · V6 — May 2026*
