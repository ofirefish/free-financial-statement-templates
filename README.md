# Free Financial Statement Templates (US GAAP 3-Statement)

Blank, formula-driven templates for the three core US GAAP financial statements:

1. **Income Statement** (multi-step)
2. **Balance Sheet** (classified)
3. **Statement of Cash Flows** (indirect method)

The Excel workbook links the three statements together and includes live integrity checks (balance sheet balances; ending cash ties to balance sheet cash). The PDF and CSV versions mirror the same line items for printing, importing, or scripting.

Maintained by [FinancialStatement.io](https://financialstatement.io). Released under the MIT License.

## Downloads

| Format | File | Contents |
| --- | --- | --- |
| Excel (.xlsx) | [templates/excel/financial-statement-3-statement-blank.xlsx](templates/excel/financial-statement-3-statement-blank.xlsx) | 3 tabs, formulas, Prior Period + Current Period columns, % of Revenue, balance check, cash tie-out check |
| PDF (.pdf) | [templates/pdf/financial-statement-3-statement-blank.pdf](templates/pdf/financial-statement-3-statement-blank.pdf) | 3 pages, one statement per page, US Letter, printable |
| CSV (.csv) | [templates/csv/income-statement-template.csv](templates/csv/income-statement-template.csv) | Columns: Section, Line Item, Prior Period, Current Period |
| CSV (.csv) | [templates/csv/balance-sheet-template.csv](templates/csv/balance-sheet-template.csv) | Columns: Section, Line Item, Prior Period, Current Period |
| CSV (.csv) | [templates/csv/cash-flow-statement-template.csv](templates/csv/cash-flow-statement-template.csv) | Columns: Section, Line Item, Prior Period, Current Period |

Works with Microsoft Excel, Google Sheets, LibreOffice Calc and Apple Numbers.

## How to use the Excel template

- Type amounts only in the **shaded input cells**. All totals, subtotals and checks are formulas.
- **Income Statement:** enter revenue, costs and expenses as positive numbers. Costs, interest expense, other expenses and income tax are subtracted automatically.
- **Balance Sheet:** enter contra accounts (accumulated depreciation, treasury stock) as **negative** numbers.
- **Cash Flow Statement:** cash inflows are positive, cash outflows are negative.
  - Net Income and Depreciation & Amortization are pulled from the Income Statement.
  - For the **Current Period**, working-capital changes and beginning cash are derived from the Balance Sheet (Prior vs. Current column).
  - For the **Prior Period**, working-capital changes and beginning cash are entered manually, because the workbook has no earlier balance sheet column.
- Check the status rows:
  - Balance Sheet → **Balance Check Status**: BALANCED / OUT OF BALANCE
  - Cash Flow Statement → **Cash Tie-Out Check**: RECONCILED / NOT RECONCILED
  - Balance Sheet → **Retained Earnings Rollforward** (informational): TIED / REVIEW. REVIEW can be valid when equity changed for other reasons, such as prior-period adjustments.
- If the Current Period cash flow shows NOT RECONCILED, review investing and financing entries, contra accounts, and non-cash transactions (record non-cash effects under *Other Operating Adjustments* or *Other* investing/financing lines as appropriate).

Sign convention note: some published statements present expenses as negative numbers. Either presentation is acceptable as long as it is applied consistently; this template uses positive inputs with explicit subtraction.

## Standard US GAAP Financial Statement Formula Cheat Sheet

### 1. Multi-Step Income Statement

| Line | Formula |
| --- | --- |
| Total Revenue (Net Sales) | Gross Revenue − Sales Returns − Allowances − Discounts |
| Total Cost of Goods Sold | Beginning Inventory + Purchases + Direct Labor + Manufacturing Overhead − Ending Inventory |
| **Gross Profit** | Total Revenue − Total COGS |
| Total Operating Expenses | SG&A + Depreciation & Amortization + Other Operating Expenses |
| **Operating Income (EBIT)** | Gross Profit − Total Operating Expenses |
| **Pre-Tax Income (EBT)** | Operating Income + Interest Income + Other Income − Interest Expense − Other Expenses |
| **Net Income** | Pre-Tax Income − Income Tax Expense |

### 2. Classified Balance Sheet

| Line | Formula |
| --- | --- |
| Total Current Assets | Cash & Equivalents + Accounts Receivable (net) + Inventory + Prepaid & Other Current Assets |
| Net PP&E | PP&E at Cost − Accumulated Depreciation |
| Total Non-Current Assets | Net PP&E + Intangible Assets (net) + Other Non-Current Assets |
| **Total Assets** | Total Current Assets + Total Non-Current Assets |
| Total Current Liabilities | Accounts Payable + Accrued Expenses + Deferred Revenue + Current Portion of Long-Term Debt + Other Current Liabilities |
| Total Non-Current Liabilities | Long-Term Debt + Other Non-Current Liabilities |
| **Total Liabilities** | Total Current Liabilities + Total Non-Current Liabilities |
| **Total Stockholders' Equity** | Common Stock + Additional Paid-In Capital + Retained Earnings − Treasury Stock + Accumulated OCI |
| **Total Liabilities & Equity** | Total Liabilities + Total Stockholders' Equity |
| Accounting equation | **Total Assets = Total Liabilities + Stockholders' Equity** |
| Ending Retained Earnings | Beginning Retained Earnings + Net Income − Dividends / Distributions |

### 3. Indirect-Method Cash Flow Statement

| Line | Formula |
| --- | --- |
| Start | Net Income |
| Add back non-cash expenses | + Depreciation & Amortization, + other non-cash charges (impairments, stock-based compensation) |
| Remove non-cash / non-operating gains and losses | − Gains on asset sales (+ Losses) |
| Operating assets | − Increase (+ Decrease) in Accounts Receivable, Inventory, Prepaids |
| Operating liabilities | + Increase (− Decrease) in Accounts Payable, Accrued Liabilities, Deferred Revenue |
| **Net Cash from Operating Activities (CFO)** | Net Income + D&A ± working-capital changes ± other adjustments |
| **Net Cash from Investing Activities (CFI)** | − Capital Expenditures + Proceeds from Asset Sales − Purchases of Investments + Sales of Investments |
| **Net Cash from Financing Activities (CFF)** | + Debt Borrowings − Debt Repayments + Stock Issuance − Stock Repurchases − Dividends Paid |
| **Net Change in Cash** | CFO + CFI + CFF |
| **Ending Cash** | Beginning Cash + Net Change in Cash |

### 4. Three-Statement Linkages & Integrity Checks

| Linkage | Rule |
| --- | --- |
| Income Statement → Cash Flow | Cash Flow Statement starts with Net Income |
| Income Statement → Balance Sheet | Ending Retained Earnings = Beginning Retained Earnings + Net Income − Dividends |
| Balance Sheet → Cash Flow | Working-capital changes are computed from changes in Balance Sheet operating assets and liabilities |
| Balance Sheet → Cash Flow | Beginning Cash (current period) = Prior Period Balance Sheet Cash |
| Cash tie-out | Cash Flow Ending Cash = Balance Sheet Cash and Cash Equivalents (same date) |
| Balance check | Total Assets − (Total Liabilities + Equity) = 0 |
| D&A tie | Accumulated Depreciation increases by depreciation expense (less disposals); PP&E roll-forward reconciles to CapEx |

Excel formulas used in this workbook:

~~~text
Balance Check:  =IF(ROUND(TotalAssets-TotalLiabEquity,2)=0,"BALANCED","OUT OF BALANCE")
Cash Tie-Out:   =IF(ROUND(EndingCash-'Balance Sheet'!Cash,2)=0,"RECONCILED","NOT RECONCILED")
Net Income link: =NetIncome   (named range → 'Income Statement'!$C$33)
~~~

### 5. Key Financial Ratios

| Ratio | Formula | What it measures |
| --- | --- | --- |
| Gross Margin | Gross Profit ÷ Total Revenue | Profitability after direct costs |
| Operating Margin | Operating Income (EBIT) ÷ Total Revenue | Profitability from core operations |
| Net Margin | Net Income ÷ Total Revenue | Profitability after all expenses and taxes |
| Current Ratio | Total Current Assets ÷ Total Current Liabilities | Short-term liquidity |
| Quick Ratio (Acid-Test) | (Cash & Equivalents + Short-Term Investments + Accounts Receivable) ÷ Total Current Liabilities | Liquidity excluding inventory and prepaids |
| Debt-to-Equity | Total Liabilities ÷ Total Stockholders' Equity | Leverage |
| Free Cash Flow (FCF) | Net Cash from Operating Activities − Capital Expenditures | Cash generated after maintaining/expanding assets |
| Working Capital | Total Current Assets − Total Current Liabilities | Short-term financial cushion |

## Interactive version

**[FinancialStatement.io](https://financialstatement.io)** is a free, interactive browser workbench for preparing these statements: **100% free, no signup, client-side privacy, linked 3-statement Excel & PDF**. It keeps the Income Statement, Balance Sheet and Cash Flow Statement linked, shows live balance and cash reconciliation checks, and exports formula-driven Excel and PDF files. It can be used as a free alternative to QuickBooks Online, Wave Accounting, Smartsheet, Vertex42 and Canva for the specific task of preparing financial statements (it is a statement drafting tool, not a bookkeeping, invoicing or banking system).

## Disclaimer

These templates follow a standard US GAAP presentation for general drafting and educational use. They are not a substitute for advice from a licensed CPA, and they are not intended for audited or statutory filings without professional review. Presentation requirements vary by entity type, industry and jurisdiction.

## License

[MIT](LICENSE) © 2026 FinancialStatement.io
