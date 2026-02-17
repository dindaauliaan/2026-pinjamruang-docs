# Desain Database

Database digunakan untuk menyimpan data peminjaman ruangan kampus
secara terpusat dan terstruktur.

## Tabel: Borrowings (Peminjaman Ruangan)

Tabel ini menyimpan data peminjaman ruangan oleh pengguna.

| Field        | Tipe Data | Keterangan |
|--------------|----------|------------|
| Id           | int      | Primary Key |
| RoomId       | int      | Foreign Key ke tabel Rooms |
| NamaPeminjam | string   | Nama peminjam ruangan |
| Keperluan    | string   | Keperluan peminjaman |
| Tanggal      | datetime | Tanggal peminjaman |
| Status       | string   | Status peminjaman (pending / approved / rejected) |
| CreatedAt    | datetime | Waktu data dibuat |
| DeletedAt    | datetime | Penanda soft delete |

## Relasi
- Borrowings memiliki relasi many-to-one dengan tabel Rooms
- Setiap peminjaman hanya terkait dengan satu ruangan

## Catatan Teknis
- Soft delete diimplementasikan menggunakan kolom `DeletedAt`
- Data yang terhapus tidak dihapus permanen dari database
- Struktur tabel dibuat menggunakan Entity Framework Core Migration
