# Webhook System

<cite>
**Referenced Files in This Document**   
- [WebhookSetting.php](file://app/Models/WebhookSetting.php)
- [SystemController.php](file://app/Http/Controllers/SystemController.php)
- [web.php](file://routes/web.php)
- [create_webhook_settings_table.php](file://database/migrations/2023_04_24_073041_create_webhook_settings_table.php)
- [create.blade.php](file://resources/views/webhook/create.blade.php)
- [edit.blade.php](file://resources/views/webhook/edit.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [WebhookSetting Model](#webhooksetting-model)
3. [Webhook Configuration and Management](#webhook-configuration-and-management)
4. [Routing and Processing of Webhook Requests](#routing-and-processing-of-webhook-requests)
5. [Event Dispatching and Integration](#event-dispatching-and-integration)
6. [Security Considerations](#security-considerations)
7. [Common Issues and Solutions](#common-issues-and-solutions)
8. [Conclusion](#conclusion)

## Introduction
The ERPGo SaaS platform includes a webhook system that enables external services to receive real-time notifications about specific events occurring within the application. This system allows integration with payment gateways such as Stripe, PayPal, and Midtrans, facilitating automated workflows and data synchronization. The webhook mechanism is built around the WebhookSetting model, which stores configuration details including endpoint URLs, HTTP methods, and subscribed events. This document provides a comprehensive overview of the webhook system's implementation, covering model structure, configuration management, request routing, security measures, and handling of common operational issues.

## WebhookSetting Model
The WebhookSetting model serves as the core data structure for storing webhook configurations within the ERPGo SaaS application. It maintains essential information required to deliver event notifications to external endpoints.

The model defines two static arrays that enumerate available modules and HTTP methods:
- **$modules**: Contains a list of subscribable events such as "New Lead", "Lead to Deal Conversion", "New Invoice Payment", and various other business events across CRM, HRM, accounting, and project management domains.
- **$method**: Specifies supported HTTP methods with 'get' mapping to GET and 'post' mapping to POST requests.

The database schema includes fields for module identifier, target URL, HTTP method, creator reference, and standard timestamp columns. The model utilizes Laravel's Eloquent ORM with mass assignment protection through the $fillable property, allowing direct assignment of module, url, method, and created_by attributes during record creation or updates.

This design enables users to configure multiple webhook endpoints for different types of events, supporting flexible integration scenarios where specific business events can trigger notifications to designated external systems.

**Section sources**
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)
- [create_webhook_settings_table.php](file://database/migrations/2023_04_24_073041_create_webhook_settings_table.php#L1-L34)

## Webhook Configuration and Management
Webhook configurations are managed through the SystemController, which provides a complete CRUD (Create, Read, Update, Delete) interface for webhook settings. The system implements role-based access control, requiring specific permissions ("create webhook", "edit webhook", "delete webhook") to perform operations on webhook configurations.

The configuration workflow begins with the creation of new webhook settings via the webhookStore method in SystemController. This method validates incoming requests to ensure all required fields (module, url, method) are present before creating a new WebhookSetting record. Upon successful validation, it instantiates a new WebhookSetting object, populates it with request data including the authenticated user as the creator, and saves it to the database.

Existing webhook configurations can be modified through the webhookUpdate method, which follows a similar validation process before updating the specified record. Users can also remove webhook configurations using the webhookDestroy method, which deletes the corresponding WebhookSetting record from the database.

The web.php route file defines the necessary endpoints for these operations, including routes for displaying the webhook settings interface, creating new webhooks, editing existing ones, and handling deletion requests. The frontend interface, implemented in Blade templates (create.blade.php and edit.blade.php), provides a user-friendly form for configuring webhook parameters with dropdown selections for modules and methods, along with input fields for specifying the target URL.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L2224-L2304)
- [web.php](file://routes/web.php#L424-L436)
- [create.blade.php](file://resources/views/webhook/create.blade.php#L1-L35)
- [edit.blade.php](file://resources/views/webhook/edit.blade.php#L1-L29)

## Routing and Processing of Webhook Requests
Incoming webhook requests from payment gateways are routed through the application's main web.php file, which defines the URL endpoints that correspond to configured webhook URLs. When an event occurs within the system, such as a payment confirmation from Stripe, PayPal, or Midtrans, the external service sends an HTTP request to the designated endpoint.

The request processing begins with route matching in web.php, which directs the incoming request to the appropriate controller method. For payment-related webhooks, this typically involves the respective payment controller (e.g., MidtransPaymentController, PaypalController) rather than a dedicated WebhookController. These payment controllers contain methods specifically designed to handle callback requests from their respective payment providers.

For example, the MidtransPaymentController includes the getInvociePaymentStatus method that processes payment status updates from Midtrans. This method receives the payment notification, verifies the transaction details by decoding the JSON response, and updates the corresponding invoice payment record in the database. After updating the payment status, it triggers additional business logic such as adjusting invoice status, updating customer balances, and modifying bank account balances.

The system also incorporates webhook dispatching functionality, where internal events trigger outbound webhook notifications to configured external endpoints. This occurs when specific business events happen, such as a new invoice payment, and is implemented through the Utility::WebhookCall method, which retrieves the appropriate webhook configuration and sends the event data to the registered URL using the specified HTTP method.

**Section sources**
- [web.php](file://routes/web.php#L1370-L1457)
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L175-L323)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L2224-L2304)

## Event Dispatching and Integration
The webhook system facilitates event-driven integration between ERPGo SaaS and external services by dispatching notifications when specific business events occur within the application. This event dispatching mechanism is tightly coupled with various payment controllers that handle incoming transactions from different payment gateways.

When a payment is successfully processed through any of the supported gateways (Stripe, PayPal, Midtrans, etc.), the corresponding payment controller updates the invoice status and then triggers the webhook notification system. This process is implemented in the Utility class through the WebhookCall method, which retrieves the appropriate webhook configuration based on the event type (module) and sends the event payload to the configured endpoint.

The relationship between WebhookSetting and payment controllers follows a publish-subscribe pattern. Payment controllers act as publishers, generating events when payment-related actions occur, while external systems subscribed through webhook configurations act as consumers receiving these notifications. For instance, when a "New Invoice Payment" event occurs, the system checks if any WebhookSetting records exist for this module and dispatches the payment details to the specified URLs.

This integration approach allows external systems to react to real-time events within ERPGo SaaS without requiring periodic polling. The event data typically includes comprehensive information about the transaction, such as payment amount, invoice details, customer information, and payment method, enabling external systems to synchronize their records or trigger downstream processes based on the received notifications.

**Section sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L175-L323)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L2224-L2304)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)

## Security Considerations
The webhook system incorporates several security measures to protect against unauthorized access and ensure the integrity of webhook communications. While the available code does not explicitly show signature verification mechanisms for incoming webhook requests from payment gateways, the system implements standard web security practices through middleware and input validation.

All webhook management operations are protected by authentication and authorization checks. The SystemController methods verify that users have the necessary permissions before allowing them to create, edit, or delete webhook configurations. This prevents unauthorized users from modifying webhook endpoints that could potentially expose sensitive data or disrupt integrations.

The system also implements CSRF (Cross-Site Request Forgery) protection through the XSS middleware applied to webhook configuration routes. This helps prevent malicious attempts to modify webhook settings through forged requests from external sites.

For outbound webhook requests, the system uses the configured URL and HTTP method without exposing authentication credentials in the code. However, the implementation does not appear to include built-in secret token verification for incoming webhook payloads from external services, which represents a potential security gap. Ideally, payment gateways should include signature headers that the application would verify using stored secret tokens before processing the payload.

Payload validation is performed through Laravel's validation system when creating or updating webhook configurations, ensuring that required fields are present and properly formatted. Additionally, the system sanitizes inputs and uses parameterized queries to prevent SQL injection attacks when storing webhook settings in the database.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L2224-L2304)
- [web.php](file://routes/web.php#L424-L436)

## Common Issues and Solutions
The webhook system may encounter several common issues in production environments, particularly related to event delivery, duplicate processing, and security threats. Understanding these challenges and their solutions is crucial for maintaining reliable integrations.

**Duplicate Events**: Payment gateways may occasionally send duplicate webhook notifications due to network issues or retry mechanisms. The current implementation does not appear to have deduplication logic based on transaction IDs or order references. A recommended solution would be to implement idempotency keys and maintain a record of processed webhook events to prevent duplicate processing of payments or other critical operations.

**Failed Deliveries**: Network issues or temporary unavailability of external endpoints can result in failed webhook deliveries. The system currently lacks a retry mechanism or dead-letter queue for handling failed outbound notifications. Implementing a job queue system with retry logic and failure logging would improve reliability and ensure eventual delivery of important events.

**Replay Attacks**: Without proper signature verification using secret tokens, the system is potentially vulnerable to replay attacks where malicious actors could resend captured webhook payloads to trigger unintended actions. The solution involves implementing signature verification for incoming webhook requests from payment gateways by comparing HMAC signatures using stored secret tokens, ensuring that only legitimate requests from trusted sources are processed.

**Event Ordering**: In high-volume scenarios, webhook events may arrive out of sequence, potentially causing inconsistencies in external systems. Maintaining event sequence numbers or timestamps in both the sender and receiver systems can help detect and handle out-of-order deliveries appropriately.

**Payload Validation**: While the system validates webhook configuration inputs, it should also implement strict validation of incoming webhook payloads from external services to prevent injection attacks or malformed data from disrupting business processes.

**Section sources**
- [MidtransPaymentController.php](file://app/Http/Controllers/MidtransPaymentController.php#L175-L323)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L2224-L2304)

## Conclusion
The webhook system in ERPGo SaaS provides a flexible mechanism for integrating with external services, particularly payment gateways like Stripe, PayPal, and Midtrans. By leveraging the WebhookSetting model, the system allows users to configure custom endpoints for receiving notifications about important business events. The implementation demonstrates a solid foundation for event-driven architecture, with proper separation of concerns between configuration management and event processing.

However, there are opportunities for improvement in security features, particularly around signature verification for incoming webhook requests and protection against replay attacks. Additionally, enhancing the system with retry mechanisms for failed deliveries and deduplication logic for handling duplicate events would increase reliability. The current integration with payment controllers shows effective event dispatching capabilities, but could benefit from a more centralized webhook handling approach to maintain consistency across different event types.

Overall, the webhook system enables valuable real-time integrations that enhance the platform's extensibility and automation capabilities, forming a critical component of the ERPGo SaaS ecosystem.