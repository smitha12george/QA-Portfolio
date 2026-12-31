# ShopSmart – Search, Filter & Sorting Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test date:** 30 Dec 2026
**Precondition:** Toolshop home page is open.

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-SRCH-001 | TS-SRCH-01 | 1. Type the full product name in the search field<br>2. Click Search | "Thor Hammer" | The product "Thor Hammer" is shown in the results | "Searched for: Thor Hammer" and "1 product found for 'Thor Hammer'" are shown; the product is displayed | ✅ Pass |
| TC-SRCH-002 | TS-SRCH-02 | 1. Type part of a product name in the search field<br>2. Click Search<br>3. Check the name of every product shown | "Hammer" | Every product whose name contains "Hammer" is shown, and no others | "6 products found for 'Hammer'" is shown; all 6 names contain "Hammer", but Sledgehammer is missing | ❌ Fail – [SS-BUG-003](../bug-reports/SS-BUG-003-search-missing-product.md) |
| TC-SRCH-003 | TS-SRCH-03 | 1. Type a word that matches no product<br>2. Click Search | "xyz123" | No products are shown and the user is told that nothing was found | "0 products found for 'xyz123'" and "There are no products found." are shown | ✅ Pass |
| TC-SRCH-004 | TS-SRCH-04 | 1. Search for "xyz123"<br>2. Clear the search field<br>3. Click Search | Search field: (empty) | No rule defined; record the behaviour | "Searched for: xyz123" and 0 products remain on the page; no message shown | ⚠️ Pass with observation – see [OBS-005](../observations.md) |
| TC-SRCH-005 | TS-SRCH-01 | 1. Search for the word in small letters<br>2. Note the results<br>3. Search for the same word in CAPITALS<br>4. Compare the results | "THOR HAMMER" and "thor hammer" | Both searches show the same products | Both searches show the same products | ✅ Pass |
