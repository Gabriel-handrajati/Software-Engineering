---
title: Distributed Systems Fundamentals
tags:
  - computer-science
  - distributed-systems
  - architecture
---

## Gambaran Umum

Aplikasi toko bisa terlihat sebagai satu layanan walaupun dijalankan oleh beberapa server. Pemisahan kerja dapat menambah kapasitas atau mengurangi dampak kegagalan satu mesin. Sebagai gantinya, komponen perlu berkomunikasi lewat jaringan dan menghadapi keadaan ketika hanya sebagian sistem masih berfungsi. [1][2]

## Tujuan Belajar

- Mengenali ciri sistem terdistribusi dan membedakannya dari desain terpusat.
- Membedakan client–server dan peer-to-peer.
- Membandingkan horizontal dan vertical scaling pada bottleneck yang sama.

## Prasyarat

Kenali host, link, dan latency dari [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]].

## 1. What Is a Distributed System?

**Distributed system** terdiri dari komponen perangkat lunak yang berjalan pada beberapa komputer dan berkoordinasi melalui jaringan untuk menyediakan layanan atau menyelesaikan pekerjaan. **Node** adalah peserta dalam sistem, seperti sebuah server atau instance. Satu layanan bagi pengguna dapat melibatkan beberapa node tanpa pengguna harus menghubungi semuanya sendiri. [1][2]

## 2. Characteristics of Distributed Systems

Node dapat menjalankan pekerjaan bersamaan, tidak memiliki satu clock fisik yang persis sama, dan dapat gagal secara terpisah. Komunikasi membawa delay dan bisa terputus. Karena itu, tidak mendapat balasan tidak cukup untuk menyimpulkan bahwa operasi gagal. Fitur seperti berbagi resource, failover, atau scaling merupakan tujuan desain yang perlu diwujudkan; menambah node tidak otomatis memberikannya. [1][2][3]

## 3. Centralized vs Distributed Systems

Desain **centralized** menempatkan fungsi penting atau kewenangan pada satu pusat. Desain **distributed** menyebarkan komponen atau data ke beberapa node. Keduanya dapat bertemu: aplikasi dapat berjalan pada banyak server dan masih memakai satu database utama sebagai pusat perubahan data. Saat membandingkan desain, tanyakan bagian mana yang tersebar dan bagian mana yang jika gagal bisa menghentikan layanan. [1][4]

Desain terpusat sering lebih sederhana untuk dioperasikan. Desain terdistribusi menawarkan lebih banyak pilihan pembagian kerja, tetapi menambah kebutuhan koordinasi dan diagnosis antarkomponen. [1][2]

## 4. Client–Server Architecture

Dalam pola **client–server**, client meminta layanan dan server menanganinya. Istilah ini menyatakan peran dalam satu interaksi, bukan jenis mesin yang permanen. Server aplikasi bertindak sebagai server bagi browser sekaligus menjadi client bagi database. Satu peran server juga dapat dilayani oleh banyak instance. [1][4]

Diagram menunjukkan dua instance aplikasi yang tetap memakai satu database bersama. Lapisan aplikasi tersebar, tetapi database masih menjadi dependency yang sama. [1][4]

```mermaid
flowchart LR
  U["Client"] --> L["Pintu masuk layanan"]
  L --> A["Instance aplikasi A"]
  L --> B["Instance aplikasi B"]
  A --> D["Database bersama"]
  B --> D
```

## 5. Peer-to-Peer Architecture

Pada **peer-to-peer (P2P)**, peserta dapat meminta dan menyediakan resource kepada peer lain. Contohnya, perangkat yang mengunduh bagian file dapat sekaligus mengirim bagian yang sudah dimilikinya. Sistem P2P juga bisa memakai layanan pusat untuk menemukan peer; pembagian peran pada pertukaran data tetap berbeda dari topologi kabel atau router yang dilewati. [4]

## 6. Horizontal vs Vertical Scaling

**Vertical scaling** menambah kapasitas pada node yang sama, misalnya menambah CPU atau RAM. **Horizontal scaling** menambah node sehingga pekerjaan bisa dibagi. Menambah instance aplikasi stateless biasanya lebih mudah daripada membagi data yang perlu dikoordinasikan. **Stateless** dalam contoh ini berarti request tidak bergantung pada state sesi yang hanya tersimpan di satu instance aplikasi. [1][2][5]

### Contoh Praktis: Kapasitas pada Satu Jalur

Anggap tiap instance aplikasi sanggup memproses `100 request/detik` dan semua request memerlukan database yang mampu menangani `150 request/detik`. Menambah instance aplikasi dari satu ke dua menaikkan kapasitas lapisan aplikasi dari `100` ke `200 request/detik`, tetapi kapasitas jalur ini tetap dibatasi database hingga `150 request/detik` dalam model tanpa overhead. Memperbesar satu instance juga tidak menghapus batas di lapisan database. [2][5]

## Inti Materi

- Sistem terdistribusi memiliki komunikasi jaringan, concurrency, dan kemungkinan gagal sebagian.
- Client–server membagi peran permintaan dan layanan; P2P memungkinkan peserta menjadi pemakai sekaligus penyedia.
- Scaling perlu ditujukan ke bagian yang membatasi kapasitas.

## Latihan Mandiri

1. Mengapa dua instance aplikasi yang memakai satu database belum menghilangkan semua titik kegagalan tunggal?
2. Kapan satu proses dapat berperan sekaligus sebagai client dan server?
3. Apakah penggunaan server pusat untuk menemukan peer menghilangkan pola P2P pada pengiriman file?
4. Menambah RAM pada server yang sama termasuk scaling apa?
5. Pada contoh dua instance, mengapa kapasitas jalur tidak mencapai `200 request/detik`?

<details>
<summary>Kunci jawaban</summary>

1. Database masih menjadi dependency bersama dan kegagalannya dapat memengaruhi keduanya.
2. Misalnya saat menerima permintaan browser, lalu meminta data dari database.
3. Tidak. Penemuan peer dapat terpusat, sementara bagian file dipertukarkan langsung antarpeserta.
4. Vertical scaling.
5. Setiap request tetap melewati database yang terbatas pada `150 request/detik`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]] — cara node mengirim permintaan dan pesan.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]] — latency, kegagalan sebagian, dan clock.
- [[01. Foundations/Computer Science/09. Distributed Systems/Reliability and Scalability|Reliability & Scalability]] — pembagian trafik, caching, dan failover.

## Referensi

1. Maarten van Steen dan Andrew S. Tanenbaum, [_Distributed Systems_](https://www.distributed-systems.net/index.php/books/ds4/), edisi ke-4, 2023, bagian pengantar dan arsitektur.
2. MIT, [6.5840: Distributed Systems](https://pdos.csail.mit.edu/6.5840/), untuk fault tolerance, replication, dan consistency.
3. Leslie Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), _Communications of the ACM_, 21(7), 1978.
4. IETF, [RFC 5694: Peer-to-Peer (P2P) Architecture: Definition, Taxonomies, Examples, and Applicability](https://www.rfc-editor.org/rfc/rfc5694.html) (2009), §2 untuk client–server, P2P, dan desain hybrid.
5. Microsoft Azure Architecture Center, [Autoscaling](https://learn.microsoft.com/en-us/azure/architecture/best-practices/auto-scaling), untuk pilihan scaling dan dependency yang menjadi bottleneck.

Daftar rujukan umum: [[References & Research Sources]].
