---
title: Distributed Systems Challenges
tags:
  - computer-science
  - distributed-systems
  - fault-tolerance
  - logical-clocks
---

## Gambaran Umum

Jika aplikasi mengirim permintaan ke server lain dan tidak mendapat balasan, ia belum tahu apakah permintaannya hilang, server masih memprosesnya, atau pekerjaan sudah selesai tetapi balasannya hilang. Ketidakpastian ini membedakan komunikasi antarkomputer dari banyak operasi lokal dan memengaruhi cara sistem menangani kegagalan serta mengurutkan kejadian. [1][2][4]

## Tujuan Belajar

- Membedakan latency, network partition, dan partial failure.
- Menjelaskan batas timeout dan peran redundancy dalam fault tolerance.
- Membandingkan clock fisik dengan logical clock untuk mengurutkan kejadian.

## Prasyarat

Pahami latency dan packet loss dari [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]], serta request–response dari [[01. Foundations/Computer Science/02. Networking/Application Layer and Web Protocols|Application Layer & Web Protocols]].

## 13. Network Latency

**Network latency** adalah waktu tunda komunikasi. Waktu yang dilihat client juga dapat mencakup antrean dan pemrosesan server. Pada layanan yang menghubungi beberapa dependency, bedakan permintaan serial dari permintaan paralel. Jika dua panggilan independen memerlukan `30 ms` dan `70 ms`, model tanpa overhead memberi `100 ms` bila serial dan sekitar `70 ms` bila dimulai bersamaan serta keduanya harus selesai. Panggilan yang lambat tetap menahan hasil gabungan. [1][2]

## 14. Network Partitions

**Network partition** terjadi ketika sebagian node tidak dapat saling bertukar pesan, walaupun node itu sendiri mungkin masih berjalan. Contohnya, node di dua pusat data tetap dapat melayani trafik lokal tetapi tidak dapat saling mengirim pembaruan. Dari satu timeout, client belum bisa membedakan putusnya jalur dari keterlambatan biasa. Saat koneksi pulih, sistem perlu menyelaraskan keadaan sesuai protokolnya. [1][5]

## 15. Partial Failures

**Partial failure** adalah kegagalan sebagian komponen atau operasi sementara bagian lain masih bekerja. Misalnya, layanan pesanan masih merespons, tetapi layanan pembayaran tidak dapat dihubungi. Untuk operasi yang menimbulkan efek, timeout tidak membuktikan bahwa efeknya belum terjadi. Pengulangan yang aman bisa memakai identitas operasi yang sama jika server mendukung **idempotency key**, yaitu key untuk mengenali pengajuan ulang operasi yang sama. [1]

## 16. Fault Tolerance

**Fault tolerance** adalah kemampuan mempertahankan jaminan tertentu ketika terjadi kegagalan yang sudah diperhitungkan. Redundansi dapat membantu bila cadangan tidak bergantung pada komponen yang sama. Dua replica di satu lokasi masih dapat sama-sama gagal saat lokasi itu kehilangan daya. **Failure domain** adalah kelompok resource yang dapat gagal akibat penyebab bersama. [2][5]

Jaminan perlu dinyatakan: sistem mungkin tetap melayani pembacaan tertentu tetapi menunda penulisan, atau memerlukan waktu untuk memilih pengganti. Retry membantu gangguan sementara, tetapi retry serempak dapat memperberat antrean. **Backoff** memberi jeda antarputaran, dan **jitter** memberi variasi agar percobaan tidak serempak. [1][2]

## 17. Time & Clock Synchronization

Clock fisik pada dua mesin dapat berbeda karena **offset** (selisih bacaan saat ini) dan **drift** (perbedaan laju). **Network Time Protocol (NTP)** memakai pertukaran pesan untuk memperkirakan offset dan delay. Sinkronisasi meningkatkan kesesuaian jam, tetapi estimasi dipengaruhi jalur jaringan dan tidak membuat semua timestamp tepat sama. [3]

Gunakan wall clock untuk waktu kalender seperti waktu log, dan clock monotonic lokal untuk mengukur durasi tanpa terpengaruh koreksi wall clock pada sistem yang mendukungnya. Clock monotonic lokal tidak memberikan titik awal bersama untuk membandingkan dua mesin. [3][6]

