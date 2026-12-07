---
title: Networking Fundamentals
tags:
  - computer-science
  - networking
---

## Gambaran Umum

Ketika laptop membuka situs, laptop dan server jarang terhubung oleh satu kabel atau satu jaringan yang sama. Data melintasi sejumlah koneksi dan perangkat yang meneruskannya. Materi ini menjelaskan komponen di sepanjang jalur itu, cara jaringan berbagi kapasitas, dan cara membaca performanya. [1][2][3]

## Tujuan Belajar

- Membedakan host, node, link, network edge, dan network core.
- Mengelompokkan jaringan menurut cakupan dan topologi yang relevan.
- Membandingkan packet switching dengan circuit switching.
- Menghitung throughput, goodput, dan komponen dasar latensi pada contoh sederhana.

## 1. What Is Computer Networking?

**Computer networking** adalah kegiatan menghubungkan perangkat agar dapat bertukar data dan menggunakan layanan. Jaringan dapat terdiri dari dua perangkat yang terhubung langsung atau banyak perangkat yang terhubung melalui mesin perantara. Media koneksinya bisa berupa kabel tembaga, serat optik, atau gelombang radio. Agar pertukaran dapat dipahami, perangkat mengikuti aturan komunikasi yang disebut **protocol**. [1][2]

## 2. What Is the Internet?

**Internet** adalah jaringan global yang menghubungkan banyak jaringan independen. Operator yang berbeda bekerja sama meneruskan trafik, sementara **Internet Protocol (IP)** menyediakan cara bersama untuk mengalamatkan dan meneruskan paket lintas jaringan. Internet membawa berbagai layanan; **Web** adalah salah satu layanan di atasnya, sama seperti email memakai Internet tanpa harus memakai Web. [1][2][4]

## 3. Network Edge & Network Core

**Network edge** mencakup perangkat akhir dan koneksi aksesnya. **Network core** adalah bagian perantara tempat router menghubungkan jaringan dan meneruskan paket. Contoh berikut menunjukkan jalur konseptual; Internet tidak memiliki satu pusat tunggal dan lintasan sebenarnya dapat berbeda antarpermintaan atau arah trafik. [1][2]

```mermaid
flowchart LR
  A["Laptop"] -->|Wi-Fi| B["Router akses"]
  B --> C["Jaringan ISP"]
  C --> D["Router antarjaringan"]
  D --> E["Jaringan pusat data"]
  E --> F["Server web"]
```

Laptop dan server berada di sisi edge. Di antara keduanya, **ISP** (_Internet Service Provider_) menyediakan akses, dan beberapa jaringan meneruskan paket sampai tujuan. Router rumah juga dapat menghubungkan jaringan lokal ke ISP. [1][2]

## 4. Hosts, Nodes & Links

- **Host** adalah perangkat akhir yang menjalankan aplikasi pengirim atau penerima, misalnya laptop, ponsel, atau server.
- **Node** adalah istilah yang lebih luas untuk satu titik dalam jaringan. Dalam diagram ini, host dan router sama-sama node.
- **Link** adalah koneksi antar-node yang bertetangga pada suatu jaringan. Link bisa _point-to-point_ atau memakai media bersama. **Path** atau jalur menyusun beberapa link dari sumber ke tujuan. [1][4]

Saat mendiagnosis gangguan, bedakan satu link dengan jalur penuh. Wi-Fi yang aktif menunjukkan koneksi lokal tersedia, tetapi tidak membuktikan semua bagian menuju server berfungsi. [1][3]

## 5. Network Types (PAN, LAN, MAN, WAN)

Singkatan ini menggambarkan cakupan dan konteks penggunaan. Cakupannya tidak mempunyai satu batas kilometer yang berlaku untuk semua teknologi. [1][5]

| Jenis                             | Cakupan umum                                    | Contoh                                                                |
| --------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------- |
| PAN (_Personal Area Network_)     | Di sekitar seseorang atau perangkat pribadi.    | Ponsel dan perangkat wearable yang terhubung nirkabel.                |
| LAN (_Local Area Network_)        | Area lokal, seperti rumah, kantor, atau gedung. | Perangkat kantor yang terhubung melalui Ethernet atau Wi-Fi.          |
| MAN (_Metropolitan Area Network_) | Area perkotaan atau metropolitan.               | Jaringan operator yang menghubungkan beberapa gedung dalam satu kota. |
| WAN (_Wide Area Network_)         | Wilayah geografis luas.                         | Jaringan perusahaan yang menghubungkan kantor di beberapa kota.       |

## 6. Network Topologies

**Topology** adalah susunan hubungan antar-node. **Topologi fisik** menjelaskan koneksi terpasang, sedangkan **topologi logis** menjelaskan bagaimana hubungan komunikasi terlihat bagi protokol atau perangkat. Misalnya, beberapa koneksi fisik di jaringan switch dapat menyediakan lintasan cadangan, sementara protokol hanya mengaktifkan sebagian lintasan untuk meneruskan trafik. [1][6]

