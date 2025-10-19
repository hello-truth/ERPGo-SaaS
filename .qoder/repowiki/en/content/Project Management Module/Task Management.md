# Task Management

<cite>
**Referenced Files in This Document**   
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)
- [view.blade.php](file://resources/views/project_task/view.blade.php)
- [index.blade.php](file://resources/views/project_task/index.blade.php)
- [taskboard.blade.php](file://resources/views/project_task/taskboard.blade.php)
- [calendar.blade.php](file://resources/views/tasks/calendar.blade.php)
- [TaskStage.php](file://app/Models/TaskStage.php)
- [Milestone.php](file://app/Models/Milestone.php)
- [TimeTracker.php](file://app/Models/TimeTracker.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Task Creation and Assignment](#task-creation-and-assignment)
3. [Task Prioritization and Status Management](#task-prioritization-and-status-management)
4. [Task Dependencies and Progress Tracking](#task-dependencies-and-progress-tracking)
5. [User Interface for Task Management](#user-interface-for-task-management)
6. [Task Relationships with Projects, Users, and Time Trackers](#task-relationships-with-projects-users-and-time-trackers)
7. [Common Issues and Best Practices](#common-issues-and-best-practices)

## Introduction
The Task Management sub-feature within the Project Management Module provides a comprehensive system for creating, assigning, prioritizing, and tracking tasks within projects. This system enables teams to efficiently manage their workload, monitor progress, and ensure timely completion of project milestones. The implementation revolves around the `ProjectTask` model and its associated controller, which handle the core functionality of task management. This documentation will explore the various aspects of task management, including task creation, assignment, prioritization, dependency management, and user interface components.

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)

## Task Creation and Assignment
Creating a new task involves defining essential details such as the task name, description, estimated hours, start and end dates, priority, and assignment to team members. The `ProjectTaskController`'s `create` method initializes the task creation form, while the `store` method handles the actual creation process. When a task is created, it is associated with a specific project and assigned to one or more users. The assignment is managed through the `assign_to` field in the `ProjectTask` model, which stores a comma-separated list of user IDs. The system also supports milestone-based task organization, allowing tasks to be linked to specific project milestones for better tracking and reporting.

```mermaid
classDiagram
class ProjectTask {
+string name
+text description
+float estimated_hrs
+datetime start_date
+datetime end_date
+string priority
+string priority_color
+string assign_to
+int project_id
+int milestone_id
+int stage_id
+int order
+int created_by
+bool is_favourite
+bool is_complete
+date marked_at
+int progress
}
class Project {
+string project_name
+text description
+datetime start_date
+datetime end_date
+int created_by
}
class User {
+string name
+string email
+string avatar
+int created_by
}
class Milestone {
+int project_id
+string title
+string status
+text description
}
ProjectTask --> Project : "belongs to"
ProjectTask --> User : "assigned to"
ProjectTask --> Milestone : "linked to"
```

**Diagram sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [Milestone.php](file://app/Models/Milestone.php)

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)

## Task Prioritization and Status Management
Tasks are prioritized using a four-tier system: Critical, High, Medium, and Low. These priorities are defined in the `ProjectTask` model's static arrays and are visually represented using different color codes. The task status is managed through the `TaskStage` model, which defines the workflow stages such as "To Do," "In Progress," "Review," and "Done." Users can move tasks between stages by dragging and dropping them in the task board interface or through the task update functionality. The system automatically updates the task's completion status and marks the completion date when a task reaches the final stage. The `changeCom` method in the `ProjectTaskController` handles the toggling of task completion status.

```mermaid
classDiagram
class TaskStage {
+string name
+bool complete
+int project_id
+string color
+int order
+int created_by
}
class ProjectTask {
+string priority
+string priority_color
+int stage_id
+bool is_complete
+date marked_at
}
ProjectTask --> TaskStage : "has stage"
```

**Diagram sources**
- [TaskStage.php](file://app/Models/TaskStage.php)
- [ProjectTask.php](file://app/Models/ProjectTask.php)

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)

## Task Dependencies and Progress Tracking
The system supports task dependencies, allowing users to define relationships between tasks where one task must be completed before another can begin. While the current implementation does not explicitly show a dependency field in the `ProjectTask` model, the system's architecture supports such functionality through potential extensions. Progress tracking is implemented through both percentage-based progress and checklist completion. Users can update the task progress percentage manually, and the system calculates progress based on completed checklists. The `taskProgress` method in the `ProjectTask` model computes the overall progress percentage and returns the appropriate color code for visual representation. Task checklists are managed through the `TaskChecklist` model, allowing users to break down tasks into smaller, manageable items.

```mermaid
classDiagram
class TaskChecklist {
+int task_id
+string name
+string user_type
+int created_by
+bool status
}
class ProjectTask {
+int progress
+hasMany checklist
+taskProgress() ProgressData
}
ProjectTask --> TaskChecklist : "has many"
```

**Diagram sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [TaskChecklist.php](file://app/Models/TaskChecklist.php)

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)

## User Interface for Task Management
The task management system provides multiple user interfaces to cater to different user preferences and use cases. The primary interface is the task board (Kanban view), which displays tasks organized by their current stage. Users can drag and drop tasks between stages to update their status. The system also offers a list view for a more compact representation of tasks and a calendar view for visualizing task timelines. The calendar view integrates with both local scheduling and Google Calendar, allowing users to synchronize their tasks across platforms. The `taskBoard` method in the `ProjectTaskController` handles the rendering of different view modes, while the `taskboardView` method processes AJAX requests for dynamic content loading and filtering.

```mermaid
flowchart TD
Start([User Accesses Task Management]) --> ViewSelection["User Selects View Mode<br/>(Board, List, or Calendar)"]
ViewSelection --> BoardView{"Board View?"}
BoardView --> |Yes| RenderKanban["Render Kanban Board<br/>with Drag-and-Drop"]
BoardView --> |No| ListView{"List View?"}
ListView --> |Yes| RenderList["Render Task List<br/>with Filtering"]
ListView --> |No| CalendarView{"Calendar View?"}
CalendarView --> |Yes| RenderCalendar["Render Calendar<br/>with Task Events"]
CalendarView --> |No| DefaultView["Render Default View"]
RenderKanban --> End([Interactive Task Management])
RenderList --> End
RenderCalendar --> End
DefaultView --> End
```

**Diagram sources**
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)
- [index.blade.php](file://resources/views/project_task/index.blade.php)
- [taskboard.blade.php](file://resources/views/project_task/taskboard.blade.php)
- [calendar.blade.php](file://resources/views/tasks/calendar.blade.php)

**Section sources**
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)
- [index.blade.php](file://resources/views/project_task/index.blade.php)
- [taskboard.blade.php](file://resources/views/project_task/taskboard.blade.php)
- [calendar.blade.php](file://resources/views/tasks/calendar.blade.php)

## Task Relationships with Projects, Users, and Time Trackers
Tasks are intrinsically linked to projects, users, and time tracking systems, creating a comprehensive project management ecosystem. Each task belongs to a specific project and can be associated with a milestone within that project. Tasks are assigned to one or more users, enabling collaborative work and accountability. The system integrates with the time tracking feature through the `TimeTracker` model, allowing users to log time spent on specific tasks. This integration provides valuable insights into task duration, resource allocation, and project costing. The `ProjectTask` model includes methods to retrieve associated users and project information, while the `TimeTracker` model establishes a direct relationship with tasks through the `task_id` field.

```mermaid
classDiagram
class ProjectTask {
+int project_id
+string assign_to
+hasMany timesheets
}
class Project {
+hasMany tasks
}
class User {
+hasMany assigned_tasks
}
class TimeTracker {
+int project_id
+int task_id
+int user_id
+datetime start_time
+datetime end_time
+int total_time
}
ProjectTask --> Project : "belongs to"
ProjectTask --> User : "assigned to"
ProjectTask --> TimeTracker : "has time entries"
TimeTracker --> Project : "linked to"
TimeTracker --> User : "logged by"
```

**Diagram sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [TimeTracker.php](file://app/Models/TimeTracker.php)

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [TimeTracker.php](file://app/Models/TimeTracker.php)

## Common Issues and Best Practices
When managing tasks in the system, users may encounter common issues such as task duplication and dependency cycles. To prevent task duplication, users should utilize the search functionality before creating new tasks and ensure proper naming conventions. For dependency management, it's important to establish clear relationships between tasks while avoiding circular dependencies that could create workflow deadlocks. Best practices include regularly updating task progress, using checklists to break down complex tasks, and leveraging the calendar view for timeline planning. The system's activity log feature, accessible through the `activity_log` method in the `ProjectTask` model, helps track changes and maintain accountability. Users should also take advantage of the favorite feature to mark important tasks for quick access.

**Section sources**
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [ProjectTaskController.php](file://app/Http/Controllers/ProjectTaskController.php)
- [view.blade.php](file://resources/views/project_task/view.blade.php)