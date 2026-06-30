# QA Intern Assignment - User Authentication & Authorization

## Project Overview

This project contains manual and automation testing deliverables for a JWT-based authentication system.

The assignment covers:

* User Registration Testing
* Login Testing
* JWT Authentication Testing
* Authorization Testing
* Boundary Value Analysis
* Security Validation
* Selenium Automation Framework

---

## Technologies Used

* Java
* Selenium WebDriver
* TestNG
* Maven
* Eclipse IDE

---

## Folder Structure

QAAuthAssignment/

* ManualTestCases.md
* BoundaryCases.md
* TestData.csv
* Assumptions.md
* README.md
* Automation/
* Evidence/

---

## Automated Test Scenarios

1. Successful Registration
2. Duplicate Email Registration
3. Successful Login
4. Invalid Password Login
5. Dashboard Access Without Login

---

## Framework Design

The automation framework follows Page Object Model (POM) design pattern.

Packages used:

* pages
* tests
* utils

---

## How To Run Automation Tests

1. Open project in Eclipse
2. Update Maven dependencies
3. Right click test class
4. Run As → TestNG Test

---

## Assumptions

* JWT token is returned after successful login
* Dashboard route is protected using JWT authentication
* Email addresses are normalized to lowercase
* Backend validation is enforced even if frontend validation exists
