---
title: Thread Fundamentals
tags:
  - computer-science
  - threads
  - concurrency
  - operating-systems
---

## Gambaran Umum

Sebuah proses dapat memiliki lebih dari satu alur eksekusi. Misalnya, editor menjalankan satu thread untuk antarmuka dan satu lagi untuk memproses file. Keduanya bisa memakai data proses yang sama, tetapi masing-masing memiliki posisi instruksi dan stack sendiri. Pembagian ini memudahkan kolaborasi, sekaligus menuntut koordinasi bila data yang sama diubah secara bersamaan. [1][2]

## Tujuan Belajar

- Membedakan proses dan thread serta resource yang dibagi atau dimiliki tiap thread.
- Menjelaskan thread user-level dan kernel-level beserta model pemetaannya.
- Menelusuri pembuatan, terminasi, joining, dan detaching thread.
- Menjelaskan manfaat dan batas thread pool serta thread-local storage.

## Prasyarat

Pahami identitas, ruang alamat, dan keadaan proses dari [[01. Foundations/Computer Science/06. Process and Thread/Process Fundamentals|Process Fundamentals]].

## 10. What Is a Thread?

**Thread** adalah satu alur eksekusi dalam proses. Setiap thread dapat menjalankan instruksi pada posisi yang berbeda. Thread yang dikelola OS dapat dipilih scheduler sebagai satuan eksekusi; runtime juga dapat menjadwalkan alur user-level di atas thread OS. [1][2][3]

## 11. Process vs Thread

| Aspek            | Proses                                                                                     | Thread                                                           |
| ---------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Peran            | Menampung ruang alamat dan resource yang dikelola OS.                                      | Menjalankan satu alur instruksi di dalam proses.                 |
| Akses data       | Proses terpisah biasanya memiliki ruang alamat sendiri dan dapat berbagi data melalui IPC. | Thread dalam satu proses dapat mengakses ruang alamat yang sama. |
| Keadaan eksekusi | Memiliki satu atau lebih alur eksekusi.                                                    | Memiliki posisi instruksi, register, dan stack sendiri.          |

Pada Linux, thread dalam satu proses berbagi PID yang dikembalikan oleh `getpid()`, tetapi `gettid()` dapat memberi ID kernel unik untuk tiap thread hidup. POSIX `pthread_t` adalah pengenal pada antarmuka pustaka dan tidak harus sama dengan TID kernel. [2]

## 12. Thread Components (Registers, Stack, Program Counter)

- **Registers** menyimpan keadaan CPU yang diperlukan alur saat berjalan, termasuk nilai sementara dan **stack pointer** yang menunjuk posisi stack.
- **Stack** menyimpan konteks pemanggilan fungsi, misalnya informasi untuk kembali ke fungsi pemanggil dan sebagian variabel lokal.
- **Program counter** menunjukkan posisi instruksi dalam alur. Pada pergantian tugas, OS atau runtime menyimpan konteks yang diperlukan agar alur dapat dilanjutkan. [1]

## 13. Shared vs Private Resources

Thread dalam satu proses umumnya berbagi kode, heap, variabel global, dan file descriptor yang terbuka. Setiap thread memiliki konteks register, stack, dan nilai thread-local sendiri. Pada POSIX, signal mask (daftar signal yang ditahan) juga merupakan atribut per thread. [1][2][8]

Stack tiap thread tetap berada dalam ruang alamat proses yang sama. Jika alamat objek di stack diberikan ke thread lain, objek itu dapat diakses selama umurnya masih valid. Pemisahan stack mendukung alur eksekusi independen; ia bukan batas proteksi seperti pemisahan ruang alamat antarproses. [1][2]

## 14. User-Level Threads

**User-level thread** dikelola dan dijadwalkan oleh pustaka atau runtime di user space. Runtime dapat memilih alur yang siap tanpa meminta kernel menjadwalkan setiap alur user-level secara terpisah. Jumlah alur yang dapat berjalan serentak dan dampak system call yang memblokir bergantung pada cara runtime memetakan alurnya ke thread OS. [3]

## 15. Kernel-Level Threads

Dalam konteks model ini, **kernel-level thread** adalah alur yang diketahui dan dijadwalkan langsung oleh OS. Alur itu dapat menjalankan kode aplikasi di user mode dan masuk kernel ketika melakukan system call. Linux modern dengan **NPTL** (_Native POSIX Thread Library_) memakai pemetaan satu-ke-satu antara thread POSIX dan entitas penjadwalan kernel. [2][3]

