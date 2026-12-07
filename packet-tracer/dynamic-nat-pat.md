# Lab Packet Tracer: Dynamic NAT & Port Address Translation (PAT / NAT Overload)

## 1. Dynamic NAT (Address Pool)
- Menggunakan ACL untuk mencocokkan IP sumber lokal (`access-list <no> permit ...`) dan *pool* alamat publik (`ip nat pool <nama> <awal> <akhir> netmask <mask>`).
- Dipasang dengan `ip nat inside source list <no> pool <nama>`.
- Jumlah sesi bersamaan dibatasi oleh ketersediaan alamat IP di dalam *pool*.

## 2. PAT / NAT Overload
- Menggunakan satu alamat IP publik/antarmuka (`ip nat inside source list <no> interface <int-outside> overload`) dan membedakan sesi menggunakan **nomor port** pada lapisan Transport.
- Lebih hemat alamat IPv4 publik dibanding Dynamic NAT berbasis *pool* terpisah.

## 3. Perintah Diagnostik & Verifikasi
- `show ip nat translations` & `show ip nat statistics`: memantau entri translasi aktif dan persentase pemakaian *pool*.
- `clear ip nat translation *`: menghapus entri translasi dinamis yang aktif.
- `debug ip nat` & `undebug all`: memantau proses translasi paket secara langsung lalu menonaktifkan *debug*.
