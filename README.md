# 📖 Buku Tamu Digital PST BPS Kabupaten Bulungan

[![GitHub repo](https://img.shields.io/badge/GitHub-bukutamu--6502-blue?logo=github)](https://github.com/bpskabbulungan/bukutamu-6502)
Platform **Buku Tamu Digital** ini dikembangkan untuk menggantikan proses manual di **Pelayanan Statistik Terpadu (PST) BPS Kabupaten Bulungan**.

Tujuan utama pengembangan:

- ✅ **Meningkatkan keamanan data pengunjung** (informasi tidak lagi terekspos di buku tamu fisik)
- ✅ **Mempercepat alur permintaan data** dengan formulir online & notifikasi otomatis
- ✅ **Mengurangi duplikasi kerja** serta mempercepat dokumentasi internal
- ✅ **Mendorong layanan satu pintu** dengan sistem digital terintegrasi

---

## 🏷️ Latar Belakang

Sebelum implementasi:

- Buku tamu masih **manual (fisik)** → keamanan data rendah (0%)
- Permintaan data dilakukan dengan **surat tercetak** → proses lama
- Pemanfaatan sistem layanan satu pintu rendah (~30%)

Sesudah implementasi **SIMPELANTIK (Sistem Pelayanan Statistik Terpadu Elektronik)**:

- Buku tamu berbasis digital dengan **validasi input** & integrasi ke **Google Spreadsheet/AppScript**
- Permintaan data dilakukan secara **online** dengan notifikasi cepat
- Pemanfaatan sistem layanan satu pintu meningkat signifikan

---

## 📂 Struktur Folder

```bash
bukutamu-6502/
│
├── assets/              # File gambar, ikon, dan aset pendukung
├── css/                 # File CSS untuk tampilan
│   └── style.css
├── js/                  # File JavaScript (validasi & interaksi form)
│   └── main.js
├── index.html           # Halaman utama Buku Tamu Digital
├── form.html            # Halaman permintaan data online
├── appscript.gs         # Script integrasi ke Google Spreadsheet
└── README.md            # Dokumentasi proyek
```

## ⚙️ Instalasi & Konfigurasi

Ikuti langkah berikut untuk menjalankan aplikasi **Buku Tamu Digital**:

### 1. Clone Repository

Unduh project dari GitHub dengan perintah:

```bash
git clone https://github.com/bpskabbulungan/bukutamu-6502.git
cd bukutamu-6502
```

### 2. Siapkan Google Spreadsheet

1. Login ke akun **Google Drive** Anda.
2. Klik **New > Google Spreadsheet** untuk membuat file baru.
3. Beri nama file, misalnya: `Buku Tamu PST BPS Bulungan`.
4. Tambahkan header kolom pada baris pertama, misalnya:
   - `Timestamp`
   - `Nama Lengkap`
   - `Instansi / Organisasi`
   - `Nomor Kontak`
   - `Tujuan Kunjungan`
   - `Keterangan`
5. Simpan Spreadsheet tersebut, karena akan digunakan untuk menampung seluruh data pengunjung.

### 3. Konfigurasi Google AppScript

1. Pada Spreadsheet yang sudah dibuat, buka menu **Extensions > App Script**.
2. Buat project baru, lalu salin kode dari file `appscript.gs` ke editor AppScript.
3. Klik **Save**.
4. Pilih menu **Deploy > New Deployment**.
5. Pada bagian **Select type**, pilih **Web App**.
6. Atur akses menjadi:
   - **Execute as:** Me
   - **Who has access:** Anyone with the link
7. Klik **Deploy**, lalu salin URL Web App yang dihasilkan.

### 4. Hubungkan Script dengan Aplikasi

1. Buka file `js/main.js` pada folder project.
2. Temukan variabel tempat URL Web App disimpan.
3. Ganti dengan URL Web App dari langkah sebelumnya.

   ```javascript
   const scriptURL = "PASTE_URL_APPSCRIPT_DI_SINI";
   ```

4. Simpan perubahan file.

### 5. Jalankan Aplikasi

- **Uji coba lokal:**

  Buka `index.html` langsung melalui browser (klik 2x file tersebut).

- **Produksi / resmi:**

  Upload seluruh project ke server internal BPS atau layanan hosting statis seperti **GitHub Pages** , **Vercel** , atau **Netlify** agar bisa diakses publik.
