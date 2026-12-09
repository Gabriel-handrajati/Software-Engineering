---
title: Shared State & Synchronization
tags:
  - programming-fundamentals
  - concurrency
  - synchronization
---

## Gambaran Umum

Ketika dua thread memesan kursi terakhir, keduanya dapat melihat bahwa kursi masih tersedia sebelum salah satunya mencatat pemesanan. Agar satu kursi tidak terjual dua kali, program perlu melindungi seluruh keputusan, bukan hanya pembacaan atau penulisan penghitung. [1][2]

## Tujuan Belajar

- Membedakan data race, race condition, atomicity, dan visibility.
- Memilih mutex, semaphore, atau condition variable sesuai kebutuhan.
- Menjelaskan bagaimana satu operasi menjaga aturan shared state.

## Prasyarat

Pahami thread dan model eksekusi dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Fundamentals|Concurrency Fundamentals]].

## 16. Shared Memory & Shared State

**Shared memory** memungkinkan beberapa alur mengakses penyimpanan yang sama. **Shared state** adalah keadaan yang bisa diamati atau dipengaruhi oleh beberapa alur, misalnya jumlah kursi pada objek yang sama. Membagi objek immutable menghindari konflik mutasi pada objek itu; cara reference tersebut dipublikasikan ke thread lain juga harus mengikuti aturan bahasa. [1][4]

## 17. Race Conditions

**Race condition** terjadi ketika kebenaran hasil bergantung pada urutan relatif kejadian. Jika A dan B sama-sama memeriksa `tersedia > 0` sebelum salah satunya mengurangi stok, dua operasi dapat mengklaim unit terakhir. Diagram memperlihatkan celah antara mengecek dan memperbarui. [2]

```mermaid
sequenceDiagram
  participant A as Thread A
  participant S as Stok bersama
  participant B as Thread B
  A->>S: Baca stok, hasil 1
  B->>S: Baca stok, hasil 1
  A->>S: Catat sukses dan simpan 0
  B->>S: Catat sukses dan simpan 0
  Note over A,B: Dua pemesan sukses untuk satu unit
```

## 18. Data Races vs Higher-Level Race Conditions

Dalam model memori Java, **data race** melibatkan dua akses yang bertentangan pada variabel yang sama, setidaknya satu penulisan, dan tanpa urutan **happens-before** di antara keduanya. **Higher-level race condition** dapat terjadi walaupun metode akses masing-masing sudah disinkronkan dengan benar. Misalnya, getter dan setter yang memakai monitor sama masih memberi celah jika pemeriksaan dan pembaruan dilakukan melalui dua pemanggilan terpisah. [1][2]

## 19. Critical Sections

**Critical section** mencakup rangkaian akses yang harus dikoordinasikan untuk menjaga aturan data. Untuk reservasi, bagian ini mencakup pemeriksaan stok dan pengurangannya. Memperpendek bagian kritis membantu mengurangi waktu tunggu, asalkan operasi yang perlu utuh tidak dipisah. [2]

## 20. Atomicity & Atomic Operations

Perubahan **atomik** pada operasi tertentu terlihat sebagai satu langkah terhadap peserta yang relevan. `AtomicInteger.incrementAndGet()` menggabungkan baca dan tambah menjadi satu operasi, tetapi `get()` lalu `set()` tetap dua operasi. Atomicity satu penghitung juga tidak otomatis menjaga aturan yang melibatkan dua penghitung berbeda. [1][3]

## 21. Synchronization

**Synchronization** mengatur akses atau urutan agar thread dapat bertukar hasil dengan benar. Selain menahan akses berkonflik, mekanisme sinkronisasi dapat membuat penulisan sebelum pelepasan lock terlihat oleh thread yang kemudian mengambil lock yang sama. [1]

## 22. Mutexes & Locks

