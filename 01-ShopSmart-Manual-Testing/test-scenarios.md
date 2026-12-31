# ShopSmart – Test Scenarios

| ID | Feature | Test Scenario | Priority |
|---|---|---|---|
| TS-REG-01 | Registration | Verify registration with all valid data | High |
| TS-REG-02 | Registration | Verify mandatory field validation (empty fields) | High |
| TS-REG-03 | Registration | Verify Date of Birth format validation | Medium |
| TS-REG-04 | Registration | Verify minimum age rule (18 years) using boundary values | High |
| TS-REG-05 | Registration | Verify name fields with invalid input (spaces only, numbers, special characters, very long text) | Medium |
| TS-LOG-01 | Login | Verify login with valid email and password | High |
| TS-LOG-02 | Login | Verify login with invalid credentials (wrong password, unregistered email) | High |
| TS-LOG-03 | Login | Verify mandatory field validation (empty email/password) | High |
| TS-LOG-04 | Login | Verify email format validation | Medium |
| TS-LOG-05 | Login | Verify password field security (masking) | Medium |
| TS-LOG-06 | Login | Verify behaviour after repeated failed login attempts | High |
| TS-LOG-07 | Login | Verify logout and session handling | High |
| TS-SRCH-01 | Search | Verify search with a full product name | High |
| TS-SRCH-02 | Search | Verify search with part of a product name | High |
| TS-SRCH-03 | Search | Verify search with no matching products | Medium |
| TS-SRCH-04 | Search | Verify behaviour when searching with an empty field | Medium |
| TS-SRCH-05 | Filters | Verify filtering by one category and by several categories | High |
| TS-SRCH-06 | Sorting | Verify sorting products by price | High |
| TS-SRCH-07 | Sorting & Filters | Verify the sort order is kept when a filter is applied | Medium |
| TS-SRCH-08 | Search & Filters | Verify that search and category filter work together | Medium |
