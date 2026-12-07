---
title: Synchronization & Coordination
tags:
  - computer-science
  - concurrency
  - synchronization
  - threads
---

## Gambaran Umum

Thread tidak selalu boleh menjalankan operasi begitu siap dijadwalkan. Pembaruan data bersama mungkin perlu berlangsung satu per satu, pembaca mungkin harus menunggu data tersedia, dan beberapa worker mungkin harus menyelesaikan satu tahap sebelum lanjut bersama. **Synchronization** dan **coordination** menyatakan aturan tersebut. [1][2][3][5]

## Tujuan Belajar

- Membedakan mutual exclusion, penantian kondisi, pembatasan kapasitas, dan sinkronisasi tahap.
- Memilih mutex, spinlock, semaphore, condition variable, read-write lock, barrier, atau operasi atomik.
- Menelusuri producer–consumer, readers–writers, dan dining philosophers beserta risiko progresnya.

## Prasyarat

Pahami thread dan resource bersama dari [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]], serta interleaving dan data race dari [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]].

## 50. What Is Synchronization?

**Synchronization** mengatur akses atau urutan antaralur eksekusi agar program memenuhi aturan yang dijanjikan. Mutex dapat membatasi siapa yang masuk ke bagian kode tertentu. Condition variable dapat membuat konsumen menunggu sampai data tersedia. Keduanya menyelesaikan masalah berbeda: siapa yang boleh mengubah state, dan kapan operasi punya kondisi untuk maju. [1][2]

## 51. Critical Section

**Critical section** adalah bagian kode yang mengakses resource bersama dan perlu dilindungi agar invariant tetap benar. **Invariant** adalah kondisi yang harus selalu berlaku pada titik yang ditentukan, misalnya jumlah item buffer berada antara nol dan kapasitasnya. Jika operasi memeriksa kapasitas lalu memasukkan item, pemeriksaan dan perubahan perlu dikoordinasikan sebagai satu bagian logis. [1][2]

## 52. Mutual Exclusion

**Mutual exclusion** berarti hanya satu peserta dalam suatu waktu yang boleh menjalankan bagian kritis yang saling bertentangan. Semua peserta yang mengakses resource itu harus menggunakan aturan penguncian yang sama. Eksklusi ini melindungi state, tetapi tidak otomatis menjamin urutan antrean yang adil atau mencegah deadlock bila beberapa lock diambil. **Deadlock** terjadi bila peserta menunggu satu sama lain sehingga tidak ada yang dapat maju. [1][3][8]

## 53. Mutex & Locks

**Lock** adalah mekanisme yang membatasi akses; **mutex** adalah lock eksklusif dengan konsep pemilik. Pada pola biasa, thread mengambil mutex sebelum memasuki critical section dan melepaskannya setelah selesai. Mutex yang menunggu bisa menahan thread sampai lock tersedia, tergantung implementasi. Melepaskan lock pada jalur error juga penting agar perubahan state tidak meninggalkan thread lain menunggu. [1][4]

## 54. Spinlocks

**Spinlock** membuat thread terus mencoba atau memeriksa ketersediaan lock tanpa tidur selama menunggu. Teknik ini menghindari biaya tidur dan bangun bila bagian kritis sangat singkat dan pemegang bisa segera maju pada CPU lain. Jika pemegang tertunda atau bagian kritis lama, thread yang berputar menghabiskan waktu CPU tanpa menghasilkan pekerjaan berguna. [1]

## 55. Semaphores (Binary & Counting)

**Semaphore** menyimpan penghitung izin. Operasi **wait** mengambil satu izin bila ada atau menunggu bila tidak ada. Operasi **post** mengembalikan atau menambahkan izin. **Binary semaphore** digunakan dengan nilai logis `0` atau `1`; **counting semaphore** dapat mengatur beberapa izin, misalnya paling banyak tiga worker memakai koneksi dari satu pool. [3]

Berbeda dari mutex, pola semaphore dapat mengizinkan satu thread melakukan `post` untuk membangunkan thread lain. Binary semaphore bisa digunakan untuk mutual exclusion dengan protokol yang tepat, tetapi konsep kepemilikannya tidak sama dengan mutex. [3][4]

## 56. Condition Variables

**Condition variable** memungkinkan thread menunggu ketika suatu kondisi pada state bersama belum benar. Thread memegang mutex untuk memeriksa kondisi. `wait` melepaskan mutex dan mulai menunggu secara atomik terhadap koordinasi dengan thread lain yang memakai mutex yang sama; sebelum kembali, `wait` memperoleh mutex itu lagi. [2][4]

