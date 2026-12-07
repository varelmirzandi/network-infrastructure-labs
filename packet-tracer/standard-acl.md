# Lab Packet Tracer: Standard Access Control List (ACL)

## 1. Konsep Utama
- Standard ACL menggunakan nomor `1-99` (serta `1300-1999`) dan menyaring paket berdasarkan **alamat IP sumber (source IP address)**.
- Ditempatkan sedekat mungkin dengan **tujuan (destination)** agar tidak memutus trafik sah ke jaringan lain.
- Dievaluasi berurutan dari atas ke bawah (*top-down*) dan diakhiri *implicit deny all*.

## 2. Inbound vs Outbound
- **Inbound (`in`):** Paket diperiksa saat masuk antarmuka sebelum diproses ke tabel *routing*.
- **Outbound (`out`):** Paket diproses ke tabel *routing* terlebih dahulu lalu diperiksa sebelum keluar antarmuka.

## 3. Verifikasi
- Periksa rute dengan `show ip route` (kode `C` untuk *connected* dan `S` untuk *static*).
- Periksa daftar aturan dan konfigurasi aktif dengan `show access-list` dan `show run`.
- Uji konektivitas menggunakan `ping` sebelum dan sesudah ACL diterapkan.
