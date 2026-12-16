NexTop – Prototipe PWA (statik, data dummy)

Isi paket: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png

Menjalankan:
  1. Unggah semua berkas ke satu folder di hosting statis HTTPS (GitHub Pages, Netlify, Cloudflare Pages).
     Service worker dan kamera hanya bekerja pada HTTPS atau http://localhost.
  2. Uji lokal: di folder ini jalankan  python3 -m http.server 8080  lalu buka http://localhost:8080
  3. Chrome/Edge Android: ketuk tombol "Pasang" di aplikasi atau menu > Tambahkan ke layar utama.
     iOS Safari: Bagikan > Tambah ke Layar Utama.
  4. Setelah dibuka sekali saat online, aplikasi tetap terbuka saat offline.

Akun demo (kata sandi: demo): customer@, penjual@, agen@, admin@, owner@ + nextop.test
Data tersimpan di penyimpanan lokal peramban. Tombol "Setel ulang data dummy" ada di layar login.