Periksa kondisi dalam loop `while`. Thread dapat bangun tanpa notifikasi yang bisa dipakai, atau thread lain dapat mengubah kondisi sebelum thread yang dibangunkan berhasil mengambil mutex. Condition variable memberi isyarat untuk **memeriksa lagi**, bukan menyimpan izin atau menyatakan kondisi pasti benar. [2][4]

## 57. Monitors

**Monitor** menggabungkan data bersama dengan operasi yang mengaksesnya, mekanisme eksklusi, dan fasilitas menunggu kondisi. Contohnya, buffer berkapasitas tetap dapat menyediakan operasi `put` dan `get`, mengelola lock secara internal, dan memakai condition variable untuk keadaan kosong atau penuh. Pemanggil tidak perlu mengatur lock buffer dari luar. Di Java, monitor intrinsik objek dipakai bersama `synchronized` dan operasi seperti `wait()` serta `notify()`. [4][7][8]

## 58. Read-Write Locks

**Read-write lock** mengizinkan beberapa pembaca memegang lock baca bersamaan, sementara penulis memerlukan akses eksklusif. Ini dapat membantu ketika pembacaan dominan dan cukup panjang untuk menutupi biaya koordinasi tambahan. Kebijakan saat penulis menunggu menentukan apakah pembaca baru boleh mendahuluinya. Hasil dan risiko starvation bergantung pada implementasi atau kebijakan yang dipilih. [3][5]

## 59. Barriers

**Barrier** membuat sejumlah peserta menunggu sampai semuanya mencapai titik yang sama. Misalnya, empat worker masing-masing menghitung bagian matriks pada tahap pertama. Mereka baru mulai tahap kedua setelah keempatnya mencapai barrier. Jika satu worker tidak pernah tiba, peserta lain dapat tertahan; karena itu jumlah dan alur peserta harus konsisten. [5]

## 60. Atomic Operations

Operasi **atomik** menyediakan jaminan khusus pada satu operasi terhadap objek target. Sebagai contoh, atomic increment menggabungkan baca dan penambahan dalam satu operasi yang tidak dapat disela oleh update pada objek atomik yang sama. Dua operasi atomik terpisah, seperti membaca lalu menulis, tidak otomatis menjadi satu transaksi. Urutan yang dapat diamati pada data lain juga bergantung pada **memory ordering**. [1][6]

## 61. Compare-and-Swap (CAS)

**Compare-and-swap (CAS)** membandingkan nilai saat ini dengan nilai yang diharapkan dan hanya menggantinya jika perbandingan cocok. Dalam C++, `compare_exchange` melaporkan keberhasilan dan, saat gagal, mengisi argumen `expected` dengan nilai yang dibaca. [6]

Misalnya, dua thread membaca `slot = kosong`, lalu mencoba CAS dari `kosong` ke `terisi`. Tanpa ada operasi yang mengosongkan slot kembali, paling banyak satu CAS berhasil mengklaimnya. CAS hanya melindungi perubahan atomik yang diminta; kebenaran operasi yang lebih besar masih bergantung pada protokol keseluruhan. [6]

## 62. Producer–Consumer Problem

Pada **producer–consumer**, produsen memasukkan item ke buffer terbatas dan konsumen mengambilnya. Produsen perlu menunggu saat buffer penuh, konsumen perlu menunggu saat buffer kosong, dan perubahan buffer perlu dilindungi. Salah satu solusi memakai mutex dan dua condition variable: `not_empty` dan `not_full`. [2][3]

Diagram ini mengikuti konsumen saat buffer awalnya kosong. Setelah produsen menambahkan item, konsumen tetap harus memperoleh mutex dan memeriksa ulang apakah item masih ada. [2][4]

```mermaid
sequenceDiagram
  participant C as Konsumen
  participant B as Buffer dan mutex
  participant P as Produsen
  C->>B: Kunci mutex dan periksa buffer kosong
  C->>B: Tunggu not_empty sambil melepas mutex
  P->>B: Kunci mutex dan masukkan item
  P->>B: Beri sinyal not_empty dan lepas mutex
  B-->>C: Wait kembali setelah mutex diambil lagi
  C->>B: Periksa ulang, ambil item, dan beri sinyal not_full
```

### Contoh Praktis: Buffer Berkapasitas Satu

Saat kosong, `get()` menunggu `not_empty` dalam loop. `put(A)` menambahkan A dengan mutex dipegang dan memberi sinyal `not_empty`. Jika produsen mencoba `put(B)` sebelum A diambil, ia menunggu `not_full` dalam loop. Ketika `get()` mengambil A, ia memberi sinyal `not_full`. Jumlah item hanya dapat berubah antara `0` dan `1`; tidak ada penambahan saat penuh atau pengambilan saat kosong selama kedua operasi mengikuti aturan yang sama. [2][4]

