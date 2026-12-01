# Network Infrastructure & Routing Labs

Dokumentasi topologi jaringan, konfigurasi *routing & switching*, *tunneling*, serta *troubleshooting* untuk **MikroTik RouterOS** dan **Cisco Packet Tracer**.

## Struktur Direktori
- `mikrotik/`
  - `README.md` — Ringkasan lab dan skrip MikroTik.
  - `rb951ui-home-lab.md` — Catatan konfigurasi *home lab* pada perangkat MikroTik RB951Ui.
  - `rb951ui-home-lab.rsc` — Skrip konfigurasi RouterOS (`.rsc`) untuk RB951Ui.
  - `troubleshooting-checklist.md` — Daftar periksa diagnosis dan perbaikan masalah jaringan.
- `packet-tracer/`
  - `README.md` — Ringkasan praktikum Cisco Packet Tracer.
  - `lab-notes.md` — Catatan topologi, *addressing*, ACL, NAT, dan pengujian.

## Cakupan Topik
- **MikroTik RouterOS:** Konfigurasi awal perangkat, *routing* (*static* & *dynamic*), *firewall*, *home lab*, serta alur *troubleshooting*.
- **Cisco Packet Tracer:** Perancangan topologi, segmentasi jaringan, *access control list* (ACL), *Network Address Translation* (NAT), dan verifikasi konektivitas.

## Cara Menggunakan Dokumentasi
- Baca catatan lab (`*.md`) terlebih dahulu untuk memahami skema IP, *interface*, dan tujuan pengujian.
- Tinjau berkas skrip RouterOS (`mikrotik/rb951ui-home-lab.rsc`) baris per baris sebelum diimpor ke router agar tidak menimpa konfigurasi akses aktif.
