# Quest Overflow

Static site (plain HTML/CSS/JS). No build step.

## Deploy to Vercel

### Option A: Dashboard (no tools needed)
1. Push this folder to a new GitHub repo.
2. Go to vercel.com/new, import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.

### Option B: CLI
```
npm i -g vercel
cd quest-overflow
vercel login
vercel --prod
```

## Demo logins
- admin@srmist.edu.in / admin123 (management)
- Manas@srmist.edu.in / student123 (senior)

Data is stored in each browser's localStorage. For shared data, add a backend (Firebase/MongoDB).
