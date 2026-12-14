# Fly Notes — Test Cases

**Application:** Fly Notes (aplikasi catatan)  
**Platform:** Mobile — Android  
**Method:** Manual  
**Test Date:** 07/11/2026  
**QA:** Ayu Andini

> Versi tabel lengkap: [`test-cases.csv`](test-cases.csv)

## Summary

| TC ID | Feature | Test Case | Type | Status | Bug |
|---|---|---|---|---|---|
| [TC-NOTE-001](#tc-note-001) | Create Note | Memastikan user bisa membuat catatan baru | Positive | ✅ Passed | - |
| [TC-NOTE-002](#tc-note-002) | Edit Note | Memastikan user bisa mengubah isi catatan | Positive | ✅ Passed | - |
| [TC-NOTE-003](#tc-note-003) | Search Note | Memastikan user bisa mencari catatan berdasarkan kata kunci | Positive | ✅ Passed | - |
| [TC-NOTE-004](#tc-note-004) | Delete Note | Memastikan user bisa menghapus catatan | Positive | ✅ Passed | - |
| [TC-NOTE-005](#tc-note-005) | Create Note | Memastikan catatan kosong tidak tersimpan | Negative | ❌ Failed | [BUG-003](bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md) |

**Total:** 5 test case — 4 Passed, 1 Failed

---

## Test Case Details

<a id="tc-note-001"></a>

### TC-NOTE-001 — Memastikan user bisa membuat catatan baru

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Create Note |
| **Preconditions** | 1. Aplikasi Fly Notes sudah terinstall<br>2. Buka aplikasi Fly Notes |
| **Test Data** | Judul : Belajar QA<br>Isi : Catatan pertemuan 5 Mobile App Testing |
| **Steps** | 1. Klik ikon tambah (+) dan pilih Note untuk membuat catatan baru<br>2. Isi judul catatan<br>3. Isi isi catatan<br>4. Klik Save<br>5. Pastikan catatan baru tersimpan |
| **Expected Result** | Catatan baru berhasil tersimpan dan tampil di daftar catatan |
| **Actual Result** | Catatan baru berhasil tersimpan sesuai data yang di input dan tampil di daftar catatan |
| **Status** | ✅ Passed |

<a id="tc-note-002"></a>

### TC-NOTE-002 — Memastikan user bisa mengubah isi catatan

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Edit Note |
| **Preconditions** | 1. Aplikasi Fly Notes sudah terinstall<br>2. Buka aplikasi Fly Notes<br>3. Catatan "Belajar QA" sudah ada |
| **Test Data** | Isi baru : Catatan pertemuan 5 sudah diperbarui |
| **Steps** | 1. Klik catatan "Belajar QA"<br>2. Ubah isi catatan<br>3. Klik Save<br>4. Pastikan perubahan tersimpan |
| **Expected Result** | Isi catatan berhasil diperbarui sesuai perubahan yang diinput |
| **Actual Result** | Isi catatan berhasil diperbarui sesuai perubahan data yang diinput |
| **Status** | ✅ Passed |

<a id="tc-note-003"></a>

### TC-NOTE-003 — Memastikan user bisa mencari catatan berdasarkan kata kunci

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Search Note |
| **Preconditions** | 1. Aplikasi Fly Notes sudah terinstall<br>2. Buka aplikasi Fly Notes<br>3. Catatan "Belajar QA" sudah ada |
| **Test Data** | Kata kunci : QA |
| **Steps** | 1. Klik ikon cari (kaca pembesar)<br>2. Ketik kata kunci<br>3. Pastikan hasil pencarian muncul |
| **Expected Result** | Catatan "Belajar QA" tampil di hasil pencarian |
| **Actual Result** | Catatan "Belajar QA" tampil di hasil pencarian |
| **Status** | ✅ Passed |

<a id="tc-note-004"></a>

### TC-NOTE-004 — Memastikan user bisa menghapus catatan

| Field | Detail |
|---|---|
| **Type** | Positive |
| **Feature** | Delete Note |
| **Preconditions** | 1. Aplikasi Fly Notes sudah terinstall<br>2. Buka aplikasi Fly Notes<br>3. Catatan "Belajar QA" sudah ada |
| **Test Data** | Judul : Belajar QA |
| **Steps** | 1. Buka catatan "Belajar QA"<br>2. Klik titik 3 pada pojok kanan atas<br>3. Pilih "delete" & konfirmasi hapus jika muncul popup<br>4. Pastikan catatan terhapus |
| **Expected Result** | Catatan berhasil dihapus dan tidak tampil lagi di daftar catatan |
| **Actual Result** | Catatan berhasil dihapus dan tidak tampil lagi di daftar catatan |
| **Status** | ✅ Passed |

<a id="tc-note-005"></a>

### TC-NOTE-005 — Memastikan catatan kosong tidak tersimpan

| Field | Detail |
|---|---|
| **Type** | Negative |
| **Feature** | Create Note |
| **Preconditions** | 1. Aplikasi Fly Notes sudah terinstall<br>2. Buka aplikasi Fly Notes |
| **Test Data** | Judul : -<br>Isi : - |
| **Steps** | 1. Klik ikon tambah (+) dan pilih Note untuk membuat catatan baru<br>2. Kosongkan judul dan isi catatan<br>3. Klik Save<br>4. Pastikan catatan kosong tidak tersimpan |
| **Expected Result** | Catatan kosong tidak tersimpan dan tidak muncul di daftar catatan |
| **Actual Result** | Catatan kosong tetap berhasil tersimpan dan muncul di daftar catatan dengan data kosong |
| **Status** | ❌ Failed |

> 🐞 Test case ini gagal dan dilaporkan sebagai **[BUG-003](bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md)**.
