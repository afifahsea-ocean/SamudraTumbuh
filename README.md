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
- **Anak baru**: nama, jenis kelamin, tanggal lahir, foto profil (opsional), catatan umum. Detail lainnya diisi di tab masing-masing.
- **Kehamilan**: HPHT (HPL dan usia kehamilan dihitung otomatis), catatan, dan kontrol kehamilan ke-1, ke-2, dst: tanggal, rumah sakit, dokter, biaya, foto USG (opsional), catatan.
- **Data Lahir**: hari lahir dan weton Jawa (otomatis, lengkap dengan neptu), jam lahir, arti nama, berat/panjang/lingkar kepala/lingkar dada, tempat dan kota, penolong, jenis persalinan, biaya dan penanggung, ciri-ciri khusus, catatan persalinan, keterangan lainnya, foto saat lahir (opsional).
- **Ringkasan**: hari dan weton lahir, usia sekarang, arti nama, HPL, ukuran terakhir, kemajuan vaksin, vaksin berikutnya, dan rekap biaya (kontrol kehamilan, persalinan, vaksin, kunjungan).
- **Perkembangan**: catat hal baru yang bisa dilakukan anak (tengkurap, duduk, kata pertama, dll.) lengkap dengan tanggal dan usia saat itu. Ada tombol saran cepat.
- **Tumbuh** (dulu Ukuran): catat berat, tinggi/panjang, dan lingkar kepala dari waktu ke waktu, boleh dengan foto. Grafik berat badan muncul otomatis.
- **Vaksin**: 30 vaksin sudah terisi sesuai usia (program Kemenkes dan anjuran IDAI). Tanggal jadwal dihitung dari tanggal lahir; ketuk vaksin untuk mengisi tanggal pemberian dan catatan. Status: Sudah, Segera, Terlewat. Vaksin lain bisa ditambah sendiri.
- **Kunjungan**: riwayat ke dokter (kontrol, sakit, IGD, rawat inap): tanggal, keluhan/diagnosis, dokter, tempat, obat, dan biaya.
- **Foto**: galeri per anak, dengan tanggal dan keterangan.
- **Pustaka** (tombol 📚 di pojok atas, di luar data anak): Vitamin kehamilan (per anak: trimester, vitamin, dosis), Vitamin anak (per anak: mulai/sampai usia, vitamin, dosis; yang sesuai usia sekarang diberi tanda), Bacaan (judul, link jika ada, unggah file buku jika ada), dan Perkap newborn (jenis, merek, harga, link).
- **Backup**: ⚙️ → Backup sekarang (pertama kali diminta login Google dan centang izin Drive). Setelah itu backup otomatis tiap ada perubahan.
- **Pulihkan** (HP/laptop baru): ⚙️ → Pulihkan dari Google Drive.
- **Tanpa Google**: ⚙️ → Ekspor / Impor file `.json`.
- **Unduh semua data**: ⚙️ → Excel (.xls) atau Word (.doc), tanpa foto.

## Catatan teknis
- Data lokal ada di IndexedDB per perangkat/browser; HP dan laptop tidak sinkron otomatis, tapi bisa saling pulihkan lewat backup.
- Foto dikecilkan maks. 1000 px (JPEG 75%); foto profil 600 px. File backup: `samudratumbuh-backup.json`. Izin Google hanya `drive.file`.
- Jadwal vaksin hanya pengingat umum. Ikuti jadwal dari dokter anak, bidan, atau buku KIA.
- File buku di Pustaka disimpan di perangkat itu saja (tidak ikut backup karena besar, maks. 30 MB per file). Judul, link, dan catatannya ikut backup; setelah pulihkan di perangkat baru, unggah ulang filenya.
- Setelah mengubah file, naikkan versi `CACHE` di `sw.js` (mis. `samudratumbuh-v3`).
- Jika nama repository bukan `samudratumbuh`, ganti redirect URI di Google Cloud sesuai alamat barunya.

