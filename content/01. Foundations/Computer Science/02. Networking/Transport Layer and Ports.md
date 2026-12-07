---
title: Transport Layer & Ports
tags:
  - computer-science
  - networking
  - transport-layer
  - tcp
  - udp
---

## Gambaran Umum

Alamat IP membantu paket mencapai host. **Transport layer** membantu data sampai ke endpoint aplikasi yang tepat dan menentukan jaminan apa yang tersedia setelah itu. Browser dan aplikasi lain pada laptop yang sama dapat memakai jaringan bersamaan karena sistem operasi membedakan trafik melalui protokol transport, alamat, dan port. [1][2][3]

## Tujuan Belajar

- Membedakan port, socket, dan identitas koneksi.
- Menelusuri pembukaan, pertukaran data, dan penutupan koneksi TCP.
- Membedakan retransmission, flow control, dan congestion control.
- Menjelaskan perbedaan layanan TCP, UDP, dan QUIC.

## Prasyarat

Pahami pengalamatan dan penerusan paket dari [[01. Foundations/Computer Science/02. Networking/IP Addressing and Network Layer|IP Addressing & Network Layer]] serta pemisahan fungsi antar-layer dari [[01. Foundations/Computer Science/02. Networking/Network Architecture and Models|Network Architecture & Models]].

## 55. Transport Layer Fundamentals

Transport layer menyediakan komunikasi antar-endpoint aplikasi di atas layanan pengiriman paket IP. Protokol transport menambahkan informasi seperti port sumber dan tujuan. **Transmission Control Protocol (TCP)** menyediakan aliran byte yang andal dan berurutan. **User Datagram Protocol (UDP)** menyediakan pertukaran datagram, yaitu pesan yang dikirim sebagai unit terpisah, dengan mekanisme minimal. [1][2][3]

## 56. TCP vs. UDP

| Aspek                 | TCP                                                                 | UDP                                                                                                              |
| --------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Pembukaan             | Membentuk koneksi sebelum pertukaran data normal.                   | Tidak memiliki handshake pada protokol UDP.                                                                      |
| Satuan bagi aplikasi  | Aliran byte; batas penulisan aplikasi tidak dipertahankan.          | Datagram; batas pesan dipertahankan.                                                                             |
| Kehilangan dan urutan | TCP menangani retransmission dan menyerahkan byte secara berurutan. | UDP tidak melakukan pengiriman ulang maupun menjamin urutan atau pengiriman.                                     |
| Laju pengiriman       | TCP memakai flow control dan congestion control.                    | UDP tidak menyediakan keduanya; rancangan aplikasi atau protokol di atasnya perlu menanganinya sesuai kebutuhan. |

UDP dapat menghindari biaya handshake transport dan penantian akibat pengurutan ulang, tetapi manfaatnya bergantung pada kebutuhan aplikasi. Protokol di atas UDP dapat menambahkan handshake dan keandalan sendiri, seperti QUIC. [2][3][8]

## 57. Ports

**Port** adalah nomor 16 bit pada TCP atau UDP, sehingga rentangnya `0–65535`. IANA membagi rentang menjadi System Ports (`0–1023`), User Ports (`1024–49151`), dan Dynamic/Private Ports (`49152–65535`). Port `0` dicadangkan dalam registri. Rentang **ephemeral port**, yaitu port sementara yang dipilih OS untuk koneksi klien, dapat bergantung pada konfigurasi sistem. [2][3][4]

Port adalah kesepakatan untuk menemukan layanan, bukan jaminan protokol aplikasinya. `443/TCP` umum digunakan untuk HTTPS berbasis TCP, sedangkan `443/UDP` dapat dipakai untuk HTTP/3. Nomor yang sama pada TCP dan UDP berada dalam ruang port yang berbeda. [4][8]

## 58. Sockets

