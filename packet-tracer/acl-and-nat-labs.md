# Catatan Lab Cisco Packet Tracer: ACL, Static NAT, Dynamic NAT & PAT

Ringkasan konsep, alur pengujian, dan verifikasi utama dari praktikum jaringan berbasis Cisco Packet Tracer:

## 1. Standard ACL (1–99)
- Menyaring paket berdasarkan **alamat IP sumber (*source IP*)** dan ditempatkan sedekat mungkin dengan **tujuan (*destination*)**.
- Dievaluasi secara *top-down* dengan *implicit deny* di akhir; arah `in` memeriksa sebelum *routing*, sedangkan `out` memeriksa setelah *routing* sebelum keluar *interface*.

## 2. Extended ACL (100–199)
- Menyaring berdasarkan protokol (`ip`, `tcp`, `udp`, `icmp`), **IP sumber**, **IP tujuan**, serta **port aplikasi** (seperti `ftp`/21 dan `www`/80).
- Aturan spesifik diletakkan di atas aturan yang lebih luas, dengan penempatan dan arah *interface* yang sesuai jalur *routing*.

## 3. Static NAT, Dynamic NAT & PAT (Overload)
- Tandai sisi internal dengan `ip nat inside` dan sisi eksternal dengan `ip nat outside`.
- **Static NAT:** Pemetaan tetap *one-to-one* antara *inside local* dan *inside global* (cocok untuk server internal).
- **Dynamic NAT:** Pemetaan dinamis dari *address pool* sesuai ketersediaan IP di *pool*.
- **PAT / NAT Overload:** Pemetaan *many-to-one* ke satu IP publik/antarmuka (`overload`) menggunakan nomor port sebagai pembeda sesi.
- Verifikasi menggunakan `show ip nat translations`, `show ip nat statistics`, `clear ip nat translation *`, dan `debug ip nat` (`undebug all`).
