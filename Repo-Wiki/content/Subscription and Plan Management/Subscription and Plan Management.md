# Subscription and Plan Management

<cite>
**Referenced Files in This Document**  
- [Plan.php](file://app/Models/Plan.php)
- [User.php](file://app/Models/User.php)
- [PlanRequest.php](file://app/Models/PlanRequest.php)
- [create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php)
- [add_trial_plan_to_users.php](file://database/migrations/2024_01_01_120241_add_trial_plan_to_users.php)
- [create_plan_requests_table.php](file://database/migrations/2021_09_10_165514_create_plan_requests_table.php)
- [PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php)
</cite>

## Table of Contents
1. [Plan Model Structure](#plan-model-structure)  
2. [Subscription Workflow](#subscription-workflow)  
3. [Feature Access Control](#feature-access-control)  
4. [Trial Period Handling](#trial-period-handling)  
5. [Plan Request System](#plan-request-system)  
6. [assignPlan Method Implementation](#assignplan-method-implementation)  
7. [Common Subscription Scenarios](#common-subscription-scenarios)  

## Plan Model Structure

The `Plan` model defines the structure of available subscription plans in ERPGo SaaS. Each plan includes attributes that control user limits, feature access, pricing, and duration. The database schema for the `plans` table is defined in `create_plans_table.php`, with additional trial-related fields added later via migration.

Key attributes of the Plan model include:
- **name**: Name of the plan (e.g., "Free Plan")
- **price**: Monthly or annual price in decimal format
- **duration**: Subscription period (`lifetime`, `month`, `year`)
- **max_users**: Maximum number of active users allowed
- **max_customers**: Maximum number of customers
- **max_venders**: Maximum number of vendors
- **max_clients**: Maximum number of clients
- **storage_limit**: Storage quota in MB
- **feature flags**: Boolean indicators for module access (`crm`, `hrm`, `account`, `project`, `pos`, `chatgpt`)

Special values like `-1` indicate unlimited access for certain limits.

```mermaid
classDiagram
class Plan {
+string name
+decimal price
+string duration
+integer max_users
+integer max_customers
+integer max_venders
+integer max_clients
+float storage_limit
+integer crm
+integer hrm
+integer account
+integer project
+integer pos
+integer chatgpt
+text description
+string image
+timestamp created_at
+timestamp updated_at
}
```

**Diagram sources**  
- [create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php#L15-L40)

**Section sources**  
- [Plan.php](file://app/Models/Plan.php#L6-L25)

## Subscription Workflow

The subscription workflow begins with plan selection through the UI, typically handled via the `PricingPlanController`. Once a user selects a plan, they proceed to payment processing using one of the supported gateways (e.g., Xendit, PayTab, Coingate). Upon successful payment, the system activates the plan by updating the user's record with the new plan ID and expiration date.

The activation process involves:
1. Validating the selected plan exists
2. Processing payment through the configured gateway
3. Updating the user's `plan` field
4. Setting the `plan_expire_date` based on duration
5. Enforcing user, customer, vendor, and client limits
6. Activating or deactivating features based on plan permissions

This entire flow ensures seamless transition from free to paid tiers while maintaining data integrity and access control.

**Section sources**  
- [User.php](file://app/Models/User.php#L200-L250)
- [Plan.php](file://app/Models/Plan.php#L45-L50)

## Feature Access Control

ERPGo SaaS uses a feature flag system within the Plan model to enable or disable functionality based on the assigned subscription. Each core module (CRM, HRM, Accounting, Project, POS, ChatGPT) is controlled by an integer field in the `plans` table that acts as a boolean switch (0 = disabled, 1 = enabled).

At runtime, the application checks the current user's assigned plan and evaluates these flags to determine which modules should be accessible. This is implemented through relationships between the `User` and `Plan` models, allowing dynamic UI rendering and route protection based on subscription level.

For example, if a plan has `project = 0`, the project management module will be hidden from the user interface and API endpoints will return unauthorized responses when accessed.

```mermaid
flowchart TD
Start([User Login]) --> CheckPlan["Check Assigned Plan"]
CheckPlan --> GetPlanDetails["Retrieve Plan Feature Flags"]
GetPlanDetails --> EnableCRM{"CRM Enabled?"}
EnableCRM --> |Yes| ShowCRM["Show CRM Module"]
EnableCRM --> |No| HideCRM["Hide CRM Module"]
GetPlanDetails --> EnableHRM{"HRM Enabled?"}
EnableHRM --> |Yes| ShowHRM["Show HRM Module"]
EnableHRM --> |No| HideHRM["Hide HRM Module"]
GetPlanDetails --> EnableAccount{"Accounting Enabled?"}
EnableAccount --> |Yes| ShowAccount["Show Accounting Module"]
EnableAccount --> |No| HideAccount["Hide Accounting Module"]
GetPlanDetails --> EnableProject{"Project Enabled?"}
EnableProject --> |Yes| ShowProject["Show Project Module"]
EnableProject --> |No| HideProject["Hide Project Module"]
GetPlanDetails --> EnablePOS{"POS Enabled?"}
EnablePOS --> |Yes| ShowPOS["Show POS Module"]
EnablePOS --> |No| HidePOS["Hide POS Module"]
GetPlanDetails --> EnableChatGPT{"ChatGPT Enabled?"}
EnableChatGPT --> |Yes| ShowChatGPT["Show ChatGPT Module"]
EnableChatGPT --> |No| HideChatGPT["Hide ChatGPT Module"]
```

**Diagram sources**  
- [Plan.php](file://app/Models/Plan.php#L15-L25)
- [User.php](file://app/Models/User.php#L190-L195)

**Section sources**  
- [Plan.php](file://app/Models/Plan.php#L15-L25)

## Trial Period Handling

Trial periods are managed through two key database fields added via migrations: `trial_days` in the `plans` table and `trial_expire_date` in the `users` table. The `trial_days` attribute specifies the number of days a user can access the plan features before requiring payment.

When a user signs up for a plan with a trial, the system:
1. Sets the `trial_plan` field to the selected plan ID
2. Calculates the `trial_expire_date` by adding `trial_days` to the current date
3. Grants full access to plan features during the trial period
4. Automatically restricts access upon expiration unless a paid plan is activated

The trial mechanism allows new users to experience premium features before committing to a purchase, improving conversion rates while maintaining control over unauthorized usage.

```mermaid
classDiagram
class Plan {
+integer trial_days
}
class User {
+integer trial_plan
+date trial_expire_date
}
User --> Plan : "has trial of"
```

**Diagram sources**  
- [add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php)
- [add_trial_plan_to_users.php](file://database/migrations/2024_01_01_120241_add_trial_plan_to_users.php)

**Section sources**  
- [add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php)
- [add_trial_plan_to_users.php](file://database/migrations/2024_01_01_120241_add_trial_plan_to_users.php)

## Plan Request System

The plan request system allows users to request upgrades or downgrades between subscription tiers. This is facilitated by the `PlanRequest` model and associated database table created in `create_plan_requests_table.php`.

When a user requests a plan change:
1. A record is created in the `plan_requests` table with `user_id`, `plan_id`, and `duration`
2. The user's `requested_plan` field is updated to reflect the pending change
3. Administrators can review and approve/reject requests
4. Upon approval, the `assignPlan` method is called to activate the new plan

This system provides a controlled workflow for plan modifications, ensuring proper auditing and administrative oversight before changes take effect.

```mermaid
classDiagram
class PlanRequest {
+integer user_id
+integer plan_id
+string duration
+timestamp created_at
+timestamp updated_at
}
class User {
+integer requested_plan
}
class Plan {
+string duration
}
PlanRequest --> User : "belongs to"
PlanRequest --> Plan : "requests"
User --> PlanRequest : "has"
```

**Diagram sources**  
- [PlanRequest.php](file://app/Models/PlanRequest.php#L6-L10)
- [create_plan_requests_table.php](file://database/migrations/2021_09_10_165514_create_plan_requests_table.php)

**Section sources**  
- [PlanRequest.php](file://app/Models/PlanRequest.php)
- [create_plan_requests_table.php](file://database/migrations/2021_09_10_165514_create_plan_requests_table.php)

## assignPlan Method Implementation

The `assignPlan` method in the `User` model handles the core logic for assigning a new subscription plan to a user. It takes a `planID` parameter and optionally a `company_id` for multi-tenant scenarios.

Key steps in the method:
1. Retrieves the target plan from the database
2. Updates the user's `plan` field and clears trial status if applicable
3. Sets `plan_expire_date` based on plan duration (`month`, `year`, or `lifetime`)
4. Iterates through associated users, customers, vendors, and clients
5. Applies limits by activating/deactivating records based on `max_*` constraints
6. Returns success status or error if plan is invalid

The method enforces plan limits by deactivating excess entities when limits are exceeded, ensuring compliance with subscription terms.

```mermaid
sequenceDiagram
participant User as "User Model"
participant Plan as "Plan Model"
participant DB as "Database"
User->>User : assignPlan(planID)
User->>Plan : find(planID)
Plan-->>User : Return Plan Object
User->>User : Validate Plan Exists
alt Plan Valid
User->>User : Update plan ID
User->>User : Clear trial_expire_date
User->>User : Set plan_expire_date
User->>DB : Fetch associated Users
DB-->>User : User List
User->>User : Apply max_users limit
User->>DB : Fetch Clients
DB-->>User : Client List
User->>User : Apply max_clients limit
User->>DB : Fetch Customers
DB-->>User : Customer List
User->>User : Apply max_customers limit
User->>DB : Fetch Venders
DB-->>User : Vender List
User->>User : Apply max_venders limit
User-->>User : Return Success
else Plan Invalid
User-->>User : Return Error
end
```

**Diagram sources**  
- [User.php](file://app/Models/User.php#L200-L250)

**Section sources**  
- [User.php](file://app/Models/User.php#L200-L250)

## Common Subscription Scenarios

### Free to Paid Upgrade
When a user upgrades from the Free Plan to a paid tier:
- Payment is processed through the selected gateway
- `assignPlan` is called with the new plan ID
- `plan_expire_date` is set based on duration
- All feature modules are enabled according to the new plan
- User limits are enforced by deactivating excess records if necessary

### Trial Expiration
Upon trial expiration:
- System checks `trial_expire_date` against current date
- If expired, access to premium features is revoked
- User is prompted to select and pay for a plan
- Data remains intact but access is restricted until payment

### Plan Downgrade
When downgrading plans:
- The system checks current usage against new limits
- Excess users, customers, vendors, or clients are deactivated
- Disabled features are hidden from the UI
- Existing data is preserved but creation/access is restricted

### Lifetime Plan Activation
For lifetime plans:
- No `plan_expire_date` is set (null value)
- Permanent access to all enabled features
- Limits still apply based on `max_*` values
- Cannot be changed without administrative intervention

These scenarios ensure consistent behavior across different subscription states while maintaining data integrity and business rules.

**Section sources**  
- [User.php](file://app/Models/User.php#L200-L250)
- [Plan.php](file://app/Models/Plan.php)
- [PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php)