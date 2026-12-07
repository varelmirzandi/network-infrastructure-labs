# Lab Packet Tracer: Static Network Address Translation (NAT)

## 1. Konsep Utama
- Static NAT memetakan satu **Inside Local IP Address** (IP privat di jaringan internal) secara tetap (*one-to-one*) ke satu **Inside Global IP Address** (IP publik/global yang mewakili perangkat di jaringan luar).
- Cocok untuk mengekspos layanan internal (seperti server HTTP/web) agar dapat diakses menggunakan alamat IP publik yang konsisten.

## 2. Konfigurasi & Routing
- Tandai antarmuka sisi lokal dengan `ip nat inside` dan antarmuka sisi luar dengan `ip nat outside`.
- Daftarkan pemetaan tetap menggunakan `ip nat inside source static <inside-local> <inside-global>`.
- Arahkan *static routing* antar-router menuju blok alamat IP publik hasil translasi.

## 3. Verifikasi
- Uji konektivitas (`ping` dan *web browser*) menggunakan alamat IP publik tujuan.
- Periksa tabel pemetaan statis dan sesi aktif dengan `show ip nat translations`.
