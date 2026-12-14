<p align="center">
  <img src="./assets/banner.jpg" alt="LUDARP Money Tracker Banner" width="100%" />
</p>

<h1 align="center">💰 LUDARP — Money Tracker (v6.2.1)</h1>

<p align="center">
  <strong>Track • Analyze • Plan • Grow Your Money</strong>
</p>

<p align="center">
  A local-first, offline-ready <strong>Personal Finance Progressive Web App (PWA)</strong> with <strong>Carry-Forward Bank &amp; Credit Card Ledgers</strong>, <strong>Split Bills &amp; Dues Sync</strong>, <strong>Live Dual-Display Calculator</strong>, <strong>Visual Analysis &amp; Heatmaps</strong>, and <strong>Optional Google Sheets Synchronization</strong>.
</p>

<p align="center">
  <a href="https://github.com/PRADUL-P/Ludarp-money-tracker-/releases">
    <img src="https://img.shields.io/badge/Release-v6.2.1_Stable-10b981?style=for-the-badge&amp;logo=github" alt="Release v6.2.1 Stable" />
  </a>
  <a href="https://pradul-p.github.io/Ludarp-money-tracker-/">
    <img src="https://img.shields.io/badge/PWA-Offline_Ready-38bdf8?style=for-the-badge&amp;logo=pwa&amp;logoColor=white" alt="PWA Offline Ready" />
  </a>
  <img src="https://img.shields.io/badge/Storage-Local_First-6366f1?style=for-the-badge&amp;logo=databricks&amp;logoColor=white" alt="Local First Storage" />
  <img src="https://img.shields.io/badge/Stack-Vanilla_JS_%2B_PWA-f59e0b?style=for-the-badge&amp;logo=javascript&amp;logoColor=white" alt="Vanilla JS + PWA" />
  <a href="https://github.com/PRADUL-P/Ludarp-money-tracker-/issues">
    <img src="https://img.shields.io/badge/Issues-Welcome-ec4899?style=for-the-badge&amp;logo=github" alt="Issues Welcome" />
  </a>
</p>

<p align="center">
  <a href="https://pradul-p.github.io/Ludarp-money-tracker-/">🌐 Launch Live App</a> •
  <a href="#-key-highlights">✨ Key Highlights</a> •
  <a href="#-module--feature-catalog-at-a-glance">🧰 Module Catalog</a> •
  <a href="#-detailed-feature-guide">📖 Feature Guide</a> •
  <a href="#-releases--version-history">📦 Releases</a> •
  <a href="#-repository-architecture">🏗️ Architecture</a> •
  <a href="#-installation--setup">🚀 Setup</a> •
  <a href="USER_MANUAL.md">📘 User Manual</a>
</p>

---

> 💎 **LUDARP Money Tracker** is a lightweight, zero-backend personal finance operating system built in pure Vanilla JavaScript and HTML5 PWA standards. Financial records are stored locally on your device by default (`localStorage`), with **optional Google Sheets synchronization**, **full JSON/CSV/Excel/PDF exports**, and **zero mandatory sign-ups or ads**.

---

## ✨ Key Highlights

| ⚡ Instant Entry &amp; Calc | 🏦 True Carry-Forward | 🤝 Smart Splits &amp; Dues | ☁️ Optional Cloud Sync |
|---|---|---|---|
| Log Income, Expenses, Transfers &amp; Fuel refills in seconds with a **live `5 + 6 = 11` dual-display calculator**, voice input, and SMS parser. | Automatic month-to-month **closing balance carry-forward** across Cash, Bank Accounts, and Credit Cards with per-bank ledgers. | Split bills equally or custom with **strict total validation**, preserved `dueId` links, and retained `Settled` statuses on edits. | Real-time create, **in-place row updates**, and delete sync to your private Google Sheet with an **offline pending queue**. |

---

## 🧭 App Navigation Overview

