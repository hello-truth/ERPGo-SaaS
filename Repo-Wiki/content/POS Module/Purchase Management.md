# Purchase Management

<cite>
**Referenced Files in This Document**   
- [Purchase.php](file://app/Models/Purchase.php)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php)
- [ProductService.php](file://app/Models/ProductService.php)
- [Vender.php](file://app/Models/Vender.php)
- [BankAccount.php](file://app/Models/BankAccount.php)
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php)
- [create.blade.php](file://resources/views/purchase/create.blade.php)
- [view.blade.php](file://resources/views/purchase/view.blade.php)
- [payment.blade.php](file://resources/views/purchase/payment.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Purchase Workflow Overview](#purchase-workflow-overview)
3. [Purchase Model Implementation](#purchase-model-implementation)
4. [Purchase Controller Analysis](#purchase-controller-analysis)
5. [User Interface Components](#user-interface-components)
6. [Inventory Integration](#inventory-integration)
7. [Purchase Approval and Audit Trail](#purchase-approval-and-audit-trail)
8. [Document Generation](#document-generation)
9. [Financial Controls and Data Validation](#financial-controls-and-data-validation)

## Introduction
The Purchase Management system in ERPGo SaaS provides a comprehensive solution for managing the entire procurement lifecycle from purchase order creation to vendor payment processing. This document details the implementation of the purchase management functionality, focusing on the workflow, data models, user interface, and integration points within the system. The system is designed to be accessible to beginners while providing sufficient technical depth for experienced developers to understand the financial controls and data validation mechanisms.

## Purchase Workflow Overview
The purchase management workflow in ERPGo SaaS follows a structured process that begins with purchase order creation and concludes with payment processing. The workflow consists of several key stages: Draft, Sent, Unpaid, Partially Paid, and Paid. When a purchase order is created, it starts in the Draft status. Users with appropriate permissions can then send the purchase order to the vendor, changing its status to Sent. Once goods are received, the purchase order transitions to Unpaid status, indicating that payment is due. As payments are made, the status updates to Partially Paid or Paid when the full amount is settled.

The workflow is visually represented in the user interface through a timeline that shows the current status and allows authorized users to progress the purchase order through its lifecycle. The system supports partial payments, automatically updating the purchase status based on the remaining balance. When the due amount reaches zero, the purchase is automatically marked as Paid. This workflow ensures proper financial controls and provides a clear audit trail of all purchase-related activities.

**Section sources**
- [Purchase.php](file://app/Models/Purchase.php#L15-L25)
- [view.blade.php](file://resources/views/purchase/view.blade.php#L18-L32)

## Purchase Model Implementation
The Purchase model serves as the central component of the purchase management system, defining the structure and relationships for purchase orders. The model includes key attributes such as purchase_id, vender_id, warehouse_id, purchase_date, purchase_number, and status. The status field uses a static array of possible values: Draft, Sent, Unpaid, Partially Paid, and Paid, which correspond to the different stages of the purchase workflow.

The Purchase model establishes several important relationships with other models in the system. It has a one-to-one relationship with the Vender model through the vender() method, allowing access to vendor details. It maintains a one-to-many relationship with PurchaseProduct through the items() method, representing the products included in the purchase order. Similarly, it has a one-to-many relationship with PurchasePayment through the payments() method, tracking all payments made against the purchase.

The model includes several calculated methods for financial operations. The getSubTotal() method calculates the sum of all product prices multiplied by their quantities. The getTotalDiscount() method sums all discounts applied to purchase items. The getTotalTax() method calculates the total tax by applying tax rates to each item's price and quantity. Finally, the getTotal() method combines the subtotal, tax, and discount to determine the final purchase amount, while the getDue() method calculates the remaining balance by subtracting paid amounts from the total.

```mermaid
classDiagram
class Purchase {
+int purchase_id
+int vender_id
+int warehouse_id
+date purchase_date
+string purchase_number
+int status
+int created_by
+getSubTotal() float
+getTotal() float
+getTotalTax() float
+getTotalDiscount() float
+getDue() float
}
class PurchaseProduct {
+int product_id
+int purchase_id
+float quantity
+string tax
+float discount
+float total
}
class PurchasePayment {
+int purchase_id
+date date
+int account_id
+string payment_method
+string reference
+string description
}
class ProductService {
+string name
+string sku
+float sale_price
+float purchase_price
+int tax_id
+int category_id
+int unit_id
}
class Vender {
+string name
+string email
+string contact
+string billing_name
+string billing_address
}
class BankAccount {
+string holder_name
+string bank_name
+string account_number
}
Purchase --> Vender : "hasOne"
Purchase --> PurchaseProduct : "hasMany"
Purchase --> PurchasePayment : "hasMany"
Purchase --> ProductServiceCategory : "hasOne"
PurchaseProduct --> ProductService : "hasOne"
PurchasePayment --> BankAccount : "hasOne"
```

**Diagram sources**
- [Purchase.php](file://app/Models/Purchase.php#L15-L217)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php#L1-L23)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php#L1-L24)
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)
- [Vender.php](file://app/Models/Vender.php#L1-L261)
- [BankAccount.php](file://app/Models/BankAccount.php#L1-L91)

**Section sources**
- [Purchase.php](file://app/Models/Purchase.php#L15-L217)

## Purchase Controller Analysis
The PurchaseController handles all operations related to purchase management, implementing the business logic for creating, viewing, updating, and processing purchases. The controller follows a RESTful pattern with methods for each operation, including index(), create(), store(), show(), edit(), update(), and destroy(). These methods handle the CRUD operations for purchase orders, with appropriate permission checks to ensure only authorized users can perform specific actions.

Key functionality in the controller includes the store() method, which creates a new purchase order and associated purchase products. This method validates input data, creates the purchase record, and processes each item in the purchase. For each item, it creates a PurchaseProduct record and updates inventory levels through the Utility::total_quantity() method. The controller also handles payment processing through the createPayment() method, which validates payment data, creates a PurchasePayment record, and updates the purchase status based on the remaining balance.

The controller includes several utility methods for specific operations. The sent() method changes the purchase status to Sent and triggers email notifications to the vendor. The payment() method prepares the payment interface by gathering necessary data such as vendor list, categories, and bank accounts. The purchase() method generates the purchase document for viewing or printing, calculating all financial values and formatting the output. These methods work together to provide a complete purchase management experience.

```mermaid
sequenceDiagram
participant User
participant PurchaseController
participant Purchase
participant PurchaseProduct
participant Utility
User->>PurchaseController : Submit purchase form
PurchaseController->>PurchaseController : Validate input data
PurchaseController->>Purchase : Create purchase record
Purchase-->>PurchaseController : Return purchase ID
loop For each purchase item
PurchaseController->>PurchaseProduct : Create purchase product
PurchaseProduct-->>PurchaseController : Return confirmation
PurchaseController->>Utility : Update inventory quantity
Utility-->>PurchaseController : Return confirmation
end
PurchaseController-->>User : Redirect to purchase list
```

**Diagram sources**
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)

**Section sources**
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)

## User Interface Components
The user interface for purchase management consists of several Blade templates that provide a consistent and intuitive experience for users. The create.blade.php template provides a form for creating new purchase orders, featuring a dynamic item table that allows users to add multiple products to a single purchase. The form includes fields for vendor selection, warehouse selection, category selection, purchase date, and purchase number, with appropriate validation and error handling.

The view.blade.php template displays detailed information about a specific purchase order, including the purchase timeline, vendor details, product summary, and payment history. The timeline visually represents the current status of the purchase and provides buttons to progress it through the workflow. The product summary displays all items in the purchase with their quantities, prices, discounts, taxes, and totals, while the payment history section shows all payments made against the purchase with dates, amounts, accounts, and references.

The payment.blade.php template provides a modal interface for recording payments against a purchase. It includes fields for payment date, amount (pre-filled with the due amount), bank account selection, reference number, description, and payment receipt upload. The interface is designed to be simple and focused, allowing users to quickly record payments without distractions. All templates use consistent styling and components, ensuring a cohesive user experience across the application.

**Section sources**
- [create.blade.php](file://resources/views/purchase/create.blade.php#L1-L587)
- [view.blade.php](file://resources/views/purchase/view.blade.php#L1-L451)
- [payment.blade.php](file://resources/views/purchase/payment.blade.php#L1-L52)

## Inventory Integration
The purchase management system integrates closely with inventory management through the ProductService model and utility functions. When a purchase order is created or updated, the system automatically updates inventory levels to reflect the incoming goods. This integration ensures that inventory records remain accurate and up-to-date without requiring manual intervention.

The integration is implemented through the Utility::total_quantity() method, which is called whenever a purchase product is added, updated, or removed. When a new purchase product is created, the method adds the purchased quantity to the product's total quantity. When a purchase product is updated, the method adjusts the quantity difference between the old and new values. When a purchase product is deleted, the method subtracts the quantity from the product's total.

In addition to updating the product's total quantity, the system also maintains warehouse-specific inventory levels through the WarehouseProduct model. When a purchase is associated with a specific warehouse, the system updates the quantity for that warehouse using the Utility::addWarehouseStock() method. This allows the system to track inventory levels across multiple warehouses and provides accurate stock information for each location.

**Section sources**
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)

## Purchase Approval and Audit Trail
The purchase management system implements a robust approval workflow and audit trail functionality to ensure financial controls and accountability. The workflow is managed through the purchase status field, which progresses through defined stages from Draft to Paid. Each status change requires appropriate permissions, preventing unauthorized modifications to purchase orders.

The audit trail is maintained through several mechanisms. First, the system records the creator of each purchase order through the created_by field, establishing accountability. Second, each payment is recorded with a date, amount, account, reference, and description, creating a complete history of financial transactions. Third, the system tracks the send date when a purchase order is sent to the vendor, providing a timestamp for this important milestone.

The user interface reinforces these controls by visually representing the approval workflow through the purchase timeline. Each stage of the timeline is only accessible to users with the appropriate permissions, and status changes are logged automatically. The system also prevents editing of purchase orders once they have been sent or paid, protecting the integrity of financial records. These features work together to create a secure and auditable purchase management process.

**Section sources**
- [Purchase.php](file://app/Models/Purchase.php#L15-L217)
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)
- [view.blade.php](file://resources/views/purchase/view.blade.php#L18-L32)

## Document Generation
The purchase management system includes functionality for generating professional purchase-related documents, including purchase orders and vendor bills. The document generation is handled by the purchase() method in the PurchaseController, which prepares all necessary data and renders it using a template system. The system supports multiple templates, allowing organizations to customize the appearance of their documents.

The generated documents include comprehensive information about the purchase, such as the purchase number, issue date, vendor details, product summary with quantities, prices, discounts, and taxes, and the total amount due. The documents also include payment information, showing any payments already made and the remaining balance. The system calculates all financial values dynamically, ensuring accuracy and consistency across all documents.

The document generation process supports both internal viewing and external sharing. Users can view documents directly in the application or download them as PDF files for sharing with vendors or archiving. The system also supports QR code generation for purchase links, allowing easy access to purchase information. These features ensure that all stakeholders have access to accurate and professional purchase documentation.

**Section sources**
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)
- [view.blade.php](file://resources/views/purchase/view.blade.php#L1-L451)

## Financial Controls and Data Validation
The purchase management system implements comprehensive financial controls and data validation to ensure accuracy and prevent errors. The system validates all input data at multiple levels, starting with form validation in the controller methods and extending to business logic validation in the models and utility functions.

Key validation rules include required fields for vendor, warehouse, purchase date, category, and items when creating or updating a purchase order. The system validates that quantities and prices are numeric values, and that dates are in the correct format. When processing payments, the system validates that the payment amount does not exceed the due amount, preventing overpayments.

The system also implements financial controls through calculated fields and automatic updates. The getSubTotal(), getTotalTax(), getTotalDiscount(), and getTotal() methods in the Purchase model ensure that financial calculations are consistent and accurate. The getDue() method automatically calculates the remaining balance, preventing manual calculation errors. The system updates the purchase status automatically based on the payment status, ensuring that the workflow progresses correctly.

These controls and validations work together to create a robust financial management system that minimizes errors and ensures the integrity of purchase data. The combination of input validation, calculated fields, and automated workflows provides a secure and reliable purchase management experience.

**Section sources**
- [Purchase.php](file://app/Models/Purchase.php#L15-L217)
- [PurchaseController.php](file://app/Http/Controllers/PurchaseController.php#L1-L984)