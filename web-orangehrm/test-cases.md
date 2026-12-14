# OrangeHRM — Test Cases

**Application:** [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login)  
**Platform:** Web — Google Chrome  
**Method:** Manual  
**Test Date:** 19/10/2026 (Login), 22/10/2026 (Admin & PIM)  
**QA:** Ayu Andini

> Versi tabel lengkap (bisa dibuka di Excel/Google Sheets): [`test-cases.csv`](test-cases.csv)

## Summary

| TC ID | Feature | Test Case | Type | Status |
|---|---|---|---|---|
| [TC-LOGIN-001](#tc-login-001) | Login | Memastikan user bisa login dengan username dan password yang benar | Positive | ✅ Passed |
| [TC-LOGIN-002](#tc-login-002) | Login | Memastikan user tidak bisa login jika username dan password kosong | Negative | ✅ Passed |
| [TC-LOGIN-003](#tc-login-003) | Login | Memastikan user tidak bisa login dengan username atau password yang salah | Negative | ✅ Passed |
| [TC-LOGIN-004](#tc-login-004) | Login | Memastikan user bisa membuka halaman Reset Password lewat link Forgot your password | Positive | ✅ Passed |
| [TC-LOGIN-005](#tc-login-005) | Login | Memastikan user tidak bisa login jika password kosong | Negative | ✅ Passed |
| [TC-ADMIN-001](#tc-admin-001) | Admin - User Management | Memastikan user bisa mencari system user berdasarkan username | Positive | ✅ Passed |
| [TC-ADMIN-002](#tc-admin-002) | Admin - User Management | Memastikan user bisa menambah system user baru dengan data yang valid | Positive | ✅ Passed |
| [TC-ADMIN-003](#tc-admin-003) | Admin - User Management | Memastikan user bisa mengubah status system user | Positive | ✅ Passed |
| [TC-ADMIN-004](#tc-admin-004) | Admin - User Management | Memastikan user bisa menghapus system user | Positive | ✅ Passed |
| [TC-ADMIN-005](#tc-admin-005) | Admin - User Management | Memastikan user tidak bisa menambah system user jika Password dan Confirm Password berbeda | Negative | ✅ Passed |
| [TC-ADMIN-006](#tc-admin-006) | Admin - User Management | Memastikan user tidak bisa menambah system user dengan username yang sudah terdaftar | Negative | ✅ Passed |
| [TC-PIM-001](#tc-pim-001) | PIM - Add Employee | Memastikan user bisa menambah karyawan baru dengan data yang valid | Positive | ✅ Passed |
| [TC-PIM-002](#tc-pim-002) | PIM - Add Employee | Memastikan user tidak bisa menambah karyawan jika nama dikosongkan | Negative | ✅ Passed |
| [TC-PIM-003](#tc-pim-003) | PIM - Employee List | Memastikan user bisa mencari karyawan berdasarkan nama | Positive | ✅ Passed |
| [TC-PIM-004](#tc-pim-004) | PIM - Employee List | Memastikan sistem menampilkan pesan jika Employee Id yang dicari tidak terdaftar | Negative | ✅ Passed |
| [TC-PIM-005](#tc-pim-005) | PIM - Employee Details | Memastikan user bisa mengubah data pribadi karyawan | Positive | ✅ Passed |
| [TC-PIM-006](#tc-pim-006) | PIM - Employee List | Memastikan user bisa menghapus data karyawan | Positive | ✅ Passed |

**Total:** 17 test case — 17 Passed, 0 Failed

---

## Feature: Login

<a id="tc-login-001"></a>

### TC-LOGIN-001 — Memastikan user bisa login dengan username dan password yang benar

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Login |
| **Test Date** | 19/10/2026 |
| **Preconditions** | 1. Buka halaman login OrangeHRM |
| **Test Data** | Username : Admin<br>Password : admin123 |
| **Steps** | 1. Isi username yang valid<br>2. Isi password yang valid<br>3. Klik tombol Login<br>4. Pastikan user berhasil login |
| **Expected Result** | User berhasil login dan diarahkan ke halaman Dashboard |
| **Actual Result** | User berhasil login dengan username & password yang benar dan diarahkan langsung ke halaman dashboard |
| **Status** | ✅ Passed |

<a id="tc-login-002"></a>

### TC-LOGIN-002 — Memastikan user tidak bisa login jika username dan password kosong

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Login |
| **Test Date** | 19/10/2026 |
| **Preconditions** | 1. Buka halaman login OrangeHRM |
| **Test Data** | Username : -<br>Password : - |
| **Steps** | 1. Kosongkan username dan password<br>2. Klik tombol Login<br>3. Pastikan pesan validasi muncul |
| **Expected Result** | User gagal login dan muncul validasi "Required" di field username dan password |
| **Actual Result** | User gagal login ketika mengosongkan field username & password dan muncul validasi "Required" pada field yang dikosongkan tersebut |
| **Status** | ✅ Passed |

<a id="tc-login-003"></a>

### TC-LOGIN-003 — Memastikan user tidak bisa login dengan username atau password yang salah

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Login |
| **Test Date** | 19/10/2026 |
| **Preconditions** | 1. Buka halaman login OrangeHRM |
| **Test Data** | Username : Admin1<br>Password : admin123 |
| **Steps** | 1. Isi username atau password yang salah<br>2. Klik tombol Login<br>3. Pastikan pesan error muncul |
| **Expected Result** | User gagal login dan muncul pesan error "Invalid credentials" |
| **Actual Result** | User gagal login ketika memasukkan data yang salah dan muncul pesan error "Invalid credentials" |
| **Status** | ✅ Passed |

<a id="tc-login-004"></a>

### TC-LOGIN-004 — Memastikan user bisa membuka halaman Reset Password lewat link Forgot your password

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Login |
| **Test Date** | 19/10/2026 |
| **Preconditions** | 1. Buka halaman login OrangeHRM |
| **Test Data** | - |
| **Steps** | 1. Klik link "Forgot your password?"<br>2. Pastikan user diarahkan ke halaman Reset Password |
| **Expected Result** | User diarahkan ke halaman Reset Password |
| **Actual Result** | User berhasil diarahkan ke halaman Reset Password |
| **Status** | ✅ Passed |

<a id="tc-login-005"></a>

### TC-LOGIN-005 — Memastikan user tidak bisa login jika password kosong

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Login |
| **Test Date** | 19/10/2026 |
| **Preconditions** | 1. Buka halaman login OrangeHRM |
| **Test Data** | Username : Admin<br>Password : - |
| **Steps** | 1. Isi username yang valid<br>2. Kosongkan password<br>3. Klik tombol Login<br>4. Pastikan pesan validasi muncul |
| **Expected Result** | User gagal login dan muncul validasi "Required" di field password |
| **Actual Result** | User gagal login karena mengosongkan field password dan muncul validasi "Required" pada field nya |
| **Status** | ✅ Passed |

## Feature: Admin — User Management

<a id="tc-admin-001"></a>

### TC-ADMIN-001 — Memastikan user bisa mencari system user berdasarkan username

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin |
| **Test Data** | Username : Admin |
| **Steps** | 1. Isi "Admin" di field Username<br>2. Klik tombol Search<br>3. Pastikan hasil pencarian muncul |
| **Expected Result** | User dengan username "Admin" tampil di daftar hasil pencarian |
| **Actual Result** | User dengan username "Admin" berhasil muncul pada daftar hasil pencarian |
| **Status** | ✅ Passed |

<a id="tc-admin-002"></a>

### TC-ADMIN-002 — Memastikan user bisa menambah system user baru dengan data yang valid

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin |
| **Test Data** | User Role : Admin<br>Employee Name : Radha<br>Status : Enabled<br>Username : radhaQA<br>Password : admin123<br>Confirm Password : admin123 |
| **Steps** | 1. Klik tombol Add<br>2. Pilih User Role<br>3. Ketik dan pilih Employee Name dari saran yang muncul<br>4. Pilih Status<br>5. Isi Username<br>6. Isi Password dan Confirm Password<br>7. Klik tombol Save<br>8. Pastikan user baru tersimpan |
| **Expected Result** | Muncul pesan sukses "Successfully Saved" dan user baru tampil di daftar System Users |
| **Actual Result** | Ketika menginput data dan mengisi seluruh field nya, setelah ditambah muncul pesan sukses "Successfully Saved" dan username baru tersebut tampil di daftar System Users |
| **Status** | ✅ Passed |

<a id="tc-admin-003"></a>

### TC-ADMIN-003 — Memastikan user bisa mengubah status system user

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin<br>3. User radhaQA sudah ada |
| **Test Data** | Username : radhaQA<br>Status : Disabled<br>Username baru : ayuQA |
| **Steps** | 1. Cari user "radhaqa"<br>2. Klik ikon edit (pensil)<br>3. Ubah Username menjadi "ayuQA"<br>4. Ubah Status menjadi Disabled<br>5. Klik tombol Save<br>6. Pastikan status user berubah |
| **Expected Result** | Muncul pesan sukses "Successfully Updated" dan status user berubah menjadi Disabled |
| **Actual Result** | Berhasil mengubah data lalu muncul pesan sukses "Successfully Updated" serta username dan status berubah |
| **Status** | ✅ Passed |

<a id="tc-admin-004"></a>

### TC-ADMIN-004 — Memastikan user bisa menghapus system user

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin<br>3. User ayuQA sudah ada |
| **Test Data** | Username : ayuQA |
| **Steps** | 1. Cari user "ayuQA"<br>2. Klik ikon hapus (tempat sampah)<br>3. Klik "Yes, Delete" di popup konfirmasi<br>4. Pastikan user terhapus |
| **Expected Result** | Muncul pesan sukses "Successfully Deleted" dan user tidak tampil lagi di daftar |
| **Actual Result** | Berhasil menghapus data lalu muncul pesan sukses "Successfully Deleted" dan user tidak tampil lagi di daftar |
| **Status** | ✅ Passed |

<a id="tc-admin-005"></a>

### TC-ADMIN-005 — Memastikan user tidak bisa menambah system user jika Password dan Confirm Password berbeda

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin |
| **Test Data** | Password : admin123<br>Confirm Password : admin |
| **Steps** | 1. Klik tombol Add<br>2. Isi semua field wajib<br>3. Isi Password dan Confirm Password dengan nilai yang berbeda<br>4. Klik tombol Save<br>5. Pastikan pesan validasi muncul |
| **Expected Result** | User tidak tersimpan dan muncul validasi "Passwords do not match" di field Confirm Password |
| **Actual Result** | User tidak bisa menambahkan data baru karena muncul validasi "Passwords do not match" pada field Confirm Password |
| **Status** | ✅ Passed |

<a id="tc-admin-006"></a>

### TC-ADMIN-006 — Memastikan user tidak bisa menambah system user dengan username yang sudah terdaftar

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Admin - User Management |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu Admin |
| **Test Data** | Username : Admin |
| **Steps** | 1. Klik tombol Add<br>2. Isi semua field wajib<br>3. Isi username yang sudah ada, yaitu "Admin"<br>4. Pastikan pesan validasi muncul |
| **Expected Result** | User tidak tersimpan dan muncul validasi "Already exists" di field Username |
| **Actual Result** | User tidak bisa menambahkan data baru karena muncul validasi "Already exists" di field Username |
| **Status** | ✅ Passed |

## Feature: PIM — Employee

<a id="tc-pim-001"></a>

### TC-PIM-001 — Memastikan user bisa menambah karyawan baru dengan data yang valid

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | PIM - Add Employee |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM |
| **Test Data** | First Name : Ayu<br>Last Name : QA |
| **Steps** | 1. Klik tombol Add<br>2. Isi First Name<br>3. Isi Last Name<br>4. Klik tombol Save<br>5. Pastikan data karyawan tersimpan |
| **Expected Result** | Muncul pesan sukses "Successfully Saved" dan user diarahkan ke halaman Personal Details karyawan |
| **Actual Result** | Berhasil menambahkan data karyawan baru dengan muncul pesan sukses "Successfully Saved" dan user diarahkan ke halaman Personal Details karyawan |
| **Status** | ✅ Passed |

<a id="tc-pim-002"></a>

### TC-PIM-002 — Memastikan user tidak bisa menambah karyawan jika nama dikosongkan

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | PIM - Add Employee |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM |
| **Test Data** | First Name : -<br>Last Name : - |
| **Steps** | 1. Klik tombol Add<br>2. Kosongkan First Name dan Last Name<br>3. Klik tombol Save<br>4. Pastikan pesan validasi muncul |
| **Expected Result** | Data karyawan tidak tersimpan dan muncul validasi "Required" di field First Name dan Last Name |
| **Actual Result** | User tidak bisa menambahkan data karyawan dengan muncul validasi "Required" di field First Name dan Last Name |
| **Status** | ✅ Passed |

<a id="tc-pim-003"></a>

### TC-PIM-003 — Memastikan user bisa mencari karyawan berdasarkan nama

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | PIM - Employee List |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM<br>3. Karyawan Ayu QA sudah ada |
| **Test Data** | Employee Name : Ayu QA |
| **Steps** | 1. Ketik nama karyawan di field Employee Name<br>2. Pilih nama dari saran yang muncul<br>3. Klik tombol Search<br>4. Pastikan hasil pencarian muncul |
| **Expected Result** | Karyawan "Ayu QA" tampil di daftar hasil pencarian |
| **Actual Result** | Karyawan "Ayu QA" berhasil tampil di daftar hasil pencarian |
| **Status** | ✅ Passed |

<a id="tc-pim-004"></a>

### TC-PIM-004 — Memastikan sistem menampilkan pesan jika Employee Id yang dicari tidak terdaftar

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | PIM - Employee List |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM |
| **Test Data** | Employee Id : Ayu QA test |
| **Steps** | 1. Isi Employee Id yang tidak terdaftar<br>2. Klik tombol Search<br>3. Pastikan pesan informasi muncul |
| **Expected Result** | Muncul pesan "No Records Found" dan daftar hasil pencarian kosong |
| **Actual Result** | Muncul pesan "No Records Found" dan daftar hasil pencarian kosong |
| **Status** | ✅ Passed |

<a id="tc-pim-005"></a>

### TC-PIM-005 — Memastikan user bisa mengubah data pribadi karyawan

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | PIM - Employee Details |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM<br>3. Karyawan Ayu QA sudah ada |
| **Test Data** | Middle Name : test |
| **Steps** | 1. Cari karyawan "Ayu QA"<br>2. Klik baris data karyawan tersebut<br>3. Isi Middle Name di halaman Personal Details<br>4. Klik tombol Save<br>5. Pastikan data berhasil diperbarui |
| **Expected Result** | Muncul pesan sukses "Successfully Updated" dan Middle Name tersimpan |
| **Actual Result** | Berhasil mengubah data baru nya lalu muncul pesan sukses "Successfully Updated" dan Middle Name tersimpan |
| **Status** | ✅ Passed |

<a id="tc-pim-006"></a>

### TC-PIM-006 — Memastikan user bisa menghapus data karyawan

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | PIM - Employee List |
| **Test Date** | 22/10/2026 |
| **Preconditions** | 1. Login sebagai Admin (Admin / admin123)<br>2. Klik menu PIM<br>3. Karyawan Ayu Test QA sudah ada |
| **Test Data** | Employee Name : Ayu Test QA |
| **Steps** | 1. Cari karyawan "Ayu Test QA"<br>2. Klik ikon hapus (tempat sampah)<br>3. Klik "Yes, Delete" di popup konfirmasi<br>4. Pastikan data karyawan terhapus |
| **Expected Result** | Muncul pesan sukses "Successfully Deleted" dan karyawan tidak tampil lagi di daftar |
| **Actual Result** | Muncul pesan sukses "Successfully Deleted" dan karyawan "Ayu Test QA" tidak tampil lagi di daftar |
| **Status** | ✅ Passed |
