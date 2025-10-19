# Multi-Tenancy Implementation

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [Customer.php](file://app/Models/Customer.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Project.php](file://app/Models/Project.php)
- [Utility.php](file://app/Models/Utility.php)
- [create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php)
- [create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php)
- [create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php)
- [create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Tenant Ownership via User Model](#tenant-ownership-via-user-model)
3. [Tenant Propagation Pattern](#tenant-propagation-pattern)
4. [Scope Filtering Mechanism](#scope-filtering-mechanism)
5. [Database Schema Considerations](#database-schema-considerations)
6. [Edge Cases and Special Scenarios](#edge-cases-and-special-scenarios)
7. [Tenant-Aware Query Examples](#tenant-aware-query-examples)
8. [Common Pitfalls to Avoid](#common-pitfalls-to-avoid)
9. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS implements a multi-tenancy architecture to securely isolate data across different business entities while sharing the same application instance. This documentation details the core mechanisms that enable tenant ownership, data isolation, and secure cross-domain operations. The system leverages the `creatorId()` method in the User model as the foundation for tenant identification and propagates this context across related business models such as Customer, Invoice, and Project. This ensures that all data operations respect tenant boundaries and prevent unauthorized access between organizations.

## Tenant Ownership via User Model
The User model serves as the cornerstone of the multi-tenancy implementation through its `creatorId()` method, which determines the tenant owner for any given user. This method evaluates the user type to establish ownership hierarchy: users of type 'company' or 'super admin' are considered tenant owners and return their own ID as the creator ID, while other user types return the value stored in the `created_by` field. This design enables a clear ownership chain where company administrators can create and manage subordinate users, customers, and resources within their tenant scope. The `creatorId()` method is consistently used throughout the application to determine data access rights and enforce tenant isolation at the business logic layer.

**Section sources**
- [User.php](file://app/Models/User.php#L150-L165)

## Tenant Propagation Pattern
The multi-tenancy implementation follows a consistent pattern of propagating the tenant context from the User model to all related business entities. When creating records in models such as Customer, Invoice, and Project, the system automatically sets the `created_by` field to the `creatorId()` of the currently authenticated user. This ensures that every business object is explicitly associated with a tenant from creation. The propagation occurs through model creation methods and controller logic that extract the tenant context from the authenticated user and apply it to new records. This pattern maintains data integrity across the application by ensuring that all related models inherit the same tenant ownership, enabling consistent filtering and access control throughout the system.

**Section sources**
- [Customer.php](file://app/Models/Customer.php#L40-L55)
- [Invoice.php](file://app/Models/Invoice.php#L10-L25)
- [Project.php](file://app/Models/Project.php#L10-L25)

## Scope Filtering Mechanism
Data isolation is enforced through a scope filtering mechanism implemented in the Utility class and applied consistently across model queries. The system automatically filters queries to include only records where the `created_by` field matches the `creatorId()` of the current user. This filtering is applied at multiple levels: in model scopes, repository methods, and service layer operations. For example, when retrieving invoices, the system joins the Invoice model with the User model and applies a WHERE clause that matches the `created_by` field with the current user's `creatorId()`. This ensures that users can only access data belonging to their tenant, even when using the same application interface. The filtering mechanism is transparent to the user but critical for maintaining data security and compliance.

**Section sources**
- [Utility.php](file://app/Models/Utility.php)

## Database Schema Considerations
The database schema is designed to support multi-tenancy with specific considerations for performance and data integrity. All tenant-scoped tables include a `created_by` integer field that references the User model's ID, establishing the ownership relationship. This field is indexed to optimize query performance for tenant-based filtering. The schema also includes timestamps and soft delete capabilities to support audit trails and data recovery within each tenant. Foreign key constraints are used to maintain referential integrity while allowing for tenant-specific data hierarchies. The indexing strategy prioritizes queries that filter by `created_by` combined with other common access patterns, ensuring that tenant isolation does not compromise application performance.

```mermaid
erDiagram
USER {
bigserial id PK
string name
string email UK
string type
integer created_by FK
timestamp created_at
timestamp updated_at
}
CUSTOMER {
bigserial id PK
integer customer_id
string name
string email
integer created_by FK
timestamp created_at
timestamp updated_at
}
INVOICE {
bigserial id PK
bigint invoice_id
bigint customer_id FK
date issue_date
date due_date
integer created_by FK
integer status
}
PROJECT {
bigserial id PK
string project_name
date start_date
date end_date
integer client_id FK
integer created_by FK
string status
}
USER ||--o{ CUSTOMER : creates
USER ||--o{ INVOICE : creates
USER ||--o{ PROJECT : creates
CUSTOMER ||--o{ INVOICE : owns
```

**Diagram sources**
- [create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php#L15-L35)
- [create_customers_table.php](file://database/migrations/2020_01_08_121541_create_customers_table.php#L15-L45)
- [create_invoices_table.php](file://database/migrations/2019_11_13_055026_create_invoices_table.php#L15-L35)
- [create_projects_table.php](file://database/migrations/2021_03_17_100224_create_projects_table.php#L15-L35)

## Edge Cases and Special Scenarios
The multi-tenancy implementation addresses several edge cases and special scenarios to ensure robust data isolation. Shared resources, such as system-wide configurations or public templates, are handled through special permission models that allow controlled access across tenants while maintaining security boundaries. Reporting across tenants is restricted to users with appropriate administrative privileges and requires explicit authorization checks. Data migration between tenants is supported through specialized import/export functionality that validates tenant ownership and applies appropriate data transformation rules. The system also handles scenarios where users change roles or tenant affiliations, ensuring that historical data remains properly attributed while future data creation follows the updated ownership rules.

**Section sources**
- [User.php](file://app/Models/User.php#L150-L165)
- [Utility.php](file://app/Models/Utility.php)

## Tenant-Aware Query Examples
Tenant-aware queries follow a consistent pattern of including the `created_by` filter condition to ensure data isolation. For example, retrieving all invoices for the current tenant requires joining the Invoice model with the User model and filtering by the current user's `creatorId()`. Similarly, counting customers within a tenant involves applying a WHERE clause on the `created_by` field. Complex queries that aggregate data across multiple models must propagate the tenant context through each join condition. The application provides utility methods that automatically inject the tenant filter into queries, reducing the risk of accidental data exposure. These patterns ensure that all data retrieval operations respect tenant boundaries, even when performing complex analytics or reporting functions.

**Section sources**
- [User.php](file://app/Models/User.php#L200-L250)
- [Customer.php](file://app/Models/Customer.php#L100-L150)
- [Invoice.php](file://app/Models/Invoice.php#L100-L150)

## Common Pitfalls to Avoid
Several common pitfalls should be avoided when working with the multi-tenancy implementation. Direct database queries that bypass the ORM may fail to include the necessary `created_by` filter, potentially exposing data across tenants. Similarly, failing to propagate the tenant context when creating related records can result in orphaned data or broken ownership chains. Performance issues may arise from inadequate indexing on the `created_by` field, especially in large datasets. Another common mistake is assuming that authentication alone provides sufficient authorization, when in fact explicit tenant filtering is required for every data access operation. Developers should always use the provided utility methods and model scopes rather than implementing custom filtering logic to maintain consistency and security.

**Section sources**
- [User.php](file://app/Models/User.php#L150-L165)
- [Utility.php](file://app/Models/Utility.php)

## Conclusion
The multi-tenancy implementation in ERPGo SaaS provides a robust foundation for secure data isolation across multiple business tenants. By leveraging the `creatorId()` method in the User model as the source of truth for tenant ownership, the system establishes a consistent pattern of tenant propagation and scope filtering across all business domains. The database schema, query patterns, and application logic work together to ensure that data remains isolated while enabling efficient operations within each tenant. This architecture supports the SaaS model by allowing multiple organizations to share the same application infrastructure while maintaining strict data privacy and security boundaries. Proper adherence to the documented patterns and avoidance of common pitfalls ensures the continued integrity of the multi-tenancy implementation.