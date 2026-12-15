# SpendFlow — Personal Expenditure, Transfers & QR Studio

SpendFlow is a fast, zero-dependency personal finance and peer transfer web application built with Node.js, vanilla ES modules, and SVG charts & QR codes.

## Features

- **Dashboard & Cash Flow Analytics**: Real-time KPIs, 6-month income/expense bar chart, category donut chart, budget health snapshot, and upcoming bills.
- **Income, Expense & Budget Management**: Full CRUD transactions, monthly category budget limits with live over-budget warnings, and CSV/JSON import & export.
- **Send Money via Contact Number**:
  - Live contact matching, phone region/digit verification, and historical per-contact stats.
  - Transfer channels (`Instant Mobile Pay`, `UPI Instant`, `Bank Transfer`, `Digital Wallet`), purpose tagging, fee & budget impact breakdown, and instant ledger logging.
  - **Scan / Paste QR to Pay** decoder supporting `spendflow://pay`, `upi://pay`, `tel:`, and `vCard 3.0` payloads (with camera `BarcodeDetector` when supported).
- **QR Code Studio**: Pure JS ISO/IEC 18004 QR generator supporting Pay Request, UPI QR, Contact vCard, Phone (`tel:`), and Custom Text with live byte meter and SVG/PNG downloads.
- **Debt & Recurring Payments**: Track money owed/lent with installment payments and auto-advancing recurring bills.
- **Real Usage & Offline-First Persistence**:
  - When running via `node server.js`, state automatically syncs to `data/ledger.json` with gzip compression and `ETag` caching.
  - Works as an installable **PWA** with Service Worker caching (`public/sw.js`) and automatic `localStorage` fallback.

## Quick Start

```bash
npm start
```

Open **http://127.0.0.1:3000** in your browser.

### Scripts

- `npm start` — Run the production server (`node server.js`)
- `npm run dev` — Run with file watching (`node --watch server.js`)
- `npm run check` — Syntax-check `server.js`
