# Entity Relationships

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [Plan.php](file://app/Models/Plan.php)
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [Invoice.php](file://app/Models/Invoice.php)
- [Bill.php](file://app/Models/Bill.php)
- [Project.php](file://app/Models/Project.php)
- [Task.php](file://app/Models/Task.php)
- [Lead.php](file://app/Models/Lead.php)
- [Deal.php](file://app/Models/Deal.php)
- [InvoiceProduct.php](file://app/Models/InvoiceProduct.php)
- [BillProduct.php](file://app/Models/BillProduct.php)
- [UserDeal.php](file://app/Models/UserDeal.php)
- [UserLead.php](file://app/Models/UserLead.php)
- [ProjectUser.php](file://app/Models/ProjectUser.php)
- [ClientDeal.php](file://app/Models/ClientDeal.php)
- [DealTask.php](file://app/Models/DealTask.php)
- [TaskFile.php](file://app/Models/TaskFile.php)
- [TaskComment.php](file://app/Models/TaskComment.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Entity Relationships](#core-entity-relationships)
3. [User and Plan Relationships](#user-and-plan-relationships)
4. [Customer and Vendor Relationships](#customer-and-vendor-relationships)
5. [Invoice and Bill Relationships](#invoice-and-bill-relationships)
6. [Project and Task Relationships](#project-and-task-relationships)
7. [Lead and Deal Relationships](#lead-and-deal-relationships)
8. [Polymorphic and Many-to-Many Relationships](#polymorphic-and-many-to-many-relationships)
9. [Relationship Query Patterns and Optimization](#relationship-query-patterns-and-optimization)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive documentation of the entity relationships within the ERPGo SaaS application. The system is built on Laravel Eloquent ORM and features a complex network of relationships between core business entities including User, Plan, Customer, Vendor, Invoice, Bill, Project, Task, Lead, and Deal. This documentation details the type of relationships (one-to-many, many-to-many, polymorphic), their implementation using Laravel Eloquent, foreign key constraints, relationship methods, cascading behaviors, and integrity constraints. It also covers common query patterns, eager loading strategies, and performance optimization techniques for these relationships.

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)

## Core Entity Relationships
The ERPGo SaaS application implements a comprehensive entity relationship model that connects various business components through Laravel Eloquent relationships. The core entities form a hierarchical structure with User as the central entity that establishes ownership and access control across the system. Each entity relationship is implemented using Laravel's Eloquent ORM with proper foreign key constraints and cascading behaviors to maintain data integrity. The relationships include one-to-many, many-to-many, and polymorphic associations that enable complex business workflows across CRM, accounting, project management, and HR modules.

```mermaid
erDiagram
USER {
uuid id PK
string name
string email
string type
integer plan FK
datetime created_at
datetime updated_at
}
PLAN {
uuid id PK
string name
decimal price
string duration
integer max_users
integer max_customers
integer max_venders
integer max_clients
boolean trial
integer trial_days
text description
string image
boolean crm
boolean hrm
boolean account
boolean project
boolean pos
boolean chatgpt
integer storage_limit
datetime created_at
datetime updated_at
}
CUSTOMER {
uuid id PK
string customer_id
string name
string email
string contact
string avatar
boolean is_active
uuid created_by FK
datetime created_at
datetime updated_at
}
VENDER {
uuid id PK
string vender_id
string name
string email
string contact
string avatar
boolean is_active
uuid created_by FK
datetime created_at
datetime updated_at
}
INVOICE {
uuid id PK
string invoice_id
uuid customer_id FK
date issue_date
date due_date
string ref_number
integer status
uuid category_id FK
uuid created_by FK
datetime created_at
datetime updated_at
}
BILL {
uuid id PK
string bill_id
uuid vender_id FK
string currency
date bill_date
date due_date
string order_number
uuid category_id FK
uuid created_by FK
datetime created_at
datetime updated_at
}
PROJECT {
uuid id PK
string project_name
date start_date
date end_date
uuid client_id FK
string project_image
decimal budget
decimal estimated_hrs
uuid project_stage_id FK
text description
string status
text tags
uuid created_by FK
datetime created_at
datetime updated_at
}
TASK {
uuid id PK
string title
string agent_or_manager
date date
time time
text description
string module_type
uuid module_id FK
uuid created_by FK
datetime created_at
datetime updated_at
}
LEAD {
uuid id PK
string name
string email
string subject
uuid user_id FK
uuid pipeline_id FK
uuid stage_id FK
text sources
text products
text notes
text labels
integer order
uuid created_by FK
boolean is_active
date date
datetime created_at
datetime updated_at
}
DEAL {
uuid id PK
string name
decimal price
uuid pipeline_id FK
uuid stage_id FK
uuid group_id FK
text sources
text products
text notes
text labels
text permissions
string status
boolean is_active
uuid created_by FK
datetime created_at
datetime updated_at
}
USER ||--o{ PLAN : "has"
USER ||--o{ CUSTOMER : "creates"
USER ||--o{ VENDER : "creates"
USER ||--o{ INVOICE : "creates"
USER ||--o{ BILL : "creates"
USER ||--o{ PROJECT : "manages"
USER ||--o{ TASK : "assigns"
USER ||--o{ LEAD : "owns"
USER ||--o{ DEAL : "manages"
CUSTOMER ||--o{ INVOICE : "receives"
VENDER ||--o{ BILL : "receives"
PROJECT ||--o{ TASK : "contains"
PROJECT ||--o{ INVOICE : "generates"
DEAL ||--o{ INVOICE : "generates"
LEAD ||--o{ DEAL : "converts_to"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [Project.php](file://app/Models/Project.php#L1-L488)
- [Task.php](file://app/Models/Task.php#L1-L50)
- [Lead.php](file://app/Models/Lead.php#L1-L97)
- [Deal.php](file://app/Models/Deal.php#L1-L153)

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [Project.php](file://app/Models/Project.php#L1-L488)
- [Task.php](file://app/Models/Task.php#L1-L50)
- [Lead.php](file://app/Models/Lead.php#L1-L97)
- [Deal.php](file://app/Models/Deal.php#L1-L153)

## User and Plan Relationships
The User and Plan entities have a one-to-many relationship where each User is associated with a single Plan, while each Plan can be assigned to multiple Users. This relationship is implemented through the `plan` foreign key in the User model that references the primary key of the Plan model. The relationship is defined in the User model using the `hasOne` method with custom key parameters to specify the relationship between the `plan` field in User and the `id` field in Plan.

The `getPlan` method in the User model establishes this relationship, allowing access to the associated Plan data. Additionally, the `currentPlan` method provides another way to access the same relationship. The Plan model includes a static method `getPlan` that implements caching to improve performance when retrieving plan information.

The system implements plan assignment functionality through the `assignPlan` method in the User model, which not only updates the user's plan but also enforces plan limitations such as maximum users, customers, vendors, and clients. When a plan is assigned, the method updates the plan expiration date based on the plan duration (month, year, or lifetime) and activates or deactivates related users, clients, customers, and vendors based on the plan's limits.

```mermaid
classDiagram
class User {
+string name
+string email
+string type
+integer plan
+datetime plan_expire_date
+string requested_plan
+boolean is_active
+getPlan() Plan
+currentPlan() Plan
+assignPlan(planID, company_id) array
}
class Plan {
+string name
+decimal price
+string duration
+integer max_users
+integer max_customers
+integer max_venders
+integer max_clients
+boolean trial
+integer trial_days
+text description
+string image
+boolean crm
+boolean hrm
+boolean account
+boolean project
+boolean pos
+boolean chatgpt
+integer storage_limit
+total_plan() integer
+most_purchese_plan() User
+getPlan(id) Plan
}
User --> Plan : "hasOne"
Plan "1" -- "0..*" User : "assigned_to"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)

## Customer and Vendor Relationships
The Customer and Vendor entities in ERPGo SaaS have similar relationship patterns with other core entities, particularly with Invoices and Bills. Both Customer and Vendor extend Laravel's Authenticatable class and implement similar relationship methods, reflecting their parallel roles in the system's accounting functionality.

The Customer model establishes a one-to-many relationship with the Invoice model through the `invoices` method, which uses the `hasMany` Eloquent relationship with `customer_id` as the foreign key. This relationship allows a customer to have multiple invoices, and each invoice belongs to a single customer. The Customer model also includes utility methods like `customerInvoice`, `customerProposal`, and `customerOverdue` that leverage this relationship to provide customer-specific data.

Similarly, the Vendor model establishes a one-to-many relationship with the Bill model through the `bills` method, using `vender_id` as the foreign key. This relationship enables a vendor to have multiple bills, with each bill belonging to a single vendor. The Vendor model includes corresponding utility methods like `vendorBill`, `vendorOverdue`, and `vendorTotalBill` that utilize this relationship.

Both models implement financial calculation methods that aggregate data from their related entities. For example, the Customer model includes `customerTotalInvoiceSum` which calculates the total sum of all invoices for a customer, while the Vendor model has `vendorTotalBillSum` for calculating the total sum of all bills for a vendor.

```mermaid
classDiagram
class Customer {
+string customer_id
+string name
+string email
+string contact
+string avatar
+boolean is_active
+uuid created_by
+invoices() HasMany
+customerInvoice(customerId) Collection
+customerProposal(customerId) Collection
+customerOverdue(customerId) decimal
+customerTotalInvoiceSum(customerId) decimal
+customerTotalInvoice(customerId) integer
}
class Vender {
+string vender_id
+string name
+string email
+string contact
+string avatar
+boolean is_active
+uuid created_by
+bills() HasMany
+vendorBill(vendorId) Collection
+vendorOverdue(vendorId) decimal
+vendorTotalBillSum(vendorId) decimal
+vendorTotalBill(vendorId) integer
}
class Invoice {
+string invoice_id
+uuid customer_id
+date issue_date
+date due_date
+string ref_number
+integer status
+uuid category_id
+uuid created_by
}
class Bill {
+string bill_id
+uuid vender_id
+string currency
+date bill_date
+date due_date
+string order_number
+uuid category_id
+uuid created_by
}
Customer --> Invoice : "hasMany"
Vender --> Bill : "hasMany"
Invoice --> Customer : "belongsTo"
Bill --> Vender : "belongsTo"
```

**Diagram sources**
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)

**Section sources**
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)

## Invoice and Bill Relationships
The Invoice and Bill entities in ERPGo SaaS implement comprehensive relationships with multiple other entities to support accounting and financial management functionality. Both entities follow similar patterns but are specialized for customer-facing (Invoice) and vendor-facing (Bill) transactions.

The Invoice model establishes several key relationships:
- A one-to-many relationship with InvoiceProduct through the `items` method, allowing an invoice to contain multiple products/services
- A one-to-many relationship with InvoicePayment through the `payments` method for tracking payments received
- A one-to-many relationship with CreditNote through the `creditNote` method for handling credit adjustments
- A one-to-one relationship with Customer through the `customer` method to identify the invoice recipient
- A one-to-one relationship with Tax through the `tax` method for tax calculations

Similarly, the Bill model implements parallel relationships:
- A one-to-many relationship with BillProduct through the `items` method for bill line items
- A one-to-many relationship with BillPayment through the `payments` method for tracking payments made
- A one-to-many relationship with DebitNote through the `debitNote` method for debit adjustments
- A one-to-one relationship with Vendor through the `vender` method to identify the bill recipient
- A one-to-one relationship with Tax through the `tax` method for tax calculations

Both models include financial calculation methods that aggregate data from their related entities. The `getTotal`, `getSubTotal`, `getTotalTax`, and `getTotalDiscount` methods calculate the financial values for invoices and bills by summing the amounts from their respective product line items and applying tax and discount calculations.

```mermaid
classDiagram
class Invoice {
+string invoice_id
+uuid customer_id
+date issue_date
+date due_date
+string ref_number
+integer status
+uuid category_id
+uuid created_by
+items() HasMany
+payments() HasMany
+bankPayments() HasMany
+customer() HasOne
+tax() HasOne
+category() HasOne
+creditNote() HasMany
+getTotal() decimal
+getSubTotal() decimal
+getTotalTax() decimal
+getTotalDiscount() decimal
+getDue() decimal
}
class Bill {
+string bill_id
+uuid vender_id
+string currency
+date bill_date
+date due_date
+string order_number
+uuid category_id
+uuid created_by
+items() HasMany
+payments() HasMany
+customer() HasOne
+employee() HasOne
+vender() HasOne
+tax() HasOne
+category() HasOne
+debitNote() HasMany
+getSubTotal() decimal
+getTotalTax() decimal
+getTotalDiscount() decimal
+getTotal() decimal
+getDue() decimal
}
class InvoiceProduct {
+uuid product_id
+uuid invoice_id
+integer quantity
+string tax
+decimal discount
+decimal total
+product() HasOne
}
class BillProduct {
+uuid product_id
+uuid bill_id
+uuid chart_account_id
+integer quantity
+string tax
+decimal discount
+decimal total
+product() HasOne
+chartAccount() HasOne
}
Invoice --> InvoiceProduct : "hasMany"
Invoice --> InvoicePayment : "hasMany"
Invoice --> Customer : "hasOne"
Invoice --> Tax : "hasOne"
Invoice --> CreditNote : "hasMany"
Bill --> BillProduct : "hasMany"
Bill --> BillPayment : "hasMany"
Bill --> Vender : "hasOne"
Bill --> Tax : "hasOne"
Bill --> DebitNote : "hasMany"
InvoiceProduct --> ProductService : "hasOne"
BillProduct --> ProductService : "hasOne"
BillProduct --> ChartOfAccount : "hasOne"
```

**Diagram sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)
- [InvoiceProduct.php](file://app/Models/InvoiceProduct.php#L1-L24)
- [BillProduct.php](file://app/Models/BillProduct.php#L1-L29)

**Section sources**
- [Invoice.php](file://app/Models/Invoice.php#L1-L160)
- [Bill.php](file://app/Models/Bill.php#L1-L149)

## Project and Task Relationships
The Project and Task entities in ERPGo SaaS implement a hierarchical relationship structure that supports project management functionality. The Project model serves as the parent entity, while Task represents the child entities that make up the project's work breakdown structure.

The Project model establishes several key relationships:
- A one-to-many relationship with ProjectTask through the `tasks` method, allowing a project to contain multiple tasks
- A many-to-many relationship with User through the `users` method using the `project_users` pivot table, enabling team collaboration
- A one-to-many relationship with Milestone through the `milestones` method for tracking project phases
- A one-to-many relationship with ActivityLog through the `activities` method for tracking project events
- A one-to-many relationship with ProjectExpense through the `expense` method for tracking project costs
- A one-to-one relationship with User through the `client` method to identify the project client

The ProjectTask model (which extends the base Task model) implements corresponding relationships:
- A one-to-one relationship with Project through the `project` method to identify the parent project
- A one-to-one relationship with TaskStage through the `stage` method for tracking task progress
- A one-to-one relationship with Milestone through the `milestone` method for milestone association
- A many-to-many relationship with User through the `users` method for task assignment
- A one-to-many relationship with TaskFile through the `taskFiles` method for document management
- A one-to-many relationship with TaskComment through the `comments` method for communication
- A one-to-many relationship with TaskChecklist through the `checklist` method for task completion tracking

The system includes comprehensive methods for managing project and task relationships, such as `getAssignedProjectTasks` for retrieving tasks assigned to a user, `project_progress` for calculating project completion percentage, and `deleteProject` for safely removing a project and its associated tasks and data.

```mermaid
classDiagram
class Project {
+string project_name
+date start_date
+date end_date
+uuid client_id
+string project_image
+decimal budget
+decimal estimated_hrs
+uuid project_stage_id
+text description
+string status
+text tags
+uuid created_by
+tasks() HasMany
+users() BelongsToMany
+client() HasOne
+milestones() HasMany
+activities() HasMany
+expense() HasMany
+projectAttachments() Collection
+project_progress(project, last_task) array
+getProjectAssignedTimesheetHTML() string
+deleteProject(project_id) void
+countTask(user_id) string
}
class ProjectTask {
+string name
+text description
+decimal estimated_hrs
+date start_date
+date end_date
+string priority
+string priority_color
+string assign_to
+uuid project_id
+uuid milestone_id
+uuid stage_id
+integer order
+uuid created_by
+is_favourite boolean
+is_complete boolean
+marked_at datetime
+progress integer
+project() HasOne
+stage() HasOne
+milestone() HasOne
+users() Collection
+taskFiles() HasMany
+comments() HasMany
+checklist() HasMany
+timesheets() HasMany
+deleteTask(task_ids) boolean
+getAllSectionedTaskList() array
}
class TaskFile {
+string file
+string name
+string extension
+string file_size
+uuid task_id
+string user_type
+uuid created_by
+user() HasOne
}
class TaskComment {
+text comment
+uuid task_id
+uuid user_id
+string user_type
+uuid created_by
+user() HasOne
}
Project --> ProjectTask : "hasMany"
ProjectTask --> Project : "belongsTo"
Project --> User : "belongsToMany"
ProjectTask --> TaskStage : "hasOne"
ProjectTask --> Milestone : "hasOne"
ProjectTask --> TaskFile : "hasMany"
ProjectTask --> TaskComment : "hasMany"
ProjectTask --> TaskChecklist : "hasMany"
TaskFile --> User : "hasOne"
TaskComment --> User : "hasOne"
```

**Diagram sources**
- [Project.php](file://app/Models/Project.php#L1-L488)
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)
- [TaskFile.php](file://app/Models/TaskFile.php#L1-L24)
- [TaskComment.php](file://app/Models/TaskComment.php#L1-L25)

**Section sources**
- [Project.php](file://app/Models/Project.php#L1-L488)
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)

## Lead and Deal Relationships
The Lead and Deal entities in ERPGo SaaS implement a sales pipeline relationship structure that supports CRM functionality. The Lead model represents potential customers or opportunities, while the Deal model represents qualified sales opportunities that have progressed through the sales funnel.

The Lead model establishes several key relationships:
- A one-to-one relationship with LeadStage through the `stage` method for tracking lead progression
- A one-to-one relationship with Pipeline through the `pipeline` method for pipeline association
- A many-to-many relationship with User through the `users` method using the `user_leads` pivot table for lead assignment
- A one-to-many relationship with LeadFile through the `files` method for document management
- A one-to-many relationship with LeadActivityLog through the `activities` method for tracking lead interactions
- A one-to-many relationship with LeadDiscussion through the `discussions` method for communication
- A one-to-many relationship with LeadCall through the `calls` method for call tracking
- A one-to-many relationship with LeadEmail through the `emails` method for email tracking

The Deal model implements corresponding relationships:
- A one-to-one relationship with Stage through the `stage` method for tracking deal progression
- A one-to-one relationship with Pipeline through the `pipeline` method for pipeline association
- A one-to-one relationship with Group through the `group` method for deal grouping
- A many-to-many relationship with User through the `users` method using the `user_deals` pivot table for deal assignment
- A many-to-many relationship with User (as clients) through the `clients` method using the `client_deals` pivot table for client association
- A one-to-many relationship with DealFile through the `files` method for document management
- A one-to-many relationship with DealTask through the `tasks` method for task management
- A one-to-many relationship with Invoice through the `invoices` method for revenue tracking
- A one-to-many relationship with DealCall through the `calls` method for call tracking
- A one-to-many relationship with DealEmail through the `emails` method for email tracking
- A one-to-many relationship with ActivityLog through the `activities` method for tracking deal events
- A one-to-many relationship with DealDiscussion through the `discussions` method for communication

The system includes methods for managing lead and deal relationships, such as `labels` for retrieving associated labels, `sources` for retrieving lead sources, and `products` for retrieving associated products. The Deal model also includes `getDealSummary` for calculating the total value of deals.

```mermaid
classDiagram
class Lead {
+string name
+string email
+string subject
+uuid user_id
+uuid pipeline_id
+uuid stage_id
+text sources
+text products
+text notes
+text labels
+integer order
+uuid created_by
+boolean is_active
+date date
+labels() Collection
+stage() HasOne
+files() HasMany
+pipeline() HasOne
+products() Collection
+sources() Collection
+users() BelongsToMany
+activities() HasMany
+discussions() HasMany
+calls() HasMany
+emails() HasMany
}
class Deal {
+string name
+decimal price
+uuid pipeline_id
+uuid stage_id
+uuid group_id
+text sources
+text products
+text notes
+text labels
+text permissions
+string status
+boolean is_active
+uuid created_by
+labels() Collection
+pipeline() HasOne
+stage() HasOne
+group() HasOne
+clients() BelongsToMany
+users() BelongsToMany
+products() Collection
+sources() Collection
+files() HasMany
+tasks() HasMany
+complete_tasks() HasMany
+invoices() HasMany
+calls() HasMany
+emails() HasMany
+activities() HasMany
+discussions() HasMany
+getDealSummary(deals) string
}
class UserLead {
+uuid user_id
+uuid lead_id
+getLeadUser() HasOne
}
class UserDeal {
+uuid user_id
+uuid deal_id
+getDealUser() HasOne
}
class ClientDeal {
+uuid client_id
+uuid deal_id
}
Lead --> LeadStage : "hasOne"
Lead --> Pipeline : "hasOne"
Lead --> User : "belongsToMany"
Lead --> LeadFile : "hasMany"
Lead --> LeadActivityLog : "hasMany"
Lead --> LeadDiscussion : "hasMany"
Lead --> LeadCall : "hasMany"
Lead --> LeadEmail : "hasMany"
Deal --> Stage : "hasOne"
Deal --> Pipeline : "hasOne"
Deal --> Group : "hasOne"
Deal --> User : "belongsToMany"
Deal --> User : "belongsToMany"
Deal --> DealFile : "hasMany"
Deal --> DealTask : "hasMany"
Deal --> Invoice : "hasMany"
Deal --> DealCall : "hasMany"
Deal --> DealEmail : "hasMany"
Deal --> ActivityLog : "hasMany"
Deal --> DealDiscussion : "hasMany"
UserLead --> User : "hasOne"
UserDeal --> User : "hasOne"
```

**Diagram sources**
- [Lead.php](file://app/Models/Lead.php#L1-L97)
- [Deal.php](file://app/Models/Deal.php#L1-L153)
- [UserLead.php](file://app/Models/UserLead.php#L1-L19)
- [UserDeal.php](file://app/Models/UserDeal.php#L1-L19)
- [ClientDeal.php](file://app/Models/ClientDeal.php#L1-L12)

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L1-L97)
- [Deal.php](file://app/Models/Deal.php#L1-L153)

## Polymorphic and Many-to-Many Relationships
ERPGo SaaS implements several polymorphic and many-to-many relationships to support flexible data associations across different entities. These relationships enable the system to handle complex business scenarios where entities need to be connected in multiple ways.

The system uses pivot tables to implement many-to-many relationships between entities:
- The `user_leads` table connects User and Lead entities, allowing users to be assigned to multiple leads and leads to have multiple responsible users
- The `user_deals` table connects User and Deal entities, enabling team collaboration on deals
- The `client_deals` table connects User (as clients) and Deal entities, allowing deals to be associated with specific clients
- The `project_users` table connects Project and User entities, enabling project team management

These many-to-many relationships are implemented using Laravel's `belongsToMany` method in the respective models. For example, the Lead model uses `belongsToMany('App\Models\User', 'user_leads', 'lead_id', 'user_id')` to define its relationship with users, specifying the pivot table name and foreign key columns.

The system also implements polymorphic-like relationships through string-based associations, such as in the Task model which has a `module_type` and `module_id` that can reference different types of parent entities. This allows tasks to be associated with various modules in the system.

Additionally, the system uses serialized arrays to store multiple relationships in single fields, such as the `sources`, `products`, and `labels` fields in both Lead and Deal models, which store comma-separated IDs that are exploded and used to retrieve related entities through model methods.

```mermaid
classDiagram
class UserLead {
+uuid user_id FK
+uuid lead_id FK
+getLeadUser() HasOne
}
class UserDeal {
+uuid user_id FK
+uuid deal_id FK
+getDealUser() HasOne
}
class ClientDeal {
+uuid client_id FK
+uuid deal_id FK
}
class ProjectUser {
+uuid project_id FK
+uuid user_id FK
+uuid invited_by
+projectUsers() HasOne
}
User "1" -- "0..*" UserLead : "via"
Lead "1" -- "0..*" UserLead : "via"
User "1" -- "0..*" UserDeal : "via"
Deal "1" -- "0..*" UserDeal : "via"
User "1" -- "0..*" ClientDeal : "via"
Deal "1" -- "0..*" ClientDeal : "via"
Project "1" -- "0..*" ProjectUser : "via"
User "1" -- "0..*" ProjectUser : "via"
```

**Diagram sources**
- [UserLead.php](file://app/Models/UserLead.php#L1-L19)
- [UserDeal.php](file://app/Models/UserDeal.php#L1-L19)
- [ClientDeal.php](file://app/Models/ClientDeal.php#L1-L12)
- [ProjectUser.php](file://app/Models/ProjectUser.php#L1-L22)

**Section sources**
- [UserLead.php](file://app/Models/UserLead.php#L1-L19)
- [UserDeal.php](file://app/Models/UserDeal.php#L1-L19)
- [ClientDeal.php](file://app/Models/ClientDeal.php#L1-L12)
- [ProjectUser.php](file://app/Models/ProjectUser.php#L1-L22)

## Relationship Query Patterns and Optimization
The ERPGo SaaS application implements various relationship query patterns and optimization techniques to ensure efficient data retrieval and prevent performance issues such as the N+1 query problem.

The system uses eager loading extensively through Laravel's `with` method to load related entities in a single query rather than multiple queries. For example, in the Customer model, the `customerTotalInvoiceSum` method uses `with('items')` to eager load invoice products when calculating the total invoice sum. Similarly, the Vendor model's `vendorTotalBillSum` method uses `with(['items'])` to eager load bill products.

The application also implements caching strategies to reduce database queries. The Plan model uses a static property `$getplans` to cache plan data, preventing repeated database queries when retrieving the same plan information. This pattern is evident in the `getPlan` method which checks if the plan data is already cached before querying the database.

For complex queries involving multiple relationships, the system uses database query builders with joins to optimize performance. The `getInvoiceProductsData` and `getBillProductsData` methods in the User model use complex DB::table queries with joins and subqueries to calculate financial totals efficiently.

The application implements pagination and filtering to manage large datasets. Methods like `customerInvoice` and `vendorBill` retrieve collections of related entities with ordering applied, while progress tracking methods like `invoiceChartData` and `billChartData` aggregate data across time periods to provide summarized views.

To prevent memory issues with large datasets, the system uses chunking and lazy collections where appropriate. The `deleteTask` method in the ProjectTask model processes task deletions in a loop rather than loading all tasks into memory at once.

```mermaid
flowchart TD
Start([Start Query]) --> CheckCache["Check if data is cached"]
CheckCache --> |Yes| ReturnCached["Return cached data"]
CheckCache --> |No| BuildQuery["Build Eloquent Query"]
BuildQuery --> AddEagerLoading["Add with() for eager loading"]
AddEagerLoading --> ApplyFilters["Apply filters and conditions"]
ApplyFilters --> ExecuteQuery["Execute query"]
ExecuteQuery --> ProcessResults["Process results"]
ProcessResults --> CacheResults["Cache results if appropriate"]
CacheResults --> ReturnResults["Return results"]
ReturnCached --> ReturnResults
ReturnResults --> End([End])
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
style CheckCache fill:#bbf,stroke:#333
style ReturnCached fill:#cf9,stroke:#333
style BuildQuery fill:#bbf,stroke:#333
style AddEagerLoading fill:#bbf,stroke:#333
style ApplyFilters fill:#bbf,stroke:#333
style ExecuteQuery fill:#bbf,stroke:#333
style ProcessResults fill:#bbf,stroke:#333
style CacheResults fill:#bbf,stroke:#333
style ReturnResults fill:#cf9,stroke:#333
```

**Diagram sources**
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)

**Section sources**
- [Customer.php](file://app/Models/Customer.php#L1-L284)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [User.php](file://app/Models/User.php#L1-L799)
- [Plan.php](file://app/Models/Plan.php#L1-L72)

## Conclusion
The ERPGo SaaS application implements a comprehensive entity relationship model that connects various business components through Laravel Eloquent relationships. The system features a well-structured hierarchy with User as the central entity that establishes ownership and access control across the application. The relationships between core entities such as User, Plan, Customer, Vendor, Invoice, Bill, Project, Task, Lead, and Deal are implemented using appropriate Eloquent relationship types including one-to-many, many-to-many, and polymorphic associations.

The implementation follows Laravel best practices with proper foreign key constraints, cascading behaviors, and integrity constraints to maintain data consistency. The system includes utility methods for common operations and calculations, making it easier to work with related data. Performance optimization techniques such as eager loading, caching, and efficient query patterns are employed to ensure the application remains responsive even with large datasets.

The modular design of the relationship system allows for flexibility and extensibility, enabling the addition of new entities and relationships as business requirements evolve. The consistent implementation patterns across similar entities (such as Customer/Vendor and Invoice/Bill) promote code reuse and maintainability. Overall, the entity relationship model in ERPGo SaaS provides a solid foundation for a comprehensive business management system that integrates CRM, accounting, project management, and HR functionalities.

[No sources needed since this section summarizes without analyzing specific files]