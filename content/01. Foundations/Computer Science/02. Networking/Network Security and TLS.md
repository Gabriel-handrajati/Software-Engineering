---
title: Network Security & TLS
tags:
  - computer-science
  - networking
  - network-security
  - tls
---

## Gambaran Umum

Saat aplikasi mengirim data melalui jaringan, ia perlu memastikan siapa yang menerima data, apakah isi pesan tetap utuh, dan apakah layanan bisa diakses ketika dibutuhkan. **Transport Layer Security (TLS)** melindungi komunikasi antara dua titik. Firewall, segmentasi, dan pengendalian trafik menangani persoalan lain, seperti membatasi pihak yang dapat terhubung dan menjaga kapasitas layanan. [1][2][6][10][11]

## Tujuan Belajar

- Menelusuri handshake TLS 1.3 dan menjelaskan fungsi sertifikat serta kunci sesi.
- Membedakan autentikasi, otorisasi, kerahasiaan, integritas, dan ketersediaan.
- Menjelaskan peran firewall, ACL, VPN, segmentasi, dan Zero Trust.
- Mengenali dampak MITM, pemalsuan DNS, dan DDoS, lalu memilih kontrol pertahanan yang sesuai.

## Prasyarat

Kenali fungsi alamat IP, port TCP, DNS, dan HTTP. Gunakan [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] untuk membedakan kegagalan resolusi nama, koneksi, dan TLS. Konsep izin dan isolasi dibahas di [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]].

## 91. Network Security Fundamentals

Mulai dari aset yang perlu dilindungi dan pihak yang semestinya boleh mengaksesnya. Untuk API pembayaran, misalnya, **confidentiality** berarti data transaksi hanya dapat dibaca pihak yang berwenang, **integrity** berarti perubahan tanpa izin dapat dicegah atau terdeteksi, dan **availability** berarti pengguna yang berwenang dapat memakai layanan saat dibutuhkan. Ketiganya dikenal sebagai **CIA triad**. [1]

Satu kontrol biasanya hanya mencakup sebagian kebutuhan. TLS melindungi kanal, firewall membatasi aliran jaringan, aplikasi memeriksa hak akses, dan pemantauan membantu mengenali gangguan. Penggabungan kontrol dengan fungsi berbeda disebut **defense in depth**. [2][6][10][11]

## 92. TLS (Transport Layer Security)

TLS membentuk kanal komunikasi yang melindungi kerahasiaan dan integritas data serta mendukung autentikasi pihak yang berkomunikasi. Pada HTTPS berbasis TCP, klien membuat koneksi TCP, menyelesaikan handshake TLS, lalu bertukar pesan HTTP melalui kanal tersebut. Web umumnya mengautentikasi server; server juga dapat meminta sertifikat klien, pola yang disebut **mutual TLS (mTLS)**. [2][3]

Perlindungan berlaku di antara titik yang menjalankan TLS. Jika reverse proxy mengakhiri koneksi TLS dan membaca permintaan, koneksi proxy ke aplikasi adalah jalur terpisah yang perlu dinilai dan dilindungi sesuai kebutuhannya. [2][11]

## 93. TLS Handshake

Diagram ini mengikuti **handshake penuh TLS 1.3** dengan sertifikat server dan pertukaran kunci sementara. Diagram mengabaikan resumption, 0-RTT, dan autentikasi klien agar alur utama terlihat. [2, §2 dan §4]

```mermaid
sequenceDiagram
  participant C as Klien
  participant S as Server
  C->>S: ClientHello dan key share klien
  S-->>C: ServerHello dan key share server
  Note over C,S: Kedua pihak menurunkan kunci handshake
  S-->>C: EncryptedExtensions, Certificate, CertificateVerify, Finished
  Note over C: Periksa rantai, nama layanan, tanda tangan, dan Finished
  C->>S: Finished
  C->>S: Permintaan aplikasi dengan kunci trafik klien
  S-->>C: Respons aplikasi dengan kunci trafik server
```

