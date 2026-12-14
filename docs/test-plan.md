# Test Plan — QA Manual Testing Portfolio

| Item | Detail |
|---|---|
| **Project** | Studi Kasus Manual Testing Web, API, dan Mobile App |
| **Context** | Final project Bootcamp QA Engineer Nusacodes |
| **Prepared by** | Ayu Andini |
| **Period** | Oktober – November 2026 (8 pertemuan) |
| **Version** | 1.0 |

---

## 1. Objective

Tujuan pengujian ini:

1. Menerapkan alur kerja QA manual, dari menyusun test case, mengeksekusi test, sampai mendokumentasikan bug.
2. Menguji tiga jenis platform (web, API, dan mobile app) dengan pendekatan positive dan negative case.
3. Memastikan fitur utama seperti login, kelola user, kelola karyawan, checkout, CRUD data, dan catatan berjalan sesuai harapan.
4. Menemukan bug yang tidak terlihat jika hanya mengikuti alur normal.

## 2. Test Items

| Application | Type | Platform | URL |
|---|---|---|---|
| OrangeHRM | Web HR (Human Resource Management) | Web — Google Chrome | https://opensource-demo.orangehrmlive.com |
| SauceDemo (Swag Labs) | Web e-commerce demo dari Sauce Labs | Web — Google Chrome | https://www.saucedemo.com |
| Fly Notes | Aplikasi catatan | Mobile — Android | — |
| JSONPlaceholder | Fake REST API (data JSON) | Postman | https://jsonplaceholder.typicode.com |

## 3. Scope

### In Scope

| Application | Features to be tested |
|---|---|
| OrangeHRM | **Login:** login valid, field kosong, kredensial salah, link Forgot Password<br>**Admin — User Management:** cari, tambah, ubah, hapus system user, validasi password dan username duplikat<br>**PIM — Employee:** tambah, cari, ubah, hapus karyawan, validasi nama kosong dan Employee Id tidak terdaftar |
| SauceDemo | Exploratory testing pada halaman Product List dan alur Checkout dengan akun `problem_user` |
| Fly Notes | Create, edit, search, dan delete note, termasuk validasi catatan kosong |
| JSONPlaceholder | Endpoint `/posts`: GET, POST, PUT, DELETE |

### Out of Scope

- Automation testing
- Performance, load, dan security testing
- Cross-browser testing (hanya Google Chrome)
- Testing di iOS
- Modul OrangeHRM lain (Leave, Time, Recruitment, dll.)
- Test case formal untuk SauceDemo (SauceDemo diuji dengan exploratory testing)
- Validasi data tersimpan di server JSONPlaceholder (API ini tidak benar-benar menyimpan perubahan data)

## 4. Test Approach

| Approach | Description |
|---|---|
| **Black-box manual testing** | Pengujian dilakukan dari sisi pengguna di lapisan antarmuka (UI), tanpa melihat kode. |
| **Positive & negative case** | Setiap fitur diuji dengan data yang valid (positive) dan data yang tidak valid atau kosong (negative). |
| **Exploratory testing** | Menjelajahi SauceDemo tanpa skrip untuk menemukan perilaku yang tidak sesuai. |
| **API testing** | Mengirim request ke endpoint REST lewat Postman, lalu mengecek status code dan isi response JSON. |
| **Bug reporting** | Setiap temuan dicatat dengan steps to reproduce, expected vs actual result, severity, priority, dan bukti screenshot. |

## 5. Test Environment

| Item | Detail |
|---|---|
| Browser | Google Chrome |
| Mobile | Perangkat Android dengan aplikasi Fly Notes terinstall |
| API client | Postman |
| Documentation | Google Sheets (test case, hasil eksekusi, bug report), GitHub |
| Test environment | Website dan API demo publik |

## 6. Test Data

| Application | Test Data |
|---|---|
| OrangeHRM | Akun demo `Admin` / `admin123`; data dummy seperti user `radhaQA`, `ayuQA`, dan karyawan `Ayu QA` |
| SauceDemo | Akun `problem_user` / `secret_sauce`; data checkout dummy (First Name, Last Name, Postal Code) |
| Fly Notes | Catatan dummy, misalnya judul "Belajar QA" |
| JSONPlaceholder | Resource `posts` dengan id 3; request body JSON dummy |

## 7. Entry Criteria

- Aplikasi yang diuji bisa diakses (website demo online, aplikasi Android terinstall).
- Akun dan test data sudah tersedia.
- Test case sudah disusun sebelum eksekusi.
- Tools (Chrome, Postman, Google Sheets) siap dipakai.

## 8. Exit Criteria

- Semua test case dalam scope sudah dieksekusi dan diberi status Passed atau Failed.
- Semua bug yang ditemukan sudah dilaporkan lengkap dengan bukti.
- Test summary report sudah dibuat.

## 9. Severity & Priority Definition

| Level | Severity (dampak ke sistem) | Priority (urgensi perbaikan) |
|---|---|---|
| **High** | Fitur utama tidak bisa dipakai dan tidak ada cara lain (contoh: checkout gagal) | Harus segera diperbaiki |
| **Medium** | Fitur tidak berjalan benar, tetapi user masih bisa menyelesaikan tujuan utamanya | Diperbaiki pada rilis berikutnya |
| **Low** | Masalah kecil yang tidak menghalangi fitur utama | Diperbaiki jika ada waktu |

## 10. Schedule

| Date | Activity |
|---|---|
| 19/10/2026 | Eksekusi test case OrangeHRM — Login |
| 22/10/2026 | Eksekusi test case OrangeHRM — Admin dan PIM |
| 07/11/2026 | Exploratory testing SauceDemo, test case Fly Notes, API testing JSONPlaceholder |
| November 2026 | Penyusunan bug report dan laporan akhir |

## 11. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Data di website demo OrangeHRM sering di-reset dan dipakai banyak orang | Memakai test data yang unik (misalnya `radhaQA`, `Ayu QA`) dan menyesuaikan data saat eksekusi |
| Tidak ada dokumen requirement (misalnya untuk Fly Notes) | Expected result ditentukan dari perilaku umum aplikasi sejenis, lalu dijelaskan di bug report |
| JSONPlaceholder tidak benar-benar menyimpan data | Validasi difokuskan pada status code dan isi response, bukan data yang tersimpan |
| Bug sulit dipahami developer | Menulis steps to reproduce yang detail dan melampirkan screenshot |

## 12. Deliverables

| Deliverable | Location |
|---|---|
| Test Plan | [`docs/test-plan.md`](test-plan.md) |
| Test Cases — OrangeHRM | [`web-orangehrm/test-cases.md`](../web-orangehrm/test-cases.md) |
| Test Cases — Fly Notes | [`mobile-flynotes/test-cases.md`](../mobile-flynotes/test-cases.md) |
| Test Cases — API | [`api-jsonplaceholder/test-cases.md`](../api-jsonplaceholder/test-cases.md) |
| Bug Reports | [`web-saucedemo/bug-reports/`](../web-saucedemo/bug-reports/), [`mobile-flynotes/bug-reports/`](../mobile-flynotes/bug-reports/) |
| Test Summary Report | [`docs/test-summary-report.md`](test-summary-report.md) |
