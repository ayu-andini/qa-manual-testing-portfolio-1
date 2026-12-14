# JSONPlaceholder — API Testing

| Item | Detail |
|---|---|
| **API** | [JSONPlaceholder](https://jsonplaceholder.typicode.com), free fake REST API |
| **Resource** | `/posts` |
| **Tool** | Postman |
| **Method** | Manual API testing (CRUD) |
| **Test Date** | 07/11/2026 |
| **QA** | Ayu Andini |

## Coverage

| TC ID | Method | Endpoint | Expected Status | Actual Status | Result |
|---|---|---|:---:|:---:|:---:|
| [TC-API-001](test-cases.md#tc-api-001) | GET | `/posts/3` | 200 OK | 200 OK | ✅ Passed |
| [TC-API-002](test-cases.md#tc-api-002) | POST | `/posts` | 201 Created | 201 Created | ✅ Passed |
| [TC-API-003](test-cases.md#tc-api-003) | PUT | `/posts/3` | 200 OK | 200 OK | ✅ Passed |
| [TC-API-004](test-cases.md#tc-api-004) | DELETE | `/posts/3` | 200 OK | 200 OK | ✅ Passed |

## What Was Checked

- Status code sesuai dengan operasi (GET, POST, PUT, DELETE)
- Isi response JSON sesuai dengan data yang diminta atau dikirim
- Response time tercatat di setiap request

## Files

- 📄 [API test cases (detail + evidence)](test-cases.md)
- 📦 [Postman collection](jsonplaceholder.postman_collection.json): bisa di-import ke Postman (**Import → File**) untuk menjalankan ulang keempat request

## Notes

- JSONPlaceholder adalah API palsu untuk latihan. Request POST, PUT, dan DELETE memberi response seolah-olah berhasil, tetapi data di server tidak benar-benar berubah.
- Pada POST, server memberi `id: 101` walaupun request body berisi `id: 3`. Artinya id ditentukan oleh server, bukan oleh client.
