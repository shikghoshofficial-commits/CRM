# Integrated Business Management Dashboard

A static, single-page business dashboard (no build step). Data is stored in the visitor's browser (LocalStorage).

## Files
- `index.html` – the entire app
- `vercel.json` – Vercel config (clean URLs + basic security headers)

## Deploy to Vercel

**Option A – Vercel CLI**
1. Unzip this package and open the folder in a terminal.
2. Run `npm i -g vercel`, then `vercel` (accept the defaults; Framework Preset: "Other", no build command, output directory = `.`).
3. Run `vercel --prod` to publish.

**Option B – GitHub + Vercel dashboard**
1. Unzip, push the files to a new GitHub repository.
2. In Vercel: Add New → Project → import the repo.
3. Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.

## Notes
- Chart.js loads from a CDN, so charts need an internet connection.
- Data lives only in each user's browser. Use Settings → Download JSON backup regularly.
