# SamudraTumbuh: Catatan Tumbuh Kembang Anak
by afh.dayitakama © 2026

Aplikasi web (PWA) untuk mencatat tumbuh kembang anak: data lahir (berat dan panjang badan lahir), perkembangan,
ukuran berat/tinggi dengan grafik, jadwal dan tanggal vaksin, serta foto (opsional). Bisa untuk lebih dari satu anak,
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
   - Authorized redirect URIs: `https://USERNAME.github.io/samudratumbuh/` (garis miring di akhir wajib)
5. Salin **Client ID** (berakhiran `.apps.googleusercontent.com`).
6. Di GitHub, buka `config.js` → ikon pensil → tempel di antara tanda kutip → **Commit changes**.

### C. Pasang di HP dan laptop
- **iPhone**: buka alamat aplikasi di Safari → Bagikan → **Tambahkan ke Layar Utama**.
- **Android**: Chrome → menu ⋮ → **Instal aplikasi**.
- **Laptop**: buka alamat yang sama di Chrome/Edge/Safari; di Chrome/Edge ada ikon Install di kolom alamat.

### D. Pakai
- **Anak baru**: nama, jenis kelamin, tanggal dan jam lahir, usia kehamilan, berat/panjang/lingkar kepala lahir, tempat dan kota lahir, dokter/bidan penolong, jenis persalinan (normal/sesar/vakum), biaya persalinan dan penanggungnya (pribadi/BPJS/asuransi), catatan persalinan. Foto opsional. Semua bisa diubah lagi lewat Ringkasan → Ubah data.
- **Ringkasan**: usia sekarang, data lahir, ukuran terakhir, kemajuan vaksin, dan vaksin berikutnya.
- **Perkembangan**: catat hal baru yang bisa dilakukan anak (tengkurap, duduk, kata pertama, dll.) lengkap dengan tanggal dan usia saat itu. Ada tombol saran cepat.
- **Ukuran**: catat berat, tinggi/panjang, dan lingkar kepala dari waktu ke waktu. Grafik berat badan muncul otomatis.
- **Vaksin**: 30 vaksin sudah terisi sesuai usia (program Kemenkes dan anjuran IDAI). Tanggal jadwal dihitung dari tanggal lahir; ketuk vaksin untuk mengisi tanggal pemberian dan catatan. Status: Sudah, Segera, Terlewat. Vaksin lain bisa ditambah sendiri.
- **Kunjungan**: riwayat ke dokter (kontrol, sakit, IGD, rawat inap): tanggal, keluhan/diagnosis, dokter, tempat, obat, dan biaya.
- **Foto**: galeri per anak, dengan tanggal dan keterangan.
- **Backup**: ⚙️ → Backup sekarang (pertama kali diminta login Google dan centang izin Drive). Setelah itu backup otomatis tiap ada perubahan.
- **Pulihkan** (HP/laptop baru): ⚙️ → Pulihkan dari Google Drive.
- **Tanpa Google**: ⚙️ → Ekspor / Impor file `.json`.
- **Unduh semua data**: ⚙️ → Excel (.xls) atau Word (.doc), tanpa foto.

## Catatan teknis
- Data lokal ada di IndexedDB per perangkat/browser; HP dan laptop tidak sinkron otomatis, tapi bisa saling pulihkan lewat backup.
- Foto dikecilkan maks. 1000 px (JPEG 75%); foto profil 600 px. File backup: `samudratumbuh-backup.json`. Izin Google hanya `drive.file`.
- Jadwal vaksin hanya pengingat umum. Ikuti jadwal dari dokter anak, bidan, atau buku KIA.
- Setelah mengubah file, naikkan versi `CACHE` di `sw.js` (mis. `samudratumbuh-v4`).
- Jika nama repository bukan `samudratumbuh`, ganti redirect URI di Google Cloud sesuai alamat barunya.

## Riwayat versi
- 1.2.0: data kelahiran lengkap (tempat, jenis persalinan, biaya), dokter/tempat/biaya per vaksin, tab Kunjungan dokter, rekap biaya, ekspor ikut diperbarui. Data lama tetap aman.
- 1.1.0: tema warna biru pastel.
- 1.0.0: versi pertama.
