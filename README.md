# FinanceOS 💰

> A zero-dependency personal finance dashboard that lives entirely on your computer. No server. No account. No cloud. Your data stays in a file you own.

## What is FinanceOS?

FinanceOS is a single HTML file that turns into a full personal finance dashboard the moment you open it in a browser. There is nothing to install, no account to create, and no data ever leaves your device.

It was built around a **biweekly income cycle system** — instead of tracking by month (which doesn't match how most people actually get paid), every cycle starts automatically the moment you log a paycheck and ends the day before your next one. This gives you an honest picture of how you're actually doing between pay periods.

All your data is saved to a plain `financeos-data.json` file that you choose and control. Back it up, move it to a USB drive, put it in a folder you already back up — it's your file.

---

## Features

### Pay Cycle Tracking
- Cycles start automatically when you log income — no manual setup needed
- Each cycle captures every transaction between one paycheck and the next
- Cycle history is preserved indefinitely so you can look back at any period
- The sidebar shows which day of your current cycle you're on and a progress bar toward the typical 14-day mark

### Daily Entry Logging
- Log income, expenses, and debt payments in seconds
- Choose date, category, amount, and an optional description
- Today's entries appear instantly below the form
- Delete any entry with a single click

### Overview Dashboard
- Four summary cards: cycle income, cycle expenses, remaining balance, total debt
- A day-by-day bar chart showing income vs. spending across the entire current cycle
- A donut chart breaking down spending by category
- Recent transactions list
- Debt progress bars at a glance

### Compare Any Two Cycles
- Pick any two pay cycles and see them side by side
- Comparison shows income, spending, net balance, and full category breakdown for each
- Delta callouts tell you exactly how much more or less you spent compared to the other period — with up/down arrows

### Debt Tracker
- Add all your debts with original balance, current balance, type, and interest rate
- Debts are automatically sorted by interest rate (highest first) — the avalanche method
- Progress bars show how much of each debt you've paid off
- The highest-rate debt is flagged as "Attack first" so you always know where to direct extra payments
- Making a debt payment from the Log Entry screen automatically reduces the debt's current balance

### Budget
- Set per-cycle spending limits for any expense category
- Budget tracking compares your limits against actual spending in the current cycle
- Categories turn amber when you hit 80% and red when over
- An alert banner appears at the top of the Budget page when you're over in any category

### PDF Cycle Reports
- Generate a full PDF report for any cycle from the Reports page
- Choose which sections to include: income summary, expense breakdown, debt payments, debt status, budget vs. actuals, and complete transaction list
- Reports are formatted with a dark header, clean white body, tables, and category breakdowns
- Works entirely in-browser using the print dialog — just select "Save as PDF"
- A quick-access Download Report button is also available on the Pay Cycles page

### Data File Storage
- All data is stored in a `financeos-data.json` file on your device
- You choose where the file lives — your Documents folder, Dropbox, a USB drive, anywhere
- Every save writes to the file immediately — no manual save step
- A save indicator in the sidebar confirms every write
- Because the data is a plain JSON file, you can open it in any text editor, back it up with any tool, or even write scripts against it

---

## Getting Started

### Step 1 — Download the file

Download `finance-dashboard-v4.html` from this repository. That's the only file you need. Put it anywhere on your computer — your Desktop, Documents, a dedicated folder, wherever makes sense.

### Step 2 — Open it in your browser

Double-click the file to open it in your default browser. If your default browser is Safari, right-click and choose "Open with Chrome" or "Open with Edge" for the best experience (more on browser support below).

### Step 3 — Create your data file

The first time you open FinanceOS, a setup screen appears with two buttons:

**"Create new data file"** — use this if you're starting fresh. A file picker opens and you choose where to save your `financeos-data.json`. Pick a location you'll remember, like your Documents folder. Click Save. The dashboard opens immediately.

**"Open existing data file"** — use this if you've used FinanceOS before and already have a data file. Browse to your `financeos-data.json` and select it. All your data loads instantly.

> **Every time you open FinanceOS** you will need to link your data file again. This is a browser security requirement — browsers don't allow persistent access to files on your computer without your permission on each session. The process takes two clicks: open the app, click "Open existing data file", select your file. Everything loads in under a second.

### Step 4 — Log your first income

Go to **Log Entry** in the sidebar, click the **Income** tab, enter your most recent paycheck amount and the date you received it, then click **Save Entry**. This creates your first pay cycle starting from that date.

From this point, every expense or debt payment you log belongs to that cycle. When your next paycheck arrives and you log it, the current cycle closes automatically and a new one begins.

---

## How the Pay Cycle System Works

Understanding cycles is the core of how FinanceOS thinks about your money.

**A cycle starts** the moment you log an income entry. The date you enter as the income date becomes the start date of the cycle.

**A cycle ends** the day before you log your next income. So if you log income on March 1st and then again on March 15th, your first cycle covers March 1–14. The second cycle starts March 15th and stays open until your next paycheck.

**Transactions belong to cycles** based on their date. If you log an expense dated March 10th, it belongs to the cycle that was open on that date (the March 1–14 cycle in the example above).

**The current cycle** is always the most recently started open cycle. It shows in the sidebar pill and is what the Overview page displays by default.

This design means you never have to think about which cycle something belongs to. You just log transactions with the correct date and the math takes care of itself.

---

## Browser Compatibility

| Browser | File Storage | PDF Report | Recommended |
|---|---|---|---|
| Chrome 86+ | ✅ Full file access | ✅ | ✅ Best choice |
| Edge 86+ | ✅ Full file access | ✅ | ✅ Great choice |
| Firefox 111+ | ✅ Full file access | ✅ | ✅ Works well |
| Safari | ⚠️ Falls back to browser storage | ✅ | ❌ Use Chrome instead |
| Other | ⚠️ Falls back to browser storage | ✅ | — |

**On Safari or unsupported browsers:** FinanceOS still works, but the data is stored in browser storage instead of a file on your computer. This means the same risks as regular browser storage apply — data could be lost if you clear browser history. A warning is shown on the setup screen in this case.

---

## Data File Details

Your `financeos-data.json` file is a standard JSON file. Here's what it contains:

```json
{
  "transactions": [...],
  "debts": [...],
  "budget": {...},
  "cycles": [...]
}
```

Each transaction looks like this:

```json
{
  "id": "tx_1718200000000",
  "type": "expense",
  "amount": 42.50,
  "date": "2024-06-12",
  "category": "Food & Dining",
  "desc": "Grocery run"
}
```

Because it's plain JSON you can:
- Open it in any text editor and read it
- Back it up with any backup tool (Time Machine, Backblaze, manual copy)
- Sync it with Dropbox, Google Drive, or iCloud by placing it in those folders
- Write your own scripts to analyse it
- Import it into Excel or any other tool

**Do not edit the file manually while FinanceOS is open.** Changes made externally while the app is running will be overwritten on the next save.

---

## Keeping Your Data Safe

A few simple habits will protect your data:

**Back up the JSON file.** Copy `financeos-data.json` to a second location occasionally — an external drive, cloud storage, or email it to yourself. The file is tiny (under 1MB even after years of use) so this takes seconds.

**Keep the HTML file and the JSON file together.** Consider creating a dedicated folder like `FinanceOS/` that contains both `finance-dashboard-v4.html` and `financeos-data.json`. This makes it easy to find, move, and back up as a unit.

**Store it in a synced folder.** Placing your data file inside your Dropbox, Google Drive, or iCloud Drive folder means it's automatically backed up and accessible from multiple devices. Note that you'll still need to open the file each session to grant browser permission — the sync just ensures you never lose the data.

---

## Exporting Your Data

### CSV Export
On the **All Entries** page, click **Export CSV** to download all your transactions (or just the ones matching your current filters) as a spreadsheet-compatible CSV file. You can import this into Excel, Google Sheets, or any financial tool.

### PDF Reports
On the **Reports** page, select a cycle and which sections to include, then click **Download PDF Report**. The print dialog opens — choose "Save as PDF" from the destination dropdown. The report includes:

- Cycle summary with income, expenses, debt payments, and net balance
- Income table with all income entries for the cycle
- Expense breakdown by category with percentages, then a full detailed list
- Debt payments made during the cycle
- Debt status table with all debts, rates, balances, and payoff percentages
- Budget vs. actuals table showing every category, your limit, what you spent, and whether you were over
- Full chronological transaction list

### Raw JSON
Your `financeos-data.json` file is always available as a complete export of everything. Copy it anywhere at any time.

---

## Sharing With Others

Because FinanceOS is a single HTML file, sharing it is as simple as sharing any file:

- Upload `finance-dashboard-v4.html` to your GitHub repository
- Share a direct download link in your README
- Each person who downloads it creates their own separate data file on their own device
- No one's data is ever shared with anyone else — each device has its own completely independent `financeos-data.json`

---

## Privacy

FinanceOS is designed to be private by default:

- No analytics, no tracking, no ads, no telemetry of any kind
- No network requests are made after the page loads (except loading Google Fonts and Chart.js from a CDN on first open — these can be embedded offline if needed)
- No data is ever sent to any server
- All computation happens in your browser
- The data file never leaves your device unless you explicitly copy or move it

---

## Categories

**Expense categories:**
Food & Dining, Entertainment, Transport, Utilities, Rent / Housing, Health, Shopping, Subscriptions, Other

**Income sources:**
Salary / Paycheck, Freelance, Side Income, Bonus, Refund, Other

**Debt types:**
Credit Card, Personal Loan, Student Loan, Car Loan, Medical Bill, Other

---

## Frequently Asked Questions

**Do I need an internet connection to use FinanceOS?**
Only for the initial page load if you want Google Fonts and Chart.js loaded from CDN. All features work offline after that. If you want fully offline support with no external requests at all, the fonts and Chart.js library can be embedded directly into the HTML file.

**Can I use FinanceOS on my phone?**
The dashboard is designed for desktop use and works best on a laptop or desktop browser. It will function on mobile Chrome but the layout is not optimised for small screens.

**What happens if I accidentally close the browser mid-entry?**
Any entry you clicked "Save Entry" on is already written to your data file. Anything you were still typing in the form but hadn't saved yet will be lost, the same as any unsaved form.

**Can I use the same data file on two computers?**
Yes, if the file is in a synced folder (Dropbox, iCloud Drive, Google Drive). Just make sure you don't have FinanceOS open on both devices at the same time — the last one to save wins and could overwrite the other's changes.

**Can I go back and edit a transaction I already saved?**
Currently you can delete a transaction and re-enter it with corrected details. A direct edit feature may be added in a future version.

**How do I start over with a blank slate?**
On the setup screen, click "Create new data file" and save a new empty JSON file. Your old data file is untouched wherever you saved it — you can always go back to it by clicking "Open existing data file" and selecting the old file.

**What is the avalanche method mentioned in the debt tracker?**
The avalanche method is a debt payoff strategy where you make minimum payments on all debts, then direct any extra money toward the debt with the highest interest rate first. Once that's paid off, you roll its payment into the next highest-rate debt, and so on. Mathematically this minimises the total interest you pay over time.

---

## Project Structure

```
financeos/
├── finance-dashboard-v4.html    ← The entire app. This is all you need.
├── README.md                    ← This file
└── financeos-data.json          ← Created by you on first run (not in repo)
```

The app is intentionally kept as a single self-contained file. There is no build step, no `node_modules`, no bundler, and no framework. It's just HTML, CSS, and vanilla JavaScript.

---

## Built With

- **Vanilla JavaScript** — no frameworks or libraries in the app logic
- **Chart.js** — loaded from CDN for the bar and donut charts
- **Google Fonts** — Syne, IBM Plex Mono, and Lora loaded from CDN
- **File System Access API** — for reading and writing the data file directly to disk
- **CSS custom properties** — for the full dark theme

---

## License

MIT — do whatever you want with it. If you improve it, consider opening a pull request.

---

## Acknowledgements

Built to solve a real problem: most budgeting apps are either too complex, require a subscription, or don't match how irregular income actually works. FinanceOS keeps it simple — one file, one JSON, full control.
