# Time Tracking

<cite>
**Referenced Files in This Document**   
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
The Time Tracking sub-feature within the Project Management Module enables users to monitor work hours through both manual entries and automated tracking with screenshot capture. This system supports accurate timesheet generation, task-based time logging, and visual verification of work activity. The implementation revolves around three core models: TimeTracker for tracking sessions, TrackPhoto for storing captured screenshots, and Timesheet for recording daily time entries. This documentation provides a comprehensive overview of the time tracking functionality, including technical implementation, user interface elements, data relationships, and best practices for usage.

## Project Structure
The time tracking functionality is organized across the application's model, controller, and migration layers. The core components are located in specific directories within the Laravel-based ERP system. The models reside in the `app/Models` directory, controllers in `app/Http/Controllers`, and database migrations in the `database/migrations` directory. The feature integrates with the project management module through relationships with Project and ProjectTask models, while maintaining its own dedicated data structures for time entries and screenshot captures.

```mermaid
graph TB
subgraph "Models"
TimeTracker[TimeTracker.php]
TrackPhoto[TrackPhoto.php]
Timesheet[Timesheet.php]
end
subgraph "Controllers"
TimeTrackerController[TimeTrackerController.php]
TimesheetController[TimesheetController.php]
end
subgraph "Database"
Migration1[create_time_trackers_table.php]
Migration2[create_track_photos_table.php]
Migration3[create_timesheets_table.php]
end
TimeTrackerController --> TimeTracker
TimesheetController --> Timesheet
TimeTracker --> TrackPhoto
Migration1 --> TimeTracker
Migration2 --> TrackPhoto
Migration3 --> Timesheet
```

**Diagram sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php)

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php)

## Core Components
The time tracking system consists of three primary models that work together to capture, store, and report time data. The TimeTracker model manages active tracking sessions with start/stop functionality and duration calculation. The TrackPhoto model stores screenshots captured during tracking sessions for activity verification. The Timesheet model records daily time entries that can be generated from tracking sessions or entered manually. These components are supported by corresponding controllers that handle user interactions, data processing, and API endpoints for the time tracking interface.

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)

## Architecture Overview
The time tracking architecture follows a layered approach with clear separation between data storage, business logic, and user interface. The system captures time data through both automated tracking sessions and manual entries, storing this information in dedicated database tables. The TimeTracker model serves as the central component for active time tracking, coordinating with the TrackPhoto model for screenshot capture and the Timesheet model for time entry recording. Controllers handle user requests, validate input, and orchestrate data flow between the interface and database layers.

```mermaid
graph TD
A[User Interface] --> B[TimeTrackerController]
A --> C[TimesheetController]
B --> D[TimeTracker Model]
C --> E[Timesheet Model]
D --> F[TrackPhoto Model]
D --> G[Database]
E --> G[Database]
F --> G[Database]
G --> H[Time Trackers Table]
G --> I[Track Photos Table]
G --> J[Timesheets Table]
```

**Diagram sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php)

## Detailed Component Analysis

### TimeTracker Model Analysis
The TimeTracker model represents active time tracking sessions and captures essential information about work periods. It includes fields for project and task associations, tracking status, timestamps for start and end times, and calculated total duration. The model also supports billable time tracking and includes user and creator references for access control and reporting purposes.

```mermaid
classDiagram
class TimeTracker {
+integer project_id
+integer task_id
+text tag_id
+string name
+integer is_billable
+dateTime start_time
+dateTime end_time
+string total_time
+string is_active
+integer created_by
+integer user_id
+timestamps
+getProjectNameAttribute()
+getProjectTaskAttribute()
+getTotalAttribute()
}
TimeTracker --> Project : "belongsTo"
TimeTracker --> ProjectTask : "belongsTo"
TimeTracker --> TrackPhoto : "hasMany"
```

**Diagram sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php)

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php#L1-L55)
- [create_time_trackers_table.php](file://database/migrations/2020_08_26_093539_create_time_trackers_table.php#L1-L43)

### TrackPhoto Model Analysis
The TrackPhoto model stores screenshots captured during time tracking sessions for activity verification. Each screenshot is associated with a specific time tracking session and user, with storage path information and timestamps for when the capture occurred. This model enables visual confirmation of work being performed during tracked time periods.

```mermaid
classDiagram
class TrackPhoto {
+integer track_id
+integer user_id
+string img_path
+dateTime time
+string status
+timestamps
}
TrackPhoto --> TimeTracker : "belongsTo"
TrackPhoto --> User : "belongsTo"
```

**Diagram sources**
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php)

