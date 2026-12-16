# Family Wallet

A monthly budget app for families. Track salary, commitments and savings, and see:

- a pie chart of where the money goes
- a financial health level (Healthy / Okay / Caution / Critical) with advice
- a yearly summary

**Everything is saved privately on your own phone.** No account, no sign-up, no Google Sheet, no server. It works offline and installs to the home screen like a normal app.

**Open the app:** https://getkanaya.github.io/family-wallet/

Made by **Kanaya**.

---

## For users

### Install it
- **Android (Chrome):** open the app link and tap **Install app**, or go to menu ⋮ → **Add to Home screen**.
- **iPhone (Safari):** open the app link, tap **Share**, then **Add to Home Screen**.

> On iPhone, installing to the Home Screen matters. Safari can clear data for websites you haven't opened in a while, but installed apps keep their data.

### Use it
1. Open **Settings** and fill in your names and emergency fund.
2. Go to **Monthly** and add your salary, commitments and savings.
3. Next month, tap **Copy records from last month** and edit what changed.

### Share with your partner
Each phone keeps its own copy.
1. On your phone, go to **Settings → Send to partner** and send the file on WhatsApp.
2. On your partner's phone, go to **Settings → Open backup file**, pick that file, and tap **Combine with my records**.

### Keep your records safe
- Once a month, tap **Settings → Save backup file**. The app reminds you.
- Keep the file in Google Drive, or send it to yourself on WhatsApp or email.
- **New phone:** install the app, then go to **Open backup file** → **Replace my records**.
- Clearing your browser data or uninstalling the app deletes the records on that phone. A backup file brings them back.

---

## Privacy

- Records are saved **only on the user's phone**, in the app's private browser storage.
- **No server, no database, no account, no sign-up.** Nothing is uploaded, so the developer (Kanaya) cannot see anyone's records.
- **No tracking, no analytics, no ads, no cookies.**
- The app works fully in **Airplane mode**, which proves nothing needs to go online.
- When the app is opened, GitHub Pages (hosting) and Google Fonts (lettering) see an ordinary website visit. They never receive any records.
- The backup file contains the user's records and only goes where the user sends it.

---

## For the publisher (GitHub Pages)

Repo: `GetKanaya/family-wallet` (Public). Upload these files to the repo, keeping the `icons` folder:

```
index.html
manifest.webmanifest
sw.js
icons/icon-192.png
icons/icon-512.png
icons/icon-maskable-512.png
icons/apple-touch-icon.png
icons/favicon-48.png
README.md
```

Then go to **Settings → Pages → Deploy from a branch → main → / (root) → Save**.

**When you update `index.html` later:** open `sw.js` and change `const VERSION = "fw-v1";` to `"fw-v2"`, `"fw-v3"` and so on. This tells installed phones to load the new version.

Nothing is collected. The app makes no network calls except loading its fonts.

---

## How the health level is calculated

| Measure | Guide |
|---|---|
| Debt ratio (DSR) = loan and credit card payments ÷ income | ≤30% healthy, >40% caution, >60% critical |
| Savings rate | target 20%; under 5% is caution |
| 50/30/20 split | needs / wants / savings |
| Balance | a deficit is critical |

This is general guidance, not professional financial advice.
