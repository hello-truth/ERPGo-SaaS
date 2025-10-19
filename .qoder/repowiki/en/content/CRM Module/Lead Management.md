# Lead Management

<cite>
**Referenced Files in This Document**   
- [Lead.php](file://app/Models/Lead.php)
- [LeadController.php](file://app/Http/Controllers/LeadController.php)
- [Source.php](file://app/Models/Source.php)
- [LeadStage.php](file://app/Models/LeadStage.php)
- [LeadImport.php](file://app/Imports/LeadImport.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Lead Capture Methods](#lead-capture-methods)
3. [Lead Model and Attributes](#lead-model-and-attributes)
4. [Lead Relationships](#lead-relationships)
5. [Lead Qualification Process](#lead-qualification-process)
6. [Lead to Deal Conversion](#lead-to-deal-conversion)
7. [LeadController Methods](#leadcontroller-methods)
8. [Data Validation and Duplicate Handling](#data-validation-and-duplicate-handling)
9. [Integration with External Systems](#integration-with-external-systems)
10. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Introduction
The Lead Management sub-feature within the CRM module provides a comprehensive system for capturing, qualifying, and converting leads into deals. This documentation details the implementation of lead capture through various methods, the qualification process involving lead scoring and stage progression, and the conversion workflow from lead to deal. The system is designed to be accessible to beginners while providing sufficient technical depth for experienced developers to understand and extend its functionality.

## Lead Capture Methods
The system supports multiple methods for capturing leads, including web forms, CSV imports, and API endpoints. Each method follows a consistent validation and storage pattern to ensure data integrity.

### Web Form Capture
Leads can be captured through web forms with validation for required fields such as name, email, and subject. The form submission is processed by the `store` method in the LeadController, which validates the input and creates a new lead record.

### CSV Import
The system supports CSV import of leads through the LeadImport class. This feature allows bulk import of lead data, which is particularly useful for migrating existing lead databases or importing leads from external sources.

### API Endpoints
API endpoints are available for programmatic lead creation, allowing integration with external systems and custom applications. The API follows REST principles and provides authentication and authorization mechanisms to ensure data security.

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L100-L150)
- [LeadImport.php](file://app/Imports/LeadImport.php#L0-L20)

## Lead Model and Attributes
The Lead model represents the core entity in the lead management system. It contains various attributes that capture essential information about potential customers.

### Core Attributes
The Lead model includes the following key attributes:
- **name**: The name of the lead (individual or organization)
- **email**: The email address for communication
- **phone**: Contact phone number
- **subject**: Brief description or subject of interest
- **date**: Date when the lead was created
- **is_active**: Status flag indicating if the lead is active

### Additional Attributes
- **pipeline_id**: Reference to the sales pipeline the lead belongs to
- **stage_id**: Current stage in the sales process
- **sources**: Comma-separated list of source IDs
- **products**: Comma-separated list of product IDs of interest
- **notes**: Additional information or comments about the lead
- **labels**: Categorization labels for the lead
- **order**: Position in the current stage for drag-and-drop ordering

```mermaid
classDiagram
class Lead {
+string name
+string email
+string phone
+string subject
+date date
+boolean is_active
+int pipeline_id
+int stage_id
+string sources
+string products
+text notes
+string labels
+int order
+int created_by
+int user_id
+int is_converted
}
```

**Diagram sources**
- [Lead.php](file://app/Models/Lead.php#L7-L35)

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L7-L35)

## Lead Relationships
The Lead model establishes relationships with several other entities in the system, creating a comprehensive network of connected data.

### Relationship with LeadStage
Each lead is associated with a specific stage in a sales pipeline. The relationship is defined by the `stage_id` field in the Lead model, which references the LeadStage model. This relationship determines the current position of the lead in the sales process.

### Relationship with Source
Leads can have multiple sources, which are tracked through the `sources` attribute. This field contains a comma-separated list of source IDs that reference the Source model. This allows for tracking where leads originate from, such as website forms, referrals, or marketing campaigns.

### Relationship with User
Leads are assigned to one or more users through the UserLead pivot table. This many-to-many relationship allows multiple team members to collaborate on a single lead. The relationship is managed through the `users()` method in the Lead model.

```mermaid
erDiagram
LEAD {
int id PK
string name
string email
string phone
string subject
int pipeline_id FK
int stage_id FK
string sources
string products
text notes
string labels
int order
int created_by
int user_id
int is_converted
boolean is_active
}
LEAD_STAGE {
int id PK
string name
int pipeline_id FK
int created_by
int order
}
SOURCE {
int id PK
string name
int created_by
}
USER {
int id PK
string name
string email
string type
int created_by
}
USER_LEAD {
int user_id FK
int lead_id FK
}
LEAD ||--o{ LEAD_STAGE : "current stage"
LEAD }o--|| SOURCE : "sources"
LEAD }o--o{ USER : "assigned to"
```

**Diagram sources**
- [Lead.php](file://app/Models/Lead.php#L37-L95)
- [Source.php](file://app/Models/Source.php#L7-L13)
- [LeadStage.php](file://app/Models/LeadStage.php#L7-L26)

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L37-L95)
- [Source.php](file://app/Models/Source.php#L7-L13)
- [LeadStage.php](file://app/Models/LeadStage.php#L7-L26)

## Lead Qualification Process
The lead qualification process involves tracking lead progression through various stages, scoring based on engagement, and monitoring source effectiveness.

### Lead Scoring
While explicit lead scoring is not implemented in the current model, the system provides the foundation for implementing scoring through custom fields and activity tracking. The `activities()` relationship in the Lead model allows tracking of all interactions with the lead, which can be used to calculate a score based on engagement level.

### Source Tracking
The system tracks lead sources through the `sources()` method in the Lead model. This method returns all sources associated with a lead by parsing the comma-separated IDs in the `sources` field and querying the Source model. This allows for analyzing which sources generate the most qualified leads.

### Stage Progression
Leads progress through stages defined in the LeadStage model. The `order()` method in LeadController handles drag-and-drop reordering of leads within stages and moving leads between stages. When a lead is moved to a new stage, a log entry is created in the LeadActivityLog model to track the change.

**Section sources**
- [Lead.php](file://app/Models/Lead.php#L55-L70)
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L600-L650)

## Lead to Deal Conversion
The conversion process transforms a qualified lead into a deal, transferring relevant data and establishing relationships with clients and team members.

### Conversion Workflow
The conversion process begins with the `showConvertToDeal` method, which displays a form for selecting or creating a client. The `convertToDeal` method then handles the actual conversion, creating a new Deal record and transferring relevant data from the lead.

### Data Migration
During conversion, selected data from the lead is migrated to the new deal:
- Sources, products, and notes can be transferred based on user selection
- Discussions, files, calls, and emails are optionally transferred to the deal
- The lead's assigned users are transferred to the deal through the UserDeal table

### Relationship Establishment
The conversion process establishes several important relationships:
- A ClientDeal record is created to link the deal with a client
- UserDeal records are created for each user previously assigned to the lead
- The lead's `is_converted` field is updated with the deal ID to indicate successful conversion

```mermaid
sequenceDiagram
participant User
participant LeadController
participant Deal
participant Client
participant UserDeal
User->>LeadController : Request convert lead
LeadController->>LeadController : Show conversion form
User->>LeadController : Submit conversion data
LeadController->>Client : Create or select client
alt New client
Client->>Client : Create new client record
else Existing client
Client->>Client : Retrieve existing client
end
LeadController->>Deal : Create new deal
LeadController->>Client : Link deal to client
LeadController->>UserDeal : Transfer lead users to deal
LeadController->>LeadController : Transfer selected data
LeadController->>Lead : Update is_converted field
LeadController->>User : Return success response
```

**Diagram sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L1177-L1500)

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L1177-L1500)

## LeadController Methods
The LeadController contains various methods for managing leads throughout their lifecycle.

### CRUD Operations
The controller implements standard CRUD operations:
- `index()`: Displays the lead pipeline view
- `create()`: Shows the form for creating a new lead
- `store()`: Processes the creation of a new lead
- `edit()`: Shows the form for editing a lead
- `update()`: Processes lead updates
- `destroy()`: Deletes a lead and related records

### Import Functionality
The controller supports CSV import through integration with the LeadImport class. This functionality allows bulk creation of leads from external data sources.

### Conversion Methods
The controller includes specialized methods for converting leads to deals:
- `showConvertToDeal()`: Displays the conversion form
- `convertToDeal()`: Processes the conversion and data transfer

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L50-L1500)

## Data Validation and Duplicate Handling
The system implements several mechanisms to ensure data quality and handle potential duplicates.

### Input Validation
All lead creation and update operations include validation rules:
- Name, email, and subject are required fields
- Email format is validated
- Pipeline, user, and stage assignments are required for updates

### Duplicate Prevention
While explicit duplicate detection is not implemented, the system provides mechanisms to minimize duplicates:
- Email uniqueness is enforced when creating new clients during conversion
- The system allows searching and viewing existing leads before creating new ones
- Users can check for existing clients with the same email during conversion

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L100-L150)

## Integration with External Systems
The lead management system integrates with various external systems to enhance functionality.

### Email Marketing Integration
The system can send notifications to email marketing platforms through webhook integration. When a new lead is created or a lead is converted to a deal, webhook calls can be triggered to notify external marketing systems.

### Notification Systems
The system supports integration with multiple notification channels:
- Slack notifications for new leads and conversions
- Telegram notifications for important events
- Webhook calls for custom integrations

### Storage Integration
The system integrates with the file storage system to manage lead-related files. When files are uploaded, they are stored in the `lead_files` directory with unique naming to prevent conflicts.

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L150-L200)

## Common Issues and Troubleshooting
This section addresses common issues that may arise when using the lead management system.

### Permission Denied Errors
Users may encounter "Permission Denied" errors when attempting to access or modify leads. These errors occur when:
- The user lacks the required permissions for the operation
- The user is not the creator of the lead (for certain operations)
- The user is not assigned to the lead

### Pipeline and Stage Configuration
Issues may arise if pipelines or stages are not properly configured:
- Leads cannot be created if no pipeline exists
- Leads cannot be created if the selected pipeline has no stages
- Default pipeline settings should be configured for optimal user experience

### Data Transfer Issues
During lead-to-deal conversion, data transfer issues may occur:
- File transfer may fail if the source files are missing
- Discussion transfer may be incomplete if permission checks fail
- Email transfer may not include all historical communications

**Section sources**
- [LeadController.php](file://app/Http/Controllers/LeadController.php#L100-L1500)