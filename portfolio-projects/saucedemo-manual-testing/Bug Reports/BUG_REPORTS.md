# Bug Reports: SauceDemo (Swag Labs)

**Author:** Aryan Massoudy  
**Environment:** Windows 11, Google Chrome (Version 151.0.7922.138)  

---

## BUG-01: Incorrect Product Image Displayed for Sauce Labs Bolt T-Shirt (Problem User)
* **Severity:** Very High  
* **Priority:** Very High  
* **Environment:** Windows 11, Google Chrome (Version 151.0.7922.138)  

### Description
When logging in as the `problem_user` and viewing the inventory catalog, the "Sauce Labs Bolt T-Shirt" displays an incorrect, broken product image (dog picture) instead of the actual t-shirt item image.

### Steps to Reproduce
1. Navigate to `https://www.saucedemo.com`.
2. Log in using username: `problem_user` and password: `secret_sauce`.
3. Observe the product photos in catalog grid.

### Expected Result
The product images should correctly display the each products graphic.

### Actual Result
A dog image appears for all products.

### Screenshot
![products show wrong images](product_img_wrong.png)


---

## BUG-02: In Checkout Form Last Name cannot be filled
* **Severity:** High  
* **Priority:** High  
* **Environment:** Windows 11, Google Chrome (Version 151.0.7922.138)  

### Description
During the checkout process, the Last Name field cannot be filled because whenever the user enters the last name, it switches back into First Name filed and overwrite it.

### Steps to Reproduce
1. Add any item to the cart and proceed to checkout.
2. Enter valid text in "First Name" and move to the "Last Name".
3. Enter a value (e.g., `John`) into the "Last Name" field.
4. The value will appear in the First Name instead of Last Name field.

### Expected Result
The Last Name should be entered and shown in the Last Name field.

### Actual Result
Whatever entered in the Last Name field will appear and overwrite itself in the First Name field.

### Screenshot
![last name box error](<last name box error.png>)