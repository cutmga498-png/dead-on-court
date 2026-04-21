# Dead on Court — Booking Site

Murder mystery escape room booking page. Static HTML/CSS/JS — no dependencies, no build step.

---

## Setup

### 1. Email
Booking requests are sent to **cutmga498@gmail.com** — already configured.

---

### 2. Deploy to GitHub Pages (free hosting)

#### First time:
1. Go to [github.com](https://github.com) → **New repository**
2. Name it: `dead-on-court` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

#### Upload files:
```bash
git init
git add .
git commit -m "initial booking site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/dead-on-court.git
git push -u origin main
```

#### Enable GitHub Pages:
1. Go to your repo → **Settings** → **Pages**
2. Under **Source** → select `main` branch → `/ (root)`
3. Click **Save**

Your site will be live at:
```
https://YOUR_USERNAME.github.io/dead-on-court/
```

It takes ~1 minute to go live after the first deploy.

---

## Updating the site later

After any change to `index.html`:

```bash
git add .
git commit -m "update"
git push
```

GitHub Pages auto-rebuilds within ~30 seconds.

---

## Things to customise

| What | Where in index.html |
|------|---------------------|
| Your email | `mailto:YOUR_EMAIL_HERE` |
| Available time slots | The `<select name="time">` options |
| Pricing info | Add a `<section>` before the booking form |
| Session dates (blocked off) | Add a `max` attribute to the date input |
| Language option (Greek/English) | Already has a note — add a select if needed |
