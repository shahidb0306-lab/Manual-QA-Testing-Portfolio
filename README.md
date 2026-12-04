# Manual Software Testing Portfolio
**Author:** Muhammad Shahid Arshad  
**Role:** Aspiring SQA Engineer | Manual Software Tester  
**Location:** Gujranwala, Pakistan  

## Project Overview
This repository showcases my practical hands-on experience in Manual Software Testing. It includes **Functional & UI Test Cases** and **Bug Reports** created for a standard E-Commerce Web Application (Login, Registration, Search, and Cart modules).

---

## 1. Test Cases (E-Commerce Web Application)

| Test Case ID | Module | Test Scenario | Test Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC_001** | Login | Verify login with valid email and password | 1. Go to Login page<br>2. Enter valid email & password<br>3. Click 'Login' | User should be redirected to the Dashboard successfully | User logged in and redirected to Dashboard | **Pass** |
| **TC_002** | Login | Verify login with invalid password | 1. Go to Login page<br>2. Enter valid email & wrong password<br>3. Click 'Login' | Error message "Invalid email or password" should appear | Proper error message displayed | **Pass** |
| **TC_003** | Login | Verify login with empty fields | 1. Leave Email & Password blank<br>2. Click 'Login' | Validation prompt "Required fields cannot be empty" should show | Validation message appeared | **Pass** |
| **TC_004** | Registration | Verify signup with an already registered email | 1. Open Signup form<br>2. Enter existing email & details<br>3. Click 'Register' | System should show "Email already exists" | Alert displayed properly | **Pass** |
| **TC_005** | Search | Verify product search with valid keyword | 1. Click Search bar<br>2. Type "Smart Watch" & press Enter | Relevant smart watch products should be listed | Relevant products displayed | **Pass** |
| **TC_006** | Search | Verify product search with special characters | 1. Enter "@#$%" in Search bar<br>2. Press Enter | System should show "No products found" without crashing | "No results found" message displayed | **Pass** |
| **TC_007** | Add to Cart | Verify adding a product to the shopping cart | 1. Open any product page<br>2. Click 'Add to Cart' | Product should be added and cart counter updated to 1 | Item added & counter updated | **Pass** |
| **TC_008** | Checkout | Verify checkout without entering shipping address | 1. Go to Cart<br>2. Click 'Proceed to Checkout' with blank address | System should restrict checkout and ask for shipping address | System accepted blank address | **Fail** |

---

## 2. Sample Bug Reports

### Bug_001: Checkout allowed without mandatory shipping address
* **Severity:** High | **Priority:** High  
* **Environment:** Windows 10, Google Chrome (v130)  
* **Steps to Reproduce:**
  1. Add any item to the shopping cart.
  2. Navigate to the Checkout page.
  3. Leave the "Shipping Address" field empty and click "Place Order".
* **Expected Result:** The system should display a validation error and prevent order placement.  
* **Actual Result:** The order was placed without a delivery address.  
* **Status:** Open  

### Bug_002: "Forgot Password" email link takes more than 10 minutes to arrive
* **Severity:** Medium | **Priority:** High  
* **Environment:** Android 13, Mobile Chrome  
* **Steps to Reproduce:**
  1. Click on "Forgot Password" on the Login screen.
  2. Enter a valid registered email and submit.
* **Expected Result:** Password reset link should arrive within 1–2 minutes.  
* **Actual Result:** Email arrived after 12 minutes, causing the token to expire.  
* **Status:** Open  

### Bug_003: Search button overlaps text on mobile screen view
* **Severity:** Low | **Priority:** Medium  
* **Environment:** Mobile Screen (360x800 resolution)  
* **Steps to Reproduce:**
  1. Open the homepage on a mobile browser.
  2. Tap on the top search bar and type a long product name.
* **Expected Result:** Text should stay inside the input box cleanly.  
* **Actual Result:** Typed text overlaps with the search icon on the right side.  
* **Status:** Open  
