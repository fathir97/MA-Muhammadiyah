# MA Muhammadiyah Kota Bima — Sistem Informasi Sekolah

Web statis (HTML, CSS, JavaScript) tanpa build. Menu: Beranda, Informasi, Belajar, Guru, Kontak, Masuk.

## Struktur

```
index.html      halaman utama (semua menu di dalamnya)
assets/         taruh foto gedung di sini dengan nama gedung.jpg
```

## Mengubah isi

Buka `index.html`, edit blok `SEKOLAH` di awal bagian `<script>`: sambutan, informasi, kegiatan belajar, daftar guru, nomor WhatsApp, alamat, dan email.

## Upload ke GitHub

1. Buat repository baru di github.com, misalnya `ma-muhammadiyah-bima`.
2. Klik **Add file → Upload files**, tarik semua isi folder ini, lalu **Commit changes**.

## Deploy ke Vercel

1. Buka vercel.com dan masuk dengan akun GitHub.
2. Klik **Add New → Project**, pilih repository tadi.
3. Framework Preset: **Other**. Kosongkan Build Command dan Output Directory.
4. Klik **Deploy**. Setiap commit baru ke GitHub otomatis tampil di web.
