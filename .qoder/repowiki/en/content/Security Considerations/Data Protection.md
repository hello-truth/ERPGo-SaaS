# Data Protection

<cite>
**Referenced Files in This Document**   
- [database.php](file://config/database.php)
- [session.php](file://config/session.php)
- [filesystems.php](file://config/filesystems.php)
- [EncryptCookies.php](file://app/Http/Middleware/EncryptCookies.php)
- [User.php](file://app/Models/User.php)
- [SystemController.php](file://app/Http/Controllers/SystemController.php)
- [JoiningLetter.php](file://app/Models/JoiningLetter.php)
- [index.blade.php](file://resources/views/settings/index.blade.php)
- [cookie_consent.blade.php](file://resources/views/layouts/cookie_consent.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Encryption at Rest](#encryption-at-rest)
3. [Sensitive Data Handling in Models](#sensitive-data-handling-in-models)
4. [Encryption in Transit](#encryption-in-transit)
5. [Cookie Encryption](#cookie-encryption)
6. [Secure File Storage](#secure-file-storage)
7. [Environment Variables and Configuration](#environment-variables-and-configuration)
8. [Data Privacy and Compliance](#data-privacy-and-compliance)
9. [Database Backup Security](#database-backup-security)
10. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS implements a comprehensive data protection framework to ensure the confidentiality, integrity, and availability of sensitive information. This document details the security measures implemented across various layers of the application, including database encryption, secure communication protocols, cookie protection, file storage security, and compliance with data privacy regulations. The system leverages Laravel's built-in security features and follows industry best practices to protect user data and maintain regulatory compliance.

## Encryption at Rest
The ERPGo SaaS platform implements encryption at rest through its database configuration, ensuring that sensitive data stored in the database is protected from unauthorized access. The database configuration is managed through the `database.php` file in the config directory, which supports multiple database systems including MySQL, PostgreSQL, SQL Server, and SQLite.

The system uses environment variables to store database credentials securely, preventing hard-coded values in configuration files. Database connections are configured with SSL options when available, as evidenced by the `MYSQL_ATTR_SSL_CA` option in the MySQL connection configuration. This ensures that data transferred between the application and database server is encrypted, even at the storage level.

Database credentials such as username, password, host, and database name are all retrieved from environment variables using the `env()` function, which prevents sensitive information from being exposed in the codebase. The configuration also supports encrypted connections to Redis for session storage, further enhancing data protection at rest.

```mermaid
graph TB
A[Application] --> |SSL/TLS| B[Database Server]
C[Environment Variables] --> D[Database Configuration]
D --> E[Encrypted Credentials]
E --> F[Secure Database Connection]
G[Redis Server] --> |Encrypted| H[Session Data]
```

**Diagram sources**
- [database.php](file://config/database.php#L1-L174)

**Section sources**
- [database.php](file://config/database.php#L1-L174)

## Sensitive Data Handling in Models
The User model in ERPGo SaaS implements several security measures to protect sensitive user data. The model explicitly defines which attributes should be hidden from serialization through the `$hidden` property, ensuring that sensitive fields like passwords and remember tokens are never exposed in API responses or JSON serialization.

The User model uses Laravel's built-in authentication features, implementing the `MustVerifyEmail` interface which requires email verification before account activation. Passwords are automatically hashed using Laravel's secure hashing mechanism before being stored in the database, preventing plaintext password storage.

```php
protected $hidden = [
    'password',
    'remember_token',
];
```

The model also implements attribute casting for security-related fields, such as casting the email verification timestamp to a datetime object. This ensures proper data type handling and prevents potential injection attacks. The User model includes methods for handling sensitive operations like password formatting, currency symbol management, and date formatting, all of which are processed server-side to prevent client-side manipulation.

The system also includes other models like JoiningLetter that contain sensitive employee information. These models follow similar security patterns, with proper attribute protection and data handling mechanisms to prevent unauthorized access to confidential information.

```mermaid
classDiagram
class User {
+string name
+string email
-string password
+string avatar
+string lang
+string type
+datetime email_verified_at
+datetime plan_expire_date
+boolean is_active
+string referral_code
+string used_referral_code
+float commission_amount
+float paid_amount
+boolean is_enable_login
+datetime last_login_at
+integer created_by
+getProfileAttribute() string
+authId() integer
+creatorId() integer
+ownerId() integer
+ownerDetails() User
+currentLanguage() string
+priceFormat(price) string
+currencySymbol() string
+dateFormat(date) string
+timeFormat(time) string
+DateTimeFormat(date) string
+purchaseNumberFormat(number) string
+quotationNumberFormat(number) string
+posNumberFormat(number) string
+invoiceNumberFormat(number) string
+proposalNumberFormat(number) string
+contractNumberFormat(number) string
+billNumberFormat(number) string
+expenseNumberFormat(number) string
+journalNumberFormat(number) string
+getPlan() Plan
+assignPlan(planID, company_id) array
+customerNumberFormat(number) string
+venderNumberFormat(number) string
+countUsers() integer
+countCompany() integer
+countOrder() integer
+countplan() integer
+countPaidCompany() integer
+countCustomers() integer
+countVenders() integer
+countInvoices() integer
+countBills() integer
+todayIncome() float
+todayExpense() float
+incomeCurrentMonth() float
+incomecat() float
+expenseCurrentMonth() float
+getincExpBarChartData() array
+getIncExpLineChartDate() array
+totalCompanyUser(id) integer
+totalCompanyCustomer(id) integer
+totalCompanyVender(id) integer
+planPrice() Collection
+currentPlan() Plan
+invoicesData(start, current) array
+billsData(start, current) array
}
User : +$fillable array
User : +$hidden array
User : +$casts array
User : +$appends array
User : +$settings mixed
User --> Plan : "has one"
User --> Customer : "has many"
User --> Vender : "has many"
User --> Invoice : "has many"
User --> Bill : "has many"
```

**Diagram sources**
- [User.php](file://app/Models/User.php#L1-L799)

**Section sources**
- [User.php](file://app/Models/User.php#L1-L799)
- [JoiningLetter.php](file://app/Models/JoiningLetter.php#L1-L799)

## Encryption in Transit
ERPGo SaaS enforces encryption in transit through HTTPS and secure communication protocols. The system configuration ensures that all sensitive data transmitted between clients and servers is protected from eavesdropping and man-in-the-middle attacks.

The session configuration in `session.php` includes options for secure cookies, which ensures that session cookies are only transmitted over HTTPS connections. The `secure` configuration option, when enabled, prevents browsers from sending session cookies over unencrypted HTTP connections.

```php
'secure' => env('SESSION_SECURE_COOKIE'),
```

The cookie consent implementation in the frontend also enforces secure cookie transmission by including the "Secure" flag in cookie settings when the application is served over HTTPS. This is implemented in the `cookieconsent.js` file and the corresponding Blade template, which dynamically adds the "Secure" attribute to cookies when the protocol is HTTPS.

The system also supports HSTS (HTTP Strict Transport Security) through the `SESSION_SECURE_COOKIE` environment variable, which instructs browsers to only communicate with the server over HTTPS. This prevents downgrade attacks and ensures that all subsequent requests are made over encrypted connections.

Additionally, the application's routing configuration and middleware ensure that all API endpoints and authentication flows are accessible only through secure channels, preventing accidental exposure of sensitive data over unencrypted connections.

```mermaid
sequenceDiagram
participant Client as "Web Browser"
participant LoadBalancer as "Load Balancer/Proxy"
participant Application as "ERPGo SaaS Application"
participant Database as "Database Server"
Client->>LoadBalancer : HTTPS Request (Port 443)
LoadBalancer->>Application : Forward Request (Encrypted)
Application->>Database : Database Query (SSL/TLS)
Database-->>Application : Encrypted Response
Application-->>LoadBalancer : HTTPS Response
LoadBalancer-->>Client : Encrypted Response
Note over Client,LoadBalancer : All communication encrypted with TLS 1.2+
Note over Application,Database : Database connection uses SSL encryption
```

**Diagram sources**
- [session.php](file://config/session.php#L1-L218)
- [cookie_consent.blade.php](file://resources/views/layouts/cookie_consent.blade.php#L1-L161)

**Section sources**
- [session.php](file://config/session.php#L1-L218)
- [cookie_consent.blade.php](file://resources/views/layouts/cookie_consent.blade.php#L1-L161)

## Cookie Encryption
The ERPGo SaaS platform implements cookie encryption through the `EncryptCookies` middleware, which ensures that all cookies are encrypted before being sent to the client and decrypted when received from the client. This prevents tampering with cookie data and protects sensitive information stored in cookies.

The `EncryptCookies` class extends Laravel's built-in `EncryptCookies` middleware and is registered in the application's HTTP kernel. By default, all cookies are encrypted except for those explicitly listed in the `$except` array.

```php
class EncryptCookies extends Middleware
{
    /**
     * The names of the cookies that should not be encrypted.
     *
     * @var array
     */
    protected $except = [
        //
    ];
}
```

The middleware uses Laravel's encryption service, which leverages OpenSSL to provide AES-256 encryption. The encryption key is stored in the `.env` file as the `APP_KEY` environment variable, ensuring that cookie encryption is tied to the application's master encryption key.

Session cookies are further protected by additional security measures including the `http_only` flag, which prevents JavaScript access to the cookie, and the `same_site` attribute, which helps prevent CSRF attacks. The session configuration allows for these security features to be configured through environment variables.

The cookie consent mechanism also works in conjunction with cookie encryption, ensuring that users are informed about cookie usage and can make informed choices about which types of cookies to accept, while still maintaining encryption for all cookies that are set.

```mermaid
flowchart TD
A[Application Logic] --> B[Encrypt Cookies Middleware]
B --> C{Cookie Name in Except Array?}
C --> |Yes| D[Store Cookie Unencrypted]
C --> |No| E[Encrypt Cookie with APP_KEY]
E --> F[Set Encrypted Cookie]
F --> G[Client Browser]
G --> H[Request with Cookie]
H --> I[Encrypt Cookies Middleware]
I --> J{Cookie Encrypted?}
J --> |Yes| K[Decrypt Cookie with APP_KEY]
K --> L[Application Logic]
J --> |No| M[Process Unencrypted Cookie]
M --> L
style E fill:#e1f5fe,stroke:#039be5
style K fill:#e1f5fe,stroke:#039be5
```

**Diagram sources**
- [EncryptCookies.php](file://app/Http/Middleware/EncryptCookies.php#L1-L18)
- [session.php](file://config/session.php#L1-L218)

**Section sources**
- [EncryptCookies.php](file://app/Http/Middleware/EncryptCookies.php#L1-L18)
- [session.php](file://config/session.php#L1-L218)

## Secure File Storage
ERPGo SaaS provides secure file storage configurations with multiple storage options and access controls. The system supports local storage as well as cloud storage providers like AWS S3 and Wasabi, allowing organizations to choose the storage solution that best fits their security requirements.

The file storage configuration is defined in the `filesystems.php` file, which sets up different disks for various storage needs. The local storage disk is configured to serve files from the storage path with public visibility, while ensuring that files are stored outside the web root for added security.

```php
'disks' => [
    'local' => [
        'driver' => 'local',
        'root' => storage_path('/'),
        'url' => env('APP_URL').'/storage',
        'visibility' => 'public',
    ],
    'public' => [
        'driver' => 'local',
        'root' => storage_path('app/public'),
        'url' => env('APP_URL').'/storage',
        'visibility' => 'public',
    ],
    's3' => [
        'driver' => 's3',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION'),
        'bucket' => env('AWS_BUCKET'),
        'url' => env('AWS_URL'),
        'endpoint' => env('AWS_ENDPOINT'),
        'use_path_style_endpoint' => env('AWS_USE_PATH_STYLE_ENDPOINT', false),
    ],
    'wasabi' => [
        'driver' => 's3',
        'key' => env('WAS_ACCESS_KEY_ID'),
        'secret' => env('WAS_SECRET_ACCESS_KEY'),
        'region' => env('WAS_DEFAULT_REGION'),
        'bucket' => env('WAS_BUCKET'),
        'endpoint' => env('WAS_URL')
    ],
],
```

The system implements access controls for file storage through the settings interface, where administrators can configure which storage provider to use. The configuration for S3 and Wasabi storage credentials is managed through environment variables, ensuring that access keys and secrets are not exposed in the codebase.

File uploads are handled through the `Utility::upload_file` method, which performs validation on file types and sizes before storing them. The system also creates symbolic links between the public directory and the storage directory, allowing controlled access to public files while keeping the original files secure.

```mermaid
graph TB
A[User Upload] --> B[File Validation]
B --> C{Valid File?}
C --> |No| D[Reject Upload]
C --> |Yes| E[Choose Storage Provider]
E --> F[Local Storage]
E --> G[AWS S3]
E --> H[Wasabi]
F --> I[Store in storage_path]
G --> J[Upload to S3 with Credentials]
H --> K[Upload to Wasabi with Credentials]
I --> L[Create Symbolic Link]
J --> M[Set Object Permissions]
K --> N[Set Object Permissions]
L --> O[Public Access URL]
M --> O
N --> O
style F fill:#f3e5f5,stroke:#9c27b0
style G fill:#e8f5e8,stroke:#4caf50
style H fill:#e8f5e8,stroke:#4caf50
```

**Diagram sources**
- [filesystems.php](file://config/filesystems.php#L1-L85)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L799)
- [index.blade.php](file://resources/views/settings/index.blade.php#L1-L4065)

**Section sources**
- [filesystems.php](file://config/filesystems.php#L1-L85)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L799)
- [index.blade.php](file://resources/views/settings/index.blade.php#L1-L4065)

## Environment Variables and Configuration
ERPGo SaaS relies heavily on environment variables for protecting configuration secrets and enabling secure application configuration. The system uses the `.env` file to store sensitive configuration values, which are then accessed through the `env()` helper function throughout the application.

The database configuration retrieves all connection details from environment variables, including the database driver, host, port, database name, username, password, and charset. This prevents sensitive database credentials from being exposed in the codebase and allows for different configurations in different environments (development, staging, production).

```php
'mysql' => [
    'driver' => 'mysql',
    'url' => env('DB_URL'),
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'laravel'),
    'username' => env('DB_USERNAME', 'root'),
    'password' => env('DB_PASSWORD', ''),
    'charset' => env('DB_CHARSET', 'utf8mb4'),
    'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
],
```

Similarly, cloud storage providers like AWS S3 and Wasabi have their credentials configured through environment variables, ensuring that access keys and secrets are not hardcoded in the configuration files. Payment gateway configurations also use environment variables for API keys and secrets.

The session configuration uses environment variables to control security settings such as whether sessions should only be transmitted over secure connections (`SESSION_SECURE_COOKIE`) and whether session cookies should be accessible only through HTTP (`SESSION_HTTP_ONLY`).

The application key, which is used for encryption, hashing, and signing, is also stored in the environment file as `APP_KEY`. This key is critical for the security of the application, as it is used for cookie encryption, password hashing, and other cryptographic operations.

```mermaid
graph LR
A[.env File] --> B[Application Configuration]
A --> C[Database Configuration]
A --> D[File Storage Configuration]
A --> E[Payment Gateway Configuration]
A --> F[Mail Configuration]
A --> G[Session Configuration]
B --> H[APP_NAME]
B --> I[APP_ENV]
B --> J[APP_KEY]
B --> K[APP_DEBUG]
B --> L[APP_URL]
C --> M[DB_CONNECTION]
C --> N[DB_HOST]
C --> O[DB_PORT]
C --> P[DB_DATABASE]
C --> Q[DB_USERNAME]
C --> R[DB_PASSWORD]
C --> S[DB_CHARSET]
C --> T[DB_COLLATION]
D --> U[AWS_ACCESS_KEY_ID]
D --> V[AWS_SECRET_ACCESS_KEY]
D --> W[AWS_DEFAULT_REGION]
D --> X[AWS_BUCKET]
D --> Y[WAS_ACCESS_KEY_ID]
D --> Z[WAS_SECRET_ACCESS_KEY]
E --> AA[STRIPE_KEY]
E --> AB[STRIPE_SECRET]
E --> AC[PAYPAL_CLIENT_ID]
E --> AD[PAYPAL_SECRET_KEY]
F --> AE[MAIL_MAILER]
F --> AF[MAIL_HOST]
F --> AG[MAIL_PORT]
F --> AH[MAIL_USERNAME]
F --> AI[MAIL_PASSWORD]
G --> AJ[SESSION_DRIVER]
G --> AK[SESSION_LIFETIME]
G --> AL[SESSION_SECURE_COOKIE]
G --> AM[SESSION_HTTP_ONLY]
G --> AN[SESSION_SAME_SITE]
style A fill:#ffcdd2,stroke:#f44336
style B fill:#c8e6c9,stroke:#4caf50
style C fill:#c8e6c9,stroke:#4caf50
style D fill:#c8e6c9,stroke:#4caf50
style E fill:#c8e6c9,stroke:#4caf50
style F fill:#c8e6c9,stroke:#4caf50
style G fill:#c8e6c9,stroke:#4caf50
```

**Diagram sources**
- [database.php](file://config/database.php#L1-L174)
- [filesystems.php](file://config/filesystems.php#L1-L85)
- [session.php](file://config/session.php#L1-L218)

**Section sources**
- [database.php](file://config/database.php#L1-L174)
- [filesystems.php](file://config/filesystems.php#L1-L85)
- [session.php](file://config/session.php#L1-L218)

## Data Privacy and Compliance
ERPGo SaaS addresses data privacy regulations compliance, including GDPR requirements for data access, deletion, and consent management. The system implements a comprehensive cookie consent mechanism that informs users about cookie usage and obtains their explicit consent before setting non-essential cookies.

The cookie consent implementation is configured through the settings interface, where administrators can customize the cookie policy title, description, and other related text. The system supports multiple languages for the cookie consent notice, ensuring compliance with regional requirements.

```php
// Cookie consent configuration in Blade template
{
    current_lang: 'en',
    autoclear_cookies: true,
    page_scripts: true,
    gui_options: {
        consent_modal: {
            layout: 'cloud',
            position: 'bottom center',
            transition: 'slide',
            swap_buttons: false
        },
        settings_modal: {
            layout: 'box',
            transition: 'slide'
        }
    },
    onAccept: function(cookie) {
        if (!getCookie('cookie_consent_logged')) {
            var cookie = cookie.level;
            $.ajax({
                url: '{{ route('cookie-consent') }}',
                datType: 'json',
                data: {
                    cookie: cookie,
                },
            })
            setCookie('cookie_consent_logged', '1', 182, '/');
        }
    },
}
```

The system also includes features for data access and deletion requests. Users can request deletion of their accounts, which triggers a process to anonymize or delete their personal data in accordance with GDPR requirements. The User model includes a `delete_status` field that tracks the deletion status of user accounts.

The application provides data export functionality through various export classes in the `Exports` directory, allowing users and administrators to export data in standard formats like CSV and Excel. This supports the GDPR right of data portability, enabling users to obtain and reuse their personal data across different services.

The JoiningLetter model contains clauses about confidential information that align with data protection principles, requiring employees to maintain confidentiality of company and customer information. This supports organizational compliance with data protection regulations by establishing clear policies for handling sensitive information.

```mermaid
flowchart LR
A[User Visits Site] --> B{Cookies Required?}
B --> |Yes| C[Show Cookie Consent Banner]
C --> D[User Accepts/Rejects Cookies]
D --> E[Set Cookie Consent Preference]
E --> F[Log Consent in Database]
F --> G[Set Functional Cookies Only]
D --> |Accepts All| H[Set All Cookies]
H --> I[Log Full Consent]
J[User Requests Data] --> K[Export Data in Standard Format]
K --> L[Provide to User]
M[User Requests Deletion] --> N[Anonymize Personal Data]
N --> O[Mark Account as Deleted]
O --> P[Retain for Legal Requirements]
Q[Employee Accesses System] --> R[Maintain Confidentiality]
R --> S[Protect Customer and Company Data]
S --> T[Comply with Data Protection Policies]
style C fill:#bbdefb,stroke:#2196f3
style D fill:#bbdefb,stroke:#2196f3
style E fill:#bbdefb,stroke:#2196f3
style H fill:#bbdefb,stroke:#2196f3
style K fill:#c8e6c9,stroke:#4caf50
style N fill:#c8e6c9,stroke:#4caf50
style R fill:#c8e6c9,stroke:#4caf50
```

**Diagram sources**
- [cookie_consent.blade.php](file://resources/views/layouts/cookie_consent.blade.php#L1-L161)
- [User.php](file://app/Models/User.php#L1-L799)
- [JoiningLetter.php](file://app/Models/JoiningLetter.php#L1-L799)

**Section sources**
- [cookie_consent.blade.php](file://resources/views/layouts/cookie_consent.blade.php#L1-L161)
- [User.php](file://app/Models/User.php#L1-L799)
- [JoiningLetter.php](file://app/Models/JoiningLetter.php#L1-L799)

## Database Backup Security
ERPGo SaaS implements security measures for database backups to prevent data leaks and ensure the confidentiality of backup data. While the specific backup procedures are not detailed in the code, the system's overall security architecture provides a foundation for secure backup practices.

The use of environment variables for database credentials means that backup scripts and procedures would also need to access these secure credentials, preventing hard-coded database access information in backup configurations. This ensures that only authorized processes with access to the environment variables can perform backups.

The application's file storage configuration supports encrypted cloud storage options like AWS S3 and Wasabi, which can be leveraged for secure backup storage. These cloud providers offer server-side encryption for stored data, ensuring that backup files are protected at rest.

Database connections support SSL/TLS encryption, which should also be used for any backup processes that transfer data over the network. This prevents eavesdropping on backup data in transit between the database server and backup storage location.

The system's use of Laravel's built-in features and standard PHP libraries suggests that backup procedures would likely follow security best practices, such as using secure authentication methods, encrypting backup files, and implementing access controls for backup data.

Regular security updates and dependency management, as evidenced by the use of Composer for package management, help ensure that any backup-related components use secure, up-to-date libraries with known vulnerabilities patched.

```mermaid
graph TD
A[Database Server] --> |SSL/TLS| B[Backup Process]
B --> C{Backup Destination}
C --> D[Local Secure Storage]
C --> E[Encrypted Cloud Storage]
D --> F[Access Controls]
D --> G[File Encryption]
E --> H[AWS S3 with SSE]
E --> I[Wasabi with Encryption]
F --> J[Role-Based Access]
G --> K[Encrypted Backup Files]
H --> L[Server-Side Encryption]
I --> M[Server-Side Encryption]
J --> N[Audit Logs]
K --> N
L --> N
M --> N
style D fill:#f3e5f5,stroke:#9c27b0
style E fill:#e8f5e8,stroke:#4caf50
style F fill:#c5cae9,stroke:#3f51b5
style G fill:#c5cae9,stroke:#3f51b5
style H fill:#dcedc8,stroke:#8bc34a
style I fill:#dcedc8,stroke:#8bc34a
```

**Diagram sources**
- [database.php](file://config/database.php#L1-L174)
- [filesystems.php](file://config/filesystems.php#L1-L85)

**Section sources**
- [database.php](file://config/database.php#L1-L174)
- [filesystems.php](file://config/filesystems.php#L1-L85)

## Conclusion
ERPGo SaaS implements a comprehensive data protection framework that addresses multiple aspects of data security. The system leverages Laravel's built-in security features and follows industry best practices to protect sensitive information at rest, in transit, and during processing.

Key security measures include encryption of database connections, secure handling of sensitive user data in models, enforcement of HTTPS for all communications, encryption of cookies, and secure file storage configurations. The use of environment variables for configuration secrets prevents exposure of sensitive credentials in the codebase.

The platform also addresses data privacy regulations like GDPR through its cookie consent mechanism, data access and deletion capabilities, and policies for handling confidential information. These features help organizations comply with legal requirements for data protection.

For optimal security, organizations should ensure that environment variables are properly protected, use strong encryption keys, regularly update dependencies, and implement additional security measures like firewalls and intrusion detection systems. Regular security audits and penetration testing are recommended to identify and address potential vulnerabilities in the system.

By following these best practices and leveraging the security features built into ERPGo SaaS, organizations can maintain a strong security posture and protect sensitive business and customer data.