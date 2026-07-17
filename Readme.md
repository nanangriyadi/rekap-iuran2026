# Rekap Transfer Peserta — Sheet → GitHub Pages

Menampilkan isi sheet `Form_Responses` secara live di halaman publik, tanpa entri manual. Alurnya:

```
Google Sheet  →  Apps Script (Code.gs, jadi Web App/API)  →  index.html (GitHub Pages, fetch data)
```

## 1. Pasang Code.gs di Google Sheet

1. Buka Google Sheet kamu (yang punya tab `Form_Responses`).
2. Menu **Extensions → Apps Script**.
3. Hapus isi default `Code.gs`, tempel isi file `Code.gs` dari sini.
4. Klik **Deploy → New deployment**.
5. Pilih tipe **Web app**, isi:
   - **Execute as**: Me
   - **Who has access**: Anyone
6. Klik **Deploy**, izinkan akses saat diminta.
7. Salin URL yang muncul (bentuknya `https://script.google.com/macros/s/XXXXX/exec`).

Tes dulu: buka URL itu langsung di browser. Kalau muncul teks JSON berisi data sheet, berarti sudah benar.

> Kalau nanti header sheet berubah atau ada isi baru, **tidak perlu deploy ulang** — cukup refresh halaman index.html, karena Code.gs selalu membaca sheet secara live.
> Kalau kamu **mengedit isi Code.gs**, baru perlu **Deploy → Manage deployments → Edit (ikon pensil) → New version → Deploy**.

## 2. Sambungkan index.html

1. Buka `index.html`.
2. Cari baris:
   ```js
   const API_URL = "PASTE_URL_WEB_APP_DI_SINI";
   ```
3. Ganti dengan URL `/exec` dari langkah sebelumnya.

## 3. Upload ke GitHub Pages

1. Buat repository baru di GitHub (bisa public).
2. Upload `index.html` (Code.gs tidak perlu diupload ke GitHub — dia hidup di Apps Script, bukan di web).
3. Masuk ke **Settings → Pages**, pilih branch `main` dan folder `/root`, simpan.
4. Tunggu 1-2 menit, halaman akan aktif di `https://<username>.github.io/<nama-repo>/`.

## Catatan penting

- **Privasi**: kolom `Email Address` sengaja ditampilkan tersamar (`ab***@gmail.com`) di halaman publik, bukan ditulis penuh — supaya data peserta tetap aman meski halamannya publik. Kalau memang mau ditampilkan penuh, cari fungsi `maskEmail()` di `index.html` dan hilangkan pemanggilannya.
- **Bukti Transfer**: kalau field ini berasal dari upload file di Google Form, isinya otomatis berupa link Google Drive — halaman akan menampilkannya sebagai tombol "Lihat ↗" yang membuka link itu di tab baru.
- **Data selalu baru**: setiap kali index.html dibuka, dia memanggil ulang API — jadi peserta baru yang mengisi form akan otomatis muncul, tidak perlu update manual di kode.
- **Kolom yang dibaca otomatis**: `Timestamp`, `Nama`, `Email Address`, `Wialayah`/`Wilayah`, `Nominal Transfer`, `Bukti Transfer`. Nama header di sheet boleh sedikit berbeda (spasi/kapital), kodenya sudah mencocokkan secara longgar.
