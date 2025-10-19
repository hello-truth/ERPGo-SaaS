# Status Management

<cite>
**Referenced Files in This Document**   
- [Order.php](file://app/Models/Order.php)
- [Payment.php](file://app/Models/Payment.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [InvoicePayment.php](file://app/Models/InvoicePayment.php)
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php)
- [AuthorizeNetController.php](file://app/Http/Controllers/AuthorizeNetController.php)
- [CinetPayController.php](file://app/Http/Controllers/CinetPayController.php)
- [PayFastController.php](file://app/Http/Controllers/PayFastController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)
- [updateNotesStatus.php](file://app/Traits/updateNotesStatus.php)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Domain Model for Payment Status Tracking](#domain-model-for-payment-status-tracking)
3. [Payment Status Lifecycle](#payment-status-lifecycle)
4. [Status Transition Logic](#status-transition-logic)
5. [Synchronous vs Asynchronous Status Updates](#synchronous-vs-asynchronous-status-updates)
6. [Webhook Integration and Handling](#webhook-integration-and-handling)
7. [Database Schema and Tracking](#database-schema-and-tracking)
8. [Common Issues and Solutions](#common-issues-and-solutions)
9. [Concurrency Control and Race Conditions](#concurrency-control-and-race-conditions)
10. [Manual Status Overrides](#manual-status-overrides)
11. [Conclusion](#conclusion)

## Introduction

This document provides a comprehensive analysis of the payment status management system in ERPGo SaaS. The system handles various payment states including pending, success, failed, and refunded, with robust mechanisms for tracking status changes both synchronously and asynchronously. The implementation integrates with Order and Payment models to maintain accurate financial records and ensure data consistency across the platform. This documentation aims to provide both beginners and experienced developers with a clear understanding of the status management architecture, including domain models, transition logic, webhook handling, and solutions to common issues such as status synchronization problems.

## Domain Model for Payment Status Tracking

The payment status management system in ERPGo SaaS is built around several key models that work together to track payment states and transitions. The primary entities involved are Order, Payment, Invoice, and InvoicePayment, each playing a specific role in the payment lifecycle.

The Order model serves as the central entity for tracking payment transactions, storing critical information such as order_id, price, payment_status, and payment_type. The payment_status field specifically tracks the current state of the payment with values like 'pending', 'success', 'failed', and others depending on the payment gateway.

The Payment model represents financial transactions with attributes including amount, payment_method, and reference information. It establishes relationships with other models through Eloquent relationships, connecting to bank accounts, chart of accounts, vendors, and categories to provide comprehensive financial tracking.

The Invoice model plays a crucial role in status management, containing a status field that tracks invoice states through numerical codes corresponding to different payment conditions. The model includes helper methods like getDue() to calculate outstanding amounts and determine appropriate status transitions.

```mermaid
classDiagram
class Order {
+string order_id
+float price
+string payment_status
+string payment_type
+string txn_id
+int user_id
}
class Payment {
+float amount
+int account_id
+int vender_id
+string payment_method
+string reference
+int created_by
}
class Invoice {
+int status
+float getDue()
+static change_status(invoice_id, status)
}
class InvoicePayment {
+int invoice_id
+float amount
+int account_id
+string payment_type
+string order_id
}
Order --> Payment : "creates"
Invoice --> InvoicePayment : "has many"
Invoice --> Order : "linked via"
Payment --> BankAccount : "uses"
Payment --> ChartOfAccount : "categorized under"
```

**Diagram sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Payment.php](file://app/Models/Payment.php#L1-L44)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [InvoicePayment.php](file://app/Models/InvoicePayment.php#L1-L30)

**Section sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Payment.php](file://app/Models/Payment.php#L1-L44)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)

## Payment Status Lifecycle

The payment status lifecycle in ERPGo SaaS follows a well-defined progression from initiation to completion, with specific states representing different stages of the payment process. The system implements a comprehensive state machine that handles transitions between pending, success, failed, and refunded statuses.

When a payment process begins, the system creates an Order record with a 'pending' status, indicating that the transaction has been initiated but not yet completed. This state is particularly evident in payment methods like CinetPay, where the Order model is initially created with 'payment_status' set to 'pending' during the payment initiation phase.

Upon successful payment processing, the status transitions to 'success', indicating that the transaction has been completed and funds have been secured. This transition occurs in various payment controllers such as YooKassaController, AuthorizeNetController, and MidtransPaymentController, where successful payment verification leads to updating the Order record with 'payment_status' set to 'success'.

For failed transactions, the system captures the failure state, though the specific implementation varies by payment gateway. Some controllers handle failure through redirect routes with error messages, while others may update the status accordingly. The system also accommodates partial payments, where an invoice may transition to 'Partialy Paid' status when only a portion of the amount is settled.

The lifecycle also includes provisions for refunds and cancellations, with the updateNotesStatus trait providing functionality to manage credit and debit note statuses. This trait implements logic to update status based on usage, setting status to 2 when fully used, 0 when unused, and 1 when partially used, demonstrating a sophisticated approach to financial state management.

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Success : "payment confirmed"
Pending --> Failed : "payment declined"
Success --> Refunded : "refund processed"
PartiallyPaid --> Paid : "full payment received"
Pending --> PartiallyPaid : "partial payment"
state "Pending" as pending
state "Success" as success
state "Failed" as failed
state "Refunded" as refunded
state "Partially Paid" as partiallyPaid
state "Paid" as paid
```

**Diagram sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [updateNotesStatus.php](file://app/Traits/updateNotesStatus.php#L1-L74)

**Section sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [updateNotesStatus.php](file://app/Traits/updateNotesStatus.php#L1-L74)

## Status Transition Logic

The status transition logic in ERPGo SaaS is implemented through a combination of business rules and conditional checks that determine the appropriate state changes based on payment conditions. The system employs consistent patterns across multiple payment controllers to ensure reliable status management.

The primary mechanism for status transitions is based on the invoice's outstanding balance, calculated using the getDue() method from the Invoice model. When a payment is processed, the system evaluates the remaining balance to determine the new status. If the getDue() value is less than or equal to zero, indicating that the invoice is fully paid or overpaid, the status is set to 4 (Paid). This logic is consistently implemented across various payment controllers including YooKassaController, AuthorizeNetController, and MidtransPaymentController.

For partial payments, the system checks whether the remaining balance after the current payment equals zero. If so, the invoice status is updated to 4 (Paid). Otherwise, when there is still an outstanding balance, the status is set to 3 (Partialy Paid). This conditional logic ensures accurate representation of the payment state and is replicated across multiple payment integration points.

```mermaid
flowchart TD
Start([Payment Received]) --> CalculateDue["Calculate Remaining Balance<br/>using getDue() method"]
CalculateDue --> CheckBalance{"Remaining Balance ≤ 0?"}
CheckBalance --> |Yes| SetPaid["Set status = 4 (Paid)"]
CheckBalance --> |No| CheckExact{"(Remaining - Payment) = 0?"}
CheckExact --> |Yes| SetPaid
CheckExact --> |No| SetPartial["Set status = 3 (Partialy Paid)"]
SetPaid --> UpdateDB["Save Status to Database"]
SetPartial --> UpdateDB
UpdateDB --> End([Status Updated])
```

The PayFastController implements a slightly different logic with an additional condition, setting status to 2 when the remaining balance is greater than zero, providing more granular control over payment states. This variation demonstrates the flexibility of the status management system while maintaining core consistency.

The transition logic is tightly integrated with financial operations, as status updates are accompanied by related business processes such as customer balance updates and bank account balance adjustments. The Utility::updateUserBalance and Utility::bankAccountBalance methods are called alongside status changes to ensure financial data consistency across the system.

**Diagram sources**
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)
- [AuthorizeNetController.php](file://app/Http/Controllers/AuthorizeNetController.php#L232-L253)
- [PayFastController.php](file://app/Http/Controllers/PayFastController.php#L304-L325)

**Section sources**
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)
- [AuthorizeNetController.php](file://app/Http/Controllers/AuthorizeNetController.php#L232-L253)
- [PayFastController.php](file://app/Http/Controllers/PayFastController.php#L304-L325)

## Synchronous vs Asynchronous Status Updates

ERPGo SaaS implements both synchronous and asynchronous status update mechanisms to handle different payment processing scenarios. The system's architecture accommodates immediate status changes as well as delayed updates through webhook notifications, ensuring reliable payment state management.

Synchronous status updates occur when the payment gateway provides immediate confirmation of the transaction result. In these cases, the system processes the payment and updates the status within the same request-response cycle. For example, when using Midtrans payment integration, the system receives a JSON response with status information that is immediately processed to update the Order and Invoice records. The getInvociePaymentStatus method in MidtransPaymentController checks the response status code and updates the payment status accordingly within the same request flow.

```mermaid
sequenceDiagram
participant Client
participant Controller
participant PaymentGateway
participant Database
Client->>Controller : Initiate Payment
Controller->>PaymentGateway : Request Payment Processing
PaymentGateway-->>Controller : Immediate Response with Status
Controller->>Database : Update Order Status
Database-->>Controller : Confirmation
Controller-->>Client : Payment Result
```

Asynchronous status updates are handled through webhook notifications from payment gateways. The CinetPay integration demonstrates this pattern, where the system sets up notify_url and return_url endpoints to receive payment status updates at a later time. The planCinetPayNotify method in CinetPayController is designed to process these asynchronous notifications, verifying the transaction status with the payment gateway and updating the local records accordingly.

The system also employs token-based security for asynchronous callbacks, using CSRF tokens in return and notify URLs to prevent unauthorized access. This approach ensures that only legitimate notifications from the payment gateway can update payment statuses, protecting against status manipulation attacks.

For payment methods that support both patterns, the system implements fallback mechanisms. When immediate confirmation is not available, the system creates Order records with 'pending' status and relies on subsequent webhook notifications to update the final status. This hybrid approach ensures that all payment attempts are properly tracked regardless of the gateway's response capabilities.

**Diagram sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L254-L276)
- [CinetPayController.php](file://app/Http/Controllers/CinetPayController.php#L468-L484)
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)

**Section sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L254-L276)
- [CinetPayController.php](file://app/Http/Controllers/CinetPayController.php#L468-L484)

## Webhook Integration and Handling

Webhook integration in ERPGo SaaS provides a robust mechanism for receiving asynchronous payment status updates from external payment gateways. The system implements webhook handling across multiple payment providers, ensuring reliable communication and status synchronization.

The webhook system is designed with security and reliability in mind, incorporating several key components. Each webhook endpoint includes validation of the incoming request, typically by verifying the transaction identifier against existing records. For example, the CinetPayController's invoiceCinetPayNotify method first checks for the presence of cpm_trans_id before proceeding with status verification, preventing processing of malformed or incomplete notifications.

The system implements a two-step verification process for webhook notifications. First, it validates that the transaction has not already been processed by checking the current status in the database. Then, it makes a direct API call to the payment gateway to verify the transaction status, ensuring that the notification is legitimate and not spoofed. This approach is demonstrated in the getPayStatus method of CinetPayController, which queries the CinetPay API to confirm the transaction status.

```mermaid
sequenceDiagram
participant PaymentGateway
participant ERPSystem
participant Database
PaymentGateway->>ERPSystem : POST /webhook/notify
ERPSystem->>ERPSystem : Validate request parameters
ERPSystem->>Database : Check if transaction already processed
alt Transaction already processed
ERPSystem-->>PaymentGateway : Acknowledge (no action)
else Transaction needs processing
ERPSystem->>PaymentGateway : Verify transaction status
PaymentGateway-->>ERPSystem : Status verification response
ERPSystem->>Database : Update payment status
Database-->>ERPSystem : Update confirmation
ERPSystem-->>PaymentGateway : Acknowledge successful update
end
```

The system also includes webhook configuration management through the WebhookSetting model, allowing administrators to configure which events trigger webhook calls and where notifications should be sent. The Utility::webhookSetting method retrieves these configurations, and the WebhookCall method executes the actual HTTP request to external endpoints when specific events occur, such as new invoice payments.

Error handling is an integral part of the webhook system, with appropriate responses returned based on the outcome of status updates. When a webhook call fails, the system provides feedback to the user while still confirming the successful payment processing, ensuring that payment confirmation is not dependent on external webhook delivery.

**Diagram sources**
- [CinetPayController.php](file://app/Http/Controllers/CinetPayController.php#L468-L484)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L10)
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)

**Section sources**
- [CinetPayController.php](file://app/Http/Controllers/CinetPayController.php#L468-L484)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L10)

## Database Schema and Tracking

The database schema for payment status tracking in ERPGo SaaS is designed to provide comprehensive audit trails and reliable state management across financial transactions. The system utilizes multiple tables to track payment states, with specific fields dedicated to status information and related metadata.

The Order table contains the primary payment_status field, which stores the current state of each payment transaction. This field is populated with values such as 'pending', 'success', and potentially 'failed' depending on the payment gateway's response. The table also includes payment_type to identify the payment method used and txn_id to store transaction identifiers from external gateways.

The Invoice table implements a numerical status system, with integer values representing different payment states. The status field is updated based on business logic that considers the remaining balance (getDue()) and payment amounts. The system defines status constants through the $statues static array in the Invoice model, mapping numeric values to human-readable states like 'Draft', 'Sent', 'Unpaid', 'Partialy Paid', and 'Paid'.

```mermaid
erDiagram
ORDER {
string order_id PK
float price
string payment_status
string payment_type
string txn_id
int user_id FK
}
INVOICE {
int id PK
int status
int customer_id FK
datetime issue_date
datetime due_date
}
INVOICE_PAYMENT {
int id PK
int invoice_id FK
float amount
int account_id FK
string payment_type
string order_id
datetime date
}
PAYMENT {
int id PK
float amount
int account_id FK
int vender_id FK
string payment_method
string reference
int created_by FK
}
ORDER ||--o{ INVOICE : "linked"
INVOICE ||--o{ INVOICE_PAYMENT : "has"
INVOICE_PAYMENT }o--|| PAYMENT : "references"
PAYMENT }o--|| BANK_ACCOUNT : "uses"
```

The InvoicePayment table serves as a transaction log for payment applications to invoices, capturing details such as payment amount, date, payment method, and reference information. This table enables the system to track partial payments and calculate remaining balances accurately.

The schema supports historical tracking of status changes through the combination of creation timestamps and status fields, allowing the system to reconstruct the payment state timeline. While explicit audit logs are not shown in the provided code, the combination of Order creation, Invoice status updates, and InvoicePayment records provides a comprehensive record of payment processing.

**Diagram sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [InvoicePayment.php](file://app/Models/InvoicePayment.php#L1-L30)
- [Payment.php](file://app/Models/Payment.php#L1-L44)

**Section sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [InvoicePayment.php](file://app/Models/InvoicePayment.php#L1-L30)

## Common Issues and Solutions

The payment status management system in ERPGo SaaS addresses several common issues that arise in financial transaction processing, implementing specific solutions to ensure data integrity and reliability.

One prevalent issue is status synchronization problems between the ERP system and external payment gateways. The system mitigates this through its webhook verification process, where it doesn't rely solely on incoming notifications but actively queries the payment gateway to verify transaction status. This two-way verification prevents status mismatches that could occur due to network issues or delayed notifications.

Webhook delivery failures are addressed through a combination of immediate user feedback and background processing. When a webhook call fails, the system still confirms the successful payment to the user while logging the webhook failure separately. This approach ensures that payment confirmation is not blocked by external service availability, as seen in the webhook handling logic where a failed webhook call results in an error message about the webhook failure while still confirming the successful payment.

Race conditions during concurrent payment processing are minimized through the use of unique order identifiers (order_id) generated with uniqid() and transactional database operations. Although explicit database transactions are not visible in the provided code, the sequential nature of status updates and the use of unique identifiers help prevent conflicts when multiple payments are processed simultaneously.

The system also addresses the issue of partial payments and overpayments through its status transition logic. By calculating the remaining balance (getDue()) before updating the status, the system accurately determines whether an invoice should be marked as 'Paid' or 'Partialy Paid', preventing incorrect status assignments that could occur with simple amount comparisons.

For manual intervention scenarios, the system provides the change_status static method in the Invoice model, allowing authorized users to override payment statuses when necessary. This functionality supports business processes like manual payment recording or status correction, while the audit trail provided by Order and InvoicePayment records maintains transparency about status changes.

## Concurrency Control and Race Conditions

The payment status management system in ERPGo SaaS implements several patterns to address concurrency control and prevent race conditions during payment processing. While explicit locking mechanisms are not evident in the provided code, the system employs alternative strategies to ensure data consistency in high-concurrency scenarios.

The primary defense against race conditions is the use of unique order identifiers generated with PHP's uniqid() function combined with strtoupper() and str_replace() to create globally unique transaction references. This approach minimizes the risk of duplicate order creation, as each payment attempt receives a unique order_id that serves as a natural constraint in the database.

The system also leverages the atomic nature of database operations, where status updates are performed as single save() operations on model instances. When multiple payment attempts occur simultaneously, the database's inherent row-level locking during UPDATE operations prevents conflicting writes to the same invoice record. This is particularly important in the status transition logic where the final status depends on the current getDue() value.

```mermaid
sequenceDiagram
participant User1
participant User2
participant Server
participant Database
User1->>Server : Payment Request 1
User2->>Server : Payment Request 2
Server->>Database : SELECT getDue() for invoice
Database-->>Server : Current balance
Server->>Database : UPDATE status (Request 1)
Database->>Database : Row lock acquired
Database-->>Server : Update confirmed
Server->>Database : UPDATE status (Request 2)
Database->>Database : Waits for lock release
Database-->>Server : Update confirmed after lock
Server-->>User1 : Payment confirmation
Server-->>User2 : Payment confirmation
```

The system's design also incorporates idempotency principles, where repeated requests with the same order identifier do not create duplicate financial records. This is achieved through the use of the order_id as a reference point throughout the payment flow, ensuring that subsequent operations related to the same transaction can be coordinated.

While the current implementation appears to rely on database-level concurrency control, potential improvements could include explicit transaction blocks around critical sections of code that read the current balance and update the status, ensuring that these operations are performed atomically. Additionally, implementing optimistic locking with version numbers or timestamps could provide an extra layer of protection against concurrent modifications.

**Diagram sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [YooKassaController.php](file://app/Http/Controllers/YooKassaController.php#L350-L371)

## Manual Status Overrides

The payment status management system in ERPGo SaaS provides controlled mechanisms for manual status overrides, allowing administrators and authorized users to correct payment statuses when necessary. This functionality is essential for handling edge cases and exceptional scenarios that cannot be resolved through automated processes.

The primary method for manual status changes is the static change_status function in the Invoice model, which accepts an invoice_id and a new status value. This method provides a direct interface for updating the invoice status, bypassing the automated status transition logic. The method retrieves the specified invoice, updates its status property, and saves the changes to the database, providing a simple yet powerful tool for status correction.

Manual overrides are also possible through the Order model by directly updating the payment_status field. This approach allows administrators to correct payment statuses at the transaction level, which can be necessary when dealing with payment gateway issues or when recording offline payments. The system's design allows for these manual interventions while maintaining the integrity of the financial records through proper documentation in the audit trail.

The updateNotesStatus trait demonstrates a more sophisticated approach to manual status management by implementing conditional logic that considers the current state and usage of credit/debit notes. This trait provides methods to update status based on whether notes are fully used, partially used, or unused, with special handling for deletion scenarios that require recalculating the used amount.

These manual override capabilities are balanced with the need for auditability, as all status changes are recorded through the creation of Order and InvoicePayment records, even when initiated manually. This ensures that the financial history remains transparent and verifiable, supporting compliance and accounting requirements.

## Conclusion

The payment status management system in ERPGo SaaS demonstrates a robust and well-structured approach to handling financial transactions and their associated states. The system effectively manages the complete lifecycle of payment statuses including pending, success, failed, and refunded states through a combination of automated processes and manual intervention capabilities.

Key strengths of the implementation include consistent status transition logic across multiple payment gateways, reliable webhook integration for asynchronous updates, and comprehensive database tracking that maintains data integrity. The system successfully addresses common challenges such as status synchronization, webhook delivery failures, and concurrency control through thoughtful design patterns and defensive programming practices.

For beginners, the system provides a clear and understandable flow of payment processing with well-defined status states and transitions. For experienced developers, the implementation offers insights into handling race conditions, designing webhook integrations, and managing financial data consistency in a multi-gateway environment.

The architecture balances automation with flexibility, allowing for both programmatic status updates and manual overrides when necessary. This comprehensive approach ensures that the payment status management system can handle both routine transactions and exceptional scenarios while maintaining accurate financial records throughout the ERP platform.