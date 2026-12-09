---
title: Communication & Coordination
tags:
  - programming-fundamentals
  - concurrency
  - message-passing
---

## Gambaran Umum

Tugas dapat bertukar hasil lewat pesan tanpa sama-sama mengubah satu objek. Mereka juga dapat menunggu kejadian tertentu: semua worker mencapai tahap yang sama, satu pekerjaan selesai, atau data siap digunakan. Materi ini membedakan pengiriman data dari pengaturan kapan tugas boleh maju. [1][2][5]

## Tujuan Belajar

- Memilih queue, channel, atau IPC sesuai peserta dan pola komunikasi.
- Menelusuri producer–consumer dan peran mailbox actor.
- Membedakan barrier, latch, join, dan hubungan happens-before.

## Prasyarat

Pahami task dan thread dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Fundamentals|Concurrency Fundamentals]].

## 27. Message Passing

**Message passing** menukar data melalui operasi kirim dan terima. Pesan dapat berisi nilai immutable atau menjadi objek yang kepemilikannya diserahkan menurut aturan aplikasi. Mengirim reference ke objek mutable tanpa aturan kepemilikan tidak menghilangkan shared state: pengirim masih bisa mengubah objek setelah mengirimnya. [1][4]

## 28. Inter-Process Communication (IPC)

**IPC** menghubungkan proses yang memiliki ruang alamat terpisah. Pipe membawa aliran byte; Unix domain socket juga mendukung tipe berbasis pesan, bergantung pada platform dan tipe socket. Untuk aliran byte, aplikasi perlu menentukan batas pesan jika diperlukan. Lihat [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]] untuk perbandingan mekanisme lain. [3]

## 29. Queues & Channels

**Queue** menampung item di antara producer dan consumer. Queue bounded punya kapasitas terbatas; ketika penuh, API bisa menunggu, menolak, atau memberi tanda bahwa item belum bisa diterima. **Channel** menyatakan jalur kirim–terima; contohnya, channel Go tanpa buffer memerlukan pengirim dan penerima siap untuk transfer, sedangkan channel buffered dapat menyimpan nilai sampai kapasitasnya penuh. Aturannya bergantung pada API. [1][2]

## 30. Producer–Consumer Pattern

**Producer** membuat pekerjaan, dan **consumer** mengambil serta memprosesnya. Queue bounded memberi **backpressure**: producer tidak dapat terus menambah pekerjaan saat consumer tertinggal. Tentukan juga kapan consumer berhenti, misalnya dengan pesan akhir yang dibedakan dari data biasa. [1]

Diagram memperlihatkan queue satu slot. Pembatasan kapasitas mengatur penantian producer tanpa mengharuskan producer melakukan proses milik consumer.

```mermaid
sequenceDiagram
  participant P as Producer
  participant Q as Queue satu slot
  participant C as Consumer
  P->>Q: Masukkan A
  P->>Q: Minta masukkan B, tunggu jika penuh
  C->>Q: Ambil A
  Note over Q: Slot tersedia, B dapat masuk
  C->>Q: Ambil B
```

### Contoh Praktis: Serahkan Data dan Akhiri Consumer

```python
from queue import Queue
from threading import Thread

antrean = Queue(maxsize=1)
akhir = object()
hasil = []


def konsumsi():
    while True:
        pesan = antrean.get()
        if pesan is akhir:
            return
        hasil.append(pesan.upper())


worker = Thread(target=konsumsi)
worker.start()
antrean.put("apel")
antrean.put("mangga")
antrean.put(akhir)
worker.join()
```

Setelah `join()`, `hasil` berisi `["APEL", "MANGGA"]`; hanya consumer yang menulis list selama bekerja. Sentinel `akhir` cukup untuk satu consumer pada contoh ini. Jika consumer lebih dari satu, perlu protokol penutupan yang memungkinkan semuanya berhenti. [1][6]

## 31. Actor Model

**Actor** adalah unit yang menerima pesan melalui mailbox, memproses pesan, dan dapat mengirim pesan ke actor lain. Pada Akka, satu actor menangani pesan satu per satu sehingga state internalnya dapat diubah dari handler tanpa beberapa handler actor itu mengubahnya serentak. Actor berbeda dapat aktif bersamaan. Memasukkan reference mutable yang dibagi ke dalam pesan dapat merusak isolasi yang hendak dicapai. [4]

## 32. Barriers, Latches & Joins

- **Barrier:** peserta menunggu satu sama lain di titik bersama sebelum tahap berikutnya. `CyclicBarrier` Java dapat dipakai kembali setelah satu putaran berhasil.
- **Latch:** penunggu dibuka ketika kondisi tercapai. `CountDownLatch` Java menghitung turun ke nol dan tidak dapat disetel ulang.
- **Join:** pemanggil menunggu thread target selesai; thread target tidak harus ikut menunggu pemanggil. [5][6]

## 33. Task Dependencies & Happens-Before

**Task dependency** menyatakan bahwa B membutuhkan hasil atau penyelesaian A. Buat dependensi itu nyata lewat mekanisme, misalnya ambil hasil melalui `Future.get()` sebelum mengolahnya. Dalam Java, tindakan komputasi asynchronous terjadi **happens-before** tindakan setelah `Future.get()` yang sesuai; semua tindakan thread juga terjadi happens-before thread lain berhasil kembali dari `join()` yang menunggu terminasi thread tersebut. Delay buatan seperti `sleep()` tidak menggantikan hubungan ini. [5]

## Inti Materi

- Gunakan pesan dan aturan kepemilikan untuk mengurangi mutasi bersama.
- Kapasitas queue dapat menahan producer; selesaikan juga protokol berhenti.
- Barrier menyelaraskan fase, latch menunggu kondisi, dan join menunggu terminasi tertentu.

## Latihan Mandiri

1. Mengapa pengiriman reference mutable ke actor lain bisa memperkenalkan shared state?
2. Apa yang terjadi jika producer lebih cepat dan queue blocking sudah penuh?
3. Apakah `sleep()` menjamin hasil worker sudah siap dibaca?

<details>
<summary>Kunci jawaban</summary>

1. Pengirim dan penerima masih dapat mengakses objek mutable yang sama melalui reference masing-masing.
2. Producer menunggu hingga ada slot atau operasi dibatalkan sesuai API.
3. Tidak. Tunggu dengan mekanisme yang sesuai, seperti `join()` atau menunggu hasil future.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Shared State and Synchronization|Shared State & Synchronization]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Correctness and Liveness|Concurrency Correctness & Liveness]]
- [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]] — broker dan pesan lintas layanan.

## Referensi

1. Python Software Foundation, [`queue`](https://docs.python.org/3/library/queue.html); Oracle, Java SE 21 API, [`BlockingQueue`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html).
2. The Go Project, [_The Go Programming Language Specification_ — Channel types](https://go.dev/ref/spec#Channel_types).
3. Linux man-pages, [`unix(7)`](https://man7.org/linux/man-pages/man7/unix.7.html) dan [`pipe(7)`](https://man7.org/linux/man-pages/man7/pipe.7.html).
4. Akka Documentation, [Introduction to Actors](https://doc.akka.io/libraries/akka-core/current/typed/guide/actors-intro.html).
5. Oracle, Java SE 21 API, [`CountDownLatch`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html), [`CyclicBarrier`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CyclicBarrier.html), dan [`Future`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html); JLS, [Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4.5).
6. Python Software Foundation, [`threading`](https://docs.python.org/3/library/threading.html), bagian thread dan `join()`.
