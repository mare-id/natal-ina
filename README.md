# Tertib Acara Natal Ina HKBP Hutaraja 2026

Aplikasi web statis (satu halaman, tanpa build) untuk tertib acara Perayaan Natal Ina, 22 Desember 2026.
Dioptimalkan untuk HP, bisa dipasang di layar utama, dan jalan offline setelah sekali dibuka.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub (mis. `tertib-natal-2026`), lalu upload semua file di folder ini ke root repository.
2. Buka **Settings > Pages**. Di **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
3. Tunggu 1-2 menit. Alamatnya: `https://<username>.github.io/tertib-natal-2026/`
4. Bagikan alamat itu atau buat QR code-nya untuk jemaat.

(Vercel atau Netlify juga bisa: import repository, tanpa build command, output di root.)

## Pasang di layar utama HP
- Android (Chrome): menu ⋮ > Tambahkan ke layar utama / Instal aplikasi.
- iPhone (Safari): tombol Bagikan > Tambah ke Layar Utama.

## Mengubah isi
Semua acara ada di array `ITEMS` di dalam `index.html`. Setelah mengubah isi, naikkan `VERSI` di `sw.js` (mis. `natal26-v2`) supaya HP jemaat mengambil versi terbaru.

## Berkas
- `index.html` aplikasi (data, gaya, skrip)
- `sw.js` cache offline
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` agar bisa dipasang
- `logo.png` logo HKBP di sampul
- `penguin.png`, `gifts.png` hiasan natal

## Mode Infocus (proyektor)
Di tampilan desktop (lebar layar 900px ke atas) ada tombol **⛶ Infocus** di bilah atas. Mode ini menampilkan satu slide per layar dengan huruf besar:
sampul, tiap ayat nyanyian, prolog, daftar ayat liturgi, nats, dan penanda Instrumen. Teks otomatis dikecilkan agar muat di layar.
Tombol: ← → atau Spasi pindah slide, F layar penuh, B kosongkan layar, R ganti rasio, Esc keluar. Klik sepertiga kiri layar untuk mundur, sisanya untuk maju.
Posisi acara berjalan ikut berpindah saat slide maju.

Rasio layar bisa dipilih lewat tombol di bawah panggung (Otomatis, 16:9, 16:10, 4:3, 1:1, 21:9) atau tekan R. Pilihan tersimpan di perangkat. Rasio selain Otomatis tampil dengan bar hitam di sisi yang berlebih, jadi pilih sesuai rasio proyektor atau layar.
