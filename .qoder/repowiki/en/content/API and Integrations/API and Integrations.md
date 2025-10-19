# API and Integrations

<cite>
**Referenced Files in This Document**   
- [SystemController.php](file://app/Http/Controllers/SystemController.php)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php)
- [google-calendar.php](file://config/google-calendar.php)
- [chatify.php](file://config/chatify.php)
- [EventController.php](file://app/Http/Controllers/EventController.php)
- [routes/web.php](file://routes/web.php)
- [routes/api.php](file://routes/api.php)
</cite>

## Table of Contents
1. [External API Integrations](#external-api-integrations)
2. [Webhook System](#webhook-system)
3. [Third-Party Service Integration Patterns](#third-party-service-integration-patterns)
4. [Custom Integration Points](#custom-integration-points)
5. [API Routes and Webhook Handling](#api-routes-and-webhook-handling)
6. [Common Integration Scenarios](#common-integration-scenarios)
7. [Security Considerations](#security-considerations)

## External API Integrations

ERPGo SaaS provides robust integration capabilities with external services including Google Calendar, Twilio SMS, and the Chatify chat system. The system leverages configuration-driven integration patterns that allow administrators to connect and authenticate with these third-party services through the SystemController interface.

Google Calendar integration is configured through the `google-calendar.php` configuration file, which supports both service account and OAuth authentication methods. The integration enables bidirectional synchronization of events between ERPGo and Google Calendar, allowing users to maintain consistent scheduling across platforms.

Twilio SMS integration is facilitated through the Twilio PHP SDK, enabling the system to send transactional SMS notifications for events such as appointment reminders, payment confirmations, and system alerts. The integration is configured through the SystemController's Twilio settings interface, where administrators can input their Twilio account credentials.

Chatify provides the chat functionality within ERPGo SaaS, offering real-time messaging between users. The chat system is configured through the `chatify.php` configuration file, which defines the Pusher API credentials for real-time communication, attachment settings, and user avatar configurations.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [google-calendar.php](file://config/google-calendar.php#L1-L45)
- [chatify.php](file://config/chatify.php#L1-L91)

## Webhook System

The webhook system in ERPGo SaaS enables the platform to receive notifications from payment gateways and other external services. The system uses a configurable webhook mechanism that allows administrators to define endpoints that will be triggered by specific events within the application.

Webhook configurations are managed through the WebhookSetting model, which stores the module, URL, HTTP method, and creator information for each webhook. The system supports multiple HTTP methods including GET and POST, allowing flexibility in how external services receive the webhook payloads.

The available webhook modules include:
- New lead creation
- Lead to deal conversion
- New project creation
- Task stage updates
- New deals, contracts, tasks, and comments
- Financial events such as new invoices, bills, and payments
- HR-related events including new announcements, support tickets, meetings, awards, and holidays

When an event occurs that matches a configured webhook module, the system automatically sends a JSON payload containing the relevant data to the specified URL using the configured HTTP method. This enables external systems to react to events in ERPGo SaaS in real-time.

```mermaid
flowchart TD
A[Event Occurs] --> B{Webhook Configured?}
B --> |Yes| C[Prepare JSON Payload]
C --> D[Send HTTP Request to Webhook URL]
D --> E[External System Processes Data]
B --> |No| F[No Action Taken]
```

**Diagram sources**
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)

**Section sources**
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)

## Third-Party Service Integration Patterns

ERPGo SaaS implements a consistent pattern for integrating with third-party services, centered around configuration management and authentication. The SystemController serves as the central point for configuring all third-party integrations, providing a unified interface for administrators to manage service connections.

Each integration follows a similar pattern:
1. Configuration settings are defined in dedicated configuration files (e.g., `google-calendar.php`, `chatify.php`)
2. Authentication credentials are stored securely in the database through the SystemController interface
3. Service-specific functionality is implemented through dedicated controllers and models
4. Integration status and settings are managed through the system settings interface

The integration system supports multiple authentication methods depending on the service requirements, including API keys, OAuth tokens, and service account credentials. Configuration data is stored in the settings table with appropriate access controls to ensure that only authorized users can modify integration settings.

For payment gateway integrations, the system supports a wide range of providers including Stripe, PayPal, Paystack, Flutterwave, Razorpay, and many others. Each payment gateway has its own configuration requirements, which are validated before saving to ensure proper setup.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [google-calendar.php](file://config/google-calendar.php#L1-L45)
- [chatify.php](file://config/chatify.php#L1-L91)

## Custom Integration Points

The SystemController provides several custom integration points that allow developers to extend the functionality of ERPGo SaaS. These integration points are exposed through both web and API routes, enabling both user-facing and programmatic access to system functionality.

Key integration endpoints include:
- Webhook configuration management (create, read, update, delete)
- Payment gateway settings configuration
- Email and notification settings
- Calendar synchronization settings
- Chat system configuration
- API authentication and token management

The system also provides API endpoints for core functionality, allowing external applications to interact with ERPGo SaaS programmatically. The API follows RESTful principles and uses token-based authentication for secure access.

```mermaid
sequenceDiagram
participant ExternalApp as External Application
participant API as ERPGo API
participant SystemController as SystemController
participant Database as Database
ExternalApp->>API : POST /api/login
API->>SystemController : Authenticate credentials
SystemController->>Database : Verify user credentials
Database-->>SystemController : Return user data
SystemController-->>API : Return authentication token
API-->>ExternalApp : Return token
ExternalApp->>API : GET /api/projects (with token)
API->>SystemController : Validate token and permissions
SystemController->>Database : Retrieve projects
Database-->>SystemController : Return project data
SystemController-->>API : Format response
API-->>ExternalApp : Return project list
```

**Diagram sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [routes/api.php](file://routes/api.php#L1-L26)
- [routes/web.php](file://routes/web.php#L1-L799)

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [routes/api.php](file://routes/api.php#L1-L26)
- [routes/web.php](file://routes/web.php#L1-L799)

## API Routes and Webhook Handling

ERPGo SaaS implements a comprehensive API routing system that handles both internal requests and external integrations. The API routes are defined in `routes/api.php` and are protected by Sanctum authentication, ensuring that only authorized clients can access the API endpoints.

The API provides endpoints for:
- User authentication (login/logout)
- Project management
- Time tracking
- Image uploads
- Various data retrieval operations

Webhook handling is implemented through the SystemController's webhook management functions. When a webhook is triggered by an event in the system, the WebhookSetting model is consulted to determine the appropriate URL and HTTP method. The system then constructs a JSON payload containing the relevant data and sends it to the configured endpoint.

The webhook system includes error handling and retry logic to ensure reliable delivery of notifications. If a webhook request fails, the system may attempt to resend the notification according to a predefined retry policy.

```mermaid
flowchart TD
A[Event Trigger] --> B[Check Webhook Settings]
B --> C{Webhook Exists?}
C --> |Yes| D[Construct JSON Payload]
D --> E[Send HTTP Request]
E --> F{Request Successful?}
F --> |Yes| G[Log Success]
F --> |No| H[Queue for Retry]
H --> I[Retry According to Policy]
I --> J{Max Retries Exceeded?}
J --> |Yes| K[Log Failure]
J --> |No| E
C --> |No| L[No Action]
```

**Diagram sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)
- [routes/api.php](file://routes/api.php#L1-L26)

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)
- [routes/api.php](file://routes/api.php#L1-L26)

## Common Integration Scenarios

ERPGo SaaS supports several common integration scenarios that enhance the functionality of the platform by connecting with external services.

### Google Calendar Event Syncing
When a new event is created in ERPGo SaaS, the system can automatically sync it with Google Calendar if the integration is enabled. This is implemented in the EventController, where the `store` method checks if Google Calendar synchronization is requested and calls the appropriate utility function to create the event in Google Calendar.

```mermaid
sequenceDiagram
participant User as User
participant ERPGo as ERPGo SaaS
participant Google as Google Calendar
User->>ERPGo : Create Event
ERPGo->>ERPGo : Validate Event Data
ERPGo->>ERPGo : Save Event to Database
ERPGo->>Google : Create Calendar Event (if synchronized)
Google-->>ERPGo : Return Event ID
ERPGo-->>User : Confirm Event Creation
```

**Diagram sources**
- [EventController.php](file://app/Http/Controllers/EventController.php#L1-L348)
- [google-calendar.php](file://config/google-calendar.php#L1-L45)

### SMS Notification Sending
The system can send SMS notifications through Twilio when important events occur. This is typically triggered by webhook events or system notifications. The SMS content is generated based on template configurations, and the message is sent through the Twilio API with the appropriate credentials.

### Payment Confirmation Receipt
When a payment is received through a payment gateway, the system processes the confirmation and triggers appropriate actions. Payment gateway webhooks are configured to notify ERPGo SaaS of successful payments, which then updates the invoice status and sends confirmation notifications to relevant parties.

**Section sources**
- [EventController.php](file://app/Http/Controllers/EventController.php#L1-L348)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)

## Security Considerations

ERPGo SaaS implements several security measures to protect API integrations and webhook communications.

### API Authentication
The API uses Laravel Sanctum for token-based authentication, requiring clients to obtain a valid API token before accessing protected endpoints. Tokens can be scoped to specific permissions, limiting the actions that can be performed through the API.

### Rate Limiting
The system implements rate limiting on API endpoints to prevent abuse and protect against denial-of-service attacks. The rate limiting configuration is defined in the RouteServiceProvider and applies to all API routes.

### Data Validation
All incoming data from API requests and webhook payloads is validated before processing. The system uses Laravel's validation features to ensure that data meets expected formats and constraints, preventing injection attacks and data corruption.

### Secure Credential Storage
Authentication credentials for third-party services are stored securely in the database, with sensitive information encrypted when possible. Access to credential configuration is restricted to users with appropriate permissions.

### Webhook Security
When receiving webhook notifications from external services, the system validates the authenticity of the requests using service-specific verification methods (e.g., signature verification for payment gateways). This prevents unauthorized parties from triggering webhook events.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1-L2710)
- [routes/api.php](file://routes/api.php#L1-L26)
- [WebhookSetting.php](file://app/Models/WebhookSetting.php#L1-L48)