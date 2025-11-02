Supply Chain Analytics Dashboard
Project Overview
This project is a real-time Supply Chain Analytics Dashboard built using Power BI and SQL Server.
It analyzes key metrics such as orders, deliveries, supplier performance, transport cost, and inventory trends to improve supply chain efficiency.

Objectives
Track order and delivery performance across months
Analyze supplier-wise and category-wise orders
Monitor delivery percentage and transport costs
Provide interactive filters by month, category, and region
Build a professional dashboard with real business logic

Technologies Used
SQL Server (T-SQL) – for database creation and data management
Power BI – for data modeling and dashboard visualization
DAX – for measures and KPIs
Excel – for optional data validation and export
Data Model Design

Tables created:
Products – product details with category and cost
Suppliers – supplier information with region and contact
Orders – customer orders with dates, quantity, and status
Shipments – shipment details linked to orders
InventoryTransactions – stock movements (in/out)

Relationships:
Orders[SupplierID] → Suppliers[SupplierID]
Orders[ProductID] → Products[ProductID]
Shipments[OrderID] → Orders[OrderID]

Power BI Dashboard Features
Top Row: KPI Cards showing Total Orders, Delivered Orders %, Total Transport Cost, and Total Suppliers
Middle Row: Column and Bar Charts showing Orders by Supplier Region and Orders by Category
Bottom Row: Line Chart showing Monthly Delivery Performance (Delivered % and Total Orders)
Right Side: Optional Map showing supplier distribution by region
Filters: Month, Category, and Supplier Region slicers
Design and Formatting
Consistent blue-green theme
Rounded visuals with shadows
Dropdown slicers for a clean look
Proper numeric and percentage formatting

How to Run
Create tables in SQL Server using the provided T-SQL scripts.
Insert sample data into each table.
Open Power BI and connect to your SQL Server database.
Load tables, create relationships, and add DAX measures.
Design visuals and slicers as per layout.
