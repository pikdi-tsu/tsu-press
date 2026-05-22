# <p align="center">️ TSU Press <br> Enterprise-Grade Campus Content Management System  </p>

---

**TSU Press** adalah platform Sistem Manajemen Konten (CMS) terpusat dan modern yang dirancang secara eksklusif untuk ekosistem **Universitas Tiga Serangkai (TSU)**.

Dibangun dengan arsitektur masa depan yang menitikberatkan pada keamanan, skalabilitas, dan efisiensi, TSU Press memfasilitasi setiap Fakultas dan Unit kerja di lingkungan kampus untuk mengelola portal berita, artikel, dan halaman informasinya masing-masing dalam satu ekosistem *codebase* yang solid.

Proyek ini merupakan bentuk dedikasi tim IT **PIKDI** dalam memadukan standar keamanan tradisional yang kokoh—melalui pemisahan struktur direktori inti (`sources`)—dengan antarmuka pengguna (UI/UX) mutakhir berbasis Filament.

---

## 🚀 Fitur Unggulan (Core Capabilities)

* 🏢 **Sistem Multi-Tenancy Independen:** Didukung oleh `stancl/tenancy`, sistem ini mengisolasi *database* setiap Fakultas (Tenant). Hal ini menjamin integritas data, privasi unit, dan kemudahan skalabilitas di masa depan.
* 🔐 **Integrasi SSO TSU Homebase:** Menghargai efisiensi pengguna dengan menyediakan jalur otentikasi tunggal (*Single Sign-On*). Sivitas akademika tidak perlu mengingat kredensial baru untuk mulai menulis dan mengelola konten.
* 🛡️ **Secured Directory Architecture:** Mengimplementasikan standar keamanan *hosting* tingkat lanjut dengan menyembunyikan *core files* Laravel di dalam folder `sources`, hanya mengekspos direktori `public` ke publik.
* 👥 **Advanced Access & Identity Management:** Dilengkapi dengan sistem hierarki *Role* dan *Permission* dinamis (Global vs Lokal) yang sangat presisi, memastikan setiap *user* hanya memiliki hak akses sesuai dengan wewenangnya.
* 📝 **Next-Gen Content Builder:** Menggunakan kombinasi *drag-and-drop page builder* (Fabricator), *rich text editor* mutakhir (Tiptap), dan manajemen aset visual (Curator) untuk pengalaman penulisan artikel yang profesional dan intuitif.
* 🔍 **Automated SEO & Indexing:** Struktur konten yang ramah mesin pencari, didukung oleh *generator sitemap* otomatis untuk memastikan publikasi kampus cepat terindeks oleh Google.

---

## 🛠️ Spesifikasi Teknologi (Tech Stack)

Sistem ini dikembangkan menggunakan teknologi *open-source* terbaik di kelasnya:

* **Core Framework:** Laravel 12
* **Admin Panel & UI:** Filament v3.3
* **Tenancy Engine:** Stancl Tenancy (^3.9)
* **Authorization:** Spatie Permission (^6.24) & Filament Shield
* **Content Management:** Filament Fabricator, Awcodes Curator, Tiptap Editor, Filament Peek
* **Marketing & SEO:** Laravel Filament SEO, Spatie Sitemap

---

## ⚙️ Panduan Instalasi Development (Local Environment)

Dikarenakan TSU Press menggunakan struktur direktori khusus (`sources`), ikuti langkah-langkah berikut untuk melakukan *setup* di lingkungan lokal:

### 1. Inisialisasi Repository
```bash
git clone [URL_REPO_TSU_PRESS] tsu-press
cd tsu-press
```

### 2. Instalasi Dependensi
Pastikan PHP (minimal v8.2) dan Composer sudah terkonfigurasi dengan baik.
```bash
composer install
npm install
```

### 3. Konfigurasi Environment
Salin *template* konfigurasi dan sesuaikan kredensial *database* Anda.
```bash
cp .env.example .env
php artisan key:generate
```
*(Catatan: Buat sebuah database utama yang kosong, misal `tsu_press_v2`, dan pastikan koneksi di `.env` sudah sesuai).*

### 4. Eksekusi Migrasi & Akses Aplikasi
Lakukan migrasi struktur *database* pusat dan jalankan *server* pengembangan.
```bash
php artisan migrate
php artisan serve
```

---

> *"Preserving the past through secure standards, innovating the future through seamless technology."*

**© 2026 PIKDI - Tiga Serangkai University | Developed by AncaSea & Team**
## 🛠️ Spesifikasi Teknis (Tech Stack)

- Framework Core: Laravel
- Architecture Pattern: Modular Monolith
- Database Interface: Eloquent ORM & yajra/laravel-datatables-oracle (Support MySQL & Oracle)
- Authentication: Custom Local Authentication (Session-based)
    - Pemisahan logika login untuk user internal (Dosen/Tendik) dan user eksternal (Mahasiswa).
- Frontend Stack:
    - Blade Templating Engine
    - Bootstrap 4 Ecosystem
    - AdminLTE Assets & Custom Components
    - Libraries: Select2, Summernote, SweetAlert2, Chart.js

## 🛣️ Roadmap Pengembangan

Proyek ini dikembangkan dengan peta jalan (roadmap) teknis sebagai berikut:

1. Phase 1 (Current): Struktur Modular Monolith, Autentikasi Lokal, Koneksi Database Langsung.
2. Phase 2: Refactoring Service Layer untuk persiapan abstraksi data.
3. Phase 3: Transisi ke Arsitektur berbasis API (Headless Readiness).

## ⚙️ Panduan Instalasi

Ikuti langkah berikut untuk mengatur lingkungan pengembangan lokal:
1. Clone & Install Dependencies Pastikan menjalankan dump-autoload agar namespace kustom pada folder sources/ terbaca.
```bash
git clone <repository_url>
composer install
composer dump-autoload
```
2. Konfigurasi Environment Salin file konfigurasi dan atur kredensial database (MySQL/Oracle).
```bash
cp .env.example .env
php artisan key:generate
```
3. Setup Database & Modules Pastikan modul diaktifkan dan migrasi dijalankan.
```bash
php artisan module:enable Admin Users System
php artisan migrate --seed
```
4. Menjalankan Aplikasi
```bash
 php artisan serve
```

## 📝 Catatan Pengembang

- Namespace: Semua logika inti berada di bawah namespace App\ (untuk sources/app) dan Modules\ (untuk sources/Modules).
- Assets: Aset publik dikelola secara manual di public/assets dan public/assetsku. Pastikan path aset di file Blade mengarah ke direktori yang benar.

---

<div style="text-align: center; font-weight: bold"> Pusat Informasi, Komunikasi dan Digital (PIKDI) <br> Tiga Serangkai University </div>