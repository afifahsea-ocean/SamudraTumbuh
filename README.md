# SamudraTumbuh: Catatan Tumbuh Kembang Anak
by afh.dayitakama © 2026

Aplikasi web (PWA) untuk mencatat tumbuh kembang anak: pra kelahiran, data kelahiran, pertumbuhan, perkembangan,
vaksin, kunjungan dokter, foto (opsional), serta bacaan, vitamin, link, dan daftar perlengkapan newborn. Bisa untuk lebih dari satu anak,
backup & pulihkan lewat Google Drive, dan bisa dibuka di HP (Layar Utama) maupun laptop.

## Isi folder
| File | Fungsi |
|---|---|
| index.html | Seluruh aplikasi |
| config.js | Tempat Client ID Google (satu-satunya yang diisi sendiri) |
| manifest.webmanifest | Info aplikasi untuk Layar Utama |
| sw.js | Agar tetap bisa dibuka tanpa internet |
| icon-180/192/512.png | Ikon |

## Langkah pemasangan

### A. Taruh di GitHub Pages
1. Buka github.com, login, klik **New repository**. Nama: `samudratumbuh`, pilih **Public**, klik Create.
2. Klik **uploading an existing file**, tarik semua file di folder ini, klik **Commit changes**.
3. Buka **Settings → Pages**. Di "Branch" pilih `main` dan folder `/ (root)`, klik **Save**.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://USERNAME.github.io/samudratumbuh/`

### B. Buat Client ID Google (untuk backup)
1. Buka console.cloud.google.com, buat **New Project** (nama bebas), atau pakai project yang sudah ada.
2. **APIs & Services → Library**, cari **Google Drive API**, klik **Enable**.
3. **OAuth consent screen**: pilih External, isi nama aplikasi dan email, simpan. Di **Test users** tambahkan emailmu sendiri.
4. **Credentials → Create credentials → OAuth client ID**, jenis **Web application**.
   - Authorized JavaScript origins: `https://USERNAME.github.io`
   - Authorized redirect URIs: `https://USERNAME.github.io/samudratumbuh/` (garis miring di akhir wajib; huruf besar/kecil harus sama persis dengan nama repository)
5. Salin **Client ID** (berakhiran `.apps.googleusercontent.com`).
6. Di GitHub, buka `config.js` → ikon pensil → tempel di antara tanda kutip → **Commit changes**.

### C. Pasang di HP dan laptop
- **iPhone**: buka alamat aplikasi di Safari → Bagikan → **Tambahkan ke Layar Utama**.
- **Android**: Chrome → menu ⋮ → **Instal aplikasi**.
- **Laptop**: buka alamat yang sama di Chrome/Edge/Safari; di Chrome/Edge ada ikon Install di kolom alamat.

### D. Pakai
Beranda punya lima bagian: **Anak**, **Bacaan**, **Vitamin**, **Link**, **Perlengkapan**.

**Data setiap anak** (ketuk kartu anak, geser tab ke samping):
- **Ringkasan**: usia, ukuran terakhir, vaksin berikutnya, kontrol dokter berikutnya.
- **Pra kelahiran**: HPHT (HPL dihitung otomatis), kontrol kehamilan ke-1, ke-2, dst. (tanggal, lokasi, dokter, biaya, hasil), vitamin yang diminum selama hamil, dan treatment (USG, senam hamil, dll.), dengan total biaya.
- **Kelahiran**: arti nama, tanggal dan jam lahir, cara persalinan, tempat, dokter/bidan, biaya persalinan, berat/panjang/lingkar kepala lahir, catatan tambahan.
- **Pertumbuhan**: berat, tinggi, lingkar kepala, dan tanggal ukur, dengan grafik berat dan tinggi.
- **Perkembangan**: catatan hal baru yang bisa dilakukan anak, lengkap dengan tanggal dan usia.
- **Vaksin**: 30 vaksin terisi sesuai usia (Kemenkes dan IDAI). Isi tanggal, dokter, tempat, biaya, dan catatan; status Sudah, Segera, atau Terlewat.
- **Dokter**: kunjungan (keluhan, diagnosis, obat, biaya) dan tanggal kontrol berikutnya.
- **Foto**: opsional, dengan tanggal dan keterangan.

**Bagian umum**:
- **Bacaan**: unggah foto halaman buku, gambar, infografis, atau PDF (maks. 4 MB), atau simpan link.
- **Vitamin**: ringkasan vitamin kehamilan dan vitamin anak yang umum direkomendasikan, plus catatan sendiri (dosis, saran dokter).
- **Link**: kumpulan link referensi per kategori.
- **Perlengkapan**: daftar perlengkapan newborn (jenis, merk, harga, jumlah, toko, link), ketuk lingkaran ✓ untuk menandai sudah dibeli. Total rencana dan sisa anggaran dihitung otomatis.

**Backup dan unduh**
- ⚙️ → Backup sekarang (pertama kali diminta login Google dan centang izin Drive). Setelah itu backup otomatis tiap ada perubahan, termasuk data umum dan file bacaan.
- ⚙️ → Pulihkan dari Google Drive di HP/laptop baru.
- Tanpa Google: ⚙️ → Ekspor / Impor file `.json`.
- ⚙️ → Unduh semua data ke Excel (.xls) atau Word (.doc), tanpa foto dan file.

## Catatan teknis
- Data lokal ada di IndexedDB per perangkat/browser; HP dan laptop tidak sinkron otomatis, tapi bisa saling pulihkan lewat backup.
- Foto dikecilkan maks. 1000 px (JPEG 75%); foto profil 600 px. File backup: `samudratumbuh-backup.json`. Izin Google hanya `drive.file`.
- Ringkasan vitamin dan jadwal vaksin hanya pengingat umum. Ikuti saran dokter, bidan, atau buku KIA.
- File bacaan ikut tersimpan di data aplikasi dan backup; jangan terlalu banyak PDF besar agar backup tetap ringan.
- Setelah mengubah file, naikkan versi `CACHE` di `sw.js` (mis. `samudratumbuh-v4`).
- Jika nama repository bukan `samudratumbuh`, ganti redirect URI di Google Cloud sesuai alamat barunya.

## Riwayat versi
- 1.2.0: tambah Pra kelahiran, Kelahiran (arti nama, cara persalinan, biaya), Dokter; vaksin dengan dokter dan biaya; grafik tinggi; bagian umum Bacaan, Vitamin, Link, Perlengkapan newborn. Data lama tetap terbaca.
- 1.2.0: data kelahiran lengkap (tempat, jenis persalinan, biaya), dokter/tempat/biaya per vaksin, tab Kunjungan dokter, rekap biaya, ekspor ikut diperbarui. Data lama tetap aman.
- 1.1.0: tema warna biru pastel.
- 1.0.0: versi pertama.
