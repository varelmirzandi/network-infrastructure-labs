# Lab Packet Tracer: Extended Access Control List (ACL)

## 1. Konsep Utama
- Extended ACL menggunakan nomor `100-199` (serta `2000-2699`) dan mampu menyaring berdasarkan protokol (`ip`, `tcp`, `udp`, `icmp`), **IP sumber**, **IP tujuan**, serta **nomor port aplikasi** (`ftp`/21, `www`/80).
- Urutan baris sangat menentukan karena evaluasi berjalan *top-down*; aturan spesifik diletakkan sebelum aturan yang lebih umum, dan diakhiri `permit ip any any` bila diperlukan agar tidak terkena *implicit deny any any*.

## 2. Contoh Pola Aturan & Pengujian
- Pemblokiran layanan tertentu (misalnya `eq ftp` atau `eq www`) tidak memblokir protokol lain seperti `ICMP` (`ping`) jika diloloskan oleh aturan berikutnya.
- Penempatan router dan arah antarmuka (`ip access-group ... in` / `out`) harus mengikuti jalur *routing* agar trafik target benar-benar melalui antarmuka yang difilter.

## 3. Verifikasi
- Cek tabel rute (`show ip route`), daftar ACL (`show access-lists`), konfigurasi aktif (`show run`), serta uji akses `ping`, `ftp`, dan HTTP *browser* antar-host dan server.
