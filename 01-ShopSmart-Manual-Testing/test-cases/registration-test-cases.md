# ShopSmart – Registration Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test date:** 18/12/2006

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |

| TC-REG-001 | TS-REG-02 | 1. Open registration page<br>2. Leave First name empty<br>3. Click Register | First name: (empty) | "First name is required" is shown | "First name is required" is shown | ✅ Pass | 

| TC-REG-002 | TS-REG-02 | 1. Open registration page<br>2. Leave Last name empty<br>3. Click Register | Last name: (empty) | Required-field message is shown for Last name | [exact message you see] | [Pass/Fail] |
| TC-REG-003 | TS-REG-02 | 1. Open registration page<br>2. Leave Date of Birth empty<br>3. Click Register | DOB: (empty) | "Date of Birth is required." is shown | "Date of Birth is required." is shown | ✅ Pass |
| TC-REG-004 | TS-REG-03 | 1. Open registration page<br>2. Enter DOB in wrong format | DOB: 12/05/1990 | "Please enter a valid date in YYYY-MM-DD format." is shown | "Please enter a valid date in YYYY-MM-DD format." is shown | ✅ Pass |
| TC-REG-005 | TS-REG-04 | 1. Enter DOB 18 years + 1 day before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-13 (test date 14 Dec 2026) | Registration is accepted | Registration is accepted | ✅ Pass |
| TC-REG-006 | TS-REG-04 | 1. Enter DOB exactly 18 years before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-14 (test date 14 Dec 2026) | Registration is accepted | "Customer must be 18 years old." is shown | ❌ Fail – [SS-BUG-001](../bug-reports/SS-BUG-001-age-validation-boundary.md) |
| TC-REG-007 | TS-REG-04 | 1. Enter DOB 18 years − 1 day before test date<br>2. Fill other fields validly<br>3. Click Register | DOB: 2008-12-15 (test date 14 Dec 2026) | "Customer must be 18 years old." is shown | "Customer must be 18 years old." is shown | ✅ Pass |
| TC-REG-008 | TS-REG-03 | 1. Enter a non-existent date<br>2. Click Register | DOB: 2023-02-30 | Invalid date message is shown | [your result] | Not executed |
| TC-REG-009 | TS-REG-05 | 1. Enter only spaces in First name<br>2. Click Register | First name: "   " | Required/invalid message is shown | [your result] | Not executed |
| TC-REG-010 | TS-REG-05 | 1. Enter numbers in First name<br>2. Click Register | First name: 12345 | Validation message is shown (or document actual behaviour) | [your result] | Not executed |
| TC-REG-011 | TS-REG-01 | 1. Fill all fields with valid data<br>2. Click Register | Valid test data | Account is created and the user can log in | [your result] | Not executed |