**Socket** adalah endpoint komunikasi yang direpresentasikan oleh OS melalui antarmuka pemrograman. Port merupakan salah satu atributnya. Server TCP umumnya menggunakan socket listening untuk menerima permintaan koneksi; `accept()` memberikan socket terhubung terpisah untuk satu koneksi. Beberapa socket terhubung bisa memakai port lokal server yang sama karena endpoint lawannya berbeda. [2][5]

## 59. Multiplexing & Demultiplexing

**Multiplexing** memungkinkan banyak aliran aplikasi memakai sistem pengiriman yang sama. **Demultiplexing** mengarahkan data masuk ke socket yang sesuai. Pada koneksi TCP, pasangan alamat IP dan port lokal serta pasangan alamat IP dan port lawan membedakan koneksi dalam konteks TCP. Untuk UDP, pemilihan socket juga dapat bergantung pada bagaimana socket diikat atau dikaitkan dengan peer tertentu. [2][3][5]

Contoh: satu klien membuka dua koneksi ke layanan `203.0.113.10:443`. Jika klien memakai sumber `192.0.2.20:52001` dan `192.0.2.20:52002`, server dapat membedakan keduanya walaupun alamat serta port tujuannya sama. [2]

## 60. TCP Three-Way Handshake

Handshake TCP menyinkronkan **initial sequence number** kedua arah. `SYN` mengumumkan nomor awal; `ACK` mengonfirmasi penerimaan. Diagram ini memakai nomor ilustratif yang kecil agar perhitungannya terlihat. [2, §3.4–3.5]

```mermaid
sequenceDiagram
  participant C as Klien
  participant S as Server
  C->>S: SYN, Seq 1000
  S-->>C: SYN dan ACK, Seq 5000, Ack 1001
  C->>S: ACK, Seq 1001, Ack 5001
  Note over C,S: Koneksi siap membawa data
```

Nilai `Ack 1001` menunjukkan bahwa server menunggu sequence number berikutnya setelah `SYN` klien. `SYN` memakai satu posisi urutan walaupun tidak membawa byte aplikasi pada contoh ini. Handshake TCP tidak melakukan autentikasi identitas layanan seperti handshake TLS. [2]

## 61. TCP Connection Termination

`FIN` menyatakan bahwa pengirim telah selesai mengirim pada **arahnya sendiri**. Penutupan normal sering terlihat sebagai `FIN` → `ACK` → `FIN` → `ACK`. Setelah pihak pertama mengirim `FIN`, pihak lain masih bisa mengirim data sebelum menutup arahnya. `FIN` dan `ACK` dapat digabung sehingga pertukaran tidak selalu terlihat sebagai empat segmen terpisah. [2, §3.6]

Pihak yang menutup aktif pada alur biasa masuk **TIME-WAIT**, antara lain agar dapat menjawab ulang jika `FIN` dikirim ulang karena ACK terakhir hilang. `RST` menandakan reset yang menghentikan koneksi tanpa menyelesaikan penutupan normal dengan FIN. [2]

## 62. Sequence Numbers & Acknowledgments

TCP memberi nomor pada **posisi byte** dalam aliran masing-masing arah. Untuk segmen data biasa, `Seq` menunjukkan posisi byte pertama, dan acknowledgment kumulatif menunjukkan posisi berikutnya yang diharapkan. Jika server menerima byte `1001`—`1200` secara berurutan, ia dapat mengirim `Ack 1201`. `FIN` juga memakai satu posisi urutan; ACK tanpa `SYN`, `FIN`, atau data tidak memakai posisi baru. [2, §3.4]

## 63. Reliable Data Transfer & Retransmission

TCP menggunakan sequence number, acknowledgment, checksum, serta pengiriman ulang untuk menyerahkan byte yang andal dan berurutan. Jika ada celah urutan, penerima belum dapat menyerahkan byte setelah celah itu sebagai kelanjutan aliran ke aplikasi. Pengirim dapat mengirim ulang data setelah **retransmission timeout (RTO)** atau lebih awal jika menerima bukti kehilangan yang sesuai, misalnya pola ACK duplikat pada mekanisme _fast retransmit_. [2][6][7]

