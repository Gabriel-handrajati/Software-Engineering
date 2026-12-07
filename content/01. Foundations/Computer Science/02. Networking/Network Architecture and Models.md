---
title: Network Architecture & Models
tags:
  - computer-science
  - networking
  - network-architecture
---

## Gambaran Umum

Arsitektur jaringan dapat dilihat dari dua sisi: **siapa berkomunikasi dengan siapa** dan **bagaimana tanggung jawab komunikasi dibagi**. Client–server dan peer-to-peer menjelaskan peran aplikasi. Model OSI, TCP/IP, dan model Internet lima lapis membantu menelusuri bagaimana data aplikasi dibawa melalui jaringan. [1][2][3][4]

## Tujuan Belajar

- Membedakan client–server dan peer-to-peer serta mengenali sistem yang menggabungkan keduanya.
- Memetakan model OSI, TCP/IP, dan model Internet lima lapis tanpa menganggap semua batasnya identik.
- Menelusuri enkapsulasi, dekapsulasi, dan perubahan frame ketika IP melewati router.
- Menjelaskan mengapa beberapa jaminan hanya dapat diperiksa lengkap di endpoint.

## Prasyarat

Pahami host, router, link, dan packet switching dari [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]].

## 11. Client & Server

Dalam pola **client–server**, client meminta layanan dan server menyediakan layanan itu. Browser, misalnya, meminta halaman kepada web server. Istilah client dan server menyebut **peran dalam interaksi**, sehingga satu proses bisa berperan sebagai server bagi browser sekaligus sebagai client bagi database. [2][5]

Pola ini memungkinkan pengelolaan kebijakan dan data secara terpusat. Satu layanan logis tetap dapat berjalan di banyak mesin; bila kapasitas dan ketersediaannya bergantung pada satu komponen saja, komponen itu dapat menjadi titik kegagalan tunggal. [2][5]

## 12. Peer-to-Peer (P2P) Architecture

Pada **peer-to-peer (P2P)**, peserta atau **peer** dapat meminta sekaligus menyediakan resource kepada peserta lain. Dalam distribusi file, misalnya, perangkat dapat mengambil sebagian data dari satu peer sambil menyediakan bagian yang sudah dimilikinya ke peer lain. Ini membantu menyebarkan beban pengiriman, tetapi ketersediaan data bergantung pada peer yang sedang aktif dan kelengkapan data yang mereka miliki. [5]

P2P tidak mengharuskan seluruh fungsi terdesentralisasi. Sebuah sistem dapat memakai server untuk menemukan peer, lalu mengirim data langsung antar-peer. Arsitektur aplikasi ini berbeda dari topologi fisik: dua peer yang saling bertukar data tetap dapat melewati banyak router. [2][5]

## 13. Network Layers

**Layer** adalah pembagian tanggung jawab. Sebuah layer memakai layanan dari layer di bawahnya dan menyediakan layanan ke layer di atasnya. Protokol menjelaskan bagaimana dua pihak pada layer yang setara memahami pesan. Misalnya, aplikasi menyerahkan data ke **Transmission Control Protocol (TCP)** untuk dikirim sebagai aliran byte yang andal dan berurutan. Aturan TCP menentukan bagaimana pengirim dan penerima menyediakan layanan itu. [1][2][3][6]

Layer membantu memusatkan diagnosis. Jika IP sudah membawa paket ke host tujuan, masalah masih bisa berada pada port transport atau pada semantik aplikasi. Itu sebabnya balasan `ping` tidak cukup untuk memastikan sebuah layanan HTTP tersedia.

## 14. OSI Model (7 Layers)

**Open Systems Interconnection (OSI)** adalah model referensi tujuh layer. Tabel ini menampilkan urutan dari layer terdekat dengan aplikasi hingga media. Fungsi pada tabel menjelaskan model OSI, bukan penempatan wajib setiap protokol Internet modern. [1][2]

| No. | Layer        | Tanggung jawab utama                                                 |
| --- | ------------ | -------------------------------------------------------------------- |
| 7   | Application  | Menyediakan layanan komunikasi untuk proses aplikasi.                |
| 6   | Presentation | Menangani cara data direpresentasikan, termasuk konversi format.     |
| 5   | Session      | Mengelola dialog dan titik sinkronisasi antarentitas.                |
| 4   | Transport    | Menyediakan layanan pemindahan data antara endpoint komunikasi.      |
| 3   | Network      | Menangani pengiriman lintas jaringan dan pemilihan rute.             |
| 2   | Data Link    | Menangani transfer frame pada link lokal dan deteksi kesalahan link. |
| 1   | Physical     | Mentransmisikan bit melalui sinyal pada media.                       |

