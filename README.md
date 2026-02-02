# Mapandes - Website Undangan Upacara Manusa Yadnya

Website undangan digital untuk Upacara Manusa Yadnya Mapandes (Upacara Potong Gigi) yang diselenggarakan pada 08 September 2021.

![Mapandes Banner](image/resources/barong-waifu2.png)

## 📋 Deskripsi

Website ini merupakan undangan digital interaktif untuk upacara Mapandes dengan desain yang menampilkan nuansa budaya Bali. Website dilengkapi dengan fitur-fitur modern seperti galeri foto, countdown timer, musik latar, dan animasi yang menarik.

## ✨ Fitur Utama

- **Halaman Pembuka Interaktif** - Splash screen dengan tombol "Buka Undangan" dan auto-play musik
- **Informasi Peserta** - Menampilkan peserta upacara dengan foto profil
- **Detail Acara** - Informasi lengkap waktu dan lokasi upacara
- **Countdown Timer** - Penghitung mundur waktu menuju acara
- **Mini Galeri** - Galeri foto dengan lightbox untuk melihat foto dalam ukuran penuh
- **Protokol Kesehatan** - Informasi protokol kesehatan COVID-19
- **Kontrol Musik** - Tombol untuk mengontrol musik latar
- **Animasi Smooth** - Animasi fade-in dan scroll animations
- **Responsive Design** - Tampilan optimal di berbagai ukuran layar

## 🛠️ Teknologi yang Digunakan

### Frontend
- **HTML5** - Struktur halaman
- **CSS3** - Styling dan animasi
- **JavaScript** - Interaktivitas dan fitur dinamis
- **jQuery** - DOM manipulation dan event handling

### Libraries & Plugins
- **Camera Slider** - Slider untuk banner
- **Lightbox** - Galeri foto interaktif
- **CSS3 Animate It** - Animasi scroll
- **Font Awesome** - Icon set
- **Google Fonts** - Typography (Crete Round, Dancing Script, Fondamento, Great Vibes, Poppins, Yellowtail)

## 📁 Struktur Folder

```
undangan/
├── css/
│   ├── all.css              # Font Awesome styles
│   ├── animations.css       # CSS3 animations
│   ├── camera.css          # Camera slider styles
│   ├── imagehover.css      # Image hover effects
│   ├── lightbox.css        # Lightbox gallery styles
│   └── style.css           # Main stylesheet
├── js/
│   ├── css3-animate-it.js  # Animation library
│   ├── jquery-1.11.0.min.js
│   ├── jquery.min.js
│   ├── lightbox.js         # Lightbox functionality
│   └── typeit.js           # Typing animation
├── scripts/
│   ├── camera.js           # Camera slider script
│   ├── camera.min.js
│   ├── jquery.easing.1.3.js
│   ├── jquery.min.js
│   └── jquery.mobile.customized.min.js
├── image/
│   ├── banner/             # Banner images
│   ├── gallery/            # Gallery photos
│   ├── profil/             # Profile photos
│   └── resources/          # Icons and decorative images
├── plugs/                  # Third-party plugins
│   ├── camera-slider/
│   ├── css3-animate-it-master/
│   ├── imagehover.css-master/
│   ├── lightbox/
│   └── typeit-master/
├── index.html              # Main HTML file
├── link.txt                # External links reference
└── README.md               # Documentation
```

## 🚀 Cara Menggunakan

### 1. Instalasi
Tidak diperlukan instalasi khusus. Cukup clone atau download repository ini:

```bash
git clone <repository-url>
cd undangan
```

### 2. Menjalankan Website
Buka file `index.html` di browser favorit Anda:

```bash
# Menggunakan browser default
start index.html

# Atau buka langsung dengan double-click file index.html
```

### 3. Hosting
Untuk hosting online, upload semua file ke web hosting Anda melalui FTP atau cPanel File Manager.

**Contoh hosting yang digunakan:**
- URL: http://sendme-invitation.com/metatahmanikmasjimbaran/

