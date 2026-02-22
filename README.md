<a name="top"></a>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white" alt="Vue.js" />
</p>

<h1 align="center">Arcan Mz — Portfolio</h1>
<p align="center">
  <i>Website portfolio satu halaman dengan tema Pixel Style Gimmick (Stardew Valley × Balatro)</i>
</p>

---

## 📚 Daftar Isi

- [Arcan Mz — Portfolio](#arcan-mz--portfolio)
  - [📚 Daftar Isi](#-daftar-isi)
  - [👤 Deskripsi](#-deskripsi)
  - [✨ Fitur](#-fitur)
  - [🛠 Stack Teknologi](#-stack-teknologi)
  - [📸 Tampilan Setiap Section](#-tampilan-setiap-section)
    - [Navbar \& Section Home (Awal — Plaster Tersembunyi)](#navbar--section-home-awal--plaster-tersembunyi)
    - [Section Home (Setelah Reveal)](#section-home-setelah-reveal)
    - [Section About Me](#section-about-me)
    - [Section Certificates](#section-certificates)
  - [📖 Penjelasan Kode](#-penjelasan-kode)
  - [📁 Struktur Proyek](#-struktur-proyek)
  - [🚀 Cara Menjalankan](#-cara-menjalankan)

---

## 👤 Deskripsi

<p align="justify">Website portfolio statis satu halaman (single-page) yang dibangun dengan HTML, CSS, Bootstrap 5, dan Vue.js 3. Semuanya dimuat via CDN tanpa build tools.</p>

<p align="justify">Tema visual <strong>Pixel Style Gimmick</strong> terinspirasi dari estetika retro game Stardew Valley dan Balatro: warna gelap hangat, font pixel, dan elemen visual yang terasa seperti kartu remi. Website ini memuat section Home (hero dengan plaster reveal), About Me (skills progress bar & pengalaman), serta Certificates dengan 3D Infinite Coverflow slider murni CSS.</p>

---

## ✨ Fitur

<p>
  <img src="https://img.shields.io/badge/Navbar-Sticky_Ikon_Glow-22c55e?style=flat-square" alt="Navbar" />
  <img src="https://img.shields.io/badge/Home-Plaster_Reveal_Parallax-3b82f6?style=flat-square" alt="Home" />
  <img src="https://img.shields.io/badge/About-Skills_Pengalaman-8b5cf6?style=flat-square" alt="About" />
  <img src="https://img.shields.io/badge/Certificates-3D_Coverflow-eab308?style=flat-square" alt="Certificates" />
</p>

| Fitur                    | Keterangan                                                                                                                                                                                                  |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Navbar**               | Sticky, ikon navigasi (Home, About Me, Certificates, Github), hamburger di mobile, efek glow pada ikon Github saat hover                                                                                    |
| **Section Home**         | Hero dengan foto, blok plaster (My Name?, My Motto?, A Little About Myself) yang bisa di-reveal dengan 3× klik, tombol "Wanna know more about me?" untuk unlock scroll, efek parallax pada foto saya saat scroll |
| **Section About Me**     | Deskripsi diri, skills dengan progress bar (Vue data), daftar pengalaman                                                                                                                                    |
| **Section Certificates** | 3D Infinite Coverflow slider murni CSS, sertifikat tampil seperti kartu remi dengan efek grayscale di samping dan full color di tengah                                                                      |

<details>
<summary><b>Detail interaksi khusus</b></summary>

- **No-scroll sampai klik:** Laman tidak bisa di-scroll ke section lain sebelum visitor menekan tombol "Wanna know more about me?"
- **Plaster reveal:** Setiap blok (nama, motto, deskripsi) harus diklik 3× untuk me-reveal isinya; bar "reverse loading" mengindikasikan progres
- **Secret found:** Setelah tombol diklik, ikon nav yang unlock ber-glow sebentar, lalu scroll dan parallax aktif
- **3D Coverflow:** Animasi slide & scaleEffect murni CSS; tidak ada library JS slider

</details>

---

## 🛠 Stack Teknologi

<p>
  <img src="https://img.shields.io/badge/HTML5-Struktur_Semantic-E34F26?style=flat-square&logo=html5" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Styling_Animasi-1572B6?style=flat-square&logo=css3" alt="CSS3" />
  <img src="https://img.shields.io/badge/Bootstrap-Grid_Navbar_Progress-7952B3?style=flat-square&logo=bootstrap" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/Vue.js-Options_API_Reaktivitas-4FC08D?style=flat-square&logo=vue.js" alt="Vue.js" />
</p>

| Teknologi       | Penggunaan                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| **HTML5**       | Struktur halaman, semantic tags                                                                            |
| **CSS3**        | Styling, variabel `:root`, animasi keyframes, responsif                                                    |
| **Bootstrap 5** | Grid, container, navbar, progress bar, utilities, breakpoints                                              |
| **Vue.js 3**    | Options API, `data()`, `methods`, interpolasi `{{ }}`, direktif `v-for`, `v-show`, `v-if`, mount ke `#app` |


> Semua dependency di-load via CDN—tidak ada npm atau build tools.

---

## 📸 Tampilan Setiap Section

### Navbar & Section Home (Awal — Plaster Tersembunyi)

<div align="center">
  <img src="documentation/HOME - HIDDEN.png" alt="Tampilan awal: navbar dan section Home dengan blok plaster tertutup" width="700px">
</div>

<p align="justify">Tampilan awal laman. Navbar berisi brand "Arcan Mz" dan ikon navigasi (ikon About Me, Certificates, Github tersembunyi sampai tombol "Wanna know more about me?" diklik). Section Home menampilkan blok plaster "My Name?", "My Motto?", dan "A Little About Myself" yang dapat diklik untuk di-reveal.</p>

---

### Section Home (Setelah Reveal)

<div align="center">
  <img src="documentation/HOME - REVEAL.png" alt="Section Home setelah blok plaster di-reveal" width="700px">
</div>

<p align="justify">Setelah visitor mengklik masing-masing blok plaster 3×, isi (nama lengkap, motto, deskripsi) ter-reveal. Tombol "Wanna know more about me?" memungkinkan unlock scroll ke section lain.</p>

---

### Section About Me

<div align="center">
  <img src="documentation/ABOUT.png" alt="Section About Me: deskripsi, skills progress bar, pengalaman" width="700px">
</div>

<p align="justify">Section About Me memuat deskripsi diri, empat skills dengan progress bar (Survival, UI/UX Design, Leadership, Adaptation), serta daftar pengalaman organisasi. Nilai progress bar dikendalikan dari Vue <code>data()</code>.</p>

---

### Section Certificates

<div align="center">
  <img src="documentation/CERTIFICATES.png" alt="Section Certificates: 3D Coverflow slider sertifikat" width="700px">
</div>

<p align="justify">Sertifikat ditampilkan dalam 3D Infinite Coverflow slider murni CSS. Kartu bergerak horizontal, grayscale di samping dan full color saat di tengah, dengan efek pantulan bawah. Implementasi terinspirasi dari artikel berikut:</p>

<p align="center">
  <a href="https://dev.to/prahalad/3d-infinite-carouselcoverflow-slider-in-pure-css-with-reflection-4i9b">
    <img src="https://img.shields.io/badge/Inspirasi-3D_Infinite_Carousel_Pure_CSS-0A0A23?style=for-the-badge&logo=dev.to&logoColor=white" alt="3D Infinite Carousel in Pure CSS - DEV Community">
  </a>
</p>

---

## 📖 Penjelasan Kode

<details>
<summary><h3>Penjelasan Kode</h3></summary>

**1. Struktur HTML & CDN**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <link href="https://fonts.googleapis.com/css2?family=Pixelify+Sans:wght@400;600;700&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" ...>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div id="app">
    <!-- Navbar, Home, About, Certificates -->
  </div>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" ...></script>
  <script>/* Vue app */</script>
</body>
</html>
```

- Seluruh konten dibungkus dalam `#app` agar Vue dapat mengontrol tampilan.
- Bootstrap JS wajib untuk komponen seperti navbar toggler; di proyek ini navbar collapse dikontrol manual lewat Vue untuk memastikan responsif di mobile.



**2. Variabel CSS & Tema (style.css)**

```css
:root {
  --warna-utama: #01061b;
  --warna-sekunder: #0d1629;
  --warna-aksen: #d4a84b;
  --warna-aksen-alt: #7eb876;
  --warna-teks-utama: #f0e6d3;
  --warna-teks-muted: #9a8f7a;
  --num: 6;   /* jumlah kartu coverflow */
  --wd: 200;  /* lebar kartu sertifikat (px) */
}
```

- Semua warna didefinisikan sebagai custom properties agar mudah diubah dan konsisten.
- `--num` dan `--wd` dipakai oleh animasi 3D coverflow untuk perhitungan timing dan ukuran kartu.



**3. Plaster Reveal (Multi-klik)**

- Setiap blok plaster punya data: `namaClicks`, `mottoClicks`, `deskripsiClicks` (0–3).
- Setiap klik memanggil method `revealNama()`, `revealMotto()`, atau `revealDeskripsi()` yang menambah counter; jika mencapai 3, `namaTerbuka` (atau sejenisnya) di-set `true`.
- Bar "reverse loading" diisi dengan `width: (100 - (clicks / 3) * 100)%` sehingga terlihat berkurang setiap kali klik.
- Hint teks `[ click X× more ]` menampilkan sisa klik yang diperlukan.



**4. No-Scroll Sampai Klik Tombol**

- Saat `mounted()`, class `no-scroll` ditambahkan ke `html` dan `body`; CSS mendefinisikan `overflow: hidden`.
- Saat tombol "Wanna know more about me?" diklik, class `no-scroll` dihapus, scroll diaktifkan, dan listener `scroll` dipasang untuk menghitung parallax.



**5. 3D Coverflow (Pure CSS)**

```css
@keyframes slide {
  from { left: 100%; }
  to { left: calc(-1 * var(--wd) * 1px); }
}

@keyframes scaleEffect {
  0%, 40%, 60%, 100% { transform: scale(1) rotateY(-90deg); filter: grayscale(1); }
  50% { transform: scale(2) rotateY(0deg); filter: grayscale(0); z-index: 10; }
}

#certificates .gallery .card {
  animation: slide 12s linear infinite, scaleEffect 12s ease-in-out infinite;
  animation-delay: calc(12s * ((var(--timer) - 1) / var(--num) - 1));
}
```

- `slide`: kartu bergerak dari kanan ke kiri secara berulang.
- `scaleEffect`: kartu di tengah membesar, full color; kartu di samping mengecil, grayscale.
- `--timer` diset per kartu via `v-for` untuk stagger animasi agar terlihat berurutan.



**6. Parallax pada Foto Hero**

- Vue menyimpan `scrollY` dari `window.scrollY` saat event `scroll`.
- Computed `parallaxStyle` mengembalikan `transform: translateY(scrollY * 0.12)px` dengan batas maksimal 35px agar gerakan tidak berlebihan.

</details>

---

## 📁 Struktur Proyek

<details>
<summary><b>Lihat struktur folder</b></summary>

```
minpro1/
├── index.html          # Halaman utama, Vue app, markup semua section
├── style.css           # Variabel tema, komponen, animasi, responsif
├── README.md           # Dokumentasi proyek
├── documentation/      # Screenshot setiap section
│   ├── HOME - HIDDEN.png
│   ├── HOME - REVEAL.png
│   ├── ABOUT.png
│   └── CERTIFICATES.png
├── assets/
│   ├── gua.png         # Foto hero
│   ├── ikon/           # Ikon navigasi (homepage, About Me, Certificates, github)
│   └── serti/          # Gambar sertifikat (gaya_balatro, gaya_dc, gaya_stardew)
├── INSTRUKSI.md        # Instruksi asisten praktikum
├── STRUKTUR.md         # Panduan struktur & konten
├── STYLE.md            # Panduan visual tema
└── CATATAN_WAJIB.md    # Dependency, aturan kode, batasan
```

</details>

---

## 🚀 Cara Menjalankan

<details>
<summary><b>Prasyarat</b></summary>

- Browser modern (Chrome, Firefox, Edge, Safari)
- Tidak perlu Node.js atau build tools—semua via CDN

</details>

1. **Clone repository**
  ```bash
   git clone https://github.com/ariscandra/pbw-minpro1.git
   cd pbw-minpro1
  ```
2. **Buka di browser**
  - Buka file `index.html` langsung di browser, atau
  - Jalankan server lokal (misalnya `python -m http.server 8080`) lalu akses `http://localhost:8080`
3. **Interaksi**
  - Klik blok plaster (My Name?, My Motto?, A Little About Myself) masing-masing 3× untuk reveal isi
  - Klik tombol "Wanna know more about me?" untuk mengaktifkan scroll dan navigasi penuh

---

> [!NOTE]
> **Terima kasih telah membaca.**  
> *Vouloir, c'est pouvoir.*

---

<p align="center">
  <sub>Mini Proyek PBW (Pemrograman Berbasis Web)</sub>
</p>

<p align="center">
  <a href="#top">⬆️ Kembali ke Atas</a>
</p>