## 16. Thread Models (Many-to-One, One-to-One, Many-to-Many)

| Model        | Pemetaan                                                                   | Dampak                                                                                                                                   |
| ------------ | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Many-to-one  | Banyak thread user-level memakai satu thread OS.                           | Alur user-level tidak bisa berjalan paralel satu sama lain. Jika satu operasi memblokir satu-satunya thread OS, alur lain juga tertahan. |
| One-to-one   | Tiap thread aplikasi dipetakan ke satu thread OS.                          | OS dapat menjalankannya pada core berbeda; jumlah thread yang besar menambah kebutuhan resource.                                         |
| Many-to-many | Banyak thread atau task user-level dijadwalkan di atas sejumlah thread OS. | Runtime dapat menjalankan sebagian alur secara paralel sambil membawa lebih banyak alur yang menunggu atau siap.                         |

Sebagai analogi implementasi modern, runtime Go menjadwalkan banyak **goroutine** (alur kerja yang dikelola Go) di atas thread OS. Goroutine adalah abstraksi Go, bukan thread POSIX yang dipetakan satu-ke-satu. [3][4]

## 17. Thread Lifecycle

Dalam model konseptual, thread yang dibuat masuk keadaan siap, berjalan saat dipilih, dapat menunggu I/O atau sinkronisasi, lalu kembali siap ketika kondisi terpenuhi. Setelah fungsi thread selesai atau thread keluar, alurnya berhenti. Thread yang sudah berhenti bisa masih menyimpan resource terminasi jika ia **joinable**, yaitu masih dapat ditunggu oleh thread lain. [1][5]

## 18. Thread Creation & Termination

Pada POSIX, `pthread_create()` membuat thread yang akan memulai fungsi yang ditentukan. Thread pembuat dan thread baru dapat berjalan dengan urutan berbeda; program tidak boleh mengandalkan siapa yang maju terlebih dahulu. Untuk thread yang dibuat lewat `pthread_create()`, mengembalikan nilai dari fungsi awal mengakhiri thread itu, seperti memanggil `pthread_exit()` dengan nilai tersebut. [5]

Mengakhiri satu thread berbeda dari mengakhiri proses. Memanggil `exit()` atau kembali dari `main()` mengakhiri proses dan semua thread-nya. Jika suatu perhitungan perlu selesai sebelum program berhenti, pemanggil perlu menunggu atau melakukan koordinasi lain secara eksplisit. [5]

## 19. Thread Joining

**Join** menunggu thread target yang joinable selesai dan, pada `pthread_join()`, dapat mengambil nilai terminasi target. Jika target sudah selesai, pemanggil tidak perlu menunggu pekerjaannya lagi. **Detach** membuat thread tidak dapat di-join; resource terminasi yang dikelola implementasi dapat dilepas otomatis setelah thread selesai. Detach tidak menghentikan thread. [5][6]

Diagram ini mengikuti satu pemanggilan join ketika worker belum selesai. Worker dan pemanggil berbagi proses, tetapi masing-masing memiliki alur eksekusi. [5][6]

```mermaid
sequenceDiagram
  participant M as Thread pemanggil
  participant W as Worker joinable
  M->>W: Buat worker dengan pthread_create
  Note over W: Worker menjalankan fungsi awal
  M->>W: pthread_join menunggu target
  Note over M: Pemanggil tertahan bila worker belum selesai
  W-->>M: Worker selesai dan nilai terminasi tersedia
  Note over M: Join kembali, pemanggil melanjutkan
```

## 20. Multithreading

**Multithreading** memakai beberapa thread dalam satu proses. Misalnya, editor dapat meneruskan interaksi di thread antarmuka saat thread worker menunggu file. Pada multicore, beberapa thread juga dapat berjalan bersamaan. Manfaatnya bergantung pada pembagian kerja: jika banyak thread sering mengambil lock yang sama, sebagian waktu habis untuk menunggu. [1][2]

## 21. Thread Pools

**Thread pool** merupakan sekumpulan worker yang dipakai kembali untuk menjalankan task. Pada rancangan umum, pemanggil menyerahkan task ke executor; jika belum ada worker yang langsung tersedia, task dapat menunggu dalam queue sesuai kebijakan pool. Memakai ulang worker menghindari membuat satu thread baru untuk setiap task. Kapasitas worker dan antrean perlu dipilih sesuai beban serta kebijakan saat pool penuh. [7]

### Contoh Praktis: Empat Worker untuk Delapan Task

