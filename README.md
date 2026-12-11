# Kuis Kasih

Kuis Alkitab berbahasa Indonesia dengan sistem ala Family 100. Pemain menebak jawaban survei, setiap jawaban punya poin dan tingkat kebenaran (Sangat Umum, Umum, Langka), dan tersedia 3 kesempatan salah.

## Fitur

- **Kuis Biasa (Acak):** 10 ronde yang dipilih acak dari 48 soal di 6 kategori (Perjanjian Lama, Perjanjian Baru, Yesus dan Mukjizat, Hidup Kristen, Sekolah Minggu, Pra Remaja). Setiap kali dimainkan, soalnya berbeda.
- **Kuis per Cerita Alkitab:** 8 cerita (Penciptaan, Nuh dan Air Bah, Daud dan Goliat, Daniel di Gua Singa, Yunus dan Ikan Besar, Kelahiran Yesus, Yesus Memberi Makan 5000 Orang, Zakheus). Tiap cerita punya ringkasan, bacaan Alkitab, dan 2 ronde yang hanya berisi materi cerita itu.
- Mode Santai dan mode Timer (15 detik per jawaban)
- Fakta dan **Sumber Alkitab** (rujukan pasal dan ayat) di akhir setiap ronde
- Satu file HTML, tanpa instalasi dan tanpa koneksi ke server lain

## Cara menayangkan di GitHub Pages

1. Buat repository baru di GitHub, misalnya `kuis-kasih`.
2. Upload `index.html` dan `README.md` ke repository tersebut.
3. Buka **Settings > Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
5. Simpan. Setelah 1 sampai 2 menit, kuis bisa dibuka di `https://NAMA-GITHUB-KAMU.github.io/kuis-kasih/`.

Untuk mencoba di komputer sendiri, cukup buka `index.html` di browser.

## Cara menambah atau mengubah soal

Buka `index.html` dan cari `var C=[`. Setiap soal berformat (rujukan ayat ditaruh terpisah di daftar `REF`):

```js
["Pertanyaan?", "Fakta atau ayat penutup ronde.",
  [["Jawaban 1", 30, ["sinonim", "ejaan lain"]],
   ["Jawaban 2", 25, []],
   ["Jawaban 3", 20, []],
   ["Jawaban 4", 15, []],
   ["Jawaban 5", 10, []]]]
```

- Angka adalah poin survei. Tingkat kebenaran otomatis: 25 ke atas Sangat Umum, 15 sampai 24 Umum, di bawah 15 Langka.
- Daftar dalam kurung siku terakhir berisi kata lain yang juga dianggap benar.
- Soal baru untuk Kuis Biasa ditambahkan ke kategori dengan `C[0][1].push(...)` (angka 0 sampai 5 menunjukkan urutan kategori), atau buat kategori baru dengan `C.push(["Nama Kategori", [ ...soal... ]])`.
- Sumber Alkitab ditambahkan di objek `REF`, dengan teks pertanyaan sebagai kunci dan rujukan ayat sebagai nilai, misalnya `"Pertanyaan?": "Kejadian 1:1-31"`.
- Waktu timer diubah lewat `T=15` (satuan detik).

### Menambah cerita

Cari `var STORIES=[`. Setiap cerita berformat `["Judul", "Bacaan Alkitab", "Ringkasan", [ronde1, ronde2, ...]]`. Format ronde sama dengan soal biasa, dan bacaan Alkitab cerita otomatis tampil sebagai sumber di akhir setiap ronde.

## Catatan

Poin pada soal adalah contoh, bukan hasil survei sungguhan. Silakan sesuaikan dengan jemaat atau kelas kamu.
