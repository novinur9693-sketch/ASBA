# ASBA Adventure: The Mystery of Acid and Base

Game edukasi interaktif berbasis browser untuk materi **Asam Basa**, Kimia kelas XI SMA / Fase F.
Pemain berperan sebagai penjelajah muda berjas lab putih yang menyelamatkan Laboratorium Kimia Alam dengan mengumpulkan bahan, membuat indikator alami, dan menghitung pH.

Game ini murni HTML, CSS, dan JavaScript dalam satu file (`index.html`). Tidak perlu instalasi, server khusus, atau koneksi ke layanan lain.

## Cara bermain

1. Isi nama pemain, lalu klik **Mulai Petualangan**.
2. Gerakkan tokoh dengan **tombol panah** atau **WASD**, atau gunakan **konsol ▲ ◀ ▼ ▶** di layar (tahan tombolnya, cocok untuk tablet).
3. Dekati benda, lalu klik benda itu atau tekan tombol **AKSI** (atau tombol **E**).
4. Pada tantangan, seret (drag and drop) bahan ke tujuannya. Di layar sentuh, ketuk bahan lalu ketuk tujuannya.
5. Jawaban salah mengurangi energi ❤️. Jika energi habis, level diulang.
6. Tombol 💡 memberi petunjuk (−2 poin), ⏸ menjeda, dan 🔊 mengatur suara.

## Level

| Level | Judul | Isi |
|---|---|---|
| 1 | The Lost Laboratory | Mengumpulkan 11 sampel dari dapur, wastafel, kebun, warung, dan sumber air. Membaca teori Arrhenius, Brønsted-Lowry, dan Lewis. Mengelompokkan zat menjadi asam, basa, atau netral (lulus minimal 80%). |
| 2 | The Secret of Nature | Menjelajah hutan dan mengumpulkan 5 bahan indikator alami: kubis ungu, bunga sepatu, kunyit, bunga telang, kulit buah naga. |
| 3 | Ekstraksi | Mengekstrak pigmen setiap bahan di laboratorium. |
| 4 | Uji Indikator | Meneteskan indikator ke larutan pH 1, 4, 7, 10, 13, mengamati warna, dan menentukan trayek perubahan warna. |
| 5 | Hitung pH | Menghitung pH asam kuat, basa kuat, asam lemah, dan basa lemah. |

Durasi sekitar 20–30 menit untuk 1 pemain.

## Catatan untuk guru

- Warna indikator pada Level 4 adalah **perkiraan untuk keperluan permainan**. Cocokkan dengan hasil praktikum sebelum dipakai sebagai acuan nilai.
- Level 3–5 disusun dari tujuan pembelajaran karena prompt awal terpotong setelah Level 2. Silakan sesuaikan isinya.
- Skor dan progres tidak disimpan di server dan tidak ada data siswa yang dikirim ke mana pun. Menutup halaman akan mengulang permainan.

## Menjalankan secara lokal

Buka file `index.html` langsung di browser (klik dua kali). Tidak ada dependensi.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misalnya `asba-adventure`), set **Public**.
2. Unggah `index.html` dan `README.md` ke root repository.
   Lewat web: **Add file → Upload files**, lalu **Commit changes**.
   Lewat terminal:
   ```bash
   git init
   git add index.html README.md
   git commit -m "ASBA Adventure"
   git branch -M main
   git remote add origin https://github.com/USERNAME/asba-adventure.git
   git push -u origin main
   ```
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Game bisa dibuka di `https://USERNAME.github.io/asba-adventure/`.

Bagikan tautan itu kepada siswa. Game berjalan di laptop, komputer, dan tablet dengan browser modern (Chrome, Edge, Firefox, Safari).

## Struktur file

```
asba-adventure/
├── index.html   # seluruh game (HTML, CSS, JavaScript)
└── README.md    # dokumentasi ini
```

## Teknologi

HTML5, CSS3, JavaScript (vanilla), Web Audio API untuk efek suara sederhana. Tanpa library eksternal.
