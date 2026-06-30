# Boundary Test Cases

## Name Field Boundary Tests

| Test Data                 | Character Count | Expected Result |
| ------------------------- | --------------- | --------------- |
| John                      | 4               | Fail            |
| Johns                     | 5               | Pass            |
| abcdefghijklmnopqrstuvwx  | 24              | Pass            |
| abcdefghijklmnopqrstuvwxy | 25              | Fail            |

## Password Boundary Tests

| Test Data   | Length | Expected Result |
| ----------- | ------ | --------------- |
| Pass123456  | 11     | Fail            |
| Pass1234567 | 12     | Pass            |

## Email Edge Cases

| Test Data                                                                                                     | Scenario                 | Expected Result              |
| ------------------------------------------------------------------------------------------------------------- | ------------------------ | ---------------------------- |
| [USER@TEST.COM](mailto:USER@TEST.COM)                                                                         | Uppercase email          | Email converted to lowercase |
| user@test                                                                                                     | Missing domain extension | Fail                         |
| user @test.com                                                                                                | Space inside email       | Fail                         |
| [verylongemailaddressverylongemailaddress@test.com](mailto:verylongemailaddressverylongemailaddress@test.com) | Long email               | System handles properly      |

## Rate Limit Boundary Tests

| Attempt Count | Expected Result                   |
| ------------- | --------------------------------- |
| 10            | Requests allowed                  |
| 11            | API returns 429 Too Many Requests |
