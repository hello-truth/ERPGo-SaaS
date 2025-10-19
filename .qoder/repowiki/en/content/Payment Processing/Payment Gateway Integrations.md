# Payment Gateway Integrations

<cite>
**Referenced Files in This Document**   
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)
- [Payment.php](file://app/Models/Payment.php)
- [Order.php](file://app/Models/Order.php)
- [paypal.php](file://config/paypal.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Payment Gateway Architecture](#payment-gateway-architecture)
3. [Core Payment Models](#core-payment-models)
4. [Stripe Integration](#stripe-integration)
5. [PayPal Integration](#paypal-integration)
6. [Midtrans Integration](#midtrans-integration)
7. [Payment Controller Relationships](#payment-controller-relationships)
8. [Webhook and Asynchronous Processing](#webhook-and-asynchronous-processing)
9. [Error Handling and Common Issues](#error-handling-and-common-issues)
10. [Configuration and Authentication](#configuration-and-authentication)

## Introduction
This document provides comprehensive documentation for the payment gateway integrations in ERPGo SaaS, focusing on Stripe, PayPal, and Midtrans implementations. The system enables secure processing of payments for plans and invoices through multiple third-party gateways, with robust error handling, webhook processing, and integration with the core accounting models. The documentation covers implementation details, controller relationships, domain models, and best practices for handling common payment issues.

## Payment Gateway Architecture

```mermaid
graph TD
A[PaymentController] --> B[StripePaymentController]
A --> C[PaypalController]
A --> D[MidtransPaymentController]
B --> E[Stripe API]
C --> F[PayPal API]
D --> G[Midtrans API]
H[Order Model] --> A
I[Payment Model] --> A
J[Invoice Model] --> C
J --> D
K[BankAccount Model] --> B
K --> C
K --> D
```

**Diagram sources**
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

**Section sources**
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)

## Core Payment Models

### Payment and Order Domain Models
The payment system in ERPGo SaaS revolves around two primary models: Payment and Order. The Payment model handles vendor payments and expense tracking, while the Order model manages subscription and invoice payments processed through external gateways.

#### Payment Model
The Payment model represents payments made to vendors and includes essential financial details:

```mermaid
classDiagram
class Payment {
+date : date
+amount : decimal
+account_id : integer
+vender_id : integer
+category_id : integer
+payment_method : integer
+reference : string
+created_by : integer
+add_receipt : string
+description : text
+category() : HasOne
+vender() : HasOne
+bankAccount() : HasOne
+chartAccount() : HasOne
}
```

**Diagram sources**
- [Payment.php](file://app/Models/Payment.php)

#### Order Model
The Order model tracks transactions processed through payment gateways and serves as the primary record for subscription and invoice payments:

```mermaid
classDiagram
class Order {
+order_id : string
+name : string
+email : string
+card_number : string
+card_exp_month : string
+card_exp_year : string
+plan_name : string
+plan_id : integer
+price : decimal
+price_currency : string
+txn_id : string
+payment_status : string
+payment_type : string
+receipt : string
+user_id : integer
+is_refund : boolean
+total_coupon_used() : HasOne
}
```

**Diagram sources**
- [Order.php](file://app/Models/Order.php)

**Section sources**
- [Payment.php](file://app/Models/Payment.php)
- [Order.php](file://app/Models/Order.php)

## Stripe Integration

### Authentication and Configuration
Stripe integration uses API keys stored in the application's payment settings. The system retrieves these credentials through the Utility class's getAdminPaymentSetting() method. The Stripe secret key is set dynamically using Stripe\Stripe::setApiKey() before making API calls.

### API Endpoints and Flow
The Stripe integration follows a standard payment flow with client-side tokenization and server-side charge creation:

```mermaid
sequenceDiagram
participant User
participant Frontend
participant StripePaymentController
participant StripeAPI
participant Database
User->>Frontend : Enter payment details
Frontend->>StripeAPI : Create token (stripeToken)
StripeAPI-->>Frontend : Return token
Frontend->>StripePaymentController : Submit token with payment request
StripePaymentController->>StripePaymentController : Validate coupon (if provided)
StripePaymentController->>StripeAPI : Create charge with token
StripeAPI-->>StripePaymentController : Return charge result
alt Payment successful
StripePaymentController->>Database : Create Order record
StripePaymentController->>Database : Process coupon (if applicable)
StripePaymentController->>Database : Update user plan
StripePaymentController-->>User : Redirect with success message
else Payment failed
StripePaymentController-->>User : Redirect with error message
end
```

**Diagram sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)

### Invoice Payment Processing
For invoice payments, the Stripe integration follows a similar pattern but uses the invoice-specific context:

```mermaid
flowchart TD
A[User initiates invoice payment] --> B{Validate amount}
B --> |Valid| C[Retrieve Stripe credentials]
C --> D[Create Stripe charge]
D --> E{Charge successful?}
E --> |Yes| F[Create InvoicePayment record]
F --> G[Update invoice status]
G --> H[Update transaction records]
H --> I[Send notifications]
I --> J[Process webhook]
J --> K[Return success]
E --> |No| L[Return error]
```

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)

## PayPal Integration

### Authentication and Configuration
PayPal integration uses the Srmklive PayPal package and requires different configuration for sandbox and live environments. The configuration is dynamically set based on the payment settings:

```php
// Configuration based on mode
if($payment_setting['paypal_mode'] == 'live'){
    config([
        'paypal.live.client_id' => $payment_setting['paypal_client_id'],
        'paypal.live.client_secret' => $payment_setting['paypal_secret_key'],
        'paypal.mode' => $payment_setting['paypal_mode'],
        'paypal.currency' => $payment_setting['currency'],
    ]);
} else {
    config([
        'paypal.sandbox.client_id' => $payment_setting['paypal_client_id'],
        'paypal.sandbox.client_secret' => $payment_setting['paypal_secret_key'],
        'paypal.mode' => $payment_setting['paypal_mode'],
        'paypal.currency' => $payment_setting['currency'],
    ]);
}
```

**Section sources**
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [paypal.php](file://config/paypal.php)

### Payment Flow for Plans and Invoices
The PayPal integration uses PayPal's v2 REST API with the createOrder and capturePaymentOrder methods:

```mermaid
sequenceDiagram
participant User
participant PaypalController
participant PayPalAPI
participant Database
User->>PaypalController : Request payment for plan
PaypalController->>PaypalController : Validate coupon
PaypalController->>PayPalAPI : Create order with return/cancel URLs
PayPalAPI-->>PaypalController : Return approval link
PaypalController-->>User : Redirect to PayPal approval
User->>PayPalAPI : Approve payment
PayPalAPI-->>User : Redirect to return URL
User->>PaypalController : Return with token
PaypalController->>PayPalAPI : Capture payment order
PayPalAPI-->>PaypalController : Return capture result
alt Payment completed
PaypalController->>Database : Create Order record
PaypalController->>Database : Process coupon
PaypalController->>Database : Update user plan
PaypalController-->>User : Redirect with success
else Payment failed
PaypalController-->>User : Redirect with error
end
```

**Diagram sources**
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)

## Midtrans Integration

### Authentication and Configuration
Midtrans integration uses the Midtrans PHP library and requires setting the server key and environment mode:

```php
// Set Midtrans configuration
\Midtrans\Config::$serverKey = $midtrans_secret;
\Midtrans\Config::$isProduction = $production;
\Midtrans\Config::$isSanitized = true;
\Midtrans\Config::$is3ds = true;
```

The system generates a Snap token for the payment page, which handles the payment UI and returns the result to the callback endpoint.

**Section sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

### Payment Flow and Tokenization
The Midtrans integration uses Snap, Midtrans' all-in-one payment page solution:

```mermaid
sequenceDiagram
participant User
participant MidtransPaymentController
participant MidtransAPI
participant Database
User->>MidtransPaymentController : Initiate payment
MidtransPaymentController->>MidtransPaymentController : Prepare transaction parameters
MidtransPaymentController->>MidtransAPI : Get Snap token
MidtransAPI-->>MidtransPaymentController : Return Snap token
MidtransPaymentController-->>User : Render payment page with token
User->>MidtransAPI : Complete payment on Snap page
MidtransAPI->>MidtransPaymentController : Send JSON result to callback
MidtransPaymentController->>MidtransPaymentController : Parse JSON response
alt Payment successful
MidtransPaymentController->>Database : Update Order status
MidtransPaymentController->>Database : Assign plan to user
MidtransPaymentController-->>User : Redirect with success
else Payment failed
MidtransPaymentController-->>User : Redirect with error
end
```

**Diagram sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

## Payment Controller Relationships

### Controller Inheritance and Invocation
The payment system uses a centralized PaymentController for basic payment operations, with specialized controllers for each gateway:

```mermaid
classDiagram
class PaymentController {
+index()
+create()
+store()
+edit()
+update()
+destroy()
}
class StripePaymentController {
+stripe()
+stripePost()
+addPayment()
}
class PaypalController {
+customerPayWithPaypal()
+customerGetPaymentStatus()
+planPayWithPaypal()
+planGetPaymentStatus()
}
class MidtransPaymentController {
+planPayWithMidtrans()
+planGetMidtransStatus()
+invoicePayWithMidtrans()
+getInvociePaymentStatus()
}
PaymentController <|-- StripePaymentController
PaymentController <|-- PaypalController
PaymentController <|-- MidtransPaymentController
```

**Diagram sources**
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

### Payment Routing Logic
The system routes payment requests based on the selected gateway and payment context (plan or invoice):

```mermaid
flowchart TD
A[Payment Request] --> B{Payment Type}
B --> |Plan Subscription| C{Gateway Selection}
B --> |Invoice Payment| D{Gateway Selection}
C --> |Stripe| E[StripePaymentController::stripePost]
C --> |PayPal| F[PaypalController::planPayWithPaypal]
C --> |Midtrans| G[MidtransPaymentController::planPayWithMidtrans]
D --> |Stripe| H[StripePaymentController::addPayment]
D --> |PayPal| I[PaypalController::customerPayWithPaypal]
D --> |Midtrans| J[MidtransPaymentController::invoicePayWithMidtrans]
E --> K[Process Payment]
F --> L[Redirect to PayPal]
G --> M[Generate Snap Token]
H --> N[Process Payment]
I --> O[Redirect to PayPal]
J --> P[Generate Snap Token]
```

**Section sources**
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php)
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

## Webhook and Asynchronous Processing

### Webhook Implementation
The system implements webhook processing for payment confirmation and status updates:

```mermaid
sequenceDiagram
participant Gateway
participant ERPGoSaaS
participant Database
participant Notification
Gateway->>ERPGoSaaS : Send payment status webhook
ERPGoSaaS->>ERPGoSaaS : Validate webhook signature
ERPGoSaaS->>Database : Update payment status
ERPGoSaaS->>Database : Update related records
ERPGoSaaS->>Notification : Trigger notifications
Notification->>Slack : Send message
Notification->>Telegram : Send message
Notification->>Twilio : Send SMS
ERPGoSaaS-->>Gateway : Return success response
```

The webhook handling is integrated into the payment status callback methods, where after successful payment processing, the system checks for webhook settings and makes appropriate calls.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

### Asynchronous Payment Confirmation
For gateways that use redirect-based flows (PayPal, Midtrans), the system handles asynchronous payment confirmation through callback endpoints:

```mermaid
flowchart TD
A[User redirected from gateway] --> B[Callback endpoint receives token]
B --> C{Validate token and payment ID}
C --> |Valid| D[Call gateway API to verify payment]
D --> E{Payment successful?}
E --> |Yes| F[Update database records]
F --> G[Process coupons and referrals]
G --> H[Assign plan or update invoice]
H --> I[Send notifications]
I --> J[Return success response]
E --> |No| K[Return error response]
C --> |Invalid| K
```

The asynchronous flow ensures that payment status is verified with the gateway API before updating the application state, preventing fraudulent status updates.

**Section sources**
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L280-L380)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L60-L100)

## Error Handling and Common Issues

### Failed Connection and Timeout Handling
The payment controllers implement comprehensive error handling for various failure scenarios:

```mermaid
flowchart TD
A[Payment Request] --> B{Network Connection}
B --> |Failed| C[Return connection error]
B --> |Success| D[Call Gateway API]
D --> E{API Timeout}
E --> |Yes| F[Return timeout error]
E --> |No| G{API Response}
G --> |Error Response| H[Parse error code]
H --> I[Return user-friendly message]
G --> |Success Response| J[Process payment]
```

Each controller uses try-catch blocks to handle exceptions from the gateway APIs and returns appropriate error messages to the user interface.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L150-L180)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L250-L270)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L150-L170)

### Common Error Scenarios and Solutions
The system handles several common payment issues:

| Error Type | Detection Method | Handling Strategy | User Message |
|------------|------------------|-------------------|--------------|
| Invalid amount | Validation before processing | Reject request before gateway call | "Invalid amount." |
| Expired coupon | Check coupon limit and status | Prevent usage and inform user | "This coupon code has expired." |
| Invalid coupon | Database lookup fails | Reject coupon application | "This coupon code is invalid or has expired." |
| Payment failure | Gateway API response | Roll back changes and inform user | "Your payment has failed." |
| Transaction failure | Response validation | Prevent order creation | "Transaction has been failed." |
| Bank account not connected | Database lookup | Prevent payment initiation | "Bank account not connected with [gateway]." |
| Plan not found | Database lookup | Reject payment request | "Plan is deleted." |

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php)

## Configuration and Authentication

### Gateway Configuration Options
Each payment gateway has specific configuration options stored in the system settings:

```mermaid
classDiagram
class PaymentSettings {
+is_stripe_enabled : string
+stripe_secret : string
+stripe_key : string
+is_paypal_enabled : string
+paypal_client_id : string
+paypal_secret_key : string
+paypal_mode : string
+is_midtrans_enabled : string
+midtrans_secret : string
+midtrans_mode : string
+currency : string
}
```

The configuration is retrieved using Utility::getAdminPaymentSetting() for admin-level settings and Utility::getCompanyPaymentSetting() for company-specific settings.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L50-L70)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L30-L80)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L10-L30)

### Authentication Methods
Each gateway uses different authentication methods:

**Stripe**: API key-based authentication using the secret key:
```php
Stripe\Stripe::setApiKey($admin_payment_setting['stripe_secret']);
```

**PayPal**: OAuth client credentials (client ID and secret) configured in the application settings, with different credentials for sandbox and live modes.

**Midtrans**: Server key authentication with environment mode (production/sandbox) and additional security settings (sanitization, 3DS).

The system validates that the appropriate payment method is enabled before allowing payment processing, checking the is_[gateway]_enabled flags in the payment settings.

**Section sources**
- [StripePaymentController.php](file://app/Http/Controllers/StripePaymentController.php#L120)
- [PaypalController.php](file://app/Http/Controllers/PaypalController.php#L30-L80)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L15-L25)