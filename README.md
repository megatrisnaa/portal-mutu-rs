# Portal Informasi Mutu RS · Prototipe UTAMA v2

Prototipe interaktif Portal Informasi Mutu Rumah Sakit (Kemenkes RI) untuk iframe di keslan.kemkes.go.id/reputasirs. `index.html` menampilkan halaman Reputasi Rumah Sakit (bingkai situs Ditjen Kesehatan Lanjutan) dengan prototipe di dalam iframe 1076 × 765; prototipenya sendiri ada di `app.html` (tanpa dependensi), ditambah foto ilustrasi di folder `img/`.

> **Semua angka adalah data simulasi** dan belum terhubung ke SATUSEHAT atau RS Online. Portal tidak menentukan RS "terbaik".

## Cara membuka

- Buka `index.html` (dengan bingkai halaman) atau `app.html` (prototipe saja) langsung di browser, atau
- aktifkan GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/root`).

Rute di `app.html`: `#cari` (default), `#detail`, `#bandingkan`.

## Isi prototipe

- **Cari RS**
  - Pencarian nama RS dan lokasi acuan.
  - Chip filter Jarak, Akreditasi, dan Kepuasan.
  - Panel samping "Semua filter" (Lainnya) dengan text input dropdown: Jarak, Akreditasi, Kepuasan pasien, Kepemilikan, dan Jenis RS.
  - Jumlah RS dan Urutkan yang sticky di atas daftar.
  - Peta yang bisa digeser dan di-zoom.
  - Cart perbandingan full width (maks. 3 RS) di bawah filter.
- **Detail RS**
  - Tombol Kembali dan cart perbandingan yang sticky.
  - Ringkasan mutu (akreditasi, kepuasan pasien, kepemilikan).
  - Ketersediaan tempat tidur (SIRANAP), galeri foto, dan kontak.
  - Indikator Nasional Mutu yang bisa dibuka-tutup, termasuk tampilan saat INM belum tersedia.
- **Perbandingan RS**
  - Kartu RS terpilih (foto, nama, Lihat Detail, hapus).
  - Baris "Rumah Sakit" di setiap bagian.
  - Perbandingan informasi dasar, akreditasi dan kepuasan pasien, kontak, dan INM.

## Desain

Font Poppins. Komponen mengikuti design system di canvas (Button, Text Input, Dropdown, Selectable Chip).
