# Test Plan: SauceDemo (Swag Labs) E-Commerce Application

**Author:** Aryan Massoudy  
**Target:** Manual Functional Testing & Defect Tracking  
**Environment:** Windows 11, Google Chrome (Version 151.0.7922.138), Jira Cloud  

---

## 1. Introduction & Objective
The objective of this test plan is to verify the core functional features of the SauceDemo web shop (`https://www.saucedemo.com`). As a manual QA tester, this project demonstrates my ability to design test cases, execute structured functional testing, and log precise bug reports using Jira.

## 2. Scope of Testing
### In-Scope (Tested Features):
* **Authentication / Login:** Standard user, locked-out user, and problem user behavior.
* **Inventory / Product Catalog:** Sorting products (A-Z, Z-A, Price low-high, high-low), adding/removing items from the cart.
* **Checkout Process:** Filling out customer information (First Name, Last Name, Postal Code), reviewing order total, and completing the order.

### Out-of-Scope:
* Performance / Load testing
* Automated end-to-end UI script execution (kept strictly to manual QA focus)

## 3. Test Strategy & Approach
* **Functional Testing:** Black-box testing based on functional requirements of the web application.
* **Negative Testing:** Testing edge cases, invalid inputs during checkout, and intentionally broken user flows (using the SauceDemo `problem_user` profile).
* **Defect Management:** Documenting discovered issues with reproduction steps, expected vs. actual results, and severity ratings in Jira.