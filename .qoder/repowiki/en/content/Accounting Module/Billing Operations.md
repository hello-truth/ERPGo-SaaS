# Billing Operations

<cite>
**Referenced Files in This Document**   
- [Bill.php](file://app/Models/Bill.php)
- [BillProduct.php](file://app/Models/BillProduct.php)
- [BillPayment.php](file://app/Models/BillPayment.php)
- [Vender.php](file://app/Models/Vender.php)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)
- [Tax.php](file://app/Models/Tax.php)
- [BillController.php](file://app/Http/Controllers/BillController.php)
- [create.blade.php](file://resources/views/bill/create.blade.php)
- [view.blade.php](file://resources/views/bill/view.blade.php)
- [payment.blade.php](file://resources/views/bill/payment.blade.php)
- [template1.blade.php](file://resources/views/bill/templates/template1.blade.php)
- [template10.blade.php](file://resources/views/bill/templates/template10.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Vendor Bill Creation Process](#vendor-bill-creation-process)
3. [Bill Approval Workflow](#bill-approval-workflow)
4. [Bill Payment Processing](#bill-payment-processing)
5. [Bill Status Lifecycle](#bill-status-lifecycle)
6. [Bill Templates](#bill-templates)
7. [Recurring Bill Functionality](#recurring-bill-functionality)
8. [Integration with Inventory Management](#integration-with-inventory-management)
9. [Multi-Currency and Tax Configuration](#multi-currency-and-tax-configuration)
10. [Chart of Accounts Integration](#chart-of-accounts-integration)
11. [Common Use Cases](#common-use-cases)

## Introduction
The Billing Operations module in ERPGo SaaS provides a comprehensive system for managing vendor bills, from creation to payment and reconciliation. This document details the complete workflow, including vendor selection, product and tax calculation, approval processes, payment methods, status tracking, template customization, recurring bills, and system integrations. The system supports multi-currency transactions, complex tax configurations, and seamless integration with accounting and inventory modules to ensure accurate financial reporting and operational efficiency.

## Vendor Bill Creation Process
The vendor bill creation process in ERPGo SaaS begins with vendor selection from the system's vendor database. Users can create a new bill by navigating to the bill creation interface where they select a vendor from the dropdown list populated with existing vendors. The system automatically displays the vendor's billing and shipping information, which can be customized for each transaction.

Bill products are added through a dynamic interface that allows users to select items from the product and service catalog. For each product, users specify the quantity, price, discount, and applicable taxes. The system supports multiple tax rates per item, which are calculated automatically based on the configured tax rules. The tax calculation engine computes the total tax amount by applying the specified tax rates to the product price after quantity adjustment and before discount application.

Supporting documents can be attached to bills through the document management system, allowing users to upload invoices, receipts, or other relevant files directly to the bill record. These attachments are stored securely and can be accessed throughout the bill's lifecycle. The system also supports custom fields that can be configured for specific bill types, allowing organizations to capture additional information relevant to their business processes.

**Section sources**
- [BillController.php](file://app/Http/Controllers/BillController.php#L130-L224)
- [create.blade.php](file://resources/views/bill/create.blade.php#L0-L725)
- [Bill.php](file://app/Models/Bill.php#L80-L130)

## Bill Approval Workflow
The bill approval workflow in ERPGo SaaS supports multi-level approval processes that can be configured according to organizational requirements. When a bill is created, it enters a "Draft" status and can be edited by authorized users. Once the bill details are finalized, users can submit the bill for approval, which changes its status to "Sent" and triggers the approval workflow.

The approval process can involve multiple approvers based on predefined rules such as bill amount thresholds, vendor categories, or departmental requirements. Each approver in the chain receives notifications and can access the bill details through the system interface. Approvers can either approve the bill, request modifications, or reject it with comments. The system maintains a complete audit trail of all approval actions, including timestamps and user information.

For bills requiring multiple approvals, the system follows a sequential or parallel approval pattern based on configuration. In sequential mode, each approver must approve before the next one is notified. In parallel mode, all approvers are notified simultaneously, and the bill is approved when all required approvals are obtained. The system also supports conditional approval rules, such as requiring additional approvals for bills exceeding certain amounts or involving specific vendors.

**Section sources**
- [Bill.php](file://app/Models/Bill.php#L15-L22)
- [view.blade.php](file://resources/views/bill/view.blade.php#L17-L100)
- [BillController.php](file://app/Http/Controllers/BillController.php#L470-L500)

## Bill Payment Processing
Bill payment processing in ERPGo SaaS supports multiple payment methods and integrates with bank accounts for seamless transaction management. Users can process payments through the payment interface, which allows them to select the payment date, amount, bank account, reference number, and description. The system validates that the payment amount does not exceed the bill's due amount and ensures that the selected bank account is properly configured in the chart of accounts.

Multiple payment methods are supported, including bank transfers, checks, and electronic payments. When a payment is recorded, the system automatically updates the bill's status based on the payment amount. If the payment equals the total bill amount, the status changes to "Paid." If the payment is partial, the status changes to "Partially Paid," and the remaining balance is tracked for future payments.

The integration with bank accounts ensures proper accounting entries are created when payments are processed. The system debits the appropriate bank account and credits the accounts payable account in the general ledger. Payment receipts can be attached to the payment record, and the system manages storage limits and file validation to ensure document integrity. The payment history is fully auditable, with all transactions linked to the original bill and accessible through the payment summary interface.

```mermaid
flowchart TD
A[Create Payment] --> B{Validate Amount}
B --> |Valid| C[Select Payment Method]
B --> |Invalid| D[Show Error]
C --> E[Select Bank Account]
E --> F{Account Linked to Chart of Accounts?}
F --> |Yes| G[Process Payment]
F --> |No| H[Show Connection Error]
G --> I[Update Bill Status]
I --> J{Payment = Total?}
J --> |Yes| K[Status: Paid]
J --> |No| L[Status: Partially Paid]
K --> M[Create Accounting Entries]
L --> M
M --> N[Attach Receipt]
N --> O[Complete Payment]
```

**Diagram sources**
- [BillPayment.php](file://app/Models/BillPayment.php#L0-L23)
- [payment.blade.php](file://resources/views/bill/payment.blade.php#L0-L51)
- [BillController.php](file://app/Http/Controllers/BillController.php#L502-L590)

**Section sources**
- [BillPayment.php](file://app/Models/BillPayment.php#L0-L23)
- [payment.blade.php](file://resources/views/bill/payment.blade.php#L0-L51)
- [BillController.php](file://app/Http/Controllers/BillController.php#L502-L590)

## Bill Status Lifecycle
The bill status lifecycle in ERPGo SaaS consists of five distinct states: Draft, Approved, Partially Paid, Paid, and Overdue. Each status represents a specific stage in the bill's processing journey and determines the available actions and visibility within the system.

When a bill is first created, it enters the "Draft" status, allowing users to edit all details. Once the bill is finalized and sent to the vendor or approval workflow, it transitions to "Approved" status, at which point most fields become read-only to maintain data integrity. As payments are applied, the bill status updates accordingly: "Partially Paid" when partial payments have been made, and "Paid" when the full amount has been settled.

The system automatically identifies overdue bills by comparing the current date with the bill's due date. Bills with unpaid balances that have passed their due date are flagged as "Overdue" and trigger notifications to relevant stakeholders. The status lifecycle is fully integrated with reporting functions, enabling users to filter and analyze bills based on their current status for financial planning and cash flow management.

Payments are reconciled against bills through the payment application process, which creates a direct link between payment transactions and bill records. The system maintains a running balance for each bill, automatically calculating the remaining amount due after each payment. This reconciliation process ensures accurate financial reporting and prevents double payments or payment discrepancies.

**Section sources**
- [Bill.php](file://app/Models/Bill.php#L15-L22)
- [view.blade.php](file://resources/views/bill/view.blade.php#L100-L150)
- [BillController.php](file://app/Http/Controllers/BillController.php#L550-L590)

## Bill Templates
ERPGo SaaS provides extensive bill template functionality with 10 different design options that can be customized to match organizational branding and requirements. The templates vary in layout, color schemes, and information presentation, allowing businesses to select the format that best suits their needs. Each template maintains consistent branding elements such as company logo, colors, and fonts while offering different structural approaches to information display.

Customization capabilities include color selection, logo placement, font styling, and content arrangement. Users can configure the template to display or hide specific sections such as shipping information, custom fields, or QR codes. The system supports both left-to-right and right-to-left text direction, making it suitable for international use. Template settings are stored in the system configuration and can be applied globally or on a per-bill basis.

The template system integrates with the bill data model to dynamically populate all relevant information, including vendor details, product lists, tax calculations, and payment summaries. Advanced templates support conditional content display, such as showing different footer notes based on bill status or amount. The templates are designed to be printer-friendly and optimized for both digital sharing and physical printing.

```mermaid
classDiagram
class BillTemplate {
+string templateName
+string colorScheme
+string logoPath
+boolean showShipping
+boolean showCustomFields
+boolean showQRCode
+string direction
+render(Bill bill) HTML
}
class Template1 {
+render(Bill bill) HTML
}
class Template10 {
+render(Bill bill) HTML
}
BillTemplate <|-- Template1
BillTemplate <|-- Template10
Bill "1" -- "1..10" BillTemplate : supports
```

**Diagram sources**
- [template1.blade.php](file://resources/views/bill/templates/template1.blade.php#L0-L405)
- [template10.blade.php](file://resources/views/bill/templates/template10.blade.php#L0-L405)
- [Bill.php](file://app/Models/Bill.php#L0-L148)

**Section sources**
- [template1.blade.php](file://resources/views/bill/templates/template1.blade.php#L0-L405)
- [template10.blade.php](file://resources/views/bill/templates/template10.blade.php#L0-L405)
- [Bill.php](file://app/Models/Bill.php#L0-L148)

## Recurring Bill Functionality
The recurring bill functionality in ERPGo SaaS enables automated creation of regular vendor expenses, reducing manual data entry and ensuring timely payment of recurring obligations. Users can configure recurring bills for expenses such as rent, utilities, subscriptions, and service contracts by setting up a template with the vendor, products, amounts, and schedule.

The system supports various recurrence patterns including daily, weekly, monthly, quarterly, and annual cycles, with options for specific days of the week or month. Advanced scheduling options allow for complex patterns such as "every second Tuesday" or "last business day of the month." Users can set start and end dates for the recurring series, or configure indefinite recurrence with manual termination.

When the scheduled date arrives, the system automatically generates a new bill based on the template, assigns a unique bill number, and sets the appropriate dates. The generated bill enters the normal approval and payment workflow, ensuring proper controls are maintained. The system maintains a history of all generated bills and provides forecasting reports that project future recurring expenses based on active schedules.

Notifications can be configured to alert users before a recurring bill is generated, allowing for adjustments if needed. The system also supports variable amounts for recurring bills, such as utility bills with usage-based charges, by allowing manual adjustment of the generated amount while maintaining the core template details.

**Section sources**
- [Bill.php](file://app/Models/Bill.php#L0-L148)
- [BillController.php](file://app/Http/Controllers/BillController.php#L0-L1421)
- [Vender.php](file://app/Models/Vender.php#L0-L260)

## Integration with Inventory Management
The integration between billing and inventory management in ERPGo SaaS ensures accurate stock level updates when bills include product purchases. When a bill contains inventory items, the system automatically adjusts the stock quantities based on the quantities specified in the bill. This real-time inventory update occurs when the bill is saved or approved, depending on organizational configuration.

The integration maintains a complete audit trail of inventory changes, linking each stock adjustment to the corresponding bill for traceability. The system supports both physical and virtual inventory tracking, allowing businesses to manage stock levels across multiple locations. When products are received against a bill, warehouse staff can confirm receipt quantities, and the system reconciles these with the billed quantities, flagging any discrepancies.

Product cost information is updated based on bill prices, enabling accurate cost of goods sold calculations and inventory valuation. The system supports various inventory costing methods including FIFO (First In, First Out), LIFO (Last In, First Out), and weighted average cost. These costing methods are applied consistently across financial reports and inventory valuations.

The integration also supports drop-ship scenarios where products are shipped directly from vendors to customers without passing through the company's warehouse. In such cases, the system records the inventory transaction while maintaining the appropriate accounting entries for revenue and cost recognition.

**Section sources**
- [BillController.php](file://app/Http/Controllers/BillController.php#L185-L205)
- [BillProduct.php](file://app/Models/BillProduct.php#L0-L28)
- [StockReport.php](file://app/Models/StockReport.php#L0-L1)

## Multi-Currency and Tax Configuration
ERPGo SaaS supports multi-currency operations, allowing businesses to create bills in different currencies and automatically handle currency conversion. The system maintains exchange rate tables that can be updated manually or integrated with external financial data providers. When a bill is created in a foreign currency, the system displays the equivalent amount in the base currency for accounting purposes while preserving the original transaction currency.

Tax configuration is highly flexible, supporting multiple tax jurisdictions, compound taxes, and tax exemptions. Users can define tax rates and rules based on product categories, customer locations, or transaction types. The system supports both inclusive and exclusive tax calculations and can handle complex tax scenarios such as value-added tax (VAT), goods and services tax (GST), and sales tax.

The tax engine applies the appropriate tax rules based on the vendor's location, product type, and transaction details. Tax calculations are performed in real-time as bill items are added or modified, with detailed breakdowns showing individual tax components. The system generates tax reports that summarize tax collections by jurisdiction and period, facilitating compliance with tax filing requirements.

Currency and tax settings are stored in the system configuration and can be customized for different business units or legal entities within the same organization. The system ensures that all financial reports reflect accurate currency conversions and tax calculations, maintaining data integrity across the entire financial management process.

**Section sources**
- [Vender.php](file://app/Models/Vender.php#L100-L130)
- [Tax.php](file://app/Models/Tax.php#L0-L12)
- [Bill.php](file://app/Models/Bill.php#L80-L130)

## Chart of Accounts Integration
The integration with the Chart of Accounts system ensures proper accounting entries are created for all bill transactions. When a bill is created or approved, the system automatically generates journal entries that debit the appropriate expense accounts and credit the accounts payable account. Each bill product is linked to a specific chart of account, allowing for detailed expense tracking and financial reporting.

The system supports multi-dimensional accounting by allowing users to assign cost centers, departments, or projects to bill items, enabling detailed cost allocation and profitability analysis. When payments are processed, the system creates additional journal entries that debit accounts payable and credit the selected bank account, maintaining the integrity of the double-entry accounting system.

Account reconciliation is facilitated through the integration, allowing users to match bill payments with bank statement entries. The system provides aging reports that categorize accounts payable by due date, helping organizations manage cash flow and take advantage of early payment discounts. Financial statements such as the balance sheet and income statement reflect the current status of accounts payable based on bill data.

The chart of accounts integration also supports budget vs. actual analysis by comparing planned expenditures with actual bill amounts. This functionality helps organizations monitor spending against budgets and identify potential cost overruns. The system maintains a complete audit trail of all accounting entries, ensuring transparency and compliance with financial regulations.

```mermaid
sequenceDiagram
participant User as "User"
participant Bill as "Bill System"
participant Chart as "Chart of Accounts"
participant Journal as "Journal Entries"
User->>Bill : Create Bill with Products
Bill->>Chart : Validate Account Codes
Chart-->>Bill : Confirm Valid Accounts
Bill->>Journal : Create Debit Entries
Journal->>Chart : Post to Expense Accounts
Bill->>Journal : Create Credit Entry
Journal->>Chart : Post to Accounts Payable
Bill-->>User : Confirm Journal Entries Created
```

**Diagram sources**
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L0-L52)
- [Bill.php](file://app/Models/Bill.php#L80-L130)
- [BillController.php](file://app/Http/Controllers/BillController.php#L250-L300)

**Section sources**
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L0-L52)
- [Bill.php](file://app/Models/Bill.php#L80-L130)
- [BillController.php](file://app/Http/Controllers/BillController.php#L250-L300)

## Common Use Cases
### Creating a Vendor Bill
To create a vendor bill, users navigate to the bill creation interface and select a vendor from the dropdown list. They then add products or services from the catalog, specifying quantities, prices, and any applicable discounts. The system automatically calculates taxes based on the configured tax rules and displays the total amount. Users can attach supporting documents and enter custom field information before saving the bill. The bill is initially saved in "Draft" status, allowing for further edits before submission.

### Processing Bill Payments
When processing bill payments, users access the payment interface from the bill details page. They select the payment date, amount (up to the outstanding balance), bank account, and payment method. The system validates that the selected bank account is linked to a chart of account before allowing the transaction. Users can attach payment receipts, and upon submission, the system updates the bill status and creates the corresponding accounting entries. Multiple partial payments can be applied to a single bill until it is fully paid.

### Handling Bill Disputes
For bill disputes, users can apply debit notes to adjust the bill amount without deleting the original transaction. This maintains an audit trail of the dispute resolution process. Users can create a debit note with a description of the issue and the adjustment amount, which is then applied to the bill, reducing the payable amount. The system tracks both the original bill amount and the adjusted balance, providing transparency in financial reporting.

### Managing Recurring Bills
To manage recurring bills, users create a bill template with all the standard details and configure the recurrence pattern. The system automatically generates new bills according to the schedule, which appear in the bill list for review and approval. Users can modify individual instances if needed, such as adjusting quantities or prices, while maintaining the overall recurrence pattern. The system provides a calendar view of upcoming recurring bills, helping organizations plan cash flow and ensure timely payments.

**Section sources**
- [BillController.php](file://app/Http/Controllers/BillController.php#L130-L590)
- [view.blade.php](file://resources/views/bill/view.blade.php#L0-L648)
- [payment.blade.php](file://resources/views/bill/payment.blade.php#L0-L51)