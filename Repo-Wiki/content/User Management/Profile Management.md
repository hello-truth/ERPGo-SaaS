# Profile Management

<cite>
**Referenced Files in This Document**   
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [User.php](file://app/Models/User.php#L50-L108)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [User Profile Management Implementation](#user-profile-management-implementation)
3. [Company Information Management](#company-information-management)
4. [User Data Update Process](#user-data-update-process)
5. [User Model Attributes and Methods](#user-model-attributes-and-methods)
6. [Controller-View Relationship](#controller-view-relationship)
7. [Data Validation and Security](#data-validation-and-security)
8. [API Endpoints and Examples](#api-endpoints-and-examples)
9. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive documentation for user profile management in ERPGo SaaS. It details the implementation of profile editing, company information management, and user data updates through the UserController. The document covers the User model's attributes and methods related to profile data, including avatar handling, contact information, and personal details. It also explains the relationship between profile controllers and their corresponding Blade views for form rendering and data display, data validation rules, security considerations, and common issues encountered during profile updates.

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [User.php](file://app/Models/User.php#L50-L108)

## User Profile Management Implementation

The user profile management system in ERPGo SaaS is implemented through the UserController, which handles profile editing, password updates, and avatar management. The system allows authenticated users to update their personal information, including name, email, and profile picture.

The profile editing functionality is accessed through the `editprofile` method in the UserController, which validates user input and processes file uploads for avatar updates. When a user uploads a new profile picture, the system generates a unique filename with a timestamp to prevent conflicts, deletes the previous avatar if it exists, and stores the new image in the designated directory.

```mermaid
flowchart TD
A[User Accesses Profile Page] --> B[Display Current Profile Information]
B --> C[User Edits Name, Email, or Avatar]
C --> D[Submit Profile Update Form]
D --> E[Server Validates Input Data]
E --> F{Avatar Uploaded?}
F --> |Yes| G[Generate Unique Filename]
G --> H[Delete Previous Avatar]
H --> I[Store New Avatar]
F --> |No| J[Skip Avatar Processing]
I --> K[Update User Record in Database]
J --> K
K --> L[Redirect with Success Message]
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)

## Company Information Management

Company information management in ERPGo SaaS allows administrators to view and manage user accounts within their organization. The system provides functionality to enable or disable user accounts, track user status, and manage company-wide settings.

The company information interface is accessed through the `companyInfo` method in the UserController, which retrieves user data and displays it in a modal view. Administrators can toggle user accounts between active and disabled states using a switch control, with AJAX requests handling the state changes without page refresh.

```mermaid
flowchart TD
A[Admin Accesses Company Info] --> B[Retrieve User Data from Database]
B --> C[Display User List with Status Indicators]
C --> D[Admin Toggles User Status]
D --> E[Send AJAX Request to Update Status]
E --> F[Server Processes Status Change]
F --> G[Update User Record in Database]
G --> H[Return Updated User Statistics]
H --> I[Update UI with New Statistics]
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L678-L718)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L678-L718)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)

## User Data Update Process

The user data update process in ERPGo SaaS follows a structured workflow that ensures data integrity and security. When a user submits profile updates, the system performs validation, processes file uploads, and updates the database record.

The process begins with client-side form validation, followed by server-side validation in the UserController. For avatar uploads, the system checks file existence, generates unique filenames, and handles storage based on the configured storage setting (local or cloud). The updated user data is then saved to the database, along with any custom field data.

```mermaid
sequenceDiagram
participant User as "User"
participant Browser as "Browser"
participant Server as "Server"
participant Database as "Database"
User->>Browser : Fill Profile Form
Browser->>Server : Submit Profile Update
Server->>Server : Validate Input Data
alt Avatar Uploaded
Server->>Server : Generate Unique Filename
Server->>Server : Delete Previous Avatar
Server->>Server : Store New Avatar
end
Server->>Database : Update User Record
Database-->>Server : Confirmation
Server->>Browser : Redirect with Success Message
Browser->>User : Display Success Notification
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)

## User Model Attributes and Methods

The User model in ERPGo SaaS contains several attributes and methods specifically designed for profile management. These include properties for personal information, avatar handling, and various utility methods for data formatting and retrieval.

### User Model Attributes
| Attribute | Type | Description |
|---------|------|-------------|
| name | string | User's full name |
| email | string | User's email address |
| avatar | string | Filename of the user's profile picture |
| lang | string | User's preferred language |
| mode | string | UI mode (light/dark) |
| is_enable_login | boolean | Login permission status |
| created_by | integer | ID of the user who created this account |

### Profile-Related Methods
The User model includes several methods for profile management:

- `getProfileAttribute()`: Accessor method that returns the complete URL for the user's avatar, with a fallback to a default avatar if none is set
- `creatorId()`: Returns the ID of the user's creator, handling different logic for company and super admin users
- `ownerDetails()`: Retrieves the owner details of the user account
- `currentLanguage()`: Returns the user's currently set language preference

```mermaid
classDiagram
class User {
+string name
+string email
+string avatar
+string lang
+string mode
+boolean is_enable_login
+integer created_by
+getProfileAttribute() string
+creatorId() integer
+ownerDetails() User
+currentLanguage() string
}
User --> "1" Storage : uses
User --> "1" Utility : uses
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L50-L108)

**Section sources**
- [User.php](file://app/Models/User.php#L50-L108)

## Controller-View Relationship

The relationship between the UserController and its corresponding Blade views is designed to provide a seamless user experience for profile management. The controller handles business logic and data processing, while the views handle presentation and user interaction.

The `profile` method in the UserController retrieves the authenticated user's details and passes them to the profile.blade.php view. This view displays a multi-section form with tabs for personal information and password changes. The form uses Laravel's blade directives for data binding and error handling.

The company_info.blade.php view is used for company-level user management and is rendered as a modal dialog. It displays user statistics and individual user status controls, with JavaScript handling AJAX requests for status updates.

```mermaid
flowchart LR
A[UserController] --> B[Retrieves User Data]
B --> C[Passes Data to View]
C --> D[profile.blade.php]
D --> E[Displays Profile Form]
E --> F[User Submits Changes]
F --> A
A --> G[Processes Update]
G --> H[Returns Response]
H --> D
I[company_info.blade.php] --> J[Displays User List]
J --> K[User Toggles Status]
K --> L[AJAX Request]
L --> M[UserController]
M --> N[Updates Database]
N --> O[Returns JSON Response]
O --> I
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)

## Data Validation and Security

The profile management system implements comprehensive data validation and security measures to protect user information and maintain data integrity.

### Data Validation Rules
The system applies the following validation rules for profile updates:
- Name: Required, maximum 120 characters
- Email: Required, valid email format, unique in the database (excluding current user)
- Avatar: File type validation, size limitations
- Password: Minimum 6 characters, confirmation match

### Security Considerations
The implementation includes several security features:
- CSRF protection for all form submissions
- File upload validation to prevent malicious files
- Password hashing using Laravel's Hash facade
- Permission checks to ensure users can only edit their own profiles
- Input sanitization to prevent XSS attacks

The system also handles avatar uploads securely by:
- Generating unique filenames with timestamps
- Deleting old avatars when replaced
- Using configured storage settings (local or cloud)
- Validating file existence before deletion

```mermaid
flowchart TD
A[Form Submission] --> B[CSRF Token Validation]
B --> C[Input Validation]
C --> D{Valid Data?}
D --> |No| E[Return Error Messages]
D --> |Yes| F[Process Avatar Upload]
F --> G[Generate Unique Filename]
G --> H[Validate File Type and Size]
H --> I{Valid File?}
I --> |No| J[Return File Error]
I --> |Yes| K[Delete Old Avatar]
K --> L[Store New Avatar]
L --> M[Update Database]
M --> N[Return Success Response]
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)

## API Endpoints and Examples

The profile management system exposes several API endpoints for user data operations. These endpoints follow RESTful conventions and return appropriate HTTP status codes.

### Profile Update Endpoint
- **URL**: `/update/account`
- **Method**: POST
- **Authentication**: Required (via session)
- **Parameters**:
  - name: string (required)
  - email: string (required, valid email)
  - profile: file (optional, image)
- **Response**: Redirect with success or error message

### Password Update Endpoint
- **URL**: `/update/password`
- **Method**: POST
- **Authentication**: Required (via session)
- **Parameters**:
  - old_password: string (required)
  - password: string (required, min 6 characters)
  - password_confirmation: string (required, matches password)
- **Response**: Redirect with success or error message

### Company User Status Update
- **URL**: `/user/unable`
- **Method**: POST
- **Authentication**: Required (via session)
- **Parameters**:
  - is_disable: integer (1 for disabled, 0 for active)
  - id: integer (user ID)
  - company_id: integer (company ID)
- **Response**: JSON with success message and updated user statistics

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)

## Common Issues and Troubleshooting

### File Upload Limitations
Users may encounter issues with avatar uploads due to file size or type restrictions. The system limits avatar uploads to prevent server overload and ensure consistent performance.

**Solutions**:
- Ensure the uploaded file is under 2MB
- Use supported image formats (JPEG, PNG, GIF)
- Check server storage space
- Verify write permissions on the upload directory

### Data Validation Errors
Common validation errors include duplicate email addresses, invalid email formats, and missing required fields.

**Troubleshooting Steps**:
1. Verify all required fields are filled
2. Check email format and uniqueness
3. Ensure name does not exceed 120 characters
4. Confirm password meets minimum length requirements
5. Match password and confirmation fields

### Concurrent Edit Conflicts
When multiple users attempt to edit the same profile simultaneously, conflicts may occur.

**Prevention Strategies**:
- Implement optimistic locking
- Use form timestamps to detect stale data
- Add real-time notifications for concurrent edits
- Implement auto-save with version control

### Avatar Upload Issues
Specific issues with avatar uploads can include:
- File not being deleted before replacement
- Incorrect storage path configuration
- Permission issues on the upload directory
- Cloud storage configuration problems

**Resolution**:
- Verify the storage setting in configuration
- Check directory permissions (777 for uploads/avatar)
- Ensure the storage disk is properly configured
- Test local vs. cloud storage settings

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)

## Conclusion
The profile management system in ERPGo SaaS provides a comprehensive solution for user data management, combining robust functionality with security considerations. The implementation through the UserController and associated views offers a user-friendly interface for profile editing, company information management, and user data updates. By following the documented patterns and addressing common issues, developers can effectively maintain and extend the profile management features while ensuring data integrity and security.

The system's modular design allows for easy customization and extension, making it adaptable to various business requirements. The clear separation of concerns between controllers, models, and views follows Laravel best practices and promotes maintainable code. With proper implementation of the documented solutions, organizations can effectively manage user profiles and company information within the ERPGo SaaS platform.

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L365-L437)
- [User.php](file://app/Models/User.php#L50-L108)
- [profile.blade.php](file://resources/views/user/profile.blade.php#L0-L120)
- [company_info.blade.php](file://resources/views/user/company_info.blade.php#L0-L124)