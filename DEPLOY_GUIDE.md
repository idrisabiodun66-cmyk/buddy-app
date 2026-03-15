# BUDDY — DEPLOY GUIDE
## On your phone in under 15 minutes

---

## STEP 1 — Get the files (2 min)

You have 3 files to deploy:
- `index.html` — the entire app
- `public/manifest.json` — makes it installable on your phone
- `public/sw.js` — makes it work offline
- `vercel.json` — tells Vercel how to serve it

---

## STEP 2 — Deploy to Vercel (5 min)

### Option A: Drag & Drop (no code needed)
1. Go to → https://vercel.com/new
2. Sign up free with GitHub or email
3. Click **"Import from ZIP"** or drag the buddy-app folder
4. Click **Deploy**
5. In ~60 seconds you get a URL like: `buddy-app-xyz.vercel.app`

### Option B: Via GitHub (recommended for daily updates)
1. Go to github.com → New repository → name it `buddy-app`
2. Upload all files (drag into GitHub)
3. Go to vercel.com → Import Git Repository → select your repo
4. Deploy → auto-deploys every time you push new code

---

## STEP 3 — Put it on your phone (2 min)

### iPhone:
1. Open Safari (must be Safari, not Chrome)
2. Go to your Vercel URL
3. Tap the **Share** button (box with arrow)
4. Tap **"Add to Home Screen"**
5. Tap **Add**
6. Buddy icon appears on your home screen ✅

### Android:
1. Open Chrome
2. Go to your Vercel URL
3. Tap the **3 dots menu**
4. Tap **"Add to Home Screen"** or **"Install App"**
5. Done ✅

---

## STEP 4 — Connect Monetization (do this week)

### Waitlist (FREE — collect emails now)
The app already has a waitlist form built in.
To actually save emails, connect it to one of:

**Option A: Formspree (free, 50 submissions/mo)**
1. Go to formspree.io → create account → new form
2. Copy your form endpoint (looks like: `https://formspree.io/f/xxxxxx`)
3. Open `index.html`, find the `joinWaitlist()` function
4. Replace the `console.log` line with:
```javascript
await fetch('https://formspree.io/f/YOUR_ID', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({ email: email })
});
```

**Option B: Supabase (free, unlimited — recommended)**
1. Go to supabase.com → new project
2. Create a table called `waitlist` with a column `email`
3. Use their JS SDK to insert rows

---

### Stripe (subscriptions + boosts)
1. Go to stripe.com → create account (free)
2. Get your publishable key
3. Create 2 products in Stripe Dashboard:
   - "Buddy+ Monthly" — $7.99/mo recurring
   - "Activity Boost" — $1.99 one-time
4. In `index.html`, replace `handleUpgrade()` with:
```javascript
async function handleUpgrade() {
  // Stripe Checkout (requires backend or Stripe Payment Links)
  window.location.href = 'YOUR_STRIPE_PAYMENT_LINK';
}
```

**Easiest path (no backend needed):**
Use **Stripe Payment Links** — generate a link in Stripe Dashboard in 2 minutes, paste it into the code. Done.

---

## STEP 5 — Daily Update Loop

Every day you want to improve something:
1. Make changes to `index.html`
2. Push to GitHub (drag file in, or use GitHub Desktop app)
3. Vercel auto-deploys in ~30 seconds
4. Open app on your phone → pull to refresh → update is live

**That's your dev loop until you hire a developer.**

---

## CURRENT MONETIZATION STATUS

| Feature | Status | Action Needed |
|---------|--------|---------------|
| Waitlist form UI | ✅ Built | Connect Formspree/Supabase |
| Buddy+ upgrade modal | ✅ Built | Connect Stripe Payment Link |
| Activity Boost $1.99 | ✅ Built | Connect Stripe Payment Link |
| Premium banner in feed | ✅ Built | Already live |
| Upgrade CTA in profile | ✅ Built | Already live |

---

## WHAT'S NEXT (tell me what to build next)

- [ ] Real user authentication (Supabase Auth)
- [ ] Live activity database (real posts, not dummy data)
- [ ] Push notifications
- [ ] In-app chat (Stream.io free tier)
- [ ] Explore / map view screen
- [ ] Onboarding flow (signup + interests)
- [ ] Name change (Bud / Bro / your new name)

---

*Built by Claude — Chief of Operations & Creative Director*
*Version 1.0 — March 2026*
