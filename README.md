# TumbuhKembang: Catatan Tumbuh Kembang Anak
Aplikasi web (PWA) untuk mencatat data anak: berat/panjang/lingkar kepala lahir, pengukuran berkala dengan grafik berat badan,
catatan perkembangan (tengkurap, duduk, kata pertama, dll, foto opsional), dan daftar vaksin dengan tanggal lengkap.
Bisa dipasang di Layar Utama HP dan dibuka di laptop lewat browser.

| File | Fungsi |
|---|---|
| index.html | Seluruh aplikasi |
| manifest.webmanifest | Info aplikasi untuk Layar Utama |
| sw.js | Agar tetap bisa dibuka tanpa internet |
| icon-180/192/512.png | Ikon |

## Pemasangan
Sama seperti PelabuhanRasa, tapi tanpa Client ID Google.
1. GitHub: New repository (mis. `tumbuhkembang`, Public) → upload semua file → Settings → Pages → Branch `main` / root → Save.
2. Buka `https://USERNAME.github.io/tumbuhkembang/`.
3. iPhone: Safari → Bagikan → Tambahkan ke Layar Utama. Android: Chrome → ⋮ → Instal aplikasi. Laptop: ikon Install di kolom alamat.

## Catatan
- Data tersimpan di perangkat/browser itu saja. Cadangan: ⚙️ → Ekspor data (.json); pulihkan di perangkat lain: ⚙️ → Impor data.
- Foto dikecilkan maks. 900 px. Jadwal vaksin adalah acuan IDAI/Kemenkes; ikuti anjuran dokter atau bidan.
- Setelah mengubah file, naikkan versi `CACHE` di `sw.js`.
