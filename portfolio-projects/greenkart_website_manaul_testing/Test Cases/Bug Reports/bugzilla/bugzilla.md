**Summary**
Items added to the shopping cart are lost after refreshing the page

**What did you do? (steps to reproduce)**

1. Navigate to the site (`[https://rahulshettyacademy.com/seleniumPractise/#/](https://rahulshettyacademy.com/seleniumPractise/#/)`).
2. Add one or more items to the shopping cart by clicking the "ADD TO CART" button (e.g., Brocolli, Cauliflower).
3. Open/view the cart to verify items are present.
4. Refresh the web browser page (F5 or Ctrl+R).
5. Open the shopping cart again.

**What happened? (actual results)**
The shopping cart is reset and emptied ("You cart is empty!"), losing all previously added items upon refreshing the page.

**What should have happened? (expected results)**
The items added to the shopping cart should persist across page refreshes (via local storage, session storage, or user session state).

**Screenshots**
![alt text](<items added to the cart-1.png>) ![alt text](<items lost-1.png>)
![alt text](<items lost.png>)