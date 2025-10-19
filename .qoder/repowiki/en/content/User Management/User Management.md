# User Management

<cite>
**Referenced Files in This Document**   
- [User.php](file://app/Models/User.php)
- [UserController.php](file://app/Http/Controllers/UserController.php)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [PasswordResetLinkController.php](file://app/Http/Controllers/Auth/PasswordResetLinkController.php)
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php)
- [VerifyEmailController.php](file://app/Http/Controllers/Auth/VerifyEmailController.php)
- [UsersTableSeeder.php](file://database/seeders/UsersTableSeeder.php)
- [Utility.php](file://app/Models/Utility.php)
- [auth.php](file://routes/auth.php)
</cite>

## Table of Contents
1. [User Types and Roles](#user-types-and-roles)
2. [Authentication Flow](#authentication-flow)
3. [Profile Management](#profile-management)
4. [User Impersonation](#user-impersonation)
5. [User Lifecycle](#user-lifecycle)
6. [User Model Implementation](#user-model-implementation)
7. [Common User Management Operations](#common-user-management-operations)
8. [Security Considerations](#security-considerations)

## User Types and Roles

ERPGo SaaS implements a hierarchical user management system with distinct user types and role-based permissions. The system supports three primary user types: super admin, company users, and clients, each with specific access levels and capabilities.

The **super admin** has complete system-wide control and can manage all companies and users. This role is responsible for platform administration, user provisioning, and system configuration. Super admins can create new company accounts and manage subscription plans across the entire SaaS platform.

**Company users** represent employees within an organization and are assigned specific roles that determine their permissions. The system implements a role-based access control (RBAC) model where permissions are grouped into logical categories. Key roles include administrator, accountant, HR manager, project manager, and sales representative. Each role has a predefined set of permissions that can be customized by the company administrator.

**Clients** represent external parties such as customers or vendors and have limited access to specific modules relevant to their relationship with the company. Client access is typically restricted to viewing invoices, submitting support tickets, or tracking orders, depending on the configured permissions.

Permissions are implemented using the Spatie Laravel Permission package, with over 200 distinct permission types available across various modules including accounting, HR, CRM, and project management. Permissions are grouped by functional area, such as "manage invoice," "create expense," "edit employee," and "view report." The system supports both module-level and operation-level permissions, allowing fine-grained control over user capabilities.

**Section sources**
- [User.php](file://app/Models/User.php#L1-L4206)
- [UsersTableSeeder.php](file://database/seeders/UsersTableSeeder.php#L0-L4069)
- [Utility.php](file://app/Models/Utility.php#L3435-L3546)

## Authentication Flow

The ERPGo SaaS platform implements a comprehensive authentication system using Laravel Fortify, providing secure user registration, login, password reset, and email verification functionality. The authentication flow follows industry best practices for security and user experience.

The **login process** begins at the `/login` endpoint, which renders the login form with language support. Users submit their email and password, which are validated against the system database. The system implements rate limiting to prevent brute force attacks, allowing a maximum of five attempts before temporarily locking the account. Upon successful authentication, users are redirected to their designated dashboard based on their role, with session tokens regenerated for security.

**Registration** is handled through the `/register` endpoint, where new company administrators can create accounts. The registration process includes email verification when enabled in system settings. During registration, the system creates a new company instance with default settings, assigns the "company" role, and initializes essential data structures including chart of accounts, pipeline stages, and default templates. The system also supports referral code tracking during registration for marketing purposes.

**Password reset** functionality follows a standard three-step process: password reset request, email verification, and password update. Users initiate the process by submitting their email address to the password reset endpoint. If the email exists in the system, a secure reset token is generated and sent via email. The token contains a signed URL that expires after a configurable period. Clicking the link directs users to a secure form where they can enter and confirm a new password.

**Email verification** is an optional security feature that can be enabled or disabled by the super administrator. When enabled, newly registered users must verify their email address before accessing the system. The verification process sends an email with a secure link containing a signed URL. Clicking the verification link marks the user's email as verified in the database and grants full access to the application. Users can request a new verification email if the initial message was not received.

The authentication system supports additional security features including reCAPTCHA integration to prevent automated attacks, session management with automatic token regeneration, and IP-based restrictions when configured. All authentication endpoints are protected against common web vulnerabilities including CSRF attacks and XSS injection.

```mermaid
sequenceDiagram
participant User
participant Browser
participant Server
participant Email
User->>Browser : Navigate to /login
Browser->>Server : GET /login
Server-->>Browser : Render login form
User->>Browser : Enter credentials
Browser->>Server : POST /login with email/password
Server->>Server : Validate credentials and rate limit
alt Valid credentials
Server->>Server : Regenerate session token
Server->>Server : Update last login timestamp
Server-->>Browser : Redirect to dashboard
Browser->>User : Display dashboard
else Invalid credentials
Server-->>Browser : Return error message
Browser->>User : Display error
end
User->>Browser : Click "Forgot Password"
Browser->>Server : GET /forgot-password
Server-->>Browser : Render password reset form
User->>Browser : Enter email
Browser->>Server : POST /forgot-password
Server->>Server : Validate email exists
Server->>Email : Send reset link with token
Email-->>User : Receive password reset email
User->>Browser : Click reset link
Browser->>Server : GET /reset-password/{token}
Server-->>Browser : Render password update form
User->>Browser : Enter new password
Browser->>Server : POST /reset-password
Server->>Server : Validate token and update password
alt Success
Server-->>Browser : Redirect to login with success message
else Failure
Server-->>Browser : Return error message
end
```

**Diagram sources**
- [auth.php](file://routes/auth.php#L0-L32)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L0-L321)
- [PasswordResetLinkController.php](file://app/Http/Controllers/Auth/PasswordResetLinkController.php#L0-L94)
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php#L0-L66)

## Profile Management

The profile management system in ERPGo SaaS provides users with comprehensive control over their personal information and account settings. Users can access their profile through the dedicated profile endpoint, where they can view and modify their personal details, update their password, and manage account preferences.

The **profile interface** allows users to edit their name and email address, with email changes requiring validation to prevent unauthorized account takeovers. Users can also upload a profile picture, which is stored securely in the system's storage system (local or cloud-based depending on configuration). The uploaded image is automatically resized and optimized for web display, with the original file securely stored and accessible only through authenticated requests.

**Password management** is a critical component of profile management, allowing users to change their password after verifying their current credentials. The system enforces strong password policies, requiring a minimum length of eight characters and confirmation of the new password. When changing passwords, the system verifies the current password before allowing the update, preventing unauthorized changes even if a user's session is compromised.

The system supports **multi-language capabilities** through profile settings, allowing users to select their preferred language for the user interface. Language preferences are stored in the user record and applied automatically when the user logs in. The platform supports multiple languages including English, Spanish, French, German, Arabic, and others, with the ability to add additional languages through the administration interface.

**Theme preferences** allow users to switch between light and dark modes according to their preference. This setting is stored in the user record and applied across all sessions. The mode change is implemented through a dedicated endpoint that toggles the mode value in the database and redirects the user back to their previous location with the updated theme.

Profile management also includes **custom field support**, allowing administrators to define additional fields specific to their organization's needs. These custom fields can capture information such as employee ID, department, or other organizational metadata. Custom field data is stored separately from the core user model and can be configured to be mandatory or optional.

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L0-L718)
- [User.php](file://app/Models/User.php#L1-L4206)

## User Impersonation

ERPGo SaaS includes a powerful user impersonation capability that allows administrators to temporarily assume the identity of other users for troubleshooting and support purposes. This feature is particularly useful for resolving user issues, verifying permission configurations, and demonstrating system functionality.

The **impersonation process** is initiated through a dedicated endpoint that requires appropriate administrative privileges. When an administrator requests to impersonate a user, the system creates a temporary session that mirrors the target user's permissions and access rights. The original administrator session is preserved, allowing the administrator to seamlessly switch back to their own account at any time.

During impersonation, the administrator gains full access to the target user's data and functionality within the limits of that user's permissions. The interface clearly indicates when impersonation is active, typically through a prominent banner or header element that displays both the current user and the original administrator. This visual indicator prevents confusion and ensures transparency in the impersonation process.

The **exit mechanism** is straightforward, with a dedicated "Exit Impersonation" button that immediately returns the administrator to their original account. The system logs all impersonation events, recording the administrator who initiated the impersonation, the user being impersonated, and the duration of the session. These logs are accessible to super administrators for audit and compliance purposes.

Security controls ensure that impersonation can only be performed by users with the appropriate permissions, typically limited to company administrators and super admins. The feature cannot be used to escalate privileges beyond what the target user already possesses, maintaining the integrity of the role-based access control system.

```mermaid
sequenceDiagram
participant Admin
participant System
participant TargetUser
Admin->>System : Request impersonation of TargetUser
System->>System : Verify Admin has impersonation permission
alt Permission granted
System->>System : Create impersonation session
System->>System : Preserve original Admin session
System->>System : Log impersonation event
System-->>Admin : Redirect to TargetUser dashboard
Admin->>System : Perform actions as TargetUser
Admin->>System : Request exit impersonation
System->>System : Terminate impersonation session
System->>System : Restore original Admin session
System-->>Admin : Redirect to Admin dashboard
else Permission denied
System-->>Admin : Return access denied error
end
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L648-L677)

## User Lifecycle

The user lifecycle in ERPGo SaaS encompasses the complete journey from user creation through deactivation, with associated events and listeners that maintain data integrity and trigger appropriate actions. The system implements a comprehensive lifecycle management approach that ensures proper resource allocation, permission assignment, and data cleanup.

**User creation** occurs through two primary pathways: self-registration for new companies and administrative creation for company users. During creation, the system dispatches multiple events that initialize essential data structures. For new companies, this includes setting up the chart of accounts, pipeline stages, project task stages, labels, sources, and job stages. Default templates for offer letters, experience certificates, joining letters, and NOC certificates are also created.

The **activation process** varies based on system configuration. When email verification is enabled, new users are created with a pending status until they verify their email address. The system sends a verification email with a secure link, and upon verification, the user's status is updated and they gain full access to the system. When email verification is disabled, users are automatically activated upon registration.

**User deactivation** can occur through several mechanisms: administrative disable, plan expiration, or account deletion. When a user is disabled, their `is_disable` flag is set to true, preventing login access while preserving their data. The system automatically checks user status during authentication and denies access to disabled accounts. For company users, deactivation also updates their active status in related modules such as HR and project management.

The system implements **event-driven architecture** with listeners that respond to user lifecycle events. For example, when a user logs in, the system records login details including IP address, browser information, device type, and geolocation data. This information is stored in the login_details table for security auditing and anomaly detection. Similarly, when a user's plan is updated, listeners adjust resource limits and permissions based on the new plan's specifications.

**Account deletion** is a permanent action that removes the user record and associated data. For company accounts, this cascades to delete all related users, employees, and business data. The system requires confirmation before deletion and logs the action for audit purposes. Super administrators can delete company accounts, while company administrators can delete individual users within their organization.

**Section sources**
- [User.php](file://app/Models/User.php#L1-L4206)
- [UserController.php](file://app/Http/Controllers/UserController.php#L0-L718)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php#L0-L221)

## User Model Implementation

The User model in ERPGo SaaS is implemented as an Eloquent model that extends Laravel's Authenticatable class and incorporates several traits to provide enhanced functionality. The model serves as the central entity for user management, incorporating multi-tenancy support, role-based permissions, and plan management capabilities.

The model uses the **HasRoles trait** from Spatie's Laravel Permission package to enable role-based access control. This allows users to be assigned one or more roles, with each role containing a set of permissions that determine the user's capabilities within the system. The model also implements the **Impersonate trait** from Lab404's Impersonate package, enabling the user impersonation functionality that allows administrators to temporarily assume another user's identity.

**Multi-tenancy support** is implemented through the `creatorId()` and `ownerId()` methods, which determine the user's organizational context. For super admins and company users, the creator ID is the user's own ID, establishing them as the root of their tenant hierarchy. For other users, the creator ID references their company administrator, creating a clear ownership chain that enforces data isolation between organizations.

The **plan management system** is integrated directly into the User model through the `assignPlan()` method. This method updates the user's plan assignment and automatically adjusts resource limits based on the new plan's specifications. The method also updates the plan expiration date according to the plan's duration (monthly or annual) and handles trial period expiration by resetting users to the base plan when trials end.

The model includes several **accessor methods** that provide computed properties for common operations. The `getProfileAttribute()` accessor handles profile image retrieval, returning either the user's uploaded avatar or a default image. Additional accessors provide formatted currency, date, and number displays according to the user's or company's preferences, ensuring consistent presentation across the application.

The model's fillable attributes include essential user information such as name, email, password, type, and avatar, along with SaaS-specific fields like plan, storage_limit, lang, mode, and referral tracking information. Sensitive attributes like password and remember_token are properly hidden from JSON serialization through the `$hidden` property.

```mermaid
classDiagram
class User {
+string name
+string email
+string type
+int plan
+string lang
+string mode
+int created_by
+string avatar
+timestamp email_verified_at
+timestamp plan_expire_date
+int is_disable
+int is_enable_login
+string referral_code
+string used_referral_code
+timestamp last_login_at
+getProfileAttribute() string
+creatorId() int
+ownerId() User
+ownerDetails() User
+currentLanguage() string
+priceFormat(price) string
+dateFormat(date) string
+timeFormat(time) string
+DateTimeFormat(date) string
+getPlan() Plan
+assignPlan(planID, company_id) array
+countUsers() int
+countCustomers() int
+countVenders() int
+countInvoices() int
+countBills() int
}
User --> Plan : "has one"
User --> User : "created by"
User --> Role : "has roles"
User --> LoginDetail : "has many"
class Plan {
+string name
+decimal price
+string duration
+int max_users
+int max_clients
+int max_customers
+int max_venders
+int max_storage
+int is_disable
}
class Role {
+string name
+int created_by
}
class LoginDetail {
+int user_id
+string ip
+timestamp date
+string Details
+int created_by
}
User ..> HasApiTokens : "uses"
User ..> HasFactory : "uses"
User ..> Notifiable : "uses"
User ..> HasRoles : "uses"
User ..> Impersonate : "uses"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L1-L4206)

## Common User Management Operations

The ERPGo SaaS platform provides a comprehensive set of API endpoints and controller methods for common user management operations. These operations are accessible through both the web interface and programmatic APIs, enabling administrators to efficiently manage users across their organization.

**User creation** is handled by the UserController's store method, which accepts user data and creates new accounts based on the requesting user's role. Super administrators can create company accounts, while company administrators can create employee and client accounts. The endpoint validates input data, checks for email uniqueness, and assigns appropriate roles and permissions based on the specified role.

**User modification** operations are performed through the update method, which allows administrators to change user details including name, email, role, and status. The system validates that email addresses remain unique across the organization and ensures that role changes are within the administrator's permission scope. When a user's role is changed, the system automatically updates their permission set to match the new role's specifications.

**User deletion** is implemented with a soft delete approach for individual users and a cascading delete for company accounts. The destroy method checks the user's role and permissions before proceeding, preventing unauthorized deletions. For company accounts, deletion removes all associated users, employees, and business data, with appropriate confirmation required for this irreversible action.

The system provides **password management** endpoints that allow administrators to reset user passwords. The userPassword and userPasswordReset methods enable administrators to set new passwords for users who have forgotten their credentials or need password changes for security reasons. When resetting passwords, the system automatically enables login access if it was previously disabled.

**Status management** operations allow administrators to enable or disable user accounts without deleting them. The userUnable method toggles the is_disable flag, which prevents users from logging in while preserving their data and history. The LoginManage method specifically controls whether a user can log in, providing an additional layer of access control beyond the disable flag.

The platform also supports **user statistics and reporting** through methods like companyInfo, which provides aggregate data about user counts, active users, and disabled users within a company. This information is used in administrative dashboards to monitor user activity and plan resource allocation.

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L0-L718)

## Security Considerations

The ERPGo SaaS platform implements multiple layers of security to protect user data and ensure the integrity of the authentication system. These security measures address common web application vulnerabilities and provide robust protection for sensitive user information.

**Password security** is enforced through Laravel's built-in hashing mechanism, which uses bcrypt to securely store passwords. The system enforces strong password policies requiring a minimum length of eight characters and password confirmation during changes. Password reset tokens are cryptographically secure and have limited lifespans to prevent unauthorized access.

**Session management** follows security best practices with session tokens regenerated after login to prevent session fixation attacks. Sessions are invalidated upon logout, and the system implements automatic session expiration after a period of inactivity. The authentication guard is configured to use the web driver with proper CSRF protection for all state-changing operations.

**Rate limiting** is implemented on authentication endpoints to prevent brute force attacks. The login endpoint limits attempts to five per minute, with additional delays introduced after failed attempts. This protects against automated credential stuffing attacks while maintaining usability for legitimate users.

The platform supports **reCAPTCHA integration** to distinguish between human users and automated bots. Administrators can configure reCAPTCHA v2 or v3, with the system validating CAPTCHA responses before processing authentication requests. This helps prevent automated account creation and login attempts.

**Email verification** provides an additional layer of security by confirming user ownership of their email address before granting full access. When enabled, new users must click a secure link sent to their email address, preventing the creation of accounts with invalid or unauthorized email addresses.

**Audit logging** captures important user events including login attempts, password changes, and impersonation activities. The LoginDetail model records IP addresses, browser information, device types, and geolocation data for each login, enabling administrators to detect suspicious activity and investigate security incidents.

The system implements **role-based access control** with proper permission checks on all sensitive operations. Middleware ensures that users can only perform actions for which they have appropriate permissions, preventing privilege escalation and unauthorized data access.

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L0-L321)
- [User.php](file://app/Models/User.php#L1-L4206)
- [UserController.php](file://app/Http/Controllers/UserController.php#L0-L718)