| Topologi | Susunan                                                                             | Pertimbangan                                                                             |
| -------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Bus      | Sejumlah node berbagi satu jalur utama.                                             | Sederhana, tetapi gangguan pada jalur bersama dapat berdampak luas.                      |
| Star     | Node terhubung ke satu perangkat pusat.                                             | Kerusakan satu link biasanya lokal; kegagalan perangkat pusat dapat memutus banyak node. |
| Ring     | Node tersusun membentuk cincin.                                                     | Dampak putusnya satu link bergantung pada ketersediaan lintasan cadangan.                |
| Mesh     | Node memiliki beberapa hubungan; pada full mesh setiap pasangan terhubung langsung. | Jalur alternatif meningkatkan pilihan rute, dengan biaya link dan pengelolaan tambahan.  |

## 7. Packet Switching vs. Circuit Switching

Pada **packet switching**, data dikirim sebagai paket. Paket dari beberapa aliran bergantian memakai kapasitas link. Jika paket tiba lebih cepat daripada link dapat mengirimnya, paket dapat mengantre; jika buffer penuh, paket bisa dibuang. Pemakaian bersama ini cocok ketika aplikasi mengirim dalam lonjakan, tetapi waktu tunggu dapat berubah menurut beban. Internet memakai packet switching. [1][2][3]

Pada **circuit switching**, sebuah sirkuit disiapkan dan resource di sepanjang jalur dicadangkan selama komunikasi. Contohnya adalah sambungan telepon tradisional berbasis sirkuit. Kapasitas yang dicadangkan tersedia bagi sambungan itu, tetapi dapat menganggur saat penggunanya tidak mengirim. [1][2]

## 8. Network Protocols & Standards

**Protocol** menentukan format pesan, arti nilai atau operasi, dan apa yang dilakukan ketika pesan diterima. **Standard** menyediakan spesifikasi yang dapat diikuti banyak implementasi agar saling bekerja. Sebagai contoh, IEEE 802 mencakup keluarga standar untuk jaringan lokal dan metropolitan, termasuk Ethernet dan wireless LAN, sementara IETF mendokumentasikan IPv6 dalam RFC 8200. **RFC** adalah seri publikasi; status setiap dokumen perlu diperiksa karena tidak semua RFC adalah Internet Standard. [4][5][7]

## 9. Bandwidth, Throughput & Goodput

- **Bandwidth** pada konteks kapasitas link berarti laju nominal yang dapat dibawa, biasanya dalam bit per detik. Dalam konteks sinyal, istilah yang sama dapat berarti lebar rentang frekuensi dalam hertz.
- **Throughput** adalah laju data yang benar-benar diukur pada titik dan lapisan tertentu.
- **Goodput** adalah laju data berguna yang diterima aplikasi, dengan penghitungan yang mengecualikan overhead protokol dan pengiriman ulang. Pembandingan masuk akal bila arah dan interval pengukurannya sama. [3][8]

Contoh: pada link `100 Mb/s`, pengukuran selama `4` detik mencatat `16 MB` trafik yang terkait dengan satu transfer, tetapi hanya `12 MB` data aplikasi unik yang diterima. Dengan satuan desimal, throughput di titik ukur adalah `16 × 8 ÷ 4 = 32 Mb/s`, dan goodput aplikasi `12 × 8 ÷ 4 = 24 Mb/s`. Kapasitas nominal `100 Mb/s` tidak berarti aplikasi menerima data berguna sebesar itu. [3][8]

## 10. Latency, Jitter & Packet Loss

**Latency** adalah waktu tunda. Untuk satu arah, komponen dasarnya mencakup pemrosesan paket, antrean, waktu menempatkan bit ke link (**transmission delay**), dan waktu sinyal merambat (**propagation delay**). **Round-trip time (RTT)** mengukur pergi-pulang. RTT tidak selalu dua kali delay satu arah karena jalur dan antrean dapat berbeda. [3][9]

**Jitter** dalam pemantauan sering merujuk pada variasi delay antar-paket; sebutkan metode pengukurannya. **Packet loss** berarti paket uji tidak teramati sampai ke tujuan dalam batas waktu pengukuran. Latensi tinggi, variasi delay tinggi, dan loss adalah gejala berbeda: audio bisa tersendat karena paket datang tidak teratur meskipun rata-rata latensinya rendah. [9]

### Contoh Praktis: Hitung Dua Komponen Delay

