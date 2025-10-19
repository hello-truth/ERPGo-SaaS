# POS Module

<cite>
**Referenced Files in This Document**   
- [Pos.php](file://app/Models/Pos.php)
- [PosPayment.php](file://app/Models/PosPayment.php)
- [PosProduct.php](file://app/Models/PosProduct.php)
- [Purchase.php](file://app/Models/Purchase.php)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php)
- [ProductService.php](file://app/Models/ProductService.php)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php)
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php)
- [Customer.php](file://app/Models/Customer.php)
- [Vender.php](file://app/Models/Vender.php)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php)
- [StockReport.php](file://app/Models/StockReport.php)
- [Utility.php](file://app/Models/Utility.php)
- [pos/index.blade.php](file://resources/views/pos/index.blade.php)
- [pos/receipt.blade.php](file://resources/views/pos/receipt.blade.php)
- [pos/report.blade.php](file://resources/views/pos/report.blade.php)
- [purchase/edit.blade.php](file://resources/views/purchase/edit.blade.php)
- [purchase/index.blade.php](file://resources/views/purchase/index.blade.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Point-of-Sale Operations](#point-of-sale-operations)
3. [Purchase Management System](#purchase-management-system)
4. [Inventory Tracking](#inventory-tracking)
5. [Barcode Generation and Scanning](#barcode-generation-and-scanning)
6. [Model Relationships](#model-relationships)
7. [Common POS Workflows](#common-pos-workflows)
8. [System Integration](#system-integration)

## Introduction
The POS Module in ERPGo SaaS provides a comprehensive solution for managing point-of-sale transactions, purchase operations, inventory tracking, and related business processes. This module integrates sales, purchasing, inventory management, and reporting functionalities into a unified system that supports barcode scanning, receipt generation, and integration with payment gateways and printers. The system is designed to streamline retail operations by connecting sales transactions with inventory updates and financial records.

## Point-of-Sale Operations
The POS system in ERPGo SaaS handles sales transactions through the Pos model, which manages customer purchases, payment processing, and receipt generation. Each POS transaction includes customer information, warehouse details, date of transaction, and status tracking. The system calculates subtotals, applies discounts, computes taxes, and determines final totals for each sale. Payment processing is handled through the PosPayment model, which records payment dates, amounts, and discounts applied. The POS interface allows users to process sales, manage returns, and generate receipts in multiple template formats. Sales data is used to generate reports on sales performance, customer purchasing patterns, and revenue trends.

**Section sources**
- [Pos.php](file://app/Models/Pos.php#L0-L205)
- [PosPayment.php](file://app/Models/PosPayment.php#L0-L23)
- [pos/index.blade.php](file://resources/views/pos/index.blade.php)
- [pos/receipt.blade.php](file://resources/views/pos/receipt.blade.php)

## Purchase Management System
The purchase management system handles vendor purchases through the Purchase model, which tracks purchase orders, vendor information, warehouse destinations, purchase dates, and status updates. The system supports the entire procurement cycle from purchase order creation to payment processing and inventory updates. Purchase orders are linked to vendors through the Vender model and associated with specific warehouses. The PurchaseProduct model manages individual items within purchase orders, including quantities, pricing, taxes, and discounts. Payment processing for purchases is handled by the PurchasePayment model, which records payment details including dates, accounts, payment methods, references, and descriptions.

**Section sources**
- [Purchase.php](file://app/Models/Purchase.php#L0-L217)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php#L0-L22)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php#L0-L23)
- [purchase/edit.blade.php](file://resources/views/purchase/edit.blade.php)
- [purchase/index.blade.php](file://resources/views/purchase/index.blade.php)

## Inventory Tracking
Inventory tracking in ERPGo SaaS is managed through product categories, units of measurement, and stock level monitoring. The ProductService model represents products and services with attributes including name, SKU, sale and purchase prices, tax information, category, unit, and type. Product categories are managed through the ProductServiceCategory model, while units of measurement are handled by the ProductServiceUnit model. Stock levels are tracked at the warehouse level through the WarehouseProduct model, which maintains quantity information for each product in each warehouse. The StockReport model provides historical tracking of inventory changes, recording product movements, quantities, types of transactions, and descriptions. The system automatically updates inventory levels when sales are processed through POS transactions or when purchases are received.

```mermaid
classDiagram
class ProductService {
+string name
+string sku
+float sale_price
+float purchase_price
+integer tax_id
+integer category_id
+integer unit_id
+string type
}
class ProductServiceCategory {
+string name
+string description
}
class ProductServiceUnit {
+string name
}
class WarehouseProduct {
+integer warehouse_id
+integer product_id
+integer quantity
}
class StockReport {
+integer product_id
+integer quantity
+string type
+integer type_id
+string description
}
ProductService --> ProductServiceCategory : "belongs to"
ProductService --> ProductServiceUnit : "belongs to"
ProductService --> WarehouseProduct : "has many"
ProductService --> StockReport : "generates"
WarehouseProduct --> StockReport : "triggers"
```

**Diagram sources **
- [ProductService.php](file://app/Models/ProductService.php#L0-L194)
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php#L0-L17)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php#L0-L26)
- [StockReport.php](file://app/Models/StockReport.php#L0-L42)

**Section sources**
- [ProductService.php](file://app/Models/ProductService.php#L0-L194)
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php#L0-L17)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php#L0-L26)
- [StockReport.php](file://app/Models/StockReport.php#L0-L42)
- [Utility.php](file://app/Models/Utility.php#L0-L799)

## Barcode Generation and Scanning
The system supports barcode generation and scanning functionality to streamline product identification and transaction processing. Barcodes are generated using configurable settings for barcode type and format, which are stored in the system settings. The system supports various barcode formats including code128, allowing integration with standard barcode scanners and printers. Barcode generation is linked to product SKUs, enabling quick product lookup during sales transactions. The system can both generate barcodes for products and scan barcodes to retrieve product information, price, and inventory levels during POS operations. This functionality reduces data entry errors and speeds up transaction processing at the point of sale.

**Section sources**
- [Utility.php](file://app/Models/Utility.php#L0-L799)
- [pos/barcode.blade.php](file://resources/views/pos/barcode.blade.php)

## Model Relationships
The POS and Purchase models have well-defined relationships with products, customers, vendors, and payments. The Pos model has a one-to-one relationship with customers and warehouses, and a one-to-one relationship with PosPayment for payment details. It also has a one-to-many relationship with PosProduct, which links individual products to the POS transaction. Similarly, the Purchase model has a one-to-one relationship with vendors and categories, and a one-to-many relationship with PurchaseProduct and PurchasePayment. Both POS and purchase transactions are linked to products through their respective transaction line models (PosProduct and PurchaseProduct), which maintain product-specific details like quantity, price, tax, and discount. These relationships ensure data integrity and enable comprehensive reporting across sales, purchases, and inventory.

```mermaid
classDiagram
class Pos {
+integer pos_id
+integer customer_id
+integer warehouse_id
+date pos_date
+integer category_id
+integer status
}
class PosPayment {
+integer pos_id
+date date
+float amount
+float discount
}
class PosProduct {
+integer product_id
+integer pos_id
+integer quantity
+string tax
+float discount
+float total
}
class Purchase {
+string purchase_id
+integer vender_id
+integer warehouse_id
+date purchase_date
+integer purchase_number
+integer discount_apply
+integer category_id
}
class PurchaseProduct {
+integer product_id
+integer purchase_id
+integer quantity
+string tax
+float discount
+float total
}
class PurchasePayment {
+integer purchase_id
+date date
+integer account_id
+string payment_method
+string reference
+string description
}
class Customer {
+string customer_id
+string name
+string email
}
class Vender {
+string vender_id
+string name
+string email
}
class ProductService {
+string name
+string sku
+float sale_price
+float purchase_price
}
Pos --> Customer : "belongs to"
Pos --> Warehouse : "belongs to"
Pos --> PosPayment : "has one"
Pos --> PosProduct : "has many"
PosProduct --> ProductService : "belongs to"
Purchase --> Vender : "belongs to"
Purchase --> Warehouse : "belongs to"
Purchase --> PurchaseProduct : "has many"
Purchase --> PurchasePayment : "has many"
PurchaseProduct --> ProductService : "belongs to"
```

**Diagram sources **
- [Pos.php](file://app/Models/Pos.php#L0-L205)
- [PosPayment.php](file://app/Models/PosPayment.php#L0-L23)
- [PosProduct.php](file://app/Models/PosProduct.php#L0-L22)
- [Purchase.php](file://app/Models/Purchase.php#L0-L217)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php#L0-L22)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php#L0-L23)
- [Customer.php](file://app/Models/Customer.php#L0-L283)
- [Vender.php](file://app/Models/Vender.php)

**Section sources**
- [Pos.php](file://app/Models/Pos.php#L0-L205)
- [PosPayment.php](file://app/Models/PosPayment.php#L0-L23)
- [PosProduct.php](file://app/Models/PosProduct.php#L0-L22)
- [Purchase.php](file://app/Models/Purchase.php#L0-L217)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php#L0-L22)
- [PurchasePayment.php](file://app/Models/PurchasePayment.php#L0-L23)

## Common POS Workflows
Common workflows in the POS system include processing a sale, managing inventory, and generating sales reports. The sale processing workflow begins with selecting a customer (or using the walk-in customer option), choosing products from inventory, and adding them to the transaction. The system automatically calculates pricing, applies applicable taxes and discounts, and updates the running total. Once the transaction is complete, payment is processed and recorded, a receipt is generated, and inventory levels are automatically reduced. Inventory management workflows include receiving new stock through purchase orders, transferring inventory between warehouses, and conducting stock adjustments. The system automatically updates inventory levels and creates stock reports for all movements. Sales reporting workflows allow users to generate reports on sales performance, top-selling products, customer purchasing patterns, and revenue trends over specific time periods.

**Section sources**
- [Pos.php](file://app/Models/Pos.php#L0-L205)
- [Utility.php](file://app/Models/Utility.php#L0-L799)
- [pos/report.blade.php](file://resources/views/pos/report.blade.php)

## System Integration
The POS module integrates with various external systems including payment gateways, printers, and reporting systems. Payment gateway integration allows processing of electronic payments through multiple providers, with support for different payment methods and secure transaction handling. Printer integration enables direct printing of receipts and invoices to connected printers, supporting various printer types and formats. The system supports multiple receipt templates that can be customized to meet business requirements. Reporting integration provides comprehensive sales analytics, inventory reports, and financial summaries that can be exported in various formats. The system also integrates with barcode scanners for efficient product identification and transaction processing. These integrations create a seamless workflow from sales transaction to financial reporting, enhancing operational efficiency and data accuracy.

**Section sources**
- [Pos.php](file://app/Models/Pos.php#L0-L205)
- [Utility.php](file://app/Models/Utility.php#L0-L799)
- [config/services.php](file://config/services.php)
- [pos/setting.blade.php](file://resources/views/pos/setting.blade.php)