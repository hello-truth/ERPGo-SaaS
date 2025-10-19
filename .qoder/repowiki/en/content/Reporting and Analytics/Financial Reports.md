# Financial Reports

<cite>
**Referenced Files in This Document**   
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)
- [BalanceSheetReport.php](file://app/Traits/BalanceSheetReport.php)
- [ProfitLossReport.php](file://app/Traits/ProfitLossReport.php)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)
- [PayablesReport.php](file://app/Traits/PayablesReport.php)
- [SalesReceivable.php](file://app/Traits/SalesReceivable.php)
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php)
- [ProfitLossExport.php](file://app/Exports/ProfitLossExport.php)
- [TrialBalancExport.php](file://app/Exports/TrialBalancExport.php)
- [ReceivableExport.php](file://app/Exports/ReceivableExport.php)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Reporting Components](#core-reporting-components)
3. [Balance Sheet Report](#balance-sheet-report)
4. [Profit and Loss Statement](#profit-and-loss-statement)
5. [Trial Balance Report](#trial-balance-report)
6. [Receivables and Payables Reports](#receivables-and-payables-reports)
7. [Data Export and Output Formatting](#data-export-and-output-formatting)
8. [Accounting Principles and Data Accuracy](#accounting-principles-and-data-accuracy)
9. [Filter Options and Report Customization](#filter-options-and-report-customization)
10. [Common Issues and Reconciliation](#common-issues-and-reconciliation)
11. [Performance Optimization](#performance-optimization)

## Introduction
ERPGo SaaS provides comprehensive financial reporting capabilities through its double-entry accounting system. This document details the implementation of key financial reports including balance sheet, profit and loss statement, trial balance, receivables, and payables. The system follows standard accounting principles while providing flexible reporting options for different organizational needs. The reports are generated through the DoubleEntryReportController which orchestrates data aggregation from various financial transactions and presents them in both web and exportable formats.

## Core Reporting Components
The financial reporting system in ERPGo SaaS is built around several key components that work together to generate accurate financial statements. The DoubleEntryReportController serves as the central controller that handles all financial report requests and coordinates between various traits that contain the specific report logic. The system uses Laravel's trait functionality to separate concerns and maintain clean code organization.

```mermaid
classDiagram
class DoubleEntryReportController {
+getReportView()
+ledgerSummary()
+balanceSheet()
+balanceSheetExport()
+profitLoss()
+profitLossExport()
+trialBalanceSummary()
+trialBalanceExport()
+salesReport()
+salesReportExport()
+ReceivablesReport()
+PayablesReport()
}
class BalanceSheetReport {
+buildSubTypeArray()
+buildParentAccountArray()
+getAccountsForSubType()
+buildTotalAccountArray()
+getOtherAccounts()
+buildAccountArray()
+getZeroParentAccs()
+getChildAccounts()
+getParentAccs()
}
class ProfitLossReport {
+processProfitLossData()
+processAccountData()
+buildProfitLossTotalAccountArray()
+buildSubTypeData()
+getProfitLossParentAccountsData()
+processProfitLossParentAccount()
+getProfitLossParentAccountTransactions()
+getProfitLossSubAccountTransactions()
+getProfitLossEmptyParentAccountData()
+getProfitLossOtherAccountsData()
}
class TrialBalanceReport {
+getParentAccountTransactions()
+getSubAccountTransactions()
+getEmptyParentAccount()
+processAccountTransactions()
+calculateAccountBalance()
+formatAccountData()
+getAccountTypes()
+processAccountTypes()
}
class PayablesReport {
+getVendor()
+getPayableVendors()
+getPayableSummaries()
+getBillSummaries()
+getDebitSummaries()
+getPayableDetails()
+getBillDetails()
+getDebitDetails()
+getBills()
+getPayableAgingSummaries()
+getPayableAgingDetails()
}
class SalesReceivable {
+getCustomers()
+getReceivableCustomers()
+getReceivableSummaries()
+getReceivableDetails()
+getAgingSummaries()
+getAgingDetails()
}
DoubleEntryReportController --> BalanceSheetReport : "uses"
DoubleEntryReportController --> ProfitLossReport : "uses"
DoubleEntryReportController --> TrialBalanceReport : "uses"
DoubleEntryReportController --> PayablesReport : "uses"
DoubleEntryReportController --> SalesReceivable : "uses"
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)
- [BalanceSheetReport.php](file://app/Traits/BalanceSheetReport.php)
- [ProfitLossReport.php](file://app/Traits/ProfitLossReport.php)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)
- [PayablesReport.php](file://app/Traits/PayablesReport.php)
- [SalesReceivable.php](file://app/Traits/SalesReceivable.php)

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)

## Balance Sheet Report
The balance sheet report in ERPGo SaaS provides a snapshot of an organization's financial position at a specific point in time. It follows the standard accounting equation: Assets = Liabilities + Equity. The system categorizes accounts into three main types: Assets, Liabilities, and Equity, which are retrieved from the ChartOfAccountType model.

The balance sheet generation process begins with the `balanceSheet` method in the DoubleEntryReportController, which validates user permissions and sets the date range for the report. If no date range is specified, it defaults to the current year. The system then retrieves the relevant account types and processes them through the buildSubTypeArray method from the BalanceSheetReport trait.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "DoubleEntryReportController"
participant Trait as "BalanceSheetReport"
participant Model as "ChartOfAccount"
User->>Controller : Request Balance Sheet
Controller->>Controller : Validate Permissions
Controller->>Controller : Set Date Range
Controller->>Trait : Get Account Types (Assets, Liabilities, Equity)
Trait->>Trait : Build SubType Array
Trait->>Model : Query Account Balances
Model-->>Trait : Return Transaction Data
Trait->>Trait : Calculate Net Amounts
Trait->>Controller : Return Formatted Data
Controller->>User : Render Balance Sheet View
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L100-L150)
- [BalanceSheetReport.php](file://app/Traits/BalanceSheetReport.php)

The system handles current year earnings by calculating the difference between total credits and debits for accounts outside the main balance sheet categories. If this difference is non-zero, it is added as a "Current Year Earnings" line item under the Equity section. This ensures that the balance sheet remains balanced according to double-entry accounting principles.

The balance sheet supports both vertical and horizontal viewing formats, which can be specified through the request parameters. The view type is determined by the getReportView method, which validates the input against allowed values ('vertical' or 'horizontal').

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L100-L150)
- [BalanceSheetReport.php](file://app/Traits/BalanceSheetReport.php)

## Profit and Loss Statement
The profit and loss statement (also known as income statement) in ERPGo SaaS tracks an organization's revenues, costs, and expenses over a specific period. The report is generated by the `profitLoss` method in the DoubleEntryReportController, which focuses on three main account types: Income, Expenses, and Costs of Goods Sold.

```mermaid
flowchart TD
Start([Profit & Loss Report Request]) --> ValidateInput["Validate User Permissions"]
ValidateInput --> SetDateRange["Set Date Range<br>(Default: Current Year)"]
SetDateRange --> GetAccountTypes["Retrieve Account Types:<br>Income, Expenses, Costs of Goods Sold"]
GetAccountTypes --> ProcessData["Process Profit Loss Data<br>via processProfitLossData()"]
ProcessData --> GetParentAccounts["Get Parent Accounts Data"]
GetParentAccounts --> GetOtherAccounts["Get Other Accounts Data"]
GetOtherAccounts --> BuildArrays["Build Account Arrays"]
BuildArrays --> CalculateTotals["Calculate Category Totals"]
CalculateTotals --> ComputeGrossProfit["Compute Gross Profit:<br>Total Income - Total COGS"]
ComputeGrossProfit --> ComputeNetProfit["Compute Net Profit:<br>Gross Profit - Total Expenses"]
ComputeNetProfit --> FormatOutput["Format Data for View"]
FormatOutput --> RenderView["Render Profit & Loss View"]
RenderView --> End([Report Displayed])
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L180-L210)
- [ProfitLossReport.php](file://app/Traits/ProfitLossReport.php)

The profit and loss report follows a hierarchical structure where accounts are organized by type and sub-type. The system first processes parent accounts (which may represent categories or departments) and then includes their sub-accounts (individual expense or income items). For each account, the net amount is calculated as the difference between total credits and total debits.

The report automatically calculates key financial metrics:
- Gross Profit = Total Income - Cost of Goods Sold
- Net Profit/Loss = Gross Profit - Total Expenses

These calculated values are prominently displayed in the report to provide quick insights into the organization's profitability. The system handles negative values appropriately, ensuring that expenses are presented as positive amounts in the final report.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L180-L210)
- [ProfitLossReport.php](file://app/Traits/ProfitLossReport.php)

## Trial Balance Report
The trial balance report serves as a fundamental accounting tool for verifying the mathematical accuracy of the ledger. In ERPGo SaaS, the trial balance is generated by the `trialBalanceSummary` method in the DoubleEntryReportController, which retrieves all account types from the ChartOfAccountType model regardless of their category.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "DoubleEntryReportController"
participant Trait as "TrialBalanceReport"
participant Model as "AddTransactionLine"
User->>Controller : Request Trial Balance
Controller->>Controller : Validate Permissions
Controller->>Controller : Set Date Range
Controller->>Trait : Get All Account Types
Trait->>Trait : Process Each Account Type
Trait->>Trait : Get Parent Account Transactions
Trait->>Trait : Get Sub Account Transactions
Trait->>Model : Query Transaction Lines
Model-->>Trait : Return Aggregated Data
Trait->>Trait : Calculate Debit/Credit Balances
Trait->>Trait : Format Account Data
Trait->>Controller : Return Organized Data
Controller->>User : Render Trial Balance View
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L230-L260)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)

The trial balance report includes all accounts in the chart of accounts, organized by their type. For each account, the system displays the total debit and credit amounts. The fundamental principle of double-entry accounting is maintained: the sum of all debit balances should equal the sum of all credit balances.

The report processing involves several key steps:
1. Retrieve all account types for the current user
2. For each account type, process parent accounts and their sub-accounts
3. Calculate the total debit and credit amounts for each account
4. Format the data for display with proper indentation to show the hierarchical relationship
5. Include grand totals at the bottom of the report

The system handles cases where parent accounts have no direct transactions but contain sub-accounts with activity. In such cases, the parent account is still included in the report with zero balances to maintain the structural integrity of the chart of accounts.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L230-L260)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)

## Receivables and Payables Reports
ERPGo SaaS provides specialized reports for tracking accounts receivable and accounts payable, which are critical for managing cash flow and vendor relationships.

### Receivables Report
The receivables report tracks money owed to the organization by its customers. It is generated by the `ReceivablesReport` method in the DoubleEntryReportController, which retrieves customer data and outstanding invoices.

```mermaid
flowchart TD
Start([Receivables Report Request]) --> GetCustomers["Get All Customers"]
GetCustomers --> GetReceivableCustomers["Get Receivable Customers<br>(Customers with Outstanding Invoices)"]
GetReceivableCustomers --> GetSummaries["Get Receivable Summaries<br>(Total by Customer)"]
GetSummaries --> GetDetails["Get Receivable Details<br>(Individual Invoice Level)"]
GetDetails --> GetAgingData["Get Aging Summaries and Details"]
GetAgingData --> OrganizeAging["Organize Aging Data:<br>Current, 1-15, 16-30, 31-45, >45 Days"]
OrganizeAging --> FormatData["Format Data for View"]
FormatData --> RenderView["Render Receivable Report View"]
RenderView --> End([Report Displayed])
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L330-L360)

The receivables report includes aging analysis, which categorizes outstanding balances based on how long they have been overdue. This helps identify potential collection issues and manage credit risk. The aging periods are:
- Current (not yet due)
- 1-15 days past due
- 16-30 days past due
- 31-45 days past due
- More than 45 days past due

### Payables Report
The payables report tracks money the organization owes to its vendors. It is generated by the `PayablesReport` method in the DoubleEntryReportController, which retrieves vendor data and outstanding bills.

```mermaid
flowchart TD
Start([Payables Report Request]) --> GetVendors["Get All Vendors"]
GetVendors --> GetPayableVendors["Get Payable Vendors<br>(Vendors with Outstanding Bills)"]
GetPayableVendors --> GetSummaries["Get Payable Summaries<br>(Total by Vendor)"]
GetPayableSummaries --> GetDetails["Get Payable Details<br>(Individual Bill Level)"]
GetDetails --> GetAgingData["Get Payable Aging Summaries and Details"]
GetAgingData --> OrganizeAging["Organize Aging Data:<br>Current, 1-15, 16-30, 31-45, >45 Days"]
OrganizeAging --> FormatData["Format Data for View"]
FormatData --> RenderView["Render Payable Report View"]
RenderView --> End([Report Displayed])
```

**Diagram sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L370-L400)
- [PayablesReport.php](file://app/Traits/PayablesReport.php)

The payables report also includes detailed aging analysis, helping organizations manage their payment schedules and take advantage of early payment discounts when available. The system calculates the balance due for each bill by subtracting payments and debit notes from the original amount.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php#L330-L400)
- [PayablesReport.php](file://app/Traits/PayablesReport.php)

## Data Export and Output Formatting
ERPGo SaaS provides export functionality for all financial reports, allowing users to download data in Excel format for further analysis or sharing. The export classes implement Laravel Excel's interfaces to generate properly formatted spreadsheets.

### Balance Sheet Export
The BalanceSheetExport class formats the balance sheet data for Excel output. It organizes accounts under Assets, Liabilities, and Equity sections, with proper indentation to show the hierarchical structure. The export includes:

```mermaid
classDiagram
class BalanceSheetExport {
+data
+companyName
+startDate
+endDate
+__construct()
+map()
+startCell()
+columnWidths()
+styles()
+array()
+registerEvents()
+headings()
}
BalanceSheetExport ..|> FromArray
BalanceSheetExport ..|> WithEvents
BalanceSheetExport ..|> WithHeadings
BalanceSheetExport ..|> WithStyles
BalanceSheetExport ..|> WithColumnWidths
BalanceSheetExport ..|> WithCustomStartCell
BalanceSheetExport ..|> WithMapping
```

**Diagram sources**
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php)

### Profit and Loss Export
The ProfitLossExport class formats the profit and loss statement for Excel output. It includes special formatting for key financial metrics like Gross Profit and Net Profit/Loss, which are displayed in bold and centered across columns.

### Trial Balance Export
The TrialBalancExport class formats the trial balance report with debit and credit columns. It ensures that the total debits and credits are prominently displayed at the bottom of the report.

### Receivables Export
The ReceivableExport class formats the receivables report to show customer balances, including invoice balances, available credits, and final balances.

The export process follows a consistent pattern across all report types:
1. The controller method calls the export class with the formatted report data
2. The export class constructor processes the data and organizes it for spreadsheet output
3. Laravel Excel handles the actual file generation
4. The browser downloads the generated Excel file

All export classes include header information with the company name, report title, and date range. They also apply consistent styling with bold headers and proper column widths for readability.

**Section sources**
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php)
- [ProfitLossExport.php](file://app/Exports/ProfitLossExport.php)
- [TrialBalancExport.php](file://app/Exports/TrialBalancExport.php)
- [ReceivableExport.php](file://app/Exports/ReceivableExport.php)

## Accounting Principles and Data Accuracy
ERPGo SaaS follows standard double-entry accounting principles to ensure data accuracy and integrity. Every financial transaction affects at least two accounts, with equal debits and credits, maintaining the fundamental accounting equation.

The system maintains accuracy through several mechanisms:

1. **Chart of Accounts Structure**: The ChartOfAccount model defines a hierarchical structure with types, sub-types, and parent-child relationships. This ensures consistent categorization of financial data.

```mermaid
classDiagram
class ChartOfAccount {
+name
+code
+type
+sub_type
+parent
+is_enabled
+description
+created_by
+types()
+accounts()
+balance()
+subType()
+parentAccount()
}
ChartOfAccount --> ChartOfAccountType : "belongsTo"
ChartOfAccount --> ChartOfAccountSubType : "belongsTo"
ChartOfAccount --> ChartOfAccountParent : "belongsTo"
ChartOfAccount --> JournalItem : "has many"
```

**Diagram sources**
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)

2. **Transaction Validation**: All financial transactions are recorded in the AddTransactionLine model, which captures the account, amount, date, and whether it's a debit or credit.

3. **Automated Calculations**: Account balances are automatically calculated by summing debits and credits, reducing the risk of manual errors.

4. **Reconciliation Features**: The trial balance report serves as a built-in reconciliation tool, verifying that total debits equal total credits across the entire ledger.

5. **Audit Trail**: The system maintains a record of all financial transactions, allowing for easy tracing and verification of entries.

The balance method in the ChartOfAccount model demonstrates the system's approach to calculating account balances:

```php
public function balance()
{
    $journalItem         = JournalItem::select(\DB::raw('sum(credit) as totalCredit'),
        \DB::raw('sum(debit) as totalDebit'),
        \DB::raw('sum(credit) - sum(debit) as netAmount'))->where('account', $this->id);
    $journalItem         = $journalItem->first();
    $data['totalCredit'] = $journalItem->totalCredit;
    $data['totalDebit']  = $journalItem->totalDebit;
    $data['netAmount']   = $journalItem->netAmount;

    return $data;
}
```

This method ensures that account balances are always up-to-date and accurate by querying the actual transaction data rather than relying on stored balance values.

**Section sources**
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)

## Filter Options and Report Customization
ERPGo SaaS provides flexible filtering options for financial reports, allowing users to customize the data they view. The primary filter options include:

### Date Range Filtering
All financial reports support custom date ranges, which can be specified through request parameters. If no date range is provided, the system applies intelligent defaults:
- Balance Sheet and Profit & Loss: Current year (January 1 to current date)
- Trial Balance: Current year to date
- Receivables and Payables: Current year to date

The date filtering is implemented consistently across all report methods:

```php
if (!empty($request->start_date) && !empty($request->end_date)) {
    $start = $request->start_date;
    $end = $request->end_date;
} else {
    $start = date('Y-01-01');
    $end = date('Y-m-d');
}
```

### Account Type Filtering
Reports are automatically filtered by relevant account types:
- Balance Sheet: Assets, Liabilities, Equity
- Profit & Loss: Income, Expenses, Costs of Goods Sold
- Trial Balance: All account types

### Organizational Unit Filtering
The system filters data by the current user's organization using the creatorId() method, ensuring data isolation between different organizations in the SaaS environment.

```php
where('created_by', \Auth::user()->creatorId())
```

### View Format Options
The balance sheet and profit & loss reports support different viewing formats:
- Vertical: Traditional top-to-bottom layout
- Horizontal: Side-by-side layout for easier comparison

The view type is determined by the getReportView method, which validates the input and falls back to a default if necessary.

These filtering options can be combined to create highly specific reports. For example, a user could generate a profit and loss statement for the previous quarter, focusing only on marketing expenses.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)

## Common Issues and Reconciliation
While ERPGo SaaS is designed for accuracy, users may encounter certain issues when generating financial reports. Understanding these common issues and their resolution methods is essential for maintaining data integrity.

### Data Discrepancies
Common causes of data discrepancies include:
- Transactions recorded with incorrect dates
- Accounts classified under wrong types or sub-types
- Manual journal entries that don't balance
- Duplicate transactions

The trial balance report is the primary tool for identifying discrepancies. If the total debits do not equal total credits, there is an error in the accounting records that needs to be investigated.

### Reconciliation Procedures
The system supports several reconciliation procedures:

1. **Bank Reconciliation**: Compare the cash account balance in the system with the actual bank statement. Identify and resolve differences such as outstanding checks or deposits in transit.

2. **Accounts Receivable Reconciliation**: Verify that the total accounts receivable balance matches the sum of all outstanding invoices.

3. **Accounts Payable Reconciliation**: Ensure that the total accounts payable balance matches the sum of all outstanding bills.

4. **Intercompany Reconciliation**: For organizations with multiple entities, ensure that intercompany transactions are properly recorded and eliminated in consolidated reports.

The aging reports for receivables and payables are particularly useful for reconciliation, as they provide detailed breakdowns of outstanding balances by customer or vendor.

### Troubleshooting Steps
When encountering report issues, users should follow these steps:

1. Verify the date range is correct
2. Check that all relevant transactions have been recorded
3. Confirm that accounts are properly classified
4. Review the trial balance for mathematical accuracy
5. Use the detailed reports (receivables, payables) to identify specific problematic transactions
6. Consult the audit trail for recent changes

The system's hierarchical reporting structure allows users to drill down from summary reports to detailed transaction lists, facilitating efficient troubleshooting.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)
- [PayablesReport.php](file://app/Traits/PayablesReport.php)
- [SalesReceivable.php](file://app/Traits/SalesReceivable.php)

## Performance Optimization
Generating financial reports with large transaction volumes can be resource-intensive. ERPGo SaaS includes several performance optimization techniques to ensure reports are generated efficiently.

### Database Query Optimization
The system uses Laravel's query builder with appropriate joins and indexing to minimize database load. Key optimization strategies include:

- **Selective Field Retrieval**: Only retrieving necessary fields rather than using SELECT *
- **Proper Indexing**: The AddTransactionLine table is indexed on key columns like account_id, date, and created_by
- **Grouping and Aggregation**: Using SQL GROUP BY and aggregate functions (SUM) to reduce the amount of data transferred from the database
- **Eager Loading**: Minimizing N+1 query problems by loading related data efficiently

### Caching Strategies
While not explicitly implemented in the provided code, the system architecture allows for easy implementation of caching:

- **Report Caching**: Store frequently accessed reports for a short duration
- **Balance Caching**: Cache account balances that don't change frequently
- **Metadata Caching**: Cache chart of accounts structure and account type information

### Memory Management
The export functionality includes buffer management to prevent memory issues:

```php
// buffer active then clean it
if (ob_get_level() > 0) {
    ob_end_clean();
}
```

This ensures that output buffering doesn't consume excessive memory during file generation.

### Pagination and Data Limits
For reports with extremely large datasets, consider implementing:
- Pagination for web views
- Data limits with warnings when approaching performance thresholds
- Asynchronous report generation for very large datasets

### Indexing Recommendations
To optimize performance, ensure the following database indexes exist:
- AddTransactionLine: index on (account_id, date, created_by)
- ChartOfAccount: index on (type, sub_type, parent, created_by)
- JournalItem: index on (account, date, created_by)

These optimization techniques ensure that financial reports remain responsive even as the volume of financial data grows over time.

**Section sources**
- [DoubleEntryReportController.php](file://app/Http/Controllers/DoubleEntryReportController.php)
- [BalanceSheetReport.php](file://app/Traits/BalanceSheetReport.php)
- [ProfitLossReport.php](file://app/Traits/ProfitLossReport.php)
- [TrialBalanceReport.php](file://app/Traits/TrialBalanceReport.php)