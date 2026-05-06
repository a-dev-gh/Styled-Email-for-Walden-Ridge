# Walden Ridge — A Periodic Letter (HTML Email Preview)

Static one-page deployment of the Walden Ridge email — used to share a hosted preview link with stakeholders, clients, and the design team.

## What's here

- `index.html` — the full HTML email, served as the homepage.
- Images are hotlinked from the Pexels CDN (no assets to host).

## Deploy to Vercel

### Option 1 — From GitHub (recommended)

1. Create a new GitHub repo (e.g. `walden-ridge-email`) and push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Initial: Walden Ridge email preview"
   git branch -M main
   git remote add origin https://github.com/<your-username>/walden-ridge-email.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new) → import the repo.
3. Framework preset: **Other**. Root directory: `./`. Build command: leave empty. Output directory: leave empty.
4. Click **Deploy**. You'll get a URL like `walden-ridge-email.vercel.app`.

### Option 2 — Vercel CLI (no GitHub needed)

```bash
npm i -g vercel
cd walden-ridge-deploy
vercel
```

Follow the prompts. First deploy gives a preview URL; `vercel --prod` promotes it.

## Editing

This is a one-file site. Edit `index.html` directly, push, and Vercel auto-redeploys on every commit to `main`.

## Notes

- `*|UNSUB|*` in the unsubscribe link is a Mailchimp merge tag — it's only meaningful when the HTML is sent through an email platform. For the hosted preview, the link is inert (which is fine).
- Button links go to `waldenridgeco.com/request/` and `waldenridgeco.com/schedule/` — already live URLs.
