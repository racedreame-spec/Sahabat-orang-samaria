# Sahabat Orang Samaria

Aplikasi web (PWA) cerita Alkitab untuk anak: 64 cerita Perjanjian Baru dengan komik bergambar, ayat emas, dan kuis.
Bisa dipasang di layar utama HP dan dipakai tanpa internet.

## Isi repo
- `index.html`: seluruh aplikasi (cerita, ayat, kuis, tampilan)
- `sw.js`: service worker untuk mode offline
- `manifest.webmanifest` dan `icon-*.png`: pengaturan dan ikon aplikasi
- `.github/workflows/pages.yml`: menerbitkan otomatis ke GitHub Pages

## Fitur
- **Cerita:** 64 cerita, masing-masing dengan komik 6 panel yang bisa digeser ke samping, nomor panel kecil, dan keterangan teks dalam beberapa bentuk. Teks bisa dibacakan.
- **Ayat emas:** pencarian ayat berdasarkan perasaan atau kata kunci (misalnya takut, sedih, senang).
- **Kuis:** tiga level (Mudah, Sedang, Sulit), bisa dipilih per kitab (Matius, Markus, Lukas, Yohanes, Kisah Para Rasul, Wahyu). Nilai terbaik per kitab dan level tersimpan di HP. Setelah menjawab, aplikasi menampilkan sumber jawaban dari Alkitab (kitab, pasal, dan ayat). Tombol "Kuis cerita ini" di akhir setiap cerita hanya memuat soal dari cerita itu. Kuis dari menu Kuis tetap acak.
- **Tampilan:** zoom layar dikunci supaya tampilan stabil untuk anak.

## Cara menerbitkan
1. Unggah semua berkas ke repo (cabang `main`).
2. Buka **Settings → Pages**, pada **Source** pilih **GitHub Actions**.
3. Buka tab **Actions** dan tunggu "Terbitkan ke GitHub Pages" selesai (tanda centang hijau).
4. Alamat aplikasi: `https://NAMA-GITHUB.github.io/NAMA-REPO/`

Setiap kali berkas diubah dan di-commit ke `main`, aplikasi terbit ulang sendiri.
Versi cache di `sw.js` diganti otomatis oleh workflow, jadi tidak perlu diubah manual.

## Catatan komik
Komik digambar dengan SVG dari data di `index.html` (daftar `KM`), jadi tidak ada berkas gambar tambahan dan tetap bisa dipakai offline.
Wajah karakter berubah (sedih, kaget, gembira) otomatis dari kata kunci pada keterangan panel.
Gambar masih sederhana. Beberapa adegan memakai ikon pengganti.

## Catatan isi
Teks cerita dan ayat ditulis ulang dengan bahasa anak (parafrase), bukan kutipan persis
terjemahan Alkitab. Sebaiknya dicek oleh guru atau orang yang paham isi Alkitab sebelum dipakai mengajar.
