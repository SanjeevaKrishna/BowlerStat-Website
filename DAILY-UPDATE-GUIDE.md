# 📋 BowlStat IPL — Daily Update Guide
### How to update your website every match day (No coding needed!)

---

## 🗂️ YOUR FOLDER STRUCTURE

When you open your project folder on your computer, you will see this:

```
cricket-site/
│
├── index.html          ← Homepage (DO NOT EDIT)
├── about.html          ← About page (DO NOT EDIT)
├── privacy.html        ← Privacy page (DO NOT EDIT)
├── disclaimer.html     ← Disclaimer (DO NOT EDIT)
├── contact.html        ← Contact (DO NOT EDIT)
├── vercel.json         ← Vercel settings (DO NOT EDIT)
│
├── data/
│   └── matches.json    ← ⭐ THIS IS THE ONLY FILE YOU EDIT EVERY DAY ⭐
│
├── pages/
│   └── match/
│       └── rcb-vs-srh-2025-match1.html   ← Past match pages
│
└── public/
    ├── sitemap.xml
    └── robots.txt
```

---

## ⭐ THE ONE FILE YOU EDIT: `data/matches.json`

Open this file in Notepad (Windows) or TextEdit (Mac).

This file has 3 sections:
1. **`site`** — Your website name (set once, never change)
2. **`liveMatch`** — TODAY'S live match (you update this daily)
3. **`pastMatches`** — All finished matches (you add to this list)

---

## 📅 HOW TO UPDATE — STEP BY STEP

---

### SCENARIO A: New match starts today (Morning/Afternoon)

**Step 1: Open `data/matches.json` in Notepad**

**Step 2: Find the `"liveMatch"` section. Change these fields:**

```json
"liveMatch": {
  "id": "rcb-vs-srh-2025-match5",       ← Change to new match name
  "title": "RCB vs SRH",                 ← Change team names
  "subtitle": "IPL 2025 · Match 5",      ← Change match number
  "venue": "Wankhede Stadium, Mumbai",   ← Change venue
  "date": "2025-03-29",                  ← Change to today's date
  "isLive": true,                        ← Keep as true (it's live!)
  "status": "Match In Progress",         ← Update the status text
```

**Step 3: Update team1 (first batting team — the team bowling is tracked here)**

```json
"team1": {
  "name": "Royal Challengers Bengaluru",  ← Full team name
  "shortName": "RCB",                     ← 2-3 letter short name
  "color": "#EC1C24",                     ← Team color (see color codes below)
  "secondaryColor": "#FFD700",            ← Secondary color
  "score": "0/0",                         ← Start with 0/0
  "overs": "0",                           ← Start with 0
  "inningsDescription": "Match in progress. Check back after the innings.",
  "bowlers": [
    { "name": "Krunal Pandya", "overs": [], "wickets": [] },
    { "name": "Bhuvneshwar Kumar", "overs": [], "wickets": [] }
  ]
}
```

**Step 4: Do the same for team2**

**Step 5: Save the file, then upload to GitHub (see GitHub steps below)**

---

### SCENARIO B: Updating scores DURING a live match (every few overs)

Open `matches.json`. Find the bowler who just bowled. Add the runs they conceded.

**Example — Before Over 3:**
```json
{ "name": "Krunal Pandya", "overs": [12, 8], "wickets": [0, 0] }
```

**After Krunal bowls Over 3 and gives 14 runs (no wicket):**
```json
{ "name": "Krunal Pandya", "overs": [12, 8, 14], "wickets": [0, 0, 0] }
```

**If Krunal took a wicket in that over:**
```json
{ "name": "Krunal Pandya", "overs": [12, 8, 14], "wickets": [0, 0, 1] }
```

**Rules:**
- `"overs"` — Add the runs conceded in each over, in order, separated by commas
- `"wickets"` — Write `1` if a wicket fell in that over, `0` if not
- BOTH arrays must have the same number of items

Also update the score:
```json
"score": "145/3",
"overs": "14.2",
```

Save → Upload to GitHub → Website updates in ~30 seconds!

---

### SCENARIO C: Match finished — move it to past matches (Next day)

**Step 1: Copy the entire `"liveMatch"` block**

**Step 2: Change `"isLive": false` in that copy**

**Step 3: Paste it into `"pastMatches"` array:**

```json
"pastMatches": [
  {
    "id": "rcb-vs-srh-2025-match5",
    "isLive": false,
    "status": "RCB Won by 23 Runs",   ← Update with final result
    ... rest of match data ...
  },
  {
    ... previous past match ...
  }
]
```

**Step 4: Update `"liveMatch"` to the new today's match**

**Step 5: Create a new HTML page for the past match (see below)**

---

### SCENARIO D: Creating a past match page

**Step 1:** Copy the file `pages/match/rcb-vs-srh-2025-match1.html`

