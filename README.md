

# P6 – RESTful Best Practices (Products API)

API sederhana untuk manajemen produk menggunakan **Express.js** dengan standar respons, validasi input, logging, error handler terpusat, dan health check.

**Base URL:** `http://localhost:3000`

## Endpoint

| Method | Endpoint            | Deskripsi             | Status Sukses / Error |
| -----: | ------------------- | --------------------- | --------------------- |
|    GET | `/api/products`     | Ambil semua produk    | `200`                 |
|    GET | `/api/products/:id` | Ambil produk by ID    | `200` / `404`         |
|   POST | `/api/products`     | Tambah produk baru    | `201` / `400`         |
|    PUT | `/api/products/:id` | Update produk (penuh) | `200` / `404` / `400` |
|  PATCH | `/api/products/:id` | Update sebagian       | `200` / `404`         |
| DELETE | `/api/products/:id` | Hapus produk          | `200` / `404`         |
|    GET | `/api/health`       | Cek status API        | `200`                 |

### Contoh Respons

**Sukses**

```json
{ "success": true, "message": "Product created", "data": { "id": 1730560000000, "name": "Keyboard RGB", "price": 250000, "stock": 20 } }
```

**Error Validasi**

```json
{ "success": false, "message": "Validation error", "errors": [{ "field": "name", "message": "Name is required" }] }
```

**Error Umum (Handler Terpusat)**

```json
{ "success": false, "message": "Server error" }
```

## Struktur Proyek Singkat

```
src/
├─ app.js
├─ routes/
│  └─ products.routes.js
├─ controllers/        (opsional, next step)
├─ middlewares/
│  ├─ validateProduct.js
│  └─ errorHandler.js
├─ utils/
│  └─ apiResponse.js
├─ data/
│  └─ products.data.js
└─ evidence/           (screenshot hasil uji)
```

## Cara Menjalankan

```bash
npm install
npm run dev
# atau
node src/app.js
```

---

## Review 7 RESTful Principles

1. **Resource-based URI** – ✅ ya (`/api/products`, `/api/products/:id`).
2. **HTTP methods semantics** – ✅ ya (GET/POST/PUT/PATCH/DELETE sesuai makna).
3. **Stateless communication** – ✅ ya (tidak menyimpan state sesi di server; tiap request berdiri sendiri).
4. **HTTP status codes** – ✅ ya (`200/201/400/404/500` digunakan tepat).
5. **Representations (Content Negotiation)** – ✅ dasar (JSON via `express.json()`); belum ada varian lain seperti XML.
6. **Cacheability** – ⚠️ belum (belum ada header cache/ETag; bisa ditambah pada GET).
7. **Layered system / HATEOAS** – ⚠️ belum penuh (belum ada link navigasi HATEOAS/versi; arsitektur masih monolit sederhana).

**Kesimpulan:** Prinsip 1–5 **sudah diterapkan**. Prinsip 6–7 **belum/parsial** dan bisa menjadi pengembangan berikutnya (ETag/Cache-Control, versi API `/v1`, HATEOAS/link rel).

### Kendala yang Ditemui (contoh singkat)

* Menjaga **konsistensi respons** → diatasi dengan `utils/apiResponse.js` & handler error terpusat.
* **Validasi input** → middleware `validateProduct.js` memberi pesan field-level.
* **Testing manual** → semua bukti uji disimpan di folder `src/evidence/`.

---

## Uji Coba Akhir (Checklist)

* [x] Semua endpoint jalan dan sesuai metode HTTP
* [x] Status code sesuai (`200/201/400/404/500`)
* [x] Validasi input berjalan (POST/PUT)
* [x] Format respons konsisten (`{ success, message, data|errors }`)
* [x] Error tampil rapi via centralized error handler
* [x] Ada dokumentasi endpoint (README ini)
* [x] Health check aktif di `/api/health`

---

