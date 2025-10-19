# Developer Guide

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [phpunit.xml](file://phpunit.xml)
- [vite.config.js](file://vite.config.js)
- [webpack.mix.js](file://webpack.mix.js)
- [app/Http/Controllers/Controller.php](file://app/Http/Controllers/Controller.php)
- [app/Models/Utility.php](file://app/Models/Utility.php)
- [Modules/LandingPage/Resources/assets/js/plugins/tinymce/README.md](file://Modules/LandingPage/Resources/assets/js/plugins/tinymce/README.md)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Code Structure and Architecture](#code-structure-and-architecture)
2. [Contribution Guidelines](#contribution-guidelines)
3. [Testing Strategy](#testing-strategy)
4. [Version Control Practices](#version-control-practices)
5. [Build Tools and Asset Compilation](#build-tools-and-asset-compilation)
6. [Common Development Tasks](#common-development-tasks)
7. [Continuous Integration and Deployment](#continuous-integration-and-deployment)
8. [Quality Assurance Processes](#quality-assurance-processes)

## Code Structure and Architecture

The ERPGo SaaS application follows a modular Laravel-based architecture with MVC (Model-View-Controller) design patterns and service-oriented components. The codebase is organized into distinct modules and core application components that facilitate maintainability and scalability.

The application implements a clear separation of concerns through the MVC pattern:
- **Models**: Located in the `app/Models` directory, these classes represent database entities and business logic. The project contains over 195 model files covering various domains including HRM, CRM, accounting, and project management.
- **Views**: Stored in the `resources/views` directory with a comprehensive structure of Blade templates organized by feature areas such as `projects`, `invoice`, `employee`, and `dashboard`.
- **Controllers**: Found in `app/Http/Controllers`, these handle request processing and coordinate between models and views.

The architecture also incorporates a modular organization through Laravel Modules, with the `Modules/LandingPage` directory demonstrating this approach. Each module contains its own MVC structure, routes, database migrations, and service providers, enabling independent development and deployment of features.

Service-oriented design is evident in the application's organization of business logic into specialized components:
- **Exports**: The `app/Exports` directory contains classes for generating various reports and statements
- **Imports**: The `app/Imports` directory handles data import functionality for different entities
- **Traits**: The `app/Traits` directory provides reusable functionality across models
- **Libraries**: Third-party payment integrations are organized in dedicated directories like `app/Libraries/Easebuzz`

The base controller at `app/Http/Controllers/Controller.php` implements Laravel's foundational traits for authorization, job dispatching, and request validation, establishing a consistent foundation for all controllers in the application.

**Section sources**
- [app/Http/Controllers/Controller.php](file://app/Http/Controllers/Controller.php)
- [app/Models](file://app/Models)
- [resources/views](file://resources/views)
- [app/Exports](file://app/Exports)
- [app/Imports](file://app/Imports)
- [app/Traits](file://app/Traits)

## Contribution Guidelines

### Coding Standards
The ERPGo SaaS application follows Laravel's coding conventions and PSR standards. Developers should adhere to the following guidelines:
- Use Laravel's Eloquent ORM for database interactions
- Follow PSR-4 autoloading standards for class organization
- Implement proper type hinting and return types
- Use Laravel's built-in validation mechanisms
- Follow the repository pattern for data access when appropriate

The `composer.json` file defines the project dependencies and autoload configuration, with PSR-4 namespaces configured for the main application, database factories, seeders, modules, and custom libraries.

### Pull Request Process
While specific pull request templates are not visible in the repository, the contribution workflow should include:
1. Create a feature branch from the main development branch
2. Implement changes with comprehensive tests
3. Ensure code formatting consistency using Laravel Pint (included in dev dependencies)
4. Submit a pull request with a clear description of changes and their purpose
5. Address any code review feedback

### Code Review Requirements
Code reviews should focus on:
- Code quality and adherence to coding standards
- Security implications of changes
- Performance considerations
- Test coverage and quality
- Documentation updates when necessary
- Backward compatibility for existing functionality

**Section sources**
- [composer.json](file://composer.json)

## Testing Strategy

The ERPGo SaaS application implements a comprehensive testing strategy using PHPUnit for both unit and feature tests. The testing framework is configured through the `phpunit.xml` file, which defines the test suites and environment settings.

### Test Organization
Tests are organized into two main directories:
- **Unit Tests**: Located in `tests/Unit`, these tests focus on individual classes and methods in isolation
- **Feature Tests**: Located in `tests/Feature`, these tests verify the integration of multiple components and complete user workflows

The `phpunit.xml` configuration specifies that the application code in the `app` directory should be included in code coverage analysis, ensuring that core functionality is properly tested.

### Coverage Requirements
While specific coverage targets are not defined in the configuration, best practices suggest maintaining high test coverage, particularly for:
- Critical business logic in models and service classes
- Controller methods that handle user input
- Complex algorithms and calculations
- Integration points with external services

The testing environment is configured with appropriate settings for testing, including:
- In-memory database configuration (commented out but available)
- Array-based cache and session storage
- Sync queue driver to prevent background job complications
- Testing mail driver to prevent actual email sending

**Section sources**
- [phpunit.xml](file://phpunit.xml)
- [tests/Unit](file://tests/Unit)
- [tests/Feature](file://tests/Feature)

## Version Control Practices

### Branching Strategy
The repository does not explicitly document its branching strategy, but based on Laravel application conventions, it likely follows a variation of Git Flow or GitHub Flow:
- **main/master**: Production-ready code
- **develop**: Integration branch for features
- **feature branches**: Isolated branches for new functionality
- **release branches**: Preparation branches for production releases
- **hotfix branches**: Emergency fixes for production issues

### Release Process
The release process should include:
1. Feature completion and code review
2. Comprehensive testing (unit, feature, and integration)
3. Documentation updates
4. Version bump in relevant files
5. Production deployment through the CI/CD pipeline
6. Post-deployment verification and monitoring

The application's `composer.json` file indicates the use of Laravel 11, suggesting a commitment to staying current with framework updates while maintaining stability.

**Section sources**
- [composer.json](file://composer.json)

## Build Tools and Asset Compilation

The ERPGo SaaS application supports multiple build tools for asset compilation, providing flexibility in development workflows.

### Vite Configuration
The application includes Vite configuration through `vite.config.js`, which is set up to compile the main CSS and JavaScript assets:
```javascript
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
});
```
This configuration specifies the entry points for CSS and JavaScript assets and enables hot module replacement for faster development.

### Webpack Configuration
The application also supports Laravel Mix (Webpack) through `webpack.mix.js`:
```javascript
const mix = require('laravel-mix');

mix.js('resources/js/app.js', 'public/js').postCss('resources/css/app.css', 'public/css', [
    require('tailwindcss'),
    require('autoprefixer'),
]);
```
This configuration compiles JavaScript and processes CSS with Tailwind CSS and Autoprefixer, enabling modern CSS features and utility-first styling.

### Asset Organization
Assets are organized in the standard Laravel structure:
- **CSS**: Located in `resources/css` with Tailwind CSS configuration
- **JavaScript**: Located in `resources/js` with a main `app.js` entry point
- **Public assets**: Compiled assets are published to the `public` directory
- **Module assets**: The LandingPage module includes its own assets in `Modules/LandingPage/Resources/assets`

The presence of both Vite and Webpack configurations suggests the application supports multiple development workflows, allowing teams to choose their preferred build tool.

**Section sources**
- [vite.config.js](file://vite.config.js)
- [webpack.mix.js](file://webpack.mix.js)
- [resources/css](file://resources/css)
- [resources/js](file://resources/js)
- [public](file://public)

## Common Development Tasks

### Creating a New Controller
To create a new controller in the ERPGo SaaS application:
1. Create a new PHP class in the appropriate directory within `app/Http/Controllers`
2. Extend the base `App\Http\Controllers\Controller` class which provides authorization, job dispatching, and validation traits
3. Implement methods for handling HTTP requests
4. Define routes in the appropriate route file (`routes/web.php`, `routes/api.php`, or module-specific routes)
5. Create corresponding Blade views in the `resources/views` directory

For modular controllers, create the controller in the module's `Http/Controllers` directory and ensure the module's service provider is properly configured to register the routes.

### Adding a Migration
To add a database migration:
1. Use the Laravel Artisan command `php artisan make:migration create_table_name_table`
2. Define the schema changes in the generated migration file
3. Place the migration in the appropriate directory:
   - Core application migrations: `database/migrations`
   - Module-specific migrations: `Modules/ModuleName/Database/Migrations`
4. Run `php artisan migrate` to apply the migration
5. If the migration adds columns to existing models, update the corresponding model's fillable properties

The application contains numerous migration files demonstrating various schema patterns, including foreign key relationships, indexes, and soft deletes.

### Writing Tests
To write tests for the application:
1. Determine whether the test should be a unit test (in `tests/Unit`) or feature test (in `tests/Feature`)
2. Create a new test class that extends `Tests\TestCase`
3. Write test methods with descriptive names prefixed with "test"
4. Use Laravel's testing helpers for HTTP assertions, database assertions, and mocking
5. Ensure proper setup and teardown in setUp and tearDown methods if needed

Example test structure:
```php
public function test_user_can_create_invoice()
{
    $user = User::factory()->create();
    
    $response = $this->actingAs($user)->post('/invoices', [
        'customer_id' => 1,
        'amount' => 100.00,
    ]);
    
    $response->assertStatus(302);
    $this->assertDatabaseHas('invoices', ['amount' => 100.00]);
}
```

**Section sources**
- [app/Http/Controllers/Controller.php](file://app/Http/Controllers/Controller.php)
- [database/migrations](file://database/migrations)
- [tests/TestCase.php](file://tests/TestCase.php)
- [Modules/LandingPage/Database/Migrations](file://Modules/LandingPage/Database/Migrations)

## Continuous Integration and Deployment

The ERPGo SaaS application is configured for continuous integration through its PHPUnit configuration and Laravel ecosystem tools. While specific CI/CD configuration files (like GitHub Actions, GitLab CI, or Jenkinsfiles) are not visible in the provided structure, the application is set up to support automated testing and deployment.

### CI Pipeline Configuration
The `phpunit.xml` file provides the foundation for CI testing with:
- Defined test suites for unit and feature tests
- Code coverage analysis for the `app` directory
- Pre-configured testing environment variables
- Bootstrap configuration for autoloading

A complete CI pipeline would typically include:
1. Code checkout and dependency installation (`composer install`)
2. Environment configuration
3. Database migration for testing
4. Execution of PHPUnit tests with coverage reporting
5. Static analysis tools (PHPStan, Psalm, or Laravel Pint)
6. Build process for assets (Vite or Webpack)
7. Deployment to staging or production environments

### Deployment Considerations
Deployment should consider:
- Database migration management
- Asset compilation and versioning
- Caching strategy (route, config, and view caching)
- Queue worker management
- Environment-specific configuration
- Backup and rollback procedures

The application's use of Laravel's standard deployment patterns ensures compatibility with various hosting environments and deployment strategies.

**Section sources**
- [phpunit.xml](file://phpunit.xml)
- [composer.json](file://composer.json)

## Quality Assurance Processes

The ERPGo SaaS application incorporates several quality assurance processes to maintain code quality and application reliability.

### Automated Testing
The PHPUnit-based testing framework ensures that code changes do not introduce regressions. The test suite should be run regularly during development and as part of the CI pipeline. Feature tests verify complete user workflows, while unit tests ensure individual components function correctly.

### Code Quality Tools
The `composer.json` file includes several development dependencies that support quality assurance:
- **laravel/pint**: Laravel's code style fixer for consistent code formatting
- **barryvdh/laravel-debugbar**: Debug bar for development that provides insights into queries, requests, and performance
- **fakerphp/faker**: Library for generating test data
- **mockery/mockery**: Mocking framework for testing isolated components
- **phpunit/phpunit**: Testing framework for writing and running tests

### Performance Monitoring
While not explicitly configured in the provided files, Laravel applications typically implement performance monitoring through:
- Query logging and optimization
- Route caching
- Configuration caching
- View caching
- Queue processing for time-consuming tasks
- Proper indexing of database tables

### Security Practices
The application should follow Laravel's security best practices, including:
- Input validation and sanitization
- CSRF protection
- Authentication and authorization checks
- Secure password hashing
- Protection against SQL injection and XSS attacks
- Proper error handling that doesn't expose sensitive information

The presence of multiple payment gateway integrations (Stripe, PayPal, PayTabs, etc.) in the `composer.json` file indicates the importance of security in the application, particularly around financial transactions.

**Section sources**
- [composer.json](file://composer.json)
- [phpunit.xml](file://phpunit.xml)
- [app/Http/Controllers/Controller.php](file://app/Http/Controllers/Controller.php)