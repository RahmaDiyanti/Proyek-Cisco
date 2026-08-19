# Simulasi Jaringan Topologi Tree - Cisco Packet Tracer

## Deskripsi
Projek ini membuat simulasi jaringan dengan topologi Tree/Hierarchical. 
Topologi tree dipilih karena cocok untuk jaringan berskala menengah dan mudah dalam manajemen.

## Spesifikasi Jaringan
- Jumlah Server: 2 Unit (Server-PT)
- Jumlah Hub: 8 Unit (Hub-PT)
- Jumlah Client: 20 Laptop (Laptop-PT)
- Software: Cisco Packet Tracer 8.x

## Topologi
![Topologi Tree.(https://github.com/RahmaDiyanti/Proyek-Cisco/blob/main/Topologi%20Jaringan.png)

## Fitur yang Diimplementasikan
1.  **Konektivitas Antar Device**: Semua 20 laptop dapat terhubung ke 2 server
2.  **Pengujian Koneksi**: Menggunakan ICMP/Ping untuk memastikan koneksi antar device berhasil
   - Contoh: Server1 -> Laptop6
   - Contoh: Server2 -> Laptop11
     Struktur Hirarki: Server sebagai root, Hub sebagai penghubung antar cabang

## Cara Menjalankan
1.  Buka file `Topologi_Tree.pkt` di Cisco Packet Tracer
2.  Masuk ke mode `Simulation` untuk melihat alur paket ICMP
3.  Lakukan `Ping` dari Server ke Laptop untuk tes konektivitas

## Pembelajaran
Dari projek ini saya belajar tentang:
- Perbedaan Hub
