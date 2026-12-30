# ShopSmart – Login Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test date:** 19 to 30  Dec 2026
**Precondition:** A registered test account exists.

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-LOG-001 | TS-LOG-01 | 1. Open login page<br>2. Enter valid email and password<br>3. Click Login | Registered test account | User is logged in and redirected to the account page | User is logged in and redirected to the account page | ✅ Pass |
| TC-LOG-002 | TS-LOG-02 | 1. Open login page<br>2. Enter valid email and wrong password<br>3. Click Login | Registered email + wrong password | Login fails and an error message is shown | Login fails; "Invalid email or password" is shown | ✅ Pass |
| TC-LOG-003 | TS-LOG-02 | 1. Open login page<br>2. Enter unregistered email and any password<br>3. Click Login | Unregistered email + any password | Login fails and an error message is shown | "Invalid email or password" is shown | ✅ Pass |
| TC-LOG-004 | TS-LOG-03 | 1. Open login page<br>2. Leave both fields empty<br>3. Click Login | (empty) | Required-field messages are shown for both fields | "Email is required" and "Password is required" are shown | ✅ Pass |
| TC-LOG-005 | TS-LOG-03 | 1. Open login page<br>2. Enter email only, leave password empty<br>3. Click Login | Email only | Required-field message is shown for password | "Password is required" is shown | ✅ Pass |
| TC-LOG-006 | TS-LOG-04 | 1. Open login page<br>2. Enter an invalid email format<br>3. Click Login | testmail.com | Email format message is shown | "Email format is invalid" is shown | ✅ Pass |
| TC-LOG-007 | TS-LOG-05 | 1. Open login page<br>2. Type a password | Any password | Password characters are masked | Password characters are masked (dots) | ✅ Pass |
| TC-LOG-008 | TS-LOG-06 | 1. Open login page<br>2. Enter valid email with wrong password<br>3. Click Login<br>4. Repeat until 4 attempts are made | Registered email + wrong password ×4 | Account is protected after repeated failed attempts | "Account locked, too many failed attempts. Please contact the administrator." is shown on the 4th attempt | ✅ Pass |
| TC-LOG-009 | TS-LOG-07 | 1. Open login page<br>2. Log in with valid credentials<br>3. Click "Sign out"<br>4. Click the browser Back button twice<br>5. Check the login form, then click "Login"<br>6. Repeat steps 2–5 for 5 cycles in the same browser session | Registered test account; Chrome Guest mode (no saved passwords) | User stays logged out; the login form is empty and login is not possible without entering credentials | Intermittent (2 of 5 attempts, from the 4th cycle): email and password remain filled in the login form; clicking "Login" logs the user in without re-entering credentials | ❌ Fail – [SS-BUG-002](../bug-reports/SS-BUG-002-credentials-retained-after-logout.md) |
| TC-LOG-010 | TS-LOG-06 | 1. Open login page<br>2. Enter unregistered email and any password<br>3. Click Login<br>4. Repeat until 10 attempts are made | Unregistered email + any password ×10 | Login fails and an error message is shown each time | "Invalid email or password" is shown each time; no lock message appears, unlike for a registered email | ⚠️ Pass with observation – see [OBS-004](../observations.md) |
