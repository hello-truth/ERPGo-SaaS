# Code Structure

<cite>
**Referenced Files in This Document**   
- [app\Http\Controllers\DashboardController_bkp.php](file://app\Http\Controllers\DashboardController_bkp.php)
- [app\Models\User.php](file://app\Models\User.php)
- [app\Providers\AppServiceProvider.php](file://app\Providers\AppServiceProvider.php)
- [Modules\LandingPage\Http\Controllers\HomeController.php](file://Modules\LandingPage\Http\Controllers\HomeController.php)
- [Modules\LandingPage\Entities\LandingPageSetting.php](file://Modules\LandingPage\Entities\LandingPageSetting.php)
- [Modules\LandingPage\Resources\views\index.blade.php](file://Modules\LandingPage\Resources\views\index.blade.php)
- [Modules\LandingPage\Providers\LandingPageServiceProvider.php](file://Modules\LandingPage\Providers\LandingPageServiceProvider.php)
- [config\modules.php](file://config\modules.php)
- [Modules\LandingPage\module.json](file://Modules\LandingPage\module.json)
</cite>

## Table of Contents
1. [MVC Architecture](#mvc-architecture)
2. [Service-Oriented Design Pattern](#service-oriented-design-pattern)
3. [Modular Monolith Architecture](#modular-monolith-architecture)
4. [Directory Organization and Naming Conventions](#directory-organization-and-naming-conventions)
5. [Creating New Modules, Controllers, and Views](#creating-new-modules-controllers-and-views)
6. [Common Issues and Best Practices](#common-issues-and-best-practices)

## MVC Architecture

The ERPGo SaaS application follows the Model-View-Controller (MVC) architectural pattern, which separates the application into three interconnected components. This separation helps manage complexity in large applications and promotes organized code development.

### Controllers

Controllers in ERPGo SaaS handle incoming HTTP requests, process user input, interact with models, and return appropriate responses. The main application controllers are located in the `app/Http/Controllers` directory, with each controller responsible for a specific domain or feature set.

For example, the `DashboardController.php` serves as the central controller for various dashboard views in the application. It contains methods like `account_dashboard_index()`, `project_dashboard_index()`, `hrm_dashboard_index()`, and `crm_dashboard_index()` that handle different dashboard types based on user permissions and roles. Each method retrieves relevant data from models, processes it as needed, and passes it to the appropriate view.

```mermaid
classDiagram
class DashboardController {
+account_dashboard_index()
+project_dashboard_index()
+hrm_dashboard_index()
+crm_dashboard_index()
+pos_dashboard_index()
+clientView()
}
class HomeController {
+index()
+store()
}
DashboardController --> User : "uses"
DashboardController --> Utility : "uses"
HomeController --> LandingPageSetting : "uses"
```

**Diagram sources**
- [app\Http\Controllers\DashboardController_bkp.php](file://app\Http\Controllers\DashboardController_bkp.php)
- [Modules\LandingPage\Http\Controllers\HomeController.php](file://Modules\LandingPage\Http\Controllers\HomeController.php)

**Section sources**
- [app\Http\Controllers\DashboardController_bkp.php](file://app\Http\Controllers\DashboardController_bkp.php)

### Models

Models represent the data layer of the application and are responsible for managing data, business logic, and database interactions. In ERPGo SaaS, models are located in the `app/Models` directory and extend Laravel's Eloquent Model class.

The `User.php` model is a central entity in the application, representing users with various roles such as super admin, company, client, and employee. It includes relationships with other models through Eloquent relationships and contains business logic methods for handling user-specific operations like plan assignment, currency formatting, and date formatting.

```mermaid
classDiagram
class User {
+getProfileAttribute()
+creatorId()
+ownerId()
+currentLanguage()
+priceFormat()
+currencySymbol()
+dateFormat()
+timeFormat()
+DateTimeFormat()
+getPlan()
+assignPlan()
+countUsers()
+countCompany()
+countPaidCompany()
+todayIncome()
+todayExpense()
+incomeCurrentMonth()
+expenseCurrentMonth()
+getincExpBarChartData()
+getIncExpLineChartDate()
}
User --> Plan : "hasOne"
User --> Customer : "hasMany"
User --> Vender : "hasMany"
User --> Order : "hasMany"
```

**Diagram sources**
- [app\Models\User.php](file://app\Models\User.php)

**Section sources**
- [app\Models\User.php](file://app\Models\User.php)

### Views

Views in ERPGo SaaS are responsible for presenting data to users and are implemented using Laravel Blade templates. The views are organized in the `resources/views` directory, with subdirectories corresponding to different features or modules.

The application follows a consistent naming convention where view files are named according to their purpose and are organized in directories that mirror the controller structure. For example, dashboard-related views are located in `resources/views/dashboard/` and include templates like `account-dashboard.blade.php`, `project-dashboard.blade.php`, and `crm-dashboard.blade.php`.

The modular architecture also includes views within individual modules, such as the LandingPage module which contains its views in `Modules/LandingPage/Resources/views/`. This separation allows for independent development and maintenance of module-specific UI components.

**Section sources**
- [resources/views](file://resources/views)
- [Modules\LandingPage\Resources\views\index.blade.php](file://Modules\LandingPage\Resources\views\index.blade.php)

## Service-Oriented Design Pattern

ERPGo SaaS implements a service-oriented design pattern through utility classes and service providers that encapsulate reusable functionality and application bootstrapping logic.

### Utility Classes

The `Utility.php` model serves as a central utility class that provides various helper methods used throughout the application. This class contains static methods for common operations such as:

- Retrieving application settings
- Calculating percentages
- Getting the last seven days for reporting
- Handling file uploads with different storage configurations
- Processing date and time calculations

These utility methods are designed to be stateless and can be called from anywhere in the application, promoting code reuse and reducing duplication.

### Service Providers

Service providers are a fundamental part of Laravel's service container and are used to bootstrap application components. In ERPGo SaaS, service providers are located in the `app/Providers` directory and are responsible for registering bindings, configuring services, and setting up application components.

The `AppServiceProvider.php` is a core service provider that configures the database schema settings for the application. It sets the default string length for MySQL databases to 191 characters, which is necessary when using the utf8mb4 character set with older versions of MySQL.

```mermaid
classDiagram
class AppServiceProvider {
+register()
+boot()
}
class LandingPageServiceProvider {
+boot()
+register()
+registerConfig()
+registerViews()
+registerTranslations()
+getPublishableViewPaths()
}
AppServiceProvider --> Schema : "configures"
LandingPageServiceProvider --> Config : "registers"
LandingPageServiceProvider --> Views : "registers"
LandingPageServiceProvider --> Translations : "registers"
```

**Diagram sources**
- [app\Providers\AppServiceProvider.php](file://app\Providers\AppServiceProvider.php)
- [Modules\LandingPage\Providers\LandingPageServiceProvider.php](file://Modules\LandingPage\Providers\LandingPageServiceProvider.php)

**Section sources**
- [app\Providers\AppServiceProvider.php](file://app\Providers\AppServiceProvider.php)

## Modular Monolith Architecture

ERPGo SaaS employs a modular monolith architecture using the nwidart/laravel-modules package, which allows for organizing the application into discrete, independently manageable modules while maintaining the benefits of a single deployable unit.

### Module Structure

Each module in ERPGo SaaS follows a consistent directory structure that includes:

- **Config**: Module-specific configuration files
- **Database**: Migrations and seeders for module-specific database tables
- **Entities**: Eloquent models specific to the module
- **Http\Controllers**: Controllers that handle module-specific HTTP requests
- **Providers**: Service providers for module bootstrapping
- **Resources**: Views, assets, and other resource files
- **Routes**: Web and API routes specific to the module

The LandingPage module serves as an excellent example of this architecture. It contains controllers for managing landing page content, entities for storing landing page settings, and views for rendering the landing page interface.

### Module Configuration

The nwidart/laravel-modules package is configured through the `config/modules.php` file, which defines global module settings such as:

- The base namespace for modules (`Modules`)
- Paths for module storage and assets
- Configuration for code generation (which types of files to generate)
- Caching settings for improved performance
- Activator configuration for enabling/disabling modules

The `module.json` file in each module directory contains metadata about the module, including its name, alias, description, and service providers. This file is used by the module system to register and bootstrap the module.

```mermaid
graph TD
A[Application] --> B[Module System]
B --> C[LandingPage Module]
B --> D[Other Modules]
C --> E[Config]
C --> F[Database]
C --> G[Entities]
C --> H[Http\Controllers]
C --> I[Providers]
C --> J[Resources]
C --> K[Routes]
L[config/modules.php] --> B
M[module.json] --> C
```

**Diagram sources**
- [config\modules.php](file://config\modules.php)
- [Modules\LandingPage\module.json](file://Modules\LandingPage\module.json)

**Section sources**
- [config\modules.php](file://config\modules.php)
- [Modules\LandingPage\module.json](file://Modules\LandingPage\module.json)

## Directory Organization and Naming Conventions

ERPGo SaaS follows a well-organized directory structure and consistent naming conventions that enhance code readability and maintainability.

### Core Directory Structure

The application follows Laravel's standard directory structure with additional organization for modules:

- **app/**: Contains the core application code including models, controllers, and service providers
- **Modules/**: Contains all module-specific code, with each module in its own subdirectory
- **resources/**: Contains views, language files, and assets
- **routes/**: Contains route definition files for web, API, and other endpoints
- **config/**: Contains configuration files for the application and modules

### Naming Conventions

The application adheres to the following naming conventions:

- **Classes**: Use PascalCase (e.g., `DashboardController`, `LandingPageSetting`)
- **Methods**: Use camelCase (e.g., `account_dashboard_index`, `getincExpBarChartData`)
- **Variables**: Use camelCase for local variables and snake_case for database field names
- **Files**: Match the class name exactly (e.g., `User.php` contains the `User` class)
- **Directories**: Use singular form for most directories (e.g., `Model`, `Controller`) except for `resources` and `config`

Controllers are named with the `Controller` suffix (e.g., `DashboardController.php`), while models are simply named after the entity they represent (e.g., `User.php`). Views follow a pattern of feature-specific directories with descriptive filenames (e.g., `account-dashboard.blade.php`).

**Section sources**
- [app](file://app)
- [Modules](file://Modules)
- [resources](file://resources)
- [routes](file://routes)
- [config](file://config)

## Creating New Modules, Controllers, and Views

Developers can extend ERPGo SaaS by creating new modules, controllers, and views following the established patterns.

### Creating New Modules

To create a new module, developers should:

1. Use the Laravel Modules package commands to generate a new module skeleton
2. Define the module structure with the necessary directories (Config, Database, Entities, Http/Controllers, Providers, Resources, Routes)
3. Create a `module.json` file with the module metadata
4. Register the module's service provider in the `module.json` file
5. Implement module-specific functionality following the MVC pattern

### Creating New Controllers

When creating new controllers, developers should:

1. Place controllers in the appropriate directory (`app/Http/Controllers` for core controllers or `Modules/ModuleName/Http/Controllers` for module-specific controllers)
2. Name the controller file with the `Controller` suffix
3. Extend the base `Controller` class
4. Follow the naming convention for methods (use descriptive names in camelCase)
5. Implement proper authorization checks using Laravel's middleware or policy system

### Creating New Views

When creating new views, developers should:

1. Organize views in feature-specific directories within `resources/views`
2. Use the `.blade.php` extension for Blade templates
3. Follow the naming convention of using hyphens to separate words (e.g., `account-dashboard.blade.php`)
4. Use consistent layout structures and extend base layouts when appropriate
5. Implement proper data binding from controllers to views

**Section sources**
- [app\Http\Controllers](file://app\Http\Controllers)
- [Modules\LandingPage\Http\Controllers](file://Modules\LandingPage\Http\Controllers)
- [resources\views](file://resources\views)

## Common Issues and Best Practices

### Common Issues

Developers extending ERPGo SaaS may encounter several common issues:

1. **Module Registration**: Forgetting to register a new module's service provider in the `module.json` file, which prevents the module from being loaded
2. **Route Conflicts**: Creating routes that conflict with existing routes, especially when using similar URL patterns
3. **Migration Order**: Creating database migrations without proper timestamp ordering, which can cause issues when deploying to production
4. **Asset Compilation**: Issues with asset compilation when adding new CSS or JavaScript files to modules
5. **Permission Handling**: Incorrect implementation of permission checks in controllers, leading to security vulnerabilities

### Best Practices

To maintain code quality and consistency, developers should follow these best practices:

1. **Follow Existing Patterns**: Adhere to the established MVC pattern and directory structure when adding new functionality
2. **Use Service Providers**: Register module-specific services and configurations through service providers rather than in controllers
3. **Implement Proper Error Handling**: Use try-catch blocks and proper exception handling, especially when dealing with file operations or external services
4. **Validate User Input**: Always validate user input in controllers before processing or storing data
5. **Use Constants for Configuration**: Store configuration values in appropriate configuration files rather than hardcoding them in classes
6. **Document Code**: Add clear PHPDoc comments to classes and methods to improve code maintainability
7. **Test Thoroughly**: Create appropriate tests for new functionality, especially for critical business logic
8. **Follow Security Best Practices**: Implement proper authentication and authorization checks, sanitize user input, and protect against common web vulnerabilities

By following these guidelines and understanding the code structure of ERPGo SaaS, developers can effectively extend the application while maintaining code quality and consistency.

**Section sources**
- [app](file://app)
- [Modules](file://Modules)
- [resources](file://resources)
- [config](file://config)