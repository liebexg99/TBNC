# 📖 Dokumentasi Lengkap Proyek: Landing Page Tefa Bakery & Coffee (TBNC)

> **Mata Kuliah:** Web Development & Application (WDA) — Semester 1  
> **Institusi:** Politeknik Negeri Jember (POLIJE)  
> **Unit Usaha:** Teaching Factory (TEFA) Bakery & Coffee  
> **Teknologi:** Pure HTML5, Modern CSS3 (Variables, Flexbox, Grid), Vanilla JavaScript (No Framework/Library External)

---

## 📑 Daftar Isi
1. [Ringkasan Proyek](#1-ringkasan-proyek)
2. [Latar Belakang & Tujuan](#2-latar-belakang--tujuan)
3. [Teknologi yang Digunakan](#3-teknologi-yang-digunakan)
4. [Kronologi & Tahapan Pengembangan (Awal s.d. Saat Ini)](#4-kronologi--tahapan-pengembangan-awal-sd-saat-ini)
5. [Struktur File & Arsitektur Direktori](#5-struktur-file--arsitektur-direktori)
6. [Fitur-Fitur Utama & Implementasi Teknis](#6-fitur-fitur-utama--implementasi-teknis)
   - 6.1 Splash Screen dengan Session Guard
   - 6.2 Navigasi & Footer Modular Berbasis Iframe
   - 6.3 Interactive Product Carousel (Desktop, Tablet, Mobile)
   - 6.4 Katalog Produk dengan Filter Kategori Instan
   - 6.5 Smooth Page Transition & Scroll Reveal (Intersection Observer)
   - 6.6 Halaman Tentang, Visi-Misi, & Integrasi Google Maps
7. [Design System & Design Tokens](#7-design-system--design-tokens)
8. [Panduan Menjalankan Proyek](#8-panduan-menjalankan-proyek)
9. [Panduan & Keterangan Foto/Tangkapan Layar (Screenshots)](#9-panduan--keterangan-fototangkapan-layar-screenshots)
10. [Kesimpulan & Pengembangan Selanjutnya](#10-kesimpulan--pengembangan-selanjutnya)

---

## 1. Ringkasan Proyek
**Tefa Bakery & Coffee Landing Page (TBNC)** adalah platform web profil dan katalog interaktif untuk unit Teaching Factory (TEFA) Bakery and Coffee di Politeknik Negeri Jember. 

Website ini dirancang untuk:
- Memperkenalkan identitas brand TEFA Bakery & Coffee kepada civitas akademika dan masyarakat umum.
- Menampilkan katalog produk roti segar (manis, gurih, dan tawar) beserta harga, deskripsi, dan direct call-to-action pemesanan.
- Menyediakan profil unit, filosofi, visi-misi pendidikan vokasi, jam operasional, dan lokasi fisik berbasis peta interaktif.

Website dibangun dengan pendekatan **Vanilla Web Standards** yang ringan, cepat dimuat tanpa build step, memiliki desain estetis bergaya artisanal bakery, serta responsif di berbagai ukuran layar (*mobile, tablet, desktop*).

---

## 2. Latar Belakang & Tujuan
### Latar Belakang
Politeknik Negeri Jember memiliki unit Teaching Factory yang memadukan proses pembelajaran mahasiswa vokasi dengan ekosistem bisnis nyata di bidang bakery dan coffee shop. Namun, promosi dan etalase digital produk masih terbatas. Diperlukan kehadiran web yang merepresentasikan mutu produk bakery rumahan bercita rasa premium.

### Tujuan
1. **Representasi Digital:** Menyediakan wadah informasi terpusat mengenai produk dan lokasi TEFA.
2. **User Experience yang Hangat:** Mengusung tema visual *warm bakery* (palet warna krem, terakota, cokelat mentega) yang nyaman bagi pengunjung.
3. **Penerapan Standar Clean Code:** Mengimplementasikan pemisahan berkas terstruktur, reusable components (header/footer), modular CSS menggunakan Design Tokens, dan script Vanilla JS yang efisien.

---

## 3. Teknologi yang Digunakan

| Kategori | Teknologi | Deskripsi Penggunaan |
|---|---|---|
| **Markup** | HTML5 Semantik | Menggunakan tag `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`, serta atribut aksesibilitas ARIA. |
| **Styling** | Modern CSS3 | CSS Variables (Design Tokens), Flexbox, CSS Grid, keyframe animations, `@media query` responsif. |
| **Tipografi** | Google Fonts | - **Lora** (Serif): Memberikan kesan elegan, artisanal, dan hangat pada heading.<br>- **Inter** (Sans-serif): Memberikan keterbacaan tinggi pada teks body dan elemen UI. |
| **Interaktivitas** | Vanilla JavaScript | Manipulasi DOM, Event Listener, Drag-to-Scroll logic, `IntersectionObserver` scroll reveal, dan `sessionStorage` management. |
| **Komponen Modular** | `<iframe>` Native | Header dan Footer dipisah menjadi berkas independen dan disematkan via iframe untuk kemudahan pemeliharaan (*single-source navigation*). |
| **External Integration** | Google Maps Embed | Peta interaktif langsung menuju titik koordinat Tefa Cafe Jember. |

---

## 4. Kronologi & Tahapan Pengembangan (Awal s.d. Saat Ini)

Berdasarkan riwayat git repository (`git log`), alur pembuatan proyek terbagi dalam 5 fase utama:

```mermaid
flowchart TD
    A[Fase 1: Inisiasi & Konsep Awal] --> B[Fase 2: Eksplorasi Aset & Fitur Dasar]
    B --> C[Fase 3: Pembuatan Halaman & Komponen]
    C --> D[Fase 4: Refaktorisasi Clean Code & Modularisasi]
    D --> E[Fase 5: Polishing, Interaktivitas & Optimasi Responsif]
```

### Fase 1: Inisiasi & Konsep Awal *(10 November 2026)*
- **Inisiasi Git & README:** Pembuatan repositori TBNC untuk tugas WDA Semester 1.
- **Drafting Halaman Utama:** Membuat file dasar `index.html` dan `style.css` untuk menentukan wireframe tata letak beranda, hero banner, teks penjelas, dan tombol aksi.
- **Pengumpulan Aset Visual:** Pengumpulan foto produk bakery (`img1.png` s.d. `img5.png`) dan identitas logo (`logo1.png`).

### Fase 2: Eksplorasi Splash Screen & Layout Interaktif *(10 - 11 November 2026)*
- **Splash Screen:** Pembuatan animasi pembuka web dengan efek transisi tulisan *"Bakery Area!"* dan kemunculan logo.
- **Uji Coba Carousel Produk:** Pembuatan prototype awal scroll horizontal untuk deretan kartu produk bakery.
- **Reorganisasi Berkas Sementara:** Memindahkan file eksperimen awal ke folder `trash/` dan menata ulang aset ke direktori `assets/`.

### Fase 3: Pembuatan Halaman Lengkap & Pemisahan Komponen *(11 - 13 November 2026)*
- **Halaman Tentang Kami (`about.html`):** Pembuatan halaman profil TEFA, kisah dapur, filosofi, foto dokumentasi dapur roti (`tentang1.png`), visi-misi Polije, jam operasional, dan integrasi Google Maps.
- **Halaman Katalog Produk (`product.html`):** Penyusunan etalase katalog produk lengkap dengan tombol filter kategori (Manis, Gurih, Tawar) dan tautan direct order lewat email `mailto:`.
- **Komponen Header & Footer (`header.html`, `footer.html`):** Memisahkan bilah navigasi dan footer agar konsisten di seluruh halaman melalui integrasi iframe.
- **Perbaikan Efek Visual:** Penambahan interaksi *hover state* pada tombol, kartu produk, dan link footer.

### Fase 4: Refaktorisasi Besar-besaran & Clean Code *(15 November 2026 - Pukul 22:17)*
- **Pembersihan Berkas Sampah:** Menghapus folder `trash/` dan berkas lama yang tidak digunakan.
- **Modularisasi CSS & Design Tokens:**
  - Membuat `css/variables.css` sebagai *single source of truth* untuk palet warna, ukuran font, radius sudut, bayangan, dan timing transisi.
  - Memisahkan CSS berdasarkan konteks: `main.css`, `about.css`, `product.css`, `header.css`, `footer.css`, dan `splash.css`.
- **Modularisasi JavaScript:**
  - `js/splash.js`: Logika pengendali splash screen.
  - `js/product-carousel.js`: Pengendali slider produk interaktif.
- **Standardisasi Dokumen:** Pembaruan `README.md` dengan bagan arsitektur folder yang rapi dan mudah dibaca oleh tim.

### Fase 5: Penyempurnaan Fitur, UX & Optimasi Mobile *(15 November 2026 - Pukul 22:30 - 23:25)*
- **Fitur Carousel Beranda yang Kaya Interaksi:**
  - Menampilkan 3 kartu sekaligus di desktop, 2 kartu di tablet, dan 1 kartu di smartphone.
  - Mendukung navigasi tombol panah ganda (di samping kartu dan di bilah header).
  - Indikator pagination dots dan text counter dinamis (*"Halaman X dari Y"*).
  - Mendukung *drag-to-scroll* dengan mouse, *swipe* di layar sentuh, dan navigasi tombol panah keyboard.
- **Smart Session Guard pada Splash Screen:**
  - Menggunakan `sessionStorage` (`tefa_splash_shown`).
  - Splash screen hanya tampil **1 kali** saat user pertama kali membuka website. Ketika user berpindah halaman atau kembali ke beranda, splash screen di-bypass seketika tanpa jeda/flicker.
- **Smooth Page Transitions & Scroll Reveal:**
  - Membuat `css/transitions.css` dan `js/page-transition.js`.
  - Progress bar animasi di bagian paling atas layar saat navigasi link diklik.
  - Efek *Scroll Reveal* halus menggunakan `IntersectionObserver` saat pengunjung menggulir halaman.
- **Perbaikan Bug Mobile & Header Sync:**
  - Menyelaraskan active indicator navigasi di dalam iframe header menggunakan URL Hash (`#nav-home`, `#nav-products`, `#nav-about`).
  - Memperbaiki tata letak elemen pada layar HP agar padding, font, dan grid tidak terpotong.

---

## 5. Struktur File & Arsitektur Direktori

```
TBNC/
├── index.html               # Halaman Beranda (Hero, Carousel Produk Favorit, Teaser Lokasi)
├── about.html               # Halaman Tentang (Profil TEFA, Visi & Misi, Jam Buka, Google Maps)
├── product.html             # Halaman Katalog Lengkap (Filter Kategori, Detail Harga, Direct Order)
├── header.html              # Komponen Navigasi Header Modular (Di-embed via <iframe>)
├── footer.html              # Komponen Kaki Halaman Modular (Di-embed via <iframe>)
├── splash.html              # Preview mandiri untuk animasi Splash Screen
├── README.md                # Dokumentasi ringkas proyek
├── DOCUMENTATION.md         # Dokumentasi komprehensif proyek
│
├── css/
│   ├── variables.css        # Variabel global (warna, font, spacing, shadow, layout)
│   ├── main.css             # Styling khusus halaman Beranda (Hero, Carousel, Section About)
│   ├── about.css            # Styling khusus halaman Tentang (Grid cerita, Visi-Misi, Peta)
│   ├── product.css          # Styling khusus halaman Katalog Produk & Tombol Filter
│   ├── header.css           # Styling komponen header dan efek hover navigasi
│   ├── footer.css           # Styling komponen footer gelap bertekstur
│   ├── splash.css           # Styling dan keyframe animasi teks & logo splash screen
│   └── transitions.css      # Styling top loading bar dan animasi scroll reveal
│
├── js/
│   ├── splash.js            # Controller splash screen & pengecekan sessionStorage
│   ├── product-carousel.js  # Controller carousel 3-kolom, drag-to-scroll, & pagination
│   └── page-transition.js   # Controller loading bar navigasi & IntersectionObserver
│
└── assets/
    ├── logo1.png            # Logo Tefa Bakery & Coffee (format PNG transparan)
    ├── img1.png             # Foto hero section (aneka roti bakery hangat)
    ├── img2.png             # Foto produk (Roti Boy / Keju Susu)
    ├── img3.png             # Foto produk (Roti Abon Sapi / Sosis Mayo)
    ├── img4.png             # Foto produk (Roti Pisang Coklat / Blueberry)
    ├── img5.png             # Foto pratinjau lokasi & suasana toko
    └── tentang1.png         # Foto dapur pembuatan roti (baker sedang menguleni adonan)
```

---

## 6. Fitur-Fitur Utama & Implementasi Teknis

### 6.1 Splash Screen dengan Session Guard
- **Tujuan:** Memberikan kesan visual penyambutan (*branding experience*) yang elegan saat pengunjung pertama kali membuka web.
- **Mekanisme Animasi:** 
  - Huruf tulisan *"Bakery Area!"* beranimasi muncul satu per satu dengan delay bertahap (`animation-delay: calc(var(--i) * 0.05s)`).
  - Diikuti kemunculan logo TEFA dengan efek zoom lembut (`transform: scale(...)`).
- **Pencegahan Berulang (Session Guard):**
  - Menggunakan API `sessionStorage.getItem('tefa_splash_shown')`.
  - Jika bernilai `true`, skrip inline di `<head>` langsung menambahkan class `.no-splash` ke `<html>`, menghapus elemen splash dari DOM sebelum proses rendering terjadi, sehingga pengunjung tidak terganggu oleh jeda berulang saat berpindah-pindah halaman.

### 6.2 Navigasi & Footer Modular Berbasis Iframe
- **Tujuan:** Mengikuti arsitektur DRY (*Don't Repeat Yourself*) tanpa membutuhkan backend rendering engine (seperti PHP/Node.js).
- **Mekanisme:**
  - Disematkan menggunakan tag `<iframe src="header.html#nav-[halaman]" class="site-header-frame"></iframe>`.
  - Link navigasi menggunakan atribut `target="_parent"` agar navigasi memuat halaman induk secara menyeluruh.
  - Skrip di dalam `header.html` membaca hash URL (`#nav-home`, `#nav-products`, `#nav-about`) untuk otomatis menandai menu yang sedang aktif (`.is-current-page`).

### 6.3 Interactive Product Carousel
- **Tujuan:** Menampilkan koleksi 10 produk unggulan di beranda secara hemat ruang namun interaktif.
- **Fitur Unggulan:**
  1. **Responsive Viewport:** Menampilkan 3 kartu (desktop `>1100px`), 2 kartu (tablet `641-1100px`), atau 1 kartu (ponsel `≤640px`).
  2. **Dual Navigation Buttons:** Tombol panah di sisi kiri-kanan carousel dan tombol panah di header section.
  3. **Auto Disabled State:** Tombol panah otomatis disable jika scroll berada di titik awal atau ujung akhir.
  4. **Dynamic Pagination:** Menghitung jumlah halaman otomatis, membuat dot pagination, dan label counter *"Halaman X dari Y"*.
  5. **Drag-to-Scroll:** Pengunjung dapat menarik (drag) slider dengan kursor mouse atau swipe jari di HP. Skrip memiliki threshold agar aksi drag tidak memicu pembukaan link produk secara tidak sengaja.
  6. **Aksesibilitas Keyboard:** Pengunjung dapat mengarahkan panah keyboard (kiri/kanan) untuk berpindah kartu.

### 6.4 Katalog Produk dengan Filter Kategori Instan
- **Tujuan:** Memudahkan calon pembeli menyaring menu bakery sesuai selera.
- **Mekanisme:**
  - Setiap kartu produk di `product.html` memiliki atribut data `data-category="manis"`, `data-category="gurih"`, atau `data-category="tawar"`.
  - Tombol filter menggunakan JavaScript event listener untuk mengatur atribut `hidden` pada kartu yang tidak cocok.
  - Jumlah produk yang tampil dihitung secara langsung dan ditampilkan pada teks counter (contoh: *"4 pilihan roti"*).
  - Terdapat tombol CTA *"Pesan roti ini ↗"* yang langsung mengarahkan ke `mailto:` dengan subjek terisi otomatis sesuai nama produk.

### 6.5 Smooth Page Transition & Scroll Reveal
- **Top Loading Bar:** Menggunakan elemen progress bar setinggi 3px di bagian atas jendela. Ketika tautan internal diklik, bar bergerak ke 75%, dan saat halaman tujuan selesai dimuat (`window.onload`), bar tuntas 100% lalu fade-out perlahan.
- **Scroll Reveal (Intersection Observer):** Elemen dengan kelas `.reveal-on-scroll` secara bertahap muncul ke atas (efek *fade-in slide-up*) hanya saat sudah masuk ke dalam viewport layar pengunjung.

### 6.6 Halaman Tentang, Visi-Misi, & Integrasi Google Maps
- Memuat profil resmi TEFA Bakery & Coffee Politeknik Negeri Jember.
- Menampilkan 3 poin Misi Vokasi berbasis Agroteknotropika.
- Peta interaktif disematkan langsung dari Google Maps menggunakan iframe resmi Tefa Cafe Jember dengan koordinat presisi.

---

## 7. Design System & Design Tokens

Semua token desain dideklarasikan di `css/variables.css` menggunakan variabel CSS `:root`:

### 🎨 Palet Warna
- `--color-primary: #a05a2c;` — Warna cokelat kayu hangat khas roti panggang.
- `--color-primary-hover: #884920;` — Warna cokelat lebih gelap untuk status hover.
- `--color-primary-soft: #fbf5ef;` — Warna krem lembut sebagai latar belakang kartu dan section.
- `--color-secondary: #e67e22;` — Aksen oranye keemasan hangat.
- `--color-bg: #fffdfa;` — Warna latar putih hangat (warm cream).
- `--color-text: #2c2520;` — Warna teks utama hitam kecokelatan untuk kenyamanan membaca.
- `--color-text-muted: #6e6259;` — Warna teks sekunder/deskripsi.
- `--color-border: #ede4dc;` — Garis pembatas tipis beraksen natural.

### 🔤 Tipografi
- `--font-serif: 'Lora', Georgia, serif;` — Tipografi klasik artisanal untuk judul halaman & heading.
- `--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;` — Tipografi clean sans-serif untuk badan teks & navigasi.

### 📐 Sudut & Bayangan (Elevation)
- `--radius-sm: 6px;` | `--radius-md: 10px;` | `--radius-lg: 16px;` | `--radius-full: 9999px;`
- `--shadow-card: 0 4px 16px rgba(44, 37, 32, 0.06);`
- `--shadow-card-hover: 0 8px 24px rgba(44, 37, 32, 0.12);`

---

## 8. Panduan Menjalankan Proyek

Website ini dibangun menggunakan standar web murni (HTML, CSS, JS), sehingga **tidak memerlukan instalasi compiler, bundler, atau backend server**.

### Opsi A: Membuka Langsung di Browser (Paling Praktis)
1. Buka pengelola berkas (*File Explorer* / *Finder* / Linux File Manager).
2. Masuk ke folder direktori `TBNC/`.
3. Klik ganda pada berkas `index.html`, atau klik kanan lalu pilih **Open with > Google Chrome / Firefox / Microsoft Edge**.

### Opsi B: Menggunakan Local Development Server
Jika ingin mensimulasikan lingkungan server HTTP:
```bash
# Menggunakan Node.js npx serve:
npx serve .

# Atau menggunakan Python 3 built-in server:
python3 -m http.server 8000
```
Setelah itu, buka browser dan akses `http://localhost:8000`.

---

## 9. Panduan & Keterangan Foto / Tangkapan Layar (Screenshots)

Bagi penyusun laporan tugas akhir / makalah, berikut adalah daftar dan keterangan letak tangkapan layar yang disarankan untuk disertakan dalam dokumen:

---

### 📸 Foto 1: Splash Screen Animasi Pembuka
- **Letak:** Muncul saat pertama kali membuka `index.html` (atau pratinjau langsung di `splash.html`).
- **Keterangan Gambar:**
  > *Gambar 1. Tampilan Splash Screen interaktif yang menyambut pengunjung dengan animasi teks bertahap 'Bakery Area!' dan logo Tefa Bakery & Coffee sebelum memasuki halaman beranda.*
```
+-------------------------------------------------------------+
|                                                             |
|                      B a k e r y   A r e a !                |
|                                                             |
|                          [ LOGO TEFA ]                      |
|                                                             |
+-------------------------------------------------------------+
```

---

### 📸 Foto 2: Halaman Beranda — Hero Section & Header Navigasi
- **Letak:** Bagian teratas `index.html`.
- **Keterangan Gambar:**
  > *Gambar 2. Halaman Beranda (Hero Section) yang memadukan header navigasi modular, tagline utama 'The Ultimate Taste, is Your Choice', tombol ajakan bertindak (CTA), serta visual roti hangat.*
```
+-------------------------------------------------------------+
| [LOGO] Tefa Bakery & Coffee     BERANDA   PRODUK   TENTANG  |
+-------------------------------------------------------------+
| DARI DAPUR KAMI, UNTUK ANDA                                 |
| The Ultimate Taste, is Your Choice    +-------------------+ |
| Dipanggang dengan penuh cinta...      |                   | |
| [Jelajahi Produk ⬈] [Tentang Kami]     |   FOTO HERO ROTI  | |
| 🥐 Dipanggang setiap pagi             +-------------------+ |
+-------------------------------------------------------------+
```

---

### 📸 Foto 3: Halaman Beranda — Interactive Product Carousel
- **Letak:** Section produk di `index.html`.
- **Keterangan Gambar:**
  > *Gambar 3. Fitur Carousel Produk interaktif dengan tampilan multi-kartu, tombol navigasi ganda, indikator titik halaman, teks counter, dan fungsionalitas drag-to-scroll.*
```
+-------------------------------------------------------------+
| Yang selalu jadi favorit.               [<] [>] [Semua ⬈]   |
| [<] +---------------+ +---------------+ +---------------+ [>]
|     |  [Gambar 1]   | |  [Gambar 2]   | |  [Gambar 3]   |   |
|     | Roti Boy      | | Abon Sapi     | | Pisang Coklat |   |
|     | Rp8.000       | | Rp12.000      | | Rp10.000      |   |
|     +---------------+ +---------------+ +---------------+   |
|                         ● ○ ○ ○                             |
|                       Halaman 1 dari 4                      |
+-------------------------------------------------------------+
```

---

### 📸 Foto 4: Halaman Katalog Produk & Filter Interaktif
- **Letak:** Halaman `product.html`.
- **Keterangan Gambar:**
  > *Gambar 4. Halaman Katalog Produk yang dilengkapi bilah filter instan (Semua Roti, Roti Manis, Roti Gurih, Roti Tawar) beserta tautan pemesanan langsung via email.*
```
+-------------------------------------------------------------+
| Pilih roti, temukan favoritmu.                              |
| [Semua roti · 6] [Roti manis] [Roti gurih] [Roti tawar]     |
| 6 pilihan roti · mulai Rp8.000                              |
| +------------------+  +------------------+                  |
| | [Foto Produk]    |  | [Foto Produk]    |                  |
| | Roti Cokelat     |  | Roti Keju Susu   |                  |
| | Rp8.000          |  | Rp9.000          |                  |
| | Pesan roti ini ↗ |  | Pesan roti ini ↗ |                  |
| +------------------+  +------------------+                  |
+-------------------------------------------------------------+
```

---

### 📸 Foto 5: Halaman Tentang Kami, Profil & Visi Misi
- **Letak:** Bagian atas hingga tengah `about.html`.
- **Keterangan Gambar:**
  > *Gambar 5. Halaman Tentang Kami memuat profil unit Teaching Factory Politeknik Negeri Jember, foto proses dapur roti, serta poin-poin Visi & Misi.*
```
+-------------------------------------------------------------+
| Tentang Tefa Bakery & Coffee                                |
| Berawal dari dapur, tumbuh lewat rasa.                      |
| Cerita dari dapur kecil...            +-------------------+ |
| TEFA Bakery and Coffee merupakan...   | FOTO BAKER DAPUR  | |
|                                       +-------------------+ |
| Visi Kami                             Misi Kami             |
| Transformasi Kemandirian...           01. Pendidikan...     |
|                                       02. Penelitian...     |
|                                       03. Mengoptimalkan... |
+-------------------------------------------------------------+
```

---

### 📸 Foto 6: Halaman Tentang — Peta Lokasi Google Maps & Informasi Kontak
- **Letak:** Bagian bawah `about.html`.
- **Keterangan Gambar:**
  > *Gambar 6. Sematan peta interaktif Google Maps Tefa Cafe Jember beserta informasi alamat lengkap, jam operasional, akun Instagram, dan kontak email.*
```
+-------------------------------------------------------------+
| Temukan Kami - Mampir dan sapa kami.                        |
| +-----------------------+  Tefa Bakery & Coffee             |
| |                       |  Lingkungan Panji, Tegalgede      |
| |  IFRAME GOOGLE MAPS   |  Senin - Jum'at · 07.00-16.00 WIB |
| |   (Tefa Cafe Polije)  |                                   |
| |                       |  (Instagram) @tefasippolije       |
| +-----------------------+  (Email) tefacoffesip@polije...   |
+-------------------------------------------------------------+
```

---

### 📸 Foto 7: Komponen Footer Gelap & Kredensial
- **Letak:** Bagian dasar di seluruh halaman (`footer.html`).
- **Keterangan Gambar:**
  > *Gambar 7. Komponen footer bergaya gelap elegan yang menampilkan deskripsi jenama, tautan eksplorasi cepat, dan hak cipta proyek.*
```
+-------------------------------------------------------------+
| Tefa Bakery & Coffee               JELAJAHI                 |
| Roti hangat, cerita dekat...       Beranda | Tentang | Menu |
|                                    MARI TERHUBUNG           |
|                                    Instagram | Email        |
| ----------------------------------------------------------- |
| © 2026 Tefa Bakery & Coffee. Politeknik Negeri Jember       |
+-------------------------------------------------------------+
```

---

### 📸 Foto 8: Tampilan Responsif pada Layar Smartphone (Mobile View)
- **Letak:** Pengujian di inspect element mobile browser (layar 375px - 414px).
- **Keterangan Gambar:**
  > *Gambar 8. Tampilan antarmuka website ketika diakses melalui perangkat smartphone, menunjukkan adaptasi tata letak yang fleksibel dan mudah digunakan pada layar sentuh.*
```
+-------------------------+
| [LOGO] Tefa Bakery      |
| [BERANDA|PRODUK|TENTANG]|
| ----------------------- |
| DARI DAPUR KAMI...      |
| The Ultimate Taste...   |
| [Foto Roti]             |
| [Pesan] [Tentang]       |
| ----------------------- |
| Yang jadi favorit:      |
| +---------------------+ |
| | [Card 1 - 1 Kolom]  | |
| +---------------------+ |
|       ● ○ ○ ○ ○         |
+-------------------------+
```

---

## 10. Kesimpulan & Pengembangan Selanjutnya

### Kesimpulan
Proyek landing page **Tefa Bakery & Coffee (TBNC)** berhasil dibangun dari nol hingga tahap produksi dengan memenuhi standar pengembangan web modern:
1. **Kecepatan & Performa Maksimal:** Bebas dependensi pustaka berat sehingga waktu muat halaman (*load time*) sangat cepat dan instan.
2. **Arsitektur Rapi & Terstruktur:** Pemisahan file CSS modular dengan variabel token dan pemisahan logika JS memudahkan proses pemeliharaan berkas (*maintainability*).
3. **Pengalaman Pengguna (UX) yang Halus:** Interaksi carousel 3-view, gesture drag, animasi splash terkontrol, serta indikator loading bar menciptakan impresi web profesional yang siap dipresentasikan.

### Rencana Pengembangan Selanjutnya (Future Roadmap)
- [ ] **Sistem Keranjang & Checkout Mandiri:** Mengembangkan modul *shopping cart* lokal (Local Storage) untuk menghitung total belanjaan roti sebelum diarahkan ke chat WhatsApp kasir.
- [ ] **Sistem Pemesanan WhatsApp Otomatis:** Mengintegrasikan form pesanan dengan WhatsApp API URL Generator untuk mempermudah pemesanan instan.
- [ ] **Pemberitahuan Stok Realtime:** Menghubungkan etalase produk dengan database sederhana untuk memperbarui status ketersediaan (*Ready* / *Habis Hari Ini*).

---
*Dokumentasi ini disusun secara otomatis berdasarkan riwayat git commit, inspeksi kode sumber, dan pengujian arsitektur proyek TBNC Politeknik Negeri Jember.*
