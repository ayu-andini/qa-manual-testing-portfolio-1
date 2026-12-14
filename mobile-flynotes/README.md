# Fly Notes — Mobile Manual Testing

| Item | Detail |
|---|---|
| **Application** | Fly Notes (aplikasi catatan) |
| **Platform** | Mobile — Android |
| **Features** | Create, edit, search, dan delete note |
| **Method** | Manual, black-box, positive & negative case |
| **Test Date** | 07/11/2026 |
| **QA** | Ayu Andini |

## Coverage

| Feature | Test Cases | Positive | Negative | Passed | Failed |
|---|:---:|:---:|:---:|:---:|:---:|
| Create Note | 2 | 1 | 1 | 1 | 1 |
| Edit Note | 1 | 1 | 0 | 1 | 0 |
| Search Note | 1 | 1 | 0 | 1 | 0 |
| Delete Note | 1 | 1 | 0 | 1 | 0 |
| **Total** | **5** | **4** | **1** | **4** | **1** |

## Result

4 test case **Passed**, 1 test case **Failed**. Test case negatif [TC-NOTE-005](test-cases.md#tc-note-005) menemukan bahwa catatan kosong tetap tersimpan, lalu dilaporkan sebagai:

| Bug ID | Title | Severity | Priority | Status |
|---|---|:---:|:---:|:---:|
| [BUG-003](bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md) | Catatan kosong tetap tersimpan | Low | Low | Open |

## Files

- 📄 [Test cases (detail)](test-cases.md)
- 📊 [Test cases (CSV)](test-cases.csv)
- 🐞 [Bug report BUG-003](bug-reports/BUG-003-catatan-kosong-tetap-tersimpan.md)
