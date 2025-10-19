# Third-Party Service Integration

<cite>
**Referenced Files in This Document**   
- [services.php](file://config/services.php)
- [AppServiceProvider.php](file://app/Providers/AppServiceProvider.php)
- [Utility.php](file://app/Models/Utility.php)
- [Coingate.php](file://app/Coingate/Coingate.php)
- [Khalti.php](file://app/Khalti/Khalti.php)
- [Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Service Configuration Management](#service-configuration-management)
3. [Authentication Patterns for Payment Gateways](#authentication-patterns-for-payment-gateways)
4. [Service Registration and Initialization](#service-registration-and-initialization)
5. [Payment Gateway Integration Examples](#payment-gateway-integration-examples)
6. [Factory Pattern in Payment Processing](#factory-pattern-in-payment-processing)
7. [Common Integration Issues and Solutions](#common-integration-issues-and-solutions)
8. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS provides a comprehensive framework for integrating third-party services, particularly payment gateways, through a well-structured configuration and authentication system. This document details the implementation patterns for service integration, focusing on configuration management, authentication protocols, service registration, and the factory pattern used for payment processing. The system supports multiple payment providers with a unified interface while accommodating provider-specific authentication requirements.

## Service Configuration Management

The service configuration in ERPGo SaaS follows Laravel's conventional approach, with third-party service credentials stored in the `config/services.php` file. This configuration file serves as the central location for storing credentials for various external services. The configuration system combines environment variables with database-stored settings to provide flexibility in managing service credentials across different deployment environments.

The `services.php` configuration file contains entries for various third-party services including Mailgun, Postmark, AWS SES, Slack, and Cashfree. Each service configuration follows a consistent pattern where credentials are retrieved from environment variables using Laravel's `env()` helper function. This approach allows for secure credential management by keeping sensitive information out of version control.

Service configuration extends beyond the `services.php` file, with additional payment gateway settings stored in the database through the `Utility` class. This hybrid approach enables administrators to configure payment gateways through the application interface while maintaining core service configurations in environment variables. The system supports both sandbox and live environments for payment processing, allowing for safe testing before production deployment.

**Section sources**
- [services.php](file://config/services.php#L1-L52)

## Authentication Patterns for Payment Gateways

ERPGo SaaS implements multiple authentication patterns to accommodate the varying requirements of different payment gateways. The system supports API key-based authentication, OAuth flows, and certificate-based authentication methods, providing flexibility for integrating with diverse payment providers.

For API key-based authentication, the system stores public and secret keys in the database, which are then retrieved through the `Utility` class when initializing payment services. This pattern is used by gateways such as PayHere, Fedapay, and Nepalste, where merchants provide API credentials through the administration interface. The credentials are validated before being stored and are encrypted at rest for security.

OAuth-based authentication is implemented for gateways requiring token-based access. The system handles the OAuth flow by redirecting users to the payment provider's authorization endpoint and processing the callback to obtain access tokens. These tokens are securely stored in the database and refreshed automatically when they expire. This pattern is used by providers such as AuthorizeNet and Xendit.

Certificate-based authentication is supported for gateways requiring client certificates for API access. The system allows administrators to upload certificate files through the administration interface, which are then stored securely and used in API requests. This method provides an additional layer of security for high-value transactions and is used by enterprise-grade payment processors.

```mermaid
classDiagram
class PaymentGateway {
+string name
+string mode
+string status
+authenticate()
+processPayment()
+refundPayment()
}
class APIKeyGateway {
-string publicKey
-string secretKey
+authenticate()
}
class OAuthGateway {
-string clientId
-string clientSecret
-string accessToken
-string refreshToken
+authenticate()
+refreshToken()
}
class CertificateGateway {
-string certificatePath
-string privateKeyPath
-string passphrase
+authenticate()
}
PaymentGateway <|-- APIKeyGateway
PaymentGateway <|-- OAuthGateway
PaymentGateway <|-- CertificateGateway
```

**Diagram sources**
- [Utility.php](file://app/Models/Utility.php#L1-L799)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1001-L1717)

## Service Registration and Initialization

The AppServiceProvider plays a crucial role in registering and bootstrapping third-party services within the ERPGo SaaS application. As part of Laravel's service container, the AppServiceProvider ensures that services are properly initialized and available throughout the application lifecycle. The service provider pattern allows for dependency injection and inversion of control, promoting loose coupling between components.

During the boot process, the AppServiceProvider configures the database schema by setting the default string length, which ensures compatibility with various database systems. While the current implementation is minimal, the service provider pattern provides a foundation for registering custom facades, bindings, and middleware for third-party services.

The Utility class serves as a central helper for service initialization, providing static methods for retrieving configuration settings, processing payments, and handling service-specific operations. This utility pattern consolidates common functionality related to third-party services, reducing code duplication and providing a consistent interface for interacting with external systems.

Service initialization follows a consistent pattern where configuration data is retrieved from the database, validated, and used to instantiate service objects. The system uses environment variables to determine whether services should operate in sandbox or live mode, allowing for seamless transition between development and production environments.

```mermaid
sequenceDiagram
participant App as Application
participant ServiceProvider as AppServiceProvider
participant Utility as Utility Class
participant Database as Settings Database
participant Service as Payment Service
App->>ServiceProvider : boot()
ServiceProvider->>ServiceProvider : Schema : : defaultStringLength(191)
ServiceProvider->>Utility : settings()
Utility->>Database : Query settings
Database-->>Utility : Return settings
Utility-->>ServiceProvider : Configuration array
ServiceProvider->>Service : Initialize with config
Service-->>App : Ready for use
```

**Diagram sources**
- [AppServiceProvider.php](file://app/Providers/AppServiceProvider.php#L1-L27)
- [Utility.php](file://app/Models/Utility.php#L1-L799)

## Payment Gateway Integration Examples

ERPGo SaaS demonstrates concrete examples of payment gateway integrations that showcase how different providers share a common interface while implementing specific protocols. The system supports multiple payment gateways including Coingate, Khalti, and Easebuzz, each with its own authentication and processing requirements.

The Coingate integration implements API key-based authentication with support for both live and sandbox environments. The Coingate class provides a static configuration method that accepts authentication parameters and sets internal properties accordingly. The payment processing method constructs HTTP requests with proper headers and authentication tokens, handling the API response and returning structured data for further processing.

The Khalti integration demonstrates a more complex authentication pattern with multiple API endpoints for different operations. The Khalti class provides methods for verifying payments, listing transactions, retrieving transaction details, and checking transaction status. Each method constructs a cURL request with the appropriate URL, headers, and payload, ensuring proper authentication with the Khalti API.

The Easebuzz integration showcases a modular approach with separate files for different functionality areas. The main Easebuzz class acts as a facade, including and delegating to specialized files for payment processing, transaction queries, refund operations, and payout processing. This modular design promotes code organization and maintainability while providing a unified interface for developers.

```mermaid
classDiagram
class Coingate {
+string $auth_token
+string $environment
+string $user_agent
+config(authentication)
+coingatePayment(post_params, method)
}
class Khalti {
+verifyPayment(secret, token, amount)
+listTransactions(secret)
+getTransaction(secret, idx)
+transactionStatus(secret, token, amount)
}
class Easebuzz {
-string $merchantKey
-string $saltKey
-string $env
+__construct(merchantKey, saltKey, env)
+initiatePaymentAPI(params, redirect)
+transactionAPI(params)
+transactionDateAPI(params)
+refundAPI(params)
+payoutAPI(params)
+easebuzzResponse(params)
}
Coingate --> "uses" cURL
Khalti --> "uses" cURL
Easebuzz --> "uses" cURL
Easebuzz --> payment.php
Easebuzz --> transaction.php
Easebuzz --> refund.php
Easebuzz --> payout.php
```

**Diagram sources**
- [Coingate.php](file://app/Coingate/Coingate.php#L1-L80)
- [Khalti.php](file://app/Khalti/Khalti.php#L1-L132)
- [Easebuzz.php](file://app/Libraries/Easebuzz/Easebuzz.php#L1-L407)

## Factory Pattern in Payment Processing

The PaymentController in ERPGo SaaS implements a factory pattern to instantiate appropriate payment service objects based on the selected payment gateway. This design pattern promotes loose coupling between the payment processing logic and the specific payment gateway implementations, allowing for easy addition of new payment providers without modifying existing code.

The factory pattern is implemented through conditional logic that checks the payment method selected by the user and instantiates the corresponding payment service object. Each payment gateway has its own configuration parameters that are retrieved from the database and passed to the service constructor. This approach ensures that each payment service is properly configured before being used for transaction processing.

The factory method handles the creation of payment service objects while abstracting the complexity of service initialization from the rest of the application. This separation of concerns allows the payment processing logic to remain focused on business rules and transaction flow, while the factory handles the technical details of service instantiation and configuration.

The implementation supports multiple payment gateways simultaneously, allowing merchants to offer customers a choice of payment methods. The factory pattern makes it easy to add new payment gateways by creating a new service class and adding a conditional branch to the factory method, following the open/closed principle of object-oriented design.

```mermaid
flowchart TD
Start([Payment Request]) --> DetermineGateway["Determine Payment Gateway"]
DetermineGateway --> GatewayType{"Gateway Type?"}
GatewayType --> |Coingate| CreateCoingate["Create Coingate Service"]
GatewayType --> |Khalti| CreateKhalti["Create Khalti Service"]
GatewayType --> |Easebuzz| CreateEasebuzz["Create Easebuzz Service"]
GatewayType --> |Other| CreateOther["Create Other Service"]
CreateCoingate --> ConfigureCoingate["Configure with API Key & Secret"]
CreateKhalti --> ConfigureKhalti["Configure with Public & Secret Key"]
CreateEasebuzz --> ConfigureEasebuzz["Configure with Merchant Key & Salt"]
CreateOther --> ConfigureOther["Configure with Provider Settings"]
ConfigureCoingate --> ProcessPayment["Process Payment"]
ConfigureKhalti --> ProcessPayment
ConfigureEasebuzz --> ProcessPayment
ConfigureOther --> ProcessPayment
ProcessPayment --> HandleResponse["Handle API Response"]
HandleResponse --> End([Return Result])
```

**Diagram sources**
- [PaymentController.php](file://app/Http/Controllers/PaymentController.php#L1-L365)
- [Utility.php](file://app/Models/Utility.php#L1-L799)

## Common Integration Issues and Solutions

ERPGo SaaS addresses several common issues encountered during third-party service integration, providing robust solutions for credential management, service downtime, and version compatibility. These solutions ensure reliable operation of payment processing and other integrated services.

Credential management is handled through a combination of environment variables and database storage, with sensitive information encrypted at rest. The system validates credentials before storing them and provides a user interface for administrators to update credentials without requiring code changes. This approach reduces the risk of credential exposure and simplifies credential rotation.

Service downtime is mitigated through comprehensive error handling and retry mechanisms. The payment processing system implements circuit breaker patterns to detect service outages and temporarily disable failing payment gateways. When a payment gateway is unavailable, the system logs the error and presents alternative payment methods to customers, ensuring uninterrupted service.

Version compatibility is maintained through abstraction layers that isolate the application from changes in third-party API versions. The service classes encapsulate API-specific logic, allowing for updates to the underlying API without affecting the rest of the application. When API changes require significant modifications, the system supports multiple API versions simultaneously during the transition period.

The system also implements monitoring and alerting for third-party services, notifying administrators of authentication failures, rate limiting, and other issues that could impact service availability. This proactive approach allows for timely resolution of integration issues before they affect end users.

**Section sources**
- [Utility.php](file://app/Models/Utility.php#L1-L799)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1001-L1717)

## Conclusion
ERPGo SaaS provides a robust framework for integrating third-party services, particularly payment gateways, through a well-designed configuration and authentication system. The combination of environment variables, database-stored settings, and service provider patterns enables flexible and secure integration with multiple payment providers. The factory pattern implementation in the PaymentController allows for easy addition of new payment gateways while maintaining clean separation of concerns. By addressing common integration issues such as credential management, service downtime, and version compatibility, the system ensures reliable operation of third-party services in production environments.