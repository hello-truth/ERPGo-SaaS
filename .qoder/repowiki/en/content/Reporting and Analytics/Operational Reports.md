# Operational Reports

<cite>
**Referenced Files in This Document**   
- [ReportController.php](file://app/Http/Controllers/ReportController.php)
- [SalesReportExport.php](file://app/Exports/SalesReportExport.php)
- [LeaveReportExport.php](file://app/Exports/LeaveReportExport.php)
- [task_reportExport.php](file://app/Exports/task_reportExport.php)
- [TransactionExport.php](file://app/Exports/TransactionExport.php)
- [SalesReport.php](file://app/Traits/SalesReport.php)
- [Leave.php](file://app/Models/Leave.php)
- [ProjectTask.php](file://app/Models/ProjectTask.php)
- [Transaction.php](file://app/Models/Transaction.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Sales Reports](#sales-reports)
3. [Leave Reports](#leave-reports)
4. [Task Reports](#task-reports)
5. [Transaction Reports](#transaction-reports)
6. [ReportController Methods](#reportcontroller-methods)
7. [Data Sources and Module Integration](#data-sources-and-module-integration)
8. [Filter Options](#filter-options)
9. [Common Reporting Issues](#common-reporting-issues)
10. [Interpreting Operational Metrics](#interpreting-operational-metrics)

## Introduction
ERPGo SaaS provides comprehensive operational reporting capabilities across sales, HR, project management, and financial functions. The system enables businesses to generate detailed reports that aggregate data from CRM, HRM, accounting, and project modules. This documentation details the implementation of key operational reports including sales, leave, task, and transaction reports, explaining how data is collected, processed, and presented for business decision-making.

The reporting system is built around the ReportController which orchestrates data aggregation from various modules. Export classes handle the formatting and generation of reports in Excel format, while filter options allow users to customize reports by date ranges, departments, employees, and status types. The system integrates with core business functions to provide a unified view of organizational performance.

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L50)

## Sales Reports
Sales reports in ERPGo SaaS provide detailed insights into revenue generation, customer purchasing patterns, and product performance. The system offers two primary sales report types: customer-based sales reports and item-based sales reports. Customer-based reports show sales volume by customer, including invoice count, total sales, and sales with tax. Item-based reports focus on product performance, displaying quantity sold, total amount, and average amount per item.

The sales reporting functionality is implemented through the SalesReportExport class which formats data for Excel export. The report data is sourced from the Invoice and InvoiceProduct models, aggregating information across completed invoices. The SalesReport trait contains the core logic for retrieving invoice items and customers within specified date ranges, calculating key metrics such as total sales and average pricing.

```mermaid
flowchart TD
Start([Generate Sales Report]) --> SelectType["Select Report Type<br/>(Customer or Item)"]
SelectType --> SetDateRange["Set Date Range<br/>(Start and End Date)"]
SetDateRange --> RetrieveData["Retrieve Data from<br/>Invoice and InvoiceProduct Models"]
RetrieveData --> CalculateMetrics["Calculate Operational Metrics<br/>(Sales, Quantity, Average)"]
CalculateMetrics --> FormatExport["Format Data via<br/>SalesReportExport Class"]
FormatExport --> GenerateExcel["Generate Excel File<br/>with Company Header and Dates"]
GenerateExcel --> End([Download Report])
```

**Diagram sources**
- [SalesReportExport.php](file://app/Exports/SalesReportExport.php#L1-L124)
- [SalesReport.php](file://app/Traits/SalesReport.php#L1-L63)

**Section sources**
- [SalesReportExport.php](file://app/Exports/SalesReportExport.php#L1-L124)
- [SalesReport.php](file://app/Traits/SalesReport.php#L1-L63)

## Leave Reports
Leave reports provide comprehensive tracking of employee leave patterns across the organization. The LeaveReportExport class generates reports that display employee leave status with detailed breakdowns of approved, rejected, and pending leave requests. Each report row corresponds to an employee, showing their employee ID, name, and counts of leave requests in each status category.

The data is sourced from the Leave and Employee models, with the system aggregating leave records by employee and calculating totals for each status type. The report provides visibility into leave utilization patterns, helping HR managers identify potential staffing issues and ensure compliance with leave policies. The implementation efficiently queries the database to count leave requests by status for each employee, presenting the information in a clear, tabular format suitable for HR analysis and planning.

```mermaid
classDiagram
class LeaveReportExport {
+collection()
+headings()
}
class Leave {
+employee_id
+leave_type_id
+start_date
+end_date
+status
+employees()
+leaveType()
}
class Employee {
+id
+name
+employee_id
+user_id
}
class User {
+id
+name
+avatar
}
LeaveReportExport --> Leave : "aggregates"
Leave --> Employee : "belongs to"
Employee --> User : "has user"
```

**Diagram sources**
- [LeaveReportExport.php](file://app/Exports/LeaveReportExport.php#L1-L57)
- [Leave.php](file://app/Models/Leave.php#L1-L32)

**Section sources**
- [LeaveReportExport.php](file://app/Exports/LeaveReportExport.php#L1-L57)
- [Leave.php](file://app/Models/Leave.php#L1-L32)

## Task Reports
Task reports provide detailed insights into project task execution and team productivity. The task_reportExport class generates comprehensive reports for specific projects, displaying key task information including title, description, dates, priority, assigned user, milestone, and status. The report is parameterized by project ID, allowing users to generate task reports for any project in the system.

The implementation retrieves task data from the ProjectTask model and enriches it with related information from other models through helper methods in the project_report utility class. The system resolves assigned user names, milestone names, and status labels, presenting them in a human-readable format. This integration provides project managers with a clear overview of task distribution, progress, and accountability across their projects.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "ReportController"
participant Export as "task_reportExport"
participant TaskModel as "ProjectTask"
participant Utility as "project_report"
User->>Controller : Request Task Report (Project ID)
Controller->>Export : Initialize with Project ID
Export->>TaskModel : Retrieve Tasks by Project ID
TaskModel-->>Export : Return Task Collection
Export->>Utility : Resolve Assignee Name
Utility-->>Export : Return User Name
Export->>Utility : Resolve Milestone Name
Utility-->>Export : Return Milestone
Export->>Utility : Resolve Status Label
Utility-->>Export : Return Status
Export->>Export : Format Data for Export
Export-->>Controller : Return Formatted Collection
Controller-->>User : Generate and Download Excel Report
```

**Diagram sources**
- [task_reportExport.php](file://app/Exports/task_reportExport.php#L1-L63)
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)

**Section sources**
- [task_reportExport.php](file://app/Exports/task_reportExport.php#L1-L63)
- [ProjectTask.php](file://app/Models/ProjectTask.php#L1-L224)

## Transaction Reports
Transaction reports provide a comprehensive view of financial transactions across the organization. The TransactionExport class generates reports that display account transactions with details including account name, transaction type, amount, description, date, and category. The system aggregates transaction data from the Transaction model, resolving account identifiers to display human-readable bank account names.

The implementation includes a helper method in the Transaction model that converts account IDs to formatted account names showing both bank name and account holder. This enhances report readability by presenting meaningful account information rather than numeric identifiers. The report includes all transaction types (income and expenses) and can be used for financial reconciliation, cash flow analysis, and audit purposes.

```mermaid
flowchart TD
A([Transaction Report Request]) --> B["Query Transaction Model<br/>by Created By User"]
B --> C["For Each Transaction<br/>Resolve Account Name"]
C --> D["Call Transaction::accounts()<br/>Helper Method"]
D --> E["Lookup BankAccount Model<br/>by Account ID"]
E --> F["Format Account Display<br/>(Bank Name + Holder Name)"]
F --> G["Remove Sensitive Fields<br/>(IDs, Timestamps, User Info)"]
G --> H["Map to Export Format<br/>(Account, Type, Amount, etc.)"]
H --> I["Generate Excel File<br/>with Headings and Formatting"]
I --> J([Download Report])
```

**Diagram sources**
- [TransactionExport.php](file://app/Exports/TransactionExport.php#L1-L40)
- [Transaction.php](file://app/Models/Transaction.php#L1-L99)

**Section sources**
- [TransactionExport.php](file://app/Exports/TransactionExport.php#L1-L40)
- [Transaction.php](file://app/Models/Transaction.php#L1-L99)

## ReportController Methods
The ReportController serves as the central hub for operational reporting in ERPGo SaaS, aggregating data from various business functions and preparing it for presentation and export. The controller contains methods for different report types including income summary, expense summary, income vs expense comparison, and tax summary reports. These methods implement complex data aggregation logic, combining information from multiple models to provide comprehensive operational insights.

Each reporting method follows a consistent pattern: validating user permissions, gathering filter parameters, querying relevant models with appropriate joins and conditions, processing the raw data into structured arrays, and passing the prepared data to view templates. The controller leverages utility functions for common operations such as date range processing and data summation, promoting code reuse and consistency across report types. The methods support various time periods (monthly, quarterly, half-yearly, yearly) and allow filtering by categories, customers, vendors, and other criteria.

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)

## Data Sources and Module Integration
Operational reports in ERPGo SaaS integrate data from multiple modules including CRM, HRM, accounting, and project management. Sales reports draw from the CRM and accounting modules, utilizing data from Invoice, InvoiceProduct, and Customer models. Leave reports integrate with the HRM module, combining data from Leave, Employee, and User models to provide comprehensive workforce insights. Task reports connect with the project management module, aggregating information from ProjectTask, Milestone, and related models.

The integration is facilitated through model relationships and utility functions that bridge different modules. For example, the transaction reporting system connects accounting data with user information through the Transaction model's relationships with BankAccount and user models. This cross-module integration enables holistic reporting that transcends functional silos, providing business leaders with a unified view of organizational performance across departments and functions.

```mermaid
graph TD
subgraph "Core Modules"
CRM[CRM Module]
HRM[HRM Module]
Accounting[Accounting Module]
Projects[Project Management Module]
end
subgraph "Reporting System"
ReportController[ReportController]
ExportClasses[Export Classes]
Views[Report Views]
end
CRM --> |Invoices, Customers| ReportController
HRM --> |Employees, Leaves| ReportController
Accounting --> |Transactions, Payments| ReportController
Projects --> |Tasks, Projects| ReportController
ReportController --> |Formatted Data| ExportClasses
ExportClasses --> |Excel Files| Views
ReportController --> |Aggregated Data| Views
Views --> |Rendered Reports| User
style ReportController fill:#4CAF50,stroke:#388E3C,color:white
style ExportClasses fill:#2196F3,stroke:#1976D2,color:white
style Views fill:#FF9800,stroke:#F57C00,color:white
```

**Diagram sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)
- [SalesReportExport.php](file://app/Exports/SalesReportExport.php#L1-L124)
- [LeaveReportExport.php](file://app/Exports/LeaveReportExport.php#L1-L57)

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)

## Filter Options
ERPGo SaaS provides extensive filter options for operational reports, allowing users to customize data views based on various criteria. The system supports date range filtering with multiple period options including monthly, quarterly, half-yearly, and yearly views. Users can filter reports by department, selecting specific organizational units to analyze. Employee-based filtering enables managers to focus on individual or team performance.

Status-based filtering is available for reports involving workflow processes, allowing users to view data by status categories such as approved, pending, or rejected. Category filtering enables analysis by product/service categories, transaction types, or other classification systems. Customer and vendor filtering provides the ability to focus on specific business relationships. These filter options are implemented consistently across report types, with the ReportController processing filter parameters and applying them to database queries to return precisely scoped results.

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)

## Common Reporting Issues
Several common issues may affect operational reporting in ERPGo SaaS. Incomplete data capture can occur when transactions or activities are not properly recorded in the system, leading to gaps in reports. This typically happens when users bypass system workflows or fail to complete data entry. Reporting delays may occur due to system performance constraints when processing large datasets, particularly for organizations with extensive historical data.

Data synchronization issues can arise between modules, resulting in discrepancies between related reports. For example, sales data might not immediately reflect in financial reports due to processing delays. Permission-related issues can prevent users from accessing required data, resulting in incomplete reports. Timezone and date formatting inconsistencies may cause confusion when interpreting date-based metrics, particularly in organizations with distributed teams.

To mitigate these issues, ensure all business activities are recorded through the system's standard workflows, maintain regular data cleanup routines, and verify user permissions are correctly configured. For performance issues with large datasets, consider using date range filters to limit report scope or schedule report generation during off-peak hours.

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)

## Interpreting Operational Metrics
Operational metrics in ERPGo SaaS reports provide valuable insights for business decision-making and performance evaluation. Sales metrics such as revenue by customer and product performance help identify top-performing products and most valuable customers, guiding sales and marketing strategies. Leave report metrics reveal workforce availability patterns and potential staffing challenges, supporting HR planning and workforce management.

Task report metrics enable project managers to assess team productivity, identify bottlenecks, and optimize resource allocation. Transaction report metrics provide visibility into cash flow patterns, expense trends, and financial health, supporting budgeting and financial planning. When interpreting these metrics, consider them in context with business goals, historical trends, and external factors. Use the reports to identify improvement opportunities, recognize high-performing teams or individuals, and make data-driven decisions that align with organizational objectives.

**Section sources**
- [ReportController.php](file://app/Http/Controllers/ReportController.php#L1-L3008)