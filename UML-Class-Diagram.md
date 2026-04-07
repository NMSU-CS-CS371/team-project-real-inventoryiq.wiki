## UML Class Diagram

![UMLClassDiagramiIQ](https://github.com/user-attachments/assets/fa41e60d-7f47-4b9f-a607-c10eaac39935)

### UML Class Diagram Description

InventoryIQ is designed around a small set of main classes that each have a specific responsibility. The core of the system is the Product class, which stores information about each inventory item such as its name, quantity, price, SKU, and low-stock threshold. The Category class is used to organize products into groups, which makes the inventory easier to manage and display.

### Main Classes

* The Product class stores information about each inventory item.
It tracks the product name, quantity, price, SKU, and low-stock level.
Its job is to represent one inventory item.

* The Category class is used to group products together.
Its job is to organize the inventory into sections.

* The ProductForm class handles user input for products.
Its job is to make sure product data is valid before saving.

* The CategoryForm class handles user input for categories.
Its job is to make sure category data is valid before saving.

* The DashboardView class controls the home page.
Its job is to display inventory summaries, low stock items, and other useful information.

* The ProductListView class shows all products.
Its job is to display products and allow filtering.

* The CategoryDetailView class shows one category and the products inside it.
Its job is to let the user view grouped inventory.

* The LowStockService class checks which products are running low.
Its job is to keep the low stock logic separate from the views.

* The CSVExportService class handles exporting inventory data.
Its job is to generate a CSV file.

* The ExpenseCalculator class is a planned feature.
Its job will be to calculate inventory value, expenses, and budget-related information.

### Interaction Between Classes

The Product class connects to the Category class because products belong to categories. The forms connect to the models because they create and update data. The views connect to the models and services because they display information to the user. The services connect to the models because they use product and category data to perform tasks. This design keeps the system clean because each class has its own responsibility.

### Singleton Classes

InventoryIQ does not currently use singleton classes.

Most classes create multiple objects when needed.
For example, the system can have many products and many categories at the same time.

### Control Issues

InventoryIQ uses a simple request-response structure.

The user clicks or submits something.
A view handles the request.
The system gets the needed data.
Then the page is returned.

The system does not use threading.

The system also does not currently use outside APIs or real-time services.

This keeps the control flow simple and easy to manage.