**Section sources**
- [TrackPhoto.php](file://app/Models/TrackPhoto.php#L1-L10)
- [create_track_photos_table.php](file://database/migrations/2021_09_03_112043_create_track_photos_table.php#L1-L36)

### Timesheet Model Analysis
The Timesheet model handles daily time entries that can be created manually or generated from time tracking sessions. It records time spent on specific tasks and projects with date-based entries, supporting detailed time reporting and payroll processing. The model includes relationships to project and task entities for proper context and reporting.

```mermaid
classDiagram
class Timesheet {
+integer project_id
+integer task_id
+date date
+time time
+text description
+integer created_by
+timestamps
+project()
+task()
}
Timesheet --> Project : "belongsTo"
Timesheet --> ProjectTask : "belongsTo"
```

**Diagram sources**
- [Timesheet.php](file://app/Models/Timesheet.php)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php)

**Section sources**
- [Timesheet.php](file://app/Models/Timesheet.php#L1-L27)
- [create_timesheets_table.php](file://database/migrations/2021_03_23_032633_create_timesheets_table.php#L1-L39)

### TimeTracker Controller Analysis
The TimeTrackerController manages the lifecycle of time tracking sessions, including viewing, creating, updating, and deleting trackers. It handles screenshot management operations such as viewing and removing captured images. The controller implements access control to ensure users can only manage their own tracking data or data they have permission to access.

```mermaid
sequenceDiagram
participant User
participant TimeTrackerController
participant TimeTracker
participant TrackPhoto
User->>TimeTrackerController : Request tracker list
TimeTrackerController->>TimeTracker : Query trackers by user/creator
TimeTracker-->>TimeTrackerController : Return tracker data
TimeTrackerController-->>User : Display tracker list
User->>TimeTrackerController : Request tracker images
TimeTrackerController->>TimeTracker : Validate tracker ownership
TimeTracker-->>TimeTrackerController : Return tracker
TimeTrackerController->>TrackPhoto : Query images by track_id
TrackPhoto-->>TimeTrackerController : Return images
TimeTrackerController-->>User : Display images
User->>TimeTrackerController : Request remove tracker
TimeTrackerController->>TimeTracker : Find tracker by ID
TimeTracker->>TimeTracker : Delete tracker
TimeTracker-->>TimeTrackerController : Confirm deletion
TimeTrackerController-->>User : Return success response
```

**Diagram sources**
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)

**Section sources**
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php#L1-L154)

### Timesheet Controller Analysis
The TimesheetController handles all operations related to timesheet entries, including creation, editing, viewing, and deletion. It supports both individual timesheet management and bulk operations through the timesheet interface. The controller includes functionality for filtering timesheets by date ranges and projects, as well as generating HTML for dynamic interface updates.

```mermaid
sequenceDiagram
participant User
participant TimesheetController
participant Timesheet
participant Project
User->>TimesheetController : Request timesheet view
TimesheetController->>Project : Validate project access
Project-->>TimesheetController : Return project
TimesheetController-->>User : Display timesheet interface
User->>TimesheetController : Request timesheet creation
TimesheetController->>Timesheet : Create new timesheet
Timesheet-->>TimesheetController : Return timesheet
TimesheetController-->>User : Display creation form
User->>TimesheetController : Submit timesheet data
TimesheetController->>Timesheet : Validate and store data
Timesheet-->>TimesheetController : Confirm save
TimesheetController-->>User : Redirect with success message
```

**Diagram sources**
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)

**Section sources**
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php#L1-L525)

## Dependency Analysis
The time tracking system has dependencies on several core components within the ERP application. The TimeTracker, TrackPhoto, and Timesheet models depend on the Project and ProjectTask models for task context and reporting. User authentication and authorization are required for access control, with dependencies on the User model and authentication system. The system also relies on utility functions for time calculation and date manipulation.

```mermaid
graph TD
TimeTracker --> Project
TimeTracker --> ProjectTask
TimeTracker --> User
TrackPhoto --> TimeTracker
TrackPhoto --> User
Timesheet --> Project
Timesheet --> ProjectTask
Timesheet --> User
TimeTrackerController --> TimeTracker
TimeTrackerController --> TrackPhoto
TimesheetController --> Timesheet
TimesheetController --> Project
TimesheetController --> ProjectTask
TimesheetController --> Utility
```

**Diagram sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)

## Performance Considerations
The time tracking system is designed with performance in mind, particularly for operations involving large datasets. The TimesheetController includes optimized database queries with joins and grouping to minimize database round trips when displaying timesheet data. The system uses Laravel's Eloquent ORM for efficient data access and implements proper indexing on database tables to support fast lookups. For screenshot storage, the system uses file system storage with path references in the database rather than storing binary data directly in the database.

## Troubleshooting Guide
Common issues with the time tracking system include inaccurate time calculations, missing screenshot captures, and permission errors when accessing tracking data. For inaccurate time tracking, verify that system clocks are synchronized and that time zone settings are correct. For screenshot capture issues, check file storage permissions and ensure the screenshot capture service is running. Permission errors typically occur when users attempt to access tracking data they don't have rights to view; verify the user's role and access permissions in the system. When troubleshooting, check application logs for error messages and validate that all required dependencies are properly configured.

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [TimesheetController.php](file://app/Http/Controllers/TimesheetController.php)

## Conclusion
The Time Tracking sub-feature provides a comprehensive solution for monitoring work hours within the Project Management Module. By combining automated time tracking with screenshot verification and manual timesheet entries, the system offers flexibility and accuracy in time recording. The implementation follows Laravel best practices with clear separation of concerns between models, controllers, and database layers. The system supports detailed reporting, access control, and integration with project and task management workflows, making it a valuable tool for project oversight and payroll processing.