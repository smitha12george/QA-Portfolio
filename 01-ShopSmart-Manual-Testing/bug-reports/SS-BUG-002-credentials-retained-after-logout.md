
# SS-BUG-002 – Login credentials remain in the login form after logout (browser Back)

| Field | Details |
|---|---|
| **Feature** | Login / Logout |
| **URL** | https://practicesoftwaretesting.com/auth/login |
| **Application** | Practice Software Testing – Toolshop, Sprint 5 |
| **Environment** | Windows 10 – Chrome 158.0.8127.108 (64-bit), Guest mode (no saved passwords) |
| **Test dates** | 21–22 Dec 2026 |
| **Severity** | Medium |
| **Priority** | High |
| **Status** | Open |
| **Reproducibility** | Intermittent – 1 of 3 attempts (21 Dec) and 2 of 5 attempts (22 Dec, on the 4th and 5th cycles) |

## Title
Email and password remain filled in the login form after logout when the browser Back button is used

## Preconditions
- A registered user account exists.
- Chrome is opened in a fresh Guest window, so no passwords are saved by the browser.
- No "Save password" prompt is accepted.

## Steps to Reproduce
1. Open https://practicesoftwaretesting.com/auth/login
2. Enter a valid email and password and click "Login"
3. Click "Sign out"
4. Click the browser Back button twice
5. Repeat steps 2–4 at least 4 times in the same browser session
6. Observe the login form after the 4th cycle, then click "Login"

## Actual Result
From the 4th login/logout cycle onwards, the login form is displayed with the email and password fields still filled in after logout. Clicking "Login" logs the user in again without re-entering the credentials.

## Expected Result
After logout, the login form should be empty, and the password should not be retained in the page.

## Impact
On a shared or public computer, another person could use the browser Back button after the user has logged out and log in to their account without knowing the password.

## Additional Information
- Browser autofill is ruled out: reproduced in a fresh Chrome Guest window, with no saved passwords and no "Save password" prompt.
- Reproduced after clearing temporary files and browser data.
- Pattern observed: the issue did not occur in the first 3 login/logout cycles, but occurred in every attempt from the 4th cycle onwards in the same browser session (22 Dec 2026: attempts 4 and 5 of 5).
- Earlier test series (21 Dec 2026): occurred in 1 of 3 attempts in Guest mode.
- Related test case: [TC-LOG-009](../test-cases/login-test-cases.md)

## Attachment
🎥 [Watch the video](./SS-BUG-002-video.mp4)
