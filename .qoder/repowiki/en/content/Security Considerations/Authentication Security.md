# Authentication Security

<cite>
**Referenced Files in This Document**   
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php)
- [User.php](file://app/Models/User.php)
- [auth.php](file://config/auth.php)
- [hashing.php](file://config/hashing.php)
- [RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php)
- [create_login_details_table.php](file://database/migrations/2023_04_19_113655_create_login_details_table.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Password Hashing Implementation](#password-hashing-implementation)
3. [Session Management with Laravel Guard](#session-management-with-laravel-guard)
4. [Brute Force Protection and Rate Limiting](#brute-force-protection-and-rate-limiting)
5. [Login Flow and Request Validation](#login-flow-and-request-validation)
6. [Authentication Configuration in auth.php](#authentication-configuration-in-authphp)
7. [Secure Password Policies and Account Lockout](#secure-password-policies-and-account-lockout)
8. [Multi-tenancy and User Isolation](#multi-tenancy-and-user-isolation)
9. [User Impersonation Security and Auditing](#user-impersonation-security-and-auditing)
10. [Production Authentication Configuration](#production-authentication-configuration)

## Introduction
ERPGo SaaS implements a comprehensive authentication security system built on Laravel's robust authentication framework. This document details the implementation of secure authentication mechanisms including password hashing, session management, brute force protection, and multi-tenancy considerations. The system follows Laravel's best practices while extending functionality to meet the specific requirements of a SaaS platform with multiple user types and tenant isolation.

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [auth.php](file://config/auth.php#L1-L129)

## Password Hashing Implementation
ERPGo SaaS utilizes Laravel's built-in hashing mechanism for secure password storage. The system is configured to use the bcrypt algorithm as the default hashing driver, which provides strong protection against brute force attacks through its adaptive hashing approach.

The hashing configuration is defined in the `config/hashing.php` file, where the bcrypt driver is set with a configurable number of rounds (default: 10). This configuration allows for adjusting the computational cost of hashing to balance security and performance requirements.

```mermaid
flowchart TD
A[User Registration/Login] --> B[Password Input]
B --> C[Laravel Hashing Mechanism]
C --> D{Hashing Driver}
D --> |bcrypt| E[Apply bcrypt with configured rounds]
D --> |argon| F[Apply argon with memory, threads, time settings]
E --> G[Store Hashed Password in Database]
F --> G
G --> H[Secure Password Storage]
```

**Diagram sources**
- [hashing.php](file://config/hashing.php#L1-L53)
- [User.php](file://app/Models/User.php#L1-L799)

**Section sources**
- [hashing.php](file://config/hashing.php#L1-L53)
- [User.php](file://app/Models/User.php#L1-L799)

## Session Management with Laravel Guard
The application implements Laravel's guard system for session management, using the 'web' guard as the default authentication driver. The guard configuration is defined in `config/auth.php`, where the session driver is specified for the web guard, ensuring that user sessions are securely maintained across requests.

The system supports multiple user types including 'company', 'super admin', 'client', and various employee roles, with appropriate redirection after authentication based on user type. The RouteServiceProvider defines different home routes for company/super admin users (`account-dashboard`) and employee users (`hrm-dashboard`), ensuring proper post-login navigation.

```mermaid
classDiagram
class AuthenticatedSessionController {
+store(LoginRequest request)
+destroy(Request request)
+showLoginForm(lang)
+showLinkRequestForm(lang)
+showResetForm(Request request, token)
}
class LoginRequest {
+rules()
+authenticate()
+ensureIsNotRateLimited()
+throttleKey()
}
class User {
+$fillable
+$hidden
+$casts
+creatorId()
+ownerId()
+ownerDetails()
+currentLanguage()
}
AuthenticatedSessionController --> LoginRequest : "uses"
AuthenticatedSessionController --> User : "authenticates"
LoginRequest --> User : "validates against"
```

**Diagram sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php#L1-L94)
- [User.php](file://app/Models/User.php#L1-L799)

**Section sources**
- [auth.php](file://config/auth.php#L1-L129)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php#L1-L66)

## Brute Force Protection and Rate Limiting
The system implements robust brute force protection through Laravel's rate limiting functionality. The `LoginRequest` class contains a built-in mechanism that limits login attempts to 5 attempts per IP address within a sliding window, preventing automated password guessing attacks.

The rate limiting is implemented through the `ensureIsNotRateLimited()` method in the `LoginRequest` class, which checks the number of failed attempts using the throttle key composed of the user's email and IP address. After 5 failed attempts, the user is locked out and must wait for a cooldown period before attempting to log in again.

```mermaid
sequenceDiagram
participant User as "User"
participant LoginRequest as "LoginRequest"
participant RateLimiter as "RateLimiter"
participant Auth as "Auth Facade"
User->>LoginRequest : Submit Login Credentials
LoginRequest->>RateLimiter : Check throttleKey(email|ip)
RateLimiter-->>LoginRequest : Return attempt count
alt Less than 5 attempts
LoginRequest->>Auth : Attempt authentication
Auth-->>LoginRequest : Authentication result
alt Authentication successful
LoginRequest->>LoginRequest : Clear throttle
LoginRequest-->>User : Redirect to dashboard
else Authentication failed
LoginRequest->>RateLimiter : Hit throttle counter
LoginRequest-->>User : Show "credentials do not match" error
end
else 5 or more attempts
LoginRequest->>User : Show "too many attempts" error
LoginRequest->>RateLimiter : Lockout event triggered
end
```

**Diagram sources**
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php#L1-L94)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)

**Section sources**
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php#L1-L94)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)

## Login Flow and Request Validation
The login process begins with the `LoginRequest` class, which handles input validation for the authentication process. The request validation rules require both email and password fields to be present, with the email field validated as a proper email format.

The authentication flow proceeds through several security checks:
1. ReCaptcha validation (if enabled in settings)
2. User account status verification (active, not disabled)
3. Company-level login restrictions
4. Plan expiration checks for company users
5. Session regeneration after successful authentication

Additional security measures include updating the user's last login timestamp and recording detailed login information including IP address, browser, operating system, and device type in the `login_details` table.

```mermaid
flowchart TD
A[User Accesses Login Page] --> B[Enter Email and Password]
B --> C{ReCaptcha Enabled?}
C --> |Yes| D[Validate ReCaptcha]
C --> |No| E[Proceed to Authentication]
D --> |Valid| E
D --> |Invalid| F[Show ReCaptcha Error]
E --> G[Check Account Status]
G --> |Disabled| H[Show Account Disabled Message]
G --> |Active| I[Authenticate Credentials]
I --> |Failed| J[Increment Rate Limiter]
I --> |Success| K[Regenerate Session]
K --> L[Update Last Login Time]
L --> M[Record Login Details]
M --> N[Redirect Based on User Type]
```

**Diagram sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php#L1-L94)
- [create_login_details_table.php](file://database/migrations/2023_04_19_113655_create_login_details_table.php#L1-L35)

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [LoginRequest.php](file://app/Http/Requests/Auth/LoginRequest.php#L1-L94)

## Authentication Configuration in auth.php
The `config/auth.php` file contains the core authentication configuration for the application. Key settings include:

- **Default guard**: Set to 'web' using session driver
- **User provider**: Configured to use Eloquent with the User model
- **Password broker**: Set to 'users' with 60-minute token expiration
- **Password timeout**: 10,800 seconds (3 hours) for password confirmation

The configuration supports the multi-tenant nature of the SaaS platform by using the same user provider for all user types while allowing for potential future expansion to separate providers for different user categories (currently commented out in the configuration).

```php
// Example configuration from auth.php
'defaults' => [
    'guard' => env('AUTH_GUARD', 'web'),
    'passwords' => env('AUTH_PASSWORD_BROKER', 'users'),
],

'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
    'api' => [
        'driver' => 'token',
        'provider' => 'users',
        'hash' => false,
    ],
],
```

**Section sources**
- [auth.php](file://config/auth.php#L1-L129)

## Secure Password Policies and Account Lockout
The system enforces secure password policies through a combination of technical and administrative controls:

- **Password complexity**: Enforced through client-side validation with visual feedback on password strength
- **Account lockout**: Implemented via rate limiting after 5 failed login attempts
- **Account disablement**: Administrative control to disable user accounts at both individual and company levels
- **Password reset**: Secure password reset functionality with token-based verification

Administrators can disable login access for individual users or entire companies through the user management interface, providing granular control over authentication privileges. The system also checks for account deletion status and active status during the authentication process, automatically logging out users who no longer have valid accounts.

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)
- [User.php](file://app/Models/User.php#L1-L799)

## Multi-tenancy and User Isolation
ERPGo SaaS implements a robust multi-tenancy model that ensures user isolation across different organizations. The system uses the `created_by` field in the User model to establish ownership relationships, where company users are their own creators while employee users are created by their respective company administrators.

Key multi-tenancy security features include:
- **Data isolation**: All queries are scoped to the creator's ID to prevent cross-tenant data access
- **Permission hierarchy**: Company administrators have control over their users but cannot access other companies' data
- **Plan management**: Subscription plans are managed at the company level, with user limits enforced based on the company's plan
- **Audit trails**: All user actions are logged with creator context for security auditing

The `creatorId()` method in the User model determines the appropriate creator ID based on user type, ensuring consistent tenant isolation throughout the application.

```mermaid
erDiagram
USER {
uuid id PK
string name
string email UK
string password
string type
uuid created_by FK
boolean is_active
boolean is_disable
boolean is_enable_login
datetime last_login_at
datetime created_at
datetime updated_at
}
LOGIN_DETAILS {
uuid id PK
string user_id FK
string ip
string date
text Details
integer created_by FK
datetime created_at
datetime updated_at
}
USER ||--o{ LOGIN_DETAILS : "has"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [create_login_details_table.php](file://database/migrations/2023_04_19_113655_create_login_details_table.php#L1-L35)

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [create_login_details_table.php](file://database/migrations/2023_04_19_113655_create_login_details_table.php#L1-L35)

## User Impersonation Security and Auditing
The system includes user impersonation functionality that allows administrators to log in as other users for support purposes. This feature is implemented using the Lab404 Impersonate package and includes several security controls:

- **Explicit permission**: Only users with appropriate permissions can impersonate others
- **Audit logging**: All impersonation events are recorded in the application logs
- **Clear identification**: Impersonating users have a clear visual indicator in the interface
- **Easy exit**: One-click option to return to the original user account

The impersonation functionality is accessed through the `LoginWithCompany` method in the UserController, which validates that the requesting user is authenticated before initiating the impersonation session. The `ExitCompany` method allows administrators to easily return to their original account.

```mermaid
sequenceDiagram
participant Admin as "Administrator"
participant UserController as "UserController"
participant Impersonate as "Impersonate Package"
participant TargetUser as "Target User"
Admin->>UserController : Request impersonation
UserController->>UserController : Verify admin permissions
UserController->>Impersonate : take(admin, targetUser)
Impersonate->>TargetUser : Create impersonation session
TargetUser-->>Admin : Access as target user
Admin->>UserController : Request exit impersonation
UserController->>Impersonate : leaveImpersonation()
Impersonate-->>Admin : Return to admin session
```

**Diagram sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L648-L677)

**Section sources**
- [UserController.php](file://app/Http/Controllers/UserController.php#L648-L677)
- [User.php](file://app/Models/User.php#L1-L799)

## Production Authentication Configuration
For production environments, the following authentication configuration recommendations should be implemented:

1. **Environment variables**: Set `AUTH_GUARD` and `AUTH_PASSWORD_BROKER` in the .env file
2. **ReCaptcha**: Enable Google ReCaptcha (v2 or v3) to prevent automated attacks
3. **Session security**: Configure secure session settings in `config/session.php`
4. **HTTPS**: Ensure all authentication routes are served over HTTPS
5. **Rate limiting**: Adjust rate limiting thresholds based on expected traffic patterns
6. **Monitoring**: Implement logging and monitoring for authentication events

Additional production considerations include:
- Regularly updating the bcrypt rounds value to maintain security as computational power increases
- Implementing multi-factor authentication for administrative accounts
- Conducting regular security audits of the authentication system
- Monitoring for unusual login patterns that may indicate compromise
- Ensuring proper backup and recovery procedures for user data

**Section sources**
- [auth.php](file://config/auth.php#L1-L129)
- [hashing.php](file://config/hashing.php#L1-L53)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php#L1-L322)