Anggap executor memiliki tepat `4` worker, antrean FIFO yang cukup, dan `8` task independen yang tiba bersamaan. Empat task dapat mulai lebih dahulu dan empat lainnya menunggu. Setiap kali worker selesai, ia dapat mengambil task berikutnya. Jika semua task memerlukan waktu kira-kira sama dan resource lain tidak menjadi hambatan, pekerjaan selesai dalam sekitar dua gelombang. Jumlah worker saja tidak menjamin kecepatan itu, misalnya jika semua task berebut satu perangkat atau lock. [1][7]

## 22. Thread-Local Storage (TLS)

**Thread-local storage** memberi instans data terpisah untuk setiap thread. Dalam C++, deklarasi `thread_local` membuat objek dengan masa penyimpanan terkait thread yang memilikinya. Ini berguna untuk state yang benar-benar milik thread, misalnya buffer kerja per worker. **TLS** di sini berarti _thread-local storage_. [8]

Thread pool dapat memakai worker yang sama untuk beberapa task atau permintaan. Data thread-local tidak otomatis direset pada batas task. Jika data seharusnya berlaku untuk satu permintaan, task perlu mengatur masa hidup data itu secara eksplisit atau menyimpannya dalam konteks permintaan. [7][8]

## Inti Materi

- Thread berbagi resource proses, tetapi dapat berhenti dan dilanjutkan dari konteks eksekusinya masing-masing.
- Model pemetaan ke thread OS menentukan peluang alur user-level berjalan paralel.
- Join menunggu terminasi target; detach mengubah cara resource terminasi ditangani.
- Thread pool menggunakan ulang worker, sehingga data milik thread berbeda masa hidupnya dari data milik task.

## Latihan Mandiri

1. Dua thread berada dalam satu proses. Sebutkan dua resource yang dibagi dan dua bagian konteks yang terpisah.
2. Delapan thread user-level dipetakan ke satu thread OS. Apakah alur tersebut bisa berjalan paralel pada empat core?
3. Apakah `pthread_detach()` langsung menghentikan target? Bagaimana dampaknya pada `pthread_join()`?
4. Pool dengan empat worker menerima delapan task. Berapa yang dapat langsung ditangani bila semua worker kosong? Apa yang terjadi pada sisanya jika antrean cukup?
5. Mengapa data permintaan lama bisa terlihat di task baru yang memakai variabel thread-local pada worker yang sama?

<details>
<summary>Kunci jawaban</summary>

1. Contoh yang dibagi: heap dan file descriptor. Contoh yang terpisah: register dan stack.
2. Tidak. Dari sudut pandang OS hanya ada satu entitas yang menjalankan alur tersebut pada satu saat.
3. Tidak. Detach membuat target tidak dapat di-join dan resource terminasi dapat dilepas otomatis ketika target selesai.
4. Empat task dapat langsung ditangani. Empat lainnya menunggu sampai worker siap.
5. Variabel itu terkait umur thread worker, bukan umur task. Worker yang digunakan ulang dapat membawa nilai dari task sebelumnya.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Process Fundamentals|Process Fundamentals]] — abstraksi, resource, dan siklus hidup proses.
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]] — interleaving dan thread safety.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — CPU affinity, work stealing, dan deteksi race.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf), untuk konteks dan resource thread.
2. Linux man-pages — [`pthreads(7)`](https://man7.org/linux/man-pages/man7/pthreads.7.html) dan [`gettid(2)`](https://man7.org/linux/man-pages/man2/gettid.2.html), untuk atribut per thread, NPTL, dan identitas thread.
3. University of Illinois Chicago, [Operating Systems: Threads](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/4_Threads.html), bagian _Multithreading Models_.
4. The Go Project, [Runtime Hacking](https://go.dev/src/runtime/HACKING), bagian _Gs, Ms, Ps_.
5. Linux man-pages — [`pthread_create(3)`](https://man7.org/linux/man-pages/man3/pthread_create.3.html), [`pthread_exit(3)`](https://man7.org/linux/man-pages/man3/pthread_exit.3.html), dan [`pthread_join(3)`](https://man7.org/linux/man-pages/man3/pthread_join.3.html).
6. The Open Group, POSIX.1-2024, [`pthread_detach()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/pthread_detach.html), untuk pelepasan resource thread yang detached.
7. Oracle, Java SE 21 API, [`ThreadPoolExecutor`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html), bagian ukuran pool dan strategi queue.
8. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[basic.stc.thread]`](https://eel.is/c++draft/basic.stc.thread), salinan draft daring tentang thread storage duration.

Daftar rujukan umum: [[References & Research Sources]].
