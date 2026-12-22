# 100% Free Live Hosting Guide (₹0 Forever · No Credit Card)

Yeh poora folder (`masala-export-site/`) bina kisi server, database bill, ya credit card ke internet par **life-time FREE** host ho sakta hai.

## Files Included
- `index.html` — Public bilingual (**English + हिन्दी**) export portal (pure HTML/CSS/JS, Light/Dark mode, zero paid dependencies, auto-fetches live FX rates from free keyless [Frankfurter API](https://frankfurter.dev/)).
- `data.json` — Saara editable data (daily mandi, weekly freight, monthly FOB/blends, yearly FY export stats).
- `admin.html` — **Free browser Admin Editor** (edit prices visually → click **Download `data.json`** → replace file).
- `.github/workflows/update-fx.yml` — Optional free **GitHub Actions cron** jo roz subah 9:00 IST par `data.json` me `USD/INR` aur `EUR/GBP/AED/AUD/CAD` auto-update karta hai.

---

## 3 Completely FREE Hosting Options (No Credit Card Needed)

### Option 1: GitHub Pages (Best for Auto Daily FX Updates!)
1. Free GitHub account banayein (`github.com`) aur ek public repository banayein (e.g., `masala-export-hub`).
2. `masala-export-site/` ke saare files (including `.github/workflows/update-fx.yml`) upload/push kar dein.
3. Repo → **Settings → Pages → Source: Deploy from branch (`main` / root)** → **Save**.
4. 1 minute me aapko live URL mil jayega: `https://<username>.github.io/masala-export-hub/`
5. Repo → **Actions** tab me workflows enable kar dein — roz subah 09:00 IST par `data.json` ka FX rate khud update ho jayega.

### Option 2: Cloudflare Pages (Fastest in India · Unlimited Bandwidth)
1. Free account banayein (`pages.cloudflare.com`).
2. **Create a project → Upload assets** (ya GitHub repo connect karein).
3. `masala-export-site/` folder drag-and-drop karein → **Deploy site**.
4. Live HTTPS URL turant mil jayega (`*.pages.dev`). Free tier par custom domain bhi free connect hota hai.

### Option 3: Netlify Drop (2-Minute Quickest Launch)
1. `app.netlify.com/drop` kholein.
2. `masala-export-site/` folder drag-and-drop karein → live public URL ready!

---

## Daily / Weekly Data Update Kaise Karein (Free)
1. Apni live site ka `admin.html` kholein (ya computer par `admin.html` open karke **Load JSON** se `data.json` chunein).
   - **Tip:** Public users ko `admin.html` na dikhana ho toh live upload ke waqt sirf `index.html` aur `data.json` upload karein, aur `admin.html` apne computer par rakhein!
2. **DAILY:** Mandi/Auction rates update karein (`NCDEX Live Spot` & `Spices Board e-Auction`). FX rate `index.html` par automatically live load hota hai!
3. **WEEKLY:** Sea & Air freight rates update karein.
4. **MONTHLY:** FOB & blended masala bulk ranges update karein.
5. **Download `data.json`** dabayein aur apni GitHub / Cloudflare / Netlify site par purani `data.json` ko replace kar dein.
