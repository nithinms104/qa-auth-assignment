# Manual Test Cases

This document contains manual test cases for User Authentication and Authorization system using JWT authentication.

Coverage includes:

* Registration Testing
* Login Testing
* Validation Testing
* JWT Authentication Testing
* Security Testing
* Boundary Testing
* Concurrency Testing
* Rate Limiting

---

# Registration Test Cases

| Test Case ID | Title                                                                     | Preconditions                                 | Steps                                                                                                                 | Test Data                                                                                      | Expected Result                                                         | Priority |
| ------------ | ------------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------- |
| TC_REG_001   | Verify successful user registration with valid details                    | User is on Registration page                  | 1. Enter valid name 2. Enter valid email 3. Enter valid password 4. Enter matching confirm password 5. Click Register | Name: Nithin M S Email: [nithinms@test.com](mailto:nithinms@test.com) Password: NithinPass1234 | User is registered successfully and 201 Created message is displayed    | High     |
| TC_REG_002   | Verify registration fails when Name field is empty                        | User is on Registration page                  | 1. Leave Name empty 2. Enter remaining valid details 3. Click Register                                                | Name: Empty                                                                                    | Validation error displayed for Name field                               | High     |
| TC_REG_003   | Verify duplicate email registration handling                              | Existing account already registered           | 1. Enter existing email 2. Fill remaining valid details 3. Click Register                                             | Email: [existing@test.com](mailto:existing@test.com)                                           | Registration fails with 409 Conflict error                              | High     |
| TC_REG_004   | Verify rate limiting after more than 10 registration attempts             | User repeatedly attempts registration         | 1. Submit registration 11 times within one hour from same IP                                                          | Multiple requests                                                                              | System blocks request and returns 429 Too Many Requests                 | Medium   |
| TC_REG_005   | Verify system handles simultaneous registration attempts with same email  | Two users attempt registration simultaneously | 1. User A submits registration 2. User B submits same email simultaneously                                            | Email: [sameuser@test.com](mailto:sameuser@test.com)                                           | Only one registration succeeds and second request receives 409 Conflict | Medium   |
| TC_REG_006   | Verify registration fails when Password and Confirm Password do not match | User is on Registration page                  | 1. Enter valid details 2. Enter mismatched passwords 3. Click Register                                                | Password: TestPass1234 Confirm Password: WrongPass1234                                         | Validation error displayed for password mismatch                        | High     |
| TC_REG_007   | Verify registration fails with invalid email format                       | User is on Registration page                  | 1. Enter invalid email 2. Fill remaining fields 3. Click Register                                                     | Email: usertest.com                                                                            | Validation error displayed for invalid email format                     | High     |
| TC_REG_008   | Verify registration fails when password length is less than 12 characters | User is on Registration page                  | 1. Enter password shorter than 12 characters 2. Click Register                                                        | Password: Pass123456                                                                           | Validation error displayed for password length                          | High     |
| TC_REG_009   | Verify registration fails when password contains only letters             | User is on Registration page                  | 1. Enter alphabet-only password 2. Click Register                                                                     | Password: passwordonly                                                                         | Validation error displayed for password complexity                      | Medium   |
| TC_REG_010   | Verify handling of leading and trailing spaces in email field             | User is on Registration page                  | 1. Enter email with spaces 2. Submit form                                                                             | Email: "  [user@test.com](mailto:user@test.com)  "                                             | System trims spaces or displays validation error appropriately          | Medium   |
| TC_REG_011   | Verify email is converted to lowercase during registration                | User is on Registration page                  | 1. Enter uppercase email 2. Submit registration                                                                       | Email: [USER@TEST.COM](mailto:USER@TEST.COM)                                                   | Email is converted and stored in lowercase                              | Medium   |

---

# Login Test Cases

| Test Case ID | Title                                          | Preconditions               | Steps                                                                          | Test Data                                                                 | Expected Result                                                            | Priority |
| ------------ | ---------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------- |
| TC_LOGIN_001 | Verify successful login with valid credentials | User account already exists | 1. Open Login page 2. Enter valid email 3. Enter valid password 4. Click Login | Email: [user@test.com](mailto:user@test.com) Password: TestPass1234       | Login succeeds, JWT token is returned, and user is redirected to Dashboard | High     |
| TC_LOGIN_002 | Verify login fails with incorrect password     | User account already exists | 1. Enter valid email 2. Enter incorrect password 3. Click Login                | Email: [user@test.com](mailto:user@test.com) Password: WrongPass123       | Login fails and API returns 401 Unauthorized                               | High     |
| TC_LOGIN_003 | Verify validation when login fields are empty  | User is on Login page       | 1. Leave Email empty 2. Leave Password empty 3. Click Login                    | Empty fields                                                              | Validation messages displayed and login blocked                            | High     |
| TC_LOGIN_004 | Verify login fails with invalid email format   | User is on Login page       | 1. Enter invalid email format 2. Enter password 3. Click Login                 | Email: user@test Password: TestPass1234                                   | Validation error displayed for invalid email format                        | Medium   |
| TC_LOGIN_005 | Verify login fails for non-registered email    | User is on Login page       | 1. Enter non-existing email 2. Enter valid password 3. Click Login             | Email: [unknown@test.com](mailto:unknown@test.com) Password: TestPass1234 | Login fails and API returns 401 Unauthorized                               | High     |

---

# Authentication & JWT Test Cases

| Test Case ID | Title                                                             | Preconditions              | Steps                                                     | Test Data         | Expected Result                                     | Priority |
| ------------ | ----------------------------------------------------------------- | -------------------------- | --------------------------------------------------------- | ----------------- | --------------------------------------------------- | -------- |
| TC_AUTH_001  | Verify Dashboard access without JWT token                         | User is not logged in      | 1. Attempt to access Dashboard directly                   | No JWT token      | User is redirected to Login page                    | High     |
| TC_AUTH_002  | Verify dashboard access fails with invalid JWT token              | User has invalid JWT token | 1. Modify JWT token 2. Attempt Dashboard access           | Invalid JWT token | Access denied and redirected to Login page          | High     |
| TC_AUTH_003  | Verify JWT token becomes invalid after logout                     | User is logged in          | 1. Login successfully 2. Logout 3. Access Dashboard again | Valid JWT token   | User redirected to Login page and token invalidated | Medium   |
| TC_AUTH_004  | Verify direct URL access to protected page without authentication | User is not logged in      | 1. Enter Dashboard URL directly in browser                | Dashboard URL     | User redirected to Login page                       | High     |

---

# Security Test Cases

| Test Case ID | Title                                                      | Preconditions                | Steps                                             | Test Data                   | Expected Result                                               | Priority |
| ------------ | ---------------------------------------------------------- | ---------------------------- | ------------------------------------------------- | --------------------------- | ------------------------------------------------------------- | -------- |
| TC_SEC_001   | Verify application handles script injection safely         | User is on Registration page | 1. Enter script tag in input field 2. Submit form | "<script>alert(1)</script>" | Application rejects malicious input safely                    | Medium   |
| TC_SEC_002   | Verify application safely handles SQL injection-like input | User is on Login page        | 1. Enter SQL injection pattern 2. Click Login     | Email: ' OR 1=1 --          | Application rejects invalid input without unauthorized access | Medium   |
