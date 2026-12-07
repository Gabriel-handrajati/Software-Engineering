---
title: Communication
tags:
  - computer-science
  - distributed-systems
  - communication
  - messaging
---

## Gambaran Umum

Ketika layanan membutuhkan hasil sekarang, ia dapat meminta balasan secara langsung. Ketika pekerjaan dapat diselesaikan nanti, sebuah pesan dapat diterima dulu dan diproses oleh worker terpisah. Pilihan antarmuka dan pola komunikasi menentukan apa yang bisa diketahui pemanggil ketika terjadi timeout, keterlambatan, atau pengiriman ulang. [1][2][3][4]

## Tujuan Belajar

- Membedakan IPC lokal, RPC, dan REST API.
- Menjelaskan peran message queue, broker, dan acknowledgement.
- Memilih komunikasi synchronous atau asynchronous sesuai kebutuhan hasil.

## Prasyarat

Pahami peran client dan server dari [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Fundamentals|Distributed Systems Fundamentals]] serta request–response dari [[01. Foundations/Computer Science/02. Networking/Application Layer and Web Protocols|Application Layer & Web Protocols]].

## 7. Inter-Process Communication (IPC)

**IPC** memungkinkan proses bertukar data atau notifikasi. Dalam satu mesin, proses dapat memakai pipe, shared memory, atau Unix domain socket. Lintas mesin, aplikasi memakai kanal jaringan dan protokol yang disepakati, sehingga perlu menetapkan format data, batas pesan, dan perilaku saat komunikasi gagal. Unix domain socket sendiri hanya menghubungkan peserta lokal. [1][2][5]

Untuk detail mekanisme lokal, lihat [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]].

## 8. Remote Procedure Calls (RPC)

**RPC** menyajikan operasi jarak jauh seperti pemanggilan prosedur. Client stub mengemas argumen, server menjalankan handler, lalu hasil atau error dikirim kembali. Pada gRPC, antarmuka dapat menjelaskan method dan format pesan yang digunakan kedua sisi. Pemanggilan remote tetap memiliki latency dan kegagalan jaringan; client yang berhenti menunggu belum tentu berarti handler tidak sempat bekerja. [2][6]

## 9. REST APIs

**REST** adalah gaya arsitektur yang memakai constraint seperti antarmuka seragam dan komunikasi stateless. Dalam API HTTP bergaya REST, client dapat mengambil representasi resource dengan `GET /pesanan/101`. Resource adalah pesanan yang diidentifikasi URI; JSON merupakan salah satu representasinya. Endpoint HTTP yang mengembalikan JSON belum tentu memenuhi constraint REST. [3]

RPC sering menonjolkan aksi atau method layanan, sementara REST memakai antarmuka seragam atas resource. Ini perbedaan desain antarmuka, bukan aturan bahwa REST selalu synchronous atau RPC tidak dapat memiliki API asynchronous. [2][3]

## 10. Message Queues

**Message queue** menampung pesan sampai consumer dapat mengambil dan memprosesnya. Queue dapat meredam lonjakan singkat, tetapi bila producer terus lebih cepat daripada consumer, backlog akan bertambah sampai sistem mencapai batas atau menerapkan pengendalian laju. Kebijakan urutan, retensi, dan pengiriman ulang perlu diperiksa pada implementasi yang dipakai. [4]

## 11. Message Brokers

**Message broker** adalah perantara yang menerima dan meneruskan pesan. Pada RabbitMQ, exchange dapat merutekan pesan ke satu atau beberapa queue berdasarkan aturan binding. Satu queue adalah tempat penampungan pesan; broker menyediakan pengelolaan dan perutean untuk kanal-kanal itu. [4]

**Publisher confirm** dan **consumer acknowledgement** menjawab pertanyaan berbeda. Yang pertama memberi tahu publisher bahwa broker telah menangani publikasi sesuai aturan yang dikonfigurasi. Yang kedua memberi tahu broker bahwa consumer telah menangani suatu delivery. Pada konfigurasi yang bisa mengirim ulang pesan belum diakui, consumer yang sudah menjalankan pekerjaan tetapi gagal mengirim ACK dapat menerima pesan itu lagi. [4]

