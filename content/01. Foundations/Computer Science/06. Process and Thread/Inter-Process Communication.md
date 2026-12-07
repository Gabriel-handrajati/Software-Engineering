---
title: Inter-Process Communication (IPC)
tags:
  - computer-science
  - processes
  - ipc
  - linux
---

## Gambaran Umum

Proses biasanya memiliki ruang alamat terpisah. Saat dua proses perlu bertukar data, OS menyediakan mekanisme **Inter-Process Communication (IPC)**. Pilihan mekanisme bergantung pada bentuk data: byte yang mengalir, pesan terpisah, notifikasi kejadian, atau wilayah memori yang dibagi bersama. [1][2][3][4][5][6]

## Tujuan Belajar

- Membedakan shared memory dari message passing dan menjelaskan kapan sinkronisasi masih dibutuhkan.
- Memilih pipe, FIFO, message queue, signal, atau socket sesuai pola komunikasi.
- Menjelaskan perbedaan socket lokal dan socket Internet serta cara mengenali batas pesan.

## Prasyarat

Pahami proses dan file descriptor dari [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] serta [[01. Foundations/Computer Science/01. Operating Systems/File Systems and Storage Management|File Systems & Storage Management]]. Dasar koordinasi akses bersama dibahas di [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]].

## 76. What Is Inter-Process Communication?

**IPC** adalah mekanisme agar proses dapat bertukar data atau memberi tahu proses lain tentang suatu kejadian melalui antarmuka yang disediakan OS. Misalnya, shell menghubungkan keluaran program pertama ke masukan program kedua melalui pipe. Proses tidak perlu membaca ruang alamat privat proses lain untuk bertukar data. [1][2][7]

## 77. Shared Memory

**Shared memory** memetakan objek memori yang sama ke ruang alamat beberapa proses. Alamat virtualnya bisa berbeda, tetapi perubahan pada pemetaan bersama dapat terlihat oleh peserta yang memetakan data itu. Pada POSIX, `shm_open()` dapat membuka objek shared memory dan `mmap()` dengan `MAP_SHARED` dapat memetakannya. [1]

Setelah wilayah dipetakan, proses dapat membaca dan menulis langsung. Program tetap memerlukan aturan sinkronisasi antarproses. Misalnya, produsen mengisi buffer lalu mengumumkan bahwa isinya siap menggunakan mekanisme yang mendukung sinkronisasi antarproses. Berbagi memori saja tidak memastikan konsumen membaca record yang sudah lengkap. [1]

## 78. Message Passing

Pada **message passing**, satu proses mengirim informasi melalui kanal dan proses lain mengambilnya melalui antarmuka terima. Pengirim dan penerima menyepakati format, misalnya struktur permintaan dan balasan. Kanal berupa message queue mempertahankan batas pesan; kanal berupa byte stream, seperti pipe, memerlukan aturan tambahan jika program ingin mengenali batas pesan. [2][3][6]

Kanal biasanya memiliki kapasitas terbatas. Saat produsen lebih cepat daripada konsumen, operasi kirim bisa menunggu atau melaporkan kondisi tidak dapat melanjutkan saat itu, bergantung pada mekanisme dan mode pemakaiannya. Kondisi ini merupakan bentuk **backpressure**: kapasitas penerima atau kanal membatasi laju pengirim. [2][3]

## 79. Anonymous Pipes

**Anonymous pipe** adalah kanal byte satu arah. `pipe()` memberikan dua **file descriptor**: satu untuk membaca dan satu untuk menulis. Proses yang berhubungan, misalnya parent dan child, dapat berbagi ujung pipe melalui pewarisan descriptor. Pipe tidak memiliki batas pesan; satu operasi baca belum tentu mengambil data yang sama persis dengan satu operasi tulis. [2]

Jika buffer telah habis dibaca dan semua descriptor penulis sudah ditutup, pembaca menerima **EOF** (_end-of-file_). Descriptor penulis yang masih terbuka pada salah satu proses dapat membuat pembaca menunggu data berikutnya. [2]

### Contoh Praktis: Hitung Baris lewat Pipeline

Contoh Bash ini mengalirkan dua baris dari `printf` ke `wc -l` melalui pipe. Diagram memperlihatkan arah data dan kondisi yang mengakhiri pembacaan. [2][7]

```mermaid
flowchart LR
  A["printf: tulis dua baris ke stdout"] --> B["Pipe: buffer byte"]
  B --> C["wc -l: baca stdin dan hitung newline"]
  D["Semua ujung tulis tertutup dan buffer habis"] --> C
  C --> E["Keluaran: 2"]
```

```bash
printf '%s\n' apel mangga | wc -l
```

Keluaran adalah `2` karena ada dua newline. `wc -l` menyelesaikan penghitungan setelah membaca EOF. Operator `|` menghubungkan **standard output** program kiri ke **standard input** program kanan. [2][7]

## 80. Named Pipes (FIFO)

**FIFO** (_first in, first out_) menyediakan semantik pipe melalui nama pada filesystem. Proses yang tidak memiliki hubungan parent–child dapat membuka path FIFO yang sama jika memiliki izin. Nama itu mengidentifikasi kanal; isi byte yang mengalir tidak menjadi data file biasa yang dapat dibaca ulang setelah komunikasi selesai. Pembukaan untuk baca atau tulis biasanya menunggu pihak lawan pada mode blocking. [2]

## 81. Message Queues

**Message queue** menyimpan pesan terpisah sampai penerima mengambilnya, selama kapasitas queue masih tersedia. Pada POSIX message queues, `mq_send()` mengirim satu pesan dengan prioritas dan `mq_receive()` mengambil pesan dengan prioritas tertinggi yang menunggu. Untuk prioritas yang sama, pesan diterima menurut urutan masuk. Ini cocok jika setiap pekerjaan harus diterima sebagai unit terpisah dan aplikasi memerlukan penjadwalan menurut prioritas. [3]

