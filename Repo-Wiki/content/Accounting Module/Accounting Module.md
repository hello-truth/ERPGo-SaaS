# Accounting Module

<cite>
**Referenced Files in This Document**   
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)
- [JournalEntry.php](file://app/Models/JournalEntry.php)
- [InvoiceExport.php](file://app/Exports/InvoiceExport.php)
- [BillExport.php](file://app/Exports/BillExport.php)
- [ProfitLossExport.php](file://app/Exports/ProfitLossExport.php)
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php)
</cite>

## Table of Contents
1. [Invoicing System](#invoicing-system)
2. [Vendor Billing Operations](#vendor-billing-operations)
3. [Revenue and Expense Tracking](#revenue-and-expense-tracking)
4. [Financial Reporting](#financial-reporting)
5. [Double-Entry Accounting System](#double-entry-accounting-system)
6. [Common Accounting Workflows](#common-accounting-workflows)
7. [Tax Calculation and Multi-Currency Support](#tax-calculation-and-multi-currency-support)

## Invoicing System

The invoicing system in ERPGo SaaS provides comprehensive functionality for managing customer invoices throughout their lifecycle. The system supports invoice creation, status tracking, and payment processing through the Invoice model and related components.

Invoice statuses are defined as Draft, Sent, Unpaid, Partially Paid, and Paid, allowing for clear tracking of invoice progression. The system calculates invoice totals by computing subtotals from invoice items, applying discounts, and adding tax amounts. The getSubTotal() method calculates the base amount from all invoice items, while getTotalTax() computes tax based on configured tax rates applied to each item. The getTotalDiscount() method aggregates all discounts applied to items.

Payment processing is handled through the payments relationship, which links to InvoicePayment records. The getDue() method calculates outstanding amounts by subtracting payments from the total invoice amount, while considering credit notes. The system also supports bank transfers through the bankPayments relationship, which tracks transfers that haven't been approved.

Invoice status management is facilitated through the change_status static method, which allows updating an invoice's status. The system integrates with customer records through the customer relationship and categorizes invoices using ProductServiceCategory.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)

## Vendor Billing Operations

The vendor billing system manages accounts payable through the Bill model, which handles vendor bills with bill products, payments, and status management. Similar to the invoicing system, bills have statuses including Draft, Sent, Unpaid, Partially Paid, and Paid, providing clear visibility into payment obligations.

The Bill model supports multiple vendor types through separate relationships: customer for customer vendors, employee for employee vendors, and vender for standard vendors. This flexible design accommodates different types of payees within the organization.

Bill calculations follow a similar pattern to invoices, with getSubTotal() calculating the base amount from bill products, getTotalTax() computing applicable taxes, and getTotalDiscount() aggregating discounts. The getTotal() method combines these components to determine the final bill amount.

Payment tracking is implemented through the payments relationship with BillPayment records. The getDue() method calculates outstanding amounts by subtracting payments from the total bill amount, while accounting for debit notes. The system supports category classification through the category relationship with ProductServiceCategory.

**Section sources**
- [Bill.php](file://app/Models/Bill.php#L1-L149)

## Revenue and Expense Tracking

Revenue and expense tracking in ERPGo SaaS is implemented through a structured categorization system that enables detailed financial analysis and reporting. The system uses ProductServiceCategory to classify financial transactions into appropriate categories, with specific types designated for income and expenses.

Revenue tracking is integrated with the invoice system, where each invoice is associated with a category_id that links to ProductServiceCategory with type 'income'. The system calculates revenue through invoice totals, which include item prices, applied discounts, and taxes. Credit notes are properly accounted for in revenue calculations through the invoiceTotalCreditNote and invoiceTotalCustomerCreditNote methods.

Expense tracking is similarly integrated with the bill system, where bills are categorized using ProductServiceCategory with type 'expense'. The system captures detailed expense information through bill products and applies appropriate tax calculations. Debit notes are accounted for in expense calculations through the billTotalDebitNote and billTotalCustomerDebitNote methods.

The system provides export functionality for both invoices and bills through InvoiceExport and BillExport classes, which format data for external analysis and reporting. These exports include formatted invoice and bill numbers, customer/vendor information, dates, categories, and status information.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [InvoiceExport.php](file://app/Exports/InvoiceExport.php#L1-L48)
- [BillExport.php](file://app/Exports/BillExport.php#L1-L44)

## Financial Reporting

The financial reporting system in ERPGo SaaS provides comprehensive reporting capabilities including profit and loss statements, balance sheets, and trial balances. These reports are implemented as export classes that format financial data for analysis and presentation.

The ProfitLossExport class generates profit and loss statements by organizing financial data into income, costs of goods sold, and expenses categories. The report calculates gross profit as total income minus costs of goods sold, and net profit/loss as gross profit minus total expenses. The export formats data with proper indentation to show account hierarchies and applies bold formatting to subtotal and total rows for clarity.

The BalanceSheetExport class generates balance sheets that present assets, liabilities, and equity. The report follows standard accounting format with assets on one side and liabilities and equity on the other, ensuring that total assets equal total liabilities plus equity. The export handles account hierarchies through indentation and properly formats subtotals for each category.

Both report classes implement Excel export functionality with custom formatting, including column widths, cell styling, and merged headers. They include company information, date ranges, and print timestamps in the report headers. The reports are designed to be printed or exported to Excel for further analysis.

**Section sources**
- [ProfitLossExport.php](file://app/Exports/ProfitLossExport.php#L1-L286)
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php#L1-L269)

## Double-Entry Accounting System

The double-entry accounting system in ERPGo SaaS is implemented through the ChartOfAccount and JournalEntry models, providing a complete general ledger system. This system follows the fundamental accounting principle that every transaction affects at least two accounts, with total debits equaling total credits.

The ChartOfAccount model represents the chart of accounts, which is the foundation of the accounting system. Each account has attributes including name, code, type, sub_type, parent, and description. The model establishes relationships with account types through the types relationship and with journal items through the accounts relationship. The balance method calculates account balances by summing credits and debits from related journal items.

The JournalEntry model represents journal entries in the general ledger. Each entry has a date, reference number, description, and is linked to a journal_id. The entries contain multiple journal items through the accounts relationship, with each item posting to a specific account with debit and credit amounts. The totalCredit and totalDebit methods calculate the totals for each entry, ensuring that debits equal credits.

The system supports account hierarchies through the parent relationship, allowing for parent accounts that consolidate sub-accounts. This enables detailed tracking at the sub-account level while providing summarized views at higher levels. The subType relationship connects accounts to their sub-type classifications.

**Section sources**
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L1-L53)
- [JournalEntry.php](file://app/Models/JournalEntry.php#L1-L47)

## Common Accounting Workflows

The ERPGo SaaS accounting module supports several common accounting workflows that streamline financial operations. These workflows are implemented through the integrated models and methods that handle typical accounting processes.

Creating an invoice involves instantiating an Invoice model with required fields including customer_id, issue_date, due_date, and category_id. Invoice items are added through the items relationship, with each item specifying product details, price, quantity, and applicable taxes. The system automatically calculates totals, taxes, and discounts based on the provided data.

Recording a payment follows a similar pattern, with payments linked to specific invoices through the payments relationship. When a payment is recorded, the system updates the invoice status based on the payment amount relative to the invoice total. Partial payments maintain the invoice in a "Partially Paid" status, while full payments update it to "Paid".

Generating financial reports is accomplished through the export classes, which compile data from multiple sources and format it for presentation. The ProfitLossExport and BalanceSheetExport classes gather data from the chart of accounts and journal entries, organize it according to accounting principles, and format it with appropriate styling for professional presentation.

These workflows are designed to be intuitive and efficient, reducing manual data entry and minimizing errors through automated calculations and validations. The system ensures data integrity by maintaining proper relationships between entities and enforcing accounting rules such as balanced journal entries.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L1-L53)
- [JournalEntry.php](file://app/Models/JournalEntry.php#L1-L47)
- [ProfitLossExport.php](file://app/Exports/ProfitLossExport.php#L1-L286)
- [BalanceSheetExport.php](file://app/Exports/BalanceSheetExport.php#L1-L269)

## Tax Calculation and Multi-Currency Support

The accounting module includes robust tax calculation capabilities and supports multi-currency operations. Tax calculation is implemented through integration with the Tax model and utility functions that retrieve tax data.

The tax calculation process begins with tax rates stored in the Tax model, which are retrieved through the Utility::getTaxData() method. When calculating taxes for invoices or bills, the system processes each item's tax field, which may contain multiple tax IDs separated by commas. For each tax ID, the system retrieves the corresponding rate and applies it to the item amount after discounts.

The getTotalTax() methods in both Invoice and Bill models implement this calculation logic, applying tax rates as percentages of the item amount. The system handles multiple taxes per item by summing the individual tax amounts. Tax information is stored at the item level, allowing for detailed tax reporting and compliance.

While the provided code does not explicitly show multi-currency support implementation, the Bill model includes a currency field, indicating that the system is designed to handle transactions in different currencies. This field would be used in conjunction with currency conversion rates and formatting rules to support international operations.

The system's design allows for extension of tax and currency features through the model relationships and calculation methods, providing a foundation for handling complex tax regulations and multi-currency accounting requirements.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L1-L53)