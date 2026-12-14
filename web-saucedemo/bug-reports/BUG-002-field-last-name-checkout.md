# BUG-002 — Field Last Name tidak bisa diisi saat checkout

| Field | Detail |
|---|---|
| **Bug ID** | BUG-002 |
| **Application** | SauceDemo (Swag Labs) |
| **Feature** | Checkout |
| **Severity** | High |
| **Priority** | High |
| **Status** | Open |
| **Found by** | Exploratory testing |
| **Environment** | Web — Google Chrome, https://www.saucedemo.com (demo) |
| **Reported by** | Ayu Andini |
| **Date** | 07/11/2026 |

## Test Data

- Username : problem_user
- Password : secret_sauce
- First Name : Ayu
- Last Name : Andini
- Postal Code : 12345

## Steps to Reproduce

1. Buka https://www.saucedemo.com/
2. Login dengan username problem_user
3. Klik "Add to cart" pada Sauce Labs Backpack
4. Klik ikon keranjang
5. Klik tombol Checkout
6. Isi First Name, Last Name, dan Postal Code
7. Klik tombol Continue

## Expected Result

Semua field terisi sesuai input dan user diarahkan ke halaman Checkout: Overview

## Actual Result

Saat mengetik di field Last Name, teks justru mengubah isi field First Name dan field Last Name tetap kosong. Muncul pesan "Error: Last Name is required" sehingga user tidak bisa melanjutkan checkout

## Evidence

![BUG-002 evidence](../../evidence/saucedemo/BUG-002-field-last-name-checkout.png)

*Di halaman **Checkout: Your Information**, field First Name berisi "A" sedangkan field Last Name tetap kosong.*

## Notes

- Bug ini muncul saat login dengan `problem_user`.
- Severity **High**: user tidak bisa menyelesaikan checkout, sehingga alur utama pembelian terhenti.
