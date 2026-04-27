# Test Plan – Swag Labs Web Application


## 1. Introduction

### 1.1 Purpose
This test plan defines the scope, approach, resources, and schedule for testing the Swag Labs web application.  
The objective is to ensure that the core functionalities of the system work as expected and meet user requirements.


### 1.2 Application Overview
Swag Labs is a sample web-based e-commerce application designed for testing purposes.  
It simulates a basic online shopping experience where users can interact with the system through authentication, product browsing, cart management, and a checkout workflow.

The application includes different user types to represent various system behaviors, making it suitable for functional and usability testing.



## 2. Scope

### 2.1 In Scope

The testing will focus on validating the following core functionalities:

- Login functionality (valid login, invalid login, and locked user scenarios)  
- Product listing and sorting functionality  
- Add to cart and remove from cart features  
- Cart validation (item count, product details, and updates)  
- Checkout process (user information, overview page, and order completion)  
- Navigation features (All Items, About, Logout, Reset App State)  

#### Authentication
- Login with valid credentials  
- Login with invalid credentials  
- Locked user behavior  

#### Product Module
- Product listing display  
- Product details visibility  
- Sorting functionality (e.g., Name A–Z)

#### Cart Module
- Add items to cart  
- Remove items from cart  
- Cart badge/count validation  

#### Checkout Process
- Enter user information (First Name, Last Name, Zip Code)  
- Checkout overview validation (price, tax, total)  
- Order completion  

#### Navigation
- All Items  
- About  
- Logout  
- Reset App State  


## 3. Test Approach

### 3.1 Testing Types

#### Functional Testing
Validate that all features behave according to requirements.

#### UI Testing
Verify layout, alignment, and visibility of UI elements.

#### Usability Testing
Ensure the application is user-friendly and easy to navigate.

#### Negative Testing
Validate system behavior with invalid inputs and edge cases.

#### End-to-End Testing
Test complete user workflow:

> Login → Product Selection → Cart → Checkout → Finish  



### 3.2 Test Techniques
- Black-box testing  
- Exploratory testing  
- Scenario-based testing  



### 3.3 Test Data

**Usernames:**
- standard_user  
- locked_out_user  
- problem_user  
- performance_glitch_user  
- error_user  
- visual_user  

**Password:**
- secret_sauce  


### 3.4 Test Environment
- **Application**: Swag Labs Demo Site  
- **Browser**: Google Chrome  
- **Operating System**: Windows  
- **Execution Type**: Manual Testing  



## 4. Risk Analysis

### 4.1 High-Risk Areas
- Login functionality failures  
- Cart inconsistencies (items not added/removed correctly)  
- Checkout calculation errors (total, tax)  
- Validation failures in checkout forms  

### 4.2 Medium-Risk Areas
- Product sorting functionality  
- Navigation menu operations (Logout, Reset App State)  

### 4.3 Low-Risk Areas
- UI alignment issues  
- Minor content/text inconsistencies  



## 5. Assumptions
- The application is stable and accessible  
- Test credentials remain valid  
- Internet connection is stable  



## 6. Entry and Exit Criteria

### Entry Criteria
- Application is accessible  
- Test environment is ready  
- Test data is available  

### Exit Criteria
- All critical test cases are executed  
- Major defects are resolved or documented  
- Test summary report is prepared  



## 7. Deliverables
- Test Plan  
- Test Cases  
- Bug Reports  
- Test Summary Report  