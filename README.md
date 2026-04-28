# cedarwings-bloom-followup

> Accounts receivable follow-up tracker for **Cedarwings SAS · Bloom**.
> A static, single-page web app — no backend, no database, no server costs.

[![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-2C3E50)](#-deploy-to-github-pages)
[![License: MIT](https://img.shields.io/badge/license-MIT-C4763A.svg)](LICENSE)

---

## What it does

A purpose-built tool for the assistant who chases unpaid invoices. She opens the
page, sees every open invoice grouped by customer, makes her calls, and types
notes inline. Her work is saved in her browser automatically. When she's done,
she exports the day's progress as Excel, CSV, JSON, or PDF.

The app is **functional**: when there's a new month of invoices, she clicks
**"Choose file"**, drops in the latest Zoho Books `.xlsx` export, and the data
refreshes — no developer needed, no rebuilds.

### Features

- **Self-service Excel upload** — Zoho Books exports are parsed in the browser
- **Search & filter** — by customer, invoice #, phone, email; quick chips for
  *Critical >60d*, *Promised*, *Not yet called*, etc.
- **Inline editing** — status, call date, person spoken to, promise-to-pay date,
  free-form notes
- **Auto-save** — every keystroke is persisted to `localStorage`
- **Live counters** — Open Balance, Critical >60 days, Promised to Pay, Collected
- **Color-coded urgency** — red (>60d), amber (30–60d), yellow (1–30d)
- **Click-to-call** — phone numbers and emails are clickable
- **Five export formats** — CSV (all or filtered), Excel, JSON backup, Print/PDF
- **No tracking, no servers** — everything happens in the browser

---

## 🚀 Deploy to GitHub Pages

Once you push this repository to GitHub, here's how to make it a public web app:

### 1. Create the repository

1. Go to <https://github.com/new>
2. **Repository name**: `cedarwings-bloom-followup`
3. Set it to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### 2. Push the code

If you have Git installed locally:

```bash
cd cedarwings-bloom-followup
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/cedarwings-bloom-followup.git
git push -u origin main
```

If you don't have Git: on the GitHub repo page, click **"uploading an existing
file"** and drag the entire folder contents in.

### 3. Enable GitHub Pages

1. In your repo, go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, choose **Deploy from a branch**
3. **Branch**: `main`, **Folder**: `/ (root)`, then **Save**
4. Wait ~60 seconds. GitHub will show a green banner with your URL:
   `https://<YOUR-USERNAME>.github.io/cedarwings-bloom-followup/`

That's the link to send your assistant. Bookmark it. It works on phone, tablet,
and desktop.

> 💡 **Privacy note**: The app is publicly *hosted*, but the data lives only on
> the assistant's device (in her browser's local storage). Nobody else can see
> her notes or your invoice data — even though anyone with the URL can open the
> blank app.

---

## 💻 Run locally (without GitHub)

The app is a single HTML file. It works offline.

- **Easiest**: double-click `index.html` — opens in your default browser.
- **Best**: serve it locally to avoid `file://` quirks:
  ```bash
  cd cedarwings-bloom-followup
  python3 -m http.server 8000
  ```
  Then open <http://localhost:8000>.

---

## 📋 How the assistant uses it

See [docs/USAGE.md](docs/USAGE.md) for the day-to-day workflow.

In short:

1. Open the page (URL or local file).
2. **First time of the month**: click **Choose file** and load the latest Zoho
   Books export (`.xlsx`).
3. Click any customer row to expand its invoices. Click an invoice to fill in
   call notes.
4. When done, click **Export ▾** → **Excel** or **CSV** and share with the team.

---

## 🔄 Updating the data

The app reads Zoho Books invoice exports directly. The expected file format:

- File: `.xlsx` exported from Zoho Books
- Required sheets: `Invoice` (and optionally `contacts`)
- Required columns in `Invoice`: `Invoice Number`, `Customer Name`,
  `Invoice Date`, `Due Date`, `Balance`, `Invoice Status`
- The app ignores any invoices with `Balance ≤ 0`

The default sample data shipped with the app is also available as
[`data/sample_invoices.json`](data/sample_invoices.json) for reference.

If you ever want to change the **default** data baked into the page (so a fresh
visit shows current numbers), see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

---

## 📁 Project structure

```
cedarwings-bloom-followup/
├── index.html                  # The app (entry point)
├── README.md                   # This file
├── LICENSE                     # MIT
├── .gitignore                  # Standard ignores
├── .nojekyll                   # Tell GitHub Pages: don't run Jekyll
├── assets/
│   └── favicon.svg             # Browser tab icon (Bloom mark)
├── data/
│   └── sample_invoices.json    # Reference copy of the embedded data
├── scripts/
│   └── excel_to_json.py        # Optional: regenerate the JSON offline
└── docs/
    ├── USAGE.md                # For the assistant
    ├── DEPLOYMENT.md           # GitHub Pages walkthrough w/ screenshots
    └── DEVELOPMENT.md          # For developers maintaining the app
```

---

## 🧰 Tech

- Pure HTML, CSS, and vanilla JavaScript — no build step, no framework
- [SheetJS (`xlsx.full.min.js`)](https://cdnjs.com/libraries/xlsx) loaded from
  CDN to parse `.xlsx` files in the browser
- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) and
  [Geist](https://fonts.google.com/specimen/Geist) via Google Fonts
- Storage: browser `localStorage` (no server)

---

## 📜 License

MIT — see [LICENSE](LICENSE).

---

*Built for Cedarwings SAS · Bloom.*