| Tab | View | Purpose |
| :---: | :--- | :--- |
| 🏠 | **Entry** | Fast transaction entry, self-transfers, petrol mileage logs, voice/SMS parsing, and split bills |
| 📊 | **Analysis** | True Balance (Net Worth), Safe-to-Spend, Pie &amp; Trend charts, Heatmap, search, and reports |
| 🏦 | **Finance** | Monthly carry-forward balances, bank-wise ledgers, budgets, goals, and recurring items |
| 🤝 | **Dues** | Track *They Owe* &amp; *I Owe*, swipe-to-settle gestures, and WhatsApp payment reminders |
| 🧪 | **Lab** | Experimental **What-If Simulator**, **Cash Flow Map**, **Privacy Curtain**, and **LUDARP Wrapped** |
| ⚙️ | **Settings** | Customize categories, accounts, themes, App Lock, backups, and Google Sheets integration |

---

## 🧰 Module &amp; Feature Catalog (At a Glance)

Every core module inside the `js/` engine:

| Module | File | Responsibility |
| :--- | :--- | :--- |
| 🗄️ **Storage &amp; Safety** | [`js/db.js`](js/db.js) | `localStorage` persistence, `QuotaExceededError` save protection, defaults, and `escapeHtml` XSS sanitization |
| ✍️ **Transaction Engine** | [`js/entry.js`](js/entry.js) | Income/Expense/Transfer creation &amp; editing, split validation, `dueId` preservation, and fuel/trip logs |
| 🧮 **Mini Calculator** | [`js/calc.js`](js/calc.js) | Dual-line live expression display (`5 + 6`), `%`, `⌫`, `00`, division-by-zero guard, and keyboard shortcuts |
| 🏦 **Accounts &amp; Ledgers** | [`js/accounts.js`](js/accounts.js) | Carry-forward closing balances across months, Cash/Bank/Card mapping, running ledgers, and bank CSV export |
| 📊 **Analysis &amp; Charts** | [`js/summary.js`](js/summary.js) | True Balance Net Worth, Safe-to-Spend, Category Pie, Monthly Trend, Spending Heatmap, and WhatsApp reports |
| 🤝 **Dues Manager** | [`js/dues.js`](js/dues.js) | Linked split dues, quick dues, settlement recording, search focus preservation, and badge counters |
| 📉 **Budgets** | [`js/budget.js`](js/budget.js) | Category spending limits, progress bars, and over-budget alerts |
| 🔁 **Recurring** | [`js/recurring.js`](js/recurring.js) | Subscriptions and recurring bills tracking |
| 🎯 **Savings Goals** | [`js/goals.js`](js/goals.js) | Target savings planner integrated directly into the Safe-to-Spend widget |
| ☁️ **Google Sheets Sync** | [`js/gsheets.js`](js/gsheets.js) | 13-column self-healing Apps Script sync, `mt:entry-edited` in-place updates, and offline retry queue |
| 📦 **Backup &amp; Export** | [`js/exporter.js`](js/exporter.js) | Full JSON database backup/restore, state-machine CSV parser, Excel (`.xlsx`) import/export |
| 📄 **PDF Statements** | [`js/pdf-generator.js`](js/pdf-generator.js) &amp; [`js/statement.js`](js/statement.js) | Printable PDF financial reports and filtered account statements |
| 🧪 **LUDARP Lab** | [`js/lab.js`](js/lab.js) | What-If Simulator, Cash Flow Map, Privacy Curtain, Time-is-Money calculator, and LUDARP Wrapped |
| 🎙️ **Voice &amp; SMS Parser** | [`js/voice.js`](js/voice.js) &amp; [`js/parser.js`](js/parser.js) | Speech-to-transaction input and bank SMS/receipt text extraction |
| 🔒 **Security &amp; Undo** | [`js/security.js`](js/security.js) &amp; [`js/undolog.js`](js/undolog.js) | App Lock PIN/password gate and 5-step Global Undo Time-Machine |
| 📱 **PWA &amp; Navigation** | [`js/pwa.js`](js/pwa.js) &amp; [`js/nav.js`](js/nav.js) | Service Worker caching, hard refresh update handler, and capture-phase tab/drawer navigation |

---

## 📖 Detailed Feature Guide

### 1. ✍️ Smart Entry &amp; Dual-Display Calculator
* **Quick Entry Presets**: 1-tap presets for Petrol, Home Trips, Auto, or custom templates.
* **Live Dual-Display Calculator**: Type expressions like `5 + 6` and see the live equation on the upper line with the evaluated result below—supports `⌫` (backspace), `%`, `00`, division-by-zero protection, and full physical keyboard shortcuts (`0–9`, `+`, `-`, `*`, `/`, `Enter`, `Esc`).
* **Fuel &amp; Mileage Tracker**: Automatically computes `km/L` efficiency and fuel cost per liter from ODO readings.