## 63. Readers–Writers Problem

Pada **readers–writers**, pembaca yang hanya membaca state dapat berjalan bersamaan, tetapi penulis harus mengubah state secara eksklusif. Aturan yang terus mengizinkan pembaca baru masuk dapat membuat penulis lama menunggu tanpa batas. Kebijakan yang mendahulukan penulis bisa memperpanjang waktu tunggu pembaca. Pilih cara mengatur giliran sesuai kebutuhan fairness dan pola beban. [3][5]

## 64. Dining Philosophers Problem

Pada **dining philosophers**, tiap peserta membutuhkan dua resource yang juga dibutuhkan tetangganya. Jika semua peserta memegang resource pertama sambil menunggu resource kedua, dapat terbentuk siklus tunggu. Ini memodelkan thread yang memegang satu lock sambil mengambil lock lain. [3][8]

Salah satu cara menghilangkan siklus adalah memberi urutan global pada resource, lalu selalu mengambil lock bernomor lebih kecil dahulu. Semua penantian mengikuti arah urutan yang sama, sehingga tidak dapat membentuk siklus pengambilan lock tersebut. Aturan ini mencegah deadlock jenis itu; fairness tetap bergantung pada kebijakan penguncian dan penjadwalan. [3][8]

## Inti Materi

- Mutex melindungi akses eksklusif; condition variable membantu menunggu predikat; semaphore menghitung izin; barrier menyelaraskan tahap.
- Periksa predikat dengan mutex dan gunakan loop saat menunggu condition variable.
- Atomisitas satu akses tidak otomatis menjaga invariant dari rangkaian akses.
- Aturan progres seperti fairness dan pencegahan deadlock perlu dirancang bersama aturan akses data.

## Latihan Mandiri

1. Lima worker berebut tiga slot untuk operasi independen. Mekanisme apa yang dapat membatasi penggunaan menjadi paling banyak tiga slot?
2. Konsumen dibangunkan oleh `not_empty`, namun saat memperoleh mutex buffer sudah kosong. Bagaimana ini mungkin dan apa yang harus dilakukan konsumen?
3. Dua thread menggunakan pembacaan atomik lalu penulisan atomik dalam langkah terpisah untuk mengklaim satu slot. Mengapa CAS cocok?
4. Empat worker harus menyelesaikan tahap pertama sebelum siapa pun mulai tahap kedua. Mengapa barrier lebih sesuai daripada mutex biasa?
5. Dua thread perlu mengambil lock A dan B, tetapi masing-masing mulai dari lock berbeda. Aturan apa yang mencegah siklus penantian?

<details>
<summary>Kunci jawaban</summary>

1. Counting semaphore dengan tiga izin awal. Worker mengambil satu sebelum memakai slot, lalu mengembalikannya ketika selesai.
2. Konsumen lain dapat mengambil item lebih dulu. Periksa ulang predikat di bawah mutex dan tunggu lagi bila masih kosong.
3. CAS menyatukan pemeriksaan dan penggantian satu nilai. Selama slot tidak dikosongkan lagi, hanya satu CAS dari kosong ke terisi yang dapat berhasil.
4. Barrier menunggu seluruh peserta tiba. Mutex hanya membatasi siapa yang dapat memasuki bagian kritis pada satu waktu.
5. Tetapkan urutan global, misalnya A sebelum B, dan gunakan urutan itu di kedua thread.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]] — pembaruan yang hilang, race condition, dan data race.
- [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]] — koordinasi dan pertukaran data antarproses.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — memory ordering, CAS, dan jaminan progres.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf), untuk critical section, spinlock, dan operasi atomik.
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Condition Variables](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf), khususnya producer–consumer dan pengecekan ulang predikat.
3. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Semaphores](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf), termasuk reader–writer lock dan dining philosophers.
4. The Open Group, POSIX.1-2024, [`pthread_mutex_lock()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pthread_mutex_lock.html) dan [`pthread_cond_wait()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pthread_cond_wait.html).
5. The Open Group, POSIX.1-2024, [`pthread_rwlock_rdlock()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pthread_rwlock_rdlock.html) dan [`pthread_barrier_wait()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pthread_barrier_wait.html).
6. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[atomics.types.operations]`](https://eel.is/c++draft/atomics.types.operations) dan [`[atomics.order]`](https://eel.is/c++draft/atomics.order), salinan draft daring.
7. Oracle, Java SE 21 API, [`Object`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html), bagian `wait()` dan `notify()` untuk contoh sinkronisasi berbasis monitor.
8. University of Illinois Chicago, [Operating Systems: Process Synchronization](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/5_Synchronization.html), untuk monitor, masalah klasik, dan deadlock.

Daftar rujukan umum: [[References & Research Sources]].
