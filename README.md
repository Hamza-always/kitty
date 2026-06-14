# 🐱 Kitty Learning Journey — Daily Routine

A beautiful, minimal daily routine tracker with a warm khaki & white design.

**Live features:**
- Add, edit, delete routines
- Mark tasks complete with a progress ring
- Category filters (Morning, Work, Health, Evening, Learning, Personal)
- "NOW" badge highlights your current time slot
- Persists data in localStorage — survives page refresh
- Fully responsive — works great on mobile

---

## 🚀 Deploy to Vercel in 3 Steps

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit — Kitty Learning Journey"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/kitty-routine.git
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Vercel will auto-detect the config
5. Click **"Deploy"** — done! 🎉

Your site will be live at: `https://kitty-routine.vercel.app`

### Step 3 (Optional) — Custom Domain

In Vercel → Project Settings → Domains → add your custom domain.

---

## 📁 Project Structure

```
kitty-routine/
├── public/
│   └── index.html     ← The entire app (HTML + CSS + JS)
├── vercel.json        ← Vercel deployment config
└── README.md          ← This file
```

---

## 🛠 Local Development

No build step needed. Just open the file:

```bash
# Option 1 — Direct open
open public/index.html

# Option 2 — Simple local server
npx serve public
# or
python3 -m http.server 8080 --directory public
```

---

## ✨ Tech

- Pure HTML, CSS, JavaScript — zero dependencies
- Google Fonts (Playfair Display + DM Sans)
- localStorage for persistence
- Vercel static hosting

---

Made with 🐱 and care.
