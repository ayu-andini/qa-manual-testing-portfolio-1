# QA Manual Testing Portfolio

![Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Web](https://img.shields.io/badge/Platform-Web-informational)
![API](https://img.shields.io/badge/Platform-API-informational)
![Mobile](https://img.shields.io/badge/Platform-Android-informational)
![Tools](https://img.shields.io/badge/Tools-Postman%20%7C%20Google%20Sheets-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

Manual testing case study for **web, API, and mobile apps**, created as the final project of the **Nusacodes QA Engineer Bootcamp** (October–November 2026) by **Ayu Andini**.

This project covers the full manual QA workflow: test planning, test case design (positive and negative cases), test execution, API testing with Postman, exploratory testing, and bug reporting.

> 🇮🇩 **Ringkasan dalam Bahasa Indonesia ada di [bagian bawah](#-ringkasan-bahasa-indonesia).**

---

## Applications Under Test

| Application | Type | Platform | Scope |
|---|---|---|---|
| [OrangeHRM](https://opensource-demo.orangehrmlive.com) | HR web app | Web (Google Chrome) | Login, Admin (User Management), PIM (Employee) |
| [SauceDemo / Swag Labs](https://www.saucedemo.com) | E-commerce web app | Web (Google Chrome) | Exploratory testing: product list, checkout |
| Fly Notes | Notes app | Android | Create, edit, search, delete note |
| [JSONPlaceholder](https://jsonplaceholder.typicode.com) | Fake REST API | Postman | `/posts`: GET, POST, PUT, DELETE |

## Test Coverage

| Application | Module | Test Cases | Passed | Failed | Bugs Found |
|---|---|:---:|:---:|:---:|:---:|
| OrangeHRM | Login | 5 | 5 | 0 | 0 |
| OrangeHRM | Admin — User Management | 6 | 6 | 0 | 0 |
| OrangeHRM | PIM — Employee | 6 | 6 | 0 | 0 |
| Fly Notes | Notes (CRUD + search) | 5 | 4 | 1 | 1 |
| JSONPlaceholder | Posts API (CRUD) | 4 | 4 | 0 | 0 |
| SauceDemo | Exploratory (Product List, Checkout) | — | — | — | 2 |
| **Total** | | **26** | **25** | **1** | **3** |

## Results at a Glance

- **22 UI test cases** executed (17 web + 5 mobile): **21 passed (~95%)**, 1 failed
- **4 API requests** tested in Postman: all returned the expected status code and response
- **3 bugs reported**: 2 in SauceDemo (found by exploratory testing), 1 in Fly Notes (found by a negative test case)

## Bugs Found

| Bug ID | Application | Title | Severity | Priority | Status |
|---|---|---|:---:|:---:|:---:|
| [BUG-001](web-saucedemo/bug-reports/BUG-001-sorting-produk-tidak-berfungsi.md) | SauceDemo | Product sorting does not work | Medium | Medium | Open |
| [BUG-002](web-saucedemo/bug-reports/BUG-002-field-last-name-checkout.md) | SauceDemo | Last Name field cannot be filled at checkout | High | High | Open |
| [BUG-003](mobile-flynotes/bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md) | Fly Notes | Empty note is still saved | Low | Low | Open |

## Repository Structure

```
qa-manual-testing-portfolio-1/
├── README.md
├── docs/
│   ├── test-plan.md               # scope, environment, approach, entry/exit criteria, risks
│   └── test-summary-report.md     # execution results, metrics, findings, conclusion
├── web-orangehrm/
│   ├── README.md
│   ├── test-cases.md              # 17 test cases (Login, Admin, PIM)
│   └── test-cases.csv
├── web-saucedemo/
│   ├── README.md                  # exploratory testing notes
│   └── bug-reports/               # BUG-001, BUG-002
├── mobile-flynotes/
│   ├── README.md
│   ├── test-cases.md              # 5 test cases
│   ├── test-cases.csv
│   └── bug-reports/               # BUG-003
├── api-jsonplaceholder/
│   ├── README.md
│   ├── test-cases.md              # 4 API test cases (GET, POST, PUT, DELETE)
│   └── jsonplaceholder.postman_collection.json
└── evidence/                      # screenshots for bugs and API results
```

| Folder | What's inside |
|---|---|
| [`docs/`](docs/) | [Test Plan](docs/test-plan.md) and [Test Summary Report](docs/test-summary-report.md) |
| [`web-orangehrm/`](web-orangehrm/) | Test cases for Login, Admin, and PIM |
| [`web-saucedemo/`](web-saucedemo/) | Exploratory testing notes and 2 bug reports |
| [`mobile-flynotes/`](mobile-flynotes/) | Mobile test cases and 1 bug report |
| [`api-jsonplaceholder/`](api-jsonplaceholder/) | API test cases and a Postman collection you can import |
| [`evidence/`](evidence/) | Screenshots used as evidence |

**Suggested reading order:** Test Plan → Test Cases → Bug Reports → Test Summary Report

## Test Approach

- **Black-box manual testing** on the user interface (web and mobile)
- **Positive and negative test cases** for every main feature
- **Exploratory testing** on SauceDemo using the `problem_user` account
- **API testing** with Postman, checking status codes and JSON responses for CRUD operations
- **Bug reporting** with steps to reproduce, expected vs actual result, severity, priority, and screenshot evidence

## Tools

| Tool | Used for |
|---|---|
| Google Chrome | Running web test cases |
| Android device | Running mobile test cases |
| Postman | Sending API requests and checking responses |
| Google Sheets | Writing test cases, execution results, and bug reports |
| GitHub | Documentation and version control |

## Lessons Learned

- Writing test cases and bug reports in a clear format makes every step repeatable by other people.
- Shared demo sites (like OrangeHRM) are reset often and used by many testers, so test data must be unique and adjusted during execution.
- When there is no requirement document, the expected result must be decided carefully and explained in the report.
- Negative cases and exploratory testing find bugs that are not visible when following the normal flow.

## Next Steps

- SQL for database testing
- Test automation (UI and API)

## Acknowledgements

- **Nusacodes**, QA Engineer Bootcamp
- **Abdul Aziz**, bootcamp mentor
- Fellow participants of the QA Engineer Bootcamp

## Contact

**Ayu Andini**, Junior QA Engineer
- LinkedIn: https://www.linkedin.com/in/ayu-andinii 
- Email: ayuandi517@gmail.com

---

## 🇮🇩 Ringkasan (Bahasa Indonesia)

Repository ini berisi studi kasus manual testing yang saya kerjakan sebagai tugas akhir **Bootcamp QA Engineer Nusacodes** (Oktober–November 2026). Materi bootcamp saya terapkan langsung pada empat aplikasi publik yang disediakan untuk latihan testing: **OrangeHRM** (web HR), **SauceDemo** (web e-commerce), **JSONPlaceholder** (REST API), dan **Fly Notes** (aplikasi catatan Android).

**Yang saya kerjakan:**
- Menyusun dan mengeksekusi **22 test case** (17 web, 5 mobile) dengan positive dan negative case
- Menguji **4 endpoint API** (GET, POST, PUT, DELETE) di Postman
- Melakukan **exploratory testing** di SauceDemo
- Menulis **3 bug report** lengkap dengan severity, priority, dan bukti screenshot

**Hasil:** 21 dari 22 test case Passed (sekitar 95%), semua request API sesuai harapan, dan ditemukan 3 bug (2 di SauceDemo, 1 di Fly Notes).

Isi test case dan bug report ditulis dalam Bahasa Indonesia. Mulai dari [Test Plan](docs/test-plan.md), lalu lihat test case dan bug report di folder masing-masing aplikasi, dan terakhir [Test Summary Report](docs/test-summary-report.md).
