# ShopSmart – Test Plan
| Item | Details |
|---|---|
| **Project** | ShopSmart – E-commerce Manual Testing |
| **Application under test** | Practice Software Testing – Toolshop (https://practicesoftwaretesting.com) |
| **Prepared by** | Smitha George |
| **Version / Date** | 1.0 –18/12/2026|

## 1. Objectives
- Verify that the main customer journeys of the web shop work as expected.
- Identify, document and report defects with clear, reproducible bug reports.
- Apply test design techniques (boundary value analysis, equivalence partitioning) to find edge-case defects.

## 2. Scope
### In scope
- Registration & Login
- Product search, filters and sorting
- Product detail page
- Cart
- Checkout
- My Account

### Out of scope
- Performance / load testing
- Security / penetration testing
- Mobile app testing
- Automated testing (planned for a later phase)

## 3. Test Approach
- **Test types:** functional testing, exploratory testing, negative testing, UI/usability observations
- **Test design techniques:** boundary value analysis, equivalence partitioning, error guessing
- **Method:** test scenarios → detailed test cases → execution → bug reporting → summary report

## 4. Test Environment
| Item | Details |
|---|---|
| **OS** | Windows 10 |
| **Browser** | Chrome 158.0.8127.108 (64-bit) |
| **Test data** | Test accounts created during testing; no real personal or payment data |
| **Tools** | Jira (bug tracking), Postman (API testing), GitHub (documentation), screen recorder (evidence) |

## 5. Entry Criteria
- The application is accessible and stable enough for testing.
- Scope and features to be tested are defined.
- Test environment (OS, browser, tools) is ready.
- Test scenarios and test cases are prepared.

## 6. Exit Criteria
- All planned test cases have been executed.
- All found defects are reported with evidence.
- No open Critical defects in the in-scope features .
- Test summary report is completed.

## 7. Schedule
| Activity | Planned dates |

| Activity | Dates | Status |
|---|---|---|
| Exploration & test planning | Nov – 18 Dec 2026 | Done |
| Registration & Login: test design and execution | 14 – 30 Dec 2026 | Done |
| Search, Product page, Cart, Checkout, My Account | From 30 Dec 2026 | In progress |
| API testing (Postman) | After manual testing | Planned |
| Test summary report | After all test execution | Planned |

## 8. Deliverables
- Test plan (this document)
- Test scenarios & test cases
- Bug reports with evidence (screenshots / videos)
- Test summary report

## 9. Risks & Mitigation
| Risk | Impact | Mitigation |
|---|---|---|
| Demo site is down or changed | Testing delayed | Retest later; record the date/version tested |
| Demo data is reset regularly | Test accounts/orders disappear | Recreate test data as needed; record test dates |
| Date-dependent behaviour (e.g. age rules) | Results vary by test date | Record the test date and use relative dates in steps |
| Single tester, limited time | Reduced coverage | Prioritise high-risk features (Registration, Cart, Checkout) |

## 10. Defect Management
- Bugs are documented in the `bug-reports` folder (and tracked in Jira).
- Each bug includes: ID, title, environment, steps, actual and expected results, severity, priority and evidence.
- **Severity levels:** Critical, High, Medium, Low
