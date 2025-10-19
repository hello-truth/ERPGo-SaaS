# Authentication System

<cite>
**Referenced Files in This Document**   
- [auth.php](file://config/auth.php)
- [auth.php](file://routes/auth.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php)
- [VerifyEmailController.php](file://app/Http/Controllers/Auth/VerifyEmailController.php)
- [VerifyReCaptchaToken.php](file://app/Events/VerifyReCaptchaToken.php)
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)
- [login.blade.php](file://resources/views/auth/login.blade.php)
- [register.blade.php](file://resources/views/auth/register.blade.php)
- [forgot-password.blade.php](file://resources/views/auth/forgot-password.blade.php)
- [verify.blade.php](file://resources/views/auth/verify.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Authentication Architecture Overview](#authentication-architecture-overview)
3. [Laravel Fortify Implementation](#laravel-fortify-implementation)
4. [reCAPTCHA Integration](#recaptcha-integration)
5. [Authentication Routes Configuration](#authentication-routes-configuration)
6. [Middleware Usage for Authentication Protection](#middleware-usage-for-authentication-protection)
7. [Authentication Controllers and Blade Views Relationship](#authentication-controllers-and-blade-views-relationship)
8. [Common Authentication Issues and Solutions](#common-authentication-issues-and-solutions)
9. [Security Implementation Analysis](#security-implementation-analysis)
10. [Conclusion](#conclusion)

## Introduction

The ERPGo SaaS platform implements a comprehensive authentication system built on Laravel Fortify, providing secure user registration, login, password reset, and email verification functionality. This documentation details the implementation of authentication flows, integration of security features like reCAPTCHA, and the relationship between controllers and views. The system is designed to be both beginner-friendly for basic understanding and technically detailed for developers implementing or maintaining the authentication system.

## Authentication Architecture Overview

The authentication system in ERPGo SaaS follows a layered architecture with clear separation of concerns between configuration, routing, controllers, events, and views. The system leverages Laravel's built-in authentication features while extending them with custom functionality for the SaaS model.

```mermaid
graph TD
A[User Interface] --> B[Blade Views]
B --> C[Authentication Controllers]
C --> D[Laravel Fortify]
D --> E[Authentication Guards]
E --> F[User Provider]
F --> G[Database]
C --> H[reCAPTCHA Verification]
H --> I[Google reCAPTCHA API]
C --> J[Event System]
J --> K[VerifyReCaptchaToken Event]
K --> L[VerifyReCaptchaTokenLis Listener]
M[Configuration] --> N[auth.php]
M --> O[.env Settings]
P[Routing] --> Q[auth.php Routes]
Q --> C
```

**Diagram sources**
- [auth.php](file://config/auth.php)
- [routes/auth.php](file://routes/auth.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [VerifyReCaptchaToken.php](file://app/Events/VerifyReCaptchaToken.php)
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)

**Section sources**
- [auth.php](file://config/auth.php)
- [routes/auth.php](file://routes/auth.php)

## Laravel Fortify Implementation

ERPGo SaaS utilizes Laravel Fortify as the foundation for its authentication system, implementing standard authentication flows with custom modifications for the SaaS business model. The implementation includes login, registration, password reset, and email verification processes.

### Login Flow

The login process is handled by the `AuthenticatedSessionController` which extends Laravel's authentication system. When a user submits login credentials, the system validates the input and authenticates the user against the database.

```mermaid
sequenceDiagram
participant User as "User"
participant View as "login.blade.php"
participant Controller as "AuthenticatedSessionController"
participant Fortify as "Laravel Fortify"
participant Guard as "Web Guard"
participant Database as "Users Table"
User->>View : Access /login
View->>User : Display login form
User->>View : Submit credentials
View->>Controller : POST /login
Controller->>Controller : Validate reCAPTCHA (if enabled)
Controller->>Fortify : authenticate()
Fortify->>Guard : Attempt authentication
Guard->>Database : Query user by email
Database-->>Guard : Return user data
Guard-->>Fortify : Authentication result
Fortify-->>Controller : Authentication status
Controller->>Controller : Check account status and plan
Controller->>User : Redirect to dashboard or show error
```

**Diagram sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)
- [login.blade.php](file://resources/views/auth/login.blade.php)

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)

### Registration Flow

The user registration process is managed by the `RegisteredUserController`, which handles new user creation with additional SaaS-specific functionality such as referral codes and plan selection.

```mermaid
sequenceDiagram
participant User as "User"
participant View as "register.blade.php"
participant Controller as "RegisteredUserController"
participant Event as "VerifyReCaptchaToken"
participant Listener as "VerifyReCaptchaTokenLis"
participant Database as "Users Table"
User->>View : Access /register
View->>User : Display registration form
User->>View : Fill form and submit
View->>Controller : POST /register/store
Controller->>Controller : Validate reCAPTCHA (if enabled)
alt reCAPTCHA v2
Controller->>Controller : Validate g-recaptcha-response
else reCAPTCHA v3
Controller->>Event : Dispatch VerifyReCaptchaToken
Event->>Listener : Handle reCAPTCHA verification
Listener->>Google : Verify token with API
Google-->>Listener : Return verification result
Listener-->>Event : Return status
Event-->>Controller : Verification result
end
Controller->>Controller : Validate user input
Controller->>Database : Create new user
Database-->>Controller : User created
Controller->>Controller : Assign role and default data
Controller->>User : Redirect to dashboard or payment
```

**Diagram sources**
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [VerifyReCaptchaToken.php](file://app/Events/VerifyReCaptchaToken.php)
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)
- [register.blade.php](file://resources/views/auth/register.blade.php)

**Section sources**
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)

### Password Reset Flow

The password reset functionality follows Laravel's standard implementation with the `NewPasswordController` handling the password update process after the user has received a reset link via email.

```mermaid
flowchart TD
A[User requests password reset] --> B{reCAPTCHA enabled?}
B --> |Yes| C[Validate reCAPTCHA]
B --> |No| D[Send reset link]
C --> D
D --> E[User clicks reset link]
E --> F[Display password reset form]
F --> G{Validate token and email}
G --> |Valid| H[Update password]
G --> |Invalid| I[Show error message]
H --> J[Redirect to login with success message]
I --> K[Redirect back with error]
```

**Diagram sources**
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php)
- [forgot-password.blade.php](file://resources/views/auth/forgot-password.blade.php)

**Section sources**
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php)

### Email Verification Flow

Email verification is implemented using Laravel's built-in email verification system, with the `VerifyEmailController` handling the verification process when users click the verification link sent to their email.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "EmailVerificationPromptController"
participant Mail as "Email System"
participant Verify as "VerifyEmailController"
User->>Controller : Register account
Controller->>Mail : Send verification email
Mail->>User : Receive email with link
User->>Verify : Click verification link
Verify->>Verify : Check if already verified
Verify->>Verify : Mark email as verified
Verify->>User : Redirect to dashboard with success
```

**Diagram sources**
- [VerifyEmailController.php](file://app/Http/Controllers/Auth/VerifyEmailController.php)

**Section sources**
- [VerifyEmailController.php](file://app/Http/Controllers/Auth/VerifyEmailController.php)

## reCAPTCHA Integration

The ERPGo SaaS platform integrates Google reCAPTCHA for enhanced security against automated bot attacks during authentication processes. The integration supports both reCAPTCHA v2 (checkbox) and v3 (invisible) versions.

### Event-Driven Architecture

The reCAPTCHA verification is implemented using Laravel's event-driven architecture, with a custom event and listener system that decouples the verification logic from the authentication controllers.

```mermaid
classDiagram
class VerifyReCaptchaToken {
+request
+__construct(request)
+broadcastOn() array
}
class VerifyReCaptchaTokenLis {
+handle(VerifyReCaptchaToken event)
}
class RegisteredUserController {
+store(Request request)
}
class AuthenticatedSessionController {
+store(LoginRequest request)
}
VerifyReCaptchaToken --> VerifyReCaptchaTokenLis : "handled by"
RegisteredUserController --> VerifyReCaptchaToken : "dispatches"
AuthenticatedSessionController --> VerifyReCaptchaToken : "dispatches"
```

**Diagram sources**
- [VerifyReCaptchaToken.php](file://app/Events/VerifyReCaptchaToken.php)
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)

### Verification Process

The reCAPTCHA verification process involves checking the configuration settings, determining the reCAPTCHA version, and validating the token accordingly.

```mermaid
flowchart TD
A[Authentication Request] --> B{reCAPTCHA enabled?}
B --> |No| C[Proceed without verification]
B --> |Yes| D{reCAPTCHA version?}
D --> |v2-checkbox| E[Validate g-recaptcha-response field]
D --> |v3| F[Dispatch VerifyReCaptchaToken event]
F --> G[Listener calls Google API]
G --> H[Parse API response]
H --> I{Success?}
I --> |Yes| J[Allow authentication]
I --> |No| K[Reject authentication]
E --> L{Valid?}
L --> |Yes| J
L --> |No| K
```

**Diagram sources**
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)

**Section sources**
- [VerifyReCaptchaTokenLis.php](file://app/Listeners/VerifyReCaptchaTokenLis.php)

## Authentication Routes Configuration

The authentication routes are defined in the `routes/auth.php` file, which maps URLs to controller methods for various authentication actions. The routing configuration includes support for localization through language parameters.

### Route Definitions

The authentication system defines routes for all standard authentication flows:

```mermaid
graph TD
A[/register/{ref_id?}/{lang?}] --> B[showRegistrationForm]
C[/register/store] --> D[store]
E[/login/{lang?}] --> F[showLoginForm]
G[/login] --> H[store]
I[/forgot-password/{lang?}] --> J[showLinkRequestForm]
K[/forgot-password] --> L[store]
M[/reset-password/{token}] --> N[create]
O[/reset-password] --> P[store]
Q[/verify/{lang?}] --> R[__invoke]
S[/verify/{id}/{hash}] --> T[__invoke]
U[/email/verification-notification] --> V[store]
W[/confirm-password] --> X[show]
Y[/confirm-password] --> Z[store]
AA[/logout] --> AB[destroy]
classDef controller fill:#f9f,stroke:#333;
class B,D,F,H,J,L,N,P,R,T,V,X,Z,AB controller;
```

**Diagram sources**
- [routes/auth.php](file://routes/auth.php)

**Section sources**
- [routes/auth.php](file://routes/auth.php)

### Route Parameters and Localization

The authentication routes support optional language parameters (`{lang?}`) to enable localization of authentication pages. This allows users to access login and registration forms in their preferred language.

## Middleware Usage for Authentication Protection

The authentication system employs Laravel middleware to protect routes and ensure that only authorized users can access certain functionality. The middleware is applied at the route level to control access to authentication actions.

### Guest Middleware

The `guest` middleware is applied to registration, login, and password reset routes to prevent authenticated users from accessing these pages:

```php
// Example from routes/auth.php
Route::get('/register/{ref_id?}/{lang?}', [RegisteredUserController::class, 'showRegistrationForm'])
    ->middleware('guest')
    ->name('register');
```

### Authentication Middleware

The `auth` middleware protects routes that should only be accessible to authenticated users, such as the email verification prompt:

```php
// Example from routes/auth.php
Route::get('/verify/{lang?}', [EmailVerificationPromptController::class, '__invoke'])
    ->middleware('auth')
    ->name('verification.notice');
```

### Additional Security Middleware

The system also employs additional middleware for enhanced security:

- `signed`: Ensures that URL signatures are valid for email verification links
- `throttle`: Limits the number of requests to prevent brute force attacks
- Custom middleware for checking account status and plan expiration

```mermaid
flowchart TD
A[Incoming Request] --> B{Route requires authentication?}
B --> |Yes| C[Apply auth middleware]
C --> D{User authenticated?}
D --> |No| E[Redirect to login]
D --> |Yes| F{Account active?}
F --> |No| G[Logout and show error]
F --> |Yes| H{Plan expired?}
H --> |Yes| I[Redirect to plan selection]
H --> |No| J[Allow access]
B --> |No| K{Route for guests only?}
K --> |Yes| L[Apply guest middleware]
L --> M{User authenticated?}
M --> |Yes| N[Redirect to dashboard]
M --> |No| O[Allow access]
K --> |No| P[Allow access]
```

**Section sources**
- [routes/auth.php](file://routes/auth.php)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)

## Authentication Controllers and Blade Views Relationship

The authentication system follows the Model-View-Controller (MVC) pattern, with clear relationships between controllers and Blade views for user interaction.

### Controller-View Mapping

Each authentication controller method is responsible for rendering the appropriate Blade view:

```mermaid
classDiagram
class AuthenticatedSessionController {
+showLoginForm()
+store()
+destroy()
}
class RegisteredUserController {
+showRegistrationForm()
+store()
}
class NewPasswordController {
+create()
+store()
}
class EmailVerificationPromptController {
+__invoke()
}
class VerifyEmailController {
+__invoke()
}
class PasswordResetLinkController {
+store()
}
class ConfirmablePasswordController {
+show()
+store()
}
class login_blade {
<<View>>
login.blade.php
}
class register_blade {
<<View>>
register.blade.php
}
class forgot_password_blade {
<<View>>
forgot-password.blade.php
}
class reset_blade {
<<View>>
passwords/reset.blade.php
}
class verify_blade {
<<View>>
verify.blade.php
}
AuthenticatedSessionController --> login_blade : "renders"
RegisteredUserController --> register_blade : "renders"
NewPasswordController --> reset_blade : "renders"
EmailVerificationPromptController --> verify_blade : "renders"
PasswordResetLinkController --> forgot_password_blade : "renders"
```

**Diagram sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [NewPasswordController.php](file://app/Http/Controllers/Auth/NewPasswordController.php)
- [login.blade.php](file://resources/views/auth/login.blade.php)
- [register.blade.php](file://resources/views/auth/register.blade.php)
- [forgot-password.blade.php](file://resources/views/auth/forgot-password.blade.php)
- [verify.blade.php](file://resources/views/auth/verify.blade.php)

### Data Flow Between Controllers and Views

The controllers pass data to views using Laravel's compact function, allowing views to access variables for dynamic content rendering:

```php
// Example from RegisteredUserController
public function showRegistrationForm(Request $request, $ref = '', $lang = '')
{
    $settings = Utility::settings();
    $langList = Utility::languages()->toArray();
    $lang = array_key_exists($lang, $langList) ? $lang : 'en';
    \App::setLocale($lang);
    
    $plan = null;
    if($request->plan){
        $plan = $request->plan;
    }
    
    return view('auth.register', compact('lang', 'ref', 'plan'));
}
```

This pattern allows the registration form to display localized content, referral information, and plan details based on the URL parameters and application settings.

**Section sources**
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)

## Common Authentication Issues and Solutions

The ERPGo SaaS authentication system addresses several common issues that may arise during user authentication, providing appropriate error handling and user feedback.

### Failed Login Scenarios

The system handles various failed login scenarios with specific error messages:

```mermaid
flowchart TD
A[Login Attempt] --> B{User exists?}
B --> |No| C[Show "Invalid credentials"]
B --> |Yes| D{Account disabled?}
D --> |Yes| E[Show "Account disabled" message]
D --> |No| F{Company login disabled?}
F --> |Yes| G[Show "Account disabled by company" message]
F --> |No| H{reCAPTCHA enabled?}
H --> |Yes| I[Validate reCAPTCHA]
I --> |Failed| J[Show "reCAPTCHA validation failed"]
I --> |Success| K[Authenticate user]
H --> |No| K
K --> L{Authentication successful?}
L --> |No| M[Show "Invalid credentials"]
L --> |Yes| N{Account deleted?}
N --> |Yes| O[Logout and show "Account deleted" message]
N --> |No| P{Account deactivated?}
P --> |Yes| Q[Logout and show "Account deactivated" message]
P --> |No| R{Plan expired?}
R --> |Yes| S[Redirect to plan selection with error]
R --> |No| T[Redirect to dashboard]
```

**Section sources**
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)

### Password Reset Token Expiration

The password reset system handles token expiration through Laravel's built-in token expiration mechanism:

```php
// Configuration in config/auth.php
'passwords' => [
    'users' => [
        'provider' => 'users',
        'table' => 'password_resets',
        'expire' => 60, // Token expires after 60 minutes
        'throttle' => 60, // 60 seconds between requests
    ],
],
```

When a user attempts to use an expired token, the system redirects back to the password reset request form with an appropriate error message.

### Email Verification Challenges

The email verification system addresses common challenges such as:

- **Email delivery issues**: The system attempts to send verification emails but handles failures gracefully by allowing users to request a new verification email.
- **Link expiration**: Verification links are signed and can expire, requiring users to request a new verification email.
- **Already verified accounts**: The system checks if the user's email is already verified before processing the verification request.

```php
// Implementation in VerifyEmailController
public function __invoke(EmailVerificationRequest $request, $id)
{
    if ($request->user()->hasVerifiedEmail()) {
        return redirect()->intended(RouteServiceProvider::HOME.'?verified=1');
    }
    
    if ($request->user()->markEmailAsVerified()) {
        event(new Verified($request->user()));
    }
    
    return redirect()->intended(RouteServiceProvider::HOME.'?verified=1');
}
```

**Section sources**
- [VerifyEmailController.php](file://app/Http/Controllers/Auth/VerifyEmailController.php)

## Security Implementation Analysis

The ERPGo SaaS authentication system implements multiple security measures to protect user accounts and prevent unauthorized access.

### Configuration Security

The authentication system's behavior is controlled by configuration settings in the `auth.php` file:

```php
// config/auth.php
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

'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => App\Models\User::class,
    ],
],

'passwords' => [
    'users' => [
        'provider' => 'users',
        'table' => 'password_resets',
        'expire' => 60,
        'throttle' => 60,
    ],
],

'password_timeout' => env('AUTH_PASSWORD_TIMEOUT', 10800),
```

These settings define the default authentication guard, user provider, password reset configuration, and password confirmation timeout.

### Account Status Validation

The system performs comprehensive account status validation during the authentication process:

```mermaid
flowchart TD
A[User Authentication] --> B{Check delete_status}
B --> |0| C[Logout and show error]
B --> |1| D{Check is_active}
D --> |0| E[Logout and show error]
D --> |1| F{Check plan expiration}
F --> |Expired| G[Assign free plan and redirect]
F --> |Valid| H{Check trial expiration}
H --> |Expired| I[Assign free plan and redirect]
H --> |Valid| J[Allow access]
```

This multi-layered validation ensures that only active, non-deleted accounts with valid subscription plans can access the system.

### reCAPTCHA Security Implementation

The reCAPTCHA implementation provides protection against automated bot attacks:

```php
// In RegisteredUserController and AuthenticatedSessionController
$settings = Utility::settings();
if(isset($settings['recaptcha_module']) && $settings['recaptcha_module'] == 'on') {
    if($settings['google_recaptcha_version'] == 'v2-checkbox'){
        $validation['g-recaptcha-response'] = 'required|captcha';
    } elseif($settings['google_recaptcha_version'] == 'v3-checkbox'){
        $result = event(new VerifyReCaptchaToken($request));
        if (!isset($result[0]['status']) || $result[0]['status'] != true) {
            $key = 'g-recaptcha-response';
            $request->merge([$key => null]);
            $validation['g-recaptcha-response'] = 'required';
        }
    }
}
```

The system supports both reCAPTCHA v2 (checkbox) and v3 (invisible) versions, allowing administrators to choose the appropriate level of security based on their needs.

**Section sources**
- [auth.php](file://config/auth.php)
- [RegisteredUserController.php](file://app/Http/Controllers/Auth/RegisteredUserController.php)
- [AuthenticatedSessionController.php](file://app/Http/Controllers/Auth/AuthenticatedSessionController.php)

## Conclusion

The ERPGo SaaS authentication system provides a robust and secure foundation for user management in a multi-tenant SaaS environment. By leveraging Laravel Fortify and extending it with custom functionality, the system offers a comprehensive solution for user registration, login, password management, and email verification.

Key strengths of the implementation include:
- Modular design with clear separation of concerns
- Support for localization through language parameters
- Integration of reCAPTCHA for enhanced security
- Comprehensive account status validation
- Event-driven architecture for extensibility
- Proper middleware usage for route protection

The system balances security requirements with user experience, providing appropriate error messages and handling edge cases gracefully. For developers, the codebase demonstrates best practices in Laravel authentication implementation while accommodating the specific needs of a SaaS application with subscription plans and multi-tenancy.

Future improvements could include:
- Two-factor authentication support
- Social login integration
- Biometric authentication for mobile users
- Enhanced rate limiting and brute force protection
- Audit logging for authentication events

The current implementation provides a solid foundation that can be extended to meet evolving security requirements while maintaining a positive user experience.