## 15. TCP/IP Model

Arsitektur Internet yang dijelaskan dalam RFC 1122 menggunakan empat lapisan: **Application**, **Transport**, **Internet**, dan **Link**. Aplikasi mencakup protokol seperti HTTP. Transport mencakup TCP dan UDP. Internet mencakup IP untuk pengalamatan dan penerusan paket, sementara Link menangani pengiriman melalui jaringan yang terhubung langsung. [2][3]

**TCP/IP** juga merupakan nama keluarga protokol, sehingga trafik TCP/IP tidak selalu memakai TCP. Aplikasi yang menggunakan UDP tetap memakai bagian dari keluarga protokol Internet. [3]

## 16. Five-Layer Internet Model

Model lima lapis yang sering dipakai untuk belajar adalah **Application → Transport → Network → Link → Physical**. Ia memisahkan fungsi frame di Link dari transmisi sinyal di Physical, yang dikelompokkan di bawah Link pada ringkasan TCP/IP empat lapis. Nama **Network** pada model lima lapis kira-kira sepadan dengan **Internet** dalam model empat lapis. [2][3][4]

Fungsi OSI Application, Presentation, dan Session umumnya dibahas di bagian Application dalam model Internet, atau diimplementasikan oleh aplikasi dan pustaka terkait. Pemetaan ini membantu orientasi; implementasi nyata tidak harus mengikuti pembagian yang sepenuhnya satu-ke-satu. [1][2][3]

## 17. Encapsulation & Decapsulation

**Encapsulation** menempatkan data dari layer atas sebagai **payload** atau muatan di layer bawah. Layer bawah menambahkan informasi kendalinya sendiri, misalnya header dan, pada sebagian protokol link, trailer. **Decapsulation** membaca informasi tersebut dan menyerahkan muatan yang sesuai ke layer atas. Diagram menyederhanakan satu pengiriman HTTP melalui TCP/IP. [2][3][6][7]

```mermaid
flowchart LR
  subgraph S["Host pengirim"]
    A["Pesan HTTP"] --> B["Segmen TCP"]
    B --> C["Paket IP"]
    C --> D["Frame link pertama"]
  end
  D --> R["Router: baca IP dan buat frame baru"]
  R --> E["Frame link berikutnya"]
  subgraph T["Host penerima"]
    E --> F["Paket IP"]
    F --> G["Segmen TCP"]
    G --> H["Data HTTP"]
  end
```

Pada penerusan IP biasa, router menerima frame link, memeriksa header IP dan memilih link keluar, lalu membungkus paket IP dengan frame yang sesuai untuk link berikutnya. Pada IPv4, router mengurangi **Time to Live (TTL)**, yaitu nilai yang membatasi berapa lama paket dapat terus diteruskan. Router tidak perlu mengurai pesan HTTP untuk melakukan penerusan IP dasar. [3][7]

## 18. Protocol Data Units (Bits, Frames, Packets, Segments)

**Protocol Data Unit (PDU)** adalah satuan data yang diproses sebuah protokol pada lapisannya. Istilah berikut lazim dipakai, tetapi kata _packet_ juga sering dipakai secara umum, sehingga konteksnya penting. [1][2][3][6]

| Lapisan     | Satuan yang lazim disebut                      | Contoh isi atau fungsi                                            |
| ----------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| Application | Pesan atau data aplikasi                       | Request HTTP.                                                     |
| Transport   | Segmen TCP atau datagram UDP                   | Informasi transport seperti port sumber dan tujuan.               |
| Network     | Paket IP                                       | Alamat IP sumber dan tujuan.                                      |
| Link        | Frame                                          | Pada Ethernet, antara lain alamat MAC untuk pengiriman pada link. |
| Physical    | Bit sebagai data yang dikodekan menjadi sinyal | Pola sinyal yang dikirim melalui media.                           |

### Contoh Praktis: Hitung Ukuran Paket IP

Anggap TCP mengirim `100 byte` data aplikasi dalam satu segmen. Dengan header TCP `20 byte` dan header IPv4 `20 byte`, keduanya tanpa opsi, ukuran segmen adalah `120 byte`, dan ukuran paket IPv4 adalah `140 byte`. Ukuran frame link berbeda karena ada informasi link tambahan. Dalam praktik, TCP membawa aliran byte; satu pesan HTTP tidak harus sama dengan satu segmen TCP. [6][7]

## 19. End-to-End Principle

