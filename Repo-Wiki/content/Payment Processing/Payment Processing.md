# Payment Processing

<cite>
**Referenced Files in This Document**   
- [Payment.php](file://app/Models/Payment.php)
- [Order.php](file://app/Models/Order.php)
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php)
- [paypal.php](file://config/paypal.php)
- [Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php)
- [paytabs_core.php](file://app/PayTab/paytabs_core.php)
- [Payment.php](file://app/Package/Payment.php)
</cite>

## Table of Contents
1. [Payment Gateway Integrations](#payment-gateway-integrations)
2. [Transaction Flow](#transaction-flow)
3. [Payment Status Management](#payment-status-management)
4. [Refund Processing](#refund-processing)
5. [Payment Controllers and Model Interactions](#payment-controllers-and-model-interactions)
6. [Common Payment Scenarios](#common-payment-scenarios)
7. [Security Considerations](#security-considerations)

## Payment Gateway Integrations

ERPGo SaaS supports multiple payment gateway integrations including Stripe, PayPal, Midtrans, Xendit, and various other providers such as Paystack, Flutterwave, Razorpay, Mollie, Skrill, Coingate, Paytm, Mercado Pago, Cashfree, Aamarpay, Yookassa, and more. The system is designed with a modular architecture that allows seamless integration with these payment providers through dedicated controller classes.

The integration is configured through environment settings and admin/company payment settings, where each gateway can be enabled or disabled. For example, PayPal integration is configured using client ID and secret key credentials set in the `paypal.php` configuration file, which references environment variables for sandbox and live modes. Similarly, Stripe integration uses secret and publishable keys for authentication with the Stripe API.

Each payment gateway has a dedicated controller that handles the specific integration logic. The system supports both subscription payments for plans and one-time payments for invoices. The payment flow is standardized across gateways, with each controller implementing the necessary steps for payment initiation, processing, and status verification.

**Section sources**
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L1-L324)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php#L1-L345)
- [paypal.php](file://config/paypal.php#L1-L26)

## Transaction Flow

The transaction flow in ERPGo SaaS follows a standardized process from payment initiation to confirmation and status updates. When a user initiates a payment, whether for a subscription plan or an invoice, the system creates a unique order ID and processes the payment through the selected gateway.

For subscription payments, the flow begins when a user selects a plan and proceeds to payment. The system creates an order record with pending status and redirects the user to the payment gateway's interface. Upon successful payment, the gateway returns a success response, and the system updates the order status to succeeded, assigns the plan to the user, and records the transaction.

For invoice payments, the flow is similar but initiated from an existing invoice. The customer selects a payment method and enters the payment amount. The system validates that the payment amount does not exceed the invoice balance, processes the payment through the selected gateway, and updates both the invoice status and the customer's account balance accordingly.

The transaction flow includes several key steps:
1. Payment initiation and order creation
2. Customer authentication and payment details collection
3. Communication with the payment gateway API
4. Payment processing and verification
5. Status update and transaction recording
6. Notification and webhook processing

Each step is implemented with error handling and validation to ensure data integrity and provide appropriate feedback to users.

```mermaid
sequenceDiagram
participant User as "User"
participant System as "ERPGo SaaS"
participant Gateway as "Payment Gateway"
User->>System : Initiate Payment
System->>System : Create Order Record
System->>Gateway : Redirect to Payment Page
Gateway->>User : Collect Payment Details
User->>Gateway : Submit Payment
Gateway->>Gateway : Process Payment
Gateway->>System : Return Payment Status
System->>System : Update Order Status
System->>System : Assign Plan/Update Invoice
System->>User : Display Confirmation
```

**Diagram sources **
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php#L1-L365)

## Payment Status Management

ERPGo SaaS implements a comprehensive payment status management system with four primary states: pending, success, failed, and refunded. These statuses are tracked at both the order and invoice payment levels, providing clear visibility into the payment lifecycle.

The **pending** status is assigned when a payment is initiated but not yet completed. This occurs when a user starts the payment process and is redirected to the payment gateway. The system maintains this status until it receives confirmation from the gateway.

The **success** status is applied when a payment is successfully processed and confirmed by the payment gateway. For subscription payments, this triggers plan activation and user entitlement updates. For invoice payments, it updates the invoice status to paid or partially paid, depending on the amount.

The **failed** status is used when a payment attempt is unsuccessful due to insufficient funds, declined cards, gateway errors, or other issues. The system captures the failure reason and provides appropriate messaging to the user.

The **refunded** status is applied when a payment has been refunded, either partially or fully. This status is managed through the refund processing functionality and updates both the financial records and customer balances accordingly.

Status transitions are implemented through controller methods that update the database records and trigger associated business logic. For example, when a payment succeeds, the system not only updates the status but also processes plan assignment, sends notifications, and updates accounting records.

**Section sources**
- [Order.php](file://app/Models/Order.php#L1-L42)
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php#L1-L365)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)

## Refund Processing

ERPGo SaaS provides robust refund processing functionality supporting both partial and full refunds. The system implements refund capabilities through dedicated methods in the payment gateway controllers and utility classes.

For Stripe payments, the refund process is handled through the Stripe API, allowing for both full and partial refunds. The system creates a refund record linked to the original payment and processes the refund amount back to the customer's card. The refund status is updated in the order record, and the customer's plan or invoice balance is adjusted accordingly.

PayPal integration includes refund functionality through the PayPal API, with similar capabilities for partial and full refunds. The system captures the refund amount and reason, processes the refund through PayPal, and updates the local records.

Midtrans and Xendit gateways also support refund operations through their respective APIs. The Midtrans implementation uses the Snap API to process refunds, while Xendit provides refund capabilities through its invoice management system.

The refund process includes several key components:
- Refund amount validation and calculation
- Integration with the payment gateway's refund API
- Update of order and payment records
- Adjustment of customer balances and plan status
- Generation of refund receipts and notifications

The system also handles the accounting implications of refunds, updating transaction records and ensuring proper financial reporting.

```mermaid
flowchart TD
Start([Refund Initiated]) --> ValidateAmount["Validate Refund Amount"]
ValidateAmount --> AmountValid{"Amount Valid?"}
AmountValid --> |No| ReturnError["Return Error Response"]
AmountValid --> |Yes| CheckPayment["Check Payment Status"]
CheckPayment --> PaymentValid{"Payment Active?"}
PaymentValid --> |No| ReturnError
PaymentValid --> |Yes| ProcessRefund["Process Refund via Gateway API"]
ProcessRefund --> GatewayResponse{"Gateway Response"}
GatewayResponse --> |Success| UpdateRecords["Update Order & Payment Records"]
GatewayResponse --> |Failure| HandleError["Handle Refund Error"]
UpdateRecords --> UpdateBalance["Update Customer Balance"]
UpdateBalance --> SendNotification["Send Refund Notification"]
SendNotification --> End([Refund Complete])
HandleError --> End
```

**Diagram sources **
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [Payment.php](file://app/Package/Payment.php#L1-L329)
- [refund.php](file://app/Libraries/Easebuzz/refund.php#L1-L405)

## Payment Controllers and Model Interactions

The payment processing system in ERPGo SaaS is built around a set of specialized controllers that interact with the Order and Payment models to manage financial transactions. Each payment gateway has a dedicated controller that handles the specific integration logic while maintaining a consistent interface with the core application models.

The **Order model** serves as the primary record for subscription transactions, storing key information such as order ID, plan details, payment amount, currency, transaction ID, payment status, payment type, receipt, and user association. This model is used across all payment gateways to maintain a consistent record of subscription purchases.

The **Payment model** handles expense payments, tracking details such as payment date, amount, account information, vendor details, category, payment method, reference, and creator. This model is used for vendor payments and other expense transactions within the system.

Payment controllers interact with these models through a standardized pattern:
1. Create or retrieve order/payment records
2. Process payment through the gateway API
3. Update model status based on gateway response
4. Trigger associated business logic (plan assignment, balance updates)
5. Record transaction details

The controllers also integrate with utility classes that handle common functionality such as user balance updates, bank account balance adjustments, transaction recording, and notification processing. This separation of concerns allows for maintainable and extensible payment processing code.

```mermaid
classDiagram
class Order {
+string order_id
+string name
+string email
+string card_number
+string card_exp_month
+string card_exp_year
+string plan_name
+int plan_id
+float price
+string price_currency
+string txn_id
+string payment_status
+string payment_type
+string receipt
+int user_id
+total_orders() int
+total_orders_price() float
+total_coupon_used() UserCoupon
}
class Payment {
+date date
+float amount
+int account_id
+int chart_account_id
+int vender_id
+string description
+int category_id
+string payment_method
+string reference
+int created_by
+category() ProductServiceCategory
+vender() Vender
+bankAccount() BankAccount
+chartAccount() ChartOfAccount
}
class PaymentController {
+index(Request) View
+create() View
+store(Request) RedirectResponse
+edit(Payment) View
+update(Request, Payment) RedirectResponse
+destroy(Payment) RedirectResponse
}
class StripePaymentController {
+index() View
+refund(Request, int, int) RedirectResponse
+stripe(string) View
+stripePost(Request) RedirectResponse
+addPayment(Request, int) RedirectResponse
}
class PaypalController {
+paymentConfig() void
+companyPaymentConfig() void
+customerPayWithPaypal(Request, int) RedirectResponse
+customerGetPaymentStatus(Request, int, float) RedirectResponse
+planPayWithPaypal(Request) RedirectResponse
+planGetPaymentStatus(Request, int) RedirectResponse
}
Order <|-- StripePaymentController : "uses for subscription"
Order <|-- PaypalController : "uses for subscription"
Payment <|-- PaymentController : "manages expense payments"
PaymentController --> Utility : "uses for balance updates"
StripePaymentController --> Utility : "uses for transaction recording"
PaypalController --> Utility : "uses for notification processing"
```

**Diagram sources **
- [Order.php](file://app/Models/Order.php#L1-L42)
- [Payment.php](file://app/Models/Payment.php#L1-L44)
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php#L1-L365)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)

## Common Payment Scenarios

ERPGo SaaS handles several common payment scenarios including one-time payments, subscription payments, and refunds, each with specific implementation details and business logic.

**One-time payments** are typically used for invoice settlements. When a customer pays an invoice, the system validates the payment amount against the invoice balance, processes the payment through the selected gateway, and updates the invoice status accordingly. If the payment covers the full balance, the invoice status changes to "paid"; if it's a partial payment, the status becomes "partial". The system also updates the customer's account balance and records the transaction in the accounting system.

**Subscription payments** are used for plan purchases and renewals. When a user subscribes to a plan, the system creates an order record with pending status, processes the payment through the selected gateway, and upon successful payment, assigns the plan to the user. The system handles coupon applications, calculates discounted prices, and updates user entitlements. Subscription payments also trigger referral transactions when applicable.

**Refunds** can be processed for both subscription and invoice payments. The system supports full refunds, which return the entire payment amount, and partial refunds, which return a specified portion. When processing a refund, the system validates the refund amount against the original payment, processes the refund through the payment gateway, updates the order or payment status to refunded, and adjusts the customer's plan or invoice balance accordingly.

Each scenario follows a consistent pattern of validation, processing, status update, and notification, ensuring a reliable and predictable payment experience across different use cases.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L1-L324)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php#L1-L345)

## Security Considerations

ERPGo SaaS implements several security measures to protect payment processing and ensure compliance with industry standards. While the system integrates with PCI-compliant payment gateways that handle sensitive card data, it implements additional security layers for overall payment security.

**Webhook verification** is implemented for all payment gateways that support webhooks. The system validates incoming webhook requests by verifying signatures or tokens provided by the payment gateway, ensuring that payment status updates come from legitimate sources and not malicious actors.

**Fraud detection** is supported through integration with payment gateway features. Gateways like Stripe and PayPal provide built-in fraud detection and prevention tools, including address verification, card security code checks, and machine learning-based risk assessment. The system passes relevant customer information to these gateways to enable comprehensive fraud screening.

The application implements **secure credential management** by storing payment gateway credentials (API keys, secrets) in environment variables rather than in code. This prevents accidental exposure of sensitive credentials in version control systems.

**Input validation** is applied to all payment-related inputs, including amount validation to prevent negative values or amounts exceeding invoice balances, and proper sanitization of user inputs to prevent injection attacks.

**Transaction logging** ensures that all payment activities are recorded with timestamps and user information, providing an audit trail for security reviews and troubleshooting.

**Secure communication** is maintained through HTTPS for all payment-related pages and API calls, encrypting data in transit between the application and payment gateways.

While the system relies on payment gateways for PCI compliance, it implements these additional security measures to create a robust and secure payment processing environment.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L1-L397)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L1-L444)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L1-L324)
- [XenditPaymentController.php](file://app/Http/Controllers/XenditPaymentController.php#L1-L345)
- [services.php](file://config/services.php#L1-L52)