# Error Handling

<cite>
**Referenced Files in This Document**   
- [Handler.php](file://app/Exceptions/Handler.php)
- [ApiException.php](file://app/Xendit/Exceptions/ApiException.php)
- [InvalidArgumentException.php](file://app/Xendit/Exceptions/InvalidArgumentException.php)
- [ApiResponser.php](file://app/Traits/ApiResponser.php)
- [config/logging.php](file://config/logging.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Handler Class Implementation](#handler-class-implementation)
4. [Custom Exception Types](#custom-exception-types)
5. [Error Reporting and Logging Configuration](#error-reporting-and-logging-configuration)
6. [Response Handling and API Integration](#response-handling-and-api-integration)
7. [Production vs Development Error Display](#production-vs-development-error-display)
8. [Troubleshooting Guide](#troubleshooting-guide)

## Introduction
This document provides a comprehensive analysis of the error handling system in the ERPGo SaaS application. It examines the implementation of the Handler class, custom exception types, and the integration with Laravel's exception handling framework. The documentation covers how different exception types are processed, reported, and rendered to users, with specific focus on application-level exceptions and API response patterns.

## Core Components

The error handling system in this Laravel-based ERP application consists of several key components that work together to manage exceptions throughout the application lifecycle. These include the central Handler class that extends Laravel's ExceptionHandler, custom exception classes for specific error conditions, and response handling traits that standardize error output.

**Section sources**
- [Handler.php](file://app/Exceptions/Handler.php)
- [ApiResponser.php](file://app/Traits/ApiResponser.php)

## Handler Class Implementation

The Handler class serves as the central exception handler for the application, extending Laravel's base ExceptionHandler. It implements the standard Laravel exception handling pattern with methods for reporting and rendering exceptions. The class contains configuration arrays for exception levels, exceptions that should not be reported, and input fields that should not be flashed to the session during validation errors.

The register method allows for custom reportable callbacks to be defined, enabling specific handling for different exception types. Currently, the implementation includes a placeholder reportable callback that could be expanded to handle specific exception types with custom logging or notification mechanisms.

```mermaid
classDiagram
class Handler {
+array $levels
+array $dontReport
+array $dontFlash
+register() void
+report() void
+render() Response
}
Handler --|> ExceptionHandler : "extends"
```

**Diagram sources**
- [Handler.php](file://app/Exceptions/Handler.php#L15-L50)

**Section sources**
- [Handler.php](file://app/Exceptions/Handler.php#L1-L50)

## Custom Exception Types

The application implements custom exception classes for handling specific error conditions, particularly in the Xendit payment integration module. These include ApiException and InvalidArgumentException, both located in the App\Xendit\Exceptions namespace.

The ApiException class extends PHP's base Exception class and implements a custom ExceptionInterface that defines a contract for error code retrieval. This allows external services to provide structured error information that can be consistently handled by the application. The exception includes an errorCode property and corresponding getter method, with a constructor that validates the presence of a message before creating the exception instance.

```mermaid
classDiagram
class ApiException {
-string $errorCode
+getErrorCode() string
+__construct(message, code, errorCode)
}
class InvalidArgumentException {
}
class ExceptionInterface {
+getErrorCode() string
}
ApiException --|> Exception : "extends"
ApiException ..|> ExceptionInterface : "implements"
InvalidArgumentException --|> InvalidArgumentException : "extends"
```

**Diagram sources**
- [ApiException.php](file://app/Xendit/Exceptions/ApiException.php#L1-L55)
- [InvalidArgumentException.php](file://app/Xendit/Exceptions/InvalidArgumentException.php#L1-L28)

**Section sources**
- [ApiException.php](file://app/Xendit/Exceptions/ApiException.php)
- [InvalidArgumentException.php](file://app/Xendit/Exceptions/InvalidArgumentException.php)

## Error Reporting and Logging Configuration

The application's logging configuration is managed through the logging.php configuration file, which defines multiple log channels for different purposes. The default log channel is configured as a stack driver that combines multiple channels, currently using the single file-based channel.

Log messages are written to storage_path('logs/laravel.log') with a configurable log level set via the LOG_LEVEL environment variable, defaulting to 'debug'. The configuration also includes specialized channels such as 'PayTabs' for payment-related logging, which writes to a dedicated paytabs.log file with an info level threshold.

The emergency log channel is also configured to write to the same laravel.log file, ensuring critical errors are always captured even if other logging mechanisms fail.

**Section sources**
- [config/logging.php](file://config/logging.php#L1-L128)

## Response Handling and API Integration

The application utilizes a trait-based approach for standardizing API responses, including error responses. The ApiResponser trait provides methods for generating consistent JSON responses for both success and error conditions. This trait is designed to be used by controllers to ensure uniform response formats across the application.

The error method in the ApiResponser trait creates JSON responses with a standardized structure including an 'is_success' flag set to false, a message describing the error, optional data payload, and appropriate HTTP status codes. This pattern ensures clients receive predictable error responses that can be easily parsed and handled.

```mermaid
sequenceDiagram
participant Client
participant Controller
participant ApiResponser
participant Handler
Client->>Controller : Request
Controller->>Controller : Business Logic
alt Error Occurs
Controller->>ApiResponser : error(message, code, data)
ApiResponser-->>Controller : JSON Response
Controller-->>Client : 4xx/5xx Response
else Success
Controller->>ApiResponser : success(data, message, code)
ApiResponser-->>Controller : JSON Response
Controller-->>Client : 2xx Response
end
alt Unhandled Exception
Controller->>Handler : Exception Propagation
Handler->>Handler : render()
Handler-->>Client : Error Response
end
```

**Diagram sources**
- [ApiResponser.php](file://app/Traits/ApiResponser.php#L1-L52)
- [Handler.php](file://app/Exceptions/Handler.php)

**Section sources**
- [ApiResponser.php](file://app/Traits/ApiResponser.php)

## Production vs Development Error Display

The application follows Laravel's standard approach to error display, which differentiates between production and development environments. In development, detailed error information including stack traces is displayed to assist with debugging. In production, generic error messages are shown to users while detailed error information is logged for administrative review.

The Handler class configuration supports this behavior through its render method (inherited from the parent ExceptionHandler class), which automatically formats errors appropriately based on the application environment. The dontFlash array in the Handler class specifically prevents sensitive input fields like passwords from being included in session flash data during validation exceptions, enhancing security in both environments.

## Troubleshooting Guide

When debugging exception handling issues in this application, consider the following common scenarios:

1. **Unhandled exceptions appearing as generic 500 errors**: Check that custom exceptions are properly registered in the Handler class's reportable callbacks.

2. **Missing error logs**: Verify the logging configuration in config/logging.php and ensure the storage/logs directory is writable.

3. **Inconsistent API error responses**: Ensure controllers use the ApiResponser trait methods for error responses rather than creating ad-hoc responses.

4. **Sensitive data exposure**: Confirm that sensitive input fields are included in the dontFlash array to prevent them from being flashed to the session.

5. **External service exceptions not being properly handled**: Review the custom exception classes in the Xendit module and ensure they're being caught and processed appropriately in service integration code.

**Section sources**
- [Handler.php](file://app/Exceptions/Handler.php)
- [ApiResponser.php](file://app/Traits/ApiResponser.php)
- [config/logging.php](file://config/logging.php)