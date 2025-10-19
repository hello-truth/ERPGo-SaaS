# Troubleshooting Guide

<cite>
**Referenced Files in This Document**   
- [Handler.php](file://app/Exceptions/Handler.php)
- [logging.php](file://config/logging.php)
- [debugbar.php](file://config/debugbar.php)
- [FilterRequest.php](file://app/Http/Middleware/FilterRequest.php)
</cite>

## Table of Contents
1. [Error Handling System](#error-handling-system)
2. [Logging Configuration and Log File Locations](#logging-configuration-and-log-file-locations)
3. [Common Issues and Solutions](#common-issues-and-solutions)
4. [Debugging Tools and Techniques](#debugging-tools-and-techniques)
5. [Troubleshooting Scenarios](#troubleshooting-scenarios)
6. [Monitoring Alerts and Proactive Issue Detection](#monitoring-alerts-and-proactive-issue-detection)

## Error Handling System

The ERPGo SaaS application implements a robust error handling system centered around the Handler class located in `app/Exceptions/Handler.php`. This class extends Laravel's base ExceptionHandler and provides custom error reporting and handling capabilities. The system is designed to catch and process all unhandled exceptions throughout the application lifecycle.

The Handler class defines several key properties for managing exceptions: `$levels` for custom log levels per exception type, `$dontReport` for specifying exception types that should not be reported, and `$dontFlash` for inputs that should not be flashed to session on validation errors. The `register` method allows for custom exception handling callbacks to be defined, enabling targeted responses to specific error conditions.

An important middleware component, `FilterRequest`, implements input sanitization to prevent XSS attacks by filtering script tags and special characters from incoming requests. This middleware processes all input data recursively, ensuring that potentially malicious content is removed before it reaches application logic.

**Section sources**
- [Handler.php](file://app/Exceptions/Handler.php#L1-L50)
- [FilterRequest.php](file://app/Http/Middleware/FilterRequest.php#L1-L28)

## Logging Configuration and Log File Locations

The logging system in ERPGo SaaS is configured through the `config/logging.php` file, which utilizes Laravel's integration with the Monolog library. The default log channel is set to 'stack', which combines multiple channels for comprehensive logging. The primary log file is stored at `storage_path('logs/laravel.log')`, with both 'single' and 'daily' channel options available.

The configuration supports various logging drivers including single file, daily rotation, Slack notifications, Papertrail integration, syslog, and errorlog. For payment-specific logging, a dedicated 'PayTabs' channel writes to `storage_path('logs/paytabs.log')` at the 'info' level, allowing for isolated tracking of payment gateway activities.

Log levels are controlled by the `LOG_LEVEL` environment variable, with a default setting of 'debug' that captures detailed information for development and troubleshooting. Emergency logs are also directed to the same laravel.log file, ensuring critical issues are always recorded.

**Section sources**
- [logging.php](file://config/logging.php#L1-L128)

## Common Issues and Solutions

### Installation Errors
Installation issues typically stem from incorrect file permissions, missing PHP extensions, or database configuration problems. Ensure that the storage and bootstrap/cache directories have write permissions, and verify that all required PHP extensions (OpenSSL, PDO, Mbstring, Tokenizer, XML, Ctype, JSON) are enabled.

### Authentication Failures
Authentication issues may occur due to misconfigured environment settings or session problems. Verify that the `SESSION_DRIVER` is correctly set in the .env file and that the database connection is properly configured. Clear application caches using `php artisan config:clear` and `php artisan cache:clear` commands if authentication tokens are not being processed correctly.

### Payment Processing Issues
The system supports multiple payment gateways including PayPal, Stripe, Paytm, Razorpay, Mercado Pago, Mollie, Skrill, CoinGate, PaymentWall, Toyyibpay, PayFast, Iyzipay, SSPay, PayTab, Benefit, Cashfree, Aamarpay, PayTR, Yookassa, Midtrans, Xendit, Nepalste, Paiement Pro, Cinetpay, Fedapay, PayHere, Tap, AuthorizeNet, Khalti, and Easebuzz. Issues with specific gateways are often related to incorrect API credentials or mode settings (sandbox vs live). Check the respective gateway configuration in the admin settings and verify the API keys and secrets.

### Performance Bottlenecks
Performance issues can arise from unoptimized database queries or excessive logging. Implement query optimization by adding appropriate indexes to frequently queried columns and consider enabling the 'slow_threshold' option in debugbar to identify slow database operations.

**Section sources**
- [logging.php](file://config/logging.php#L1-L128)
- [debugbar.php](file://config/debugbar.php#L1-L281)
- [BankAccount.php](file://app/Models/BankAccount.php#L24-L48)

## Debugging Tools and Techniques

ERPGo SaaS includes several debugging tools to assist with issue diagnosis and resolution. Laravel Debugbar is integrated and configured in `config/debugbar.php`, providing real-time insights into application performance, database queries, and request details. The debugbar stores data in the `storage_path('debugbar')` directory using file storage by default.

The debugbar can be enabled or disabled via the `DEBUGBAR_ENABLED` environment variable and is automatically disabled for Telescope and Horizon routes. It captures AJAX requests and can display server timing information for Chrome DevTools analysis. Key collectors include database query monitoring with parameter substitution and backtrace information, view data inspection, route information, and cache activity tracking.

Additional debugging capabilities include the ability to map remote development environments to local IDE paths through `DEBUGBAR_REMOTE_SITES_PATH` and `DEBUGBAR_LOCAL_SITES_PATH` environment variables, allowing direct file linking from the debugbar interface to your code editor.

**Section sources**
- [debugbar.php](file://config/debugbar.php#L1-L281)

## Troubleshooting Scenarios

### Resolving Database Connection Errors
Database connection issues are typically caused by incorrect credentials or network configuration. Verify the database settings in the .env file, ensuring that DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, and DB_PASSWORD are correctly specified. Check that the database server is running and accessible from the application server. For MySQL/MariaDB connections, ensure that the user has the necessary privileges and that the server accepts connections from the application's IP address.

### Fixing Payment Gateway Integration Issues
When experiencing payment gateway failures, first verify that the specific gateway is enabled in the system settings. Check the configuration parameters for the gateway, such as API keys, secrets, and mode settings (sandbox vs production). For example, AuthorizeNet requires client ID and secret key configuration, while Khalti needs public and secret keys. Ensure that the callback URLs are properly configured and accessible, as many gateways require successful callback processing to complete transactions.

### Optimizing Slow Queries
To address performance issues related to slow database queries, enable the debugbar's database collector with backtrace functionality. This will show the exact location in the code where queries are executed, helping identify inefficient operations. Implement indexing on frequently queried columns and consider using Laravel's query builder with appropriate constraints to limit result sets. For complex queries, consider implementing caching strategies using Redis or database caching.

**Section sources**
- [database.php](file://config/database.php#L1-L130)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L724-L1717)
- [debugbar.php](file://config/debugbar.php#L1-L281)

## Monitoring Alerts and Proactive Issue Detection

The application framework supports proactive monitoring through configurable log channels that can integrate with external alerting systems. The logging configuration allows for Slack notifications on critical errors, which can be directed to designated operations channels for immediate attention. Papertrail integration enables cloud-based log aggregation and monitoring with customizable alert thresholds.

For payment processing monitoring, the dedicated PayTabs log channel provides isolated tracking of payment gateway activities, making it easier to identify transaction failures or processing delays. Implement log monitoring tools that can parse these logs and trigger alerts based on specific error patterns or increased error rates.

The debugbar's ability to capture AJAX requests and display server timing information helps identify performance degradation before it impacts users. By monitoring the database query execution times and view rendering performance, administrators can proactively address bottlenecks before they become critical issues.

**Section sources**
- [logging.php](file://config/logging.php#L1-L128)
- [debugbar.php](file://config/debugbar.php#L1-L281)