**Mutex** menyediakan kepemilikan eksklusif; hanya satu pemegang yang boleh memasuki bagian kritis yang memakai mutex itu. Pada Java, `synchronized` memperoleh monitor objek atau class yang ditentukan. Semua akses yang menjaga invariant perlu mengikuti protokol yang sama; mengunci objek lain tidak memberi perlindungan tersebut. [1][2]

## 23. Semaphores

**Semaphore** menghitung izin yang tersedia. Dengan tiga izin, paling banyak tiga peserta dapat memakai fasilitas secara bersamaan jika masing-masing mengambil satu izin dan mengembalikannya saat selesai. Semaphore dapat membatasi kapasitas, tetapi tidak dengan sendirinya mengurutkan setiap akses ke data di dalam fasilitas. [4]

## 24. Condition Variables & Monitors

**Monitor** menggabungkan penguncian dan koordinasi atas state. Condition variable memungkinkan thread menunggu predikat seperti “buffer tidak kosong”. Pada monitor intrinsik Java, `wait()` melepas monitor objek yang sedang ditunggu dan mengambilnya kembali sebelum melanjutkan secara normal. Periksa predikat dalam loop `while`: bangun tidak menjamin kondisi masih benar ketika lock diperoleh kembali. [1][2]

## 25. Thread Safety

Kode **thread-safe** mempertahankan perilaku yang dijanjikan saat dipakai oleh beberapa thread sesuai kontraknya. Membuat setiap operasi kecil aman belum cukup bila pemanggil perlu sederet operasi berjalan sebagai satu keputusan. API berikut menyediakan satu operasi yang langsung menjaga invariant. [1][2]

### Contoh Praktis: Reservasi Kursi

```java
class ReservasiKursi {
    private int tersisa = 1;

    synchronized boolean ambil() {
        if (tersisa == 0) {
            return false;
        }
        tersisa--;
        return true;
    }
}
```

Jika dua thread memanggil `ambil()` pada instance yang sama, satu memperoleh `true` dan satu memperoleh `false`. Pemeriksaan dan pengurangan berada di bawah satu monitor. Kontrak contoh tidak menjanjikan thread tertentu menang.

## 26. Memory Visibility & Consistency

**Visibility** membahas kapan hasil penulisan dapat dilihat thread lain. **Memory consistency model** menetapkan urutan dan nilai yang boleh diamati. Pada Java, melepas monitor berhubungan dengan pengambilan monitor yang sama sesudahnya. `volatile` dapat membantu publikasi nilai dengan aturan visibilitas dan urutan Java, tetapi `counter++` pada field `volatile` tetap bukan satu operasi atomik. [1]

## Inti Materi

- Lindungi keputusan gabungan, bukan hanya akses individual.
- Mutex membatasi akses eksklusif; semaphore menghitung izin; condition variable menunggu suatu kondisi.
- Atomicity dan visibility menjawab pertanyaan berbeda.

## Latihan Mandiri

1. Mengapa getter dan setter yang masing-masing `synchronized` belum tentu aman untuk reservasi?
2. Mekanisme mana yang cocok untuk membatasi pemakaian tiga koneksi independen?
3. Mengapa predikat perlu dicek lagi setelah `wait()`?

<details>
<summary>Kunci jawaban</summary>

1. Thread lain dapat masuk setelah getter dan sebelum setter. Buat operasi gabungan yang menjaga invariant.
2. Semaphore dengan tiga izin awal, dengan aturan pengembalian izin setelah selesai.
3. Thread dapat bangun tanpa kondisi yang diperlukan; thread lain juga mungkin sudah mengubah state.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Communication and Coordination|Communication & Coordination]]
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]]

## Referensi

1. Oracle, _Java Language Specification_, Java SE 21, [Threads and Locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html), terutama monitor, wait set, dan happens-before.
2. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf) dan [Condition Variables](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf).
3. Oracle, Java SE 21 API, [`java.util.concurrent.atomic`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/package-summary.html).
4. Oracle, Java SE 21 API, [`Semaphore`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html); JLS, [Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.5).
