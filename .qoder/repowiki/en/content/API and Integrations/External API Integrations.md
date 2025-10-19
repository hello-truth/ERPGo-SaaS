# External API Integrations

<cite>
**Referenced Files in This Document**   
- [SystemController.php](file://app/Http/Controllers/SystemController.php)
- [google-calendar.php](file://config/google-calendar.php)
- [chatify.php](file://config/chatify.php)
- [services.php](file://config/services.php)
- [Utility.php](file://app/Models/Utility.php)
- [code.js](file://public/js/chatify/code.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Google Calendar Integration](#google-calendar-integration)
3. [Twilio SMS Integration](#twilio-sms-integration)
4. [Chatify Chat System Integration](#chatify-chat-system-integration)
5. [Configuration Options](#configuration-options)
6. [Common Issues and Solutions](#common-issues-and-solutions)
7. [Conclusion](#conclusion)

## Introduction
ERPGo SaaS provides robust external API integrations to enhance business operations through Google Calendar for event synchronization, Twilio for SMS notifications, and Chatify for real-time communication. These integrations streamline workflows by enabling bidirectional data flow, automated notifications, and instant messaging capabilities. This document details the implementation of these integrations, focusing on authentication mechanisms, data synchronization patterns, message delivery tracking, and real-time communication setup. The content is designed to be accessible to beginners while offering technical depth for experienced developers working with the ERPGo SaaS platform.

## Google Calendar Integration

The Google Calendar integration in ERPGo SaaS enables bidirectional event synchronization between the system and Google Calendar. This integration supports both service account and OAuth authentication methods, allowing events from various modules such as meetings, holidays, interviews, and project tasks to be synchronized with Google Calendar.

The integration is configured through the `google-calendar.php` configuration file, which specifies the authentication profile (service account or OAuth), credentials path, calendar ID, and user impersonation settings. The system uses the `google-clender-id` setting stored in the database and the JSON credentials file uploaded through the company settings interface to establish the connection.

Event synchronization is implemented through the `Utility::addCalendarData()` method, which creates Google Calendar events with specific attributes including title, start and end dates, and color coding based on event type. The system supports synchronization for multiple modules including holidays, meetings, project tasks, and interview schedules, with users able to opt-in to synchronization when creating events.

Calendar views across different modules (meetings, zoom meetings, holidays, and interview schedules) include a calendar type selector that allows users to switch between Google Calendar and local calendar views. When Google Calendar is selected, the frontend makes AJAX requests to fetch event data, which is then rendered using FullCalendar.

**Section sources**
- [google-calendar.php](file://config/google-calendar.php#L1-L44)
- [Utility.php](file://app/Models/Utility.php#L4496-L4527)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1893-L1934)
- [create.blade.php](file://resources/views/holiday/create.blade.php#L26-L47)
- [calender.blade.php](file://resources/views/meeting/calender.blade.php#L89-L116)

## Twilio SMS Integration

The Twilio SMS integration in ERPGo SaaS enables automated SMS notifications for various business events including customer creation, vendor registration, invoice generation, bill creation, proposal submission, payment processing, and invoice reminders. This integration enhances communication by providing instant notifications to stakeholders via SMS.

Configuration of the Twilio integration is handled through the `saveTwilioSettings` method in the SystemController, which stores the Twilio SID, token, and sender number in the database settings table. The system also maintains notification preferences for different event types, allowing administrators to enable or disable specific notification categories.

The integration follows a pattern where various controllers check the Twilio notification settings before sending messages. For example, when a new customer is created, the CustomerController checks if `twilio_customer_notification` is enabled before calling `Utility::send_twilio_msg()`. Similar patterns are implemented in BillController, InvoiceController, and various payment controllers (Aamarpay, AuthorizeNet, BenefitPayment, etc.) for their respective notification types.

Message delivery is handled by the `send_twilio_msg` method in the Utility class, which uses the stored Twilio credentials to send SMS messages to recipients. The system supports dynamic message content based on the notification type and includes relevant details such as invoice amounts, bill information, or customer details in the messages.

**Section sources**
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1893-L1934)
- [company.blade.php](file://resources/views/settings/company.blade.php#L4713-L4865)
- [CustomerController.php](file://app/Http/Controllers/CustomerController.php#L137-L139)
- [BillController.php](file://app/Http/Controllers/BillController.php#L196-L198)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L169)

## Chatify Chat System Integration

The Chatify integration provides real-time communication capabilities within ERPGo SaaS, enabling users to exchange messages instantly. The system is built on Pusher for real-time event broadcasting and includes features such as typing indicators, message receipts, and user presence management.

The integration is configured through the `chatify.php` configuration file, which defines the messenger display name, package path, routes configuration, Pusher API credentials, user avatar settings, and file attachment options. The Pusher configuration includes the app key, secret, ID, cluster, and TLS settings, which are typically stored as environment variables.

Real-time functionality is implemented through JavaScript event binding in the `code.js` file. The system subscribes to a private Pusher channel named 'private-chatify' and listens for 'messaging' events to append new messages to the chat interface. It also listens for 'client-typing' events to show typing indicators when users are composing messages.

The messaging interface includes form submission handling, where the message form prevents default submission and calls the `sendMessage()` function. The system also handles keyboard events, allowing users to send messages with the Enter key (with Shift+Enter for new lines). Connection state monitoring ensures the system displays appropriate internet connectivity status, and the UI includes tabs for switching between different views and information panels.

**Section sources**
- [chatify.php](file://config/chatify.php#L1-L90)
- [code.js](file://public/js/chatify/code.js#L474-L502)
- [code.js](file://public/js/chatify/code.js#L946-L983)
- [code.js](file://public/js/chatify/code.js#L1024-L1044)

## Configuration Options

ERPGo SaaS provides comprehensive configuration options for external API integrations through both configuration files and database-stored settings. The system uses a hybrid approach where core integration parameters are defined in configuration files, while user-specific settings are stored in the database and managed through the admin interface.

For Google Calendar integration, configuration is split between the `google-calendar.php` file and database settings. The configuration file defines the authentication method and credential paths, while the database stores the calendar ID and JSON file path, which are set through the company settings interface.

Twilio configuration is entirely database-driven, with the SystemController storing Twilio credentials (SID, token, sender number) and notification preferences in the settings table. This allows multiple companies within the SaaS platform to have different Twilio configurations.

Chatify configuration combines file-based and environment-based settings. The `chatify.php` file defines the messenger name, route prefix, middleware, and attachment settings, while Pusher credentials are typically set as environment variables for security.

The system also integrates with the Laravel `services.php` configuration file, which provides a standard location for third-party service credentials including Mailgun, Postmark, AWS, and Resend, following Laravel's convention for service configuration.

```mermaid
flowchart TD
A[Configuration Files] --> B[google-calendar.php]
A --> C[chatify.php]
A --> D[services.php]
E[Database Settings] --> F[Google Calendar ID]
E --> G[Twilio Credentials]
E --> H[Notification Preferences]
I[Environment Variables] --> J[Pusher Credentials]
I --> K[Google Calendar Settings]
B --> K
C --> J
D --> L[Third-party Services]
```

**Diagram sources**
- [google-calendar.php](file://config/google-calendar.php#L1-L44)
- [chatify.php](file://config/chatify.php#L1-L90)
- [services.php](file://config/services.php#L1-L51)

**Section sources**
- [google-calendar.php](file://config/google-calendar.php#L1-L44)
- [chatify.php](file://config/chatify.php#L1-L90)
- [services.php](file://config/services.php#L1-L51)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1893-L1934)

## Common Issues and Solutions

### Token Expiration
For Google Calendar OAuth integration, access tokens may expire, requiring re-authentication. The system should implement token refresh mechanisms and provide clear error messages when API calls fail due to expired tokens. Administrators should be notified to reauthorize the integration when necessary.

### Rate Limiting
Google Calendar API has rate limits that may be exceeded during bulk operations. The system should implement exponential backoff strategies and queue-based processing for large numbers of events. For Twilio, message sending should be throttled according to Twilio's rate limits to avoid service suspension.

### Network Timeouts
External API calls may fail due to network issues. The system should implement retry mechanisms with appropriate delays and fallback strategies. For critical operations like payment confirmations, the system should log failed attempts and provide manual retry options in the admin interface.

### Configuration Errors
Misconfigured credentials are a common issue. The system should validate API credentials during setup and provide test functionality where possible. For Twilio, this could include a test message feature to verify the configuration.

### Data Synchronization Conflicts
Bidirectional synchronization between Google Calendar and ERPGo may lead to conflicts. The system should implement conflict resolution strategies, such as last-write-wins or manual conflict resolution interfaces, and maintain synchronization logs for troubleshooting.

**Section sources**
- [google-calendar.php](file://config/google-calendar.php#L1-L44)
- [SystemController.php](file://app/Http/Controllers/SystemController.php#L1893-L1934)
- [Utility.php](file://app/Models/Utility.php#L4496-L4527)

## Conclusion
The external API integrations in ERPGo SaaS provide powerful connectivity with Google Calendar, Twilio, and Chatify services, enhancing the platform's functionality for business operations. The Google Calendar integration enables seamless event synchronization across multiple modules, while Twilio SMS notifications keep stakeholders informed of important business events. The Chatify integration provides real-time communication capabilities within the platform. These integrations are configurable through both configuration files and database settings, allowing for flexible deployment in multi-tenant SaaS environments. By understanding the implementation details and common issues outlined in this document, administrators and developers can effectively manage and troubleshoot these integrations to ensure reliable operation.