## 18. Distributed Ordering

Relasi **happened-before** Lamport mencakup urutan kejadian pada satu proses, pengiriman pesan sebelum penerimaannya, serta akibat transitifnya. Dua kejadian yang tidak terurut oleh hubungan ini disebut **concurrent**. Ini tidak berarti keduanya harus terjadi tepat pada waktu fisik yang sama. [4]

### Contoh Praktis: Jam Logis Lamport

Mulai dengan counter `0` pada tiap proses. Naikkan counter untuk event lokal atau pengiriman. Saat menerima pesan yang membawa timestamp, ambil nilai terbesar antara counter lokal dan timestamp pesan, lalu tambah `1`. Pada diagram, event lokal B tidak perlu memiliki hubungan kausal dengan pengiriman oleh A. [4]

```mermaid
sequenceDiagram
  participant A as Node A
  participant B as Node B
  Note over B: Event lokal, counter B = 1
  A->>B: Kirim dengan timestamp 1, B menerima pada 2
  B-->>A: Balas dengan timestamp 3, A menerima pada 4
```

Pengiriman oleh A mendahului penerimaan di B, dan `1 < 2` mencerminkannya. Kebalikannya tidak berlaku: hanya melihat dua timestamp yang meningkat belum membuktikan hubungan kausal. Jam logis ini memberi informasi urutan, bukan waktu dalam detik. [4]

## Inti Materi

- Timeout memberi batas penantian, bukan bukti hasil operasi.
- Partisi jaringan dan kegagalan node dapat terlihat serupa dari sisi client.
- Fault tolerance selalu bergantung pada kegagalan dan layanan yang ingin ditoleransi.
- Clock fisik mendekati waktu kalender; logical clock membantu menalar urutan kausal.

## Latihan Mandiri

1. Dua panggilan independen memerlukan `40 ms` dan `90 ms`. Berapa waktu model serial dan paralel tanpa overhead?
2. Client timeout saat membuat pesanan. Mengapa membuat permintaan baru dengan ID berbeda bisa menambah pesanan kedua?
3. Kedua replica masih menyala tetapi tidak bisa saling menghubungi. Apa gejala yang paling langsung?
4. Counter lokal node adalah `5` dan ia menerima pesan bertimestamp `8`. Berapa nilai Lamport saat menerima?
5. Apakah timestamp Lamport `3` dan `4` membuktikan event pertama menyebabkan event kedua?

<details>
<summary>Kunci jawaban</summary>

1. `130 ms` secara serial dan sekitar `90 ms` secara paralel.
2. Permintaan pertama bisa sudah berhasil walaupun balasannya hilang. ID baru dapat diperlakukan sebagai operasi berbeda.
3. Network partition di antara keduanya; fakta bahwa keduanya menyala belum menunjukkan jalur komunikasi sehat.
4. `max(5, 8) + 1 = 9`.
5. Tidak. Happened-before mengharuskan timestamp meningkat, tetapi timestamp meningkat tidak membuktikan happened-before.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]] — consistency dan quorum saat komunikasi terganggu.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Coordination|Distributed Coordination]] — pemilihan leader dan kesepakatan atas state.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — mengukur latency dan mendiagnosis kegagalan komunikasi.

## Referensi

1. Amazon Builders’ Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
2. Google, _Site Reliability Engineering_, [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), untuk overload, retry, dan propagasi kegagalan.
3. IETF, [RFC 5905: Network Time Protocol Version 4: Protocol and Algorithms Specification](https://www.rfc-editor.org/rfc/rfc5905.html) (2010), untuk offset dan delay.
4. Leslie Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), _Communications of the ACM_, 21(7), 1978.
5. Seth Gilbert dan Nancy Lynch, [Brewer’s Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf), _ACM SIGACT News_, 33(2), 2002.
6. The Open Group, POSIX.1-2024, [`clock_gettime()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/clock_gettime.html), untuk `CLOCK_MONOTONIC`.

Daftar rujukan umum: [[References & Research Sources]].
