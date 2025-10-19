# Invoicing System

<cite>
**Referenced Files in This Document**   
- [Invoice.php](file://app/Models/Invoice.php)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php)
- [Customer.php](file://app/Models/Customer.php)
- [InvoiceProduct.php](file://app/Models/InvoiceProduct.php)
- [Tax.php](file://app/Models/Tax.php)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php)
- [Template.php](file://app/Models/Template.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php)
- [NepalstePaymnetController.php](file://app/Http/Controllers/NepalstePaymnetController.php)
- [PaiementProController.php](file://app/Http/Controllers/PaiementProController.php)
- [BankAccount.php](file://app/Models/BankAccount.php)
- [customer_invoice.blade.php](file://resources/views/invoice/customer_invoice.blade.php)
- [invoice_report.blade.php](file://resources/views/report/invoice_report.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Invoice Creation Process](#invoice-creation-process)
3. [Invoice Status Lifecycle](#invoice-status-lifecycle)
4. [Payment Processing Workflow](#payment-processing-workflow)
5. [Invoice Templates and Customization](#invoice-templates-and-customization)
6. [Recurring Invoices and Scheduling](#recurring-invoices-and-scheduling)
7. [Invoice Notification System](#invoice-notification-system)
8. [Common Use Cases](#common-use-cases)
9. [Multi-Currency Support and Tax Configuration](#multi-currency-support-and-tax-configuration)
10. [Integration with ChartOfAccount System](#integration-with-chartofaccount-system)

## Introduction
The Invoicing System in ERPGo SaaS is a comprehensive solution for managing financial transactions, customer billing, and payment processing. This document provides a detailed overview of the system's core functionalities, including invoice creation, status management, payment processing, template customization, recurring invoices, and integration with accounting systems. The system supports multiple payment gateways, partial payments, tax calculations, and multi-currency transactions, making it suitable for businesses operating in diverse markets.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)

## Invoice Creation Process
The invoice creation process in ERPGo SaaS begins with customer selection, followed by the addition of products or services, tax calculation, and discount application. The system allows users to create invoices through a structured workflow that ensures accuracy and completeness.

### Customer Selection
When creating a new invoice, users can select a customer from a dropdown list populated with existing customer records. The customer selection triggers the retrieval of billing and shipping information, which is automatically populated in the invoice form. This information includes the customer's name, email, phone number, and address details for both billing and shipping.

### Product and Service Addition
Products and services are added to the invoice through a dedicated interface that allows users to search and select items from the product catalog. Each item includes fields for quantity, unit price, description, and applicable taxes. The system calculates the subtotal for each item based on the quantity and unit price, which is then used in the overall invoice total calculation.

### Tax Calculation
The system supports multiple tax rates that can be applied to individual items or the entire invoice. When a product is added to the invoice, the system retrieves the associated tax rates and calculates the tax amount based on the item's price and quantity. The total tax for the invoice is the sum of all individual tax amounts. The tax calculation takes into account any discounts applied to the items.

### Discount Application
Discounts can be applied at both the item level and the invoice level. Item-level discounts are subtracted from the individual item's price before tax calculation, while invoice-level discounts are applied to the subtotal after all items have been added. The system ensures that discounts are properly accounted for in the final invoice total.

```mermaid
flowchart TD
Start([Start Invoice Creation]) --> SelectCustomer["Select Customer"]
SelectCustomer --> AddProducts["Add Products/Services"]
AddProducts --> CalculateTaxes["Calculate Taxes"]
CalculateTaxes --> ApplyDiscounts["Apply Discounts"]
ApplyDiscounts --> CalculateTotal["Calculate Total Amount"]
CalculateTotal --> ReviewInvoice["Review Invoice Details"]
ReviewInvoice --> SaveInvoice["Save Invoice"]
SaveInvoice --> End([Invoice Created])
```

**Diagram sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)

**Section sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)

## Invoice Status Lifecycle
The invoice status lifecycle in ERPGo SaaS consists of six distinct states: Draft, Sent, Partially Paid, Paid, Overdue, and Cancelled. Each status represents a specific stage in the invoice's journey from creation to final payment or cancellation.

### Status Definitions
- **Draft**: The initial state when an invoice is created but not yet sent to the customer.
- **Sent**: The invoice has been sent to the customer and is awaiting payment.
- **Partially Paid**: The customer has made one or more payments, but the full amount has not been settled.
- **Paid**: The invoice has been fully paid by the customer.
- **Overdue**: The payment due date has passed, and the invoice remains unpaid.
- **Cancelled**: The invoice has been cancelled and will not be processed further.

### Status Transitions
Status transitions are handled automatically by the system based on specific triggers. When an invoice is created, it is assigned the "Draft" status. When the user sends the invoice to the customer, the status changes to "Sent". The system monitors payment activities and updates the status accordingly. When a payment is received, the system checks the remaining balance and updates the status to either "Partially Paid" or "Paid" depending on whether the full amount has been settled.

The system also includes a mechanism to identify overdue invoices. When the due date passes without full payment, the invoice status is automatically updated to "Overdue". This status triggers notifications to both the administrator and the customer, prompting action to resolve the outstanding balance.

```mermaid
stateDiagram-v2
[*] --> Draft
Draft --> Sent : "Send Invoice"
Sent --> PartiallyPaid : "Partial Payment"
Sent --> Paid : "Full Payment"
PartiallyPaid --> Paid : "Final Payment"
Sent --> Overdue : "Due Date Passed"
PartiallyPaid --> Overdue : "Due Date Passed"
Draft --> Cancelled : "Cancel"
Sent --> Cancelled : "Cancel"
PartiallyPaid --> Cancelled : "Cancel"
Overdue --> Cancelled : "Cancel"
Paid --> [*]
Cancelled --> [*]
```

**Diagram sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)

## Payment Processing Workflow
The payment processing workflow in ERPGo SaaS supports multiple payment gateways, including Stripe, PayPal, Midtrans, Xendit, Nepalste, and PaiementPro. The system also supports partial payments, allowing customers to settle invoices in multiple installments.

### Multiple Payment Gateways
The system integrates with various payment gateways to provide flexibility in payment options. Each payment gateway has its own controller that handles the specific API requirements and authentication processes. The supported payment gateways include:
- Stripe
- PayPal
- Midtrans
- Xendit
- Nepalste
- PaiementPro
- CinetPay
- Fedapay
- PayHere
- Tap Payment
- Authorize.Net
- Khalti
- Easebuzz
- Ozow

### Partial Payment Support
The system allows for partial payments on invoices. When a partial payment is made, the invoice status is updated to "Partially Paid", and the remaining balance is tracked. Subsequent payments can be applied to the same invoice until the full amount is settled. The system maintains a record of all payments made against an invoice, including the payment date, amount, and payment method.

### Payment Processing Flow
When a customer makes a payment, the system follows a standardized workflow:
1. The payment request is received and validated.
2. The payment amount is checked against the remaining invoice balance.
3. The payment gateway processes the transaction.
4. Upon successful payment, the system updates the invoice status and records the payment details.
5. Accounting entries are created in the ChartOfAccount system.
6. Notifications are sent to relevant parties.

```mermaid
sequenceDiagram
participant Customer as "Customer"
participant System as "ERPGo SaaS"
participant Gateway as "Payment Gateway"
participant Accounting as "Accounting System"
Customer->>System : Initiate Payment
System->>System : Validate Payment Amount
System->>Gateway : Process Payment
Gateway-->>System : Payment Confirmation
System->>System : Update Invoice Status
System->>Accounting : Create Accounting Entries
System->>Customer : Send Payment Confirmation
System->>Admin : Send Payment Notification
```

**Diagram sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L0-L396)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L0-L31)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php)
- [NepalstePaymnetController.php](file://app/Http/Controllers/NepalstePaymnetController.php)
- [PaiementProController.php](file://app/Http/Controllers/PaiementProController.php)

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L0-L396)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L0-L31)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php)
- [NepalstePaymnetController.php](file://app/Http/Controllers/NepalstePaymnetController.php)
- [PaiementProController.php](file://app/Http/Controllers/PaiementProController.php)

## Invoice Templates and Customization
The invoicing system provides 10 different design options for invoice templates, allowing businesses to customize the appearance of their invoices to match their branding. The template system is designed to be flexible and user-friendly, enabling customization without requiring technical expertise.

### Template Design Options
The system offers 10 pre-designed template options that vary in layout, color scheme, and information presentation. These templates include:
- Classic
- Modern
- Minimalist
- Professional
- Corporate
- Creative
- Elegant
- Bold
- Simple
- Detailed

### Customization Capabilities
Users can customize various aspects of the invoice templates, including:
- Company logo and branding elements
- Color scheme and typography
- Layout and section organization
- Field visibility and order
- Footer and header content
- Tax and discount display format

The customization interface allows users to preview changes in real-time, ensuring that the final output meets their requirements. Customized templates can be saved and applied to future invoices, maintaining consistency across all customer communications.

**Section sources**
- [Template.php](file://app/Models/Template.php#L0-L19)
- [customer_invoice.blade.php](file://resources/views/invoice/customer_invoice.blade.php)

## Recurring Invoices and Scheduling
The system supports recurring invoices, allowing businesses to automate the billing process for regular customers or subscription-based services. Recurring invoices can be scheduled with various frequencies and durations.

### Scheduling Options
Users can configure recurring invoices with the following scheduling options:
- Frequency: Daily, Weekly, Monthly, Quarterly, Annually
- Start Date: The date when the first invoice should be generated
- End Date: The date when the recurring series should end
- Occurrence Count: The total number of invoices to generate
- Day of Month: For monthly invoices, the specific day when the invoice should be generated

### Recurring Invoice Management
The system provides tools for managing recurring invoices, including:
- Preview of upcoming invoices
- Ability to skip or modify individual invoices in the series
- Notification settings for invoice generation
- Reporting on recurring invoice performance
- Option to convert a one-time invoice into a recurring series

**Section sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)
- [invoice_report.blade.php](file://resources/views/report/invoice_report.blade.php)

## Invoice Notification System
The invoice notification system automates communication with customers regarding payment reminders and status updates. The system sends notifications through multiple channels, including email, Slack, Telegram, and SMS (via Twilio).

### Payment Reminders
The system automatically sends payment reminders based on the invoice due date:
- First reminder: 7 days before the due date
- Second reminder: 3 days before the due date
- Final reminder: On the due date
- Overdue notice: 1 day after the due date
- Final notice: 7 days after the due date

### Status Update Notifications
The system sends notifications for key status changes:
- Invoice sent to customer
- Payment received (partial or full)
- Invoice overdue
- Invoice cancelled
- Invoice disputed

### Notification Channels
Notifications can be configured for the following channels:
- Email: Sent to the customer's registered email address
- Slack: Posted to designated channels for internal teams
- Telegram: Sent to configured Telegram groups or individuals
- SMS: Sent via Twilio to the customer's mobile number

**Section sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L0-L396)

## Common Use Cases
This section describes common use cases for the invoicing system, providing practical examples of how the system can be used in real-world scenarios.

### Creating a Standard Invoice
The process of creating a standard invoice involves selecting a customer, adding products or services, applying taxes and discounts, and sending the invoice. The system guides users through each step, ensuring that all required information is provided before the invoice is finalized.

### Applying Credits
The system supports the application of credit notes to invoices. When a credit note is applied, the system reduces the invoice balance by the credit amount. This feature is useful for handling returns, refunds, or adjustments to previous invoices.

### Handling Refunds
When a refund is required, the system creates a refund record linked to the original payment. The refund process includes:
- Selecting the payment to refund
- Specifying the refund amount
- Providing a reason for the refund
- Processing the refund through the original payment gateway
- Updating the invoice status and accounting records

### Managing Overdue Invoices
The system provides tools for managing overdue invoices, including:
- Automated reminder emails
- Collection status tracking
- Payment plan options
- Escalation procedures
- Legal notice templates

**Section sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L0-L799)
- [Customer.php](file://app/Models/Customer.php#L0-L283)
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)

## Multi-Currency Support and Tax Configuration
The invoicing system supports multiple currencies and flexible tax configurations, enabling businesses to operate in international markets.

### Multi-Currency Support
The system allows invoices to be created in different currencies. Key features include:
- Currency selection for each invoice
- Automatic exchange rate conversion
- Display of amounts in both transaction currency and base currency
- Reporting in multiple currencies
- Payment processing in the customer's local currency

### Tax Configuration
The system provides comprehensive tax configuration options:
- Multiple tax rates per jurisdiction
- Compound tax calculations
- Tax exemptions for specific customers or products
- Reverse charge mechanisms for international transactions
- VAT/GST compliance
- Tax reporting and filing support

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [Tax.php](file://app/Models/Tax.php#L0-L12)
- [Customer.php](file://app/Models/Customer.php#L0-L283)

## Integration with ChartOfAccount System
The invoicing system is tightly integrated with the ChartOfAccount system, ensuring accurate financial reporting and compliance with accounting standards.

### Accounting Entries
When an invoice is created or modified, the system automatically generates the appropriate accounting entries:
- Debit to Accounts Receivable
- Credit to Revenue accounts
- Credit to Tax Liability accounts
- Updates to inventory accounts for product sales

### Double-Entry Accounting
The system follows double-entry accounting principles, ensuring that every transaction has equal debit and credit amounts. This approach maintains the accounting equation and provides a complete audit trail for all financial activities.

### Financial Reporting
The integration with the ChartOfAccount system enables comprehensive financial reporting, including:
- Balance Sheet
- Profit and Loss Statement
- Cash Flow Statement
- Accounts Receivable Aging
- Sales Reports
- Tax Reports

```mermaid
classDiagram
class Invoice {
+int id
+string invoice_id
+int customer_id
+date issue_date
+date due_date
+int status
+int category_id
+int created_by
+getTotal() decimal
+getSubTotal() decimal
+getTotalTax() decimal
+getTotalDiscount() decimal
+getDue() decimal
}
class InvoiceProduct {
+int id
+int product_id
+int invoice_id
+int quantity
+string tax
+decimal discount
+decimal price
}
class InvoicePayment {
+int id
+int invoice_id
+date date
+decimal amount
+int account_id
+int payment_method
+string order_id
+string payment_type
+string receipt
+string reference
+string description
}
class Customer {
+int id
+string name
+string email
+string contact
+string billing_name
+string billing_address
+string shipping_name
+string shipping_address
+customerTotalInvoiceSum() decimal
+customerOverdue() decimal
}
class ChartOfAccount {
+int id
+string name
+string code
+int type
+int sub_type
+int parent
+int is_enabled
+string description
+int created_by
+balance() array
}
Invoice --> Customer : "belongs to"
Invoice --> InvoiceProduct : "has many"
Invoice --> InvoicePayment : "has many"
InvoiceProduct --> ChartOfAccount : "affects"
InvoicePayment --> ChartOfAccount : "affects"
ChartOfAccount --> ChartOfAccount : "parent/child"
```

**Diagram sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [InvoiceProduct.php](file://app/Models/InvoiceProduct.php#L0-L23)
- [Customer.php](file://app/Models/Customer.php#L0-L283)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L0-L52)

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L159)
- [InvoiceProduct.php](file://app/Models/InvoiceProduct.php#L0-L23)
- [Customer.php](file://app/Models/Customer.php#L0-L283)
- [ChartOfAccount.php](file://app/Models/ChartOfAccount.php#L0-L52)