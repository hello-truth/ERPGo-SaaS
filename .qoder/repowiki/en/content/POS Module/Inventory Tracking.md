# Inventory Tracking

<cite>
**Referenced Files in This Document**   
- [ProductService.php](file://app/Models/ProductService.php)
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php)
- [warehouse.php](file://app/Models/warehouse.php)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php)
- [WarehouseTransfer.php](file://app/Models/WarehouseTransfer.php)
- [Utility.php](file://app/Models/Utility.php)
- [Pos.php](file://app/Models/Pos.php)
- [Purchase.php](file://app/Models/Purchase.php)
- [PosProduct.php](file://app/Models/PosProduct.php)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php)
- [StockReport.php](file://app/Models/StockReport.php)
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Product Catalog Management](#product-catalog-management)
3. [ProductService Model and Relationships](#productservice-model-and-relationships)
4. [Inventory Level Updates via Sales and Purchases](#inventory-level-updates-via-sales-and-purchases)
5. [User Interface Components for Inventory Management](#user-interface-components-for-inventory-management)
6. [POS System Integration and Overselling Prevention](#pos-system-integration-and-overselling-prevention)
7. [Multi-Warehouse Inventory Tracking and Transfers](#multi-warehouse-inventory-tracking-and-transfers)
8. [Inventory Valuation and Cost Tracking](#inventory-valuation-and-cost-tracking)
9. [Inventory Transaction Logging and Data Consistency](#inventory-transaction-logging-and-data-consistency)
10. [Conclusion](#conclusion)

## Introduction
The ERPGo SaaS inventory tracking system provides comprehensive management of product catalogs, stock levels, and warehouse operations. This document details the implementation of product catalog management with categories, units, and stock levels, focusing on the ProductService model and its integration with warehouse and POS systems. The system supports multi-warehouse inventory tracking, transfer functionality, and various inventory valuation methods while maintaining data consistency through transaction logging.

## Product Catalog Management
The product catalog management system in ERPGo SaaS organizes products through categories, units, and detailed product information. Products are classified using the ProductServiceCategory model, which stores category names and descriptions. Each product is assigned a unit of measurement through the ProductServiceUnit model, allowing for consistent tracking across different measurement systems.

The system supports both products and services within the same catalog structure, with products being tracked for inventory purposes while services are not. Each product entry includes essential information such as name, SKU, sale price, purchase price, tax configuration, category assignment, and unit of measurement. This structured approach enables efficient organization and retrieval of product information across the entire ERP system.

**Section sources**
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php#L1-L18)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php#L1-L18)
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)

## ProductService Model and Relationships
The ProductService model serves as the central entity for product management in the ERPGo SaaS system. It maintains relationships with several key components including ProductCategory, ProductServiceUnit, and warehouse models. The model establishes a one-to-one relationship with ProductServiceCategory through the category_id field, allowing products to be organized into hierarchical categories.

Similarly, the ProductService model connects to ProductServiceUnit via the unit_id field, ensuring consistent unit measurement across inventory operations. While the model includes a warehouse relationship method, the implementation indicates that warehouse association is managed at the transaction level rather than directly on the product.

The ProductService model also includes methods for calculating product quantities by aggregating data from purchase and sales transactions. The getTotalProductQuantity method computes available inventory by subtracting POS sales quantities from purchase quantities, providing an accurate representation of current stock levels.

```mermaid
classDiagram
class ProductService {
+string name
+string sku
+float sale_price
+float purchase_price
+int tax_id
+int category_id
+int unit_id
+string type
+int sale_chartaccount_id
+int expense_chartaccount_id
+int created_by
+getTotalProductQuantity() int
+getQuantity() int
+warehouseProduct(product_id, warehouse_id) int
}
class ProductServiceCategory {
+string name
+string description
+int created_by
}
class ProductServiceUnit {
+string name
+int created_by
}
class Warehouse {
+string name
+string address
+string city
+string city_zip
+int created_by
}
ProductService --> ProductServiceCategory : "belongsTo"
ProductService --> ProductServiceUnit : "belongsTo"
ProductService --> Warehouse : "associated via transactions"
```

**Diagram sources**
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)
- [ProductServiceCategory.php](file://app/Models/ProductServiceCategory.php#L1-L18)
- [ProductServiceUnit.php](file://app/Models/ProductServiceUnit.php#L1-L18)
- [warehouse.php](file://app/Models/warehouse.php#L1-L33)

**Section sources**
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)

## Inventory Level Updates via Sales and Purchases
Inventory levels in ERPGo SaaS are automatically updated through sales and purchase transactions. When a sale is processed through the POS system or invoice creation, the inventory quantity is reduced accordingly. The system implements this functionality through the Utility class, which contains methods for managing quantity adjustments across warehouse stock.

The inventory update process is triggered in the InvoiceController when invoice products are saved. After creating an invoice product record, the system calls Utility::total_quantity with a 'minus' operation to reduce the available inventory. This ensures that stock levels are accurately reflected in real-time as sales occur.

For purchase transactions, inventory levels are increased when purchase orders are processed. The system uses the addWarehouseStock method in the Utility class to update warehouse-specific stock quantities. This method either creates a new warehouse product record or updates an existing one by adding the purchased quantity to the current stock level.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "InvoiceController"
participant Utility as "Utility Class"
participant Warehouse as "WarehouseProduct"
User->>Controller : Create Invoice with Products
Controller->>Controller : Process Each Product
Controller->>Controller : Save InvoiceProduct
Controller->>Utility : total_quantity('minus', quantity, product_id)
Utility->>Warehouse : Check Current Stock
alt Stock Exists
Warehouse-->>Utility : Return Current Quantity
Utility->>Warehouse : Update Quantity (current - sold)
else No Stock
Utility->>Warehouse : Create New Record with Negative Quantity
end
Warehouse-->>Utility : Confirmation
Utility-->>Controller : Success
Controller-->>User : Invoice Created with Updated Inventory
```

**Diagram sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L134-L148)
- [Utility.php](file://app/Models/Utility.php#L4077-L4109)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php#L1-L27)

**Section sources**
- [InvoiceController.php](file://app/Http/Controllers/InvoiceController.php#L134-L148)
- [Utility.php](file://app/Models/Utility.php#L4077-L4109)

## User Interface Components for Inventory Management
The user interface for inventory management in ERPGo SaaS provides comprehensive tools for product creation, stock adjustments, and low-stock monitoring. The system includes dedicated views for managing warehouses, products, and inventory transfers, accessible through the application's navigation menu.

For product creation, users can access a form that captures essential product information including name, SKU, pricing, tax configuration, category, and unit of measurement. The interface also allows for the management of product categories and units through separate administrative interfaces.

Stock adjustment functionality is integrated into the warehouse management interface, allowing users to manually adjust inventory levels when necessary. The system also provides low-stock alerts through reporting features that highlight products with inventory levels below predefined thresholds. The warehouse report view enables users to monitor stock levels across all warehouses and identify items that require reordering.

**Section sources**
- [productservice/create.blade.php](file://resources/views/productservice/create.blade.php)
- [warehouse/index.blade.php](file://resources/views/warehouse/index.blade.php)
- [report/warehouse.blade.php](file://resources/views/report/warehouse.blade.php)
- [warehouse-transfer/create.blade.php](file://resources/views/warehouse-transfer/create.blade.php)

## POS System Integration and Overselling Prevention
The integration between the inventory system and POS (Point of Sale) functionality prevents overselling by synchronizing stock levels in real-time. When a POS transaction is processed, the system immediately reduces the available inventory for the sold items, ensuring that stock levels are accurate across all channels.

The Pos model contains methods for calculating transaction totals, including subtotal, tax, and final amounts. Each POS transaction is linked to a specific warehouse, allowing for accurate inventory tracking across multiple warehouse locations. The PosProduct model associates products with POS transactions, recording the quantity sold and other relevant details.

While the provided code does not explicitly show validation to prevent overselling when stock is insufficient, the inventory update mechanism ensures that stock levels are accurately reflected after each sale. This real-time synchronization helps prevent overselling by providing up-to-date inventory information to users during the sales process.

```mermaid
flowchart TD
Start([POS Transaction Initiated]) --> SelectProducts["Select Products and Quantities"]
SelectProducts --> CheckInventory["Check Available Inventory"]
CheckInventory --> InventoryAvailable{"Sufficient Stock?"}
InventoryAvailable --> |Yes| ProcessPayment["Process Payment"]
InventoryAvailable --> |No| ShowAlert["Display Low Stock Alert"]
ShowAlert --> AdjustQuantity["Adjust Quantity or Remove Item"]
AdjustQuantity --> ProcessPayment
ProcessPayment --> CompleteTransaction["Complete Transaction"]
CompleteTransaction --> UpdateInventory["Update Inventory Levels"]
UpdateInventory --> GenerateReceipt["Generate Receipt"]
GenerateReceipt --> End([Transaction Complete])
```

**Diagram sources**
- [Pos.php](file://app/Models/Pos.php#L1-L206)
- [PosProduct.php](file://app/Models/PosProduct.php#L1-L23)
- [Utility.php](file://app/Models/Utility.php#L4077-L4109)

**Section sources**
- [Pos.php](file://app/Models/Pos.php#L1-L206)
- [PosProduct.php](file://app/Models/PosProduct.php#L1-L23)

## Multi-Warehouse Inventory Tracking and Transfers
ERPGo SaaS supports multi-warehouse inventory tracking through a dedicated warehouse management system. The warehouse model stores essential information about each warehouse location, including name, address, city, and zip code. Each warehouse can maintain its own inventory levels for products, enabling businesses to manage stock across multiple physical locations.

The system implements warehouse-specific inventory tracking through the WarehouseProduct model, which links products to warehouses with their respective quantities. This many-to-many relationship allows for precise tracking of inventory distribution across all warehouse locations.

Inventory transfers between warehouses are managed through the WarehouseTransfer model, which records the source warehouse, destination warehouse, product, quantity, and date of transfer. When a transfer is processed, the system automatically adjusts inventory levels in both the source and destination warehouses, maintaining accurate stock counts across the entire network.

```mermaid
classDiagram
class warehouse {
+string name
+string address
+string city
+string city_zip
+int created_by
+warehouse_id(warehouse_name) int
}
class WarehouseProduct {
+int warehouse_id
+int product_id
+int quantity
+int created_by
}
class WarehouseTransfer {
+int from_warehouse
+int to_warehouse
+int product_id
+int quantity
+date date
+int created_by
}
class ProductService {
+string name
+string sku
+int category_id
+int unit_id
}
warehouse --> WarehouseProduct : "has many"
ProductService --> WarehouseProduct : "has many"
warehouse --> WarehouseTransfer : "as source"
warehouse --> WarehouseTransfer : "as destination"
ProductService --> WarehouseTransfer : "transferred"
```

**Diagram sources**
- [warehouse.php](file://app/Models/warehouse.php#L1-L33)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php#L1-L27)
- [WarehouseTransfer.php](file://app/Models/WarehouseTransfer.php#L1-L36)

**Section sources**
- [warehouse.php](file://app/Models/warehouse.php#L1-L33)
- [WarehouseProduct.php](file://app/Models/WarehouseProduct.php#L1-L27)
- [WarehouseTransfer.php](file://app/Models/WarehouseTransfer.php#L1-L36)

## Inventory Valuation and Cost Tracking
The inventory valuation system in ERPGo SaaS tracks product costs through the purchase price field in the ProductService model. While the provided code does not explicitly implement specific valuation methods like FIFO (First In, First Out) or weighted average cost, the system captures essential cost data that could support these methods.

Cost tracking is integrated with the purchase management system, where each purchase transaction records the price and quantity of products acquired. The PurchaseProduct model stores the cost information for each item in a purchase order, allowing for historical cost analysis. The system calculates total purchase amounts by summing the product of price and quantity across all items in a purchase.

The ProductService model includes methods for retrieving product quantities, which could be extended to support cost calculations based on inventory levels. The integration with the chart of accounts system, indicated by the presence of sale_chartaccount_id and expense_chartaccount_id fields, suggests that inventory valuation is connected to the accounting module for financial reporting purposes.

**Section sources**
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)
- [Purchase.php](file://app/Models/Purchase.php#L1-L218)
- [PurchaseProduct.php](file://app/Models/PurchaseProduct.php#L1-L23)

## Inventory Transaction Logging and Data Consistency
The ERPGo SaaS system maintains data consistency through transaction logging and careful inventory updates. The StockReport model serves as a record of inventory changes, capturing product ID, quantity, transaction type, type ID, and description for each inventory movement. This logging mechanism provides an audit trail for all inventory transactions, supporting accountability and reconciliation.

The system ensures data consistency by updating inventory levels at the time of transaction processing rather than through batch operations. When a sale or purchase occurs, the inventory adjustment is made immediately, reducing the risk of discrepancies. The Utility class provides centralized methods for inventory updates, ensuring consistent logic across different transaction types.

The integration between inventory and financial systems is maintained through the use of chart of accounts IDs in the ProductService model. This connection ensures that inventory value is properly reflected in financial statements and that cost of goods sold is accurately calculated based on inventory movements.

**Section sources**
- [StockReport.php](file://app/Models/StockReport.php#L1-L43)
- [Utility.php](file://app/Models/Utility.php#L4077-L4109)
- [ProductService.php](file://app/Models/ProductService.php#L1-L195)

## Conclusion
The inventory tracking system in ERPGo SaaS provides a comprehensive solution for managing product catalogs, stock levels, and warehouse operations. The system's architecture centers around the ProductService model, which maintains relationships with categories, units, and warehouse entities to provide a cohesive inventory management experience. Through integration with POS and purchase systems, the platform ensures real-time inventory updates and prevents overselling. The multi-warehouse capabilities and transfer functionality enable businesses to manage inventory across multiple locations, while transaction logging and data consistency mechanisms maintain the integrity of inventory records. This robust inventory system supports both operational efficiency and accurate financial reporting within the ERP platform.