# 01 – ShopSmart: E-commerce Manual Testing Project

## 📌 Project Overview
Manual and exploratory testing of a demo e-commerce web application, covering key customer journeys such as registration, login, product search, cart and checkout.
This project demonstrates test planning, test design techniques, bug reporting and evidence collection.

## 🖥️ Application Under Test
| Item | Details |
|---|---|
| **Application** | Practice Software Testing – "Toolshop", Sprint 5 (demo online shop built for testing practice) |
| **URL** | https://practicesoftwaretesting.com |
| **Type** | Web application (e-commerce) |
| **Test environment** | Windows 10 – Chrome 158.0.8127.108 (64-bit) |

## 🎯 Scope
**In scope:** Registration & Login (completed) · Product search, filters and sorting (completed) · Product detail page · Cart · Checkout · My Account
**Out of scope:** Performance/load testing · Security/penetration testing · Mobile app testing

## 🧪 Testing Techniques Used
- Exploratory testing
- Boundary value analysis (age rule, name length)
- Equivalence partitioning (valid/invalid inputs and formats)
- Negative testing (empty fields, invalid data, repeated failed logins)

## 📂 Project Deliverables
| Deliverable | Status |
|---|---|
| [Test plan](./test-plan.md) | ✅ Done |
| [Test scenarios](./test-scenarios.md) | ✅ Registration, Login & Search done |
| [Registration test cases](./test-cases/registration-test-cases.md) | ✅ 15 executed |
| [Login test cases](./test-cases/login-test-cases.md) | ✅ 10 executed |
| [Search, filter & sorting test cases](./test-cases/search-test-cases.md) | ✅ 11 executed |
| [Bug reports](./bug-reports) | ✅ 3 bugs reported |
| [Observations](./observations.md) | ✅ 7 observations |
| Test summary report | 🚧 Not started |

## 🐞 Bugs Found
| ID | Title | Feature | Severity | Status |
|---|---|---|---|---|
| [SS-BUG-001](./bug-reports/SS-BUG-001-age-validation-boundary.md) | Registration rejected on the user's 18th birthday | Registration | Medium | Open |
| [SS-BUG-002](./bug-reports/SS-BUG-002-credentials-retained-after-logout.md) | Credentials remain in the login form after logout (browser Back) | Login / Logout | Medium | Open |
| [SS-BUG-003](./bug-reports/SS-BUG-003-search-missing-product.md) | Search for "Hammer" does not show Sledgehammer | Search | Medium | Open |

## 📊 Test Summary (so far)
| Feature | Executed | ✅ Pass | ⚠️ Pass with observation | ❌ Fail |
|---|---|---|---|---|
| Registration | 15 | 12 | 2 | 1 |
| Login | 10 | 8 | 1 | 1 |
| Search, filters & sorting | 11 | 7 | 3 | 1 |
| **Total** | **36** | **27** | **6** | **3** |
---
*All testing was performed by me on a public demo application created for testing practice.*