## 12. Synchronous vs Asynchronous Communication

Dalam pola **synchronous**, pemanggilan menunggu jawaban hasil atau kegagalan dalam interaksi yang sama. Dalam pola **asynchronous**, penerimaan pekerjaan dan penyelesaiannya dapat menjadi dua kejadian terpisah. HTTP dapat tetap menjawab segera dengan `202 Accepted` dan sebuah cara untuk melihat status; `202` tidak menyatakan pekerjaan sudah berhasil. [3][7]

### Contoh Praktis: Buat Laporan di Latar Belakang

Diagram menyederhanakan alur penerimaan pekerjaan. API mengembalikan ID setelah sistem menerima pekerjaan menurut kontraknya, worker mengambil pesan dari broker, dan client memeriksa status terpisah. Dengan kemungkinan pengiriman ulang, worker bisa memakai ID pekerjaan untuk mengenali pekerjaan yang sudah selesai. [4][6][7]

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant B as Broker dan queue
  participant W as Worker
  C->>A: Minta pembuatan laporan
  A->>B: Kirim pekerjaan dengan ID
  B-->>A: Konfirmasi penerimaan publikasi
  A-->>C: 202 Accepted dan ID pekerjaan
  B->>W: Serahkan pesan pekerjaan
  Note over W: Simpan hasil atau status
  W-->>B: ACK setelah pekerjaan ditangani
  C->>A: Minta status berdasarkan ID
```

## Inti Materi

- RPC dan REST memberi bentuk antarmuka berbeda di atas komunikasi yang tetap bisa gagal.
- Queue menampung pesan; broker dapat mengelola routing dan delivery.
- Penerimaan pesan atau `202 Accepted` tidak sama dengan hasil kerja yang sudah selesai.

## Latihan Mandiri

1. Mengapa sebuah panggilan RPC tidak aman disamakan dengan pemanggilan fungsi lokal?
2. Dalam `GET /pesanan/101`, apa resource dan apa contoh representasinya?
3. Apa yang terjadi jika producer terus mengirim lebih cepat daripada consumer?
4. Jika consumer menyimpan hasil lalu gagal mengirim ACK, mengapa ID pekerjaan berguna?
5. Apakah `202 Accepted` menyatakan bahwa laporan telah selesai?

<details>
<summary>Kunci jawaban</summary>

1. RPC melibatkan jaringan dan proses lain, sehingga delay atau timeout dapat membuat hasil tidak diketahui.
2. Resource-nya pesanan `101`; JSON dengan data pesanan adalah salah satu representasi.
3. Backlog bertambah sampai kapasitas atau kebijakan pengendalian membatasi aliran.
4. ID membantu mengenali pesan yang dikirim ulang sehingga hasil tidak diterapkan dua kali.
5. Tidak. Ia menyatakan permintaan diterima untuk diproses.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Reliability and Scalability|Reliability & Scalability]] — retry, idempotency, dan circuit breaker.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Transactions|Distributed Transactions]] — koordinasi perubahan melalui pesan.

## Referensi

1. Linux man-pages, [`unix(7)`](https://man7.org/linux/man-pages/man7/unix.7.html), untuk socket lokal.
2. gRPC Documentation, [Core concepts, architecture and lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/).
3. Roy T. Fielding, [_Architectural Styles and the Design of Network-based Software Architectures_](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (2000), Bab 5; IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (2022), §15.3.3 untuk `202`.
4. RabbitMQ Documentation, [Queues](https://www.rabbitmq.com/docs/queues), [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts), dan [Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms).
5. Maarten van Steen dan Andrew S. Tanenbaum, [_Distributed Systems_](https://www.distributed-systems.net/index.php/books/ds4/), edisi ke-4, 2023, bagian komunikasi.
6. Amazon Builders’ Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), untuk ketidakpastian hasil dan idempotency.
7. Microsoft Azure Architecture Center, [Asynchronous Request-Reply Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply).

Daftar rujukan umum: [[References & Research Sources]].
