# Field Definitions

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [Project.php](file://app/Models/Project.php)
- [Task.php](file://app/Models/Task.php)
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Users Table](#users-table)
3. [Invoices Table](#invoices-table)
4. [Bills Table](#bills-table)
5. [Projects Table](#projects-table)
6. [Tasks Table](#tasks-table)
7. [Customers Table](#customers-table)
8. [Vendors Table](#vendors-table)
9. [Settings Table](#settings-table)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive field definition documentation for the ERPGo SaaS application, detailing the data types, constraints, and purposes of key fields across core tables. The analysis covers users, invoices, bills, projects, tasks, customers, vendors, and settings tables, documenting schema design decisions, business meaning, usage patterns, and validation rules. The documentation includes information about default values, auto-incrementing fields, timestamps, and soft deletes, along with examples of how these fields are accessed and manipulated in the application code.

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)

## Users Table
The users table serves as the central authentication and authorization entity in the ERPGo SaaS system, storing both system users and client accounts. The table uses a polymorphic design where the 'type' field determines the user role (super admin, company, client, etc.).

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **name**: User's full name (varchar 255), required field
- **email**: Unique email address (varchar 255), used for authentication
- **password**: Hashed password (varchar 255), required for authentication
- **type**: User role type (varchar 255), determines system permissions
- **created_by**: Foreign key linking to the creator user (int), enables multi-tenancy
- **email_verified_at**: Timestamp for email verification status (timestamp nullable)
- **plan**: References the subscription plan (int), links to Plan model
- **plan_expire_date**: Expiration date of current plan (date nullable)
- **is_active**: Soft delete flag and status indicator (int), 1=active, 0=inactive
- **avatar**: Path to user's profile image (varchar 100), stored in filesystem
- **lang**: Preferred language code (varchar 255), defaults to 'en'
- **storage_limit**: Storage quota in MB (int), enforced at application level
- **referral_code**: Unique referral identifier (varchar 255), for referral program
- **last_login_at**: Timestamp of last successful login (datetime nullable)

The table includes soft delete functionality through the 'is_active' field rather than a traditional deleted_at column. The 'created_by' relationship enables the SaaS multi-tenant architecture where companies can create and manage their own users. Default values are set for various fields during migration, with email_verified_at and plan_expire_date allowing null values for unverified users and trial accounts.

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)

## Invoices Table
The invoices table manages customer billing and payment tracking within the ERPGo SaaS system. It follows standard accounting practices with status tracking from draft to paid.

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **invoice_id**: Human-readable invoice number (bigint unsigned), unique identifier
- **customer_id**: Foreign key to customer (bigint unsigned), required
- **issue_date**: Date invoice was created (date), required
- **due_date**: Payment deadline (date), required
- **send_date**: Date invoice was sent to customer (date nullable)
- **category_id**: Classification for reporting (int), links to ProductServiceCategory
- **ref_number**: Reference number from external systems (text nullable)
- **status**: Current invoice state (int), default 0 (Draft)
- **shipping_display**: Flag for shipping information display (int), default 1
- **discount_apply**: Flag indicating if discount was applied (int), default 0
- **created_by**: Foreign key to creating user (int), enables multi-tenancy
- **created_at**: Record creation timestamp (timestamp)
- **updated_at**: Record modification timestamp (timestamp)

The status field uses integer values to represent different states: 0=Draft, 1=Sent, 2=Unpaid, 3=Partialy Paid, 4=Paid. This design choice optimizes database performance while maintaining readability through the $statues static array in the Invoice model. The send_date field is nullable to accommodate draft invoices that haven't been sent yet. The table includes timestamps for audit purposes and uses the created_by field to maintain data isolation between tenants in the SaaS environment.

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [2019_11_13_055026_create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)

## Bills Table
The bills table handles vendor payments and accounts payable within the ERPGo SaaS system, mirroring the structure of the invoices table but for outgoing payments.

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **bill_id**: Human-readable bill number (string), default '0'
- **vender_id**: Foreign key to vendor (int), required
- **bill_date**: Date bill was received (date), required
- **due_date**: Payment deadline (date), required
- **order_number**: Purchase order reference (int), default 0
- **status**: Current bill state (int), default 0 (Draft)
- **type**: Bill type classification (string nullable)
- **user_type**: User category (string nullable)
- **shipping_display**: Flag for shipping information display (int), default 1
- **send_date**: Date bill was processed (date nullable)
- **discount_apply**: Flag indicating if discount was applied (int), default 0
- **category_id**: Classification for reporting (int), required
- **created_by**: Foreign key to creating user (int), enables multi-tenancy
- **created_at**: Record creation timestamp (timestamp)
- **updated_at**: Record modification timestamp (timestamp)

Similar to invoices, the status field uses integer values: 0=Draft, 1=Sent, 2=Unpaid, 3=Partialy Paid, 4=Paid. The bill_id is stored as a string to accommodate alphanumeric bill numbers, with a default value of '0' for new records. The vender_id field (note the spelling) references the vendors table, establishing the payee relationship. The table design parallels the invoices table to maintain consistency in the accounting module while serving the opposite financial direction (payables vs. receivables).

**Section sources**
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [2020_01_15_051228_create_bills_table.php](file://database/migrations/2020_01_15_051228_create_bills_table.php)

## Projects Table
The projects table manages project lifecycle and metadata in the ERPGo SaaS system, serving as the central entity for project management functionality.

Key fields include:
- **id**: Primary key, auto-incrementing integer (int unsigned)
- **project_name**: Project title (string), required
- **start_date**: Project commencement date (date nullable)
- **end_date**: Project completion date (date nullable)
- **project_image**: Path to project image (string nullable)
- **budget**: Project budget amount (int nullable)
- **client_id**: Foreign key to client customer (int), required
- **estimated_hrs**: Estimated hours to complete (string nullable)
- **description**: Project details and scope (text nullable)
- **status**: Current project status (string), one of 'in_progress', 'on_hold', 'complete', 'canceled'
- **tags**: Project tags for filtering (text nullable)
- **created_by**: Foreign key to creating user (unsignedBigInteger), required
- **created_at**: Record creation timestamp (timestamps)
- **updated_at**: Record modification timestamp (timestamps)

The table uses a string-based status field with predefined values stored in the $project_status static array, providing better readability than integer codes. The created_by field is defined as unsignedBigInteger to match the users table's primary key type. The budget field is stored as an integer, suggesting the application handles currency formatting at the presentation layer. The estimated_hrs field is stored as a string, potentially allowing for flexible time notation (e.g., "40h", "5d").

**Section sources**
- [Project.php](file://app/Models/Project.php#L1-L488)
- [2021_03_17_100224_create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)

## Tasks Table
The tasks table manages individual work items within projects, providing granular task tracking and assignment capabilities.

Key fields include:
- **id**: Primary key, auto-incrementing integer (int unsigned)
- **title**: Task name or description (string), required
- **agent_or_manager**: Reference to responsible party (string), purpose unclear from schema
- **date**: Task date (date), required
- **time**: Task time (time), required
- **description**: Detailed task information (text nullable)
- **module_type**: Module classification (string), for system routing
- **module_id**: Module-specific identifier (string), for cross-referencing
- **created_by**: Foreign key to creating user (int), enables multi-tenancy
- **project_id**: Foreign key to parent project (int), for project association
- **milestone_id**: Foreign key to milestone (int), for milestone tracking
- **assign_to**: Comma-separated list of assignee IDs (text nullable)
- **stage_id**: Workflow stage identifier (int), for task lifecycle
- **priority**: Priority level (string), default 'medium'
- **estimated_hrs**: Estimated completion time (int), for resource planning
- **start_date**: Task start date (date nullable)
- **end_date**: Task completion date (date nullable)
- **is_complete**: Completion status flag (int), default 0
- **marked_at**: Date task was marked complete (date nullable)
- **progress**: Completion percentage (string), default '0'

The task table supports multiple assignment through the assign_to field, which stores user IDs as a comma-separated string rather than using a junction table. This denormalized approach simplifies queries but may present challenges for complex filtering. The stage_id field references task stages, enabling customizable workflow management. The table includes both date and time fields, suggesting time-tracking capabilities for tasks.

**Section sources**
- [Task.php](file://app/Models/Task.php#L1-L50)
- [2021_03_18_060536_create_project_tasks_table.php](file://database/migrations/2021_03_18_060536_create_project_tasks_table.php)

## Customers Table
The customers table stores client information for billing and relationship management in the ERPGo SaaS system.

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **customer_id**: Human-readable customer number (int), unique identifier
- **name**: Customer company or individual name (string nullable)
- **email**: Contact email address (string nullable)
- **contact**: Phone number or contact information (string nullable)
- **avatar**: Path to customer logo or image (string 100), default empty string
- **is_active**: Status flag (int), default 1 (active)
- **created_by**: Foreign key to creating user (int), enables multi-tenancy
- **email_verified_at**: Email verification timestamp (timestamp nullable)
- **billing_name**: Billing contact name (string nullable)
- **billing_country**: Billing country (string nullable)
- **billing_state**: Billing state or province (string nullable)
- **billing_city**: Billing city (string nullable)
- **billing_phone**: Billing phone number (string nullable)
- **billing_zip**: Billing postal code (string nullable)
- **billing_address**: Full billing address (text nullable)
- **shipping_name**: Shipping contact name (string nullable)
- **shipping_country**: Shipping country (string nullable)
- **shipping_state**: Shipping state or province (string nullable)
- **shipping_city**: Shipping city (string nullable)
- **shipping_phone**: Shipping phone number (string nullable)
- **shipping_zip**: Shipping postal code (string nullable)
- **shipping_address**: Full shipping address (text nullable)
- **lang**: Preferred language (string), default 'en'
- **balance**: Account balance (decimal 15,2), default '0.00'
- **created_at**: Record creation timestamp (timestamps)
- **updated_at**: Record modification timestamp (timestamps)

The table includes comprehensive address information for both billing and shipping purposes, supporting businesses with different billing and delivery locations. The balance field is stored as a decimal with 15 digits and 2 decimal places, providing sufficient precision for financial calculations. The is_active field serves as a soft delete mechanism, allowing customers to be deactivated without losing historical data.

**Section sources**
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [2020_01_08_121541_create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)

## Vendors Table
The vendors table manages supplier information for procurement and accounts payable functions.

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **vender_id**: Human-readable vendor number (int), unique identifier
- **name**: Vendor company name (string), required
- **email**: Vendor contact email (string nullable)
- **contact**: Vendor phone number or contact (string nullable)
- **avatar**: Path to vendor logo (string 100), default empty string
- **is_active**: Status flag (int), default 1 (active)
- **created_by**: Foreign key to creating user (int), enables multi-tenancy
- **email_verified_at**: Email verification timestamp (timestamp nullable)
- **billing_name**: Billing contact name (string nullable)
- **billing_country**: Billing country (string nullable)
- **billing_state**: Billing state or province (string nullable)
- **billing_city**: Billing city (string nullable)
- **billing_phone**: Billing phone number (string nullable)
- **billing_zip**: Billing postal code (string nullable)
- **billing_address**: Full billing address (text nullable)
- **shipping_name**: Shipping contact name (string nullable)
- **shipping_country**: Shipping country (string nullable)
- **shipping_state**: Shipping state or province (string nullable)
- **shipping_city**: Shipping city (string nullable)
- **shipping_phone**: Shipping phone number (string nullable)
- **shipping_zip**: Shipping postal code (string nullable)
- **shipping_address**: Full shipping address (text nullable)
- **created_at**: Record creation timestamp (timestamps)
- **updated_at**: Record modification timestamp (timestamps)

The vendors table structure closely mirrors the customers table, reflecting the symmetry between accounts receivable and accounts payable in accounting systems. This design allows for consistent data management patterns across both customer and vendor relationships. The table includes complete address information for both billing and shipping purposes, supporting vendors with different headquarters and warehouse locations.

**Section sources**
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [2020_01_09_104945_create_venders_table.php](file://database/migrations/2020_01_09_104945_create_venders_table.php)

## Settings Table
The settings table stores application configuration and preferences for users and organizations.

Key fields include:
- **id**: Primary key, auto-incrementing big integer (bigint unsigned)
- **name**: Setting identifier (string), required
- **value**: Setting value (longtext), stores configuration data
- **created_by**: Foreign key to user or organization (int), enables multi-tenancy
- **created_at**: Record creation timestamp (timestamp)
- **updated_at**: Record modification timestamp (timestamp)

The settings table uses an entity-attribute-value (EAV) pattern, storing configuration data in a flexible key-value format. This design allows for dynamic addition of new settings without requiring database schema changes. The created_by field enables organization-specific settings in the multi-tenant SaaS environment. The value field uses longtext to accommodate various data types, including JSON objects for complex settings. This table likely stores user preferences, company branding, notification settings, and other configurable application parameters.

**Section sources**
- [2019_09_28_102009_create_settings_table.php](file://database/migrations/2019_09_28_102009_create_settings_table.php)

## Conclusion
The ERPGo SaaS data model demonstrates a comprehensive approach to business management with well-structured tables for users, financial transactions, projects, and contacts. The schema design follows Laravel conventions with timestamps, soft deletes, and foreign key relationships. Key design patterns include the use of integer status codes with corresponding static arrays in models for readability, consistent created_by fields for multi-tenancy support, and parallel table structures for symmetric business concepts (invoices/bills, customers/vendors). The data types are generally appropriate for the domain, with proper use of decimal fields for monetary values and appropriate string lengths. The model includes both application-level and database-level constraints, with validation handled through Laravel's built-in mechanisms and custom methods in the model classes. The overall design supports the SaaS nature of the application with tenant isolation and scalable architecture.