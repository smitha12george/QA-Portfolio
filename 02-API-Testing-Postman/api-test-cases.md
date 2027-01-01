# ShopSmart – API Test Cases

**Tool:** Postman
**Base URL:** https://api.practicesoftwaretesting.com
**Test dates:** 31 Dec 2026 – 1 Jan 2027

| TC ID | Method | Endpoint | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-API-001 | GET | /products | None | 200 OK and a list of products | 200 OK; total 50 products | ✅ Pass |
| TC-API-002 | GET | /products/search | q=ham | 200 OK; results include Sledgehammer | 200 OK; 7 products, including Sledgehammer | ✅ Pass |
| TC-API-003 | GET | /products/search | q=hammer | 200 OK; results include Sledgehammer | 200 OK; 6 products, Sledgehammer is missing | ❌ Fail – [SS-BUG-003](../01-ShopSmart-Manual-Testing/bug-reports/SS-BUG-003-search-missing-product.md) |
| TC-API-004 | GET | /products/{id} | id of Combination Pliers | 200 OK with the correct product name and price | 200 OK; "Combination Pliers", 14.15 | ✅ Pass |
| TC-API-005 | GET | /products/{id} | invalid123 | 404 Not Found with "Requested item not found" | 404 with "Requested item not found" on the repeat test. The first attempt returned 500 with an empty body (seen once) | ✅ Pass |
| TC-API-006 | POST | /users/login | Unregistered email + wrong password | 401 and a general error message | 401; "error": "Unauthorized" | ✅ Pass |
