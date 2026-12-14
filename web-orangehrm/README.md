# OrangeHRM — Web Manual Testing

| Item | Detail |
|---|---|
| **Application** | [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login) (web HR) |
| **Platform** | Web — Google Chrome |
| **Features** | Login, Admin (User Management), PIM (Employee) |
| **Method** | Manual, black-box, positive & negative case |
| **Test Date** | 19/10/2026 – 22/10/2026 |
| **QA** | Ayu Andini |

## Coverage

| Feature | Test Cases | Positive | Negative | Passed | Failed |
|---|:---:|:---:|:---:|:---:|:---:|
| Login | 5 | 2 | 3 | 5 | 0 |
| Admin — User Management | 6 | 4 | 2 | 6 | 0 |
| PIM — Employee | 6 | 4 | 2 | 6 | 0 |
| **Total** | **17** | **10** | **7** | **17** | **0** |

## What Was Tested

- **Login:** login valid, username dan password kosong, kredensial salah, password kosong, dan link "Forgot your password?"
- **Admin — User Management:** cari user, tambah user baru, ubah username dan status, hapus user, serta validasi password tidak cocok dan username yang sudah terdaftar
- **PIM — Employee:** tambah karyawan, validasi nama kosong, cari karyawan berdasarkan nama, cari Employee Id yang tidak terdaftar, ubah data pribadi, dan hapus karyawan

## Result

Semua 17 test case **Passed**. Tidak ditemukan bug pada fitur yang diuji.

## Files

- 📄 [Test cases (detail)](test-cases.md)
- 📊 [Test cases (CSV)](test-cases.csv)

> **Catatan:** Data di OrangeHRM demo sering di-reset dan dipakai banyak orang, jadi test data dibuat unik (misalnya `radhaQA` dan `Ayu QA`) dan disesuaikan saat eksekusi.
