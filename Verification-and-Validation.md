# Verification and Validation

This page explains the verification and validation activities performed for **InventoryIQ**.

Verification and validation were mainly completed through manual testing, team review, and an in-class project demo. Since InventoryIQ was developed as a class project, our testing focused on making sure the main features worked correctly and that the system met the basic needs of our intended users.

## Verification

Verification answers the question:

> Did we build the product right?

For InventoryIQ, verification focused on checking that the internal features of the application worked as intended. Our team tested the system manually by running the application, using each major feature, and checking whether the output matched the expected behavior.

### Manual Testing Activities

We performed manual testing on the main parts of the application, including:

- User login and authentication
- Dashboard navigation
- Product creation
- Product editing
- Product deletion
- Inventory data display
- Finance page functionality
- Main dashboard information display
- Page routing and button navigation

During testing, we checked that each feature responded correctly when used normally. For example, when a product was added, we verified that the product appeared in the inventory list. When a product was edited or deleted, we verified that the changes were reflected in the application.

## Validation

Validation answers the question:

> Did we build the right product?

For InventoryIQ, validation focused on whether the application met the needs of users who want a simple way to manage inventory information.

### Validation Activities

Our validation activities included:

- Demonstrating the application in class
- Showing the major features of the system
- Confirming that the application supported the main project goal: inventory management
- Reviewing whether the interface was understandable and easy to navigate
- Checking that users could add, view, update, and delete inventory items

The in-class demo helped validate that InventoryIQ worked as a usable product from the user's perspective. The demo showed that the system could support the basic workflow of managing inventory through a web-based interface.

## Testing Summary

| Feature Tested | Type of Testing | Result |
|---|---|---|
| Login system | Manual testing | Worked as expected |
| Dashboard navigation | Manual testing | Worked as expected |
| Add product | Manual testing | Worked as expected |
| Edit product | Manual testing | Worked as expected |
| Delete product | Manual testing | Worked as expected |
| View inventory | Manual testing | Worked as expected |
| Finance page | Manual testing | Worked as expected |
| Main dashboard display | Manual testing | Worked as expected |
| In-class demo | Validation | Successfully demonstrated |

## JUnit Testing

JUnit testing was not used in the final version of our project because InventoryIQ was built using a web application stack rather than a Java-based backend. Our testing was completed through manual functional testing and live demonstration instead.

## JaCoCo Code Coverage

JaCoCo coverage analysis was not used for this project. Since our project was not primarily Java-based and did not use JUnit tests, we did not generate a JaCoCo coverage report.

## Conclusion

Overall, InventoryIQ was verified through manual testing of the system’s main features and validated through an in-class demonstration. The testing process helped confirm that the core functionality worked correctly and that the application met its main goal of helping users manage inventory information in a simple and organized way.