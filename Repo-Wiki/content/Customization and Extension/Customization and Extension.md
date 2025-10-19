# Customization and Extension

<cite>
**Referenced Files in This Document**   
- [config/modules.php](file://config/modules.php)
- [app/Models/CustomField.php](file://app/Models/CustomField.php)
- [app/Models/CustomFieldValue.php](file://app/Models/CustomFieldValue.php)
- [app/Models/Language.php](file://app/Models/Language.php)
- [app/Models/EmailTemplateLang.php](file://app/Models/EmailTemplateLang.php)
- [app/Models/Utility.php](file://app/Models/Utility.php)
- [Modules/LandingPage/module.json](file://Modules/LandingPage/module.json)
- [resources/lang/en.json](file://resources/lang/en.json)
- [resources/lang/es.json](file://resources/lang/es.json)
- [resources/lang/fr.json](file://resources/lang/fr.json)
</cite>

## Table of Contents
1. [Module System](#module-system)
2. [Custom Fields System](#custom-fields-system)
3. [Theme Customization](#theme-customization)
4. [Language System](#language-system)
5. [Utility Class and Configuration Management](#utility-class-and-configuration-management)
6. [Common Customization Scenarios](#common-customization-scenarios)
7. [Best Practices for Upgrades](#best-practices-for-upgrades)

## Module System

ERPGo SaaS implements a modular architecture using the nwidart/laravel-modules package, enabling developers to extend functionality through self-contained modules. The system is configured in `config/modules.php`, which defines the module namespace, paths, and generation settings. Each module follows a standardized structure with dedicated directories for controllers, models, views, and routes, promoting separation of concerns and maintainability.

The module system supports various components including service providers, route providers, and configuration files. Modules can be activated or deactivated through a file-based activator that manages module status in `modules_statuses.json`. This approach allows for dynamic feature toggling without requiring database changes. The configuration enables customization of module generation, including stubs for routes, views, and configuration files, ensuring consistency across modules.

Module discovery is handled through the application's service provider registration, with each module declaring its service providers in its `module.json` manifest file. This manifest contains metadata such as the module name, alias, description, and list of service providers. For example, the LandingPage module defines its service providers including `LandingPageServiceProvider` and `AddMenuProvider`, which handle module-specific functionality and menu integration.

**Section sources**
- [config/modules.php](file://config/modules.php#L1-L267)
- [Modules/LandingPage/module.json](file://Modules/LandingPage/module.json#L1-L12)

## Custom Fields System

The custom fields system in ERPGo SaaS allows users to extend core models with additional attributes without modifying the underlying database schema. This is implemented through two primary models: `CustomField` and `CustomFieldValue`. The `CustomField` model defines the field properties including name, type, and associated module, while `CustomFieldValue` stores the actual values for specific records.

The system supports multiple field types including text, email, number, date, and textarea, as defined in the `CustomField::$fieldTypes` array. Fields can be associated with various modules such as user, customer, vendor, product, invoice, bill, and account. This modular approach enables field reuse across different entities while maintaining data integrity.

The `CustomField` class provides several static methods to manage custom field data. The `saveData` method handles the insertion or update of field values using an upsert pattern with the `ON DUPLICATE KEY UPDATE` SQL clause, ensuring efficient data persistence. The `getData` method retrieves field values for a specific record and module by joining the `custom_field_values` and `custom_fields` tables, while `getShowData` returns additional field metadata for display purposes.

This implementation allows for flexible data extension while maintaining separation between core application data and custom attributes. The system automatically handles data persistence and retrieval, abstracting the complexity of the underlying database operations from the consuming code.

```mermaid
classDiagram
class CustomField {
+string name
+string type
+string module
+int created_by
+array $fieldTypes
+array $modules
+saveData(obj, data) void
+getData(obj, module) Collection
+getShowData(obj, module) Collection
}
class CustomFieldValue {
+int record_id
+int field_id
+string value
+array $fillable
}
CustomField --> CustomFieldValue : "has many"
```

**Diagram sources**
- [app/Models/CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [app/Models/CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

**Section sources**
- [app/Models/CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [app/Models/CustomFieldValue.php](file://app/Models/CustomFieldValue.php#L1-L14)

## Theme Customization

Theme customization in ERPGo SaaS is achieved through CSS overrides and layout modifications. The system supports both light and dark themes, with configuration options for theme background and layout preferences stored in the settings system. The primary theme files are located in the public CSS directory, including `custom.css`, `custom-dark.css`, and `template.css`, which provide the base styling for the application.

The theme system allows for extensive customization through CSS variables and class overrides. Users can modify the color scheme, typography, spacing, and other visual elements by editing the appropriate CSS files. The system supports theme-specific assets, with separate logo files for light and dark themes (`logo-light.png` and `logo-dark.png`) and a favicon configuration.

Layout modifications can be implemented by extending or overriding the blade templates located in the resources/views directory. The application uses a component-based approach with layout files in the `layouts` directory, allowing for consistent UI patterns across pages. Custom modules can also provide their own view files, which are automatically integrated into the application's view hierarchy.

The configuration system exposes several theme-related settings including `cust_theme_bg`, `cust_darklayout`, `color`, and `SITE_RTL`, which control various aspects of the visual presentation. These settings can be modified through the administration interface or programmatically, providing flexibility for both end-users and developers.

**Section sources**
- [public/css/custom.css](file://public/css/custom.css)
- [public/css/custom-dark.css](file://public/css/custom-dark.css)
- [public/css/template.css](file://public/css/template.css)

## Language System

The language system in ERPGo SaaS provides comprehensive multi-language support with translation management capabilities. Language files are stored in the `resources/lang` directory as JSON files, with one file per language (e.g., `en.json`, `es.json`, `fr.json`). This approach simplifies translation management and enables easy addition of new languages.

The `Language` model manages language metadata including code and full name, with a `languageData` method that implements caching for improved performance. Language data is cached for 24 hours using Laravel's cache system, reducing database queries for frequently accessed language information. The system automatically detects the browser language and applies the appropriate translation set.

Translation management is handled through the `Utility` class, which provides the `languages` method to retrieve available languages. This method considers disabled languages from the settings configuration, allowing administrators to control which languages are available in the application. The system supports language switching through the user interface, with translations applied dynamically across all application components.

Email templates also support multi-language content through the `EmailTemplateLang` model, which stores subject and content for different languages. This enables sending localized emails to users based on their language preferences. The translation system integrates with Laravel's built-in localization functions, ensuring consistency with framework standards.

```mermaid
classDiagram
class Language {
+string id
+string code
+string full_name
+languageData(code) Language
}
class EmailTemplateLang {
+int parent_id
+string lang
+string subject
+string content
+array $fillable
}
Language --> EmailTemplateLang : "has many"
```

**Diagram sources**
- [app/Models/Language.php](file://app/Models/Language.php#L1-L28)
- [app/Models/EmailTemplateLang.php](file://app/Models/EmailTemplateLang.php#L1-L15)
- [resources/lang/en.json](file://resources/lang/en.json)
- [resources/lang/es.json](file://resources/lang/es.json)
- [resources/lang/fr.json](file://resources/lang/fr.json)

**Section sources**
- [app/Models/Language.php](file://app/Models/Language.php#L1-L28)
- [app/Models/EmailTemplateLang.php](file://app/Models/EmailTemplateLang.php#L1-L15)
- [resources/lang/en.json](file://resources/lang/en.json)
- [resources/lang/es.json](file://resources/lang/es.json)
- [resources/lang/fr.json](file://resources/lang/fr.json)

## Utility Class and Configuration Management

The `Utility` class serves as the central configuration management system in ERPGo SaaS, handling application settings, currency formatting, date formatting, and various utility functions. This singleton-like class implements caching for frequently accessed data, improving performance by reducing database queries.

The class provides several key methods for configuration management:
- `settings()` and `settingsById()` retrieve application settings from the database, with fallback to default values
- `getSetting()` and `getSettingById()` handle the database queries for settings retrieval
- `getValByName()` retrieves a specific setting value by key
- `setEnvironmentValue()` updates environment variables in the `.env` file

The configuration system stores settings in the database with a key-value structure, allowing for dynamic updates without requiring code changes. Default values are defined in the `settings()` method, covering various aspects of the application including currency, date/time formats, company information, payment gateways, email settings, and feature toggles.

The `Utility` class also provides formatting methods for currency (`priceFormat`, `currencySymbol`), dates (`dateFormat`), and times (`timeFormat`). It includes number formatting with support for different decimal and thousand separators, currency symbol positioning, and spacing options. The class manages various number formats for different document types including invoices, proposals, bills, and purchase orders.

Additionally, the class handles tax calculations, email notification settings, and integration with third-party services like Google Calendar, Twilio, and Pusher. The implementation uses Laravel's service container and facades for dependency injection, ensuring proper integration with the framework's ecosystem.

**Section sources**
- [app/Models/Utility.php](file://app/Models/Utility.php#L1-L799)

## Common Customization Scenarios

### Adding Custom Fields to Leads

To extend the Lead model with custom attributes, developers can create new custom fields through the administration interface or programmatically. The process involves defining a new `CustomField` record with the module set to 'lead', specifying the field name, type, and other properties. Once created, the field values are automatically stored in the `custom_field_values` table when lead data is saved.

The system handles the integration between the Lead model and custom fields transparently, with the `CustomField::saveData()` method called during lead persistence. Custom field values can be retrieved using `CustomField::getData()` or `CustomField::getShowData()`, which return the values mapped to their respective field IDs. The administration interface automatically renders input fields for custom attributes based on their type.

### Creating a New Module

Creating a new module involves using the Laravel module generator commands provided by the nwidart/laravel-modules package. The process begins with generating a new module skeleton using `php artisan module:make ModuleName`, which creates the directory structure and basic files. Developers then customize the generated service provider, add routes in `Routes/web.php` and `Routes/api.php`, create controllers in `Http/Controllers`, and add views in `Resources/views`.

The module's `module.json` file must be updated with appropriate metadata, and service providers should be registered in the `providers` array. Database migrations are added to the `Database/Migrations` directory, and seeders to `Database/Seeders`. The module can be activated by updating `modules_statuses.json` or through the administration interface.

### Translating the Interface

Translating the interface requires adding or updating JSON files in the `resources/lang` directory. Each language has its own JSON file (e.g., `de.json` for German) containing key-value pairs where the key is the original English text and the value is the translation. New translations can be added by including additional key-value pairs in the appropriate language file.

The system automatically detects the user's preferred language through browser settings or user preferences. Translations are applied throughout the application using Laravel's `__()` helper function or the `trans()` function. Email templates can be localized by creating corresponding records in the `email_template_langs` table with the appropriate language code.

**Section sources**
- [app/Models/CustomField.php](file://app/Models/CustomField.php#L1-L77)
- [config/modules.php](file://config/modules.php#L1-L267)
- [resources/lang/en.json](file://resources/lang/en.json)

## Best Practices for Upgrades

When maintaining customizations during upgrades, several best practices should be followed to ensure compatibility and minimize conflicts. Custom modules should be developed in the `Modules` directory rather than modifying core application files, allowing them to be preserved during updates. The module system's activation/deactivation mechanism enables safe testing of upgrades by temporarily disabling custom modules.

Configuration changes should be made through the administration interface or using the `Utility::setEnvironmentValue()` method rather than directly editing the `.env` file, ensuring changes are tracked and can be reapplied if needed. Custom CSS should be added to theme-specific files rather than modifying core CSS files, preventing loss of changes during updates.

Database schema modifications should be implemented as migration files within custom modules rather than altering core migrations. This approach maintains a clear separation between core and custom functionality. When extending models with custom fields, the built-in custom fields system should be used instead of adding columns to core tables, preserving database integrity.

Regular backups of custom modules, configuration settings, and translation files should be performed before upgrades. The upgrade process should include testing custom functionality in a staging environment before applying changes to production. Monitoring logs for deprecation warnings and compatibility issues helps identify potential problems early.

**Section sources**
- [config/modules.php](file://config/modules.php#L1-L267)
- [app/Models/Utility.php](file://app/Models/Utility.php#L1-L799)
- [Modules/LandingPage/module.json](file://Modules/LandingPage/module.json#L1-L12)