# SauceDemo — Exploratory Testing

| Item | Detail |
|---|---|
| **Application** | [SauceDemo / Swag Labs](https://www.saucedemo.com) (web e-commerce demo dari Sauce Labs) |
| **Platform** | Web — Google Chrome |
| **Method** | Exploratory testing (manual) |
| **Account** | `problem_user` / `secret_sauce` |
| **Test Date** | 07/11/2026 |
| **QA** | Ayu Andini |

## Session Charter

Menjelajahi halaman **Product List** dan alur **Checkout** dengan akun `problem_user` untuk menemukan perilaku yang tidak sesuai harapan.

## Areas Explored

| Area | What was checked | Result |
|---|---|---|
| Product List | Mengurutkan produk dengan dropdown sort | 🐞 Bug ditemukan |
| Cart | Menambahkan produk ke keranjang dan membuka keranjang | Berjalan normal |
| Checkout — Your Information | Mengisi First Name, Last Name, dan Postal Code, lalu klik Continue | 🐞 Bug ditemukan |

## Bugs Found

| Bug ID | Feature | Title | Severity | Priority | Status |
|---|---|---|:---:|:---:|:---:|
| [BUG-001](bug-reports/BUG-001-sorting-produk-tidak-berfungsi.md) | Product List | Fitur sorting produk tidak berfungsi | Medium | Medium | Open |
| [BUG-002](bug-reports/BUG-002-field-last-name-checkout.md) | Checkout | Field Last Name tidak bisa diisi saat checkout | High | High | Open |

## Notes

- SauceDemo menyediakan beberapa akun bawaan. Akun `problem_user` memang dirancang memiliki bug, sehingga cocok untuk latihan menemukan dan melaporkan bug.
- BUG-002 menghalangi user menyelesaikan pembelian, sehingga diberi severity dan priority **High**.
