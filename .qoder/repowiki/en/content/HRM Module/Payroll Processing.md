# Payroll Processing

<cite>
**Referenced Files in This Document**   
- [PaySlip.php](file://app/Models/PaySlip.php)
- [SetSalary.php](file://app/Models/SetSalary.php)
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php)
- [Employee.php](file://app/Models/Employee.php)
- [Allowance.php](file://app/Models/Allowance.php)
- [Commission.php](file://app/Models/Commission.php)
- [Loan.php](file://app/Models/Loan.php)
- [SaturationDeduction.php](file://app/Models/SaturationDeduction.php)
- [OtherPayment.php](file://app/Models/OtherPayment.php)
- [Overtime.php](file://app/Models/Overtime.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Models Overview](#core-models-overview)
3. [Salary Structure Components](#salary-structure-components)
4. [Payroll Generation Process](#payroll-generation-process)
5. [Bulk and Individual Payslip Management](#bulk-and-individual-payslip-management)
6. [Salary Adjustment Workflow](#salary-adjustment-workflow)
7. [Payslip Distribution and Payment](#payslip-distribution-and-payment)
8. [Net Salary Calculation Logic](#net-salary-calculation-logic)
9. [Common Payroll Workflows](#common-payroll-workflows)
10. [Conclusion](#conclusion)

## Introduction

The Payroll Processing sub-feature within the HRM Module provides a comprehensive system for managing employee compensation. It enables organizations to define complex salary structures, process monthly payroll, generate detailed payslips, and manage various salary components including allowances, commissions, deductions, and overtime. The system supports both individual and bulk payroll operations, with capabilities for salary adjustments, payment processing, and electronic payslip distribution.

**Section sources**
- [PaySlip.php](file://app/Models/PaySlip.php#L1-L34)
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

## Core Models Overview

The payroll system is built around two primary models: PaySlip and SetSalary, which work in conjunction with various salary component models to manage employee compensation.

### PaySlip Model

The PaySlip model represents a generated payslip for an employee for a specific month. It captures all financial details of an employee's compensation for a given pay period.

```mermaid
classDiagram
class PaySlip {
+int employee_id
+float net_payble
+float basic_salary
+string salary_month
+int status
+string allowance
+string commission
+string loan
+string saturation_deduction
+string other_payment
+string overtime
+int created_by
}
PaySlip --> Employee : "belongs to"
```

**Diagram sources**
- [PaySlip.php](file://app/Models/PaySlip.php#L1-L34)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [PaySlip.php](file://app/Models/PaySlip.php#L1-L34)

### SetSalary Model

The SetSalary model is designed to store the base salary configuration for employees. While the current implementation is minimal, it serves as the foundation for defining an employee's basic salary structure.

```mermaid
classDiagram
class SetSalary {
+int employee_id
+float basic_salary
+int salary_type
+string created_by
}
SetSalary --> Employee : "belongs to"
```

**Diagram sources**
- [SetSalary.php](file://app/Models/SetSalary.php#L1-L11)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [SetSalary.php](file://app/Models/SetSalary.php#L1-L11)

## Salary Structure Components

The payroll system supports a comprehensive salary structure with multiple components that can be configured for each employee.

### Allowance Component

Allowances represent additional payments to employees beyond their basic salary. The system supports both fixed amounts and percentage-based allowances.

```mermaid
classDiagram
class Allowance {
+int employee_id
+int allowance_option
+string title
+float amount
+int created_by
+string type
}
Allowance --> Employee : "belongs to"
Allowance --> AllowanceOption : "has option"
```

**Diagram sources**
- [Allowance.php](file://app/Models/Allowance.php#L1-L33)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [Allowance.php](file://app/Models/Allowance.php#L1-L33)

### Commission Component

Commissions are performance-based payments that can be added to an employee's compensation package.

```mermaid
classDiagram
class Commission {
+int employee_id
+string title
+float amount
+int created_by
+string type
}
Commission --> Employee : "belongs to"
```

**Diagram sources**
- [Commission.php](file://app/Models/Commission.php#L1-L25)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [Commission.php](file://app/Models/Commission.php#L1-L25)

### Loan Component

The loan component manages employee loans, which are deducted from their salary over time.

```mermaid
classDiagram
class Loan {
+int employee_id
+int loan_option
+string title
+float amount
+date start_date
+date end_date
+string reason
+int created_by
+string type
}
Loan --> Employee : "belongs to"
Loan --> LoanOption : "has option"
```

**Diagram sources**
- [Loan.php](file://app/Models/Loan.php#L1-L34)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [Loan.php](file://app/Models/Loan.php#L1-L34)

### Deduction Components

The system supports two types of deductions: saturation deductions and other payments.

```mermaid
classDiagram
class SaturationDeduction {
+int employee_id
+int deduction_option
+string title
+float amount
+int created_by
+string type
}
class OtherPayment {
+int employee_id
+string title
+float amount
+int created_by
+string type
}
SaturationDeduction --> Employee : "belongs to"
SaturationDeduction --> DeductionOption : "has option"
OtherPayment --> Employee : "belongs to"
```

**Diagram sources**
- [SaturationDeduction.php](file://app/Models/SaturationDeduction.php#L1-L31)
- [OtherPayment.php](file://app/Models/OtherPayment.php#L1-L25)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [SaturationDeduction.php](file://app/Models/SaturationDeduction.php#L1-L31)
- [OtherPayment.php](file://app/Models/OtherPayment.php#L1-L25)

### Overtime Component

Overtime calculations are based on hours worked, rate per hour, and number of days.

```mermaid
classDiagram
class Overtime {
+int employee_id
+float rate
+float hours
+int number_of_days
+int created_by
}
Overtime --> Employee : "belongs to"
```

**Diagram sources**
- [Overtime.php](file://app/Models/Overtime.php#L1-L25)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [Overtime.php](file://app/Models/Overtime.php#L1-L25)

## Payroll Generation Process

The payroll generation process is managed through the PaySlipController and follows a systematic approach to create payslips for employees.

```mermaid
sequenceDiagram
participant User as "HR Administrator"
participant Controller as "PaySlipController"
participant Employee as "Employee Model"
participant PaySlip as "PaySlip Model"
participant Utility as "Utility Class"
User->>Controller : Select Month/Year
Controller->>Controller : Validate Input
Controller->>Employee : Find Active Employees
Controller->>Employee : Check Resignation/Termination
loop For Each Eligible Employee
Controller->>Employee : Get Salary Details
Controller->>Employee : Calculate Net Salary
Controller->>PaySlip : Create Payslip Record
Controller->>Utility : Send Notifications
end
Controller->>User : Return Success Message
```

**Diagram sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)
- [Employee.php](file://app/Models/Employee.php#L1-L274)
- [PaySlip.php](file://app/Models/PaySlip.php#L1-L34)

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

## Bulk and Individual Payslip Management

The system provides functionality for both bulk and individual payslip management, allowing for efficient payroll processing.

### Bulk Payment Processing

The bulk payment feature enables administrators to process payments for multiple employees simultaneously.

```mermaid
flowchart TD
Start([Start Bulk Payment]) --> GetUnpaid[Get Unpaid Payslips]
GetUnpaid --> CheckCount{Any Unpaid?}
CheckCount --> |No| End1([No Action Needed])
CheckCount --> |Yes| UpdateStatus[Update Status to Paid]
UpdateStatus --> UpdateBalance[Update Bank Balance]
UpdateBalance --> SendNotification[Send Notifications]
SendNotification --> End2([Success])
```

**Diagram sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

### Individual Payslip Management

Individual payslip management allows for detailed review and processing of single employee payments.

```mermaid
sequenceDiagram
participant User as "Administrator"
participant Controller as "PaySlipController"
participant PaySlip as "PaySlip Model"
participant Bank as "BankAccount Utility"
User->>Controller : Select Employee & Date
Controller->>PaySlip : Find Payslip
PaySlip-->>Controller : Return Payslip Data
Controller->>Bank : Debit Account Balance
Bank-->>Controller : Confirmation
Controller->>PaySlip : Update Status to Paid
PaySlip-->>Controller : Success
Controller->>User : Redirect with Success Message
```

**Diagram sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

## Salary Adjustment Workflow

The system allows for adjustments to salary components after payslip generation, providing flexibility in payroll management.

```mermaid
sequenceDiagram
participant User as "Administrator"
participant Controller as "PaySlipController"
participant Component as "Allowance/Commission/Loan/etc."
participant PaySlip as "PaySlip Model"
User->>Controller : Edit Payslip
Controller->>Controller : Load Current Values
User->>Controller : Submit Adjustments
loop For Each Component Type
Controller->>Component : Find Records
Component-->>Controller : Return Data
Controller->>Component : Update Amounts
Component-->>Controller : Confirmation
end
Controller->>PaySlip : Recalculate Net Salary
PaySlip-->>Controller : Updated Payslip
Controller->>User : Redirect with Success Message
```

**Diagram sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

## Payslip Distribution and Payment

The payroll system includes features for both payment processing and electronic distribution of payslips.

### Payment Processing

Payment processing involves updating the employee's bank account balance and marking the payslip as paid.

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

### Electronic Distribution

Payslips can be distributed electronically via email with secure links for employee access.

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)

## Net Salary Calculation Logic

The net salary calculation is implemented in the Employee model and considers all salary components.

```mermaid
flowchart TD
Start([Start Calculation]) --> Basic[Get Basic Salary]
Basic --> Allowances[Calculate Allowances]
Allowances --> Commissions[Calculate Commissions]
Commissions --> Loans[Calculate Loan Deductions]
Loans --> Saturation[Calculate Saturation Deductions]
Saturation --> Other[Calculate Other Payments]
Other --> Overtime[Calculate Overtime]
Overtime --> Formula[Apply Formula]
Formula --> Result[Net Salary = Basic + Allowances + Commissions - Loans - Saturation Deductions + Other Payments + Overtime]
Result --> End([Return Net Salary])
```

**Diagram sources**
- [Employee.php](file://app/Models/Employee.php#L1-L274)

**Section sources**
- [Employee.php](file://app/Models/Employee.php#L1-L274)

## Common Payroll Workflows

### Setting Up Salary Structures

1. Create employee record with basic salary
2. Add allowance components (fixed or percentage)
3. Add commission structures
4. Configure loan deductions
5. Set up saturation deductions
6. Define overtime rates
7. Add other payments as needed

### Processing Monthly Payroll

1. Navigate to payroll module
2. Select month and year
3. Initiate bulk payslip generation
4. Review generated payslips
5. Process payments (individual or bulk)
6. Distribute payslips to employees

### Handling Salary Adjustments

1. Identify employee requiring adjustment
2. Access payslip for editing
3. Modify relevant salary components
4. Save changes to recalculate net salary
5. Confirm updated payslip details

**Section sources**
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)
- [Employee.php](file://app/Models/Employee.php#L1-L274)

## Conclusion

The Payroll Processing sub-feature provides a robust and flexible system for managing employee compensation. By leveraging the PaySlip and SetSalary models in conjunction with various salary component models, the system supports complex payroll scenarios while maintaining ease of use. The integration of bulk processing, individual management, and electronic distribution features makes it suitable for organizations of various sizes. The clear separation of concerns between models and controllers ensures maintainability and extensibility of the payroll functionality.

**Section sources**
- [PaySlip.php](file://app/Models/PaySlip.php#L1-L34)
- [SetSalary.php](file://app/Models/SetSalary.php#L1-L11)
- [PaySlipController.php](file://app/Http/Controllers/PaySlipController.php#L1-L508)