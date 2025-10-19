# Installation and Setup

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [package.json](file://package.json)
- [verification.php](file://verification.php)
- [sconfig-test.php](file://sconfig-test.php)
- [config/database.php](file://config/database.php)
- [config/mail.php](file://config/mail.php)
- [config/installer.php](file://config/installer.php)
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php)
</cite>

## Table of Contents
1. [Environment Requirements](#environment-requirements)
2. [Installation Process](#installation-process)
3. [Configuration Setup](#configuration-setup)
4. [Initial Setup Guide](#initial-setup-guide)
5. [Troubleshooting Common Issues](#troubleshooting-common-issues)
6. [Security Considerations for Production](#security-considerations-for-production)
7. [Verification Process](#verification-process)

## Environment Requirements

### PHP Version and Extensions
ERPGo SaaS requires PHP version 8.2 or higher for proper operation. The application will not function correctly with lower PHP versions. The minimum required PHP version is explicitly defined in multiple configuration files across the system.

The following PHP extensions are required for full functionality:
- bcmath
- curl
- dom
- fileinfo
- gd
- imagick
- imap
- mbstring
- mcrypt
- mysqlnd
- nd_mysqli
- nd_pdo_mysql
- pdo
- pdo_sqlite
- zip

These extensions are verified during the installation process through the system configuration check script.

### Web Server Configuration
The application requires specific directory permissions to function properly. The following directories and files must have write permissions set to 777:
- storage/
- storage/framework/
- storage/logs/
- storage/uploads/
- bootstrap/cache/
- resources/lang/
- .env file

The system performs these permission checks during the installation process, and installation cannot proceed until all required permissions are properly set.

**Section sources**
- [verification.php](file://verification.php#L0-L142)
- [sconfig-test.php](file://sconfig-test.php#L0-L135)
- [config/installer.php](file://config/installer.php#L0-L144)

## Installation Process

### Composer Installation
To install ERPGo SaaS via Composer, follow these steps:

1. Ensure Composer is installed on your system
2. Navigate to the project root directory
3. Run the command: `composer install`
4. This will install all required dependencies as specified in the composer.json file

The application has several required dependencies including:
- Laravel framework (^11.9)
- Doctrine DBAL (^4.1)
- Guzzle HTTP client (^7.9)
- Maatwebsite Excel (^3.1)
- Spatie Laravel Permission (^6.9)
- Stripe PHP SDK (^15.7)
- Twilio SDK (^7.16)

### NPM Installation
For front-end dependencies, the application uses NPM with Vite as the build tool:

1. Ensure Node.js and NPM are installed
2. Navigate to the project root directory
3. Run the command: `npm install`
4. This will install the development dependencies including Vite (^5.0) and Axios (^1.6.4)

After installation, you can use the following scripts:
- `npm run dev` - Start the Vite development server
- `npm run build` - Build assets for production

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [package.json](file://package.json#L0-L13)

## Configuration Setup

### .env File Configuration
The application uses a .env file for configuration. During installation, the system automatically creates a .env file from the .env.example template if one does not exist.

### Database Configuration
Database configuration is managed through environment variables in the .env file. The application supports multiple database types including MySQL, MariaDB, PostgreSQL, and SQL Server.

Key database configuration variables include:
- DB_CONNECTION - Database driver (mysql, pgsql, sqlsrv, etc.)
- DB_HOST - Database host address
- DB_PORT - Database port
- DB_DATABASE - Database name
- DB_USERNAME - Database username
- DB_PASSWORD - Database password
- DB_CHARSET - Database character set
- DB_COLLATION - Database collation

The database configuration is defined in config/database.php and follows Laravel's standard database configuration pattern.

### Mail Settings
Email configuration is handled through environment variables that correspond to the mail settings in config/mail.php.

Required mail configuration variables:
- MAIL_MAILER - Mail driver (smtp, sendmail, mailgun, etc.)
- MAIL_HOST - Mail server host
- MAIL_PORT - Mail server port
- MAIL_USERNAME - Mail server username
- MAIL_PASSWORD - Mail server password
- MAIL_ENCRYPTION - Mail encryption type (tls, ssl, etc.)
- MAIL_FROM_ADDRESS - Default "from" email address
- MAIL_FROM_NAME - Default "from" name

The application provides a web interface for testing email configuration, allowing administrators to verify that email functionality is working correctly.

**Section sources**
- [config/database.php](file://config/database.php#L0-L173)
- [config/mail.php](file://config/mail.php#L0-L123)
- [config/installer.php](file://config/installer.php#L53-L78)

## Initial Setup Guide

### Database Migrations
After installation, database migrations must be executed to create the necessary database tables. The application includes over 200 migration files that define the database schema.

To run migrations:
1. Ensure database configuration is complete in the .env file
2. Execute: `php artisan migrate`
3. This will create all required tables in the database

The migration process includes tables for various modules such as:
- Users and authentication
- CRM and project management
- Accounting and invoicing
- HRM and employee management
- Inventory and warehouse management

### Seeders Execution
After migrations are complete, seeders must be executed to populate the database with initial data.

The main DatabaseSeeder (database/seeders/DatabaseSeeder.php) handles this process:
- Calls NotificationSeeder to set up notification templates
- Runs module-specific migrations and seeders for the LandingPage module
- Executes PlansTableSeeder to create subscription plans
- Runs UsersTableSeeder to create initial user accounts
- Executes AiTemplateSeeder to set up AI templates

The seeding process checks if the application has already been installed by looking for the existence of a storage/installed file to prevent re-seeding in production environments.

### Storage Linking
The application requires a symbolic link from public/storage to storage/app/public to serve user-uploaded files.

To create the storage link:
1. Execute: `php artisan storage:link`
2. This creates a symbolic link allowing public access to storage files

**Section sources**
- [database/seeders/DatabaseSeeder.php](file://database/seeders/DatabaseSeeder.php#L0-L32)
- [config/installer.php](file://config/installer.php#L0-L144)

## Troubleshooting Common Issues

### Permission Errors
If you encounter permission errors during installation:
1. Verify that all required directories have 777 permissions
2. Check that the web server has write access to:
   - storage/
   - bootstrap/cache/
   - resources/lang/
   - .env file
3. On Linux/Unix systems, use: `chmod -R 777 storage/ bootstrap/cache/`
4. On Windows, ensure the IIS user or Apache service account has full control

### Missing Extensions
If required PHP extensions are missing:
1. Check the output of the system configuration test
2. Install missing extensions through your PHP package manager
3. Restart the web server after installation
4. Verify extensions are loaded using phpinfo()

### Database Connection Problems
For database connection issues:
1. Verify database credentials in the .env file
2. Ensure the database server is running
3. Check that the database user has proper privileges
4. Verify the database host, port, and name are correct
5. Ensure the appropriate database driver is installed (MySQL, PostgreSQL, etc.)

**Section sources**
- [verification.php](file://verification.php#L0-L142)
- [sconfig-test.php](file://sconfig-test.php#L0-L135)

## Security Considerations for Production

When deploying ERPGo SaaS to production:
1. Change the default application key using `php artisan key:generate`
2. Set APP_DEBUG=false in the .env file
3. Use HTTPS for all production traffic
4. Configure proper firewall rules to restrict database access
5. Regularly update dependencies to address security vulnerabilities
6. Implement proper backup procedures for the database and uploaded files
7. Restrict access to the storage directory from direct URL access
8. Use strong, unique passwords for database and application accounts

**Section sources**
- [config/installer.php](file://config/installer.php#L0-L144)

## Verification Process

To verify a successful installation:
1. Access the application through your web browser
2. Check that the login page loads correctly
3. Verify that CSS and JavaScript assets are loading properly
4. Test database connectivity by logging in with the default credentials
5. Use the built-in email test functionality to verify mail configuration
6. Check the health endpoint at /up to verify application status
7. Verify that all menu items and modules are accessible

The application includes a verification script (verification.php) that checks PHP version and directory permissions before allowing access to the main application.

**Section sources**
- [verification.php](file://verification.php#L0-L142)
- [bootstrap/app.php](file://bootstrap/app.php#L0-L37)