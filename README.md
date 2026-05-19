# HMB Tax Firm — ERP System

Internal management system for **Finance** and **Marketing** departments.  
Built as a fully self-contained single-page web app — no server, no database, no setup.

---

## 🚀 Deploy to GitHub Pages (5 minutes)

### Step 1 — Create the repository
1. Go to [github.com](https://github.com) → **New repository**
2. Name it: `hmb-erp` (or any name you like)
3. Set to **Private** (recommended for internal tools)
4. Click **Create repository**

### Step 2 — Upload the files
Drag and drop **all files** in this folder into the repository:
```
index.html       ← Login page
app.html         ← Main ERP application
manifest.json    ← PWA configuration
sw.js            ← Offline service worker
icon-192.svg     ← App icon
icon-512.svg     ← App icon (large)
README.md        ← This file
```

### Step 3 — Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Branch: `main` | Folder: `/ (root)`
4. Click **Save**
5. Wait ~2 minutes, then visit: `https://YOUR-USERNAME.github.io/hmb-erp/`

---

## 🔐 Login Credentials

| Username | Password   | Name              | Role            |
|----------|------------|-------------------|-----------------|
| jane     | hmb2025    | Jane Dela Cruz    | Finance Officer |
| miguel   | hmb2025    | Miguel Santos     | Tax Associate   |
| rex      | hmb2025    | Rex Gomez         | Marketing       |
| grace    | hmb2025    | Grace Lim         | Tax Associate   |
| admin    | hmb@admin  | System Admin      | Super Admin     |

> ⚠️ **Change passwords before going live.** Edit `index.html` → find the `USERS` array → update the `password` values.

---

## 📱 Install as Mobile App (PWA)

The system works as an installable app on phones and desktops.

**On iPhone/iPad (Safari):**
1. Open the site in Safari
2. Tap the Share button → **Add to Home Screen**
3. Tap **Add** — the app icon appears on your home screen

**On Android (Chrome):**
1. Open the site in Chrome
2. Tap the ⋮ menu → **Add to Home Screen** or **Install App**

**On Desktop (Chrome/Edge):**
1. Look for the install icon (⊕) in the address bar
2. Click it → **Install**

---

## 💾 Data & Storage

- All data is stored in **localStorage** on the user's browser
- Data persists between sessions on the same device/browser
- **To back up data:** Admin → Data Management → Export All Data (JSON)
- **To restore data:** Admin → Data Management → Import Data
- **To reset:** Admin → Data Management → Reset to Seed Data

> ⚠️ Clearing browser storage or switching devices/browsers will lose data. Export regularly!

---

## 📦 Modules

### 💳 Finance
| Page | Description |
|------|-------------|
| Dashboard | Monthly KPIs — invoiced, collected, overdue |
| Invoices | Full AR management with printable invoices |
| Collections | Payment records |
| AP Aging | Accounts payable aging report |
| Vendors | Vendor directory |
| Recurring Expenses | Scheduled expense management |
| P.O. Orders | Purchase order creation and approval |
| Bills | Vendor bill tracking and payment |
| Bank Accounts | Bank account management |
| Bank Transactions | Transaction log and reconciliation |
| Credit Notes | Credit note creation and application |
| Expenses | Staff expense tracking |
| AR Aging | Accounts receivable aging |

### 👥 Clients
| Page | Description |
|------|-------------|
| Client Directory | All clients with search/filter |
| Client Profile | Full client view with AR, compliance summary |
| Engagement History | Activity timeline per client |
| Tax Compliance | Filing schedule and status per client |
| Invoices & AR | Client-specific invoice history |
| Document Vault | File uploads per client |
| Revenue Analysis | YTD revenue breakdown |
| Client Profitability | Revenue vs effort analysis |

### 📣 Marketing
| Page | Description |
|------|-------------|
| Dashboard | Pipeline, campaigns, notes overview |
| Quotes | Quotation management with PDF-ready previews |
| MRE | Monthly Recurring Engagements tracker |
| OTE | One-Time Engagements tracker |
| Leads & Pipeline | CRM sales pipeline |
| Client Segments | Segment management |
| Campaigns | Campaign management |
| Campaign Activity Logs | Full campaign audit trail |
| Notes | Internal notes with tags and compilation |
| Compilations | Note collections |

### ⚙️ Administration
| Page | Description |
|------|-------------|
| Dashboard | System-wide stats |
| Time & Billing | Staff time tracking |
| Staff Workload Report | Billable hours summary |
| User Management | Add/edit system users |
| Audit Trail Log | System activity log |
| System Settings | Firm info, preferences, Zoho import |
| Data Management | Export, import, reset data |

---

## 💬 Messenger & Viber Invoice Sharing

For clients who are not tech-savvy, invoices and quotes can be shared via messaging apps:
1. Open any **Invoice** or **Quote** → click **💬 Messenger** or **📱 Viber**
2. A pre-written message is automatically copied to clipboard
3. Open Messenger or Viber → find the client's chat → paste (Ctrl+V / ⌘V)

---

## 🖨️ Printing Invoices & Quotes

1. Open any Invoice or Quote
2. Click **🖨 Print** — only the document content prints (no UI chrome)
3. Choose **Save as PDF** in the print dialog to create a PDF file

---

## 🔧 Customization

### Change firm details
Edit `app.html` → search for `HMB Tax Firm` → update name, address, contact info

### Change bank details on invoices
Edit `app.html` → search for `GCash No.` → update all bank/payment details

### Add/change users
Edit **both** `index.html` (USERS array) and `app.html` (DB.users seed data) to match

### Zoho Books migration
Admin → System Settings → Zoho Books Migration → upload CSV exports from Zoho

---

## 📝 Technical Notes

- **No backend required** — 100% client-side HTML/CSS/JS
- **No npm, no build step** — just files
- **Data storage:** `localStorage` (browser-native)
- **Offline support:** Service Worker caches all files after first visit
- **Browser support:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Tested on:** Chrome Desktop, Safari iOS, Chrome Android

---

## 🛡️ Security Notes

This system uses **sessionStorage** for login (valid only for the browser session).  
Passwords are stored in plain text in `index.html` — for production use:
- Host on a **private** GitHub repository
- Consider adding a server-side auth layer for sensitive data
- Export and back up data regularly

---

*HMB Tax Firm ERP v2.0 · Built for Finance & Marketing · since 1988*
