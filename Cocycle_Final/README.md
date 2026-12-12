<div align="center">

<img src="assets/banner.png" alt="CoCycle Banner" width="100%" />

# 🌱 CoCycle — Eat Smart, Waste Less!

**Platform marketplace penyelamat makanan berlebih (*food surplus*) dan donasi pangan berbasis web yang menghubungkan mitra bisnis kuliner dengan konsumen untuk mengurangi limbah makanan (*food waste*).**

[![PHP](https://img.shields.io/badge/PHP-^8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.2-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![MySQL / SQLite](https://img.shields.io/badge/Database-MySQL%20%7C%20SQLite-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

## 📑 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Preview & Demo](#-preview--demo)
- [Fitur Utama](#-fitur-utama)
- [Tech Stack & Arsitektur](#-tech-stack--arsitektur)
- [Struktur Direktori](#-struktur-direktori)
- [Prasyarat & Panduan Instalasi](#-prasyarat--panduan-instalasi)
- [Konfigurasi Environment Variables](#-konfigurasi-environment-variables)
- [Panduan Penggunaan & Endpoint](#-panduan-penggunaan--endpoint)
- [Pengujian & Verifikasi](#-pengujian--verifikasi)
- [Troubleshooting](#-troubleshooting)
- [Kontribusi & Lisensi](#-kontribusi--lisensi)

---

## 🌍 Tentang Proyek

### Latar Belakang Masalah
Setiap hari, banyak toko makanan, restoran, dan pelaku usaha kuliner menghasilkan makanan berlebih (*surplus food*) yang masih layak konsumsi namun tidak terjual. Di sisi lain, konsumen mencari opsi pangan berkualitas dengan harga lebih terjangkau, sementara limbah makanan yang terbuang ikut menyumbang emisi gas rumah kaca dan pemborosan sumber daya.

### Tujuan Utama
**CoCycle** dibangun untuk menjembatani kesenjangan tersebut melalui ekosistem digital yang memungkinkan:
1. **Penyelamatan Makanan Berlebih**: Mitra kuliner dapat menjual produk pangan berlebih sebelum kedaluwarsa dengan pengelolaan stok dan pesanan yang terstruktur.
2. **Donasi Pangan & Pelacakan Dampak**: Pengguna dapat menyalurkan donasi pangan ke komunitas lingkungan mitra serta memantau estimasi pengurangan limbah (kg) dan emisi CO₂ yang berhasil dicegah.
3. **Ekosistem Dua Peran Terintegrasi**: Memisahkan alur pengalaman **Customer** dan **Partner** secara aman dengan sistem dompet mitra, analitik penjualan, serta fitur *live chat*.

### Target Pengguna
- **Customer (Konsumen)**: Individu atau mahasiswa/masyarakat umum yang ingin membeli makanan segar/surplus dengan harga hemat, berdonasi ke komunitas lingkungan, dan melacak kontribusi dampak ekologisnya.
- **Partner (Mitra Toko / Kuliner)**: Pemilik toko makanan, kafe, atau restoran yang ingin mengurangi *food waste*, menjangkau pelanggan baru, memantau performa penjualan, dan mengelola pencairan pendapatan.

---

## 🎬 Preview & Demo

<div align="center">

![CoCycle Demo](assets/demo.gif)

*Alur utama CoCycle: Landing Page, Marketplace Multi-Toko, Donasi & Impact Tracker, serta Dashboard Partner.*

</div>

| Landing Page & Autentikasi | Marketplace & Keranjang |
| :---: | :---: |
| ![Landing Page](assets/preview-landing.png) | ![Marketplace](assets/preview-marketplace.png) |
| **Donasi & Impact Tracker** | **Dashboard & Analitik Partner** |
| ![Impact Tracker](assets/preview-impact.png) | ![Partner Dashboard](assets/preview-partner.png) |

> [!TIP]
> Letakkan aset gambar/GIF dokumentasi Anda di folder `Cocycle_Final/assets/` (atau sesuaikan path pada tabel di atas) agar tampil otomatis di halaman repositori GitHub.

---

## ✨ Fitur Utama

### 👤 Autentikasi & Manajemen Peran
- **Registrasi & Login Multi-Role**: Mendukung pendaftaran sebagai `customer` atau `partner` (dengan input nama toko khusus partner dan unggah foto profil) serta proteksi *rate limiting* (`throttle:10,1`).
- **Isolasi Akses Berbasis Role (`RequireRole`)**: Middleware khusus memastikan pengguna hanya mengakses rute sesuai perannya; akses lintas peran otomatis diarahkan ke dashboard aktif disertai notifikasi.
- **Reset Kata Sandi via Email**: Menggunakan Laravel Password Broker (`/forgot-password` & `/reset-password/{token}`) dengan *rate limiting* (`throttle:5,1`).
- **Inisialisasi Toko & Katalog Awal Otomatis**: Setiap partner baru otomatis dibuatkan entitas toko (`stores`) dan 7 produk awal dari `database/data/starter-products.json` melalui layanan `PartnerStarterCatalog`.

### 🛒 Marketplace & Transaksi (Customer)
- **Katalog Multi-Toko Terkelompok**: Menampilkan produk aktif dari toko partner dengan filter kategori, pencarian kata kunci (`search`), dan filter nama toko (`resto`). Produk identik dari beberapa toko digabungkan dalam satu kartu agar pelanggan dapat memilih toko penjual secara eksplisit.
- **Keranjang Belanja Transaksional**: Operasi tambah, ubah kuantitas, dan hapus item dilengkapi penguncian baris database (`lockForUpdate`) untuk menjaga akurasi stok.
- **Checkout Multi-Toko Otomatis**: Mengelompokkan item keranjang berdasarkan `store_id`, menerbitkan nomor invoice unik (`INV-<UUID>`), mencadangkan stok (`stock_reserved`), serta memperbarui `stock` dan `sold_count` secara atomik.
- **Manajemen Profil Pelanggan**: Pembaruan data diri (`username`, `fullname`, `phone`, `address`) dan unggah foto profil secara asinkron (AJAX/JSON).

### 💚 Donasi Pangan & Impact Tracker
- **Katalog Donasi Bilingual**: Menyediakan item pangan (`FoodItem`) dengan filter kategori dwibahasa (`Makanan`, `Sayur`/`Vegetable`, `Buah`/`Fruit`) dan pencarian nama.
- **Keranjang & Checkout Donasi**: Pengelolaan keranjang donasi berbasis *session* (`donation_cart`) dengan pilihan komunitas tujuan (**Greenpeace Indonesia** atau **Bank Sampah Induk**) dan metode pembayaran simulasi lokal (`E-Wallet` / `Transfer Bank`).
- **Pelacakan Dampak Otomatis (`ImpactTracking`)**: Setiap donasi otomatis menghitung estimasi hasil olahan (*Kompos / Pakan Ternak* `0.4 kg/qty`), pengurangan emisi CO₂ (`0.2 kg/qty`), dan pengurangan limbah (`0.5 kg/qty`).
- **Gamifikasi Poin, Level & Grafik**: Mengonversi total donasi menjadi poin (`1 poin / Rp1.000`), mengelompokkan pengguna ke 5 tingkatan (*Pemula*, *Kebaikan Baru*, *Pemberi Aktif*, *Penolong Lingkungan*, *Pemimpin Gerakan*), dan menampilkan grafik donasi bulanan.

### 🏪 Dashboard, Pesanan & Keuangan (Partner)
- **Manajemen Produk (CRUD)**: Tambah, ubah, dan nonaktifkan/hapus produk lengkap dengan unggah gambar (`public/photos/products`). Produk yang sudah memiliki riwayat transaksi dinonaktifkan (`inactive`) alih-alih dihapus permanen.
- **Alur Status Pesanan Tervalidasi**: Partner dapat memperbarui status pesanan sesuai transisi yang diizinkan (`Preparing` → `Ready` / `Cancelled`, `Ready` → `Completed` / `Cancelled`). Pembatalan pesanan otomatis mengembalikan stok yang dicadangkan.
- **Dompet Mitra & Bagi Hasil Otomatis (`PartnerWallet`)**: Saat pesanan berstatus `Completed`, sistem otomatis mengkreditkan **90%** nilai pesanan ke saldo partner (potongan biaya aplikasi **10%**) dengan pencatatan idempoten di `partner_wallet_transactions`.
- **Pengajuan Penarikan Dana (`PartnerWithdrawalController`)**: Partner dapat mengajukan pencairan saldo ke rekening bank (`pending`, saldo ditahan sementara) atau membatalkannya untuk mengembalikan saldo.
- **Analisis Bisnis & Profil Toko**: Ringkasan pendapatan kotor (*gross*), jumlah pesanan selesai, komisi aplikasi, pendapatan bersih (*net*), serta pengaturan profil & logo toko.

### 💬 Live Chat Customer ↔ Partner
- **Komunikasi Dua Arah Real-Time (AJAX)**: Pelanggan dan partner dapat mencari kontak lawan peran, melihat daftar percakapan terakhir, membaca riwayat pesan, dan mengirim pesan secara langsung melalui endpoint JSON.

---

## 🛠 Tech Stack & Arsitektur

| Teknologi | Kategori | Fungsi di Proyek |
| :--- | :--- | :--- |
| **PHP 8.2+** | Bahasa Pemrograman | Bahasa utama sisi server (*backend*) untuk logika bisnis dan controller |
| **Laravel 12** | Web Framework | Routing, ORM Eloquent, autentikasi, validasi, migrasi, dan Blade templating |
| **MySQL / MariaDB / SQLite** | Database | Penyimpanan relasional data pengguna, toko, produk, pesanan, donasi, wallet, dan pesan (SQLite `:memory:` untuk pengujian) |
| **Blade Templates** | View Engine | 25 template antarmuka pengguna yang terhubung langsung dengan controller Laravel |
| **Bootstrap 5.3.2 & jQuery 3.6.0** | UI & Interaktivitas | Tata letak responsif dan manipulasi DOM (bundle JS di-host lokal di `public/vendor/`) |
| **Tailwind CSS v4 & Vite 7** | Styling & Bundler | Kompilasi aset modern (`resources/css/app.css`, `resources/js/app.js`) via `laravel-vite-plugin` |
| **Chart.js & Font Awesome 6** | Visualisasi & Ikon | Grafik donasi bulanan/analitik serta ikon antarmuka |
| **PHPUnit 11 & Playwright** | Pengujian | Pengujian fitur backend terisolasi (`CoCycleFlowsTest`) dan skrip verifikasi alur browser di `tools/` |

### Diagram Alur Sistem

```mermaid
flowchart TB
    subgraph Client["🌐 Client Browser (Blade + Bootstrap + jQuery + Vite)"]
        Landing["Landing Page (/)"]
        CustUI["Customer UI\n(/home, /marketplace, /cart, /donation, /chat)"]
        PartUI["Partner UI\n(/partner/home, /products, /orders, /withdrawal, /chat)"]
    end

    subgraph Middleware["🛡️ Middleware & Auth"]
        Auth["Laravel Session Auth\n+ Rate Limiter"]
        Role["RequireRole\n(customer | partner)"]
    end

    subgraph Backend["⚙️ Laravel 12 Controllers & Services"]
        MarketCtrl["MarketplaceController & CartController"]
        DonCtrl["DonationController, DonationCartController & ImpactController"]
        PartCtrl["PartnerController, PartnerOrderController & PartnerAnalysisController"]
        WalletSvc["PartnerWallet & PartnerWithdrawalController\n(90% Partner / 10% App Fee)"]
        StarterSvc["PartnerStarterCatalog\n(7 Produk Awal)"]
        ChatCtrl["PartnerChatController"]
    end

    subgraph DB["🗄️ Database (MySQL / SQLite)"]
        Tables[("users, stores, products,\ncart, orders, order_items,\nfood_items, donations, impact_trackings,\npartner_wallet_transactions, messages")]
    end

    Landing --> Auth
    CustUI --> Auth --> Role
    PartUI --> Auth --> Role
    Role --> MarketCtrl & DonCtrl & ChatCtrl
    Role --> PartCtrl & WalletSvc & StarterSvc
    MarketCtrl & DonCtrl & PartCtrl & WalletSvc & StarterSvc & ChatCtrl --> Tables
```

---

## 📁 Struktur Direktori

<details>
<summary><strong>Klik untuk melihat struktur folder dan file utama proyek</strong></summary>

```text
Cocycle_Final/
├── app/
│   ├── Http/
│   │   ├── Controllers/          # Controller Auth, Customer, Marketplace, Cart, Donation, Impact, Partner, Chat, Profile
│   │   └── Middleware/
│   │       └── RequireRole.php   # Pembatasan akses & redirect otomatis sesuai role (customer/partner)
│   ├── Models/                   # Model Eloquent (User, Store, Product, Cart, Order, OrderItem, FoodItem, Donation, dll.)
│   ├── Providers/                # AppServiceProvider
│   ├── Services/
│   │   ├── PartnerStarterCatalog.php  # Inisialisasi toko & 7 produk awal untuk partner baru
│   │   └── PartnerWallet.php          # Rekonsiliasi & pengkreditan saldo 90% saat order Completed
│   └── Support/
│       └── AssetPath.php         # Helper resolusi path aset lokal yang aman
├── bootstrap/
│   └── app.php                   # Konfigurasi routing, alias middleware 'role', dan handling TokenMismatchException (419)
├── config/                       # Konfigurasi standar Laravel (app, auth, database, session, mail, dll.)
├── database/
│   ├── data/
│   │   └── starter-products.json # Snapshot 7 produk awal untuk toko partner
│   ├── migrations/               # Skema tabel Laravel, users, legacy tables, messages, wallet transactions
│   └── seeders/                  # DatabaseSeeder & PartnerSeeder
├── public/
│   ├── assets/                   # Gambar statis, logo, video landing, dan folder upload profile_pics/
│   ├── css/                      # Stylesheet kustom (style.css, donation.css, katalog.css, partner-theme.css, dll.)
│   ├── vendor/                   # jQuery 3.6.0 & Bootstrap 5.3.2 JS lokal (tanpa ketergantungan CDN JS)
│   └── index.php                 # Entry point aplikasi web Laravel
├── resources/
│   ├── css/app.css               # Entry CSS Tailwind v4 untuk Vite
│   ├── js/app.js                 # Entry JS untuk Vite
│   └── views/                    # 25 template Blade (welcome, auth, customer, marketplace, cart, donation, partner, layouts)
├── routes/
│   ├── web.php                   # Seluruh definisi route web & endpoint JSON/AJAX
│   └── console.php               # Artisan command kustom (cocycle:starter-products)
├── tests/
│   ├── Feature/CoCycleFlowsTest.php  # Pengujian end-to-end alur autentikasi, marketplace, donasi, wallet, dan chat
│   └── Unit/ExampleTest.php
├── tools/                        # Skrip utilitas & verifikasi browser Playwright (.mjs & .php)
├── .env.example                  # Template konfigurasi environment variables
├── artisan                       # CLI Laravel
├── cocycle2.sql                  # Snapshot dump skema & data awal MySQL
├── composer.json                 # Dependensi PHP & script Composer (setup, dev, test)
├── package.json                  # Dependensi Node.js & script Vite (dev, build)
├── phpunit.xml                   # Konfigurasi PHPUnit (SQLite :memory:)
└── vite.config.js                # Konfigurasi Vite + Laravel Vite Plugin + Tailwind CSS
```

</details>

---

## 🚀 Prasyarat & Panduan Instalasi

### Prasyarat Sistem
Pastikan perangkat Anda telah terpasang:
- **PHP** `>= 8.2` (disarankan PHP 8.2–8.4) dengan ekstensi: `fileinfo`, `mbstring`, `openssl`, `pdo_mysql` (atau `pdo_sqlite`), `tokenizer`, `xml`, dan `curl`.
- **Composer** `2.x`
- **Node.js** `20.19+` atau `22.12+` dan **npm**
- **MySQL 8+ / MariaDB** (atau **SQLite** untuk pengujian cepat lokal)
- **Server SMTP** *(opsional)*: Hanya diperlukan jika ingin menguji pengiriman email tautan reset kata sandi.

### Langkah Instalasi dari Nol

#### 1. Clone Repositori & Masuk ke Folder Proyek
```bash
git clone <url-repositori-anda> Cocycle
cd Cocycle/Cocycle_Final
```

#### 2. Instal Dependensi Backend & Frontend
```bash
composer install
npm install
```

#### 3. Konfigurasi Environment (`.env`)
Salin file `.env.example` menjadi `.env`, lalu buat *application key*:

**PowerShell (Windows):**
```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
php artisan key:generate
```

**Bash (Linux/macOS):**
```bash
cp -n .env.example .env
php artisan key:generate
```

> [!IMPORTANT]
> Jangan menjalankan `php artisan key:generate` ulang pada instalasi yang sudah berjalan karena akan membatalkan cookie dan sesi terenkripsi pengguna.

#### 4. Siapkan Database & Jalankan Migrasi

**Opsi A — Menggunakan MySQL / MariaDB (Direkomendasikan untuk Data Katalog Lengkap):**
1. Buat database kosong baru di MySQL (misalnya `cocycle_db`).
2. *(Opsional)* Jika ingin memakai data katalog kampus awal dari snapshot, impor file `cocycle2.sql` ke database kosong tersebut.
3. Sesuaikan konfigurasi `DB_*` di file `.env`, lalu jalankan migrasi untuk menambahkan tabel sistem Laravel, `messages`, `password_reset_tokens`, dan `partner_wallet_transactions`:

```bash
php artisan migrate --force
```

**Opsi B — Menggunakan SQLite (Cepat untuk Lokal):**
Pastikan `DB_CONNECTION=sqlite` aktif di `.env`, buat file database jika belum ada, lalu jalankan migrasi:
```bash
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
php artisan migrate --force
```

> [!WARNING]
> Pada database yang sudah berisi data pengguna atau transaksi nyata, **cukup jalankan `php artisan migrate --force`**. Jangan menjalankan `migrate:fresh`, `migrate:refresh`, atau `db:wipe` agar data tidak terhapus.

#### 5. Menjalankan Aplikasi

**Mode Development (Hot Reload):**
Anda dapat menjalankan seluruh proses sekaligus menggunakan script Composer:
```bash
composer run dev
```
Atau jalankan di dua terminal terpisah:
```bash
# Terminal 1 - Server Laravel
php artisan serve

# Terminal 2 - Vite Dev Server
npm run dev
```
Akses aplikasi melalui [http://127.0.0.1:8000](http://127.0.0.1:8000).

**Mode Production:**
Build aset frontend dan optimalkan cache konfigurasi Laravel:
```bash
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
Pastikan web server (Nginx/Apache) diarahkan ke direktori `Cocycle_Final/public/` (*document root*), **bukan** root repositori.

---

## ⚙️ Konfigurasi Environment Variables

Berikut adalah daftar variabel konfigurasi pada `.env` (mengacu pada `.env.example`):

| Variabel | Status | Deskripsi Fungsi | Contoh Nilai |
| :--- | :---: | :--- | :--- |
| `APP_NAME` | Wajib | Nama aplikasi yang ditampilkan di judul halaman dan email | `CoCycle` |
| `APP_ENV` | Wajib | Lingkungan eksekusi aplikasi (`local`, `production`, `testing`) | `local` |
| `APP_KEY` | Wajib | Kunci enkripsi aplikasi (dibuat via `php artisan key:generate`) | `base64:...` |
| `APP_DEBUG` | Wajib | Mengaktifkan tampilan detail error saat pengembangan (`false` di production) | `true` |
| `APP_URL` | Wajib | URL dasar aplikasi untuk pembuatan tautan & aset | `http://127.0.0.1:8000` |
| `DB_CONNECTION` | Wajib | Driver database yang digunakan (`mysql` atau `sqlite`) | `mysql` |
| `DB_HOST` | Opsional* | Alamat host server database (*wajib jika `DB_CONNECTION=mysql`*) | `127.0.0.1` |
| `DB_PORT` | Opsional* | Port koneksi database MySQL/MariaDB | `3306` |
| `DB_DATABASE` | Opsional* | Nama database MySQL atau path file SQLite | `cocycle_db` |
| `DB_USERNAME` | Opsional* | Username akses database MySQL | `root` |
| `DB_PASSWORD` | Opsional* | Kata sandi akses database MySQL | *(kosong atau password Anda)* |
| `SESSION_DRIVER` | Wajib | Penyimpanan sesi login pengguna (`database` atau `file`) | `database` |
| `SESSION_LIFETIME` | Opsional | Durasi masa aktif sesi tanpa aktivitas dalam menit (default: 480 = 8 jam) | `480` |
| `CACHE_STORE` | Opsional | Driver penyimpanan cache (`database`, `file`, `redis`) | `database` |
| `QUEUE_CONNECTION` | Opsional | Driver antrean job (`database`, `sync`, `redis`) | `database` |
| `FILESYSTEM_DISK` | Opsional | Disk penyimpanan file default (`local`, `public`) | `local` |
| `MAIL_MAILER` | Opsional | Driver pengiriman email (`log` untuk lokal, `smtp` untuk reset password nyata) | `log` |
| `MAIL_HOST` | Opsional | Host server SMTP untuk fitur reset kata sandi | `127.0.0.1` |
| `MAIL_PORT` | Opsional | Port server SMTP | `2525` |
| `MAIL_USERNAME` | Opsional | Username akun SMTP | `null` |
| `MAIL_PASSWORD` | Opsional | Kata sandi akun SMTP | `null` |
| `MAIL_FROM_ADDRESS` | Opsional | Alamat pengirim default pada email sistem | `hello@example.com` |
| `VITE_APP_NAME` | Opsional | Nama aplikasi yang diteruskan ke bundle frontend Vite | `"${APP_NAME}"` |

---

## 📖 Panduan Penggunaan & Endpoint

### Perintah CLI Berguna

```bash
# Menginisialisasi 7 produk awal pada semua toko partner lama yang masih kosong & tanpa riwayat pesanan
php artisan cocycle:starter-products

# Memeriksa status migrasi database
php artisan migrate:status

# Memeriksa daftar route terdaftar
php artisan route:list
```

### Daftar Endpoint Utama (`routes/web.php`)

#### 🔓 Publik & Autentikasi
| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/` | Halaman utama (*Landing Page*) CoCycle |
| `GET` | `/login` | Form login pengguna |
| `POST` | `/login` | Proses autentikasi & redirect sesuai role (`throttle:10,1`) |
| `GET` | `/register` | Form registrasi (`?role=customer` atau `?role=partner`) |
| `POST` | `/register` | Registrasi akun baru & inisialisasi toko jika partner (`throttle:10,1`) |
| `POST` | `/logout` | Keluar dari sesi aktif dan menginvalidasi token |
| `GET` / `POST` | `/forgot-password` | Halaman & pengiriman tautan reset kata sandi (`throttle:5,1`) |
| `GET` / `POST` | `/reset-password/{token}` | Form & eksekusi pembaruan kata sandi baru (`throttle:5,1`) |

#### 🛍️ Customer (`middleware: auth, role:customer`)
| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/home` | Dashboard beranda customer |
| `GET` | `/marketplace` | Katalog produk dengan filter `category`, `search`, dan `resto` |
| `GET` | `/cart` | Halaman keranjang belanja |
| `POST` | `/cart/add` | Menambah produk ke keranjang (JSON) |
| `POST` | `/cart/update` | Memperbarui kuantitas item di keranjang (JSON) |
| `POST` | `/cart/remove` | Menghapus item dari keranjang (JSON) |
| `POST` | `/cart/checkout` | Checkout multi-toko & pembuatan `Order` (JSON) |
| `GET` | `/donation` | Katalog item donasi pangan dengan filter kategori & pencarian |
| `POST` | `/donation/add` | Menambah item ke keranjang donasi (session) |
| `GET` / `POST` | `/donation/cart` | Melihat & memperbarui kuantitas keranjang donasi |
| `POST` | `/donation/checkout` | Checkout donasi ke komunitas & pencatatan `ImpactTracking` |
| `GET` | `/donation/impact` | Dashboard Impact Tracker, poin, level, dan grafik donasi |
| `GET` | `/donation/levels` | Informasi tingkatan level donatur |
| `GET` | `/profile/data` | Mengambil data profil customer (JSON) |
| `POST` | `/profile/update` | Memperbarui profil customer (JSON) |
| `POST` | `/profile/photo` | Mengunggah foto profil customer (JSON) |

#### 🏪 Partner (`middleware: auth, role:partner`)
| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/partner/home` | Dashboard partner (saldo dompet, pesanan terbaru, produk terlaris) |
| `GET` | `/partner/products` | Daftar produk milik toko partner |
| `GET` / `POST` | `/partner/products/create` · `/store` | Form & simpan produk baru |
| `GET` / `POST` | `/partner/products/{id}/edit` · `/update` | Form & perbarui produk |
| `DELETE` | `/partner/products/{id}/delete` | Hapus atau nonaktifkan produk |
| `GET` | `/partner/orders` | Daftar pesanan masuk ke toko partner |
| `GET` | `/partner/orders/{id}` | Detail item & informasi pesanan |
| `POST` | `/partner/orders/update-status` | Ubah status pesanan (`Ready`, `Completed`, `Cancelled`) & kredit saldo (JSON) |
| `GET` / `POST` | `/partner/profile` | Melihat & memperbarui profil serta logo toko |
| `GET` | `/partner/analysis` | Laporan pendapatan kotor, komisi 10%, dan pendapatan bersih |
| `GET` / `POST` | `/partner/withdrawal` | Halaman & pengajuan penarikan saldo partner |
| `POST` | `/partner/withdrawal/{id}/cancel` | Membatalkan pengajuan penarikan berstatus `pending` |

#### 💬 Live Chat (`role:customer` di `/chat/*` & `role:partner` di `/partner/chat/*`)
| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/chat` · `/partner/chat` | Halaman antarmuka chat |
| `GET` | `/chat/contacts` · `/partner/chat/contacts` | Daftar kontak percakapan terakhir (JSON) |
| `GET` | `/chat/search` · `/partner/chat/search` | Pencarian pengguna lawan peran berdasarkan `q` (JSON) |
| `GET` | `/chat/messages` · `/partner/chat/messages` | Riwayat pesan dengan `contact_id` tertentu (JSON) |
| `POST` | `/chat/send` · `/partner/chat/send` | Mengirim pesan baru ke `receiver_id` (JSON) |

---

## 🧪 Pengujian & Verifikasi

Pengujian otomatis Laravel menggunakan **SQLite `:memory:`** (dikonfigurasi di `phpunit.xml`) sehingga aman dijalankan tanpa menyentuh database MySQL lokal Anda:

```bash
# Menjalankan seluruh unit & feature test
composer run test
# atau
php artisan test --compact

# Memastikan seluruh template Blade terkompilasi tanpa error
php artisan view:cache

# Memastikan build produksi Vite berhasil
npm run build
```

---

## 🔧 Troubleshooting

<details>
<summary><strong>1. Error 419 / "Sesi form sudah kedaluwarsa" saat submit form</strong></summary>

- Hal ini terjadi jika token CSRF kedaluwarsa atau sesi telah habis (default 480 menit / 8 jam).
- Muat ulang halaman login atau periksa nilai `SESSION_LIFETIME` dan `SESSION_DRIVER` di `.env`, lalu restart server Laravel.

</details>

<details>
<summary><strong>2. Tidak bisa membuka halaman Customer dan Partner secara bersamaan di satu browser</strong></summary>

- Tab dalam satu browser berbagi cookie sesi yang sama.
- Gunakan **Incognito/Private Window** atau **Profil Browser terpisah** untuk login sebagai `customer` dan `partner` secara bersamaan.

</details>

<details>
<summary><strong>3. Tautan Reset Password tidak terkirim ke email</strong></summary>

- Secara default di `.env.example`, `MAIL_MAILER=log` menulis isi email ke `storage/logs/laravel.log`.
- Untuk mengirim email sungguhan, ubah `MAIL_MAILER=smtp` dan isi `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, serta `MAIL_PASSWORD`.

</details>

<details>
<summary><strong>4. Error "No application encryption key has been specified"</strong></summary>

- Jalankan `php artisan key:generate` pada folder `Cocycle_Final/` dan pastikan `APP_KEY` di `.env` sudah terisi.

</details>

<details>
<summary><strong>5. Tampilan CSS/JS Vite tidak termuat atau error manifest</strong></summary>

- Jalankan `npm run build` untuk menghasilkan `public/build/manifest.json`, atau pastikan `npm run dev` sedang aktif selama mode pengembangan.

</details>

---

## 🤝 Kontribusi & Lisensi

### Cara Berkontribusi
1. **Fork** repositori ini dan buat branch fitur baru (`git checkout -b fitur/nama-fitur`).
2. Pastikan kode mematuhi standar gaya Laravel (`./vendor/bin/pint`).
3. Jalankan `php artisan test --compact` dan `npm run build` untuk memastikan tidak ada regresi.
4. Ajukan **Pull Request** dengan deskripsi perubahan yang jelas.

### Lisensi
Proyek ini dilisensikan di bawah **MIT License** (mengacu pada deklarasi lisensi di `composer.json`).

---

<div align="center">
  Dibuat dengan 💚 untuk mengurangi <i>food waste</i> — <strong>CoCycle</strong>
</div>
