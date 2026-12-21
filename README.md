# Gas Melon

<p align="center">
  <img src="docs/assets/jane-doe.jpg" alt="Jane Doe — maskot Gas Melon" width="100%">
</p>

**Gas Melon** adalah aplikasi *command-line* sederhana untuk mencatat penjualan tabung LPG 3 kg (si "melon" hijau). Dibuat dengan **C++** sebagai proyek belajar yang dirancang agar mudah dikembangkan (*scalable*) dari program kecil menjadi aplikasi yang lebih serius.

Tujuan proyek ini bukan sekadar "bisa jalan", tetapi juga melatih kebiasaan menulis kode yang rapi, terstruktur, dan mudah dirawat.

---

## Daftar Isi

- [Fitur](#fitur)
- [Kebutuhan](#kebutuhan)
- [Instalasi & Build](#instalasi--build)
- [Cara Pakai](#cara-pakai)
- [Struktur Proyek](#struktur-proyek)
- [Roadmap](#roadmap)
- [Kontribusi](#kontribusi)
- [Kredit Aset](#kredit-aset)
- [Lisensi](#lisensi)

---

## Fitur

Fitur yang direncanakan untuk versi awal:

- [ ] Mencatat transaksi penjualan tabung LPG 3 kg (jumlah, harga, tanggal).
- [ ] Menampilkan daftar transaksi yang tersimpan.
- [ ] Menghitung total pemasukan harian dan keseluruhan.
- [ ] Menyimpan data ke file lokal agar tidak hilang saat program ditutup.
- [ ] Mencari transaksi berdasarkan tanggal atau nama pembeli.

Fitur lanjutan (ide pengembangan):

- [ ] Manajemen stok tabung (masuk/keluar).
- [ ] Laporan penjualan per bulan.
- [ ] Ekspor data ke CSV.
- [ ] Multi-pengguna sederhana.

---

## Kebutuhan

- Kompiler C++17 atau lebih baru (`g++` / `clang++` / MSVC)
- `make` atau `cmake` (opsional, tergantung cara build)
- Git (untuk clone repository)

Cek versi kompiler:

```bash
g++ --version
```

---

## Instalasi & Build

Clone repository:

```bash
git clone https://github.com/OakJustify/Gas-Melon.git
cd Gas-Melon
```

### Build dengan g++

```bash
g++ -std=c++17 -Wall -Wextra -O2 src/main.cpp -o gas-melon
```

### Build dengan CMake

```bash
cmake -S . -B build
cmake --build build
```

> Catatan: perintah build di atas mengasumsikan kode sumber berada di `src/main.cpp`. Sesuaikan bila struktur folder berubah.

---

## Cara Pakai

Jalankan program:

```bash
./gas-melon
```

Contoh alur pemakaian (akan mengikuti menu yang tersedia):

```
=== Gas Melon ===
1. Tambah penjualan
2. Lihat semua penjualan
3. Total pemasukan
4. Keluar
Pilih menu:
```

---

## Struktur Proyek

Rencana struktur folder:

```
Gas-Melon/
├── src/            # Kode sumber C++
├── include/        # Header (.hpp) bila ada
├── data/           # Data penjualan lokal (tidak di-commit)
├── docs/
│   └── assets/
│       └── jane-doe.jpg   # Banner / maskot proyek
├── tests/          # Unit test
├── README.md
├── LICENSE
└── .gitignore
```

---

## Roadmap

| Tahap | Target |
| ----- | ------ |
| 1 | Program CLI dasar: menu, input, output |
| 2 | Simpan & baca data dari file |
| 3 | Struktur kode modular (class/struct terpisah) |
| 4 | Build system (CMake) + unit test |
| 5 | Fitur laporan, stok, dan ekspor CSV |

---

## Kontribusi

Proyek ini terbuka untuk siapa saja, terutama untuk belajar. Langkah kontribusi:

1. Fork repository ini.
2. Buat branch baru: `git checkout -b fitur/nama-fitur`.
3. Commit perubahan: `git commit -m "feat: menambahkan fitur X"`.
4. Push ke branch: `git push origin fitur/nama-fitur`.
5. Buka Pull Request.

Mohon jaga gaya kode tetap konsisten dan sertakan penjelasan singkat pada setiap PR.

---

## Kredit Aset

Banner di atas adalah ilustrasi karakter **Jane Doe** dari game *Zenless Zone Zero*
(fan art, sumber: wallhaven). Hak cipta karakter dan karya seninya sepenuhnya milik
**HoYoverse** dan seniman aslinya. Gambar ini hanya dipakai sebagai maskot/dekorasi
non-komersial.

> Lisensi MIT proyek ini **hanya berlaku untuk kode sumber**, bukan untuk gambar di
> `docs/assets/`.

Kredit lengkap:

- Karakter Jane Doe — © HoYoverse (*Zenless Zone Zero*)
- Ilustrasi — karya seniman asli (didistribusikan via wallhaven)

## Lisensi

Kode sumber proyek ini dilisensikan di bawah [MIT License](LICENSE).

---

Dibuat dengan ❤️ dan C++ oleh [OakJustify](https://github.com/OakJustify).