### 2. 🏦 Carry-Forward Account Balances
* **No Monthly Reset**: Previous month closing balances automatically carry forward into the next month's opening balance without double-counting.
* **True Self-Transfers**: Moving money between accounts (e.g., `SBI → Cash` or `Bank → Credit Card`) updates both balances without inflating Income or Expense totals.
* **Credit Card Liability Handling**: Credit card purchases track as liabilities without prematurely deducting from bank accounts, and card bill payments avoid double-counting.

### 3. 🤝 Split Bills &amp; Dues Synchronization
* **Strict Split Validation**: Prevents saving custom splits where `My Share + Participants ≠ Bill Total` (with floating-point tolerance).
* **Lossless Split Editing**: Editing a split expense preserves existing `dueId` links and `Settled` status, updates participant amounts in-place, and removes orphaned dues if a participant is removed.

### 4. 📊 Analysis &amp; Visual Insights
* **True Balance &amp; Safe-to-Spend**: Combines total account balances, receivables (*They Owe*), payables (*I Owe*), upcoming subscriptions, and reserved goals.
* **Interactive Visuals**: Category Pie chart, Monthly Trend chart, Daily Spending Heatmap, and searchable/sortable transaction history.

### 5. ☁️ Optional Google Sheets Sync
* **13-Column Self-Healing Sheet**: Automatically adds missing `Account` and `Bank` columns in your Google Sheet.
* **Create, Update &amp; Delete Sync**: New entries append rows, edits update existing rows in-place by transaction ID, and deletions remove matching rows.
* **Offline Pending Queue**: Changes made offline are queued locally and automatically synced once internet connectivity returns.

---

## 📦 Releases &amp; Version History

### 🟢 `v6.2.1` — Financial Core, Split Integrity, Calculator &amp; Analysis Update *(Current)*
* **Calculator Upgrade**: Removed GST buttons; added live dual-line expression display (`5 + 6`), backspace, `%`, `00`, keyboard support, and division-by-zero protection.
* **Carry-Forward Fix**: Fixed monthly opening balance carry-forward across months without double-counting.
* **Google Sheets Edit Sync**: Added `mt:entry-edited` handling so edited transactions update existing rows in-place instead of creating duplicates.
* **Split Expense Integrity**: Preserved `dueId` and `Settled` states during split edits, cleaned up orphaned dues, and enforced bill-total validation.
* **Analysis Tab**: Renamed Summary navigation across top bar, bottom floating dock, and slide-out menu to **Analysis** (`📊`).
* **Storage &amp; Security Hardening**: Added `QuotaExceededError` handling in `saveStore()`, `escapeHtml()` sanitization for user-controlled text, and accurate local-first privacy wording.

<details>
<summary>📜 <strong>Earlier Releases (v5.0 – v6.1.7)</strong></summary>

* **`v6.1.7`**: State-machine CSV parser, Excel/CSV date normalizer, dues search focus preservation, diagonal swipe protection, custom payment subtype fix, and Google Sheets quick-open shortcut.
* **`v6.1.6`**: Smart sync resume &amp; deduplication, 13-column self-healing Google Sheets script, real-time bank dropdown updates, card balance mapping fix, and mobile FAB responsiveness.
* **`v6.0`**: LUDARP Lab (What-If Simulator, Cash Flow Map, LUDARP Wrapped), capture-phase Navigation v2 engine, and Global Undo Time-Machine.
* **`v5.9`**: Goals &amp; Savings Planner, Safe-to-Spend widget, and streamlined Settings tabs.
* **`v5.0`**: Offline WebAssembly OCR receipt scanner, Liquid Wave Zen Mode, Cinematic Scroll Depth, Tinder swipe-to-settle dues, Gyro 3D Net Worth card, and P2P QR Data Beam.

</details>

---

## 🏗️ Repository Architecture