1. `ClientHello` dan `ServerHello` membawa pilihan parameter dan **key share**, yaitu bagian publik untuk pertukaran kunci. Kedua pihak menghitung rahasia bersama tanpa mengirim rahasia itu secara langsung.
2. Setelah `ServerHello`, pesan autentikasi server dilindungi dengan kunci handshake. `Certificate` membawa sertifikat, sedangkan tanda tangan pada `CertificateVerify` menunjukkan server menguasai private key yang terkait dan mengikat identitas itu ke pesan handshake.
3. `Finished` memeriksa integritas rangkaian pesan handshake dan mengonfirmasi bahwa pengirim memiliki kunci yang sesuai. Sesudah handshake berhasil, data aplikasi dilindungi dengan kunci trafik yang diturunkan secara terpisah dari kunci handshake. [2]

## 94. Digital Certificates & Public Key Infrastructure (PKI)

Sertifikat X.509 mengikat public key ke identitas dengan tanda tangan penerbit. **Certificate Authority (CA)** adalah pihak yang menerbitkan sertifikat. **Public Key Infrastructure (PKI)** mencakup CA, sertifikat, trust anchor, dan proses seperti penerbitan, pembaruan, serta pencabutan. [4]

Klien memeriksa apakah sertifikat server dapat dirunut melalui rantai yang valid ke **trust anchor** yang sudah dipercayai, misalnya root CA dalam trust store. Klien juga memeriksa masa berlaku dan apakah nama layanan yang dituju cocok dengan identitas yang relevan di **Subject Alternative Name (SAN)**. Rantai yang valid tidak membuat sertifikat untuk `api.example.com` otomatis sah bagi `billing.example.com`. [4]

## 95. Symmetric vs. Asymmetric Cryptography

- **Symmetric cryptography** memakai rahasia bersama. TLS menggunakan kunci trafik simetris untuk melindungi data aplikasi dengan **AEAD**, yaitu enkripsi yang sekaligus memeriksa integritas data. [2][5]
- **Asymmetric cryptography** memakai pasangan public key dan private key. Dalam contoh handshake, pasangan kunci mendukung pertukaran kunci dan tanda tangan digital. Private key yang dipakai untuk menandatangani membuktikan penguasaan kunci, tanpa dikirim ke klien. [2][5]

TLS memakai kedua pendekatan: operasi kunci publik untuk membentuk dan mengautentikasi kanal, lalu kriptografi simetris untuk pengiriman data yang efisien. [2][5]

## 96. Authentication, Confidentiality & Integrity

**Authentication** menjawab “dengan siapa saya berkomunikasi?”, **confidentiality** menjawab “siapa yang dapat membaca data?”, dan **integrity** menjawab “apakah datanya diubah?”. Pada kanal HTTPS, verifikasi identitas server, enkripsi, dan pemeriksaan integritas memberi jaminan yang berbeda. [1][2][4]

**Authorization** menjawab “operasi apa yang boleh dilakukan?”. TLS yang berhasil tidak otomatis memberi pengguna izin membaca invoice milik orang lain; layanan tetap perlu membuat keputusan akses berdasarkan identitas dan resource yang diminta. [2][11]

## 97. Firewalls & Access Control Lists (ACL)

**Firewall** menerapkan kebijakan atas trafik yang melewati batas jaringan. **Network ACL** adalah daftar aturan logis untuk mengizinkan atau menolak trafik berdasarkan atribut seperti alamat sumber, tujuan, protokol, dan port. ACL dapat menjadi salah satu cara menerapkan kebijakan pada router, firewall, atau platform jaringan. [6]

Filter **stateless** menilai paket secara terpisah, sedangkan firewall **stateful** mempertimbangkan keadaan koneksi sehingga dapat membedakan balasan untuk koneksi yang diizinkan dari koneksi baru. Periksa perilaku aturan default dan urutan evaluasi pada platform yang dipakai. Contoh kebijakan: izinkan reverse proxy mengakses port API dan tolak akses langsung dari segmen internet ke port tersebut. [6]

## 98. VPN & IPsec

**Virtual Private Network (VPN)** menghubungkan host atau jaringan melalui kanal logis di atas jaringan lain, misalnya menghubungkan dua kantor. **IPsec** melindungi trafik pada lapisan IP menurut kebijakan. Dalam **tunnel mode**, paket IP asli dibungkus dalam paket IP baru; gateway dapat menerapkan perlindungan pada paket bagian dalam. **IKEv2** biasa dipakai untuk mengautentikasi peer dan merundingkan parameter serta kunci IPsec. [7]