ACK TCP menunjukkan kemajuan penerimaan oleh TCP di pihak lawan. ACK itu tidak membuktikan bahwa aplikasi lawan sudah memproses data atau menyimpan transaksi. [2]

## 64. Flow Control

**Flow control** melindungi kapasitas penerima. Penerima TCP mengumumkan **receive window (`rwnd`)**, yaitu rentang jumlah byte yang bersedia diterima mulai dari posisi yang diakui. Jika aplikasi penerima lambat membaca dan buffer menipis, window bisa menyusut. Pengirim membatasi data sesuai window yang diumumkan. [2][7]

## 65. Congestion Control

**Congestion control** melindungi jalur jaringan dari beban berlebih. Pengirim TCP mengatur **congestion window (`cwnd`)**, antara lain berdasarkan kemajuan ACK dan indikasi kehilangan atau kemacetan. RFC 5681 menjelaskan mekanisme klasik seperti _slow start_ dan _congestion avoidance_. Aplikasi yang mengirim lewat UDP juga perlu memperhatikan dampak trafiknya pada jalur jaringan. [7][9]

Contoh sederhana: jika `rwnd = 12 KiB`, `cwnd = 8 KiB`, dan `2 KiB` data masih belum diakui, batas yang lebih ketat adalah `8 KiB`. Dalam model window sederhana, pengirim masih punya ruang hingga `8 − 2 = 6 KiB` untuk data baru, dengan asumsi tidak ada batas lain. [7]

## 66. UDP Datagrams

Header UDP berukuran **8 byte** dan berisi port sumber, port tujuan, panjang datagram (header dan data), serta checksum. Aplikasi mengirim satu datagram sebagai satu pesan. Berbeda dari stream TCP, dua datagram yang diterima tetap berupa dua pesan terpisah; salah satunya mungkin hilang atau tiba lebih lambat daripada yang lain. [3][5]

## 67. QUIC Protocol

**QUIC** adalah transport yang berjalan di atas UDP, mengintegrasikan handshake TLS 1.3, serta menyediakan koneksi, kontrol kemacetan, dan beberapa stream andal dengan urutan berlaku per stream. **HTTP/3** membawa semantik HTTP di atas QUIC. [8]

Jika sebagian data pada satu stream belum lengkap, data dari stream lain dapat tetap diserahkan ke aplikasi selama tidak ada celah pada urutan data stream itu atau dependensi lain. Stream masih berbagi jalur dan batas laju yang ditentukan congestion control koneksi. Jadi, QUIC mengurangi penantian akibat urutan lintas stream, tetapi kehilangan paket tetap dapat memengaruhi performa. [8]

## 68. Connection-Oriented vs. Connectionless Communication

Dalam komunikasi **connection-oriented**, protokol membangun dan memelihara state bersama mengenai hubungan antar-endpoint; TCP dan QUIC adalah contohnya. Pada **connectionless** seperti UDP, protokol transport tersebut menerima dan mengirim datagram tanpa membentuk koneksi transport bersama lebih dahulu. [2][3][8]

Aplikasi tetap dapat menyimpan state sendiri atau membangun koneksi logis di atas UDP. Karena itu, melihat UDP pada lapisan bawah tidak cukup untuk menyimpulkan bahwa protokol di atasnya tidak memiliki koneksi. [8][9]

## Contoh Praktis: Lacak Satu Celah pada Aliran TCP

Setelah handshake pada subbab 60, anggap klien mengirim tiga segmen masing-masing `200 byte`: `1001`–`1200`, `1201`–`1400`, dan `1401`–`1600`. Segmen kedua hilang. Dengan ACK kumulatif, server dapat tetap melaporkan `Ack 1201` walaupun segmen ketiga sudah tiba, karena byte `1201` masih belum diterima. Setelah kiriman ulang mengisi celah, dan dengan asumsi segmen ketiga tetap tersimpan di buffer, ACK dapat maju ke `1601`. Contoh ini menunjukkan **apa yang dapat diakui**; satu ACK duplikat saja tidak berarti pengirim langsung melakukan fast retransmit. [2][7]