**End-to-end principle** menyarankan agar fungsi yang hanya bisa dijamin lengkap dengan pengetahuan endpoint tetap diperiksa di endpoint. Jaringan dapat membantu dengan pemeriksaan atau pengiriman ulang lokal. Namun bantuan lokal tidak menjamin bahwa aplikasi tujuan benar-benar menerima dan menyimpan hasil yang dimaksud. [8]

Contoh: pada transfer file, pemeriksaan frame di setiap link dapat menangkap sebagian kesalahan transmisi. Untuk memastikan file yang **disimpan** cocok dengan file sumber, aplikasi penerima dapat menghitung hash atas file tersimpan dan membandingkannya dengan nilai yang diperoleh secara tepercaya dari pengirim. Ini menguji hasil akhir, termasuk pemrosesan di luar link. [8]

## Inti Materi

- Client–server dan P2P menjelaskan peran peserta; model layer menjelaskan pembagian tanggung jawab protokol.
- OSI, TCP/IP, dan model lima lapis memberi cara berbeda untuk membaca jaringan yang sama.
- Frame berubah ketika paket IP diteruskan ke link berikutnya; ukuran paket IP berbeda dari ukuran segmen TCP.
- Pemeriksaan lokal berguna, tetapi jaminan atas hasil akhir sering memerlukan pemeriksaan di endpoint.

## Latihan Mandiri

1. Aplikasi mencari peer lewat server terpusat, lalu mengunduh data langsung dari peer. Bagian mana yang client–server dan mana yang P2P?
2. Apa perbedaan utama pembagian layer Link antara model TCP/IP empat lapis dan model Internet lima lapis?
3. Router meneruskan paket IPv4 dari satu link Ethernet ke link Ethernet lain. Mengapa frame link masuk tidak dipakai begitu saja pada link keluar?
4. Sebuah segmen membawa `80 byte` data dengan header TCP dan IPv4 masing-masing `20 byte`. Berapa ukuran segmen dan paket IP?
5. Semua frame lolos pemeriksaan link. Apakah hal ini membuktikan file sudah disimpan dengan benar oleh aplikasi penerima?

<details>
<summary>Kunci jawaban</summary>

1. Pencarian lewat server mengikuti pola client–server; pertukaran data langsung antar-peer mengikuti pola P2P.
2. Model lima lapis memisahkan fungsi transfer frame (Link) dari transmisi sinyal (Physical). Pembagian empat lapis mengelompokkan keduanya di bawah Link.
3. Link keluar memiliki konteks pengiriman dan alamat link tujuan sendiri. Router membuat frame yang sesuai untuk penerima berikutnya.
4. Segmen TCP `100 byte`; paket IPv4 `120 byte`.
5. Tidak. Pemeriksaan link hanya mencakup transfer lokal. Aplikasi perlu memeriksa hasil yang tersimpan di endpoint.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]] — link, jalur, dan packet switching.
- [[01. Foundations/Computer Science/02. Networking/Application Layer and Web Protocols|Application Layer & Web Protocols]] — pesan, operasi, dan pola komunikasi pada application layer.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — diagnosis dari link hingga aplikasi.

## Referensi

1. ITU-T, [Recommendation X.200: Open Systems Interconnection — Basic Reference Model: The Basic Model](https://www.itu.int/rec/T-REC-X.200-199407-I/en) (1994).
2. Larry L. Peterson dan Bruce S. Davie, _Computer Networks: A Systems Approach_ — [§1.3 Architecture](https://book.systemsapproach.org/foundation/architecture.html), untuk layering, OSI, arsitektur Internet, dan encapsulation.
3. IETF, [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122.html) (1989), §1.1.3 untuk lapisan arsitektur Internet.
4. James F. Kurose dan Keith W. Ross, [_Computer Networking: A Top-Down Approach_](https://gaia.cs.umass.edu/kurose_ross/index.php), edisi ke-9, Bab 1, untuk model Internet lima lapis.
5. IETF, [RFC 5694: Peer-to-Peer (P2P) Architecture: Definition, Taxonomies, Examples, and Applicability](https://www.rfc-editor.org/rfc/rfc5694.html) (2009), terutama §2.
6. IETF, [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html) (2022), §2–3 untuk aliran byte dan format segmen.
7. [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.html) (1981), untuk header IPv4; [RFC 894: A Standard for the Transmission of IP Datagrams over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc894.html) (1984), untuk pembungkusan paket IP pada Ethernet.
8. Jerome H. Saltzer, David P. Reed, dan David D. Clark, [End-to-End Arguments in System Design](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf), _ACM Transactions on Computer Systems_ (1984), khususnya contoh transfer file.

Daftar rujukan umum: [[References & Research Sources]].
