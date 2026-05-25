# Panduan Mengedit E-Portfolio PPG

Website ini dibuat untuk **Bima Kusuma Ardhana** dan mudah disesuaikan tanpa perlu menguasai pemrograman tingkat lanjut.

---

## Struktur Folder

```
porto uts/
├── index.html          ← Halaman utama (semua konten teks)
├── css/styles.css      ← Tampilan warna & layout
├── js/script.js        ← Animasi, musik, grafik (konfigurasi)
├── images/             ← Foto profil & daerah
├── documents/          ← File PDF lampiran
├── PANDUAN-EDIT.md     ← File ini
└── README.md           ← Cara membuka website
```

---

## Cara Membuka Website

1. Buka folder `porto uts`
2. **Double-click** file `index.html` — website terbuka di browser (Chrome/Edge/Firefox)
3. Atau klik kanan → *Open with* → pilih browser

> Untuk fitur lengkap (grafik, musik), gunakan browser modern dan buka via file lokal atau hosting gratis (GitHub Pages, Netlify).

---

## 1. Mengganti Foto Profil

1. Simpan foto Anda di folder `images/` dengan nama: **`foto-profil.jpg`**
2. Buka `index.html`, cari baris:

```html
<img src="images/foto-profil.jpg" alt="Bima Kusuma Ardhana"
```

3. Jika nama file berbeda, ganti `foto-profil.jpg` dengan nama file Anda.

**Tips:** Gunakan foto persegi (rasio 1:1), ukuran ± 400×400 px.

---

## 2. Mengganti Teks & Data Pribadi

Buka `index.html` dan cari komentar **`<!-- EDIT -->`** — itu penanda bagian yang perlu Anda ubah.

| Bagian | Yang Diedit |
|--------|-------------|
| Hero | Nama, slogan (juga di `js/script.js`) |
| Profil | Asal daerah, cerita, inspirasi, timeline |
| Analisis | Isi refleksi di accordion A–D |
| Penilaian | Nilai di tabel, skor dashboard |
| Model Guru | Visi, misi, target tahun |
| Kontak | Email, telepon, link Instagram/LinkedIn/WA |
| Footer | Tahun copyright |

**Contoh mengganti asal daerah:**

Cari:
```html
<p class="profil-origin"><i class="fas fa-map-marker-alt"></i> Asal: Yogyakarta, DIY</p>
```

Ganti `Yogyakarta, DIY` dengan daerah Anda.

---

## 3. Menambahkan Lagu / Musik Latar

### Opsi A: File MP3 (Paling Mudah)

1. Simpan file `.mp3` di folder project (misalnya `music/lagu-saya.mp3`)
2. Di `index.html`, cari tag `<audio>`:

```html
<audio id="bg-music" loop preload="auto"
  data-audio-src="music/lagu-saya.mp3">
  <source src="music/lagu-saya.mp3" type="audio/mpeg">
</audio>
```

3. Ganti path dengan lokasi file Anda.

### Opsi B: Link Online (MP3 Direct)

Gunakan URL langsung ke file MP3, contoh:
```
https://situs.com/path/lagu.mp3
```

Tempel di `data-audio-src` dan `<source src="...">`.

### Opsi C: Spotify / YouTube

- **Spotify:** Gunakan [Embed Player](https://developer.spotify.com/documentation/embeds) — salin iframe ke section hero (perlu sedikit penyesuaian HTML).
- **YouTube:** Gunakan embed iframe; autoplay biasanya dibatasi browser.

### Pengaturan di `js/script.js`

Buka bagian `CONFIG`:

```javascript
musicTitle: 'Lagu Favorit Saya',   // Judul tampil di pemutar
musicAutoplay: false,              // true = putar otomatis saat buka
```

---

## 4. Menambahkan Dokumen PDF

1. Letakkan file PDF di folder **`documents/`**
2. Di `index.html`, bagian Gallery & Penilaian, ubah link:

```html
<a href="documents/rpp-siklus-1.pdf" ...>
```

Ganti `rpp-siklus-1.pdf` dengan nama file Anda.

**File yang disarankan:**
- `rpp-siklus-1.pdf`, `modul-ajar.pdf`, `lkk-evaluasi.pdf`
- `lampiran-7.pdf`, `lampiran-8.pdf`
- `siklus-1.pdf`, `siklus-2.pdf`, `siklus-3.pdf`

---

## 5. Mengubah Nilai & Grafik

Buka **`js/script.js`**, bagian `CONFIG`:

```javascript
chartPraktik: {
  labels: ['Siklus 1', 'Siklus 2', 'Siklus 3'],
  data: [82, 87, 91]    // ← Ganti angka nilai Anda
},

chartKompetensi: {
  labels: ['Pedagogik', 'Profesional', 'Sosial', 'Kepribadian'],
  data: [85, 80, 88, 82]  // ← Ganti persentase kompetensi
}
```

Tabel nilai di **`index.html`** bagian `#penilaian` juga perlu disesuaikan manual.

---

## 6. Mengubah Warna Tema

Buka **`css/styles.css`**, bagian `:root` di atas:

```css
--primary: #1e3a5f;        /* Biru utama */
--accent-gold: #d4af37;    /* Aksen emas */
```

Ganti kode warna hex sesuai selera (tetap kontras agar teks terbaca).

---

## 7. Teks Animasi (Typing Effect)

Di **`js/script.js`**:

```javascript
typingText: 'Menjadi Guru Profesional untuk Mewujudkan Pendidikan yang Bermakna',
typingSpeed: 60,    // Semakin kecil = semakin cepat
```

---

## 8. Upload ke Google Sites / Wix / Canva

| Platform | Cara |
|----------|------|
| **HTML hosting** | Upload seluruh folder ke Netlify, GitHub Pages, atau 000webhost — drag folder `porto uts` |
| **Google Sites** | Salin teks & gambar per section; embed iframe jika hosting di Netlify |
| **Wix** | Import tidak langsung; gunakan sebagai referensi desain atau embed via HTML iframe |
| **Canva Website** | Salin konten & visual; animasi advanced perlu tetap di HTML |

**Rekomendasi:** Hosting folder HTML utuh memberikan semua fitur (dark mode, musik, grafik).

---

## 9. Dark Mode

Sudah otomatis. Pengunjung klik ikon bulan/matahari di navbar. Pilihan tersimpan di browser (localStorage).

---

## 10. Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Foto tidak muncul | Pastikan file ada di `images/` dan nama path benar |
| PDF tidak terbuka | Cek file ada di `documents/`; nama huruf besar/kecil harus sama |
| Musik tidak play | Browser blok autoplay — klik tombol play manual |
| Grafik kosong | Pastikan koneksi internet (Chart.js dari CDN) |
| Layout rusak di HP | Sudah responsive; refresh halaman |

---

## Kontak Pengembangan

Jika perlu bantuan lebih lanjut, edit bagian **Kontak** di `index.html` dengan data Anda yang sebenarnya.

**Selamat menggunakan E-Portfolio PPG Anda!**
