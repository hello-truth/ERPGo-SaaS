# Module System

<cite>
**Referenced Files in This Document**   
- [module.json](file://Modules/LandingPage/module.json)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [RouteServiceProvider.php](file://Modules/LandingPage/Providers/RouteServiceProvider.php)
- [web.php](file://Modules/LandingPage/Routes/web.php)
- [LandingPageController.php](file://Modules/LandingPage/Http/Controllers/LandingPageController.php)
- [LandingPageSetting.php](file://Modules/LandingPage/Entities/LandingPageSetting.php)
- [AddMenuProvider.php](file://Modules/LandingPage/Providers/AddMenuProvider.php)
- [config.php](file://Modules/LandingPage/Config/config.php)
- [composer.json](file://Modules/LandingPage/composer.json)
- [package.json](file://Modules/LandingPage/package.json)
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [app.js](file://Modules/LandingPage/Resources/assets/js/app.js)
- [app.scss](file://Modules/LandingPage/Resources/assets/sass/app.scss)
- [modules.php](file://config/modules.php)
- [index.blade.php](file://Modules/LandingPage/Resources/views/index.blade.php)
- [2023_06_05_043450_create_landing_page_settings_table.php](file://Modules/LandingPage/Database/Migrations/2023_06_05_043450_create_landing_page_settings_table.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Module Structure Overview](#module-structure-overview)
3. [Module Configuration with module.json](#module-configuration-with-modulejson)
4. [Service Provider Integration](#service-provider-integration)
5. [Routing System](#routing-system)
6. [Asset Management with Vite](#asset-management-with-vite)
7. [Module Lifecycle and Registration](#module-lifecycle-and-registration)
8. [Creating a New Module](#creating-a-new-module)
9. [Best Practices for Module Development](#best-practices-for-module-development)

## Introduction
The ERPGo SaaS platform implements a modular architecture using the `nwidart/laravel-modules` package, enabling the development of independent, reusable components. This modular system allows for the encapsulation of functionality into self-contained units, each with its own MVC structure, routes, assets, and configuration. The LandingPage module serves as a comprehensive example of this architecture, demonstrating how modules can be structured, configured, and integrated into the main application. This documentation details the implementation of the module system, focusing on configuration, service provider integration, routing, asset management, and best practices for developing reusable modules that can be shared across installations.

## Module Structure Overview
The module system in ERPGo SaaS follows a standardized directory structure that encapsulates all components of a module within its own namespace. Each module contains its own MVC components, configuration files, database migrations, seeders, language files, and assets. The LandingPage module exemplifies this structure with dedicated directories for controllers, entities (models), views, routes, and service providers. This self-contained approach enables modules to be developed, tested, and deployed independently while maintaining clear boundaries and dependencies. The modular architecture promotes code reusability and maintainability by isolating functionality into discrete units that can be easily enabled or disabled without affecting the core application.

```mermaid
graph TD
A[LandingPage Module] --> B[Config]
A --> C[Database]
A --> D[Entities]
A --> E[Http\Controllers]
A --> F[Providers]
A --> G[Resources]
A --> H[Routes]
A --> I[composer.json]
A --> J[module.json]
A --> K[package.json]
A --> L[vite.config.js]
C --> M[Migrations]
C --> N[Seeders]
G --> O[assets]
G --> P[views]
O --> Q[css]
O --> R[js]
O --> S[sass]
P --> T[landingpage]
P --> U[layouts]
P --> V[menu]
```

**Diagram sources**
- [module.json](file://Modules/LandingPage/module.json)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)

**Section sources**
- [module.json](file://Modules/LandingPage/module.json)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)

## Module Configuration with module.json
The `module.json` file serves as the primary configuration file for each module, defining essential metadata and registration information. This JSON configuration specifies the module's name, alias, description, priority, and service providers that should be registered when the module is loaded. The LandingPage module's configuration demonstrates how service providers are declared in the providers array, ensuring proper initialization during the application boot process. The file also supports keywords and files properties for additional metadata and asset registration. This configuration file is crucial for the module system to recognize, load, and integrate the module into the application, acting as the module's manifest and registration blueprint.

**Section sources**
- [module.json](file://Modules/LandingPage/module.json)

## Service Provider Integration
Service providers play a critical role in integrating modules with the Laravel application. The LandingPage module implements two service providers: `LandingPageServiceProvider` and `AddMenuProvider`. The primary service provider extends Laravel's `ServiceProvider` class and handles the registration of translations, configurations, views, and database migrations. It follows the standard Laravel service provider pattern with boot and register methods, where the boot method loads migrations and registers various components, while the register method initializes the RouteServiceProvider. The `AddMenuProvider` demonstrates a specialized use case, injecting module-specific menu items into views through view composers, showcasing how modules can extend the application's UI without modifying core files.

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
+getPublishableViewPaths() array
}
class AddMenuProvider {
+boot() void
+register() void
+provides() array
}
class RouteServiceProvider {
+string $moduleNamespace
+boot() void
+map() void
+mapWebRoutes() void
+mapApiRoutes() void
}
LandingPageServiceProvider --> RouteServiceProvider : "registers"
LandingPageServiceProvider --> AddMenuProvider : "registers"
AddMenuProvider --> "view composer" : "injects menu"
```

**Diagram sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [AddMenuProvider.php](file://Modules/LandingPage/Providers/AddMenuProvider.php)
- [RouteServiceProvider.php](file://Modules/LandingPage/Providers/RouteServiceProvider.php)

**Section sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [AddMenuProvider.php](file://Modules/LandingPage/Providers/AddMenuProvider.php)

## Routing System
The module routing system is implemented through the `RouteServiceProvider`, which maps web and API routes defined in the module's Routes directory. This service provider configures middleware groups and namespaces for route handling, ensuring proper isolation and integration with the main application's routing system. The LandingPage module defines its routes in `web.php`, including resource routes for various controllers and specific endpoints for custom functionality. The RouteServiceProvider uses Laravel's Route facade to group routes with appropriate middleware (web or api) and maps them to the module's controller namespace. This approach maintains clean separation while allowing modules to define complex routing patterns that integrate seamlessly with the application's URL structure and authentication requirements.

```mermaid
flowchart TD
A[RouteServiceProvider] --> B[mapWebRoutes]
A --> C[mapApiRoutes]
B --> D[Apply 'web' middleware]
B --> E[Set controller namespace]
B --> F[Load Routes/web.php]
C --> G[Apply 'api' middleware]
C --> H[Set controller namespace]
C --> I[Load Routes/api.php]
F --> J[Define module-specific routes]
J --> K[Resource routes]
J --> L[Custom endpoints]
K --> M[CRUD operations]
L --> N[Form submissions]
L --> O[Data retrieval]
```

**Diagram sources**
- [RouteServiceProvider.php](file://Modules/LandingPage/Providers/RouteServiceProvider.php)
- [web.php](file://Modules/LandingPage/Routes/web.php)

**Section sources**
- [RouteServiceProvider.php](file://Modules/LandingPage/Providers/RouteServiceProvider.php)
- [web.php](file://Modules/LandingPage/Routes/web.php)

## Asset Management with Vite
The module system integrates Vite for efficient asset compilation and management, allowing each module to maintain its own JavaScript and CSS resources. The LandingPage module includes a `vite.config.js` file that configures the build process, specifying input files, output directory, and Laravel Vite plugin settings. This configuration enables the module to compile its assets independently, with the output directed to a module-specific build directory in the public path. The package.json file defines development dependencies and scripts for running Vite in development and production modes. This approach ensures that module assets are properly versioned, minified, and accessible through the application, while maintaining isolation from other modules' assets and the core application's resource pipeline.

```mermaid
flowchart LR
A[package.json] --> B[Vite Scripts]
C[vite.config.js] --> D[Vite Configuration]
D --> E[Input Files]
D --> F[Output Directory]
D --> G[Laravel Plugin]
E --> H[app.js]
E --> I[app.scss]
F --> J[public/build-landingpage]
G --> K[Asset Compilation]
K --> L[JavaScript Bundling]
K --> M[CSS Processing]
K --> N[Hot Module Replacement]
B --> O[dev: Vite development server]
B --> P[build: Production build]
```

**Diagram sources**
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [package.json](file://Modules/LandingPage/package.json)
- [app.js](file://Modules/LandingPage/Resources/assets/js/app.js)
- [app.scss](file://Modules/LandingPage/Resources/assets/sass/app.scss)

**Section sources**
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [package.json](file://Modules/LandingPage/package.json)

## Module Lifecycle and Registration
The module lifecycle is managed through the nwidart/laravel-modules package, which handles module registration, activation, and dependency management. Modules are registered in the application's service provider list through the module.json configuration, and their service providers are automatically loaded during the application boot process. The system uses a file-based activator to track module status in the modules_statuses.json file, allowing modules to be enabled or disabled without code changes. The LandingPage module demonstrates proper lifecycle management by implementing standard service provider methods and following Laravel's service container patterns. This ensures that modules are properly initialized, configured, and integrated with the application, while maintaining clean separation and avoiding conflicts with other modules or the core system.

**Section sources**
- [module.json](file://Modules/LandingPage/module.json)
- [modules_statuses.json](file://modules_statuses.json)
- [modules.php](file://config/modules.php)

## Creating a New Module
Creating a new module in ERPGo SaaS follows a standardized process that ensures consistency and proper integration. Developers can use Artisan commands provided by the nwidart/laravel-modules package to generate a new module with the required directory structure and configuration files. The process involves defining the module.json configuration with appropriate metadata and service providers, implementing the primary service provider to register components, creating controllers and models for business logic, defining routes for web and API endpoints, and setting up views for user interface components. The module should include proper asset configuration with Vite for JavaScript and CSS compilation, and database migrations for any required schema changes. Following the LandingPage module as a template ensures that new modules adhere to the established patterns and can be seamlessly integrated into the application.

**Section sources**
- [module.json](file://Modules/LandingPage/module.json)
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [RouteServiceProvider.php](file://Modules/LandingPage/Providers/RouteServiceProvider.php)

## Best Practices for Module Development
Developing reusable modules for ERPGo SaaS requires adherence to several best practices to ensure maintainability, compatibility, and security. Modules should maintain high cohesion and low coupling by encapsulating all related functionality within their directory structure while minimizing dependencies on other modules. Proper service provider implementation is essential for clean integration with the application's service container. Modules should follow Laravel's coding standards and security practices, including proper input validation, authorization checks, and protection against common vulnerabilities. Asset management should leverage Vite for efficient compilation and versioning. Configuration should be externalized and easily customizable, while database migrations should be idempotent and properly versioned. Documentation and clear configuration through module.json enable modules to be easily shared and deployed across different installations.

**Section sources**
- [LandingPageServiceProvider.php](file://Modules/LandingPage/Providers/LandingPageServiceProvider.php)
- [module.json](file://Modules/LandingPage/module.json)
- [vite.config.js](file://Modules/LandingPage/vite.config.js)
- [config.php](file://Modules/LandingPage/Config/config.php)