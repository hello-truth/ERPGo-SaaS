# Core Architecture

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [auth.php](file://config/auth.php)
- [module.json](file://Modules/LandingPage/module.json)
- [config.php](file://config/modules.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Modular Monolith Design](#modular-monolith-design)
3. [Multi-Tenancy Implementation](#multi-tenancy-implementation)
4. [Role-Based Access Control](#role-based-access-control)
5. [Service-Oriented Architecture](#service-oriented-architecture)
6. [Repository Pattern Implementation](#repository-pattern-implementation)
7. [System Context and Data Flows](#system-context-and-data-flows)
8. [Cross-Cutting Concerns](#cross-cutting-concerns)

## Introduction
ERPGo SaaS is a comprehensive business management platform built as a modular monolith using Laravel. The architecture combines the organizational benefits of modular design with the operational simplicity of a monolithic application. This document details the core architectural components including the modular structure, multi-tenancy model, authorization system, business logic distribution, and data access patterns that enable the platform to serve multiple organizations with isolated data and role-based access controls.

## Modular Monolith Design
The application implements a modular monolith architecture using the nwidart/laravel-modules package, which provides a structured approach to organizing code into discrete, reusable modules. Each module functions as a self-contained unit with its own MVC structure while operating within the same application context. The LandingPage module serves as a representative example of this architectural pattern.

The module.json configuration file defines the module's metadata, including its name, alias, and service providers that integrate it into the main application. The module follows a standardized directory structure with separate folders for entities (models), controllers, routes, views, and database migrations. This organization enables independent development and testing of features while maintaining integration with the core application.

The config/modules.php file configures the global module system, specifying the base namespace, file paths, and generator templates. The configuration enables automatic discovery and registration of modules, with support for caching to improve performance in production environments. The modular approach allows for feature isolation, easier maintenance, and selective activation/deactivation of functionality through the file-based activator system.

**Section sources**
- [module.json](file://Modules/LandingPage/module.json#L1-L13)
- [config.php](file://config/modules.php#L1-L268)

## Multi-Tenancy Implementation
The ERPGo SaaS platform implements a multi-tenancy model through the creatorId() method in the User model, which establishes data isolation between organizations. This method determines the appropriate tenant context based on the user's role and relationship to other records in the system.

When a user accesses data, the creatorId() method evaluates whether the user is a super admin, company administrator, or regular user. Super admins and company users return their own ID as the creator ID, establishing them as the root of their data hierarchy. For other user types, the method returns the created_by field, which references their parent company. This approach creates a hierarchical data ownership model where all records are ultimately associated with a specific tenant.

The multi-tenancy implementation is enforced throughout the application by using the creatorId() result in query constraints. This ensures that users can only access records belonging to their organization or subordinate entities. The pattern is consistently applied across all models, creating a robust data isolation mechanism that prevents cross-tenant data leakage while maintaining performance through standard database queries rather than complex schema modifications.

```mermaid
classDiagram
class User {
+string type
+integer created_by
+creatorId() integer
+ownerId() integer
+ownerDetails() User
}
User "1" -- "0..*" User : created_by
User ..> MultiTenancy : implements
```

**Diagram sources **
- [User.php](file://app/Models/User.php#L45-L65)

**Section sources**
- [User.php](file://app/Models/User.php#L45-L65)

## Role-Based Access Control
The platform implements a comprehensive Role-Based Access Control (RBAC) system using the Spatie Laravel Permission package, which provides a flexible and scalable approach to managing user permissions. The system defines three primary roles: super admin, company, and client, each with distinct capabilities and access levels.

The User model incorporates the HasRoles trait from the Spatie package, enabling role assignment and permission checking at the model level. Roles are stored in the database with associated permissions that define specific actions users can perform. The RBAC system integrates with Laravel's native authorization features, allowing for gate checks and middleware-based access control throughout the application.

Role hierarchy is established with super admins having full system access, company users managing their organizational data, and clients with limited access to specific resources. The system supports both role-based and direct permission assignment, providing flexibility in access control configuration. Permission checks are implemented using Laravel's @can directives in views and middleware in routes, ensuring consistent enforcement across the application layers.

The RBAC implementation also includes tenant-aware permission checking, where role capabilities are evaluated within the context of the user's organization. This prevents privilege escalation across tenant boundaries and maintains the integrity of the multi-tenancy model.

```mermaid
classDiagram
class User {
+string type
+hasRole(string) bool
+can(string) bool
}
class Role {
+string name
+string guard_name
}
class Permission {
+string name
+string guard_name
}
User "1" -- "0..*" Role : has
Role "1" -- "0..*" Permission : has
User ..> RBAC : implements
```

**Diagram sources **
- [User.php](file://app/Models/User.php#L15-L20)

**Section sources**
- [User.php](file://app/Models/User.php#L15-L20)

## Service-Oriented Architecture
The application follows a service-oriented architecture where business logic is distributed across models and utility classes, promoting separation of concerns and code reuse. The User model serves as a central service component, encapsulating various business operations related to user management, data formatting, and system integration.

Business logic is organized into cohesive methods that represent specific domain operations. For example, the User model includes methods for currency formatting, date formatting, and number formatting that centralize presentation logic. These service methods leverage configuration settings and utility functions to provide consistent behavior across the application.

The architecture also incorporates specialized service classes for specific domains, such as payment processing, reporting, and data export. These services are designed to be stateless and reusable, with clear interfaces that define their responsibilities. The Utility class acts as a central repository for shared functionality, reducing code duplication and providing a consistent API for common operations.

Data access and manipulation logic is primarily contained within Eloquent models, following the active record pattern. However, complex business operations are often implemented as service methods that coordinate multiple model interactions, ensuring transactional integrity and proper error handling. This approach balances the convenience of active record with the maintainability of service-oriented design.

**Section sources**
- [User.php](file://app/Models/User.php#L67-L400)

## Repository Pattern Implementation
The application implements a repository pattern through Eloquent models with custom query methods that abstract data access operations. While leveraging Laravel's built-in Eloquent ORM, the models extend their capabilities with specialized methods that encapsulate complex queries and business logic.

The User model demonstrates this pattern with methods like countUsers(), countCustomers(), and countInvoices() that provide domain-specific data access operations. These methods encapsulate query logic and apply tenant isolation automatically through the creatorId() method, ensuring that data retrieval respects the multi-tenancy model.

Custom query methods often combine multiple database operations and calculations to provide aggregated data for business purposes. For example, the todayIncome() and todayExpense() methods integrate data from multiple sources (revenues, invoices, payments, bills) to calculate financial metrics. This approach centralizes complex query logic and provides a clean interface for controllers and services.

The repository pattern is further enhanced by utility methods like getInvoiceProductsData() and getBillProductsData() that handle sophisticated database operations involving multiple table joins and subqueries. These methods return processed data ready for presentation, reducing the burden on higher-level components and ensuring consistent data processing across the application.

```mermaid
classDiagram
class User {
+countUsers() integer
+countCustomers() integer
+countInvoices() integer
+todayIncome() float
+todayExpense() float
+getInvoiceProductsData(string, string) float
+getBillProductsData(string, string) float
}
class Repository {
+find()
+findAll()
+save()
+delete()
}
User ..|> Repository : implements
```

**Diagram sources **
- [User.php](file://app/Models/User.php#L402-L750)

**Section sources**
- [User.php](file://app/Models/User.php#L402-L750)

## System Context and Data Flows
The ERPGo SaaS platform consists of several interconnected components that work together to provide a comprehensive business management solution. The system context includes user interfaces, business logic layers, data storage, and external service integrations that process and manage organizational data.

Data flows through the system beginning with user interactions in the web interface, which are handled by controllers that validate input and coordinate business operations. The controllers interact with models that enforce business rules, apply multi-tenancy constraints, and persist data to the database. Responses are formatted and returned to the user interface for presentation.

Authentication and authorization flows are managed through Laravel's built-in mechanisms, with the auth.php configuration defining the web guard that uses session-based authentication with the User model as the provider. User sessions are established upon login and maintained throughout the interaction, with role-based access controls enforced on each request.

External data flows include payment processing integrations, email notifications, and API endpoints that allow for system integration. The architecture supports both synchronous and asynchronous operations, with background jobs handling resource-intensive tasks like reporting and data exports to maintain responsive user interfaces.

```mermaid
flowchart TD
A[User Interface] --> B[HTTP Request]
B --> C[Routing]
C --> D[Middlewares<br>Authentication<br>Authorization<br>Multi-tenancy]
D --> E[Controllers]
E --> F[Business Logic<br>User Model<br>Utility Classes]
F --> G[Data Access<br>Eloquent Models<br>Custom Queries]
G --> H[(Database)]
F --> I[External Services<br>Payment Gateways<br>Email]
H --> F
I --> F
F --> J[Response]
J --> K[User Interface]
```

**Diagram sources **
- [User.php](file://app/Models/User.php)
- [auth.php](file://config/auth.php)

**Section sources**
- [User.php](file://app/Models/User.php)
- [auth.php](file://config/auth.php)

## Cross-Cutting Concerns
The application addresses several cross-cutting concerns that affect multiple components and layers of the system. These concerns are implemented through centralized mechanisms that provide consistent behavior across the application.

Authentication is configured through the auth.php file, which defines the web guard using session-based authentication with the User model as the provider. The configuration also includes API token authentication for programmatic access. Password reset functionality is integrated with rate limiting to prevent abuse.

Error handling and logging are managed through Laravel's exception handling system, with custom error pages and logging configurations that capture application events and errors. The system likely uses the configured logging channels to record important operations and security events for auditing and troubleshooting.

Performance considerations include query optimization through Eloquent's relationship loading and caching mechanisms. The modules configuration supports caching of module information to reduce filesystem operations in production environments. The architecture also supports background job processing for long-running operations, preventing user interface delays.

Security measures include role-based access control, multi-tenancy data isolation, and input validation throughout the application. The system likely implements additional security features such as CSRF protection, XSS prevention, and secure password hashing that are standard in Laravel applications.

**Section sources**
- [auth.php](file://config/auth.php)
- [User.php](file://app/Models/User.php)