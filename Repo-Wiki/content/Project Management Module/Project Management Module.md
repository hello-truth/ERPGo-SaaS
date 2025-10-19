# Project Management Module

<cite>
**Referenced Files in This Document**   
- [Project.php](file://app/Models/Project.php)
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [Milestone.php](file://app/Models/Milestone.php)
- [TimeTracker.php](file://app/Models/TimeTracker.php)
- [ProjectUser.php](file://app/Models/ProjectUser.php)
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php)
- [gantt.blade.php](file://resources/views/projects/gantt.blade.php)
- [view.blade.php](file://resources/views/projects/view.blade.php)
- [index.blade.php](file://resources/views/project_task/index.blade.php)
- [taskboard.blade.php](file://resources/views/project_task/taskboard.blade.php)
</cite>

## Table of Contents
1. [Project Tracking](#project-tracking)
2. [Task Management System](#task-management-system)
3. [Time Tracking Functionality](#time-tracking-functionality)
4. [Resource Allocation Features](#resource-allocation-features)
5. [ProjectTask Model Implementation](#projecttask-model-implementation)
6. [Common Project Management Workflows](#common-project-management-workflows)
7. [Integration with Gantt Charts, Calendars, and Reporting](#integration-with-gantt-charts-calendars-and-reporting)

## Project Tracking

The ERPGo SaaS Project Management Module provides comprehensive project tracking capabilities through a structured system of project creation, milestone management, and progress monitoring. Projects are created with essential attributes including project name, start and end dates, client association, budget, estimated hours, status, and description. The system supports image uploads for project identification and allows tagging for organizational purposes.

Milestone management is implemented through the Milestone model, which associates with projects and includes fields for title, status, description, cost, start date, and due date. Milestones serve as key progress indicators within a project lifecycle, allowing teams to break down large projects into manageable phases. The system calculates milestone progress based on completion percentages, providing visual indicators of advancement.

Progress monitoring is facilitated through multiple metrics including task completion rates, budget utilization, time spent versus estimated hours, and days remaining against the project timeline. The system automatically calculates project progress by comparing completed tasks against total tasks, with visual color-coding based on percentage completion. Detailed analytics provide insights into task completion, expense tracking, user assignment status, and time allocation.

```mermaid
classDiagram
class Project {
+string project_name
+datetime start_date
+datetime end_date
+integer client_id
+string project_image
+decimal budget
+decimal estimated_hrs
+integer project_stage_id
+text description
+string status
+string tags
+integer created_by
+getImgImageAttribute() string
+projectHrs(project_id) array
+projectTask(id) Collection
+project_progress(project, last_task) array
+tasks() HasMany
+users() BelongsToMany
+milestones() HasMany
+expense() HasMany
+timesheets() HasMany
}
class Milestone {
+integer project_id
+string title
+string status
+text description
+decimal cost
+datetime start_date
+datetime due_date
+tasks() HasMany
}
Project --> Milestone : "has many"
Project --> ProjectTask : "has many"
Project --> User : "belongs to many"
Project --> ProjectExpense : "has many"
Project --> Timesheet : "has many"
```

**Diagram sources**
- [Project.php](file://app/Models/Project.php#L1-L488)
- [Milestone.php](file://app/Models/Milestone.php#L1-L21)

**Section sources**
- [Project.php](file://app/Models/Project.php#L1-L488)
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [Milestone.php](file://app/Models/Milestone.php#L1-L21)

## Task Management System

The task management system in ERPGo SaaS provides a comprehensive framework for task creation, assignment, prioritization, and dependency management. Tasks are created within the context of specific projects and can be assigned to one or more users, with support for multiple assignees through comma-separated user IDs. The system implements a priority system with four levels: Critical, High, Medium, and Low, each associated with a specific color code for visual identification.

Task creation includes essential fields such as name, description, estimated hours, start and end dates, priority level, assignees, project association, milestone linkage, stage assignment, and order positioning. Tasks are organized into customizable stages that represent workflow progression, allowing teams to define their own process flows. The system supports task dependencies through milestone associations, where tasks can be linked to specific project milestones.

The interface provides multiple views for task management including list, grid, and taskboard layouts. The taskboard view implements a Kanban-style interface where tasks can be dragged and dropped between stages, automatically updating their status and completion metrics. Each task supports detailed tracking through checklists, comments, file attachments, and activity logs. The system also supports favoriting tasks for quick access to important items.

```mermaid
classDiagram
class ProjectTask {
+string name
+text description
+decimal estimated_hrs
+datetime start_date
+datetime end_date
+string priority
+string priority_color
+string assign_to
+integer project_id
+integer milestone_id
+integer stage_id
+integer order
+integer created_by
+boolean is_favourite
+boolean is_complete
+date marked_at
+integer progress
+milestone() HasOne
+users() Collection
+project() HasOne
+stage() HasOne
+checklist() HasMany
+taskFiles() HasMany
+comments() HasMany
+timesheets() HasMany
}
class TaskStage {
+string name
+integer order
+integer created_by
}
class TaskChecklist {
+string name
+integer task_id
+string user_type
+integer created_by
+boolean status
}
class TaskFile {
+integer task_id
+string file
+string name
+string extension
+integer created_by
+string user_type
}
class TaskComment {
+integer task_id
+integer user_id
+text comment
+integer created_by
+string user_type
}
ProjectTask --> TaskStage : "belongs to"
ProjectTask --> Milestone : "belongs to"
ProjectTask --> Project : "belongs to"
ProjectTask --> TaskChecklist : "has many"
ProjectTask --> TaskFile : "has many"
ProjectTask --> TaskComment : "has many"
ProjectTask --> Timesheet : "has many"
ProjectTask --> User : "assigned to many"
```

**Diagram sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)
- [TaskStage.php](file://app/Models/TaskStage.php)
- [TaskChecklist.php](file://app/Models/TaskChecklist.php)

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php#L1-L1084)
- [taskboard.blade.php](file://resources/views/project_task/taskboard.blade.php)

## Time Tracking Functionality

The time tracking functionality in ERPGo SaaS provides both manual entry and automated time tracking capabilities with screenshot capture. The TimeTracker model serves as the core component for recording time entries, capturing essential data including project ID, task ID, active status, tag ID, name, billable status, start time, end time, total time, user ID, and creator ID. The system automatically calculates total time from start and end timestamps and provides formatted display through accessor methods.

Manual time entry is supported through intuitive interfaces that allow users to input time spent on specific tasks, with options to mark entries as billable for client invoicing purposes. The system validates time entries and ensures proper association with projects and tasks. Automated time tracking is implemented through a timer functionality that records active work sessions, capturing start and end times automatically when users begin and end their work on specific tasks.

The system integrates screenshot capture functionality through the TrackPhoto model, which associates with time tracker entries to provide visual verification of work completed. This feature enhances accountability and provides documentation for client billing and project auditing purposes. Time entries are organized and displayed in weekly timesheet formats, allowing users to view and manage their time allocations across multiple projects and tasks.

```mermaid
classDiagram
class TimeTracker {
+integer project_id
+integer task_id
+boolean is_active
+integer tag_id
+string name
+boolean is_billable
+datetime start_time
+datetime end_time
+integer total_time
+integer user_id
+integer created_by
+getProjectNameAttribute() string
+getProjectTaskAttribute() string
+getTotalAttribute() string
}
class TrackPhoto {
+integer track_id
+string img_path
+integer user_id
+integer created_by
}
class Timesheet {
+integer project_id
+integer task_id
+date date
+string time
+integer created_by
}
TimeTracker --> Project : "belongs to"
TimeTracker --> ProjectTask : "belongs to"
TimeTracker --> User : "belongs to"
TimeTracker --> TrackPhoto : "has many"
Timesheet --> Project : "belongs to"
Timesheet --> ProjectTask : "belongs to"
Timesheet --> User : "belongs to"
```

**Diagram sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php#L1-L56)
- [TrackPhoto.php](file://app/Models/TrackPhoto.php)
- [Timesheet.php](file://app/Models/Timesheet.php)

**Section sources**
- [TimeTracker.php](file://app/Models/TimeTracker.php#L1-L56)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php#L1-L155)
- [timesheets](file://resources/views/projects/timesheets)

## Resource Allocation Features

The resource allocation features in ERPGo SaaS provide robust team assignment and workload management capabilities. Team assignment is implemented through the ProjectUser model, which creates many-to-many relationships between projects and users, allowing multiple team members to be assigned to individual projects. The system tracks which users are invited to projects and by whom, providing audit trails for team composition changes.

Workload management is facilitated through comprehensive tracking of task assignments, time allocations, and progress metrics. The system calculates allocated hours for tasks within projects, allowing managers to assess resource distribution and identify potential bottlenecks. Project progress is calculated based on task completion rates, with visual indicators that help identify projects that may require additional resources or attention.

The interface provides multiple views for resource management, including project-specific team views and system-wide resource allocation overviews. Users can be invited to projects through dedicated invitation workflows that send notifications and update project membership records. The system also tracks user availability through time tracking data, providing insights into actual versus allocated work hours.

```mermaid
classDiagram
class ProjectUser {
+integer project_id
+integer user_id
+integer invited_by
+projectUsers() HasOne
}
class User {
+string name
+string email
+string avatar
+string type
+integer created_by
}
class Project {
+string project_name
+datetime start_date
+datetime end_date
+integer client_id
+users() BelongsToMany
}
Project --> ProjectUser : "has many"
User --> ProjectUser : "has many"
ProjectUser --> User : "belongs to"
```

**Diagram sources**
- [ProjectUser.php](file://app/Models/ProjectUser.php#L1-L22)
- [Project.php](file://app/Models/Project.php#L1-L488)
- [User.php](file://app/Models/User.php)

**Section sources**
- [ProjectUser.php](file://app/Models/ProjectUser.php#L1-L22)
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [users.blade.php](file://resources/views/projects/users.blade.php)

## ProjectTask Model Implementation

The ProjectTask model serves as the central component for task management within the ERPGo SaaS Project Management Module, implementing relationships with projects, users, and time trackers. The model defines fillable attributes including name, description, estimated hours, dates, priority, assignment data, project and milestone associations, stage information, ordering, creation metadata, and completion status.

The model establishes several key relationships: a one-to-one relationship with milestones, a method to retrieve assigned users through comma-separated IDs, a one-to-one relationship with projects, a one-to-one relationship with task stages, and many-to-many relationships with checklists, files, comments, and time trackers. The implementation includes static methods for priority levels and color coding, facilitating consistent UI representation across the application.

The model includes specialized methods for task deletion that cascade to related records including attachments, timesheets, checklists, and comments, ensuring data integrity. It also implements a comprehensive method for retrieving sectioned task lists organized by milestones, supporting the milestone-based project organization approach. The task progress calculation method integrates with utility functions to provide color-coded progress indicators based on checklist completion rates.

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)
- [Project.php](file://app/Models/Project.php#L1-L488)
- [TimeTracker.php](file://app/Models/TimeTracker.php#L1-L56)

## Common Project Management Workflows

The ERPGo SaaS Project Management Module supports several common workflows that streamline project execution. The project creation workflow begins with defining project details including name, dates, budget, and description, followed by team assignment and milestone planning. Upon creation, the system automatically generates project records, associates team members, and sends notification emails to involved parties.

The task assignment workflow allows project managers to create tasks within projects, assign them to team members, set priorities and deadlines, and link them to specific milestones. When tasks are assigned, the system sends notifications to assignees and updates project dashboards with the new task information. Team members can then update task progress, add comments, upload files, and mark tasks as complete.

The time tracking workflow supports both manual entry and automated tracking. Users can log time against specific tasks, with options to mark entries as billable. The automated tracking system captures work sessions with optional screenshot verification, providing detailed records of time spent on project activities. These time entries are aggregated into weekly timesheets for review and approval.

```mermaid
sequenceDiagram
participant PM as Project Manager
participant System as ERPGo System
participant Team as Team Member
participant Client as Client
PM->>System : Create Project (name, dates, budget)
System->>System : Store Project Data
System->>System : Assign Team Members
System->>Client : Send Notification Email
System->>PM : Display Project Dashboard
PM->>System : Create Task (name, assignees, deadline)
System->>System : Store Task Data
System->>Team : Send Assignment Notification
System->>PM : Update Project Dashboard
Team->>System : Start Time Tracker
System->>System : Record Start Time
System->>System : Capture Screenshots (optional)
Team->>System : Stop Time Tracker
System->>System : Calculate Duration
System->>System : Store Time Entry
Team->>System : Update Task Status
System->>System : Update Task Progress
System->>PM : Update Dashboard Metrics
```

**Diagram sources**
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php#L1-L1084)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php#L1-L155)

**Section sources**
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php#L1-L1084)
- [TimeTrackerController.php](file://app/Http/Controllers/TimeTrackerController.php#L1-L155)

## Integration with Gantt Charts, Calendars, and Reporting

The ERPGo SaaS Project Management Module integrates with Gantt charts, calendars, and reporting systems to provide comprehensive project visualization and analytics. The Gantt chart integration, accessible through the gantt.blade.php view, displays project tasks with their start and end dates, progress percentages, and priority-based color coding. Tasks are represented as horizontal bars positioned according to their timeline, allowing users to visualize project schedules and identify potential scheduling conflicts.

Calendar integration is implemented through Google Calendar synchronization, allowing tasks to be automatically added to users' calendars when created or updated. This integration ensures that project deadlines and milestones are visible in users' daily schedules, improving time management and deadline awareness. The system also supports calendar views of tasks, allowing users to see their workload distributed across days and weeks.

Reporting capabilities include project status dashboards that display key metrics such as task completion rates, budget utilization, time spent versus estimated hours, and milestone progress. The system generates visual charts showing task completion trends and time tracking patterns over the past seven days. Comprehensive project reports provide detailed breakdowns of all project aspects, including tasks, expenses, time entries, and team performance.

```mermaid
graph TB
subgraph "Project Management Module"
Gantt[Gantt Chart View]
Calendar[Calendar Integration]
Reports[Reporting System]
end
subgraph "Data Sources"
Projects[Projects]
Tasks[Tasks]
Time[Time Entries]
Milestones[Milestones]
end
Projects --> Gantt
Tasks --> Gantt
Tasks --> Calendar
Milestones --> Gantt
Projects --> Reports
Tasks --> Reports
Time --> Reports
Milestones --> Reports
Gantt --> UI[User Interface]
Calendar --> UI
Reports --> UI
```

**Diagram sources**
- [gantt.blade.php](file://resources/views/projects/gantt.blade.php)
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [view.blade.php](file://resources/views/projects/view.blade.php)

**Section sources**
- [gantt.blade.php](file://resources/views/projects/gantt.blade.php)
- [ProjectController.php](file://app/Http/Controllers/ProjectController.php#L1-L1824)
- [view.blade.php](file://resources/views/projects/view.blade.php)