VPN site-to-site dapat melindungi trafik di antara dua gateway. TLS aplikasi melindungi kanal di antara endpoint TLS, yang bisa melintasi kedua gateway itu. Pilih berdasarkan batas yang perlu dilindungi; keduanya bisa dipakai bersama. [2][7]

## 99. Man-in-the-Middle (MITM) Attacks

Pada **man-in-the-middle**, pihak yang tidak berwenang berada di jalur komunikasi dan berusaha menyamar sebagai endpoint, membaca trafik, atau mengubah pesan. Pada TLS, klien perlu memverifikasi rantai sertifikat dan nama layanan serta bukti penguasaan private key. Enkripsi saja tidak memberi jaminan bahwa pihak di ujung kanal adalah layanan yang dimaksud. [2][3][4]

Jika verifikasi nama gagal, perlakukan itu sebagai kegagalan autentikasi. Periksa URL, konfigurasi proxy, dan sertifikat yang disajikan. Kesalahan konfigurasi juga dapat menghasilkan gejala tersebut, sehingga peringatan sertifikat saja belum membuktikan adanya MITM. [3][4]

## 100. DNS Spoofing & Cache Poisoning

**DNS spoofing** membuat klien atau resolver menerima jawaban DNS palsu. **Cache poisoning** terjadi ketika data palsu tersimpan pada cache resolver dan ikut dipakai untuk menjawab permintaan berikutnya. Dampaknya bisa berupa klien diarahkan ke alamat yang keliru. [8]

**DNSSEC** memberi autentikasi asal dan integritas data DNS untuk rantai yang ditandatangani dan berhasil divalidasi, tetapi tidak mengenkripsi kueri. Jika jawaban DNS mengarah ke server yang salah, klien HTTPS yang memverifikasi nama masih dapat menolak server yang tidak mampu membuktikan identitas yang diminta. DNSSEC dan TLS melindungi bagian yang berbeda. [4][8]

## 101. DoS & DDoS Attacks

**Denial of Service (DoS)** mengganggu ketersediaan layanan, misalnya dengan menghabiskan kapasitas jaringan atau resource aplikasi. **Distributed DoS (DDoS)** menggunakan banyak sumber, sehingga membatasi satu alamat saja sering tidak cukup. Bedakan link yang penuh dari aplikasi yang kehabisan kapasitas: keduanya dapat terlihat sebagai timeout dari sisi pengguna. [9][10]

Bandingkan trafik masuk, latensi, error layanan, dan penggunaan resource dengan baseline. Lonjakan trafik sah juga dapat menimbulkan gejala yang mirip. Jika link sudah jenuh, mitigasi perlu melibatkan penyedia jaringan atau layanan penyaringan di hulu. Jika sumber tekanan ada pada kapasitas aplikasi, pembatasan laju dan pengelolaan kapasitas dapat membantu. [9][10]

## 102. Network Segmentation & Zero Trust

**Network segmentation** membagi jaringan menjadi zona dengan aliran yang dibatasi, misalnya internet → reverse proxy → API → database. Jika aturan hanya mengizinkan koneksi yang dibutuhkan pada setiap batas, gangguan di satu zona memiliki lebih sedikit jalur untuk menjangkau zona lain. [6][11]

**Zero Trust** tidak memberi kepercayaan implisit hanya karena pengguna atau perangkat berada di jaringan internal atau terhubung melalui VPN. Kebijakan akses menilai identitas, resource yang diminta, dan konteks yang relevan. Segmentasi membatasi jalur; keputusan akses berbasis identitas menentukan siapa yang boleh memakai resource di jalur itu. [11]

## Contoh Praktis: Pengguna Membuka API Tagihan

