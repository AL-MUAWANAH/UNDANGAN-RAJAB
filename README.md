# Undangan Isra Mi'raj — PHBI Al-Muawanah

Aplikasi web statis (1 file `index.html`, siap GitHub Pages) untuk membuat undangan **Isra Mi'raj Nabi Muhammad SAW 1448 H** dalam 2 versi sekaligus:
- **Versi Cetak A4** — Surat resmi siap cetak 1-per-1 atau massal lengkap dengan logo, tanda tangan digital, dan stempel hijau PHBI pada Ketua Panitia.
- **Versi Digital WA** — Undangan digital bernuansa Hijau Emerald & Emas dengan foto poster, motif geometris Islami, tipografi Islami, dan tautan WhatsApp personal per tamu.

## Cara Upload ke GitHub Pages

1. Login ke [github.com](https://github.com) lalu klik **New repository**.
2. Beri nama repositori (contoh: `undangan-isra-miraj`), pilih **Public**, lalu klik **Create repository**.
3. Klik **uploading an existing file**, lalu seret file `index.html` (dan opsional `README.md`) dari folder ini.
4. Klik **Commit changes**.
5. Buka tab **Settings** → **Pages** (menu kiri).
6. Pada bagian **Source**, pilih **Deploy from a branch**, lalu pada **Branch** pilih `main` dan `/ (root)`, kemudian klik **Save**.
7. Tunggu 1–2 menit. Alamat website Anda akan muncul di atas halaman tersebut, misalnya:
   `https://username.github.io/undangan-isra-miraj/`

## Cara Menggunakan

1. **Atur Alamat Web (Penting untuk Kirim WA):**
   Buka website yang sudah online, masuk ke tab **Acara**, isi kolom **Alamat Web GitHub Pages** dengan URL repo Anda (contoh: `https://username.github.io/undangan-isra-miraj/`).
2. **Input Tamu via Excel / CSV:**
   - Buka tab **Data Excel** → klik **Unduh Template** (atau pakai `Template_Tamu_Undangan.csv`).
   - Isi kolom `Nama`, `No_WA`, dan `Keterangan`, lalu simpan.
   - Unggah kembali file tersebut lewat tombol **Impor File Excel (.xlsx / .csv)**.
3. **Kirim 1-per-1:**
   - Klik **Digital** untuk melihat tampilan undangan digital tamu tersebut.
   - Klik **Kirim WA** untuk langsung membuka WhatsApp dengan pesan sopan dan tautan personal (`?mode=digital&to=Nama+Tamu`). Saat tamu membuka link tersebut, mereka hanya melihat undangan digital layar penuh tanpa panel admin.
   - Klik **Cetak A4** lalu **Cetak / Simpan PDF (A4)** untuk mencetak surat resmi 1 lembar bersih.
4. **Cetak Banyak Sekaligus:**
   Buka tab **Massal**, klik **Ambil dari Excel** (atau tempel 1 nama per baris), lalu klik **Cetak / Simpan PDF (A4)**.
