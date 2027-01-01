# 02 – API Testing with Postman

API tests for the Toolshop demo shop (https://api.practicesoftwaretesting.com), covering products, search and login.

## Files
| File | What it shows |
|---|---|
| [API test cases](./api-test-cases.md) | 6 test cases with expected and actual results |
| [Postman collection](./ShopSmart%20%E2%80%93%20API%20Testing.postman_collection.json) | 6 requests with 12 automatic checks |
| [Run results](./collection-run-results.JPG) | Screenshot of the full run |

## Results (1 Jan 2027)
| | Total | ✅ Passed | ❌ Failed |
|---|---|---|---|
| Test cases | 6 | 5 | 1 |
| Automatic checks | 12 | 11 | 1 |

The failed check is a real defect: searching "hammer" does not return Sledgehammer. See [SS-BUG-003](../01-ShopSmart-Manual-Testing/bug-reports/SS-BUG-003-search-missing-product.md).

## What I practised
- GET and POST requests
- Status codes: 200, 401, 404
- Positive and negative tests
- Basic test scripts
- Passing a product id from one request to the next

## How to run it
1. Import the collection into Postman.
2. Run the whole collection, with "Retrieve All Products" first.