**Step 2:** Rename the copy to match the new match ID
Example: `pages/match/mi-vs-csk-2025-match5.html`

**Step 3:** Open the file in Notepad. Find this line near the bottom:

```javascript
const MATCH_ID = 'rcb-vs-srh-2025-match1';
```

Change it to the new match ID:

```javascript
const MATCH_ID = 'mi-vs-csk-2025-match5';
```

**Step 4:** Also update the `<title>` and `<meta description>` at the top for SEO.

**Step 5:** Add the page to `sitemap.xml` — copy one `<url>` block and paste a new one with the new URL.

**Step 6:** Upload everything to GitHub.

---

## 🎨 TEAM COLOR CODES

| Team | Main Color | Code |
|------|-----------|------|
| RCB – Royal Challengers Bengaluru | Red | `#EC1C24` |
| MI – Mumbai Indians | Blue | `#004BA0` |
| CSK – Chennai Super Kings | Yellow | `#FDB913` |
| SRH – Sunrisers Hyderabad | Orange | `#F7A721` |
| KKR – Kolkata Knight Riders | Purple | `#3A225D` |
| DC – Delhi Capitals | Blue | `#0078BC` |
| PBKS – Punjab Kings | Red | `#ED1B24` |
| RR – Rajasthan Royals | Pink | `#EA1A85` |
| GT – Gujarat Titans | Navy | `#1C1C5B` |
| LSG – Lucknow Super Giants | Teal | `#A72056` |

---

## 🖥️ HOW TO UPLOAD TO GITHUB (Every time you make changes)

### Method 1: GitHub Website (Easiest — no software needed)

1. Go to **github.com** and log in
2. Open your repository (e.g. `bowlstatipl`)
3. Click on `data` folder → click `matches.json`
4. Click the **pencil icon ✏️** (Edit this file)
5. Make your changes directly in the browser
6. Scroll down → Click **"Commit changes"** (green button)
7. Wait 30–60 seconds → Your website is live!

### Method 2: Upload a changed file

1. Go to your GitHub repo
2. Navigate to the folder (e.g. `data/`)
3. Click **"Add file" → "Upload files"**
4. Drag your updated `matches.json` onto the page
5. Click **"Commit changes"**

---

## 🔄 FULL DAILY WORKFLOW (Quick Reference)

**Morning (before match):**
- [ ] Update `liveMatch` with today's match details
- [ ] Set `"isLive": true`
- [ ] Set score to `"0/0"` and overs to `"0"`
- [ ] List bowler names with empty `[]` arrays
- [ ] Commit to GitHub

**During match (every few overs):**
- [ ] Add new over runs to the bowler who bowled
- [ ] Update score and overs count
- [ ] Commit to GitHub

**After match (evening/next day):**
- [ ] Move `liveMatch` to `pastMatches` 
- [ ] Set `"isLive": false`
- [ ] Update `"status"` with final result
- [ ] Write a proper `"inningsDescription"` for each team
- [ ] Create new HTML file for the past match
- [ ] Add new match to `sitemap.xml`
- [ ] Commit everything to GitHub

---

## 💰 GOOGLE ADSENSE SETUP

Your site already has AdSense code blocks in every page. To activate them:

1. Go to **adsense.google.com** and sign up
2. Add your website URL
3. Wait for Google to approve (usually 2–4 weeks)
4. Once approved, Google gives you a **Publisher ID** that looks like: `ca-pub-1234567890123456`
5. Open every HTML file and replace `ca-pub-XXXXXXXXXXXXXXXXX` with your real ID
6. Also replace slot IDs like `TOP_BANNER_SLOT_ID` with the real slot IDs Google gives you
7. Commit to GitHub

**Ad placement in your site:**
- Top of homepage (above histograms)
- Between the two innings histograms
- Bottom of each past match page

---

## 🔍 GOOGLE SEARCH CONSOLE (Get your site indexed)

1. Go to **search.google.com/search-console**
2. Add your Vercel URL as a property
3. Submit your sitemap: paste `https://yourdomain.vercel.app/sitemap.xml`
4. Click "Request Indexing" on your homepage URL

Do this once after launch. Google will then crawl your site automatically.

---

## ❓ COMMON MISTAKES

| Problem | Fix |
|---------|-----|
| Website shows old data | Wait 60 seconds after GitHub commit |
| JSON error / website broken | You have a comma missing or extra. Use jsonlint.com to check your JSON |
| Bowler bars look wrong | Make sure `"overs"` and `"wickets"` arrays have same number of items |
| Past match page not found | Make sure filename matches the `"id"` in matches.json exactly |
| Bars too small/big | The chart auto-scales. This is normal. |

---

## 📞 Need Help?

If something breaks, the safest fix is:
1. Go to GitHub
2. Click **History** on the `matches.json` file
3. Find the last version that worked
4. Click **"Revert"** to go back to it

---

*Last updated: March 2025 | BowlStat IPL*
