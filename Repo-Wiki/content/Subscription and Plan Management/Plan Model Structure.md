# Plan Model Structure

<cite>
**Referenced Files in This Document**   
- [Plan.php](file://app/Models/Plan.php)
- [User.php](file://app/Models/User.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2023_12_29_111111_add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php)
- [PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php)
- [index.blade.php](file://resources/views/plan/index.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Database Schema](#database-schema)
3. [Field Descriptions](#field-descriptions)
4. [Relationship with User Model](#relationship-with-user-model)
5. [Feature Access Control](#feature-access-control)
6. [Plan Tier Examples](#plan-tier-examples)
7. [Common Configuration Issues](#common-configuration-issues)
8. [Conclusion](#conclusion)

## Introduction
The Plan model in ERPGo SaaS is a core component that defines subscription tiers and controls access to system features. It enables the platform to offer tiered service levels by limiting user counts, storage, and functionality based on subscription plans. This document provides a comprehensive overview of the Plan model structure, its fields, relationships, and role in feature management.

**Section sources**
- [Plan.php](file://app/Models/Plan.php#L1-L71)

## Database Schema
The Plan model corresponds to the `plans` database table, which stores subscription plan configurations. The schema was initially created in 2019 and later extended to support trial functionality. The table structure includes fields for pricing, duration, user limits, storage, and boolean flags that control feature access across the ERP system.

```mermaid
erDiagram
PLANS {
bigint id PK
string name UK
decimal price
string duration
integer max_users
integer max_customers
integer max_venders
integer max_clients
float storage_limit
integer crm
integer hrm
integer account
integer project
integer pos
integer chatgpt
text description
string image
integer trial
integer trial_days
timestamps timestamps
}
USERS {
bigint id PK
string type
integer plan FK
datetime plan_expire_date
datetime trial_expire_date
}
PLANS ||--o{ USERS : "has many"
```

**Diagram sources**
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php#L10-L35)
- [2023_12_29_111111_add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php#L10-L15)

## Field Descriptions
The Plan model contains several key fields that define subscription characteristics and capabilities:

- **name**: String field (100 characters) that uniquely identifies the plan (e.g., "Free Plan", "Premium Plan")
- **price**: Decimal field (15,2) representing the subscription cost, with default value of 0.00
- **duration**: String field (100 characters) indicating billing cycle ("lifetime", "month", "year")
- **max_users**: Integer limit on the number of users allowed in the organization
- **max_employees**: Not present in current schema; employee limits are likely managed separately
- **image**: String field storing the filename of the plan's visual representation
- **enable_chatgpt**: Represented by `chatgpt` field - integer flag (0/1) enabling AI features
- **enable_domain**: Not directly present; domain management appears to be handled outside this model
- **enable_owndomain**: Not directly present in current schema
- **enable_landingpage**: Not directly present; landing page functionality is managed by separate module
- **enable_custdomain**: Not directly present in current schema
- **enable_email**: Not directly present as a boolean; email functionality appears to be universally available
- **enable_subdomain**: Not directly present; subdomain management is likely handled by routing configuration
- **enable_slug**: Not directly present in current schema
- **trial_days**: Integer field specifying the number of days in the trial period

The model also includes additional fields not explicitly mentioned in the objective:
- **max_customers**: Limit on customer records
- **max_venders**: Limit on vendor records
- **max_clients**: Limit on client accounts
- **storage_limit**: Float value in MB for file storage quota
- **description**: Text field for plan details
- **trial**: Integer flag (0/1) indicating if trial is available

**Section sources**
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php#L10-L35)
- [2023_12_29_111111_add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php#L10-L15)
- [Plan.php](file://app/Models/Plan.php#L5-L25)

## Relationship with User Model
The Plan model maintains a one-to-many relationship with the User model through the `plan_id` foreign key (stored as `plan` in the users table). This relationship enables the system to assign subscription plans to company accounts and enforce plan-specific limitations.

When a user is assigned to a plan, the system automatically enforces user, customer, vendor, and client limits by activating or deactivating associated accounts based on the plan's constraints. The User model includes methods like `assignPlan()` that handle this logic, updating the `plan_expire_date` based on the plan's duration and managing active status for associated users.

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
+string image
+integer trial
+integer trial_days
}
class User {
+string type
+integer plan
+datetime plan_expire_date
+datetime trial_expire_date
+assignPlan(planID)
+getPlan()
+currentPlan()
}
User "1" -- "0..*" Plan : has plan
```

**Diagram sources**
- [Plan.php](file://app/Models/Plan.php#L1-L71)
- [User.php](file://app/Models/User.php#L1-L799)

## Feature Access Control
The Plan model controls feature access through integer-based boolean flags (0/1) that enable or disable specific ERP modules. These flags are checked throughout the application to determine whether a company has access to particular functionality.

Key feature flags include:
- **crm**: Enables Customer Relationship Management module
- **hrm**: Enables Human Resource Management module
- **account**: Enables Accounting module
- **project**: Enables Project Management module
- **pos**: Enables Point of Sale module
- **chatgpt**: Enables AI-powered features

The system uses these flags to conditionally display UI elements and restrict access to functionality. For example, in the plan listing view, features are shown with green checkmarks when enabled (value = 1) and red X marks when disabled (value = 0).

```mermaid
flowchart TD
A[User Accesses Feature] --> B{Check Plan Flag}
B --> |Enabled| C[Grant Access]
B --> |Disabled| D[Show Upgrade Prompt]
E[Admin Views Plan] --> F[Display Feature Status]
F --> G[Green Checkmark if 1]
F --> H[Red X if 0]
```

**Diagram sources**
- [index.blade.php](file://resources/views/plan/index.blade.php#L120-L134)
- [Plan.php](file://app/Models/Plan.php#L5-L25)

## Plan Tier Examples
The system demonstrates a tiered approach to feature access through its plan structure. The Free Plan, as defined in the seeder, provides a baseline set of features:

```php
Plan::create([
    'name' => 'Free Plan',
    'price' => 0,
    'duration' => 'lifetime',
    'max_users' => 5,
    'max_customers' => 5,
    'max_venders' => 5,
    'max_clients' => 5,
    'storage_limit' => 1024,
    'crm' => 1,
    'hrm' => 1,
    'account' => 1,
    'project' => 1,
    'pos' => 1,
    'chatgpt' => 1,
    'image' => 'free_plan.png',
]);
```

This configuration shows that even the free tier includes access to core modules (CRM, HRM, Accounting, Project, POS, and ChatGPT), but with strict limits on users and storage. Higher-tier plans would likely increase these limits and potentially add premium features not available in the free version.

**Section sources**
- [PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php#L10-L35)

## Common Configuration Issues
Several common configuration issues may arise when managing the Plan model:

1. **Missing Trial Fields**: If the `trial` and `trial_days` columns are not present, trial functionality will not work. This can be resolved by running the migration `2023_12_29_111111_add_trial_days_to_plans.php`.

2. **Plan Assignment Failures**: When assigning plans, ensure the plan ID exists. The `assignPlan()` method returns an error if the plan has been deleted.

3. **User Limit Enforcement**: After changing a plan's `max_users` value, existing users may exceed the new limit. The system automatically deactivates excess users, but administrators should be notified.

4. **Feature Flag Inconsistencies**: Ensure all feature flags (crm, hrm, etc.) are properly set to 0 or 1. Null values may cause unexpected behavior.

5. **Storage Limit Issues**: The `storage_limit` field is in MB, but the UI may display it differently. Ensure consistent unit handling throughout the application.

6. **Duration Handling**: The `duration` field accepts "lifetime", "month", or "year" values. Invalid values will prevent proper plan expiration calculation.

**Section sources**
- [Plan.php](file://app/Models/Plan.php#L1-L71)
- [User.php](file://app/Models/User.php#L1-L799)
- [2023_12_29_111111_add_trial_days_to_plans.php](file://database/migrations/2023_12_29_111111_add_trial_days_to_plans.php#L10-L15)

## Conclusion
The Plan model in ERPGo SaaS serves as the foundation for the platform's subscription management system. It effectively controls access to features through boolean flags while enforcing limits on users, customers, vendors, and storage. The model's relationship with the User model enables comprehensive subscription management, allowing the system to scale from free tiers to premium offerings. By understanding the schema and its relationships, developers can effectively configure and extend the platform's subscription capabilities.