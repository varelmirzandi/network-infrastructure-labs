# Catatan Lab Cisco Packet Tracer: Standard ACL, Extended ACL & NAT/PAT

## 1. Standard Access Control List (ACL)
- **Rentang & Fokus:** Menggunakan nomor `1–99` (serta `1300–1999`) dan menyaring trafik hanya berdasarkan **alamat IP sumber (source IP)**.
- **Penempatan & Evaluasi:** Ditempatkan sedekat mungkin dengan **tujuan (destination)** agar tidak memutus akses ke segmen lain secara tidak sengaja; dievaluasi berurutan dari atas ke bawah (*top-down*) dengan *implicit deny* di akhir.
- **Inbound vs Outbound:**
  - `in` (*inbound*): Paket diperiksa saat masuk antarmuka sebelum diproses ke tabel *routing*.
  - `out` (*outbound*): Paket diproses *routing* terlebih dahulu lalu diperiksa sebelum keluar antarmuka.

## 2. Extended Access Control List (ACL)
- **Rentang & Fokus:** Menggunakan nomor `100–199` (serta `2000–2699`) dan menyaring berdasarkan protokol (`ip`, `tcp`, `udp`, `icmp`), **IP sumber**, **IP tujuan**, serta **port aplikasi** (seperti `www`/80 dan `ftp`/21).
- **Urutan & Jalur Trafik:** Aturan izin/blokir yang lebih spesifik diletakkan di atas aturan yang lebih luas, dan antarmuka/arah penerapan dipilih sesuai jalur *routing* agar trafik target benar-benar melewati filter.

## 3. Static NAT, Dynamic NAT & PAT (NAT Overload)
- **Batas Antarmuka:** Tandai sisi jaringan internal dengan `ip nat inside` dan sisi jaringan luar/publik dengan `ip nat outside`.
- **Jenis Translasi:**
  - **Static NAT:** Pemetaan tetap satu-ke-satu (*one-to-one*) antara *inside local IP* dan *inside global IP* (cocok untuk server internal).
  - **Dynamic NAT:** Pemetaan dinamis dari *address pool* (`ip nat inside source list <acl> pool <nama-pool>`) sesuai ketersediaan IP di *pool*.
  - **PAT / NAT Overload:** Pemetaan banyak-ke-satu (*many-to-one*) ke satu IP publik/antarmuka (`overload`) yang dibedakan oleh nomor port.
- **Verifikasi:** Gunakan `show ip nat translations`, `show ip nat statistics`, `clear ip nat translation *`, dan `debug ip nat` (matikan kembali dengan `undebug all`).
