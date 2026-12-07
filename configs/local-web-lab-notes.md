# Catatan Lab Jaringan & Akses Web Server Lokal

## 1. Kaitan Topologi Lab dengan Web Server
- Layanan web lokal (`portfolio.local` / *reverse proxy* / dashboard lab) bergantung pada resolusi nama/host, IP address antarmuka, dan aturan firewall/routing yang benar.
- Saat menguji perubahan pada web server atau proxy, pisahkan masalah jaringan (IP, gateway, rute, port 80/443) dari masalah aplikasi/aset web (path file, permission, cache browser).

## 2. Urutan Pengecekan Singkat
1. Pastikan antarmuka jaringan aktif dan IP/gateway sesuai segmen lab.
2. Cek keterjangkauan host/port (`ping` dan uji koneksi HTTP/TLS).
3. Jika akses gagal, cek tabel routing, ACL/firewall, lalu log web server/proxy.
