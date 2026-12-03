# BudgetBrain

BudgetBrain is a personal finance app that runs on your Windows PC and opens in your browser. Use it to track what came in, see where it went, and plan for bills and goals before they’re due. Your financial records are stored in a local SQLite database. In the public edition, bank sync is optional and uses SimpleFIN.

## What you can do

- **See where you stand.** The Dashboard shows available cash, a 30-day balance forecast, net worth, and transactions that need review.
- **Track and reconcile accounts.** Keep registers for checking, savings, credit cards, and other accounts. Enter transactions manually, import CSV files, YNAB exports, or Actual Budget backups, or download transactions through SimpleFIN. Review and match downloads, split purchases across categories, scan and attach receipts, and reconcile balances against statements.
- **Build a monthly budget.** Assign money to categories and track what you’ve assigned, spent, and have left. Set funding targets for everyday spending, savings, and annual bills. Carry funds forward, cover overspending, and review the month before you close it.
- **Plan around paydays and bills.** Schedule recurring income, bills, and transfers. Review upcoming credit card payments and record or link the corresponding transfer. Use the Cash Flow Calendar and forecasts to see when money is expected to move.
- **Understand spending over time.** Compare budget versus actual spending, follow cash flow and net worth, and see where spending changed by category, payee, or tag. Save custom reports and export supported reports to CSV. Use rules to automate recurring transaction classifications.
- **Track debt and plan ahead.** Track loans, property values, and investment holdings. Explore loan payoff scenarios, review pay and deductions, and model retirement scenarios and estimated taxes.
- **Back up your data and access it from your phone.** Create database snapshots or export a JSON backup, and configure encrypted copies to another location. Optional phone access uses the Windows setup’s Tailscale and HTTPS configuration.

## Getting started

1. Run the stable Windows `setup.exe` supplied with the public release and open BudgetBrain from the Start menu.
2. Add an account and its opening balance. Start with manual entries or a file import. For bank downloads, open **Settings → Bank connections** and use your own SimpleFIN setup token.
3. Open **Budget** to assign money for the month, then add upcoming income and bills in **Scheduled**.

Use **Help** in the app or open the [BudgetBrain User Guide](output/pdf/BudgetBrain-User-Guide.pdf) for step-by-step instructions. See the [Windows build guide](windows-installer/BUILD.md) for release preparation and the [software license](windows-installer/LICENSE.txt) for terms.

## Screenshots

These are screenshots of the public BudgetBrain app running with fictional accounts, merchants, transactions, and balances.

### Dashboard

See cash available until payday, the lowest projected balance over the next 30 days, and items to review.

![BudgetBrain Dashboard showing cash available until payday, a 30-day checking balance forecast, and net worth](docs/screenshots/dashboard.png)

### All Transactions

Search across accounts and see category, review status, and bank clearance on each row.

![All Transactions register with fictional purchases and paychecks, category labels, and review and clearance statuses](docs/screenshots/transactions.png)

### Budget

Use the **3 months** view to compare what you’ve assigned, spent, and have left across the previous, current, and next month.

![Three-month Budget view showing category assignments, spending, and available balances for November through January](docs/screenshots/budget.png)

### Scheduled

Review upcoming bills, paychecks, and transfers and enter them in the register when due.

![Scheduled transactions grouped by week, with recurring fictional bills, a payday, and a card transfer](docs/screenshots/schedule.png)

### Cash Flow Calendar

See recorded transactions and expected activity on the dates they occur.

![Cash Flow Calendar showing monthly income and expenses and a calendar of recorded and planned activity](docs/screenshots/cash-flow-calendar.png)

### Spending Trends

Compare monthly spending and see which categories drove a change.

![Spending Trends report with a stacked chart of fictional monthly expenses and an explanation of the November change](docs/screenshots/spending-trends.png)
