# Contribution Guidelines

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [package.json](file://package.json)
- [webpack.mix.js](file://webpack.mix.js)
- [vite.config.js](file://vite.config.js)
- [tailwind.config.js](file://tailwind.config.js)
</cite>

## Table of Contents
1. [Coding Standards](#coding-standards)
2. [Pull Request Process](#pull-request-process)
3. [Code Review Requirements](#code-review-requirements)
4. [Dependency Management](#dependency-management)
5. [Build Tool Configuration](#build-tool-configuration)
6. [Contribution Workflows](#contribution-workflows)
7. [Documentation Updates](#documentation-updates)

## Coding Standards

The ERPGo SaaS project enforces strict coding standards to maintain code quality and consistency across the codebase. All contributions must adhere to the following standards.

### PHP PSR-12 Compliance
PHP code in the ERPGo SaaS application must comply with the PSR-12 coding standard, which provides guidelines for code style, formatting, and structure. This includes proper indentation using spaces (not tabs), class and method declarations on separate lines, control structure keywords followed by a single space, and consistent brace placement. The Laravel framework structure is followed throughout the application, with proper namespace declarations and autoloading via Composer's PSR-4 standard as defined in the composer.json file.

### JavaScript Formatting with ESLint
JavaScript code must be formatted according to ESLint rules, though specific ESLint configuration files are not present in the root directory. The project uses modern JavaScript modules with the "type": "module" declaration in package.json, indicating ES6+ syntax is expected. All JavaScript files should use consistent indentation, proper semicolon usage, and follow modern JavaScript best practices. The Vite build system is used for JavaScript compilation, which may include additional linting rules during the build process.

### CSS Styling with Tailwind
CSS styling in ERPGo SaaS is implemented using the Tailwind CSS framework, a utility-first CSS framework that allows for rapid UI development. The tailwind.config.js file defines the content sources and theme extensions, including the Nunito font family as the default sans-serif font. Developers should use Tailwind utility classes directly in HTML and Blade templates rather than writing custom CSS whenever possible. The configuration includes the @tailwindcss/forms plugin to ensure form elements are styled consistently across the application.

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)
- [tailwind.config.js](file://tailwind.config.js#L0-L19)

## Pull Request Process

The pull request process for ERPGo SaaS follows a standardized workflow from forking the repository to merging approved changes.

### Fork to Merge Workflow
Contributors should begin by forking the main repository to their personal GitHub account. After forking, they should create a new branch from the main branch for their feature or bug fix. The branch should be named using the convention "feature/descriptive-name" for new features or "bugfix/descriptive-name" for bug fixes. Once development is complete, contributors push their branch to their fork and create a pull request to the main repository's main branch.

### Branch Naming Conventions
The project follows specific branch naming conventions to maintain organization and clarity. Feature branches should be prefixed with "feature/" followed by a descriptive name in kebab-case (e.g., "feature/user-authentication"). Bug fix branches should be prefixed with "bugfix/" (e.g., "bugfix/login-error"). Hotfix branches for critical production issues should use the "hotfix/" prefix. All branch names should be descriptive enough to understand the purpose without needing to examine the code.

### Commit Message Standards
Commit messages should follow conventional commit guidelines with a type, scope, and subject format. The type should be one of: feat (feature), fix (bug fix), docs (documentation), style (formatting), refactor (code restructuring), test (testing), or chore (maintenance). The scope should describe the affected component, and the subject should be a concise description of the change in the imperative mood (e.g., "fix: resolve login authentication error"). Multi-line commit messages should include a blank line after the subject and use the body to explain what changed and why.

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)

## Code Review Requirements

All code contributions undergo a comprehensive review process that evaluates security, performance, and maintainability.

### Security Checks
Code reviews include thorough security assessments to identify potential vulnerabilities such as SQL injection, cross-site scripting (XSS), cross-site request forgery (CSRF), and improper authentication or authorization. The application includes middleware like 'XSS' that suggests protection against cross-site scripting attacks. Input validation is critical, especially for user-facing forms and API endpoints. Authentication mechanisms, including third-party integrations like Paytm, PayPal, and Stripe, must be implemented securely following best practices.

### Performance Considerations
Performance optimization is a key aspect of code reviews. Contributors should ensure database queries are optimized with proper indexing and avoid N+1 query problems. Caching strategies should be considered for frequently accessed data. Frontend assets should be optimized for fast loading, leveraging the Vite or Webpack build processes to minify and bundle JavaScript and CSS files. Server-side performance, including efficient use of Laravel's Eloquent ORM and proper queue processing for background jobs, is also evaluated.

### Maintainability Assessment
Code maintainability is assessed based on readability, proper documentation, adherence to design patterns, and test coverage. Code should be well-structured with appropriate separation of concerns. Functions and methods should have single responsibilities and reasonable length. Proper PHPDoc comments should be included for classes, methods, and complex logic. The code should follow Laravel conventions and leverage framework features appropriately rather than implementing custom solutions when standard ones exist.

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)
- [vite.config.js](file://vite.config.js#L0-L11)

## Dependency Management

ERPGo SaaS uses Composer for PHP dependencies and NPM for JavaScript dependencies, with clear management practices.

### Composer for PHP Dependencies
Composer is used to manage PHP dependencies as specified in the composer.json file. The project requires PHP 8.2 or higher and includes Laravel framework version 11.9, along with numerous packages for functionality such as payment processing (Stripe, PayPal, Midtrans), file handling (Flysystem with AWS S3), Excel export (Maatwebsite Excel), and authentication (Laravel Sanctum). Developers should use Composer to add new dependencies rather than manually including libraries. The autoload configuration follows PSR-4 standards, mapping namespaces to directories including App, Database, Modules, and custom libraries.

### NPM for JavaScript Dependencies
JavaScript dependencies are managed through NPM as defined in the package.json file. The project uses Vite as the build tool with development dependencies including Axios for HTTP requests and the Laravel Vite plugin for integration with Laravel. The build process is configured through scripts in package.json, with "dev" for development and "build" for production. Developers should use NPM to install new JavaScript packages and ensure they are properly imported in the application's JavaScript files.

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)

## Build Tool Configuration

The project utilizes both Webpack Mix and Vite for asset compilation, with Tailwind CSS for styling.

### Webpack Mix Configuration
The webpack.mix.js file configures Laravel Mix to compile the application's assets. It processes the main JavaScript file (resources/js/app.js) and CSS file (resources/css/app.css), outputting them to the public directory. The configuration includes Tailwind CSS and Autoprefixer as PostCSS plugins, ensuring CSS utility classes are properly generated and vendor prefixes are added as needed. This setup compiles and minifies assets for production deployment.

### Vite Configuration
The vite.config.js file configures Vite as an alternative build tool for frontend assets. It uses the Laravel Vite plugin to specify the entry points for CSS and JavaScript files, with hot module replacement enabled for development. The configuration includes the resources/css/app.css and resources/js/app.js files as input, enabling fast development server startup and efficient hot module replacement during development.

### Tailwind Configuration
The tailwind.config.js file configures the Tailwind CSS framework with content sources that include Laravel's pagination views, compiled Blade templates, and all Blade files in the resources directory. The theme extends the default font family to include Nunito as the sans-serif font. The configuration includes the @tailwindcss/forms plugin to style form elements consistently across browsers and ensure accessibility.

**Section sources**
- [webpack.mix.js](file://webpack.mix.js#L0-L17)
- [vite.config.js](file://vite.config.js#L0-L11)
- [tailwind.config.js](file://tailwind.config.js#L0-L19)

## Contribution Workflows

This section outlines proper contribution workflows and common mistakes to avoid.

### Proper Contribution Workflow
1. Fork the repository and clone it locally
2. Create a new branch with appropriate naming convention
3. Make changes following coding standards
4. Test changes thoroughly, including edge cases
5. Commit changes with properly formatted commit messages
6. Push the branch to your fork
7. Create a pull request with a clear description of changes
8. Address any feedback from code review
9. Merge after approval

### Common Mistakes to Avoid
- Submitting code that doesn't follow PSR-12 standards
- Creating large pull requests that are difficult to review
- Not testing code before submission
- Writing unclear commit messages
- Modifying files outside the scope of the intended change
- Ignoring existing patterns and conventions in the codebase
- Not updating documentation when adding new features
- Introducing unnecessary dependencies
- Bypassing the build process or submitting uncompiled assets

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)
- [vite.config.js](file://vite.config.js#L0-L11)
- [tailwind.config.js](file://tailwind.config.js#L0-L19)

## Documentation Updates

Contributors are required to update documentation when adding new features or modifying existing functionality.

### Documentation Requirements
When contributing new features, developers must update relevant documentation to reflect the changes. This includes updating README files, API documentation, user guides, and inline code comments. For significant features, new documentation pages may need to be created. Documentation should be clear, concise, and include examples where appropriate. The project's README.md provides basic information about Laravel, but module-specific documentation should be maintained within each module's directory.

### When Documentation Updates Are Required
Documentation updates are required for all user-facing changes, including new features, modified workflows, API changes, and configuration options. Internal refactoring that doesn't affect functionality may not require documentation updates, but significant architectural changes should be documented. Changes to configuration files like tailwind.config.js, vite.config.js, or webpack.mix.js should be accompanied by documentation explaining the purpose and impact of the changes.

**Section sources**
- [README.md](file://README.md#L0-L64)
- [composer.json](file://composer.json#L0-L105)
- [tailwind.config.js](file://tailwind.config.js#L0-L19)
- [vite.config.js](file://vite.config.js#L0-L11)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)