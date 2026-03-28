# Kepler Codes — Mail Bot

Send bulk promotional emails to leads. Upload a CSV/Excel file to extract emails automatically.

---

## Setup Gmail App Password (required)

You CANNOT use your regular Gmail password. You need a special App Password:

1. Go to **myaccount.google.com**
2. Click **Security**
3. Enable **2-Step Verification** (if not already on)
4. Go back to Security → scroll to **App passwords**
5. Click **Generate** → select "Mail" → copy the 16-character password

---

## Deploy to Vercel

### 1. Install & test locally
```bash
npm install
npm run dev
```
Open http://localhost:3000

### 2. Push to GitHub
```bash
git init
git add .
git commit -m "Kepler mail bot"
git remote add origin https://github.com/YOUR_USERNAME/kepler-mail-bot.git
git push -u origin main
```

### 3. Deploy on Vercel
1. Go to vercel.com → Add New Project → import repo
2. Click Deploy

### 4. Add environment variables on Vercel
Go to Settings → Environment Variables → add:

| Name | Value |
|------|-------|
| `GMAIL_USER` | your Gmail address |
| `GMAIL_APP_PASSWORD` | the 16-char app password |

Then Redeploy.

---

## How to use

1. Go to **Email list** tab → upload your CSV or Excel file
2. The app automatically extracts all email addresses from the file
3. Add more emails manually if needed
4. Go to **Compose** tab → edit subject and body (HTML supported)
5. Click **Send** → emails go out one by one with a 0.5s delay
6. Check **Send log** tab to see what was sent/failed
