# Test Summary Report — QA Manual Testing Portfolio

| Item | Detail |
|---|---|
| **Project** | Studi Kasus Manual Testing Web, API, dan Mobile App |
| **Prepared by** | Ayu Andini |
| **Execution period** | 19/10/2026 – 07/11/2026 |
| **Reference** | [Test Plan](test-plan.md) |

---

## 1. Summary

Seluruh tahapan QA manual sudah dijalankan: menyusun test case, mengeksekusi test, menguji API, dan membuat bug report. Dari **22 test case UI**, **21 Passed** dan **1 Failed** (sekitar **95%**). Semua **4 request API** berjalan sesuai harapan. Total ditemukan **3 bug**.

## 2. Execution Metrics

| Application | Platform | Total | Passed | Failed | Pass Rate |
|---|---|:---:|:---:|:---:|:---:|
| OrangeHRM | Web | 17 | 17 | 0 | 100% |
| Fly Notes | Android | 5 | 4 | 1 | 80% |
| **Subtotal UI** | | **22** | **21** | **1** | **~95%** |
| JSONPlaceholder | API | 4 | 4 | 0 | 100% |
| **Total** | | **26** | **25** | **1** | **~96%** |

SauceDemo diuji dengan exploratory testing (tanpa test case formal), sehingga tidak masuk hitungan pass rate. Temuannya tercatat sebagai bug.

### Test Case by Type

| Application | Positive | Negative |
|---|:---:|:---:|
| OrangeHRM | 10 | 7 |
| Fly Notes | 4 | 1 |
| JSONPlaceholder | 4 | 0 |

## 3. Results per Application

### OrangeHRM (Web)

17 test case untuk fitur Login (5), Admin — User Management (6), dan PIM — Employee (6), **semuanya Passed**. Validasi seperti field wajib ("Required"), kredensial salah ("Invalid credentials"), password tidak cocok ("Passwords do not match"), dan username duplikat ("Already exists") berjalan sesuai harapan.
→ [Test cases](../web-orangehrm/test-cases.md)

### SauceDemo (Web)

Exploratory testing dengan akun `problem_user` menemukan **2 bug**:
- Fitur sorting produk tidak berfungsi.
- Saat checkout, mengetik di field Last Name justru mengubah isi field First Name, sehingga checkout tidak bisa dilanjutkan.
→ [Exploratory notes & bug reports](../web-saucedemo/README.md)

### Fly Notes (Android)

5 test case: **4 Passed, 1 Failed**. Catatan kosong ternyata tetap tersimpan dan muncul di daftar catatan, padahal seharusnya ditolak.
→ [Test cases](../mobile-flynotes/test-cases.md)

### JSONPlaceholder (API)

Request GET, POST, PUT, dan DELETE ke endpoint `/posts` diuji di Postman. Semua mengembalikan status code yang diharapkan (`200 OK` / `201 Created`) dengan response JSON yang sesuai.
→ [API test cases](../api-jsonplaceholder/test-cases.md)

## 4. Defect Summary

| Bug ID | Application | Title | Severity | Priority | Status |
|---|---|---|:---:|:---:|:---:|
| [BUG-001](../web-saucedemo/bug-reports/BUG-001-sorting-produk-tidak-berfungsi.md) | SauceDemo | Fitur sorting produk tidak berfungsi | Medium | Medium | Open |
| [BUG-002](../web-saucedemo/bug-reports/BUG-002-field-last-name-checkout.md) | SauceDemo | Field Last Name tidak bisa diisi saat checkout | High | High | Open |
| [BUG-003](../mobile-flynotes/bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md) | Fly Notes | Catatan kosong tetap tersimpan | Low | Low | Open |

### Distribution by Severity

| Severity | Count |
|---|:---:|
| High | 1 |
| Medium | 1 |
| Low | 1 |
| **Total** | **3** |

### Distribution by Detection Method

| Method | Bugs |
|---|:---:|
| Exploratory testing | 2 |
| Negative test case | 1 |

## 5. Observations

- **Negative case dan exploratory testing paling efektif menemukan bug.** Semua alur positif berjalan normal; ketiga bug justru muncul dari skenario yang tidak biasa.
- **JSONPlaceholder:** saat POST, response selalu memberi `id: 101` walaupun request body berisi `id: 3`. Artinya server menentukan id sendiri. API ini juga tidak benar-benar menyimpan perubahan, jadi pengecekan difokuskan pada status code dan isi response.

## 6. Challenges

- Memahami dan menerapkan format dokumen QA yang benar, seperti test case dan bug report, supaya langkahnya jelas dan bisa diulang orang lain.
- Data di website demo seperti OrangeHRM sering di-reset dan dipakai banyak orang, sehingga test data perlu disesuaikan saat eksekusi.
- Menentukan expected result untuk aplikasi yang tidak punya dokumen requirement, misalnya apakah catatan kosong di Fly Notes boleh tersimpan.
- Menulis langkah reproduksi bug secara detail dan menyiapkan bukti screenshot supaya bug mudah dipahami.

## 7. Conclusion

- Seluruh exit criteria di [Test Plan](test-plan.md) terpenuhi: semua test case dieksekusi, semua bug dilaporkan dengan bukti, dan laporan ini sudah dibuat.
- Fitur utama OrangeHRM dan API JSONPlaceholder berjalan sesuai harapan.
- SauceDemo memiliki 1 bug High yang menghalangi checkout, sehingga perlu diperbaiki lebih dulu.
- Dokumentasi yang jelas (steps, expected vs actual result, dan bukti) membuat temuan lebih mudah dipahami dan ditindaklanjuti developer.

## 8. Recommendations

1. Perbaiki BUG-002 (checkout) terlebih dahulu karena severity dan priority-nya High.
2. Tambahkan validasi di Fly Notes agar catatan tanpa judul dan isi tidak disimpan.
3. Untuk pengujian berikutnya: tambahkan test case formal untuk SauceDemo, uji di browser lain, tambahkan assertion otomatis di Postman, dan lanjutkan ke SQL (database testing) serta automation testing.
