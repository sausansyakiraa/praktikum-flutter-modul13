# Praktikum Flutter Modul 13

**Nama:** Nama Kamu
**NIM:** 123456789
**Mata Kuliah:** Pemrograman Aplikasi Mobile

## Daftar Praktikum

| No | Praktikum | Folder |
|----|-----------|--------|
| 1 | Stateless Widget | `stateless_widget/` |
| 2 | Stateful Widget | `stateful_widget/` |
| 3 | Latihan 1: Tampilan Detail Tempat Wisata | `wisatabandung/` |

---

## 1. Stateless Widget

`StatelessWidget` adalah widget yang state-nya tidak dapat berubah (immutable), sehingga bersifat statis dan interaksinya terbatas.

- `MyApp` menampilkan teks "Hello world!" di tengah layar memakai `MaterialApp`, `Scaffold`, `Center`, dan `Text`.
- `Heading` adalah widget buatan sendiri yang menerima parameter `text` dan menampilkannya dengan gaya tebal ukuran 24.

**Hasil:**

![Stateless Widget](screenshots/1_stateless.png)

---

## 2. Stateful Widget

`StatefulWidget` adalah widget yang state-nya dapat berubah, sehingga bersifat dinamis dan interaktif.

- `BiggerText` menyimpan variabel `_textSize` (awalnya 16.0).
- Saat tombol **Perbesar** diklik, `setState()` mengubah `_textSize` menjadi 32.0 sehingga tampilan digambar ulang dan teks membesar.

**Sebelum tombol diklik:**

![Stateful sebelum](screenshots/2_stateful_sebelum.png)

**Sesudah tombol diklik:**

![Stateful sesudah](screenshots/2_stateful_sesudah.png)

---

## 3. Latihan 1: Tampilan Detail Tempat Wisata

Halaman detail "Farm House Lembang" yang berisi judul, tiga informasi (hari buka, jam buka, harga tiket), dan deskripsi.

Widget yang digunakan:

| Widget | Fungsi |
|--------|--------|
| `Scaffold` | Kerangka dasar halaman Material Design |
| `SafeArea` | Menjaga konten tidak tertutup status bar/notch |
| `Column` | Menyusun widget secara vertikal |
| `Container` | Memberi margin, padding, dan styling |
| `Row` | Menyusun tiga informasi secara horizontal |
| `Icon` | Menampilkan ikon |
| `SizedBox` | Memberi jarak antara ikon dan teks |
| `Text` | Menampilkan teks |

**Hasil:**

![Detail Tempat Wisata](screenshots/3_wisata.png)

---

## Cara Menjalankan

```bash
cd nama_project
flutter pub get
flutter run
```
