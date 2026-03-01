# 📚 Bookshelf API Project

Proyek **Bookshelf API** adalah aplikasi back-end sederhana untuk mengelola koleksi buku. Proyek ini dibangun sebagai bagian dari kurikulum **Dicoding Indonesia** untuk kelas "Belajar Membuat Aplikasi Back-End untuk Pemula".

API ini memungkinkan pengguna untuk menyimpan, menampilkan, memperbarui, dan menghapus data buku dengan validasi server yang kuat.

## 🚀 Fitur Utama
- **CRUD Operations**: Tambah, Lihat, Edit, dan Hapus data buku.
- **Filter Pencarian**: Pencarian buku berdasarkan:
  - Nama buku (*case-insensitive*).
  - Status pembacaan (`reading`).
  - Status penyelesaian buku (`finished`).
- **Validasi Server**: Pengecekan input wajib (properti `name`) dan logika bisnis (`readPage` vs `pageCount`).
- **Clean Code**: Menggunakan **ESLint** dengan **Airbnb Style Guide**.

## 🛠️ Tech Stack
- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Hapi.js](https://hapi.dev/)
- **Library**: `nanoid` (Unique ID), `eslint` (Linting)
- **Testing**: Postman

## 🏁 Cara Menjalankan Proyek

### 1. Clone Repositori
```bash
git clone [https://github.com/username-kamu/bookshelf-api.git](https://github.com/username-kamu/bookshelf-api.git)
cd bookshelf-api
```

2. Instal Dependensi
```bash
npm install
```

3. Menjalankan Server
Untuk mode produksi:
```bash
npm run start
```
Server akan berjalan di: http://localhost:9000

4. Menjalankan Linting
Untuk mengecek kerapihan kode:
```bash
npm run lint
```

🛣️ API Endpoints
Method	Endpoint	Keterangan
```bash
POST	/books	Menambahkan buku baru
GET	/books	Mendapatkan seluruh buku (mendukung query params)
GET	/books/{id}	Mendapatkan detail buku berdasarkan ID
PUT	/books/{id}	Memperbarui data buku berdasarkan ID
DELETE	/books/{id}	Menghapus buku berdasarkan ID
```


📝 Contoh Request Body (POST/PUT)
```json
{
    "name": "Buku A",
    "year": 2022,
    "author": "John Doe",
    "summary": "Sinopsis buku...",
    "publisher": "Dicoding Indonesia",
    "pageCount": 100,
    "readPage": 25,
    "reading": false
}
```

Dibuat dengan ❤️ oleh Duta Suksesi Fathurrahman