1. Browser menghubungi `billing.example.com`. DNS memberi alamat reverse proxy, lalu browser memverifikasi sertifikat untuk nama itu sebelum mengirim permintaan HTTPS.
2. Proxy meneruskan permintaan melalui koneksi TLS terpisah ke API. Aturan jaringan hanya mengizinkan jalur yang diperlukan; API memeriksa apakah pengguna berhak membaca invoice yang diminta.
3. Jika sertifikat proxy tidak mencakup `billing.example.com`, periksa nama dan sertifikat yang dipilih proxy. Jika TLS valid tetapi API mengembalikan `403`, telusuri keputusan otorisasi. Jika permintaan timeout di beberapa lokasi, ukur dulu apakah gangguan ada pada jalur, proxy, atau API sebelum menyimpulkan penyebabnya. [2][4][6][11]

## Inti Materi

- Handshake TLS menyepakati kunci dan memverifikasi pihak dalam kanal; data aplikasi kemudian dilindungi dengan kunci trafik simetris.
- Sertifikat perlu dipercaya rantainya dan cocok dengan nama yang dituju.
- TLS melindungi kanal; aplikasi menentukan izin, dan kontrol jaringan membatasi jalur yang tersedia.
- DNSSEC memvalidasi data DNS yang ditandatangani. Mitigasi DoS perlu diarahkan ke resource yang jenuh.

## Latihan Mandiri

1. Rantai sertifikat valid, tetapi SAN hanya berisi `api.example.com` sementara klien membuka `billing.example.com`. Bolehkah klien menerima sertifikat itu?
2. Mengapa handshake memerlukan `CertificateVerify` meskipun server sudah mengirim sertifikat?
3. DNS mengembalikan alamat yang salah. Kontrol apa yang membantu pada resolusi DNS dan kontrol apa yang membantu saat klien kemudian membuat koneksi HTTPS?
4. Pengguna terhubung ke jaringan internal melalui VPN. Apakah itu cukup untuk memberinya izin membaca database menurut Zero Trust?
5. Link masuk ke pusat data penuh, tetapi CPU aplikasi masih rendah. Di mana mitigasi sebaiknya diterapkan?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Nama layanan yang diminta harus cocok dengan identitas yang disajikan.
2. Sertifikat memuat public key dan identitas yang dikaitkan dengannya. `CertificateVerify` membuktikan server menguasai private key terkait dan mengikat bukti itu ke handshake yang sedang berlangsung.
3. DNSSEC membantu memeriksa asal dan integritas data DNS yang ditandatangani. Verifikasi sertifikat dan nama di TLS membantu memastikan endpoint HTTPS yang dihubungi dapat membuktikan identitas yang diminta.
4. Tidak. VPN memberi konektivitas. Kebijakan akses masih harus menilai identitas, resource, dan konteks permintaan.
5. Terapkan pengendalian di hulu sebelum link yang jenuh, misalnya melalui penyedia jaringan atau layanan mitigasi DDoS. Pembatasan di aplikasi tidak mengurangi trafik yang sudah melewati link itu.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — mengisolasi masalah DNS, TCP, dan TLS.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — autentikasi, otorisasi, dan isolasi pada OS.

## Referensi

1. NIST, [FIPS 199: Standards for Security Categorization of Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/199/final) (2004).
2. IETF, [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) (2018), terutama §2, §4, §5, dan §7.
3. IETF, [RFC 9325: Recommendations for Secure Use of Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS)](https://www.rfc-editor.org/rfc/rfc9325.html) (2022).
4. IETF, [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile](https://www.rfc-editor.org/rfc/rfc5280.html) (2008), serta [RFC 9525: Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html) (2023).
5. NIST, [SP 800-57 Part 1 Rev. 5: Recommendation for Key Management: Part 1 – General](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) (2020).
6. NIST, [SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) (2009).
7. IETF, [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301.html) (2005), serta [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296.html) (2014).
8. IETF, [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452.html) (2009), serta [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033.html) (2005).
9. IAB, [RFC 4732: Internet Denial-of-Service Considerations](https://www.rfc-editor.org/rfc/rfc4732.html) (2006).
10. CISA, [Understanding and Responding to Distributed Denial-of-Service Attacks](https://www.cisa.gov/resources-tools/resources/understanding-and-responding-distributed-denial-service-attacks).
11. NIST, [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) (2020).

Daftar rujukan umum: [[References & Research Sources]].
