# Standar Konfigurasi & Verifikasi Lab Jaringan

## 1. Konvensi Penamaan Perangkat
- Router utama / gateway: `R1-GW`, `R2-CORE`
- Switch distribusi / akses: `SW1-DIST`, `SW2-ACCESS`
- Server layanan lokal: `SRV-NGINX`, `SRV-IOT`

## 2. Alokasi Subnet Lab
- `10.10.10.0/30` — Point-to-point antar-router (Static / OSPF)
- `192.168.10.0/24` — Segmen klien & administrasi
- `192.168.20.0/24` — Segmen server & reverse proxy
- `192.168.30.0/24` — Segmen node sensor / IoT

## 3. Checklist Verifikasi Wajib
1. Cek tabel routing (`ip route print` di RouterOS / `show ip route` di Cisco IOS).
2. Uji konektivitas end-to-end antar-VLAN dan jalur NAT keluar.
3. Validasi rule ACL / firewall filter agar hanya port layanan yang diizinkan.
