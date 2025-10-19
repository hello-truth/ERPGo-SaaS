# Subscription Workflow

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [Plan.php](file://app/Models/Plan.php)
- [PlanRequest.php](file://app/Models/PlanRequest.php)
- [PlanController.php](file://app/Http/Controllers/PlanController.php)
- [pricing_plan.blade.php](file://Modules/LandingPage/Resources/views/landingpage/pricing_plan.blade.php)
- [index.blade.php](file://resources/views/plan/index.blade.php)
- [request.blade.php](file://resources/views/plan/request.blade.php)
- [plan_request/index.blade.php](file://resources/views/plan_request/index.blade.php)
- [user/plan.blade.php](file://resources/views/user/plan.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Subscription Workflow Overview](#subscription-workflow-overview)
4. [Plan Selection and User Interface](#plan-selection-and-user-interface)
5. [Plan Assignment Process](#plan-assignment-process)
6. [Payment Gateway Integration](#payment-gateway-integration)
7. [Plan Request System](#plan-request-system)
8. [Payment Processing and Confirmation](#payment-processing-and-confirmation)
9. [Common Issues and Error Handling](#common-issues-and-error-handling)
10. [Conclusion](#conclusion)

## Introduction
The ERPGo SaaS platform provides a comprehensive subscription management system that enables users to select, upgrade, and manage their service plans. This document details the complete subscription workflow from plan selection to activation, focusing on the interaction between the User model, PlanController, payment gateways, and the plan request system. The workflow encompasses both direct plan purchases and administrator-approved plan changes, with robust handling of payment processing, confirmation, and plan activation.

## Core Components

The subscription workflow in ERPGo SaaS is built around several key components that work together to manage user plans and subscriptions. These components include the User model, Plan model, PlanRequest model, and the PlanController which orchestrates the subscription process.

```mermaid
classDiagram
class User {
+string name
+string email
+string plan
+string requested_plan
+string plan_expire_date
+string trial_expire_date
+string trial_plan
+assignPlan(planID, company_id)
}
class Plan {
+string name
+float price
+string duration
+int max_users
+int max_customers
+int max_venders
+int max_clients
+int trial_days
+int storage_limit
}
class PlanRequest {
+int user_id
+int plan_id
+string duration
}
User --> Plan : "has current"
User --> Plan : "requests"
User --> PlanRequest : "creates"
PlanRequest --> Plan : "references"
PlanRequest --> User : "belongs to"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L15-L80)
- [Plan.php](file://app/Models/Plan.php#L15-L30)
- [PlanRequest.php](file://app/Models/PlanRequest.php#L15-L20)

**Section sources**
- [User.php](file://app/Models/User.php#L1-L100)
- [Plan.php](file://app/Models/Plan.php#L1-L50)
- [PlanRequest.php](file://app/Models/PlanRequest.php#L1-L25)

## Subscription Workflow Overview

The subscription workflow in ERPGo SaaS follows a structured process that begins with plan selection and ends with plan activation. Users can either directly purchase a plan through integrated payment gateways or submit a plan change request that requires administrator approval. The system handles both scenarios with appropriate validation, payment processing, and user management.

```mermaid
flowchart TD
Start([User initiates plan change]) --> PlanSelection["Select Plan from available options"]
PlanSelection --> PaymentCheck{"Is payment required?"}
PaymentCheck --> |Yes| PaymentProcessing["Process payment via gateway"]
PaymentCheck --> |No| DirectActivation["Activate plan directly"]
PaymentProcessing --> PaymentSuccess{"Payment successful?"}
PaymentSuccess --> |Yes| PlanActivation["Activate plan"]
PaymentSuccess --> |No| PaymentFailed["Handle failed payment"]
DirectActivation --> UserManagement["Update user permissions and limits"]
PlanActivation --> UserManagement
UserManagement --> Notification["Notify user of plan change"]
Notification --> End([Workflow complete])
PlanSelection --> RequestOption{"Administrator approval required?"}
RequestOption --> |Yes| RequestSubmission["Submit plan request"]
RequestSubmission --> AdminReview["Administrator reviews request"]
AdminReview --> ApprovalDecision{"Approve request?"}
ApprovalDecision --> |Yes| PaymentProcessing
ApprovalDecision --> |No| RequestRejected["Notify user of rejection"]
RequestRejected --> End
```

**Diagram sources**
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L150-L400)
- [User.php](file://app/Models/User.php#L200-L300)

## Plan Selection and User Interface

The plan selection process in ERPGo SaaS is facilitated through multiple user interface components that display available plans and their features. The primary interface is the pricing plan page, which presents all available subscription options with their respective features, pricing, and action buttons.

```mermaid
flowchart TD
LandingPage["Landing Page Pricing Section"] --> PlanIndex["Admin Plan Management"]
PlanIndex --> UserPlanView["User Plan Selection Interface"]
UserPlanView --> PlanDetails["Plan Feature Display"]
PlanDetails --> Users["User Limits: Unlimited or numeric value"]
PlanDetails --> Customers["Customer Limits: Unlimited or numeric value"]
PlanDetails --> Vendors["Vendor Limits: Unlimited or numeric value"]
PlanDetails --> Clients["Client Limits: Unlimited or numeric value"]
PlanDetails --> Storage["Storage Limit: Unlimited or MB value"]
PlanDetails --> Modules["Enabled Modules: Account, CRM, HRM, Project, POS, Chat GPT"]
UserPlanView --> Actions["Action Buttons"]
Actions --> BuyPlan["Buy Plan (for paid plans)"]
Actions --> StartTrial["Start Free Trial (if available)"]
Actions --> SendRequest["Send Request (for approval workflow)"]
Actions --> CancelRequest["Cancel Request (if pending)"]
Actions --> ActiveIndicator["Active Plan Indicator"]
```

**Diagram sources**
- [pricing_plan.blade.php](file://Modules/LandingPage/Resources/views/landingpage/pricing_plan.blade.php#L1-L50)
- [index.blade.php](file://resources/views/plan/index.blade.php#L50-L200)
- [user/plan.blade.php](file://resources/views/user/plan.blade.php#L1-L20)

**Section sources**
- [pricing_plan.blade.php](file://Modules/LandingPage/Resources/views/landingpage/pricing_plan.blade.php#L1-L100)
- [index.blade.php](file://resources/views/plan/index.blade.php#L1-L275)
- [user/plan.blade.php](file://resources/views/user/plan.blade.php#L1-L26)

## Plan Assignment Process

The plan assignment process in ERPGo SaaS is centered around the `assignPlan()` method in the User model, which handles the logic for assigning a new plan to a user and updating related user permissions and limits. This method is called whenever a user successfully completes a plan purchase or when an administrator approves a plan change request.

```mermaid
sequenceDiagram
participant User as "User Model"
participant Plan as "Plan Model"
participant Controller as "PlanController"
participant DB as "Database"
Controller->>User : assignPlan(planID)
User->>Plan : find(planID)
Plan-->>User : Return Plan object
User->>User : Update plan field with plan ID
User->>User : Clear trial_expire_date if set
User->>User : Set plan_expire_date based on duration
User->>DB : Save user record
User->>User : Retrieve associated users, clients, customers, vendors
loop For each user type
User->>User : Check plan limits
User->>User : Activate or deactivate based on limits
User->>DB : Save updated records
end
User-->>Controller : Return success status
```

The `assignPlan()` method performs several critical functions:
- Updates the user's plan ID in the database
- Sets the plan expiration date based on the plan duration (monthly or yearly)
- Clears any existing trial expiration date
- Updates the active status of associated users, clients, customers, and vendors based on the new plan's limits
- Returns a success status or error message

**Diagram sources**
- [User.php](file://app/Models/User.php#L200-L300)
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L150-L200)

**Section sources**
- [User.php](file://app/Models/User.php#L200-L300)

## Payment Gateway Integration

The PlanController manages the integration with various payment gateways to process subscription payments. The system supports multiple payment providers, and the controller determines which gateway to use based on the administrator's configuration settings.

```mermaid
flowchart TD
PlanSelection["User selects plan"] --> PaymentMethod{"Multiple gateways enabled?"}
PaymentMethod --> |Yes| GatewaySelection["Display available payment options"]
PaymentMethod --> |No| DirectPayment["Proceed with configured gateway"]
GatewaySelection --> Stripe["Stripe"]
GatewaySelection --> PayPal["PayPal"]
GatewaySelection --> Paystack["Paystack"]
GatewaySelection --> Flutterwave["Flutterwave"]
GatewaySelection --> Razorpay["Razorpay"]
GatewaySelection --> Mercado["Mercado Pago"]
GatewaySelection --> Paytm["Paytm"]
GatewaySelection --> Mollie["Mollie"]
GatewaySelection --> Skrill["Skrill"]
GatewaySelection --> Coingate["Coingate"]
GatewaySelection --> Paymentwall["Paymentwall"]
GatewaySelection --> Toyyibpay["Toyyibpay"]
GatewaySelection --> Payfast["Payfast"]
GatewaySelection --> Iyzipay["Iyzipay"]
GatewaySelection --> Sspay["SSPay"]
GatewaySelection --> Paytab["PayTab"]
GatewaySelection --> Benefit["Benefit"]
GatewaySelection --> Cashfree["Cashfree"]
GatewaySelection --> Aamarpay["Aamarpay"]
GatewaySelection --> Paytr["PayTR"]
GatewaySelection --> Yookassa["YooKassa"]
GatewaySelection --> Midtrans["Midtrans"]
GatewaySelection --> Xendit["Xendit"]
GatewaySelection --> Nepalste["Nepalste"]
DirectPayment --> ProcessPayment["Process payment through selected gateway"]
GatewaySelection --> ProcessPayment
ProcessPayment --> PaymentForm["Display payment form"]
PaymentForm --> UserInput["User enters payment details"]
UserInput --> SubmitPayment["Submit payment"]
SubmitPayment --> GatewayAPI["Call gateway API"]
GatewayAPI --> PaymentStatus{"Payment successful?"}
PaymentStatus --> |Yes| ConfirmPayment["Confirm payment and activate plan"]
PaymentStatus --> |No| HandleFailure["Handle payment failure"]
```

The payment gateway integration is configured through the admin payment settings, which determine which payment methods are available to users. The PlanController checks these settings before allowing users to proceed with a plan purchase.

**Diagram sources**
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L250-L300)
- [request.blade.php](file://resources/views/plan/request.blade.php#L1-L50)

## Plan Request System

The plan request system in ERPGo SaaS provides an alternative workflow for organizations that require administrator approval before plan changes can be implemented. This system allows users to request plan changes, which are then reviewed and approved or rejected by administrators.

```mermaid
sequenceDiagram
participant User as "User"
participant PlanController as "PlanController"
participant PlanRequest as "PlanRequest Model"
participant Admin as "Administrator"
participant DB as "Database"
User->>PlanController : Send plan request
PlanController->>PlanRequest : Create new request
PlanRequest->>DB : Store request (user_id, plan_id, duration)
DB-->>PlanController : Confirmation
PlanController-->>User : Notify request submitted
Admin->>PlanController : View pending requests
PlanController->>DB : Retrieve pending plan requests
DB-->>PlanController : Return requests
PlanController-->>Admin : Display requests in admin interface
Admin->>PlanController : Approve request
PlanController->>PlanRequest : Mark as approved
PlanRequest->>User : Activate new plan
User->>PaymentGateway : Process payment if required
PaymentGateway-->>User : Payment confirmation
User-->>PlanController : Confirm activation
PlanController-->>Admin : Notify approval completed
Admin->>PlanController : Reject request
PlanController->>PlanRequest : Mark as rejected
PlanRequest-->>User : Notify rejection
```

The plan request system uses the PlanRequest model to store pending requests, which include the user ID, requested plan ID, and duration. Administrators can view and manage these requests through the plan request interface, which displays all pending requests with options to approve or reject each one.

**Diagram sources**
- [PlanRequest.php](file://app/Models/PlanRequest.php#L1-L25)
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L350-L400)
- [plan_request/index.blade.php](file://resources/views/plan_request/index.blade.php#L1-L50)

**Section sources**
- [PlanRequest.php](file://app/Models/PlanRequest.php#L1-L25)
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L350-L400)
- [plan_request/index.blade.php](file://resources/views/plan_request/index.blade.php#L1-L90)

## Payment Processing and Confirmation

The payment processing workflow in ERPGo SaaS ensures that subscription payments are handled securely and that plans are only activated upon successful payment confirmation. The system integrates with multiple payment gateways and follows a standardized process for payment handling.

```mermaid
flowchart TD
InitiatePayment["User initiates payment"] --> ValidatePlan["Validate selected plan"]
ValidatePlan --> CheckPermissions{"User has permission?"}
CheckPermissions --> |No| DenyAccess["Deny access and show error"]
CheckPermissions --> |Yes| DisplayForm["Display payment form"]
DisplayForm --> UserInput["User enters payment details"]
UserInput --> SubmitDetails["Submit payment details"]
SubmitDetails --> GatewayProcessing["Payment gateway processes transaction"]
GatewayProcessing --> GatewayResponse{"Transaction approved?"}
GatewayResponse --> |Yes| ConfirmPayment["Confirm payment in system"]
GatewayResponse --> |No| ShowFailure["Show payment failure"]
ConfirmPayment --> UpdateUser["Update user plan"]
UpdateUser --> ActivatePlan["Call assignPlan() method"]
ActivatePlan --> UpdateLimits["Update user, customer, vendor limits"]
UpdateLimits --> CreateOrder["Create order record"]
CreateOrder --> SendConfirmation["Send confirmation to user"]
SendConfirmation --> CompleteWorkflow["Workflow complete"]
ShowFailure --> OfferRetry["Offer retry options"]
OfferRetry --> ReturnToForm["Return to payment form"]
```

The payment confirmation process includes several validation steps to ensure the integrity of the transaction. Once payment is confirmed, the system updates the user's plan, adjusts resource limits, and creates an order record to document the transaction. Users receive confirmation of their successful subscription through email and in-app notifications.

**Diagram sources**
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L150-L250)
- [User.php](file://app/Models/User.php#L200-L300)

## Common Issues and Error Handling

The subscription workflow in ERPGo SaaS includes comprehensive error handling for common issues that may arise during the subscription process. These include failed payments, pending subscriptions, and synchronization issues between payment status and plan activation.

```mermaid
flowchart TD
IssueDetection["Detect subscription issue"] --> IssueType{"Issue type?"}
IssueType --> FailedPayment["Failed payment"]
FailedPayment --> RetryOptions["Offer retry options"]
RetryOptions --> UpdatePaymentMethod["Update payment method"]
UpdatePaymentMethod --> RetryPayment["Retry payment"]
RetryPayment --> Success{"Payment successful?"}
Success --> |Yes| ActivatePlan["Activate plan"]
Success --> |No| Escalate["Escalate to support"]
IssueType --> PendingSubscription["Pending subscription"]
PendingSubscription --> CheckStatus["Check payment gateway status"]
CheckStatus --> Status{"Payment confirmed?"}
Status --> |Yes| CompleteActivation["Complete plan activation"]
Status --> |No| NotifyUser["Notify user of pending status"]
NotifyUser --> WaitAndRetry["Wait and retry status check"]
IssueType --> SyncIssue["Synchronization issue"]
SyncIssue --> VerifyRecords["Verify database records"]
VerifyRecords --> CompareStatus{"Payment and plan status match?"}
CompareStatus --> |Yes| ResolveIssue["Issue resolved"]
CompareStatus --> |No| ManualSync["Perform manual synchronization"]
ManualSync --> UpdateRecords["Update database records"]
UpdateRecords --> ConfirmSync["Confirm synchronization complete"]
IssueType --> TrialExpired["Trial expired"]
TrialExpired --> NotifyUserTrial["Notify user of expiration"]
NotifyUserTrial --> OfferPlans["Offer available plans"]
OfferPlans --> SelectNewPlan["Select and purchase new plan"]
```

The system handles failed payments by providing users with options to retry the payment or update their payment method. For pending subscriptions, the system periodically checks the payment gateway status to determine if the payment has been confirmed. Synchronization issues between payment status and plan activation are resolved through manual synchronization processes that verify and update database records.

**Diagram sources**
- [PlanController.php](file://app/Http/Controllers/PlanController.php#L400-L428)
- [User.php](file://app/Models/User.php#L250-L300)

## Conclusion
The subscription workflow in ERPGo SaaS provides a comprehensive system for managing user plans and subscriptions. The workflow begins with plan selection through user-friendly interfaces and proceeds through payment processing or administrator approval, depending on the organization's configuration. The core of the system is the `assignPlan()` method in the User model, which handles the logic for assigning plans and updating user permissions and limits. The PlanController orchestrates the entire process, integrating with multiple payment gateways and managing the plan request system for organizations that require approval workflows. The system includes robust error handling for common issues such as failed payments, pending subscriptions, and synchronization problems, ensuring a reliable subscription management experience for both users and administrators.