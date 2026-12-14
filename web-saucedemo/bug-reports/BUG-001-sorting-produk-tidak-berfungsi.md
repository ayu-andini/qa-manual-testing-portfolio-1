# BUG-001 — Fitur sorting produk tidak berfungsi

| Field | Detail |
|---|---|
| **Bug ID** | BUG-001 |
| **Application** | SauceDemo (Swag Labs) |
| **Feature** | Product List |
| **Severity** | Medium |
| **Priority** | Medium |
| **Status** | Open |
| **Found by** | Exploratory testing |
| **Environment** | Web — Google Chrome, https://www.saucedemo.com (demo) |
| **Reported by** | Ayu Andini |
| **Date** | 07/11/2026 |

## Test Data

- Username : problem_user
- Password : secret_sauce

## Steps to Reproduce

1. Buka https://www.saucedemo.com/
2. Login dengan username problem_user
3. Klik dropdown sort di kanan atas
4. Pilih "Price (low to high)"

## Expected Result

Produk terurut dari harga termurah ke termahal

## Actual Result

Urutan produk tidak berubah setelah memilih opsi sort

## Evidence

![BUG-001 evidence](../../evidence/saucedemo/BUG-001-sorting-tidak-berfungsi.png)

*Opsi **Price (low to high)** sudah dipilih, tetapi Sauce Labs Backpack ($29.99) tetap tampil di atas Sauce Labs Bike Light ($9.99).*

## Notes

- Bug ini muncul saat login dengan `problem_user`.
- Severity **Medium**: fitur pendukung tidak berjalan, tetapi user masih bisa mencari dan membeli produk.
