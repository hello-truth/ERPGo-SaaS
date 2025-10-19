# Technology Stack & Dependencies

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [package.json](file://package.json)
- [vite.config.js](file://vite.config.js)
- [config/database.php](file://config/database.php)
- [config/cache.php](file://config/cache.php)
- [config/app.php](file://config/app.php)
- [app/Providers/AppServiceProvider.php](file://app/Providers/AppServiceProvider.php)
- [app/Providers/AuthServiceProvider.php](file://app/Providers/AuthServiceProvider.php)
- [app/Providers/EventServiceProvider.php](file://app/Providers/EventServiceProvider.php)
- [app/Providers/RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php)
- [app/Providers/BroadcastServiceProvider.php](file://app/Providers/BroadcastServiceProvider.php)
- [app/Exports/InvoiceExport.php](file://app/Exports/InvoiceExport.php)
- [app/Imports/CustomerImport.php](file://app/Imports/CustomerImport.php)
- [app/Coingate/Coingate.php](file://app/Coingate/Coingate.php)
- [app/Xendit/Xendit.php](file://app/Xendit/Xendit.php)
- [app/Libraries/Easebuzz/Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php)
- [public/assets/js/plugins/simple-datatables.js](file://public/assets/js/plugins/simple-datatables.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Laravel Framework Foundation](#laravel-framework-foundation)
3. [PHP Environment & Configuration](#php-environment--configuration)
4. [Frontend Asset Management with Vite](#frontend-asset-management-with-vite)
5. [Database Architecture](#database-architecture)
6. [Third-Party Dependencies](#third-party-dependencies)
7. [Service Container & Application Services](#service-container--application-services)
8. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS is built on a modern, robust technology stack centered around the Laravel PHP framework. This document details the core technologies that power the application, including the backend framework, frontend tooling, database systems, and critical third-party integrations. The architecture follows Laravel's MVC pattern with service-oriented design principles, enabling a scalable SaaS solution for business management.

**Section sources**
- [composer.json](file://composer.json)
- [package.json](file://package.json)

## Laravel Framework Foundation

ERPGo SaaS utilizes Laravel framework version 11.9 as its foundational backend framework. The application follows the Model-View-Controller (MVC) architectural pattern, with clear separation between business logic, data models, and presentation layers. The framework provides essential services including routing, middleware, authentication, and service container dependency injection.

The application structure follows Laravel conventions with core components organized in standard directories:
- **app/Http/Controllers**: Contains all route-handling controllers implementing business logic
- **app/Models**: Houses Eloquent ORM models representing database entities
- **app/Providers**: Service providers for bootstrapping application services
- **routes/web.php** and **routes/api.php**: Define web and API routes respectively

Laravel's service container enables dependency injection and inversion of control, allowing for flexible and testable code. The framework's service providers register bindings and boot essential services during application initialization.

```mermaid
classDiagram
class RouteServiceProvider {
+string HOME
+string EMPHOME
+void boot()
+void configureRateLimiting()
}
class AppServiceProvider {
+void register()
+void boot()
}
class AuthServiceProvider {
+array policies
+void boot()
}
class EventServiceProvider {
+array listen
+void boot()
+bool shouldDiscoverEvents()
}
class BroadcastServiceProvider {
+void boot()
}
RouteServiceProvider --> AppServiceProvider : "extends"
RouteServiceProvider --> AuthServiceProvider : "extends"
RouteServiceProvider --> EventServiceProvider : "extends"
RouteServiceProvider --> BroadcastServiceProvider : "extends"
```

**Diagram sources**
- [app/Providers/AppServiceProvider.php](file://app/Providers/AppServiceProvider.php#L1-L27)
- [app/Providers/AuthServiceProvider.php](file://app/Providers/AuthServiceProvider.php#L1-L30)
- [app/Providers/EventServiceProvider.php](file://app/Providers/EventServiceProvider.php#L1-L47)
- [app/Providers/RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php#L1-L65)
- [app/Providers/BroadcastServiceProvider.php](file://app/Providers/BroadcastServiceProvider.php#L1-L21)

**Section sources**
- [app/Providers/AppServiceProvider.php](file://app/Providers/AppServiceProvider.php)
- [app/Providers/AuthServiceProvider.php](file://app/Providers/AuthServiceProvider.php)
- [app/Providers/EventServiceProvider.php](file://app/Providers/EventServiceProvider.php)
- [app/Providers/RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php)

## PHP Environment & Configuration

The application requires PHP version 8.2 or higher, as specified in the composer.json file. This modern PHP version provides performance improvements, enhanced type safety, and access to contemporary language features that support the application's complex business logic.

Configuration is managed through Laravel's configuration system with environment-specific settings stored in .env files and default configurations in the config/ directory. Key configuration files include:
- **config/app.php**: Core application settings including name, environment, debug mode, and timezone
- **config/database.php**: Database connection parameters and Redis settings
- **config/cache.php**: Cache store configurations
- **config/services.php**: Third-party service credentials

The application uses Laravel's facade pattern extensively, with aliases defined in config/app.php for convenient access to core services like DB, Cache, Auth, and Mail. The configuration system allows for easy environment-based customization of application behavior.

```mermaid
flowchart TD
A["PHP 8.2+"] --> B["Laravel Framework v11.9"]
B --> C["Configuration System"]
C --> D["Environment Variables (.env)"]
C --> E["Configuration Files (config/)"]
E --> F["app.php"]
E --> G["database.php"]
E --> H["cache.php"]
E --> I["services.php"]
C --> J["Service Providers"]
J --> K["App Service Provider"]
J --> L["Auth Service Provider"]
J --> M["Event Service Provider"]
J --> N["Route Service Provider"]
```

**Diagram sources**
- [composer.json](file://composer.json#L7-L8)
- [config/app.php](file://config/app.php#L1-L192)
- [config/database.php](file://config/database.php#L1-L173)
- [config/cache.php](file://config/cache.php#L1-L111)
- [config/services.php](file://config/services.php#L1-L51)

**Section sources**
- [composer.json](file://composer.json)
- [config/app.php](file://config/app.php)
- [config/database.php](file://config/database.php)
- [config/cache.php](file://config/cache.php)

## Frontend Asset Management with Vite

The frontend asset pipeline is managed using Vite, a modern build tool that provides fast development server with Hot Module Replacement (HMR) and optimized production builds. Vite replaces older tools like Laravel Mix, offering improved performance and developer experience.

The package.json file defines Vite as the build tool with development and production scripts. The vite.config.js configuration file specifies the entry points for CSS and JavaScript assets, which are processed from the resources/ directory and compiled to the public/ directory.

Key frontend libraries include:
- **jQuery**: Used for DOM manipulation and event handling
- **DataTables**: Implemented via simple-datatables.js for advanced table functionality with sorting, filtering, and pagination
- **Charting tools**: Various visualization libraries for reporting and analytics (implementation details in blade templates)

The asset compilation pipeline processes:
- **resources/css/app.css**: Main CSS file compiled to public/css/app.css
- **resources/js/app.js**: Main JavaScript file compiled to public/js/app.js
- Module-specific assets are also processed through the Vite pipeline

```mermaid
flowchart LR
A["Vite Build Tool"] --> B["Development Server"]
A --> C["Production Build"]
B --> D["Hot Module Replacement"]
C --> E["Minified Assets"]
C --> F["Code Splitting"]
G["Source Assets"] --> H["resources/css/app.css"]
G --> I["resources/js/app.js"]
G --> J["resources/views/*.blade.php"]
H --> K["Vite Processing"]
I --> K
J --> K
K --> L["Compiled Assets"]
L --> M["public/css/app.css"]
L --> N["public/js/app.js"]
L --> O["public/mix-manifest.json"]
P["Frontend Libraries"] --> Q["jQuery"]
P --> R["Simple DataTables"]
P --> S["Feather Icons"]
P --> T["Charting Libraries"]
P --> K
```

**Diagram sources**
- [package.json](file://package.json#L1-L13)
- [vite.config.js](file://vite.config.js#L1-L11)
- [public/assets/js/plugins/simple-datatables.js](file://public/assets/js/plugins/simple-datatables.js#L1-L40)
- [resources/css/app.css](file://resources/css/app.css)
- [resources/js/app.js](file://resources/js/app.js)

**Section sources**
- [package.json](file://package.json)
- [vite.config.js](file://vite.config.js)
- [public/assets/js/plugins/simple-datatables.js](file://public/assets/js/plugins/simple-datatables.js)

## Database Architecture

ERPGo SaaS employs a dual-database strategy with MySQL as the primary relational datastore and Redis for caching and session management. This architecture provides data consistency for business operations while ensuring high performance for frequently accessed data.

### MySQL Database
The application uses MySQL as its primary database with the following characteristics:
- Configured in config/database.php with environment-driven connection parameters
- Utilizes Laravel's Eloquent ORM for database interactions
- Implements database migrations for schema management (218 migration files)
- Uses seeders for initial data population
- Supports multiple database connections (mysql, mariadb, pgsql, sqlsrv)

The database schema is extensive, with over 195 Eloquent models representing business entities across ERP, HRM, CRM, accounting, and project management domains.

### Redis Caching
Redis is configured as the cache driver with the following setup:
- Primary connection for general caching
- Separate cache database (database 1) to isolate cache data
- Configured in config/database.php and config/cache.php
- Used for session storage, temporary data, and performance optimization

The caching strategy improves application performance by reducing database load for frequently accessed data such as configuration settings, user permissions, and report data.

```mermaid
erDiagram
MYSQL_DATABASE {
string host
string port
string database
string username
string password
string charset
}
REDIS_CACHE {
string host
string port
string database
string password
string prefix
}
APP_SERVER ||--o{ MYSQL_DATABASE : "uses"
APP_SERVER ||--o{ REDIS_CACHE : "caches"
MYSQL_DATABASE ||--o{ ELOQUENT_MODELS : "stores"
REDIS_CACHE ||--o{ CACHE_STORE : "contains"
REDIS_CACHE ||--o{ SESSIONS : "stores"
classDiagram
class DatabaseConfig {
+string default
+array connections
+array redis
}
class CacheConfig {
+string default
+array stores
+string prefix
}
DatabaseConfig --> CacheConfig : "references"
```

**Diagram sources**
- [config/database.php](file://config/database.php#L1-L173)
- [config/cache.php](file://config/cache.php#L1-L111)
- [database/migrations](file://database/migrations)
- [app/Models](file://app/Models)

**Section sources**
- [config/database.php](file://config/database.php)
- [config/cache.php](file://config/cache.php)

## Third-Party Dependencies

ERPGo SaaS integrates numerous third-party packages to extend functionality and provide specialized services. These dependencies are managed through Composer for PHP packages and npm for JavaScript libraries.

### Critical PHP Dependencies
- **spatie/laravel-permission**: Implements Role-Based Access Control (RBAC) system with permissions and roles management
- **maatwebsite/excel**: Provides data export functionality to Excel and CSV formats for reports and data migration
- **laravel/sanctum**: Handles API authentication for the application's RESTful endpoints
- **doctrine/dbal**: Database abstraction layer for advanced database operations
- **guzzlehttp/guzzle**: HTTP client for external API communications

### Payment Gateway SDKs
The application supports multiple payment gateways through dedicated SDKs:
- **stripe/stripe-php**: Stripe payment processing
- **srmklive/paypal**: PayPal integration
- **midtrans/midtrans-php**: Midtrans payment gateway
- **mollie/mollie-api-php**: Mollie payments
- **anandsiddharth/laravel-paytm-wallet**: Paytm integration
- **lahirulhr/laravel-payhere**: PayHere payment gateway
- **yoomoney/yookassa-sdk-php**: YooKassa payments
- Custom implementations for Coingate, Xendit, and Easebuzz in app/Coingate, app/Xendit, and app/Libraries/Easebuzz directories

### Other Notable Dependencies
- **nwidart/laravel-modules**: Enables modular architecture with separate modules like LandingPage
- **munafio/chatify**: Real-time messaging functionality
- **orhanerday/open-ai**: OpenAI API integration for AI features
- **spatie/laravel-google-calendar**: Google Calendar integration
- **milon/barcode**: Barcode generation capabilities

```mermaid
flowchart TD
A["Composer Dependencies"] --> B["spatie/laravel-permission"]
A --> C["maatwebsite/excel"]
A --> D["laravel/sanctum"]
A --> E["doctrine/dbal"]
A --> F["guzzlehttp/guzzle"]
G["Payment Gateways"] --> H["stripe/stripe-php"]
G --> I["srmklive/paypal"]
G --> J["midtrans/midtrans-php"]
G --> K["mollie/mollie-api-php"]
G --> L["anandsiddharth/laravel-paytm-wallet"]
G --> M["lahirulhr/laravel-payhere"]
G --> N["yoomoney/yookassa-sdk-php"]
O["Other Dependencies"] --> P["nwidart/laravel-modules"]
O --> Q["munafio/chatify"]
O --> R["orhanerday/open-ai"]
O --> S["spatie/laravel-google-calendar"]
O --> T["milon/barcode"]
U["Application"] --> A
U --> G
U --> O
V["Custom Payment Implementations"] --> W["app/Coingate/Coingate.php"]
V --> X["app/Xendit/Xendit.php"]
V --> Y["app/Libraries/Easebuzz/Easebuzz.php"]
U --> V
```

**Diagram sources**
- [composer.json](file://composer.json#L1-L105)
- [app/Coingate/Coingate.php](file://app/Coingate/Coingate.php)
- [app/Xendit/Xendit.php](file://app/Xendit/Xendit.php)
- [app/Libraries/Easebuzz/Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php)
- [app/Exports/InvoiceExport.php](file://app/Exports/InvoiceExport.php)
- [app/Imports/CustomerImport.php](file://app/Imports/CustomerImport.php)

**Section sources**
- [composer.json](file://composer.json)
- [app/Coingate/Coingate.php](file://app/Coingate/Coingate.php)
- [app/Xendit/Xendit.php](file://app/Xendit/Xendit.php)
- [app/Libraries/Easebuzz/Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php)

## Service Container & Application Services

The Laravel service container is central to ERPGo SaaS's architecture, providing dependency injection and service management. Service providers bootstrap application components and register bindings in the container.

Key service providers include:
- **AppServiceProvider**: Registers application-wide services and configurations
- **AuthServiceProvider**: Manages authentication and authorization policies
- **EventServiceProvider**: Registers event listeners for application events
- **RouteServiceProvider**: Configures routing and URL generation
- **BroadcastServiceProvider**: Sets up broadcasting for real-time features

The service container enables the application to manage class dependencies and perform dependency injection automatically. This promotes loose coupling and makes the code more testable and maintainable.

Middleware registered in RouteServiceProvider handles cross-cutting concerns like authentication, rate limiting, and request validation. The rate limiter is configured to allow 60 API requests per minute per user or IP address.

```mermaid
classDiagram
class ServiceContainer {
+array bindings
+array instances
+resolve()
+make()
+bind()
+singleton()
}
class ServiceProvider {
+void register()
+void boot()
}
class RouteServiceProvider : ServiceProvider {
+string HOME
+string EMPHOME
+void boot()
+void configureRateLimiting()
}
class AppServiceProvider : ServiceProvider {
+void register()
+void boot()
}
class AuthServiceProvider : ServiceProvider {
+array policies
+void boot()
}
class EventServiceProvider : ServiceProvider {
+array listen
+void boot()
+bool shouldDiscoverEvents()
}
class BroadcastServiceProvider : ServiceProvider {
+void boot()
}
ServiceContainer <|-- ServiceProvider : "managed by"
ServiceProvider <|-- RouteServiceProvider
ServiceProvider <|-- AppServiceProvider
ServiceProvider <|-- AuthServiceProvider
ServiceProvider <|-- EventServiceProvider
ServiceProvider <|-- BroadcastServiceProvider
class Middleware {
+handle()
}
RouteServiceProvider --> Middleware : "registers"
Middleware --> ServiceContainer : "uses"
```

**Diagram sources**
- [app/Providers/AppServiceProvider.php](file://app/Providers/AppServiceProvider.php#L1-L27)
- [app/Providers/AuthServiceProvider.php](file://app/Providers/AuthServiceProvider.php#L1-L30)
- [app/Providers/EventServiceProvider.php](file://app/Providers/EventServiceProvider.php#L1-L47)
- [app/Providers/RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php#L1-L65)
- [app/Providers/BroadcastServiceProvider.php](file://app/Providers/BroadcastServiceProvider.php#L1-L21)

**Section sources**
- [app/Providers/AppServiceProvider.php](file://app/Providers/AppServiceProvider.php)
- [app/Providers/AuthServiceProvider.php](file://app/Providers/AuthServiceProvider.php)
- [app/Providers/EventServiceProvider.php](file://app/Providers/EventServiceProvider.php)
- [app/Providers/RouteServiceProvider.php](file://app/Providers/RouteServiceProvider.php)
- [app/Providers/BroadcastServiceProvider.php](file://app/Providers/BroadcastServiceProvider.php)

## Conclusion
ERPGo SaaS leverages a comprehensive technology stack built on Laravel 11.9, providing a solid foundation for a feature-rich business management platform. The architecture combines modern PHP development practices with robust frontend tooling and strategic third-party integrations. The MVC pattern ensures clean separation of concerns, while the service container enables flexible and testable code. With MySQL for data persistence, Redis for caching, Vite for asset management, and numerous payment gateway integrations, the application is well-equipped to handle the complex requirements of a SaaS ERP solution. This technology stack supports scalability, maintainability, and extensibility, making ERPGo SaaS a powerful platform for business operations management.