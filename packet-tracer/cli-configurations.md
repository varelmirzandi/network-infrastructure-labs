# Contoh Konfigurasi CLI Cisco Packet Tracer (ACL & NAT/PAT)

Dokumen ini memuat potongan perintah CLI utama yang digunakan pada praktikum Cisco Packet Tracer agar konfigurasi inti dapat dibaca dan dipelajari langsung di repositori.

## 1. Standard ACL (Filter IP Sumber)
```cisco
configure terminal
access-list 10 deny 192.168.2.20 0.0.0.0
access-list 10 permit any
interface fa0/0
 ip access-group 10 out
exit
```

## 2. Extended ACL (Filter Protokol, IP & Port Layanan)
```cisco
configure terminal
access-list 101 permit tcp host 172.16.3.10 172.16.1.0 0.0.0.255 eq ftp
access-list 101 deny ip host 172.16.3.10 172.16.1.0 0.0.0.255
access-list 101 deny tcp host 172.16.3.9 host 172.16.1.100 eq www
access-list 101 deny tcp host 172.16.3.8 host 172.16.1.102 eq www
access-list 101 permit ip any any
interface se2/0
 ip access-group 101 in
exit
interface se3/0
 ip access-group 101 in
exit
```

## 3. Static NAT (One-to-One Mapping)
```cisco
configure terminal
interface fa0/0
 ip nat inside
exit
interface se2/0
 ip nat outside
exit
ip nat inside source static 192.168.10.2 200.0.0.20
ip route 50.0.0.0 255.0.0.0 100.0.0.1
exit
```

## 4. Dynamic NAT & PAT (NAT Overload)
```cisco
configure terminal
interface fa0/0
 ip nat inside
exit
interface se2/0
 ip nat outside
exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool dynpool 200.1.1.1 200.1.1.5 netmask 255.255.255.0
ip nat inside source list 1 pool dynpool
exit
```

Untuk beralih dari Dynamic NAT ke **PAT (NAT Overload)** pada antarmuka keluar:
```cisco
clear ip nat translation *
configure terminal
no ip nat inside source list 1 pool dynpool
ip nat inside source list 1 interface se2/0 overload
exit
```
