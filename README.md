<div align="center">

<img src="logo.png" alt="LUDARP Money Tracker Logo" width="110" />

# LUDARP Money Tracker

**Your Local-First Personal Finance & Expense Operating System**

[![Version](https://img.shields.io/badge/Release-v6.2.1_Stable-10b981?style=for-the-badge&logo=rocket&logoColor=white)](https://github.com/PRADUL-P/Ludarp-money-tracker-)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline_Ready-38bdf8?style=for-the-badge&logo=pwa&logoColor=white)](https://pradul-p.github.io/Ludarp-money-tracker-/)
[![Local First](https://img.shields.io/badge/Storage-Local_First-6366f1?style=for-the-badge&logo=databricks&logoColor=white)](#-privacy--data-ownership)
[![Zero Backend](https://img.shields.io/badge/Stack-Vanilla_JS_%2B_PWA-f59e0b?style=for-the-badge&logo=javascript&logoColor=white)](#-architecture)

### 👉 [Launch Live App](https://pradul-p.github.io/Ludarp-money-tracker-/) · [User Manual](USER_MANUAL.md) · [Report a Bug](https://github.com/PRADUL-P/Ludarp-money-tracker-/issues)

</div>

---

## ✨ Why LUDARP Money Tracker?

LUDARP Money Tracker is a fast, installable **Progressive Web App (PWA)** designed for everyday expense tracking, multi-account balance management, split bills, petrol/mileage logs, and visual spending analysis—without requiring logins or mandatory cloud accounts.

> **Privacy First:** Financial records are stored locally by default. Optional Google Sheets synchronization can be enabled by the user.

---

## 🚀 Core Features

| Area | What It Does |
| :--- | :--- |
| 🏠 **Smart Entry & Live Calculator** | Fast Income, Expense, and Self-Transfer logging with sticky payment defaults, voice/SMS parsing, fuel/mileage logs, and a built-in **dual-display calculator** (`5 + 6 = 11`) with keyboard shortcuts. |
| 📊 **Analysis & Insights** | True Balance (Net Worth), Safe-to-Spend estimator, Category Pie & Monthly Trend charts, Spending Heatmap, milestones, search/filtering, and WhatsApp/PDF/Excel/CSV reports. |
| 🏦 **Finance & Carry-Forward Accounts** | Tracks **Cash, Bank Accounts, and Credit Cards** with automatic month-to-month closing balance carry-forward, per-bank running ledgers, and non-expense Self-Transfers. |
| 🤝 **Split Bills & Dues Tracker** | Split expenses equally or by custom amounts with strict bill-total validation, linked Due IDs, settlement status preservation, and swipe gestures on mobile. |
| ☁️ **Optional Google Sheets Sync** | Real-time create, in-place row update, and delete sync to your own Google Sheet—plus an offline pending queue that auto-syncs when you reconnect. |
| 🧪 **LUDARP Lab** | Experimental financial tools including **What-If Simulator**, **Cash Flow Map**, **Privacy Curtain**, and **LUDARP Wrapped**. |
| 🛡️ **Backup, Lock & Undo** | Full JSON/CSV/Excel/PDF exports, storage quota protection, App Lock, Zen Mode privacy blur, and a Global Undo Time-Machine. |

---

## 🆕 What's New in v6.2.1

* 🧮 **Upgraded Mini Calculator**: Removed GST clutter and added a live dual-line expression display (shows `5 + 6` as you type), backspace (`⌫`), `%`, `00`, division-by-zero protection, and full keyboard support.
* 💰 **True Balance Carry-Forward**: Closing balances automatically carry forward into the next month without double-counting opening balances.
* ☁️ **Google Sheets Edit & Offline Queue**: Editing an existing transaction updates its row in-place in Google Sheets instead of creating duplicates, with automatic retry when back online.
* 🤝 **Reliable Split Editing**: Preserves existing `dueId` links and `Settled` status when editing split bills, cleans up removed participants, and enforces strict bill-total validation.
* 📊 **Analysis Navigation**: Renamed the Summary tab to **Analysis** across the top bar, floating mobile dock, and slide-out menu.
* 🔒 **Storage & Security Hardening**: Added `QuotaExceededError` save warnings, HTML escaping for user-generated fields, and accurate privacy notices.

<details>
<summary>📜 <strong>Previous Release Highlights (v5.0 – v6.1.7)</strong></summary>

* **v6.1.7**: Robust state-machine CSV parser, Excel/CSV date normalizer, dues search focus preservation, diagonal swipe protection, and Google Sheets quick-open shortcut.
* **v6.1.6**: Smart sync resume & deduplication, 13-column self-healing Google Sheets script with dedicated Bank & Account columns, and mobile FAB responsiveness.
* **v6.0**: LUDARP Lab (What-If Simulator, Cash Flow Map, LUDARP Wrapped), capture-phase Navigation v2 engine, and Global Undo Time-Machine.
* **v5.0 – v5.9**: Goals & Savings Planner, Safe-to-Spend widget, Offline WebAssembly OCR receipt scanner, Liquid Wave Zen Mode, Gyro 3D cards, and P2P QR Data Beam.

</details>

---

## 🧭 App Navigation

| Tab | Purpose |
| :--- | :--- |
| 🏠 **Entry** | Log transactions, transfers, fuel refills, voice/text entries, and split bills |
| 📊 **Analysis** | View Net Worth, charts, heatmaps, transaction history, search, and exports |
| 🏦 **Finance** | Manage account opening balances, bank ledgers, budgets, goals, and recurring items |
| 🤝 **Dues** | Track money owed to you or by you, settle splits, and send reminders |
| 🧪 **Lab** | Explore What-If simulations, Cash Flow visuals, Privacy Curtain, and Wrapped |
| ⚙️ **Settings** | Customize categories, accounts, themes, App Lock, backups, and Google Sheets sync |

---

## 🛡️ Privacy & Data Ownership

* **Local-First Storage**: Your transactions, accounts, budgets, dues, goals, and settings are stored locally in your browser (`localStorage`).
* **No Mandatory Accounts**: Start tracking immediately with zero sign-up.
* **Optional Sync**: Enable Google Sheets synchronization only if and when you paste your own Apps Script Web App URL.
* **Portable Exports**: Export your full database anytime in **JSON**, **CSV**, **Excel (`.xlsx`)**, or **PDF** formats.

---

## 🧩 Architecture

LUDARP Money Tracker uses a lightweight, framework-free modular Vanilla JavaScript architecture (`index.html`, `style.css`, `sw.js`, and modular scripts in `js/`):

```text
├── index.html             # App shell, views, modals & floating navigation
├── style.css              # Responsive theme & mobile-safe layout
├── sw.js                  # Service Worker for offline PWA caching
├── manifest.webmanifest   # PWA install metadata
└── js/
    ├── db.js              # LocalStorage persistence, defaults & HTML escaping
    ├── entry.js           # Transaction creation, editing, splits & dues linking
    ├── calc.js            # Dual-display mini calculator & keyboard shortcuts
    ├── accounts.js        # Carry-forward balances, ledgers & transfers
    ├── summary.js         # Analysis view, charts, history & Net Worth
    ├── dues.js            # Dues tracking & settlement workflows
    ├── budget.js          # Category budgets & alerts
    ├── recurring.js       # Recurring payments & subscriptions
    ├── goals.js           # Savings goals & Safe-to-Spend integration
    ├── gsheets.js         # Optional Google Sheets sync & offline queue
    ├── exporter.js        # JSON/CSV/Excel backup & restore
    └── ...                # Lab, Voice, OCR Parser, Security, PDF & PWA modules
```

---

## ⚡ Running Locally

Because LUDARP is pure HTML, CSS, and JavaScript, no build step is required:

1. Clone the repository:
   ```bash
   git clone https://github.com/PRADUL-P/Ludarp-money-tracker-.git
   ```
2. Open the folder with any static server (e.g. VS Code **Live Server**, `npx serve`, or `python -m http.server`).
   > Serving over `http://localhost` or HTTPS enables Service Worker offline caching and WebAssembly OCR.

---

## 👨‍💻 Author & Support

**Pradul P** — *Civil Engineer & Developer*

* 🌐 Live App: [https://pradul-p.github.io/Ludarp-money-tracker-/](https://pradul-p.github.io/Ludarp-money-tracker-/)
* 💬 Contact: [WhatsApp](https://wa.me/919497766902)

If you find LUDARP Money Tracker useful, consider giving the repository a ⭐ on GitHub!
