# ShopSmart – Observations & Usability Suggestions

Observations are not confirmed functional defects, but points that could improve consistency, usability or security.

| ID | Feature | Observation | Suggestion | Priority |
|---|---|---|---|---|
| OBS-001 | Registration | Validation timing is inconsistent: the Date of Birth format message appears immediately, while "First name is required" and "Customer must be 18 years old." appear only after clicking "Register". | Use one consistent validation approach (e.g. show all field errors as soon as the user leaves the field). | Low |
| OBS-002 | Registration | Error message style is inconsistent: "First name is required" (no full stop) vs "Date of Birth is required." (full stop, capital "B") vs "The first name field must not be greater than 40 characters." (lowercase "first name", different wording). | Use the same capitalisation, wording and punctuation for all error messages. | Low |
| OBS-003 | Registration | The First name field accepts numbers only (e.g. "12345") and special characters only (e.g. "@#$%"). | Consider validating name fields to allow letters and common name characters only (spaces, hyphens, apostrophes). Confirm the intended rule with the product team. | Low |
| OBS-004 | Login (Security) | After repeated failed logins, a registered email shows "Account locked, too many failed attempts. Please contact the administrator." on the 4th attempt, while an unregistered email never shows a lock message. This reveals which emails are registered (account enumeration), even though the normal error message ("Invalid email or password") is generic. | Show the same response for registered and unregistered emails after repeated failed attempts (e.g. a generic message for both). | Medium |
| OBS-005 | Search | Clicking "Search" with an empty field gives no feedback. After a search for "xyz123" (0 results), clearing the field and clicking "Search" again keeps the old "Searched for: xyz123" result on the page. On the home page, nothing happens and no message is shown. | Show all products again, or display a message such as "Please enter a search term". Confirm the intended behaviour with the product team. | Low |
