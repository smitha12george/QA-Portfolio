# ShopSmart – Login Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test date:** 19/12/2026
**Precondition:** A registered test account exists.

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-LOG-001 | TS-LOG-01 | 1. Open login page<br>2. Enter valid email and password<br>3. Click Login | User is logged in and redirected to the account page | User is logged in and redirected to the account page | passed |
| TC-LOG-002 | TS-LOG-02 | 1. Open login page<br>2. Enter valid email and wrong password<br>3. Click Login | Login fails; an error message should   shown | Login fails; an error message is shown as Invalid email or password| |passed |
| TC-LOG-003 | TS-LOG-02 | 1. Open login page<br>2. Enter unregistered email and any password<br>3. Click Login | Unregistered email |Error message shouwn as Invalid email or password| | passed |
| TC-LOG-004 | TS-LOG-03 | 1. Open login page<br>2. Leave both fields empty<br>3. Click Login | (empty) | Required-field messages are shown as Email is required,Password is required | | passed |
| TC-LOG-005 | TS-LOG-03 | 1. Open login page<br>2. Enter email only, leave password empty<br>3. Click Login | Email only | Password required message is shown as Password is required | | passed |
| TC-LOG-006 | TS-LOG-04 | 1. Open login page<br>2. Enter an invalid email format<br>3. Click Login | e.g. testmail.com | Email format message is shown as Email format is invalid | |passed |
| TC-LOG-007 | TS-LOG-05 | 1. Open login page<br>2. Type a password | Any password | Password characters are masked (dots) | | passed  |
| TC-LOG-008 | TS-LOG-06 | 1. Enter valid email with wrong password<br>2. Repeat several times | Registered email + wrong password ×4 | Account is protected Account locked, "too many failed attempts. Please contact the administrator. | | Passed |
| TC-LOG-009 | TS-LOG-07 | 1. Open login page<br>2. Log in with valid credentials<br>3. Click "Sign out"<br>4. Click the browser Back button twice<br>5. Click "Login" | Registered test account; Chrome Guest mode (no saved passwords) | User stays logged out; the login form is empty and login is not possible without entering credentials | Intermittently ([X] of 5 attempts), email and password remain filled in the login form; clicking "Login" logs the user in without re-entering credentials | ❌ Fail – [SS-BUG-002](../bug-reports/SS-BUG-002-credentials-retained-after-logout.md) |