Untuk paket `1.500 byte` pada link `100 Mb/s`, transmission delay adalah `1.500 × 8 ÷ 100.000.000 = 0,12 ms`. Jika jarak lintasan `600 km` dan kecepatan rambat `200.000 km/s`, propagation delay adalah `600 ÷ 200.000 = 3 ms`. Total kedua komponen itu adalah `3,12 ms` satu arah dalam model satu link, dengan mengabaikan overhead tambahan, antrean, dan pemrosesan. Menaikkan kapasitas link mengurangi transmission delay untuk paket yang sama, tetapi tidak mengubah propagation delay jika lintasan dan mediumnya tetap. [3]

## Inti Materi

- Internet menghubungkan banyak jaringan; host bertukar data melalui jalur yang terdiri dari beberapa link.
- Topologi membantu memperkirakan cakupan gangguan dan ketersediaan jalur alternatif.
- Packet switching berbagi kapasitas antarpaket; circuit switching mencadangkan resource untuk sambungan.
- Kapasitas, throughput, goodput, delay, dan loss menjawab pertanyaan performa yang berbeda.

## Latihan Mandiri

1. Wi-Fi laptop masih terhubung, tetapi situs tidak merespons. Mengapa status link lokal belum membuktikan server dapat dijangkau?
2. Pada topologi star, bandingkan dampak putusnya satu kabel endpoint dengan matinya switch pusat.
3. Mengapa antrean dapat bertambah pada jaringan packet switching ketika beberapa host mengirim secara bersamaan?
4. Selama `2` detik, alat mencatat `6 MB` trafik. Aplikasi menerima `5 MB` data unik. Berapa throughput dan goodput?
5. Apa yang berubah pada transmission delay dan propagation delay jika kapasitas link digandakan, sementara ukuran paket, lintasan, dan medium tetap?

<details>
<summary>Kunci jawaban</summary>

1. Status Wi-Fi hanya memberi bukti tentang bagian awal jalur. Bagian sesudahnya, seperti jaringan ISP atau koneksi ke server, masih bisa bermasalah.
2. Satu kabel putus biasanya hanya memutus endpoint itu. Switch pusat yang mati dapat memutus semua endpoint yang bergantung padanya.
3. Paket dari beberapa sumber berbagi link. Jika laju kedatangan gabungannya melebihi laju pengiriman, paket menunggu dalam buffer.
4. Throughput `6 × 8 ÷ 2 = 24 Mb/s`; goodput `5 × 8 ÷ 2 = 20 Mb/s`.
5. Transmission delay menjadi separuh. Propagation delay tetap sama.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/Network Architecture and Models|Network Architecture & Models]] — layer, model OSI dan TCP/IP, serta bentuk data di setiap lapisan.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — pengukuran, baseline, dan diagnosis performa.

## Referensi

1. Larry L. Peterson dan Bruce S. Davie, _Computer Networks: A Systems Approach_ — [§1.2 Requirements](https://book.systemsapproach.org/foundation/requirements.html), untuk link, node, sharing, dan switching.
2. Internet Society, [How It Works](https://www.internetsociety.org/internet/how-it-works/), untuk Internet sebagai jaringan dari banyak jaringan; James F. Kurose dan Keith W. Ross, [_Computer Networking: A Top-Down Approach_](https://gaia.cs.umass.edu/kurose_ross/index.php), edisi ke-9, Bab 1, untuk network edge dan core.
3. Peterson dan Davie, _Computer Networks: A Systems Approach_ — [§1.5 Performance](https://book.systemsapproach.org/foundation/performance.html), untuk bandwidth, throughput, dan komponen delay.
4. IETF, [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200.html) (2017), terutama §2 untuk istilah node, host, router, dan link.
5. IEEE, [IEEE 802 LAN/MAN Standards Committee](https://www.ieee802.org/), dan [IEEE 802.15.4-2020: Standard for Low-Rate Wireless Networks](https://standards.ieee.org/ieee/802.15.4/7029/), untuk contoh keluarga standar jaringan.
6. IBM, [What is network topology?](https://www.ibm.com/think/topics/network-topology), untuk topologi fisik dan logis serta pola bus, star, ring, dan mesh.
7. IETF, [RFCs](https://www.ietf.org/process/rfcs/), untuk fungsi publikasi RFC dan kategori dokumennya.
8. IETF, [RFC 5166: Metrics for the Evaluation of Congestion Control Mechanisms](https://www.rfc-editor.org/rfc/rfc5166.html) (2008), §2 untuk konsep throughput dan goodput.
9. IETF, [RFC 2681: A Round-trip Delay Metric for IPPM](https://www.rfc-editor.org/rfc/rfc2681.html) (1999), [RFC 3393: IP Packet Delay Variation Metric for IP Performance Metrics (IPPM)](https://www.rfc-editor.org/rfc/rfc3393.html) (2002), serta [RFC 7680: A One-Way Loss Metric for IP Performance Metrics (IPPM)](https://www.rfc-editor.org/rfc/rfc7680.html) (2016).

Daftar rujukan umum: [[References & Research Sources]].