## 🎨 Kustomisasi

### Mengubah Informasi Acara

Edit file `index.html` pada bagian berikut:

```html
<!-- Judul dan Tanggal -->
<h1>Mapandes</h1>
<h3>08 September 2021</h3>

<!-- Detail Waktu dan Lokasi -->
<p>10:00 WITA - Selesai</p>
<p>Jalan Pusaka 1 No.1617, Gang Banteng</p>
```

### Mengganti Foto Peserta

1. Tambahkan foto ke folder `image/profil/`
2. Update referensi di `index.html`:

```html
<img src="image/profil/1.jpg">
<h1>Nama Peserta</h1>
```

### Mengubah Musik Latar

Ganti URL audio di `index.html`:

```html
<audio id="Audio" src="https://media1.vocaroo.com/mp3/1aKjzTqCAs39" loop></audio>
```

### Menambah/Mengurangi Foto Galeri

Edit section galeri di `index.html`:

```html
<div class="col-lg-4 col-sm-8">
    <div class="galeri">
        <a href="image/gallery/foto.jpg" class="example-image-link" 
           data-lightbox="example-set" data-title="Deskripsi Foto">
            <img src="image/gallery/foto.jpg">
        </a>
    </div>
</div>
```

### Menyesuaikan Countdown Timer

Update tanggal target di bagian JavaScript (perlu ditambahkan script countdown):

```javascript
// Contoh implementasi countdown
var countDownDate = new Date("Sep 8, 2021 10:00:00").getTime();
```

## 🎵 Fitur Musik

Website dilengkapi dengan kontrol musik:
- **Auto-play**: Musik otomatis diputar saat tombol "Buka Undangan" diklik
- **Toggle Button**: Tombol mute/unmute untuk mengontrol musik
- **Loop**: Musik akan diputar berulang

## 📱 Responsiveness

Website ini responsive dan dapat diakses dengan baik di:
- 💻 Desktop (1920px+)
- 💻 Laptop (1024px - 1919px)
- 📱 Tablet (768px - 1023px)
- 📱 Mobile (320px - 767px)

## 🌐 Browser Support

Website kompatibel dengan:
- ✅ Google Chrome (Recommended)
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari
- ✅ Opera

## 📸 Screenshot Sections

Website terdiri dari beberapa section:

1. **Banner Section** - Halaman pembuka dengan tombol undangan
2. **Peserta Section** - Daftar peserta upacara
3. **Acara Section** - Detail waktu dan lokasi
4. **Countdown Section** - Timer countdown dengan background parallax
5. **Galeri Section** - Mini galeri foto
6. **Protokol Section** - Informasi protokol kesehatan
7. **Footer Section** - Copyright dan credit

## 🔧 Troubleshooting

### Musik tidak otomatis diputar
- Beberapa browser memblokir autoplay audio. User perlu mengklik tombol musik manual.
- Pastikan URL audio valid dan dapat diakses.

### Animasi tidak berjalan
- Pastikan file `js/css3-animate-it.js` dan `css/animations.css` ter-load dengan benar.
- Cek console browser untuk error JavaScript.

### Foto tidak muncul
- Periksa path file foto sudah benar.
- Pastikan ekstensi file sesuai (JPG/jpg/PNG/png).

### Lightbox tidak berfungsi
- Pastikan jQuery dan `lightbox.js` ter-load dengan benar.
- Cek attribute `data-lightbox="example-set"` sudah ditambahkan.

## 📝 Credits

- **Design by**: [Wellya Kardika](https://www.instagram.com/wellyakardikaa/)
- **Copyright**: 2021

## 📄 License

Website ini dibuat untuk keperluan personal (undangan upacara Mapandes). Silakan gunakan sebagai referensi atau template dengan mencantumkan credit kepada designer asli.

## 📞 Kontak

Untuk pertanyaan atau kustomisasi lebih lanjut, hubungi:
- Instagram: [@wellyakardikaa](https://www.instagram.com/wellyakardikaa/)