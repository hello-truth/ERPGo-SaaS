# Custom Fields

<cite>
**Referenced Files in This Document**   
- [CustomField.php](file://app/Models/CustomField.php)
- [CustomFieldValue.php](file://app/Models/CustomFieldValue.php)
- [CreateCustomFieldsTable.php](file://database/migrations/2020_04_24_023732_create_custom_fields_table.php)
- [CreateCustomFieldValuesTable.php](file://database/migrations/2020_04_24_024217_create_custom_field_values_table.php)
- [CustomFieldController.php](file://app/Http/Controllers/CustomFieldController.php)
- [formBuilder.blade.php](file://resources/views/customFields/formBuilder.blade.php)
- [customer/create.blade.php](file://resources/views/customer/create.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Database Schema](#database-schema)
3. [Model Implementation](#model-implementation)
4. [Polymorphic Relationships](#polymorphic-relationships)
5. [CRUD Operations](#crud-operations)
6. [Field Type Configuration](#field-type-configuration)
7. [Dynamic Form Rendering](#dynamic-form-rendering)
8. [Performance Considerations](#performance-considerations)
9. [Migration Strategies](#migration-strategies)

## Introduction
The Custom Fields system in ERPGo SaaS enables users to extend standard entities such as leads, deals, and customers with additional data fields. This flexible system supports various field types and is implemented through a polymorphic relationship pattern that allows custom fields to be attached to multiple entity types without modifying their core database schemas.

**Section sources**
- [CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

## Database Schema
The custom fields system consists of two primary database tables: `custom_fields` and `custom_field_values`. The `custom_fields` table stores metadata about each custom field including its name, type, and associated module. The `custom_field_values` table stores the actual values for these fields across different entities, using a composite unique constraint on `record_id` and `field_id` to prevent duplicate entries.

```mermaid
erDiagram
CUSTOM_FIELDS {
bigint id PK
string name
string type
string module
integer created_by
timestamp created_at
timestamp updated_at
}
CUSTOM_FIELD_VALUES {
bigint id PK
bigint record_id
bigint field_id FK
string value
timestamp created_at
timestamp updated_at
}
CUSTOM_FIELDS ||--o{ CUSTOM_FIELD_VALUES : "has"
```

**Diagram sources**
- [CreateCustomFieldsTable.php](file://database/migrations/2020_04_24_023732_create_custom_fields_table.php#L1-L37)
- [CreateCustomFieldValuesTable.php](file://database/migrations/2020_04_24_024217_create_custom_field_values_table.php#L1-L43)

## Model Implementation
The `CustomField` model defines the core structure and behavior of custom fields, including supported field types and modules. It provides static methods for saving and retrieving custom field data through direct database queries. The `CustomFieldValue` model represents individual field value instances and maintains a foreign key relationship with the `custom_fields` table.

```mermaid
classDiagram
class CustomField {
+string name
+string type
+string module
+integer created_by
+static array $fieldTypes
+static array $modules
+saveData(object, array) void
+getData(object, string) Collection
+getShowData(object, string) Collection
}
class CustomFieldValue {
+bigint record_id
+bigint field_id
+string value
}
CustomField --> CustomFieldValue : "has many"
```

**Diagram sources**
- [CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

**Section sources**
- [CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

## Polymorphic Relationships
The system implements a manual polymorphic relationship pattern where custom fields are associated with different entity types through the `module` field in the `CustomField` model. Supported modules include customer, vendor, product, proposal, invoice, bill, and account. The actual field values are linked to specific records via the `record_id` field in `CustomFieldValue`, which references the primary key of the associated entity.

**Section sources**
- [CustomField.php](file://app/Models/CustomField.php#L15-L25)
- [CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

## CRUD Operations
The `CustomFieldController` handles all CRUD operations for custom fields with proper authorization checks. The controller ensures that users can only manage custom fields they created through the `created_by` relationship. Operations include creating new fields, editing existing ones, and deleting fields, with appropriate validation rules applied to ensure data integrity.

```mermaid
sequenceDiagram
participant User
participant Controller as CustomFieldController
participant Model as CustomField
participant DB as Database
User->>Controller : POST /custom-field (store)
Controller->>Controller : Validate input
Controller->>Model : Create new instance
Model->>DB : Insert record
DB-->>Model : Success
Model-->>Controller : Saved model
Controller-->>User : Redirect with success message
User->>Controller : PUT /custom-field/{id} (update)
Controller->>Controller : Check ownership
Controller->>Controller : Validate input
Controller->>Model : Update name
Model->>DB : Update record
DB-->>Model : Success
Model-->>Controller : Updated model
Controller-->>User : Redirect with success message
```

**Diagram sources**
- [CustomFieldController.php](file://app/Http/Controllers/CustomFieldController.php#L1-L168)

**Section sources**
- [CustomFieldController.php](file://app/Http/Controllers/CustomFieldController.php#L1-L168)

## Field Type Configuration
The system supports multiple field types including text, email, number, date, and textarea. These types are defined in the `CustomField::$fieldTypes` static array and determine both the database storage format and the HTML input element used for rendering. Each field is associated with a specific module, allowing administrators to configure custom fields for different entity types.

**Section sources**
- [CustomField.php](file://app/Models/CustomField.php#L15-L25)

## Dynamic Form Rendering
Custom fields are dynamically rendered in forms using the `formBuilder.blade.php` partial view. This template iterates through available custom fields and generates appropriate input elements based on the field type. The rendered fields are included in entity creation forms such as customer, lead, and deal forms, allowing users to input values for custom fields alongside standard fields.

```mermaid
flowchart TD
Start([Form Rendering]) --> CheckCustomFields{"Has custom fields?"}
CheckCustomFields --> |Yes| LoopFields[Loop through custom fields]
LoopFields --> CheckType{"Field type?"}
CheckType --> |Text| RenderText[Render text input]
CheckType --> |Email| RenderEmail[Render email input]
CheckType --> |Number| RenderNumber[Render number input]
CheckType --> |Date| RenderDate[Render date input]
CheckType --> |Textarea| RenderTextarea[Render textarea]
RenderText --> AddToForm
RenderEmail --> AddToForm
RenderNumber --> AddToForm
RenderDate --> AddToForm
RenderTextarea --> AddToForm
AddToForm --> ContinueLoop
ContinueLoop --> MoreFields{"More fields?"}
MoreFields --> |Yes| LoopFields
MoreFields --> |No| EndForm[Complete form rendering]
CheckCustomFields --> |No| EndForm
EndForm --> End([Form Ready])
```

**Diagram sources**
- [formBuilder.blade.php](file://resources/views/customFields/formBuilder.blade.php#L1-L52)
- [customer/create.blade.php](file://resources/views/customer/create.blade.php#L1-L162)

**Section sources**
- [formBuilder.blade.php](file://resources/views/customFields/formBuilder.blade.php#L1-L52)
- [customer/create.blade.php](file://resources/views/customer/create.blade.php#L1-L162)

## Performance Considerations
The custom fields system may experience performance degradation when dealing with large numbers of fields or records due to the need for multiple database queries to retrieve and save field values. The current implementation uses direct DB queries in the `saveData` method which bypasses Eloquent's relationship management but provides better performance for bulk operations. For high-volume scenarios, consider implementing caching strategies for custom field definitions and optimizing queries used in data retrieval methods.

**Section sources**
- [CustomField.php](file://app/Models/CustomField.php#L27-L75)

## Migration Strategies
When upgrading the system or migrating data, special attention must be paid to custom field data. Since field values are stored separately from the main entities, migration scripts must ensure consistency between custom field definitions and their associated values. When modifying or removing custom fields, existing field values should be preserved or explicitly handled to prevent data loss. The foreign key constraint with cascade deletion ensures that when a custom field is removed, all its associated values are automatically cleaned up.

**Section sources**
- [CreateCustomFieldValuesTable.php](file://database/migrations/2020_04_24_024217_create_custom_field_values_table.php#L1-L43)
- [CustomField.php](file://app/Models/CustomField.php#L1-L77)