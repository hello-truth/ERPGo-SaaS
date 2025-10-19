# Update Procedures

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [package.json](file://package.json)
- [phpunit.xml](file://phpunit.xml)
- [database/migrations](file://database/migrations)
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php)
- [database/seeders/PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php)
- [database/seeders/UsersTableSeeder.php](file://database/seeders/UsersTableSeeder.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Dependency Management](#dependency-management)
3. [Database Migration Strategy](#database-migration-strategy)
4. [Data Seeding Process](#data-seeding-process)
5. [Testing Methodology](#testing-methodology)
6. [Update Execution Procedure](#update-execution-procedure)
7. [Version Compatibility and Upgrade Paths](#version-compatibility-and-upgrade-paths)
8. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
9. [Best Practices for Staging and Production](#best-practices-for-staging-and-production)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on the update procedures for ERPGo SaaS, a Laravel-based ERP platform. The update process encompasses dependency management, database schema evolution, reference data updates, and rigorous testing protocols. The system follows Laravel's standard practices for updates while incorporating module-specific considerations for the LandingPage module and other components. Understanding these procedures is critical for maintaining system stability, data integrity, and feature consistency across environments.

## Dependency Management

### PHP Dependencies via composer.json
ERPGo SaaS manages PHP dependencies through Composer, with the primary configuration located in composer.json. The file specifies PHP version 8.2 as the minimum requirement and includes a comprehensive set of packages for various functionalities including payment processing (Paytm, PayPal, Stripe), communication (Twilio), file storage (AWS S3), and reporting (Maatwebsite Excel). The dependency management strategy separates production dependencies from development tools, with PHPUnit, Laravel Pint, and Sail included only in the development environment. The autoload configuration follows PSR-4 standards, mapping namespaces to directories including App, Database, Modules, and custom libraries like Easebuzz.

**Section sources**
- [composer.json](file://composer.json#L0-L105)

### JavaScript Dependencies via package.json
JavaScript dependencies are managed through npm using package.json, which configures Vite as the build tool for asset compilation. The configuration is minimal, including only essential development dependencies: Axios for HTTP requests, Laravel Vite Plugin for integration with Laravel, and Vite itself for development server and build operations. This streamlined approach ensures fast asset compilation and efficient production builds while maintaining compatibility with Laravel's asset pipeline.

**Section sources**
- [package.json](file://package.json#L0-L13)

## Database Migration Strategy

### Laravel Migration System Implementation
The ERPGo SaaS application utilizes Laravel's migration system for database schema management, with migrations stored in database/migrations. The system contains over 200 migration files that chronologically track database schema changes from initial setup to recent updates. Each migration follows Laravel conventions with up() and down() methods for applying and rolling back changes. The migrations cover all aspects of the ERP system including user management, financial transactions, HR modules, CRM functionality, and project management features.

Key migration patterns include:
- Adding new columns to existing tables (e.g., adding phone_id to form_field_responses)
- Creating new tables for additional features (e.g., referral_settings, transaction_orders)
- Modifying existing table structures (e.g., adding is_disable flags to users and plans)
- Establishing relationships through foreign keys and indexes

The migration system ensures database schema consistency across environments and provides a reliable mechanism for version-controlled database changes.

```mermaid
flowchart TD
Start["Migration Process Initiation"] --> CheckStatus["Verify Current Schema State"]
CheckStatus --> Backup["Create Database Backup"]
Backup --> Maintenance["Enable Maintenance Mode"]
Maintenance --> Execute["Run php artisan migrate"]
Execute --> Seed["Execute Database Seeding if Required"]
Seed --> Verify["Verify Migration Success"]
Verify --> Cleanup["Disable Maintenance Mode"]
Cleanup --> End["Update Complete"]
style Start fill:#4CAF50,stroke:#388E3C
style End fill:#4CAF50,stroke:#388E3C
```

**Diagram sources**
- [database/migrations](file://database/migrations)
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php#L0-L33)

**Section sources**
- [database/migrations](file://database/migrations)
- [database/migrations/2014_10_12_000000_create_users_table.php](file://database/migrations/2014_10_12_000000_create_users_table.php#L0-L52)
- [database/migrations/2019_09_22_192348_create_messages_table.php](file://database/migrations/2019_09_22_192348_create_messages_table.php#L0-L39)

## Data Seeding Process

### Reference Data Updates through Seeders
The database/seeders directory contains the seeding infrastructure for populating reference data during updates. The primary DatabaseSeeder orchestrates the seeding process, calling specialized seeders for different data categories. The seeding strategy differentiates between initial installation and subsequent updates through the presence of a storage/installed file marker.

The seeding process follows this hierarchy:
1. NotificationSeeder: Initializes notification templates and configurations
2. Module migrations and seeding: Applies migrations and seeds data for the LandingPage module
3. Conditional seeding: Only executes PlansTableSeeder, UsersTableSeeder, and AiTemplateSeeder during initial installation
4. Language initialization: Calls Utility::languagecreate() for existing installations

The PlansTableSeeder demonstrates reference data population by creating a default "Free Plan" with predefined limits for users, customers, vendors, and storage, along with feature flags for CRM, HRM, accounting, project management, POS, and ChatGPT integration.

**Section sources**
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php#L0-L33)
- [database/seeders/PlansTableSeeder.php](file://database/seeders/PlansTableSeeder.php#L0-L36)
- [database/seeders/UsersTableSeeder.php](file://database/seeders/UsersTableSeeder.php#L0-L799)

## Testing Methodology

### PHPUnit Configuration and Test Strategy
The testing framework is configured through phpunit.xml, which sets up the test environment with specific configurations for database, cache, session, and queue systems. The configuration ensures tests run in isolation without affecting production data by using array-based storage for cache, session, and queues during testing.

Key testing environment settings include:
- APP_ENV set to "testing"
- BCrypt hash rounds reduced to 4 for faster password hashing
- MAIL_MAILER set to "array" to prevent actual email sending
- QUEUE_CONNECTION set to "sync" for immediate job processing
- SESSION_DRIVER set to "array" for in-memory session storage

The test suite is organized into two main categories: Unit tests (in tests/Unit) for testing individual components and Feature tests (in tests/Feature) for testing application features and integration points. The source code coverage includes the entire app directory, ensuring comprehensive test coverage.

**Section sources**
- [phpunit.xml](file://phpunit.xml#L0-L33)

## Update Execution Procedure

### Step-by-Step Update Instructions
Executing updates for ERPGo SaaS requires a systematic approach to ensure data integrity and service availability:

1. **Preparation Phase**
   - Create complete database backup
   - Backup all custom configuration files
   - Document current version and environment state

2. **Maintenance Mode Activation**
   - Execute `php artisan down` to enable maintenance mode
   - Verify maintenance page is accessible to users

3. **Update Process**
   - Pull latest code from repository
   - Run `composer install` to update PHP dependencies
   - Run `npm install && npm run build` to update JavaScript assets
   - Execute `php artisan migrate` to apply database migrations
   - Run `php artisan db:seed` if required for data updates

4. **Post-Update Verification**
   - Test critical functionality in staging environment
   - Verify database schema matches expected state
   - Confirm all services are operational

5. **Completion**
   - Execute `php artisan up` to disable maintenance mode
   - Monitor application logs for errors
   - Notify users of update completion

### Rollback Procedures
In case of update failure, follow these rollback steps:
1. Restore database from backup
2. Revert codebase to previous version
3. Clear application cache (`php artisan cache:clear`)
4. Restart queue workers if applicable
5. Verify system functionality

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)
- [phpunit.xml](file://phpunit.xml#L0-L33)
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php#L0-L33)

## Version Compatibility and Upgrade Paths

### Compatibility Matrix
ERPGo SaaS maintains compatibility with specific technology versions:
- PHP: 8.2+
- Laravel: 11.9+
- Node.js: Compatible with Vite 5.0+
- Database: MySQL 5.7+ or equivalent

The application follows semantic versioning principles, where major versions may include breaking changes, minor versions add functionality without breaking changes, and patch versions address bugs and security issues.

### Upgrade Path Considerations
When planning upgrades, consider the following:
- Major version upgrades require thorough testing due to potential breaking changes
- Module updates (like LandingPage) may have independent versioning
- Third-party package updates should be evaluated for compatibility
- Database schema changes may require data migration scripts
- Configuration file formats may evolve between versions

The modular architecture allows for incremental updates, where specific modules can be updated independently when possible.

## Common Issues and Troubleshooting

### Migration Conflicts
Migration conflicts typically occur when:
- Multiple developers create migrations with the same timestamp
- Migration files are modified after deployment
- Database schema diverges from migration history

Resolution strategies include:
- Using `php artisan migrate:status` to diagnose migration state
- Creating new migrations to fix schema issues rather than modifying existing ones
- Using `php artisan migrate:rollback` to revert problematic migrations

### Dependency Resolution Problems
Common dependency issues include:
- PHP version incompatibility
- Conflicting package requirements
- Missing extension requirements

Troubleshooting steps:
- Verify PHP version matches composer.json requirements
- Run `composer update` with `--with-all-dependencies` flag
- Check for required PHP extensions in composer.json

### Breaking Changes
Potential breaking changes to monitor:
- API endpoint modifications
- Database column type or constraint changes
- Removed or renamed configuration options
- Changed environment variable requirements

## Best Practices for Staging and Production

### Staging Environment Testing
Before production deployment:
1. Replicate production environment as closely as possible
2. Test all critical business workflows
3. Verify data migration integrity
4. Conduct performance testing
5. Validate security controls

### Production Deployment Checklist
- Schedule updates during low-traffic periods
- Ensure complete backups are verified
- Have rollback plan ready
- Monitor application after deployment
- Communicate downtime to users

## Conclusion
The update procedures for ERPGo SaaS provide a robust framework for maintaining and evolving the application. By following the documented processes for dependency management, database migrations, data seeding, and testing, administrators can ensure smooth updates with minimal risk. The combination of Laravel's built-in tools and custom seeding logic enables reliable version control for both code and database schema. Adhering to best practices for staging testing and production deployment ensures system stability and data integrity throughout the update lifecycle.