```text
Ludarp-money-tracker-/
├── README.md                  ← Repository Documentation & Release Overview
├── USER_MANUAL.md             ← Detailed User Guide
├── index.html                 ← Main App Shell, Views, Modals & Navigation
├── style.css                  ← Responsive Theme, Cards & Mobile Layout
├── sw.js                      ← Service Worker for Offline PWA Caching
├── manifest.webmanifest       ← PWA Install & Icon Manifest
├── logo.png                   ← Brand Logo
├── assets/
│   └── banner.jpg             ← LUDARP Money Tracker Showcase Banner
├── icons/                     ← PWA App Icons (192×192, 512×512)
└── js/                        ← Modular Vanilla JS Engine
    ├── db.js                  ← Storage, Defaults, Formatting & XSS Escaping
    ├── entry.js               ← Transactions, Transfers, Fuel Logs & Splits
    ├── calc.js                ← Dual-Display Mini Calculator
    ├── accounts.js            ← Carry-Forward Balances & Bank Ledgers
    ├── summary.js             ← Analysis View, Charts, Heatmap & History
    ├── dues.js                ← Dues & Split Settlements
    ├── budget.js              ← Category Budgets
    ├── recurring.js           ← Subscriptions & Recurring Entries
    ├── goals.js               ← Savings Goals
    ├── gsheets.js             ← Optional Google Sheets Sync & Offline Queue
    ├── exporter.js            ← JSON/CSV/Excel Import & Export
    ├── pdf-generator.js       ← PDF Report Generator
    ├── statement.js           ← Account Statement Builder
    ├── lab.js                 ← What-If Simulator, Cash Flow & Wrapped
    ├── parser.js              ← SMS / Receipt Text Parser
    ├── voice.js               ← Voice Entry Support
    ├── security.js            ← App Lock
    ├── settings.js            ← Preferences & Payment-Bank Mapping
    ├── undolog.js             ← Global Undo Time-Machine
    ├── nav.js                 ← Navigation & Gesture Engine
    ├── ui.js                  ← Toasts, Modals & UI Helpers
    ├── pwa.js                 ← Install & Update Manager
    ├── colors.js              ← Theme Accent Engine
    ├── notifications.js       ← Reminders & Alerts
    ├── automation.js          ← Automation Rules
    ├── salary-dist.js         ← Salary Distributor Helper
    └── whatsnew.js            ← Release Notes Modal
```

---

## 🚀 Installation &amp; Setup

### Option 1: Use Live PWA (Recommended)
1. Open **[https://pradul-p.github.io/Ludarp-money-tracker-/](https://pradul-p.github.io/Ludarp-money-tracker-/)** in Chrome, Edge, or Safari.
2. Click **Install App** (or *Add to Home Screen* on mobile) to run it as a standalone offline-capable app.

### Option 2: Run Locally
No build tools or `npm install` required:
```bash
git clone https://github.com/PRADUL-P/Ludarp-money-tracker-.git
cd Ludarp-money-tracker-
```
Serve the folder with any static HTTP server (e.g., VS Code **Live Server**, `npx serve`, or `python -m http.server`).

---

## 🛡️ Privacy &amp; Data Ownership

* **Local-First by Default**: Financial records are stored locally in your browser (`localStorage`).
* **Optional Google Sheets Sync**: Cloud synchronization runs only if you configure your own Google Apps Script Web App URL in **Settings**.
* **Full Portability**: Export your complete dataset anytime via **JSON**, **CSV**, **Excel (`.xlsx`)**, or **PDF**.

---

## 👨‍💻 Author &amp; LUDARP Ecosystem

**Pradul P** — *Civil Engineer | BIM &amp; Software Developer*

* 💰 **LUDARP Money Tracker**: [Live App](https://pradul-p.github.io/Ludarp-money-tracker-/)
* 🏗️ **LUDARP.CIVIL**: [github.com/PRADUL-P/Ludarp.Civil](https://github.com/PRADUL-P/Ludarp.Civil)
* 🛠️ **Tools for AutoCAD**: [github.com/PRADUL-P/Tools-for-AutoCAD](https://github.com/PRADUL-P/Tools-for-AutoCAD)
* 🧱 **Tools for Revit**: [github.com/PRADUL-P/Tools-for-Revit](https://github.com/PRADUL-P/Tools-for-Revit)
* 💬 **Support / Custom Updates**: [WhatsApp (+91 9497766902)](https://wa.me/919497766902)

<p align="center">
  ⭐ If you find <strong>LUDARP Money Tracker</strong> helpful, please consider starring the repository!
</p>
