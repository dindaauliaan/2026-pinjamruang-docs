# API Documentation – Modul Ruangan

## Base URL
/api/ruangan

## Endpoint

### GET /api/borrowings
Menampilkan daftar peminjaman dengan dukungan pencarian dan pagination.

### POST /api/borrowings
Menambahkan data peminjaman baru.
Validasi dilakukan pada field wajib.

### GET /api/borrowings/{id}
Menampilkan detail peminjaman berdasarkan ID.

### PUT /api/borrowings/{id}
Memperbarui data peminjaman.

### DELETE /api/borrowings/{id}
Melakukan soft delete data peminjaman.
