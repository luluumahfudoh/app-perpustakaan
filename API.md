# Dokumentasi REST API - Perpustakaan Digital Kampus

Base URL: `http://127.0.0.1:8000/api`  
Header wajib: `Accept: application/json`

| Method | URL | Body (jika ada) | Contoh Response & Status Code |
|---|---|---|---|
| GET | `/api/books` | - | **Status: `200 OK`** — Mengembalikan objek `data` (array buku dengan `category` nested), `links`, dan `meta` pagination. |
| GET | `/api/books/{id}` | - | **Status: `200 OK`** — Mengembalikan objek `data` detail satu buku. Jika ID tidak ada: **Status: `404 Not Found`** (`{"message": "No query results for model [App\\Models\\Book] 999."}`). |
| POST | `/api/books` | `{"judul": "...", "penulis": "...", "penerbit": "...", "tahun_terbit": 2025, "isbn": "...", "stok": 5, "category_id": 1}` | **Status: `201 Created`** — Mengembalikan objek `data` buku yang baru dibuat. Jika data kosong/tidak valid: **Status: `422 Unprocessable Entity`** (`{"message": "...", "errors": {...}}`). |
| PUT | `/api/books/{id}` | `{"judul": "...", "penulis": "...", "penerbit": "...", "tahun_terbit": 2025, "isbn": "...", "stok": 8, "category_id": 1}` | **Status: `200 OK`** — Mengembalikan objek `data` buku yang diperbarui. Jika ID tidak ada: **Status: `404 Not Found`**. Jika validasi gagal: **Status: `422 Unprocessable Entity`**. |
| DELETE | `/api/books/{id}` | - | **Status: `200 OK`** (`{"message": "Buku berhasil dihapus."}`). Jika ID tidak ada: **Status: `404 Not Found`**. |
| GET | `/api/members` | - | **Status: `200 OK`** — Mengembalikan objek `data` daftar anggota (pagination), `links`, dan `meta`. |
| GET | `/api/members/{id}` | - | **Status: `200 OK`** — Mengembalikan objek `data` detail satu anggota. Jika ID tidak ada: **Status: `404 Not Found`**. |
| GET | `/api/loans` | - | **Status: `200 OK`** — Mengembalikan objek `data` transaksi peminjaman lengkap dengan `member`, `petugas`, dan `books`. |
| POST | `/api/loans` | `{"member_id": 1, "user_id": 1, "tanggal_pinjam": "2026-12-04", "tanggal_kembali": "2026-12-11", "book_ids": [1]}` | **Status: `201 Created`** — Mengembalikan objek `data` peminjaman baru dengan `status: "dipinjam"`. Jika validasi gagal: **Status: `422 Unprocessable Entity`**. |
| PUT | `/api/loans/{id}/kembalikan` | - | **Status: `200 OK`** — Mengembalikan objek `data` dengan `status: "dikembalikan"` dan `tanggal_dikembalikan` terisi. Jika ID tidak ada: **Status: `404 Not Found`**. |
| GET | `/api/stats` | - | **Status: `200 OK`** — `{"total_buku": 1, "total_anggota": 1, "peminjaman_aktif": 1}`. |