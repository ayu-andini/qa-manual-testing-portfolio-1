# JSONPlaceholder — API Test Cases

**API:** https://jsonplaceholder.typicode.com  
**Tool:** Postman  
**Test Date:** 07/11/2026  
**QA:** Ayu Andini

## Summary

| TC ID | Test Case | Method | Endpoint | Type | Status |
|---|---|---|---|---|---|
| [TC-API-001](#tc-api-001) | Memastikan data post dengan id 3 bisa diambil | GET | `/posts/3` | Positive | ✅ Passed |
| [TC-API-002](#tc-api-002) | Memastikan data post baru bisa dibuat | POST | `/posts` | Positive | ✅ Passed |
| [TC-API-003](#tc-api-003) | Memastikan data post dengan id 3 bisa diubah | PUT | `/posts/3` | Positive | ✅ Passed |
| [TC-API-004](#tc-api-004) | Memastikan data post dengan id 3 bisa dihapus | DELETE | `/posts/3` | Positive | ✅ Passed |

**Total:** 4 test case — 4 Passed, 0 Failed

---

<a id="tc-api-001"></a>

### TC-API-001 — Memastikan data post dengan id 3 bisa diambil

| Field | Detail |
|---|---|
| **Method** | `GET` |
| **Endpoint** | `https://jsonplaceholder.typicode.com/posts/3` |
| **Request Body** | - |
| **Expected Result** | Status `200 OK`, response berisi data post dengan `id: 3` |
| **Actual Result** | Status `200 OK` (33 ms), response berisi `userId: 1`, `id: 3`, beserta `title` dan `body` |
| **Status** | ✅ Passed |

Response:

```json
{
  "userId": 1,
  "id": 3,
  "title": "ea molestias quasi exercitationem repellat qui ipsa sit aut",
  "body": "et iusto sed quo iure\nvoluptatem occaecati omnis eligendi aut ad\nvoluptatem doloribus vel accusantium quis pariatur\nmolestiae porro eius odio et labore et velit aut"
}
```

![TC-API-001 evidence](../evidence/api/TC-API-001-get-post.png)

---

<a id="tc-api-002"></a>

### TC-API-002 — Memastikan data post baru bisa dibuat

| Field | Detail |
|---|---|
| **Method** | `POST` |
| **Endpoint** | `https://jsonplaceholder.typicode.com/posts` |
| **Expected Result** | Status `201 Created`, response berisi data yang dikirim beserta `id` baru |
| **Actual Result** | Status `201 Created` (905 ms), response berisi data yang dikirim dengan `id: 101` |
| **Status** | ✅ Passed |

Request body:

```json
{
  "userId": 3,
  "id": 3,
  "title": "test api",
  "body": "respon API by Ayu Andini"
}
```

Response:

```json
{
  "userId": 3,
  "id": 101,
  "title": "test api",
  "body": "respon API by Ayu Andini"
}
```

> **Observation:** `id` di response adalah `101`, bukan `3` seperti di request body. Server menentukan id untuk data baru sendiri.

![TC-API-002 evidence](../evidence/api/TC-API-002-create-post.png)

---

<a id="tc-api-003"></a>

### TC-API-003 — Memastikan data post dengan id 3 bisa diubah

| Field | Detail |
|---|---|
| **Method** | `PUT` |
| **Endpoint** | `https://jsonplaceholder.typicode.com/posts/3` |
| **Expected Result** | Status `200 OK`, response berisi data yang sudah diperbarui |
| **Actual Result** | Status `200 OK` (734 ms), `title` dan `body` di response sesuai data baru |
| **Status** | ✅ Passed |

Request body:

```json
{
  "userId": 3,
  "id": 3,
  "title": "update test",
  "body": "update respon API by Ayu Andini"
}
```

Response:

```json
{
  "userId": 3,
  "id": 3,
  "title": "update test",
  "body": "update respon API by Ayu Andini"
}
```

![TC-API-003 evidence](../evidence/api/TC-API-003-update-post.png)

---

<a id="tc-api-004"></a>

### TC-API-004 — Memastikan data post dengan id 3 bisa dihapus

| Field | Detail |
|---|---|
| **Method** | `DELETE` |
| **Endpoint** | `https://jsonplaceholder.typicode.com/posts/3` |
| **Request Body** | - |
| **Expected Result** | Status `200 OK`, response berupa object kosong `{}` |
| **Actual Result** | Status `200 OK` (343 ms), response `{}` |
| **Status** | ✅ Passed |

![TC-API-004 evidence](../evidence/api/TC-API-004-delete-post.png)
