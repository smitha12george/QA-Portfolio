# ShopSmart – Search, Filter & Sorting Test Cases

**Environment:** Windows 10 – Chrome 158.0.8127.108 (64-bit)
**Test dates:** 30–31 Dec 2026
**Precondition:** Toolshop home page is open, with no search or filter active.

| TC ID | Scenario | Test Steps | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-SRCH-001 | TS-SRCH-01 | 1. Type the full product name in the search field<br>2. Click Search | "Thor Hammer" | The product "Thor Hammer" is shown in the results | "Searched for: Thor Hammer" and "1 product found for 'Thor Hammer'" are shown; the product is displayed | ✅ Pass |
| TC-SRCH-002 | TS-SRCH-02 | 1. Type part of a product name in the search field<br>2. Click Search<br>3. Check the name of every product shown | "Hammer" | Every product whose name contains "Hammer" is shown, and no others | "6 products found for 'Hammer'" is shown; all 6 names contain "Hammer", but Sledgehammer is missing | ❌ Fail – [SS-BUG-003](../bug-reports/SS-BUG-003-search-missing-product.md) |
| TC-SRCH-003 | TS-SRCH-03 | 1. Type a word that matches no product<br>2. Click Search | "xyz123" | No products are shown and the user is told that nothing was found | "0 products found for 'xyz123'" and "There are no products found." are shown | ✅ Pass |
| TC-SRCH-004 | TS-SRCH-04 | 1. Search for "xyz123"<br>2. Make sure the search field is empty<br>3. Click Search | Search field: (empty) | No rule defined; record the behaviour | "Searched for: xyz123" and 0 products remain on the page; no message shown | ⚠️ Pass with observation – see [OBS-005](../observations.md) |
| TC-SRCH-005 | TS-SRCH-01 | 1. Search for the word in small letters<br>2. Note the results<br>3. Search for the same word in CAPITALS<br>4. Compare the results | "thor hammer" and "THOR HAMMER" | Both searches show the same products | Both searches show the same products | ✅ Pass |
| TC-SRCH-006 | TS-SRCH-05 | 1. Tick "Hand Tools"<br>2. Untick all subcategories except "Hammer"<br>3. Check every product shown | Hand Tools > Hammer | Only products from the Hammer category are shown | 7 products are shown, all hammers; "Hand Tools" still appears fully ticked | ⚠️ Pass with observation – see [OBS-006](../observations.md) |
| TC-SRCH-007 | TS-SRCH-05 | 1. Tick "Hammer"<br>2. Tick "Drill"<br>3. Check every product shown | Hammer + Drill | Products from both categories are shown, and no others | 10 products are shown, all hammers or drills | ✅ Pass |
| TC-SRCH-008 | TS-SRCH-06 | 1. Choose price, low to high in the Sort list<br>2. Check the prices on every page | Sort: price low to high | Prices never go down from one product to the next | Prices are in order on all pages | ✅ Pass |
| TC-SRCH-009 | TS-SRCH-07 | 1. Tick "Hammer"<br>2. Sort by price, low to high, and check the prices<br>3. Sort by price, high to low, and check the prices | Filter: Hammer; sort: price, both directions | Only hammers are shown, in the correct price order both ways | 7 hammers are shown, in the correct price order both ways | ✅ Pass |
| TC-SRCH-010 | TS-SRCH-08 | 1. Search for "drill"<br>2. On the results page, tick "Hand Tools"<br>3. Check the results | Search: "drill"; filter: Hand Tools | No products are shown, as Hand Tools contains no drills | "0 products found for 'drill'" and "There are no products found." are shown | ✅ Pass |
| TC-SRCH-011| TS-SRCH-08 | 1. Search for "cabinet"<br>2. On the results page, tick "Hand Tools"<br>3. Check the results and message | Search: "cabinet"; filter: Hand Tools /Hammer| No products are shown, as no cabinets are in Hand Tools/Hammer | 2 products are found before filtering and none after; the page does not say the filter is the reason | ⚠️ Pass with observation – see [OBS-007](../observations.md) |
