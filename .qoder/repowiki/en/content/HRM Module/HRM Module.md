# HRM Module

<cite>
**Referenced Files in This Document**   
- [Employee.php](file://app/Models/Employee.php)
- [SetSalary.php](file://app/Models/SetSalary.php)
- [PaySlip.php](file://app/Models/PaySlip.php)
- [AttendanceEmployee.php](file://app/Models/AttendanceEmployee.php)
- [Leave.php](file://app/Models/Leave.php)
- [Department.php](file://app/Models/Department.php)
- [Designation.php](file://app/Models/Designation.php)
- [Branch.php](file://app/Models/Branch.php)
- [Document.php](file://app/Models/Document.php)
- [LeaveType.php](file://app/Models/LeaveType.php)
- [employee\index.blade.php](file://resources/views/employee/index.blade.php)
- [attendance\index.blade.php](file://resources/views/attendance/index.blade.php)
- [payslip\index.blade.php](file://resources/views/payslip/index.blade.php)
- [leave\index.blade.php](file://resources/views/leave/index.blade.php)
- [setsalary\create.blade.php](file://resources/views/setsalary/create.blade.php)
</cite>

## Table of Contents
1. [Employee Management](#employee-management)
2. [Attendance Tracking](#attendance-tracking)
3. [Payroll Processing](#payroll-processing)
4. [Leave Management](#leave-management)
5. [SetSalary and PaySlip Implementation](#setsalary-and-payslip-implementation)
6. [Common HR Workflows](#common-hr-workflows)
7. [Compliance and Reporting](#compliance-and-reporting)

## Employee Management

The HRM module in ERPGo SaaS provides comprehensive employee management capabilities, enabling organizations to maintain detailed employee profiles, manage documents, and define organizational hierarchy through departments, designations, and branches.

Employee profiles are managed through the `Employee` model, which stores personal information (name, DOB, gender), contact details (phone, email, address), employment data (employee ID, date of joining), and financial information (bank account, salary). The system supports document management via the `Document` and `EmployeeDocument` models, allowing HR administrators to define required document types and track employee-specific document uploads.

Organizational structure is represented through a hierarchical relationship between `Branch`, `Department`, and `Designation` models. Each employee is associated with a specific branch, department, and designation, enabling structured reporting relationships and role-based access control.

```mermaid
classDiagram
class Employee {
+string name
+date dob
+string gender
+string phone
+string address
+string email
+string employee_id
+int branch_id
+int department_id
+int designation_id
+date company_doj
+string account_holder_name
+string account_number
+string bank_name
+string salary_type
+float salary
}
class Branch {
+string name
}
class Department {
+string name
+int branch_id
}
class Designation {
+string name
+int branch_id
+int department_id
}
class Document {
+string name
+boolean is_required
}
class EmployeeDocument {
+int employee_id
+int document_id
+string document_path
}
Employee --> Branch : "belongs to"
Employee --> Department : "belongs to"
Employee --> Designation : "has"
Employee --> EmployeeDocument : "has many"
EmployeeDocument --> Document : "references"
```

**Diagram sources**
- [Employee.php](file://app/Models/Employee.php#L10-L274)
- [Branch.php](file://app/Models/Branch.php#L10-L13)
- [Department.php](file://app/Models/Department.php#L10-L18)
- [Designation.php](file://app/Models/Designation.php#L10-L16)
- [Document.php](file://app/Models/Document.php#L10-L15)

**Section sources**
- [Employee.php](file://app/Models/Employee.php#L10-L274)
- [employee\index.blade.php](file://resources/views/employee/index.blade.php)

## Attendance Tracking

The attendance tracking system in ERPGo SaaS enables organizations to monitor employee attendance with both daily record management and bulk import capabilities. The system captures clock-in and clock-out times, calculates late arrivals, early departures, overtime, and total rest periods.

Attendance records are stored in the `AttendanceEmployee` model, which maintains daily attendance data for each employee, including date, status (present, absent, late), clock-in and clock-out times, and calculated metrics for late arrivals, early leaving, and overtime. The system supports bulk import of attendance data through CSV files, allowing HR administrators to efficiently process attendance records for multiple employees simultaneously.

```mermaid
classDiagram
class AttendanceEmployee {
+int employee_id
+date date
+string status
+time clock_in
+time clock_out
+int late
+int early_leaving
+int overtime
+int total_rest
}
class Employee {
+string name
+string employee_id
}
AttendanceEmployee --> Employee : "references"
```

**Diagram sources**
- [AttendanceEmployee.php](file://app/Models/AttendanceEmployee.php#L10-L32)
- [Employee.php](file://app/Models/Employee.php#L10-L274)

**Section sources**
- [AttendanceEmployee.php](file://app/Models/AttendanceEmployee.php#L10-L32)
- [attendance\index.blade.php](file://resources/views/attendance/index.blade.php)

## Payroll Processing

The payroll processing system in ERPGo SaaS provides comprehensive salary management with payslip generation, support for multiple salary components, and various payment methods. The system calculates net salary by combining basic salary with allowances, commissions, and other payments, while deducting loans and other deductions.

The payroll system supports various salary components:
- **Allowances**: Fixed or percentage-based additional payments
- **Commissions**: Performance-based earnings
- **Loans**: Employee advances with repayment schedules
- **Saturation Deductions**: Regular deductions such as tax or insurance
- **Other Payments**: One-time or irregular payments
- **Overtime**: Additional compensation for extra hours worked

Payslips are generated monthly and include detailed breakdowns of all salary components. The system supports integration with various payment methods through bank transfers and other financial integrations.

```mermaid
flowchart TD
A["Start Payroll Processing"] --> B["Retrieve Employee Salary Data"]
B --> C["Calculate Allowances"]
C --> D["Calculate Commissions"]
D --> E["Calculate Overtime"]
E --> F["Calculate Deductions"]
F --> G["Calculate Net Salary"]
G --> H["Generate Payslip"]
H --> I["Store PaySlip Record"]
I --> J["Distribute Payslips"]
J --> K["End"]
```

**Section sources**
- [PaySlip.php](file://app/Models/PaySlip.php#L10-L34)
- [payslip\index.blade.php](file://resources/views/payslip/index.blade.php)

## Leave Management

The leave management system in ERPGo SaaS provides a comprehensive solution for managing employee leave requests with support for multiple leave types, application workflows, and approval processes. The system enables employees to apply for leave and managers to review and approve requests.

Leave types are defined in the `LeaveType` model, which specifies the title of the leave type and the number of days allocated. Common leave types include annual leave, sick leave, maternity/paternity leave, and unpaid leave. Employees can apply for leave through the system, specifying start and end dates, total leave days, and reason for leave.

The leave application workflow includes submission, manager review, approval/rejection, and recording in the employee's leave history. The system tracks the status of each leave application (pending, approved, rejected) and maintains a record of all leave transactions.

```mermaid
classDiagram
class Leave {
+int employee_id
+int leave_type_id
+date applied_on
+date start_date
+date end_date
+float total_leave_days
+text leave_reason
+text remark
+string status
}
class LeaveType {
+string title
+int days
}
class Employee {
+string name
+string employee_id
}
Leave --> Employee : "applied by"
Leave --> LeaveType : "of type"
```

**Diagram sources**
- [Leave.php](file://app/Models/Leave.php#L10-L32)
- [LeaveType.php](file://app/Models/LeaveType.php#L10-L15)
- [Employee.php](file://app/Models/Employee.php#L10-L274)

**Section sources**
- [Leave.php](file://app/Models/Leave.php#L10-L32)
- [leave\index.blade.php](file://resources/views/leave/index.blade.php)

## SetSalary and PaySlip Implementation

The payroll system in ERPGo SaaS implements a clear separation between salary configuration and payslip generation through the `SetSalary` and `PaySlip` models. The `SetSalary` model defines the salary structure for employees, while the `PaySlip` model represents actual salary payments for specific periods.

The `SetSalary` model serves as a configuration entity that stores the salary components and rates for each employee. It establishes the foundation for payroll calculations by defining the basic salary and various components that contribute to the net salary. The model acts as a template for generating payslips, ensuring consistency in salary calculations across pay periods.

The `PaySlip` model captures the actual salary disbursement for a specific month, including the net payable amount, basic salary, and detailed breakdown of all components (allowances, commissions, loans, deductions, etc.). Each payslip is associated with an employee and a specific salary month, creating an auditable record of all salary payments.

```mermaid
classDiagram
class SetSalary {
+int employee_id
+float basic_salary
+json allowance
+json commission
+json loan
+json saturation_deduction
+json other_payment
+json overtime
+string created_by
}
class PaySlip {
+int employee_id
+float net_payble
+float basic_salary
+string salary_month
+string status
+json allowance
+json commission
+json loan
+json saturation_deduction
+json other_payment
+json overtime
}
class Employee {
+string name
+string employee_id
+float salary
}
SetSalary --> Employee : "configured for"
PaySlip --> Employee : "issued to"
```

**Diagram sources**
- [SetSalary.php](file://app/Models/SetSalary.php#L10-L11)
- [PaySlip.php](file://app/Models/PaySlip.php#L10-L34)
- [Employee.php](file://app/Models/Employee.php#L10-L274)

**Section sources**
- [SetSalary.php](file://app/Models/SetSalary.php#L10-L11)
- [PaySlip.php](file://app/Models/PaySlip.php#L10-L34)
- [setsalary\create.blade.php](file://resources/views/setsalary/create.blade.php)

## Common HR Workflows

### Employee Onboarding
The employee onboarding workflow begins with creating a new employee record in the system, assigning the employee to a branch, department, and designation. HR administrators then collect and upload required documents as defined in the document types configuration. The final step involves setting up the employee's salary structure through the SetSalary module, specifying basic salary and various compensation components.

### Monthly Payroll Processing
The monthly payroll workflow starts with verifying attendance records for the month, ensuring all clock-in/clock-out data is complete and accurate. HR then generates payslips for all employees, which triggers the calculation of net salary based on the configured salary components and actual attendance data. After review and approval, payslips are distributed to employees and salary payments are processed through the designated payment methods.

### Leave Request Management
The leave request workflow begins when an employee submits a leave application through the system, specifying the leave type, dates, and reason. The application is routed to the appropriate manager for review and approval. Managers can view team leave calendars to assess coverage before approving requests. Once approved, the system updates the employee's leave balance and records the approved leave in the attendance system.

## Compliance and Reporting

The HRM module includes features to support regulatory compliance and generate required reports. The system maintains audit trails for all HR transactions, including employee data changes, salary adjustments, and leave approvals. Reporting capabilities include leave balance reports, attendance summaries, payroll registers, and compliance reports for labor regulations.

The system supports data export functionality for key HR data, enabling integration with external accounting systems and compliance reporting. Export formats include CSV and Excel, facilitating analysis and reporting requirements. The module also includes features for managing company policies and ensuring employees acknowledge policy updates, supporting compliance with documentation requirements.