# Money Manager Pro

**Money Manager Pro** is a free, minimalist personal finance, expense tracker, and split-ledger web app. Simply open the live link to start tracking your money immediately—no sign-ups, subscriptions, or external servers required.

## Privacy & Data Safety

* **100% Private to Your Device:** All accounts, transactions, and settings are stored locally inside your own browser (`localStorage`). Nobody else—including the repository owner—can see your financial data.
* **Optional Personal Cloud Sync:** If you want multi-device backup, you can connect your own private **Google Sheet** in 2 minutes. Your sync URL and passcode stay strictly on your device.
* **Optional PIN Lock:** Protect any workspace profile with a local PIN or password.

---

## Key Features

### 1. Passbook-Accurate Ledger & Views
* **Daily & Calendar Views:** Inspect transactions grouped by day or mapped across an interactive monthly calendar.
* **This Month & Lifetime Toggle:** Switch seamlessly between monthly cashflow and your complete all-time transaction history.
* **Instant Search & Account Filtering:** Filter by note, person, category, subcategory, or specific account/card.
* **Built-In Amount Calculator:** Perform quick arithmetic (`+`, `−`, `×`, `÷`, `%`) while logging transactions and apply the result in one tap.

### 2. Smart Splits & Person-Wise Requests
* **Isolate Personal Spending:** Toggle **Split / Paid for Someone** on any expense to separate **My Own Share** (counted in your personal expenses and charts) from amounts paid on behalf of friends or colleagues—while still keeping the full amount visible in your ledger for easy bank/card passbook reconciliation.
* **Auto-Balancing Split Shares:** Enter your share or any person's share and the remaining amounts automatically balance to match the total paid.
* **Person-Wise Settlement & Adjustment:** Settle balances per person in the **Requests** tab. If someone pays less or extra, close the request in one click and automatically log the shortfall as a personal expense or the extra as personal income—with full editable trails in **Settled History**.

### 3. Accounts, Cards, Loans & Net Worth
* **Multi-Group Tracking:** Manage **Cash**, **Bank Accounts**, **Credit Cards**, **Loans**, and **Investments** in one place.
* **Credit Card Billing Cycle Split:** Automatically separates **Billed Payable** vs. **Unbilled Outstanding** spend based on your card's billing day.
* **Sub-Accounts / Pockets:** Group sub-accounts (e.g., separate savings goals or family pockets) under a parent bank account.

### 4. Visual Analytics & Recurring Rules
* **Interactive Statistics:** View category distribution doughnut charts, cashflow trend bars, and subcategory drill-downs across **Month**, **Year**, and **Lifetime** periods.
* **Recurring Subscriptions & Income:** Automate monthly, weekly, daily, or yearly entries (e.g., rent, salary, OTT subscriptions).
* **Custom Categories:** Add, edit, color-code, and organize categories and subcategories.

### 5. Multi-Profile Workspaces
* **Separate Workspaces:** Create isolated profiles (e.g., *Personal*, *Business*, *Family*), each with its own accounts, transactions, currency, and Google Sheet connection.

---

## How to Get Started

### 1. Quick Start (Instant Browser Use)
1. Open the live web app link in any modern browser (Chrome, Safari, Edge, Firefox).
2. Go to **Accounts & Cards** to edit or add your own Bank Accounts, Cash, Cards, Loans, or Investments (or create a fresh workspace via the **Profile** switcher in the sidebar).
3. *(Optional)* **Install as an App:** On mobile Safari, tap **Share → Add to Home Screen**; on Chrome/Edge, click **Install App** in the address bar.

### 2. Optional: Connect Your Own Google Sheet for Cloud Sync (2 Minutes)
Connecting your own Google Sheet lets you sync data across your phone and PC and keeps a readable spreadsheet backup:

1. Create a new blank **Google Sheet** (e.g., *My Money Manager DB*).
2. In the menu bar, go to **Extensions → Apps Script**.
3. Delete any existing code in `Code.gs`.
4. In the app, open **Categories & Tools → Setup Guide & Script**, click **Copy Script**, and paste it into the Apps Script editor.
   * *(Optional)* Set a passcode inside `const SECRET_KEY = 'your-passcode';` on line 1.
5. Click **Deploy → New deployment**:
   * Select type: **Web app**
   * *Execute as:* **Me**
   * *Who has access:* **Anyone**
   * Click **Deploy** and authorize the Google permissions.
6. Copy the generated **Web app URL** (`https://script.google.com/macros/s/.../exec`).
7. Back in **Money Manager Pro**, go to **Categories & Tools → Google Sheets Cloud Sync**, paste your Web App URL (and optional passcode), and click **Save & Connect**.
