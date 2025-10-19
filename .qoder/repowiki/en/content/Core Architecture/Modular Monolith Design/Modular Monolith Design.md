# Modular Monolith Design

<cite>
**Referenced Files in This Document**   
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [module.json](file://Modules/LandingPage/module.json)
- [config.php](file://Modules/LandingPage/Config/config.php)
- [web.php](file://Modules/LandingPage/Routes/web.php)
- [create_landing_page_settings_table.php](file://Modules/LandingPage/Database/Migrations/2023_06_05_043450_create_landing_page_settings_table.php)
- [LandingPageSetting.php](file://Modules/LandingPage/Entities/LandingPageSetting.php)
- [modules.php](file://config/modules.php)
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [package.json](file://Modules/LandingPage/package.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS implements a modular monolith architecture using the nwidart/laravel-modules package to organize functionality into discrete, self-contained modules. This architectural approach enables separation of concerns while maintaining the benefits of a single deployable application. The LandingPage module serves as a concrete example of how modules are structured, registered, and integrated within the system. This documentation details the modular design principles, module structure, registration mechanisms, and communication patterns that enable ERPGo SaaS to scale effectively as a comprehensive business management platform.

## Project Structure
The ERPGo SaaS application follows a modular structure where each functional domain is encapsulated within its own module directory under the Modules root. The nwidart/laravel-modules package provides the infrastructure for this organization, allowing each module to have its own configuration, database migrations, entities, HTTP controllers, service providers, resources, and routes. The core application resides in the app directory, while modules maintain encapsulation through their isolated directory structure. This organization enables independent development and testing of features while sharing access to the core application's models and services.

```mermaid
graph TD
A[ERPGo SaaS Application] --> B[Modules Directory]
A --> C[Core Application]
B --> D[LandingPage Module]
D --> E[Config]
D --> F[Database]
D --> G[Entities]
D --> H[Http\Controllers]
D --> I[Providers]
D --> J[Resources]
D --> K[Routes]
C --> L[app/Models]
C --> M[app/Http/Controllers]
C --> N[config]
C --> O[database/migrations]
```

**Diagram sources**
- [module.json](file://Modules/LandingPage/module.json#L1-L12)
- [modules.php](file://config/modules.php#L1-L268)

**Section sources**
- [module.json](file://Modules/LandingPage/module.json#L1-L12)
- [modules.php](file://config/modules.php#L1-L268)

## Core Components
The modular architecture of ERPGo SaaS is built around several core components that enable the organization and integration of functionality. The nwidart/laravel-modules package serves as the foundation, providing the tools and conventions for creating and managing modules. Each module contains a standardized structure with directories for configuration, database operations, entities, HTTP controllers, service providers, resources, and routes. The LandingPage module exemplifies this structure, demonstrating how a feature domain can be completely self-contained while still integrating seamlessly with the core application.

**Section sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php#L1-L115)
- [module.json](file://Modules/LandingPage/module.json#L1-L12)

## Architecture Overview
The modular monolith architecture of ERPGo SaaS leverages the nwidart/laravel-modules package to create a system where each functional domain is encapsulated within its own module. This design provides the organizational benefits of microservices while maintaining the simplicity and performance advantages of a monolithic application. Modules are registered through service providers and can be enabled or disabled through configuration. The architecture supports both module-specific assets and shared core resources, with Vite managing the compilation and bundling of JavaScript and CSS assets for both the core application and individual modules.

```mermaid
graph TD
A[User Request] --> B[Route Registration]
B --> C[Module Service Provider]
C --> D[Controller Dispatch]
D --> E[Entity/Data Access]
E --> F[Database]
C --> G[View Rendering]
G --> H[Module Assets]
H --> I[Vite Asset Compilation]
C --> J[Configuration Loading]
J --> K[Module Config]
J --> L[Core Config]
C --> M[Migration Loading]
M --> N[Module Migrations]
M --> O[Core Migrations]
```

**Diagram sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php#L1-L115)
- [web.php](file://Modules/LandingPage/Routes/web.php#L1-L97)

## Detailed Component Analysis

### Module Structure and Organization
The LandingPage module demonstrates the standard structure implemented across ERPGo SaaS modules. Each module contains a consistent set of directories that organize functionality according to responsibility. The Config directory contains module-specific configuration settings, Database houses migrations and seeders, Entities defines the module's data models, Http\Controllers contains the request handlers, Providers includes service providers for registration, Resources stores views and assets, and Routes defines the module's endpoints. This standardized structure ensures consistency across modules and makes it easy for developers to navigate and understand any module in the system.

**Section sources**
- [module.json](file://Modules/LandingPage/module.json#L1-L12)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php#L1-L115)

### Module Registration and Service Providers
Module registration in ERPGo SaaS is handled through service providers defined in the module.json configuration file. The LandingPage module specifies two service providers: LandingPageServiceProvider and AddMenuProvider. The LandingPageServiceProvider is responsible for bootstrapping the module by registering translations, configuration, views, and database migrations. It also registers the RouteServiceProvider to handle route loading. During the register phase, the service provider registers the RouteServiceProvider with the application container, ensuring that module routes are properly loaded. This registration mechanism allows modules to hook into the Laravel service container and integrate their functionality with the core application.

```mermaid
classDiagram
class LandingPageServiceProvider {
+string $moduleName
+string $moduleNameLower
+boot() void
+register() void
+registerConfig() void
+registerViews() void
+registerTranslations() void
+provides() array
}
class RouteServiceProvider {
+boot() void
}
LandingPageServiceProvider --> RouteServiceProvider : "registers"
LandingPageServiceProvider --> Config : "registers"
LandingPageServiceProvider --> Views : "registers"
LandingPageServiceProvider --> Translations : "registers"
LandingPageServiceProvider --> Migrations : "loads"
```

**Diagram sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php#L1-L115)
- [module.json](file://Modules/LandingPage/module.json#L1-L12)

### Module-Specific Migrations and Database Operations
The LandingPage module includes database migrations that create tables specific to its functionality. The create_landing_page_settings_table.php migration defines the landing_page_settings table with columns for name and value, enabling key-value storage of landing page configuration. This approach allows the module to store its settings in a flexible manner without requiring a separate table for each configuration option. The migration checks for the existence of the table before creation, preventing errors during repeated execution. Module migrations are automatically loaded by the LandingPageServiceProvider during the boot process, ensuring that module-specific database schema changes are applied when the application starts.

```mermaid
erDiagram
LANDING_PAGE_SETTINGS {
bigserial id PK
string name UK
longtext value
timestamp created_at
timestamp updated_at
}
```

**Diagram sources**
- [create_landing_page_settings_table.php](file://Modules/LandingPage/Database/Migrations/2023_06_05_043450_create_landing_page_settings_table.php#L1-L36)
- [LandingPageSetting.php](file://Modules/LandingPage/Entities/LandingPageSetting.php#L1-L382)

### Module Communication and Data Sharing
Modules in ERPGo SaaS maintain encapsulation while sharing access to core application models and services. The LandingPageSetting entity demonstrates this pattern by extending Laravel's Model class and implementing functionality that interacts with the core Utility model for storage operations. The settings() method retrieves configuration data from the database and merges it with default values, providing a complete configuration array. The static landingPageSetting() method implements a singleton pattern to cache the settings and avoid repeated database queries. This approach allows the module to maintain its own data while leveraging core application services for common functionality like file storage and configuration management.

```mermaid
sequenceDiagram
participant Controller
participant Entity as LandingPageSetting
participant Core as Core Utility
participant Database
Controller->>Entity : settings()
Entity->>Database : get() all settings
Database-->>Entity : Return settings collection
Entity->>Entity : Merge with defaults
Entity-->>Controller : Return complete settings
Controller->>Entity : upload_file(request, ...)
Entity->>Core : getStorageSetting()
Core-->>Entity : Return storage config
Entity->>Entity : Validate file
Entity->>Core : Store file based on config
Core-->>Entity : Return storage path
Entity-->>Controller : Return result
```

**Diagram sources**
- [LandingPageSetting.php](file://Modules/LandingPage/Entities/LandingPageSetting.php#L1-L382)
- [web.php](file://Modules/LandingPage/Routes/web.php#L1-L97)

### Asset Organization and Vite Integration
The LandingPage module organizes its assets through the Resources/assets directory, which contains CSS, JavaScript, fonts, and JSON files specific to the module. The module includes a vite.config.js file and package.json, indicating integration with Vite for asset compilation. This setup allows the module to manage its own frontend dependencies and build process independently of the core application. Module assets are published to the public/modules directory during deployment, where they can be served alongside core application assets. This separation enables modules to have their own styling and JavaScript functionality while still being able to inherit from and extend the core application's design system.

**Section sources**
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [package.json](file://Modules/LandingPage/package.json)
- [app.js](file://Modules/LandingPage/Resources/assets/js/app.js)

## Dependency Analysis
The modular architecture of ERPGo SaaS creates a clear dependency hierarchy where modules depend on the core application but not directly on each other. The LandingPage module depends on Laravel framework components and core application services like the Utility model for storage operations. Module dependencies are declared in the module.json file through the providers array, which specifies the service providers that must be registered. The nwidart/laravel-modules package manages the loading and registration of modules, resolving dependencies through Laravel's service container. This approach ensures that modules can be developed and tested independently while maintaining the ability to integrate with shared application functionality.

```mermaid
graph TD
A[LandingPage Module] --> B[Laravel Framework]
A --> C[Core Application]
A --> D[nwidart/laravel-modules]
C --> E[Laravel Framework]
D --> E
B --> F[PHP]
C --> F
A --> G[Vite]
G --> H[Node.js]
```

**Diagram sources**
- [module.json](file://Modules/LandingPage/module.json#L1-L12)
- [composer.json](file://composer.json)
- [package.json](file://Modules/LandingPage/package.json)

## Performance Considerations
The modular monolith architecture of ERPGo SaaS balances the organizational benefits of modularity with performance considerations of a single application. By keeping modules within a single codebase, the application avoids the network overhead associated with microservices while still providing clear boundaries between functional domains. The use of service providers to register module functionality ensures that only necessary components are loaded, reducing memory usage. The caching mechanism in the LandingPageSetting entity demonstrates a performance optimization pattern where configuration data is loaded once and reused across requests. Asset compilation through Vite enables efficient bundling and minification of module-specific JavaScript and CSS, reducing page load times.

## Troubleshooting Guide
When troubleshooting module-related issues in ERPGo SaaS, verify that the module is properly registered in the modules_statuses.json file and that its service providers are correctly configured in module.json. Check that module migrations have been published and run using the appropriate Artisan commands. For route-related issues, ensure that the RouteServiceProvider is registered in the module's service provider and that routes are defined in the correct web.php or api.php files. When debugging asset loading problems, verify that Vite is properly configured and that module assets are being compiled and published to the correct location. For database issues, confirm that module migrations are being loaded by the service provider and that table names do not conflict with existing tables.

**Section sources**
- [modules_statuses.json](file://modules_statuses.json)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php#L1-L115)
- [web.php](file://Modules/LandingPage/Routes/web.php#L1-L97)

## Conclusion
The modular monolith design of ERPGo SaaS effectively leverages the nwidart/laravel-modules package to create a well-organized, scalable application architecture. By encapsulating functionality within modules like LandingPage, the system achieves separation of concerns while maintaining the performance benefits of a monolithic application. The standardized module structure, service provider registration, and dependency management enable consistent development practices across the codebase. This architecture supports the creation of new modules following the same patterns, allowing the application to grow and evolve while maintaining code quality and developer productivity.