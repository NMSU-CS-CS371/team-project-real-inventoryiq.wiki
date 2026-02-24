# User Stories for InventoryIQ
## **1. Add New Inventory Item.**

_Story_: 
* As a store owner, I want to add new products to my inventory so that I can keep track of all items my business holds.

_Elaboration_: 
* When the business acquires the new product or restocks an existing item, they need a way to register it in the system. The user should be able to input the details of the product.

_Acceptance Test_: 
* Add a new item with all the required data and verify it appears in the inventory list.

_Constraints_: None.

_Effort estimations_: 13.

## **2. View Current Stock Levels**
_Story_: 
* As a business owner, I want to take a look at the current quantity of all items in my inventory so that I can know what I have at any time.

_Elaboration_: 
* A feature of any inventory system is visibility into current stock. Users should be able to see a list of all items along with quantities.

_Acceptance Test_: 
* After adding several items with known quantities, open the stock view and confirm the quantities are correct.

_Constraints_: Stock levels must reflect the most recent updates in real time.

_Effort Estimations_: 8.

## **3. Update Stock Quantity.**
_Story_:  
* As an employee, I want to update the quantity of an existing inventory item so that the system reflects what was sold, received, or removed.

_Elaboration_: 
* Stock levels change constantly due to sales, deliveries, or removals. Employees need a simple way to adjust quantities without having to re-enter all item details.

_Acceptance Test_: 
* Update the quantity of an existing item and verify the new value is reflected in the stock view.

_Constraints_: Quantity cannot be set below zero. Only authorized users (employees and above) may update quantities.

_Effort Estimation_: 13

## **4. Receive Low Stock Alerts.**
_Story_: 
* As a store owner, I want to receive an alert when an item falls below a defined minimum quantity so that I can reorder before running out of stock.

_Elaboration_: 
* Running out of stock can mean lost sales and unhappy customers. Each item should have a configurable minimum threshold, and when stock drops to or below that threshold, the system should notify the owner via an in-app alert or email.

_Acceptance Test_: 
* Set a minimum threshold for an item and reduce its quantity to below that threshold. Confirm that an alert appears in the app and/or is sent via email.

_Constraints_:  Each item must have an individually configurable threshold. Alerts must be sent within a reasonable time of the threshold being crossed

_Effort Estimation_: 13

## **5. Generate Inventory Report.**

_Story_:
* As a store manager, I want to generate a summary report of my inventory so that I can review the overall value, stock status, and category breakdown of my products.

_Elaboration_: 
* Business managers need periodic snapshots of their inventory for financial planning and purchasing decisions. The report should include the total item count, total inventory value, and a breakdown by category

_Acceptance Test_: 
* Generate a report with a known set of inventory data and verify that item counts, total values, and category breakdowns are correct.

_Constraints_: Report must reflect current data at the time of generation.

_Effort Estimation_: 21

## **6. Search and Filter Inventory.**

_Story_: 
* As an employee, I want to search and filter inventory items by name, or category so that I can quickly locate a specific product without scrolling through the entire list.

_Elaboration_: 
* As inventory grows, finding a specific item manually becomes inefficient. A search bar and filter options allow employees to quickly locate items during fast-paced work situations.

_Acceptance Test_: 
* Enter a product name in the search bar and confirm that matching items appear. Search and confirm that the correct item is returned. Apply a category filter and confirm only items from that category are shown.

_Constraints_:  Search must return results as the user types. Filters for category and stock status (in stock / low stock / out of stock)

_Effort Estimation_: 8

## Core Value 💎
### InventoryIQ's core value is _Extreme Usability_
It provides small business owners with a fast, mistake-resistant, and action-oriented inventory system that **Eliminates** complexity and focuses only on what matters: _clear restocking decisions_, _real-time_ product insight, and _future insights to reinvest into your business_.
