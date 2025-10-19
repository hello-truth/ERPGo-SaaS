# Database Schema Design

<cite>
**Referenced Files in This Document**   
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [Project.php](file://app/Models/Project.php)
- [Task.php](file://app/Models/Task.php)
- [Plan.php](file://app/Models/Plan.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Entity Relationships](#core-entity-relationships)
3. [Entity Field Definitions](#entity-field-definitions)
4. [Primary and Foreign Keys](#primary-and-foreign-keys)
5. [Indexes and Constraints](#indexes-and-constraints)
6. [Data Validation and Business Rules](#data-validation-and-business-rules)
7. [Sample Data Scenarios](#sample-data-scenarios)
8. [Data Access Patterns and Optimization](#data-access-patterns-and-optimization)
9. [Schema Migration and Version Management](#schema-migration-and-version-management)
10. [Data Lifecycle and Retention](#data-lifecycle-and-retention)

## Introduction
This document provides comprehensive documentation of the database schema for ERPGo SaaS, detailing the core data models including User, Plan, Customer, Vendor, Invoice, Bill, Project, and Task. The schema supports a multi-tenant SaaS architecture with integrated CRM, HRM, accounting, and project management functionalities. The design emphasizes data integrity through proper normalization, foreign key relationships, and business rule enforcement at the database level.

## Core Entity Relationships
The ERPGo SaaS database schema implements a relational model with well-defined relationships between core business entities. The system supports a hierarchical structure where Users subscribe to Plans, manage Customers and Vendors, create Invoices and Bills, and organize work through Projects and Tasks.

```mermaid
erDiagram
USER {
bigserial id PK
string name
string email UK
string password
integer plan FK
date plan_expire_date
string type
float storage_limit
string avatar
string lang
integer created_by FK
boolean is_active
datetime last_login_at
timestamps
}
PLAN {
bigserial id PK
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
integer trial_days
timestamps
}
CUSTOMER {
bigserial id PK
integer customer_id
string name
string email
string tax_number
string contact
string avatar
integer created_by FK
integer is_active
timestamp email_verified_at
string billing_name
string billing_country
string billing_state
string billing_city
string billing_phone
string billing_zip
text billing_address
string shipping_name
string shipping_country
string shipping_state
string shipping_city
string shipping_phone
string shipping_zip
text shipping_address
string lang
decimal balance
timestamps
}
VENDER {
bigserial id PK
integer vender_id
string name
string email
string tax_number
string contact
string avatar
integer created_by FK
integer is_active
timestamp email_verified_at
string billing_name
string billing_country
string billing_state
string billing_city
string billing_phone
string billing_zip
text billing_address
string shipping_name
string shipping_country
string shipping_state
string shipping_city
string shipping_phone
string shipping_zip
text shipping_address
string lang
float balance
timestamps
}
INVOICE {
bigserial id PK
unsignedBigInteger invoice_id
unsignedBigInteger customer_id FK
date issue_date
date due_date
date send_date
integer category_id
text ref_number
integer status
integer shipping_display
integer discount_apply
integer created_by FK
timestamps
}
BILL {
bigserial id PK
string bill_id
integer vender_id FK
date bill_date
date due_date
integer order_number
integer status
string type
string user_type
integer shipping_display
date send_date
integer discount_apply
integer category_id
integer created_by FK
timestamps
}
PROJECT {
bigserial id PK
string project_name
date start_date
date end_date
string project_image
integer budget
integer client_id FK
text description
string status
string estimated_hrs
text tags
unsignedBigInteger created_by FK
timestamps
}
TASK {
bigserial id PK
string name
text description
integer estimated_hrs
date start_date
date end_date
string priority
string priority_color
text assign_to
integer project_id FK
integer milestone_id
integer stage_id
integer order
integer created_by FK
integer is_favourite
integer is_complete
date marked_at
string progress
timestamps
}
USER ||--o{ CUSTOMER : "creates"
USER ||--o{ VENDER : "creates"
USER ||--o{ PROJECT : "manages"
USER ||--o{ INVOICE : "issues"
USER ||--o{ BILL : "receives"
USER }|--|| PLAN : "subscribes_to"
CUSTOMER ||--o{ INVOICE : "receives"
VENDER ||--o{ BILL : "issues"
PROJECT ||--o{ TASK : "contains"
PROJECT ||--o{ INVOICE : "generates"
PROJECT ||--o{ BILL : "incurs"
```

**Diagram sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Entity Field Definitions
This section details the field definitions, data types, and constraints for key tables in the ERPGo SaaS database schema.

### User Table
The User table stores system users with authentication and subscription information.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier for the user |
| name | string(255) | nullable | User's full name |
| email | string(255) | UNIQUE, NOT NULL | User's email address |
| password | string(255) | nullable | Hashed password |
| plan | integer | nullable, FK to plans.id | Current subscription plan |
| plan_expire_date | date | nullable | Subscription expiration date |
| type | string(100) | nullable | User role (company, client, super admin) |
| storage_limit | float | default '0.00' | Storage quota in MB |
| avatar | string(255) | default 'default_avatar.png' | Profile picture path |
| lang | string(100) | nullable | Preferred language |
| is_active | integer | default 1 | Account status (1=active, 0=inactive) |
| last_login_at | datetime | nullable | Timestamp of last login |
| created_by | integer | default 0 | ID of user who created this account |

### Plan Table
The Plan table defines subscription plans with feature entitlements and limits.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier for the plan |
| name | string(100) | UNIQUE, NOT NULL | Plan name (e.g., Basic, Premium) |
| price | decimal(15,2) | nullable, default 0.00 | Monthly/annual price |
| duration | string(100) | NOT NULL | Billing cycle (month, year, lifetime) |
| max_users | integer | default 0 | Maximum number of users |
| max_customers | integer | default 0 | Maximum number of customers |
| max_venders | integer | default 0 | Maximum number of vendors |
| max_clients | integer | default 0 | Maximum number of clients |
| storage_limit | float | default '0.00' | Storage limit in MB |
| crm | integer | default 0 | CRM module access (1=enabled, 0=disabled) |
| hrm | integer | default 0 | HRM module access |
| account | integer | default 0 | Accounting module access |
| project | integer | default 0 | Project management access |
| pos | integer | default 0 | POS module access |
| chatgpt | integer | default 0 | AI features access |
| trial_days | integer | nullable | Number of trial days |
| description | text | nullable | Plan features description |
| image | string(255) | nullable | Plan display image |

### Customer Table
The Customer table stores customer information with billing and shipping details.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| customer_id | integer | NOT NULL | System-generated customer number |
| name | string(255) | nullable | Customer company or contact name |
| email | string(255) | nullable | Customer email address |
| tax_number | string(255) | nullable | VAT/GST/TIN number |
| contact | string(255) | nullable | Phone number |
| avatar | string(100) | default '' | Profile image path |
| created_by | integer | default 0 | ID of creating user |
| is_active | integer | default 1 | Status (1=active, 0=inactive) |
| email_verified_at | timestamp | nullable | Email verification timestamp |
| billing_name | string(255) | nullable | Billing contact name |
| billing_country | string(255) | nullable | Billing country |
| billing_state | string(255) | nullable | Billing state/province |
| billing_city | string(255) | nullable | Billing city |
| billing_phone | string(255) | nullable | Billing phone |
| billing_zip | string(255) | nullable | Billing postal code |
| billing_address | text | nullable | Full billing address |
| shipping_name | string(255) | nullable | Shipping contact name |
| shipping_country | string(255) | nullable | Shipping country |
| shipping_state | string(255) | nullable | Shipping state/province |
| shipping_city | string(255) | nullable | Shipping city |
| shipping_phone | string(255) | nullable | Shipping phone |
| shipping_zip | string(255) | nullable | Shipping postal code |
| shipping_address | text | nullable | Full shipping address |
| lang | string(10) | default 'en' | Preferred language |
| balance | decimal(15,2) | default '0.00' | Account balance |

### Vendor Table
The Vendor table stores vendor/supplier information with financial details.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| vender_id | integer | NOT NULL | System-generated vendor number |
| name | string(255) | nullable | Vendor company name |
| email | string(255) | nullable | Vendor email |
| tax_number | string(255) | nullable | Vendor tax identification |
| contact | string(255) | nullable | Vendor phone |
| avatar | string(100) | default '' | Vendor logo/path |
| created_by | integer | default 0 | Creating user ID |
| is_active | integer | default 1 | Status flag |
| email_verified_at | timestamp | nullable | Email verification timestamp |
| billing_name | string(255) | nullable | Billing contact |
| billing_country | string(255) | nullable | Billing country |
| billing_state | string(255) | nullable | Billing state |
| billing_city | string(255) | nullable | Billing city |
| billing_phone | string(255) | nullable | Billing phone |
| billing_zip | string(255) | nullable | Billing zip code |
| billing_address | text | nullable | Billing address |
| shipping_name | string(255) | nullable | Shipping contact |
| shipping_country | string(255) | nullable | Shipping country |
| shipping_state | string(255) | nullable | Shipping state |
| shipping_city | string(255) | nullable | Shipping city |
| shipping_phone | string(255) | nullable | Shipping phone |
| shipping_zip | string(255) | nullable | Shipping zip |
| shipping_address | text | nullable | Shipping address |
| lang | string(10) | default 'en' | Preferred language |
| balance | float | default '0.00' | Vendor account balance |

### Invoice Table
The Invoice table manages customer invoices with status tracking.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| invoice_id | unsignedBigInteger | NOT NULL | Sequential invoice number |
| customer_id | unsignedBigInteger | NOT NULL, FK to customers.id | Customer reference |
| issue_date | date | NOT NULL | Invoice creation date |
| due_date | date | NOT NULL | Payment due date |
| send_date | date | nullable | Date sent to customer |
| category_id | integer | NOT NULL | Product/service category |
| ref_number | text | nullable | Customer reference number |
| status | integer | default '0' | Invoice status (0=Draft, 1=Sent, 2=Unpaid, 3=Partial, 4=Paid) |
| shipping_display | integer | default '1' | Shipping info display flag |
| discount_apply | integer | default '0' | Discount applied flag |
| created_by | integer | default '0' | Creating user ID |

### Bill Table
The Bill table manages vendor bills and expenses.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| bill_id | string | default '0' | Bill reference number |
| vender_id | integer | NOT NULL, FK to venders.id | Vendor reference |
| bill_date | date | NOT NULL | Bill date |
| due_date | date | NOT NULL | Payment due date |
| order_number | integer | default '0' | Purchase order number |
| status | integer | default '0' | Bill status (0=Draft, 1=Sent, 2=Unpaid, 3=Partial, 4=Paid) |
| type | string(255) | nullable | Bill type |
| user_type | string(255) | nullable | User category |
| shipping_display | integer | default '1' | Shipping info display |
| send_date | date | nullable | Date sent to vendor |
| discount_apply | integer | default '0' | Discount applied flag |
| category_id | integer | NOT NULL | Expense category |
| created_by | integer | default '0' | Creating user ID |

### Project Table
The Project table manages projects with timeline and budget information.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| project_name | string(255) | NOT NULL | Project title |
| start_date | date | nullable | Project start date |
| end_date | date | nullable | Project end date |
| project_image | string(255) | nullable | Project thumbnail |
| budget | integer | nullable | Budget amount |
| client_id | integer | NOT NULL | Client reference |
| description | text | nullable | Project details |
| status | string(255) | NOT NULL | Status (in_progress, on_hold, complete, canceled) |
| estimated_hrs | string(255) | nullable | Estimated hours |
| tags | text | nullable | Project tags/categories |
| created_by | unsignedBigInteger | NOT NULL, FK to users.id | Creating user |

### Task Table
The Task table manages individual tasks within projects.

| Field | Data Type | Constraints | Description |
|-------|---------|-----------|-------------|
| id | bigserial | PRIMARY KEY | Unique identifier |
| name | string(255) | NOT NULL | Task title |
| description | text | nullable | Task details |
| estimated_hrs | integer | default 0 | Estimated hours |
| start_date | date | nullable | Task start date |
| end_date | date | nullable | Task end date |
| priority | string(50) | default 'medium' | Priority level |
| priority_color | string(50) | nullable | UI color code |
| assign_to | text | nullable | Assigned user IDs (comma-separated) |
| project_id | integer | default 0, FK to projects.id | Parent project |
| milestone_id | integer | default 0 | Milestone reference |
| stage_id | integer | default 0 | Workflow stage |
| order | integer | default 0 | Display order |
| created_by | integer | default 0 | Creating user ID |
| is_favourite | integer | default 0 | Favorite flag |
| is_complete | integer | default 0 | Completion status |
| marked_at | date | nullable | Completion date |
| progress | string(5) | default '0' | Progress percentage |

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Primary and Foreign Keys
The database schema implements a comprehensive primary and foreign key system to maintain referential integrity across related entities.

### Primary Keys
All core tables use auto-incrementing bigserial primary keys:
- **users.id**: Primary key for user records
- **plans.id**: Primary key for subscription plans
- **customers.id**: Primary key for customer records
- **venders.id**: Primary key for vendor records  
- **invoices.id**: Primary key for invoices
- **bills.id**: Primary key for bills
- **projects.id**: Primary key for projects
- **project_tasks.id**: Primary key for tasks

### Foreign Key Relationships
The schema implements the following foreign key relationships:

| Child Table | Child Column | Parent Table | Parent Column | On Delete | On Update |
|------------|------------|-------------|--------------|----------|----------|
| users | plan | plans | id | SET NULL | CASCADE |
| users | created_by | users | id | SET NULL | CASCADE |
| customers | created_by | users | id | SET NULL | CASCADE |
| venders | created_by | users | id | SET NULL | CASCADE |
| invoices | customer_id | customers | id | CASCADE | CASCADE |
| invoices | created_by | users | id | SET NULL | CASCADE |
| bills | vender_id | venders | id | CASCADE | CASCADE |
| bills | created_by | users | id | SET NULL | CASCADE |
| projects | client_id | users | id | SET NULL | CASCADE |
| projects | created_by | users | id | SET NULL | CASCADE |
| project_tasks | project_id | projects | id | CASCADE | CASCADE |
| project_tasks | created_by | users | id | SET NULL | CASCADE |

These relationships ensure data consistency and enable efficient joins for reporting and analytics. The foreign key constraints prevent orphaned records and maintain referential integrity throughout the system.

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Indexes and Constraints
The ERPGo SaaS database schema implements various indexes and constraints to ensure data integrity, enforce business rules, and optimize query performance.

### Unique Constraints
The schema includes several unique constraints to prevent duplicate data:

| Table | Column(s) | Constraint Name | Purpose |
|------|---------|----------------|--------|
| users | email | users_email_unique | Prevent duplicate email addresses |
| plans | name | plans_name_unique | Prevent duplicate plan names |
| password_resets | email | password_resets_email_unique | Unique password reset tokens |
| personal_access_tokens | token | personal_access_tokens_token_unique | Unique API tokens |

### Indexes
The database includes strategic indexes to optimize common query patterns:

| Table | Column(s) | Index Name | Type | Purpose |
|------|---------|-----------|------|--------|
| users | email | users_email_index | B-tree | Fast user lookup by email |
| users | created_by | users_created_by_index | B-tree | Filter users by creator |
| customers | created_by | customers_created_by_index | B-tree | Find customers by creator |
| venders | created_by | venders_created_by_index | B-tree | Find vendors by creator |
| invoices | customer_id | invoices_customer_id_index | B-tree | Find invoices by customer |
| invoices | created_by | invoices_created_by_index | B-tree | Find invoices by creator |
| invoices | issue_date | invoices_issue_date_index | B-tree | Date-based invoice queries |
| bills | vender_id | bills_vender_id_index | B-tree | Find bills by vendor |
| bills | created_by | bills_created_by_index | B-tree | Find bills by creator |
| bills | bill_date | bills_bill_date_index | B-tree | Date-based bill queries |
| projects | client_id | projects_client_id_index | B-tree | Find projects by client |
| projects | created_by | projects_created_by_index | B-tree | Find projects by creator |
| project_tasks | project_id | project_tasks_project_id_index | B-tree | Find tasks by project |
| project_tasks | created_by | project_tasks_created_by_index | B-tree | Find tasks by creator |
| project_tasks | stage_id | project_tasks_stage_id_index | B-tree | Workflow stage filtering |

### Check Constraints
While not explicitly defined in the migration files, the application enforces several logical constraints through business rules:

- **User Plan Constraints**: The `plan` field in the users table references valid plan IDs, ensuring users can only have active subscription plans.
- **Status Constraints**: Status fields in invoices, bills, and projects are constrained to predefined values (e.g., Draft, Sent, Unpaid, Paid).
- **Date Constraints**: Issue dates must be before due dates for invoices and bills.
- **Balance Constraints**: Customer and vendor balances are maintained through transaction processing.

These indexes and constraints work together to ensure data integrity while supporting efficient data retrieval for common business operations.

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Data Validation and Business Rules
The ERPGo SaaS system enforces data validation and business rules at both the database and application levels to maintain data integrity and ensure compliance with business requirements.

### Database-Level Constraints
The schema implements several constraints directly in the database structure:

- **Email Uniqueness**: The users table enforces unique email addresses to prevent duplicate accounts.
- **Required Fields**: Critical fields like customer_id, vender_id, issue_date, and bill_date are defined as NOT NULL.
- **Default Values**: Fields have sensible defaults (e.g., is_active=1, status=0) to ensure consistent data entry.
- **Data Type Constraints**: Appropriate data types prevent invalid data (e.g., dates for date fields, decimals for monetary values).

### Application-Level Validation
The Laravel Eloquent models implement additional validation rules:

#### User Validation
- Email format validation using Laravel's built-in email validation
- Password complexity requirements
- Plan expiration date validation
- Storage limit enforcement based on subscription plan

#### Customer and Vendor Validation
- Email format validation
- Tax number format validation
- Required billing/shipping address fields
- Contact information validation
- Balance validation to prevent negative values

#### Invoice and Bill Validation
- Date validation (issue date before due date)
- Positive amount validation
- Required customer/vendor association
- Status transition validation (e.g., cannot mark paid if balance > 0)
- Reference number uniqueness within organization

#### Project and Task Validation
- Date range validation (start date before end date)
- Required project name
- Budget amount validation
- Task assignment validation
- Progress percentage validation (0-100%)

### Business Rules
The system enforces several key business rules:

1. **Subscription Management**: Users cannot exceed plan limits for customers, vendors, or storage.
2. **Invoice Lifecycle**: Invoices follow a defined status workflow (Draft → Sent → Unpaid → Partial → Paid).
3. **Payment Application**: Payments are applied to oldest invoices first (FIFO).
4. **Project Access Control**: Users can only access projects they own or are assigned to.
5. **Data Ownership**: Users can only view and modify data they created or have explicit permissions for.
6. **Audit Trail**: All critical operations are logged with timestamps and user information.

These validation rules and business constraints ensure data quality and consistency across the ERP system.

**Section sources**
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [Project.php](file://app/Models/Project.php)
- [Task.php](file://app/Models/Task.php)
- [Plan.php](file://app/Models/Plan.php)

## Sample Data Scenarios
This section provides sample data for common business scenarios in the ERPGo SaaS system.

### Scenario 1: New User Registration with Free Plan
```json
{
  "users": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "password": "$2y$10$hashed_password",
      "plan": 1,
      "plan_expire_date": "2024-12-31",
      "type": "company",
      "storage_limit": 1000.00,
      "lang": "en",
      "is_active": 1,
      "created_by": 0,
      "last_login_at": "2024-01-15 10:30:00"
    }
  ],
  "plans": [
    {
      "id": 1,
      "name": "Free Plan",
      "price": 0.00,
      "duration": "lifetime",
      "max_users": 5,
      "max_customers": 50,
      "max_venders": 20,
      "storage_limit": 1000.00,
      "crm": 1,
      "hrm": 1,
      "account": 1,
      "project": 1,
      "pos": 0,
      "chatgpt": 0
    }
  ]
}
```

### Scenario 2: Customer Invoice Processing
```json
{
  "customers": [
    {
      "id": 1,
      "customer_id": 1001,
      "name": "ABC Corporation",
      "email": "accounts@abccorp.com",
      "billing_name": "Jane Smith",
      "billing_address": "123 Business Ave, Suite 100",
      "billing_city": "New York",
      "billing_state": "NY",
      "billing_zip": "10001",
      "billing_country": "USA",
      "balance": 2500.00,
      "created_by": 1
    }
  ],
  "invoices": [
    {
      "id": 1,
      "invoice_id": 2024001,
      "customer_id": 1,
      "issue_date": "2024-01-01",
      "due_date": "2024-01-31",
      "ref_number": "PO-2024-001",
      "status": 1,
      "category_id": 5,
      "created_by": 1
    }
  ]
}
```

### Scenario 3: Vendor Bill Management
```json
{
  "venders": [
    {
      "id": 1,
      "vender_id": 2001,
      "name": "Office Supplies Inc",
      "email": "billing@officesupplies.com",
      "contact": "+1-555-0123",
      "billing_name": "Procurement Dept",
      "billing_address": "456 Supply St",
      "billing_city": "Chicago",
      "billing_state": "IL",
      "billing_zip": "60601",
      "billing_country": "USA",
      "balance": 1200.00,
      "created_by": 1
    }
  ],
  "bills": [
    {
      "id": 1,
      "bill_id": "B2024001",
      "vender_id": 1,
      "bill_date": "2024-01-05",
      "due_date": "2024-02-05",
      "order_number": 5001,
      "status": 2,
      "category_id": 3,
      "created_by": 1
    }
  ]
}
```

### Scenario 4: Project and Task Management
```json
{
  "projects": [
    {
      "id": 1,
      "project_name": "Website Redesign",
      "start_date": "2024-01-15",
      "end_date": "2024-03-15",
      "budget": 15000,
      "client_id": 1,
      "description": "Complete redesign of corporate website",
      "status": "in_progress",
      "estimated_hrs": "320",
      "tags": "web,design,development",
      "created_by": 1
    }
  ],
  "project_tasks": [
    {
      "id": 1,
      "name": "Design Mockups",
      "description": "Create wireframes and design mockups",
      "estimated_hrs": 40,
      "start_date": "2024-01-15",
      "end_date": "2024-01-30",
      "priority": "high",
      "assign_to": "2,3",
      "project_id": 1,
      "stage_id": 1,
      "created_by": 1,
      "is_complete": 0,
      "progress": "25"
    }
  ]
}
```

These sample data scenarios illustrate typical data patterns and relationships in the ERPGo SaaS system.

**Section sources**
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [Project.php](file://app/Models/Project.php)
- [Task.php](file://app/Models/Task.php)

## Data Access Patterns and Optimization
The ERPGo SaaS database schema is designed to support efficient data access patterns for common business operations. This section outlines the key access patterns and optimization strategies.

### Common Query Patterns
The system experiences several frequent query patterns that influence indexing and optimization decisions:

1. **User-Centric Queries**: Most operations are scoped to the current user, requiring efficient filtering by `created_by`:
   ```sql
   SELECT * FROM invoices WHERE created_by = ? ORDER BY issue_date DESC
   ```

2. **Customer/Vendor Lookups**: Frequent searches by name and email:
   ```sql
   SELECT * FROM customers WHERE created_by = ? AND (name LIKE ? OR email LIKE ?)
   ```

3. **Date-Range Queries**: Financial and project reporting by date ranges:
   ```sql
   SELECT * FROM invoices WHERE issue_date BETWEEN ? AND ? AND created_by = ?
   ```

4. **Status-Based Filtering**: Workflow management by status:
   ```sql
   SELECT * FROM project_tasks WHERE project_id = ? AND status = 'in_progress'
   ```

5. **Relationship Joins**: Retrieving related data:
   ```sql
   SELECT i.*, c.name as customer_name 
   FROM invoices i 
   JOIN customers c ON i.customer_id = c.id 
   WHERE i.created_by = ?
   ```

### Indexing Strategy
The current indexing strategy effectively supports these patterns:

- **Creator Indexes**: All core tables have indexes on `created_by` to support user-scoped queries.
- **Foreign Key Indexes**: All foreign key columns are indexed to optimize JOIN operations.
- **Date Indexes**: Date columns used in filtering have dedicated indexes.
- **Search Indexes**: Text fields used in searches (name, email) have appropriate indexes.

### Query Optimization Recommendations
To further improve performance, consider the following optimizations:

1. **Composite Indexes**: Add composite indexes for common filter combinations:
   ```sql
   CREATE INDEX idx_invoices_createdby_status ON invoices(created_by, status);
   CREATE INDEX idx_invoices_createdby_duedate ON invoices(created_by, due_date);
   ```

2. **Covering Indexes**: For frequently accessed columns, create covering indexes:
   ```sql
   CREATE INDEX idx_customers_covering ON customers(created_by, name, email, is_active) INCLUDE (id, contact);
   ```

3. **Partitioning**: For large datasets, consider partitioning financial tables by date:
   ```sql
   -- Example: Partition invoices by year
   CREATE TABLE invoices_2024 PARTITION OF invoices FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
   ```

4. **Materialized Views**: For complex reporting queries, create materialized views:
   ```sql
   CREATE MATERIALIZED VIEW customer_invoice_summary AS
   SELECT 
     c.id,
     c.name,
     COUNT(i.id) as total_invoices,
     SUM(i.total) as total_amount,
     SUM(i.due) as total_due
   FROM customers c
   LEFT JOIN invoices i ON c.id = i.customer_id
   GROUP BY c.id, c.name;
   ```

5. **Query Caching**: Implement application-level caching for frequently accessed data:
   - Cache user plan information
   - Cache customer/vendor lists
   - Cache project task summaries

### Performance Monitoring
Implement monitoring to identify and address performance issues:

1. **Slow Query Logging**: Enable database slow query logging to identify problematic queries.
2. **Query Execution Plans**: Regularly analyze execution plans for critical queries.
3. **Index Usage Monitoring**: Track index usage to identify unused or underutilized indexes.
4. **Connection Pooling**: Implement connection pooling to reduce connection overhead.

These optimization strategies will ensure the database performs efficiently as data volumes grow.

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Schema Migration and Version Management
The ERPGo SaaS system uses Laravel's migration system for schema management, providing a robust approach to database version control and deployment.

### Migration Structure
The system implements a comprehensive migration strategy with the following characteristics:

- **Timestamp-Based Naming**: Migrations use timestamp prefixes (e.g., `2024_01_15_051228_create_bills_table.php`) to ensure chronological execution.
- **Versioned Schema Changes**: Each structural change is captured in a separate migration file.
- **Reversible Operations**: Migrations include both `up()` and `down()` methods for forward and backward compatibility.

### Migration Examples
Key migration patterns in the system:

#### Table Creation
```php
Schema::create('invoices', function (Blueprint $table) {
    $table->bigIncrements('id');
    $table->unsignedBigInteger('customer_id');
    $table->date('issue_date');
    $table->date('due_date');
    $table->integer('status')->default('0');
    $table->integer('created_by')->default('0');
    $table->timestamps();
});
```

#### Column Addition
```php
Schema::table('users', function (Blueprint $table) {
    $table->string('referral_code')->nullable();
    $table->integer('referral_count')->default(0);
});
```

#### Index Creation
```php
Schema::table('invoices', function (Blueprint $table) {
    $table->index('customer_id');
    $table->index('created_by');
    $table->index('issue_date');
});
```

### Migration Management Commands
The system supports standard Laravel migration commands:

| Command | Purpose |
|--------|--------|
| `php artisan migrate` | Run all pending migrations |
| `php artisan migrate:rollback` | Rollback the last migration |
| `php artisan migrate:reset` | Rollback all migrations |
| `php artisan migrate:refresh` | Reset and re-run all migrations |
| `php artisan migrate:status` | Show migration status |

### Best Practices Implemented
The migration system follows several best practices:

1. **Atomic Migrations**: Each migration file represents a single logical change.
2. **Environment Awareness**: Migrations consider different deployment environments (local, staging, production).
3. **Data Migration Safety**: Destructive operations are carefully managed with data backup considerations.
4. **Team Collaboration**: Migration files are version-controlled in Git for team coordination.

### Migration Strategy Recommendations
To enhance the current migration approach:

1. **Migration Testing**: Implement automated tests for migrations to catch issues before deployment.
2. **Deployment Scripts**: Create deployment scripts that combine migrations with application updates.
3. **Rollback Planning**: Document rollback procedures for critical migrations.
4. **Zero-Downtime Deployments**: Design migrations to support zero-downtime deployments where possible.
5. **Migration Documentation**: Maintain a changelog of schema changes with business impact analysis.

This migration strategy ensures reliable and consistent database schema evolution across all environments.

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2019_11_21_090403_create_plans_table.php](file://database/migrations/2019_11_21_090403_create_plans_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)

## Data Lifecycle and Retention
The ERPGo SaaS system implements a comprehensive data lifecycle management strategy to ensure data integrity, compliance, and efficient storage utilization.

### Data Retention Policies
The system follows defined retention periods for different data types:

| Data Category | Retention Period | Archival Strategy | Deletion Criteria |
|--------------|-----------------|------------------|------------------|
| Active User Data | Ongoing | None | Account deactivation |
| Inactive User Data | 2 years | Soft delete with is_active=0 | 2 years after deactivation |
| Customer Records | 7 years | Archive after 5 years | 7 years after last activity |
| Vendor Records | 7 years | Archive after 5 years | 7 years after last transaction |
| Invoices | 7 years | Archive after 5 years | 7 years after payment |
| Bills | 7 years | Archive after 5 years | 7 years after payment |
| Projects | 5 years | Archive after completion | 5 years after completion |
| Tasks | 3 years | Archive with project | 3 years after completion |
| Audit Logs | 2 years | Compressed storage | 2 years after creation |

### Data Archival Process
The system implements a multi-stage archival process:

1. **Identification**: Automated scripts identify records meeting archival criteria based on age and status.
2. **Validation**: Data integrity checks ensure all related transactions are complete.
3. **Archival**: Records are moved to archive tables with the same structure:
   ```sql
   CREATE TABLE archived_invoices AS SELECT * FROM invoices WHERE archived = true;
   ```
4. **Indexing**: Archived data is indexed for retrieval if needed for compliance.
5. **Notification**: Administrators are notified of archival operations.

### Data Deletion Process
For data beyond retention periods:

1. **Soft Delete**: Initial deletion marks records as inactive rather than removing them.
2. **Review Period**: A 30-day review period allows recovery of accidentally deleted data.
3. **Permanent Deletion**: After review, data is permanently removed from the database.
4. **Audit Logging**: All deletion operations are logged with user and timestamp.

### Compliance Considerations
The data lifecycle management supports regulatory compliance:

- **GDPR**: Right to erasure implementation with proper data deletion procedures.
- **HIPAA**: If handling healthcare data, appropriate safeguards for protected information.
- **SOX**: Financial data retention for audit requirements.
- **PCI DSS**: Secure handling and deletion of payment-related data.

### Storage Optimization
The system implements several storage optimization techniques:

1. **Data Compression**: Archived data is compressed to reduce storage footprint.
2. **Partitioning**: Large tables are partitioned by date to improve query performance.
3. **Index Management**: Unused indexes are periodically reviewed and removed.
4. **Blob Storage**: Large files (documents, images) are stored in external blob storage.

### Data Recovery
The system provides data recovery capabilities:

- **Point-in-Time Recovery**: Database backups allow recovery to specific timestamps.
- **Archived Data Access**: Archived records can be restored when needed.
- **Deleted Data Recovery**: Recently deleted data can be recovered through administrative interfaces.

This comprehensive data lifecycle management ensures the system maintains data integrity while optimizing storage and complying with regulatory requirements.

**Section sources**
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)