## 82. Signals

**Signal** adalah notifikasi asynchronous kepada proses atau thread. Di Linux, `SIGTERM` lazim dipakai untuk meminta proses berhenti, sedangkan `SIGCHLD` dapat memberi tahu parent bahwa status child berubah. Signal biasa bukan kanal untuk mengirim aliran data; kejadian berulang dari signal standar yang sama dapat menyatu ketika signal itu sudah menunggu untuk ditangani. [4]

## 83. Sockets (IPC)

**Socket** adalah endpoint komunikasi. Socket dapat dipakai lintas jaringan atau hanya pada satu mesin, bergantung pada **address family**, yaitu keluarga pengalamatan dan komunikasi yang dipilih saat membuat socket. Jenis seperti `SOCK_STREAM` menyediakan byte stream, sedangkan `SOCK_DGRAM` bekerja dengan datagram. Socket stream dapat membawa permintaan dan balasan melalui koneksi yang sama; aplikasi tetap perlu menentukan bagaimana batas pesan dikenali. [5][6]

## 84. Unix Domain Sockets

**Unix domain socket** (`AF_UNIX`, juga dikenal sebagai `AF_LOCAL`) menyediakan komunikasi antarpihak pada mesin yang sama tanpa alamat IP atau port TCP/UDP. Pada Linux, server dapat memakai pathname, misalnya socket yang diletakkan pada direktori runtime dengan izin yang sesuai. Untuk dua endpoint yang sudah terhubung tanpa nama, proses dapat memakai `socketpair()`. [6]

Unix domain sockets mendukung **stream** dan, pada Linux, juga datagram serta `SOCK_SEQPACKET`, yang mempertahankan batas pesan pada koneksi. Pemilihan jenis menentukan bagaimana aplikasi membaca data; nama socket lokal saja tidak berarti pesan otomatis memiliki batas. [6]

## Inti Materi

- Shared memory memberi akses langsung ke wilayah bersama; koordinasi akses tetap diperlukan.
- Pipe dan FIFO membawa byte satu arah. Message queue mempertahankan batas pesan.
- Signal cocok untuk notifikasi; socket cocok untuk komunikasi dua arah antara client dan server.
- Unix domain socket menghubungkan endpoint lokal tanpa memakai port TCP atau UDP.

## Latihan Mandiri

1. Dua proses memetakan objek shared memory yang sama. Apa yang mencegah konsumen membaca record saat produsen baru menulis separuhnya?
2. Mengapa pembaca pipe bisa terus menunggu setelah produsen selesai menulis data yang dibutuhkan?
3. Dua program independen perlu kanal byte satu arah yang ditemukan lewat sebuah path. Mekanisme mana yang cocok?
4. Sebuah aplikasi harus mengambil satu pekerjaan sebagai satu pesan dan memprioritaskan pekerjaan mendesak. Mengapa POSIX message queue lebih cocok daripada pipe biasa?
5. Client dan server pada satu mesin bertukar permintaan dan balasan lewat alamat lokal tanpa port TCP. Mekanisme apa yang cocok? Jika memakai stream, siapa yang menentukan batas pesan?

<details>
<summary>Kunci jawaban</summary>

1. Aturan sinkronisasi antarproses harus membedakan kondisi sedang ditulis dan siap dibaca. Pemetaan bersama saja tidak memberikan jaminan itu.
2. Mungkin masih ada descriptor ujung tulis yang terbuka, sehingga pembaca belum menerima EOF setelah buffer habis.
3. Named pipe atau FIFO. Kedua program dapat membuka path yang sama jika izinnya mengizinkan.
4. Message queue menjaga batas pesan dan memungkinkan prioritas. Pipe biasa hanya membawa byte; batas pesan dan prioritas perlu dibangun oleh aplikasi.
5. Unix domain socket. Pada jenis stream, aplikasi menentukan batas pesan, misalnya lewat delimiter atau panjang pesan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]] — race condition dan koordinasi akses bersama.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — pemetaan memori dan `MAP_SHARED`.
- [[01. Foundations/Computer Science/02. Networking/Transport Layer and Ports|Transport Layer & Ports]] — socket TCP dan UDP untuk komunikasi melalui IP.

## Referensi

1. Linux man-pages — [`shm_overview(7)`](https://man7.org/linux/man-pages/man7/shm_overview.7.html) dan [`mmap(2)`](https://man7.org/linux/man-pages/man2/mmap.2.html), khususnya `MAP_SHARED`.
2. Linux man-pages — [`pipe(7)`](https://man7.org/linux/man-pages/man7/pipe.7.html) dan [`fifo(7)`](https://man7.org/linux/man-pages/man7/fifo.7.html).
3. Linux man-pages — [`mq_overview(7)`](https://man7.org/linux/man-pages/man7/mq_overview.7.html) dan [`mq_receive(3)`](https://man7.org/linux/man-pages/man3/mq_receive.3.html).
4. Linux man-pages — [`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html), khususnya _Standard signals_ dan _Queueing and delivery semantics for standard signals_.
5. Linux man-pages — [`socket(2)`](https://man7.org/linux/man-pages/man2/socket.2.html), bagian domain dan tipe socket.
6. Linux man-pages — [`unix(7)`](https://man7.org/linux/man-pages/man7/unix.7.html) dan [`socketpair(2)`](https://man7.org/linux/man-pages/man2/socketpair.2.html).
7. The Open Group, POSIX.1-2024, [Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html), §2.9.2 tentang pipeline.

Daftar rujukan umum: [[References & Research Sources]].
