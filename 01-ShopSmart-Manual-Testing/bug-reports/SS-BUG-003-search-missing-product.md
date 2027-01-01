# SS-BUG-003 – Search for "Hammer" does not show Sledgehammer

| Field | Details |
|---|---|
| **Feature** | Search |
| **URL** | https://practicesoftwaretesting.com |
| **Environment** | Windows 10 – Chrome 158.0.8127.108 (64-bit) |
| **Test date** | 31 Dec 2026 |
| **Severity** |Medium |
| **Priority** | Medium |
| **Status** | Open |
| **Reproducibility** | 2 of 2 attempts |

## Title
Search for "Hammer" does not show "Sledgehammer", although shorter search terms such as "Ham" find it

## Preconditions
Toolshop home page is open, with no filters selected.

## Steps to Reproduce
1. Open https://practicesoftwaretesting.com
2. Type "Ham" in the search field and click "Search"
3. Note that Sledgehammer is one of the products shown
4. Return to the home page, type "Hammer" and click "Search"
5. Check whether Sledgehammer is shown

## Actual Result
"6 products found for 'Hammer'" is shown, and Sledgehammer is missing.

## Expected Result
Sledgehammer is included, as its name contains "hammer" and the search is not case-sensitive.

## Test Results

| Search term | Products found | Sledgehammer shown? |
|---|---|---|
| Sledgehammer | 1 | Yes |
| Sledge | 1 | Yes |
| Ham | 7 | Yes |
| Hamm | 6 | No |
| Hamme | 6 | No |
| Hammer | 6 | No |

## Impact
Customers searching for "Hammer" do not see every matching product, which could lead to lost sales.

## Additional Information
- The Hammer category filter shows 7 products, including Sledgehammer.
- No written requirement for search matching is available; the intended rule should be confirmed with the product team.
- Related test case: [TC-SRCH-002](../test-cases/search-test-cases.md)
- Inconsistent results: searching "Hammer" shows 6 products, but ticking the category filter for hammers on the same results page increases this to 7, including Sledgehammer. A filter should never add results.
- API check (Postman, 1 Jan 2027): GET /products/search?q=hammer also returns 6 products without Sledgehammer, which suggests the problem is in the backend search, not the website.

## Attachments
- [Search result](./SS-BUG-003-search.mp4)
- [Hammer category](./SS-BUG-003-category.mp4)