## Riwayat versi
- 1.12.2: Kunjungan: untuk keperluan Sakit, yang berwarna biru adalah judul keluhannya.
- 1.12.1: Kunjungan: "Sakit" berwarna biru, nama dokter oranye; semua lampiran tampil (tidak lagi hanya 3) di bawah keterangan judul.
- 1.12.0: Kunjungan dokter: catatan dokter dan catatan obat dipisah, plus unggah foto/PDF (banyak file); ikut backup dan ZIP (folder "7 Kunjungan").
- 1.11.3: kolom berat (kg) punya tombol "," di sampingnya, untuk keyboard HP yang tidak menampilkan tanda koma.
- 1.11.2: kolom berat (kg) menerima koma desimal (3,2) di semua perangkat; keterangan konversi dihapus.
- 1.11.1: berat badan diisi dan ditampilkan dalam kg (berat lahir dan Tumbuh); data lama tetap aman.
- 1.11.1: berat di Tumbuh dan berat lahir diisi dalam gram, dengan konversi kg otomatis di bawah kolom (data lama tetap aman).
- 1.11.0: judul vaksin yang belum diberikan tebal berwarna kuning; tabel acuan jadwal imunisasi IDAI (ringkasan edisi 2027) di bawah daftar Vaksin.
- 1.10.0: setiap foto yang dipilih atau baru diambil dari kamera bisa diatur dulu: geser, zoom, putar, dan potong (Asli, 1:1, 4:3, 3:4, 16:9). Ada pilihan "Pakai asli" dan "Batal".
- 1.9.5: tabel vitamin kehamilan dibalik: trimester di kolom (kiri ke kanan), vitamin di baris (atas ke bawah); gambar PNG ikut berubah.
- 1.9.4: tabel vitamin kehamilan bisa disimpan sebagai gambar PNG.
- 1.9.3: Pustaka → Vitamin kehamilan: tabel ringkas otomatis (vitamin x fase kehamilan) dengan centang, per anak.
- 1.9.2: vitamin kehamilan punya rentang trimester (dari - sampai).
- 1.9.1: vaksin bisa diberi foto/PDF (banyak file); ikut backup dan ZIP (folder "6 Vaksin").
- 1.9.0: foto dan PDF digabung dalam satu kolom "Foto / PDF" yang bisa diisi lebih dari satu file (kontrol kehamilan, data lahir, Tumbuh, Foto). Data lama otomatis terbaca dan tidak dihapus.
- 1.8.4: waktu pemberian ideal tampil di setiap vaksin yang punya jadwal, sudah diberikan maupun belum.
- 1.8.3: kolom Jadwal (usia bulan) dihapus dari form vaksin; jadwal bawaan tetap dipakai.
- 1.8.2: daftar Vaksin dikelompokkan menurut usia saat diberikan (otomatis dari tanggal); keterangan di bawah vaksin hanya waktu pemberian ideal.
- 1.8.1: Vaksin: usia saat diberikan dihitung otomatis dari tanggal lahir, plus usia ideal dan selisihnya dari jadwal.
- 1.8.0: ⚙️ → Semua foto & PDF (ZIP): semua file yang diunggah diunduh dalam satu ZIP, dipisah per anak dan per fitur (Profil, Kehamilan, Data Lahir, Tumbuh, Foto) plus file buku Pustaka di perangkat itu.
- 1.7.3: judul Perkembangan berwarna biru dengan font berbeda; daftar bernomor di Stimulasi/Perkembangan rata dengan baris lanjutan menjorok seperti Word.
- 1.7.2: judul catatan Perkembangan berupa "Perkembangan Usia x Bulan" (tanggal di baris kecil di bawahnya).
- 1.7.1: hasil pencarian Perkembangan menampilkan "Perkembangan usia xx bln".
- 1.7.0: Perkembangan punya kolom Stimulasi dan Perkembangan (dari-sampai tanggal, usia otomatis); kotak pencarian di data anak (semua fitur atau per fitur).
- 1.6.9: kategori Perkembangan bisa dipilih lebih dari satu.
- 1.6.8: catatan Perkembangan punya rentang tanggal (dari - sampai dengan) dan usia otomatis dalam bulan (0 bln, 1 bln, dst).
- 1.6.7: nama dan jadwal (usia dalam bulan) semua vaksin bisa diubah, dan vaksin bawaan pun bisa dihapus (untuk vaksin gabungan).
- 1.6.6: tombol Buka PDF, Ganti (ikon pensil), dan Hapus (ikon tempat sampah) sejajar dalam satu baris.
- 1.6.5: jika file sudah ada, form menampilkan Buka PDF, Ganti file, dan Hapus file (tanpa kolom Choose File).
- 1.6.4: hapus data/file memakai dua kali konfirmasi; PDF di daftar dan galeri Foto langsung terbuka saat diketuk (ubah lewat ikon ✎ di galeri).
- 1.6.4: konfirmasi hapus berupa dialog sendiri; hapus data dan hapus file diminta konfirmasi, hapus anak harus mengetik nama anak.
- 1.6.3: Data Lahir punya kolom lingkar dada (tampil di Data Lahir, Tumbuh, dan ekspor).
- 1.6.2: Ringkasan selalu menampilkan total biaya per kategori dan total keseluruhan.
- 1.6.1: kolom biaya dan harga otomatis memakai titik ribuan (9.000.000).
- 1.6.0: tampilan baru Pengaturan, tombol hapus berikon tempat sampah, tombol tutup silang di atas.
- 1.5.0: kontrol kehamilan punya kolom dokumen PDF tersendiri (hasil lab, surat dokter, dll.).
- 1.4.0: unggahan USG, data lahir, Tumbuh, dan galeri Foto kini menerima PDF selain gambar (maks. 5 MB per PDF, ikut backup). Data lama tetap aman.
- 1.3.0: tab Kehamilan (HPHT, kontrol kehamilan, foto USG), tab Data Lahir (hari dan weton Jawa, arti nama, ciri-ciri khusus, keterangan lainnya, foto lahir), Ukuran menjadi Tumbuh dengan foto opsional, Pustaka (vitamin kehamilan, vitamin anak, bacaan berupa link dan/atau file buku, perkap newborn). Data lama tetap aman.
- 1.2.0: data kelahiran lengkap (tempat, jenis persalinan, biaya), dokter/tempat/biaya per vaksin, tab Kunjungan dokter, rekap biaya, ekspor ikut diperbarui. Data lama tetap aman.
- 1.1.0: tema warna biru pastel.
- 1.0.0: versi pertama.
