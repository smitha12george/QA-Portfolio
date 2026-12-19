# ShopSmart – Registration Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test dates:** 14–19 Dec 2026 (age boundary tests executed on 14 Dec 2026)

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-REG-001 | TS-REG-02 | 1. Open registration page<br>2. Leave First name empty<br>3. Click Register | First name: (empty) | "First name is required" is shown | "First name is required" is shown | ✅ Pass |
| TC-REG-002 | TS-REG-02 | 1. Open registration page<br>2. Leave Last name empty<br>3. Click Register | Last name: (empty) | "Last name is required" is shown | "Last name is required" is shown | ✅ Pass |
| TC-REG-003 | TS-REG-02 | 1. Open registration page<br>2. Leave Date of Birth empty<br>3. Click Register | DOB: (empty) | "Date of Birth is required." is shown | "Date of Birth is required." is shown | ✅ Pass |
| TC-REG-004 | TS-REG-03 | 1. Open registration page<br>2. Enter DOB in wrong format | DOB: 12/05/1990 | "Please enter a valid date in YYYY-MM-DD format." is shown | "Please enter a valid date in YYYY-MM-DD format." is shown | ✅ Pass |
| TC-REG-005 | TS-REG-04 | 1. Enter DOB 18 years + 1 day before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-13 (test date 14 Dec 2026) | Registration is accepted | Registration is accepted | ✅ Pass |
| TC-REG-006 | TS-REG-04 | 1. Enter DOB exactly 18 years before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-14 (test date 14 Dec 2026) | Registration is accepted | "Customer must be 18 years old." is shown | ❌ Fail – [SS-BUG-001](../bug-reports/SS-BUG-001-age-validation-boundary.md) |
| TC-REG-007 | TS-REG-04 | 1. Enter DOB 18 years − 1 day before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-15 (test date 14 Dec 2026) | "Customer must be 18 years old." is shown | "Customer must be 18 years old." is shown | ✅ Pass |
| TC-REG-008 | TS-REG-03 | 1. Enter DOB in a different date format<br>2. Click Register | DOB: 23-03-24 | "Please enter a valid date in YYYY-MM-DD format." is shown | "Please enter a valid date in YYYY-MM-DD format." is shown | ✅ Pass |
| TC-REG-009 | TS-REG-03 | 1. Enter a non-existent date<br>2. Click Register | DOB: 2000-03-45 | "Please enter a valid date in YYYY-MM-DD format." is shown | "Please enter a valid date in YYYY-MM-DD format." is shown | ✅ Pass |
| TC-REG-010 | TS-REG-05 | 1. Enter only spaces in First name<br>2. Click Register | First name: (3 spaces only) | "First name is required" is shown | "First name is required" is shown | ✅ Pass |
| TC-REG-011 | TS-REG-05 | 1. Enter numbers in First name<br>2. Fill other fields validly<br>3. Click Register | First name: 12345 | Validation message is shown (no requirement defined) | Value is accepted; no message shown | ⚠️ Pass with observation – see [OBS-003](../observations.md) |
| TC-REG-012 | TS-REG-01 | 1. Fill all fields with valid data<br>2. Click Register<br>3. Log in with the new account | Valid test data | Account is created and the user can log in | Account is created; user is logged in and redirected to https://practicesoftwaretesting.com/account | ✅ Pass |
| TC-REG-013 | TS-REG-05 | 1. Enter special characters in First name<br>2. Fill other fields validly<br>3. Click Register | First name: @#$% | Validation message is shown (no requirement defined) | Value is accepted; no message shown | ⚠️ Pass with observation – see [OBS-003](../observations.md) |
| TC-REG-014 | TS-REG-05 | 1. Enter First name with exactly 40 characters<br>2. Fill other fields validly<br>3. Click Register | First name: 40 letters | Registration is accepted | Registration is accepted | ✅ Pass |
| TC-REG-015 | TS-REG-05 | 1. Enter First name with 41 characters<br>2. Fill other fields validly<br>3. Click Register | First name: 41 letters | Max-length error message is shown | "The first name field must not be greater than 40 characters." is shown | ✅ Pass |
