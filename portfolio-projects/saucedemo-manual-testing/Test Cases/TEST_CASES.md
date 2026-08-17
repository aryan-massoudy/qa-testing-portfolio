# Test Cases: SauceDemo (Swag Labs)

**Author:** Aryan Massoudy  
**Focus:** Manual Functional Test Cases  

---

## TC-01: Successful User Login
* **Description:** Verify that a standard user can log in successfully with valid credentials.
* **Pre-conditions:** Chrome is open, user is on `https://www.saucedemo.com`.
* **Test Steps:**
  1. Enter `standard_user` in the Username field.
  2. Enter `secret_sauce` in the Password field.
  3. Click the "Login" button.
* **Expected Result:** User is redirected to the Inventory page (`/inventory.html`). The product catalog and shopping cart icon are visible.
* **Status:** Pending Testing

---

## TC-02: Product Sorting (Price: Low to High)
* **Description:** Verify that products are sorted correctly by price in ascending order.
* **Pre-conditions:** User is logged in and on the Inventory page.
* **Test Steps:**
  1. Click the product sort dropdown dropdown menu.
  2. Select option "Price (low to high)".
* **Expected Result:** The first item displayed should be the lowest priced item and the last item should be the highest priced item.
* **Status:** Pending Testing


---

## TC-03: Mandatory Fields Validation in Checkout
* **Description:** Verify that the system blocks checkout if required personal information fields are left blank.
* **Pre-conditions:** User has added an item to the cart and is on the "Checkout: Your Information" page.
* **Test Steps:**
  1. Leave First Name, Last Name, and Postal Code fields completely empty.
  2. Click the "Continue" button.
* **Expected Result:** The system prevents progression to the next page and displays an error message: `Error: First Name is required`.
* **Status:** Pending Testing
