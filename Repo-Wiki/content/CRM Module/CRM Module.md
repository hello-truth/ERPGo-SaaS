# CRM Module

<cite>
**Referenced Files in This Document**   
- [Lead.php](file://app/Models/Lead.php)
- [Deal.php](file://app/Models/Deal.php)
- [Pipeline.php](file://app/Models/Pipeline.php)
- [Source.php](file://app/Models/Source.php)
- [LeadStage.php](file://app/Models/LeadStage.php)
- [Stage.php](file://app/Models/Stage.php)
- [leads/index.blade.php](file://resources/views/leads/index.blade.php)
- [deals/index.blade.php](file://resources/views/deals/index.blade.php)
- [pipelines/index.blade.php](file://resources/views/pipelines/index.blade.php)
- [sources/index.blade.php](file://resources/views/sources/index.blade.php)
- [LeadController.php](file://app/Http/Controllers/LeadController.php)
- [DealController.php](file://app/Http/Controllers/DealController.php)
</cite>

## Table of Contents
1. [Lead Management](#lead-management)
2. [Deal Tracking System](#deal-tracking-system)
3. [Contact and Customer Management](#contact-and-customer-management)
4. [Pipeline Visualization](#pipeline-visualization)
5. [Lead and Deal Model Implementation](#lead-and-deal-model-implementation)
6. [Common CRM Workflows](#common-crm-workflows)
7. [System Integration](#system-integration)

## Lead Management

The CRM module in ERPGo SaaS provides a comprehensive lead management system that handles lead capture, qualification, and conversion to deals. Leads are captured through the system interface with essential information including name, email, subject, phone, and associated users. The `Lead` model (Lead.php) defines the structure of lead data and its relationships with other entities such as users, pipelines, stages, sources, and products.

Lead qualification is managed through a stage-based system where leads progress through different stages within a pipeline. Each lead is assigned to a pipeline and a specific stage, allowing for systematic qualification and tracking of lead progression. The system supports multiple users being assigned to a single lead, facilitating team collaboration on lead nurturing.

Lead conversion to deals is facilitated through the system's integration between the lead and deal modules. When a lead is qualified and ready to become a business opportunity, it can be converted into a deal, transferring relevant information and maintaining the relationship between the original lead and the new deal.

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L1-L96)
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L1-L799)
- [leads/index.blade.php](file://resources/views/leads/index.blade.php#L1-L235)

## Deal Tracking System

The deal tracking system in ERPGo SaaS is designed to manage sales opportunities through their entire lifecycle. Deals are organized within pipelines and progress through various stages, enabling sales teams to track the status of each opportunity. The `Deal` model (Deal.php) defines the core structure of deals with attributes such as name, price, pipeline_id, stage_id, status, and relationships to clients, users, products, and sources.

The system supports three main deal statuses: Active, Won, and Loss, allowing for clear tracking of deal outcomes. Each deal is associated with a pipeline and stage, providing a structured approach to sales forecasting and performance analysis. The deal tracking system includes comprehensive features for managing deal details, including notes, labels, permissions, and custom fields.

Sales forecasting is enabled through the system's ability to calculate deal values and track them across different time periods (total, this month, this week, last 30 days). This provides valuable insights into sales performance and revenue projections. The system also supports deal assignment to multiple users and clients, facilitating collaboration and client engagement throughout the sales process.

**Section sources**
- [Deal.php](file://app/Models/Deal.php#L1-L152)
- [DealController.php](file://app/Http/Controllers/DealController.php#L1-L799)
- [deals/index.blade.php](file://resources/views/deals/index.blade.php#L1-L425)

## Contact and Customer Management

The CRM module includes robust contact and customer management capabilities that integrate with both leads and deals. Customer profiles are managed through the User model with a 'client' type, allowing for comprehensive customer information storage including name, email, phone, and avatar. The system maintains communication history through various interaction types including emails, calls, discussions, and file exchanges.

Each lead and deal maintains a record of interactions through associated models such as LeadEmail, LeadCall, LeadDiscussion, DealEmail, DealCall, and DealDiscussion. These models track all customer interactions, providing a complete history of communications. The system also supports file management for both leads and deals through LeadFile and DealFile models, allowing users to attach relevant documents to customer records.

Customer relationships are further enhanced through the ability to assign multiple users to leads and deals, track activities through ActivityLog models, and maintain detailed notes. The system also supports labeling of both leads and deals, enabling categorization and filtering of customer records based on various criteria.

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L1-L96)
- [Deal.php](file://app/Models/Deal.php#L1-L152)
- [User.php](file://app/Models/User.php#L1-L100)

## Pipeline Visualization

The CRM module features an intuitive pipeline visualization system that uses a kanban-style board to display leads and deals across different stages. The visualization is implemented in the index.blade.php views for both leads and deals, utilizing drag-and-drop functionality powered by the Dragula JavaScript library.

The pipeline visualization allows users to easily move leads and deals between stages by dragging and dropping cards from one column to another. Each column represents a stage in the pipeline, and cards within the columns represent individual leads or deals. The system provides real-time updates when items are moved between stages, with AJAX calls to update the database and reflect changes immediately in the interface.

Stage management is integrated into the pipeline system, allowing administrators to create, edit, and reorder stages within each pipeline. The order of items within each stage can also be customized, providing flexibility in how opportunities are prioritized within each stage. The visualization includes key information on each card such as the lead/deal name, associated users, product and source counts, and labels, providing a comprehensive overview at a glance.

```mermaid
flowchart TD
A[Pipeline Selection] --> B[Stage Columns]
B --> C[Drag and Drop Functionality]
C --> D[Stage Reassignment]
D --> E[Order Update]
E --> F[AJAX Request]
F --> G[Database Update]
G --> H[Real-time UI Refresh]
I[Stage Management] --> J[Create/Edit Stages]
J --> K[Reorder Stages]
K --> B
```

**Diagram sources **
- [leads/index.blade.php](file://resources/views/leads/index.blade.php#L1-L235)
- [deals/index.blade.php](file://resources/views/deals/index.blade.php#L1-L425)

## Lead and Deal Model Implementation

The implementation of the Lead and Deal models follows an object-oriented approach with clear relationships to other entities in the system. The `Lead` model (Lead.php) and `Deal` model (Deal.php) both extend the base Eloquent Model class and define various relationships through methods such as hasOne, hasMany, belongsToMany, and custom relationship methods.

The Lead model has relationships with:
- Pipeline (hasOne): Associates a lead with a specific pipeline
- Stage (hasOne): Links a lead to its current stage
- Users (belongsToMany): Connects leads to multiple users through the user_leads pivot table
- Sources and Products (custom methods): Handles comma-separated IDs for multiple selections
- Files, Discussions, Calls, Emails, and Activities (hasMany): Manages associated records

Similarly, the Deal model has relationships with:
- Pipeline and Stage (hasOne): Connects deals to their pipeline and stage
- Clients and Users (belongsToMany): Associates deals with multiple clients and users
- Products and Sources (custom methods): Handles multiple selections
- Files, Tasks, Invoices, Calls, Emails, Discussions, and Activities (hasMany): Manages associated records

Both models implement fillable attributes for mass assignment and include custom methods for retrieving related data such as labels, sources, and products. The models also include static properties for defining permissions and statuses, providing a centralized location for these values.

```mermaid
classDiagram
class Lead {
+string name
+string email
+string subject
+int user_id
+int pipeline_id
+int stage_id
+string sources
+string products
+string notes
+string labels
+int order
+int created_by
+bool is_active
+date date
+pipeline() LeadStage
+stage() LeadStage
+users() User
+sources() Source
+products() ProductService
+files() LeadFile
+discussions() LeadDiscussion
+calls() LeadCall
+emails() LeadEmail
+activities() LeadActivityLog
}
class Deal {
+string name
+float price
+int pipeline_id
+int stage_id
+int group_id
+string sources
+string products
+int created_by
+string notes
+string labels
+string permissions
+string status
+bool is_active
+pipeline() Pipeline
+stage() Stage
+clients() User
+users() User
+sources() Source
+products() ProductService
+files() DealFile
+tasks() DealTask
+invoices() Invoice
+calls() DealCall
+emails() DealEmail
+activities() ActivityLog
+discussions() DealDiscussion
+getDealSummary(deals) string
}
class Pipeline {
+string name
+int created_by
+stages() Stage
+leadStages() LeadStage
}
class Stage {
+string name
+int pipeline_id
+int created_by
+int order
+deals() Deal
}
class LeadStage {
+string name
+int pipeline_id
+int created_by
+int order
+lead() Lead
}
class Source {
+string name
+int created_by
}
Lead --> Pipeline : "belongsTo"
Lead --> LeadStage : "belongsTo"
Lead --> User : "belongsToMany"
Lead --> Source : "many-to-many"
Lead --> ProductService : "many-to-many"
Lead --> LeadFile : "has many"
Lead --> LeadDiscussion : "has many"
Lead --> LeadCall : "has many"
Lead --> LeadEmail : "has many"
Lead --> LeadActivityLog : "has many"
Deal --> Pipeline : "belongsTo"
Deal --> Stage : "belongsTo"
Deal --> User : "belongsToMany"
Deal --> Source : "many-to-many"
Deal --> ProductService : "many-to-many"
Deal --> DealFile : "has many"
Deal --> DealTask : "has many"
Deal --> Invoice : "has many"
Deal --> DealCall : "has many"
Deal --> DealEmail : "has many"
Deal --> ActivityLog : "has many"
Deal --> DealDiscussion : "has many"
Pipeline --> Stage : "has many"
Pipeline --> LeadStage : "has many"
```

**Diagram sources **
- [Lead.php](file://app/Models/Lead.php#L1-L96)
- [Deal.php](file://app/Models/Deal.php#L1-L152)
- [Pipeline.php](file://app/Models/Pipeline.php#L1-L23)
- [Stage.php](file://app/Models/Stage.php#L1-L20)
- [LeadStage.php](file://app/Models/LeadStage.php#L1-L26)
- [Source.php](file://app/Models/Source.php#L1-L13)

## Common CRM Workflows

The CRM module supports several common business workflows that streamline sales and customer management processes. These workflows are designed to enhance productivity and ensure consistent handling of customer interactions.

Lead nurturing workflow begins with lead creation through the system interface or CSV import. Once created, leads are assigned to users and pipelines, and users can add notes, files, and communications to nurture the lead. The system sends automated notifications when leads are assigned to users, ensuring timely follow-up. Users can update lead information, add labels for categorization, and track all interactions in the activity log.

Deal progression workflow starts with deal creation, where users specify the deal name, price, pipeline, and associated clients. As deals progress through stages, the system automatically logs stage changes and can send notifications to involved parties. Users can manage deal tasks, track completion status, and associate invoices with deals. The drag-and-drop interface allows for easy movement of deals between stages, reflecting changes in the sales process.

Customer follow-up workflow is supported through the system's communication tracking features. Users can record emails, calls, and discussions related to both leads and deals, creating a complete communication history. The system also supports file attachments, allowing users to share documents with customers. Automated email templates can be used for common follow-up scenarios, ensuring consistent messaging.

```mermaid
flowchart TD
A[Lead Creation] --> B[Lead Assignment]
B --> C[Lead Nurturing]
C --> D[Add Notes/Files]
D --> E[Record Communications]
E --> F[Evaluate Qualification]
F --> G{Qualified?}
G --> |Yes| H[Convert to Deal]
G --> |No| I[Archive Lead]
H --> J[Deal Creation]
J --> K[Deal Progression]
K --> L[Task Management]
L --> M[Stage Advancement]
M --> N{Deal Outcome}
N --> |Won| O[Close Deal]
N --> |Loss| P[Analyze Reasons]
Q[Customer Follow-up] --> R[Record Interaction]
R --> S[Schedule Next Contact]
S --> T[Send Communication]
T --> U[Update Status]
U --> Q
```

**Diagram sources **
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L1-L799)
- [DealController.php](file://app/Http/Controllers/DealController.php#L1-L799)

## System Integration

The CRM module integrates with various system components to provide a comprehensive business management solution. Email integration is implemented through the SendLeadEmail and SendDealEmail mail classes, which handle automated email notifications for lead and deal events. The system uses Laravel's mail functionality to send emails to users and clients when important events occur, such as lead assignment or deal creation.

Calendar integration is achieved through the display of deal tasks in a calendar view, allowing users to visualize upcoming tasks and deadlines. The system extracts task information from deals and formats it for display in a calendar interface, providing a unified view of sales activities.

Notification systems are integrated through multiple channels including in-app notifications, email, Slack, and Telegram. The Utility class provides methods for sending notifications through these different channels, allowing users to choose their preferred notification method. Webhook integration enables the system to communicate with external services when specific events occur, such as creating a new lead or deal.

The integration with the email system is particularly comprehensive, supporting both outgoing notifications and incoming email parsing. The system can send templated emails for various scenarios and track email communications with leads and deals. Notification templates can be customized to match organizational branding and messaging requirements.

**Section sources**
- [Mail/SendLeadEmail.php](file://app/Mail/SendLeadEmail.php#L1-L10)
- [Mail/SendDealEmail.php](file://app/Mail/SendDealEmail.php#L1-L10)
- [Utility.php](file://app/Models/Utility.php#L1-L100)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L20)