## Inti Materi

- Port membantu memilih socket aplikasi; alamat dan port kedua endpoint membedakan koneksi TCP.
- TCP mengakui posisi byte dan mengirim ulang data bila diperlukan; UDP menjaga batas datagram tanpa menjamin kedatangan.
- Flow control memperhitungkan ruang penerima, sedangkan congestion control memperhitungkan kondisi jalur.
- QUIC menambahkan koneksi, TLS, dan stream di atas UDP.

## Latihan Mandiri

1. Dua klien terhubung ke port TCP `443` pada server yang sama. Informasi apa yang membantu server membedakan kedua koneksi?
2. Klien mengirim `SYN` dengan `Seq 700`, dan server menerima SYN itu. Berapa nilai ACK server, dan mengapa?
3. Penerima mengirim `Ack 1201`, lalu menerima byte `1401`–`1600`. Byte `1201`–`1400` masih hilang. Berapa ACK kumulatifnya sebelum celah terisi?
4. Aplikasi penerima lambat membaca buffer, sedangkan jalur jaringan tidak macet. Mekanisme TCP mana yang langsung membatasi pengirim pada kasus ini?
5. HTTP/3 memakai UDP. Mengapa dua pihak tetap dapat membentuk koneksi dan bertukar data andal?

<details>
<summary>Kunci jawaban</summary>

1. Koneksi dibedakan dari pasangan alamat IP dan port kedua endpoint. Port server dapat sama jika endpoint lawannya berbeda.
2. `Ack 701`, karena `SYN` memakai satu posisi dalam urutan TCP.
3. Tetap `1201`, karena itulah posisi pertama yang belum diterima secara berurutan.
4. Flow control. Penerima dapat mengumumkan `rwnd` yang lebih kecil.
5. QUIC berjalan di atas UDP dan menyediakan state koneksi, handshake, serta stream andal. Jaminan itu berasal dari QUIC.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/IP Addressing and Network Layer|IP Addressing & Network Layer]] — pengalamatan, rute, dan MTU yang mendasari pengiriman transport.
- [[01. Foundations/Computer Science/02. Networking/Application Layer and Web Protocols|Application Layer & Web Protocols]] — koneksi HTTP dan penggunaan QUIC oleh HTTP/3.
- [[01. Foundations/Computer Science/02. Networking/Network Security and TLS|Network Security & TLS]] — autentikasi layanan dan perlindungan kanal.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — membedakan kegagalan koneksi TCP dan respons aplikasi.

## Referensi

1. IETF, [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.html) (1989), §1.1.3 dan §4.
2. IETF, [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html) (2022), terutama §3.1, §3.4–3.6, dan §3.8.
3. Jon Postel, [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768.html) (1980).
4. IETF, [RFC 6335: Internet Assigned Numbers Authority (IANA) Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335.html) (2011), §6; IANA, [Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers).
5. Linux man-pages — [`socket(2)`](https://man7.org/linux/man-pages/man2/socket.2.html), [`accept(2)`](https://man7.org/linux/man-pages/man2/accept.2.html), dan [`udp(7)`](https://man7.org/linux/man-pages/man7/udp.7.html).
6. IETF, [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298.html) (2011).
7. IETF, [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681.html) (2009), terutama §2–3 untuk `rwnd`, `cwnd`, dan fast retransmit.
8. IETF, [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html), [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html), dan [RFC 9002: QUIC Loss Detection and Congestion Control](https://www.rfc-editor.org/rfc/rfc9002.html) (2021); [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html) (2022).
9. IETF, [RFC 8085: UDP Usage Guidelines](https://www.rfc-editor.org/rfc/rfc8085.html) (2017), terutama §1 dan §3.1.

Daftar rujukan umum: [[References & Research Sources]].
