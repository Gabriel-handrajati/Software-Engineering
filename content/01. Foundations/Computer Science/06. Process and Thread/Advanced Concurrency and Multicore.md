---
title: Advanced Concurrency & Multicore
tags:
  - computer-science
  - concurrency
  - threads
  - multicore
---

## Gambaran Umum

Dua thread yang berbagi data perlu menjawab tiga pertanyaan: apakah salah satunya bisa terus tertahan, kapan perubahan data boleh dibaca, dan apa biaya koordinasi antarcache? **Jaminan progres**, **model memori**, dan **perilaku cache** menjawab pertanyaan yang berbeda. Algoritme bisa benar secara fungsional tetapi melambat saat banyak core berebut satu cache line. [1][2][3][4]

## Tujuan Belajar

- Membedakan jaminan progres blocking, lock-free, dan wait-free.
- Menelusuri hubungan happens-before pada publikasi data antarthread.
- Menjelaskan pengaruh cache coherence, false sharing, dan CPU affinity.
- Membandingkan work stealing, event-driven concurrency, dan RCU, serta memakai ThreadSanitizer untuk memeriksa eksekusi yang diuji.

## Prasyarat

Pahami thread, context switch, race condition, dan mutex dari [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]]. Contoh memory ordering menggunakan aturan C++, sedangkan CPU affinity dan RCU dibahas dalam konteks Linux.

## 85. Lock-Free Algorithms

**Lock-free** memberi jaminan progres sistem: jika sejumlah thread terus mengambil langkah pada operasi, setidaknya ada operasi yang selesai dalam jumlah langkah terbatas. Satu thread tertentu masih bisa kalah berulang kali dan tidak menyelesaikan operasinya, keadaan yang disebut **starvation**. [1][2]

Misalnya, beberapa thread mencoba memperbarui penghitung dengan **compare-and-exchange (CAS)**. Operasi atomik ini hanya mengganti nilai jika nilai yang dibaca masih cocok dengan nilai yang diharapkan. Dalam loop dengan CAS yang tidak gagal secara semu, kegagalan karena nilai lama sudah berubah menunjukkan ada pembaruan oleh thread lain. Contoh ini mengasumsikan CAS pada tipe dan platform tersebut benar-benar lock-free. Menggunakan CAS saja belum membuktikan progres seluruh algoritme. [1][2]

## 86. Wait-Free Algorithms

**Wait-free** menjamin setiap operasi akan selesai dalam jumlah langkahnya sendiri yang terbatas, terlepas dari langkah thread lain. Ini lebih kuat daripada lock-free, yang masih mengizinkan satu thread berulang kali kalah oleh thread lain. Jumlah langkah algoritme berbeda dari waktu dinding: OS masih dapat menghentikan sementara thread yang sedang dijadwalkan. [2]

## 87. Non-Blocking Synchronization

**Non-blocking synchronization** mencakup pendekatan dengan jaminan progres yang tidak bergantung pada thread lain melepas lock. Sebaliknya, pada **blocking synchronization**, pemegang mutex dapat membuat thread lain tertahan jika ia belum melepaskan mutex. Pilihan pendekatan perlu memperhitungkan biaya retry, contention (perebutan resource), dan kompleksitas pengelolaan umur data. [1][2][8]

| Pendekatan  | Siapa yang dijamin dapat maju?                                        | Konsekuensi                                                                   |
| ----------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Mutex biasa | Thread lain dapat tertahan selama pemegang belum melepas mutex.       | Bagian kritis mudah dinyatakan, tetapi progres bergantung pada pemegang lock. |
| Lock-free   | Ada operasi yang selesai ketika thread terus mengambil langkah.       | Satu thread masih dapat mengalami starvation.                                 |
| Wait-free   | Setiap operasi selesai dalam jumlah langkahnya sendiri yang terbatas. | Jaminan lebih kuat; pembuktian dan implementasinya dapat lebih rumit.         |

## 88. Memory Ordering

**Memory ordering** menentukan efek operasi memori yang boleh diamati antarthread. Compiler dan prosesor dapat menjalankan operasi dengan cara yang tidak selalu tampak seperti urutan teks program bagi core lain, selama tetap memenuhi aturan model memori bahasa. Dalam C++, operasi atomik menawarkan pilihan jaminan berikut: [1][3]

- `relaxed` menjaga atomisitas objek yang diakses, tetapi tidak membangun sinkronisasi untuk memublikasikan data terkait.
- `release` pada store dan `acquire` pada load dapat menyinkronkan dua thread. Dalam contoh satu kali publikasi, sinkronisasi terjadi jika load membaca nilai yang ditulis store release tersebut.
- `seq_cst` menambahkan urutan total untuk operasi `seq_cst`, di samping aturan yang berlaku untuk operasi masing-masing. Ini tidak membuat akses biasa yang berlomba menjadi aman.

## 89. Happens-Before Relationship

**Happens-before** adalah relasi yang dipakai model memori untuk menentukan apakah efek satu operasi harus tersedia bagi operasi lain. Ia dapat terbentuk dari urutan dalam thread (**sequenced-before**) dan hubungan sinkronisasi antarthread (**synchronizes-with**). Relasi ini transitif; dua operasi yang kebetulan terjadi berurutan menurut jam belum tentu memiliki hubungan happens-before. [1]

### Contoh Praktis: Publikasikan Data Satu Kali

Anggap `payload` adalah `int` biasa, dan `ready` adalah `std::atomic<bool>` yang awalnya `false`. Produsen menulis `payload = 42`, lalu menjalankan `ready.store(true, std::memory_order_release)`. Konsumen menjalankan `ready.load(std::memory_order_acquire)` dan hanya membaca `payload` jika hasilnya `true`. Tidak ada produsen lain atau penulisan ulang `payload` dalam contoh ini. [1]

```mermaid
flowchart LR
  A["Produsen: tulis payload = 42"] -->|sequenced-before| B["Produsen: store release true"]
  B -->|synchronizes-with jika load membaca nilai itu| C["Konsumen: load acquire true"]
  C -->|sequenced-before| D["Konsumen: baca payload"]
```

Jika load membaca `true` dari store release, rantai pada diagram membuat penulisan `payload` **happens-before** pembacaannya. Jika load masih membaca `false`, konsumen belum boleh membaca `payload`. Mengganti kedua akses `ready` menjadi `relaxed` menghilangkan hubungan tersebut, sehingga pembacaan payload yang bentrok dapat menjadi **data race**. [1]

## 90. False Sharing

**False sharing** terjadi ketika beberapa core mengakses objek berbeda yang kebetulan berada di **cache line** yang sama, dan setidaknya satu core sering menulis. Cache line adalah blok data yang dikelola cache sebagai satu unit. Jika dua thread terus menulis penghitung masing-masing pada line yang sama, line itu dapat berulang kali berpindah kepemilikan atau memicu invalidasi salinan, walaupun setiap thread hanya mengakses penghitungnya sendiri. [3][4]

Jika pengukuran menunjukkan false sharing, salah satu pendekatan adalah memisahkan penghitung per thread dan menggabungkan hasil pada akhir pekerjaan. Bila tata letak memori menjadi penyebabnya, pisahkan penempatan nilai yang sering ditulis ke line yang berbeda. Ukur ulang karena padding juga menambah penggunaan memori. [4]

## 91. Cache Coherence & Concurrency

**Cache coherence** mengoordinasikan salinan data yang sama pada cache beberapa core agar pembacaan dan penulisan ke lokasi itu mengikuti aturan yang konsisten. Implementasi lazim bekerja pada granularity cache line. **Memory consistency** membahas urutan yang boleh diamati untuk operasi terhadap beberapa lokasi. Coherence pada `ready` tidak dengan sendirinya menentukan apakah perubahan pada `payload` telah dipublikasikan secara sah menurut model C++. [1][3]

## 92. CPU Affinity

**CPU affinity** membatasi himpunan CPU logis tempat scheduler boleh menjalankan suatu thread. Di Linux, `sched_setaffinity()` mengatur himpunan tersebut, dan `sched_getaffinity()` membacanya. Satu CPU logis dalam mask berarti thread dibatasi ke CPU itu, tetapi thread tersebut tidak mendapat CPU secara eksklusif. [5]

Affinity dapat membantu mempertahankan lokalitas cache dengan mengurangi migrasi. Mask yang terlalu sempit dapat menahan pekerjaan di CPU sibuk saat CPU lain kosong. Bandingkan hasil dengan dan tanpa pembatasan pada beban yang representatif. [5]

## 93. Work Stealing

Dalam **work stealing**, setiap worker umumnya mengerjakan task dari antrean sendiri. Worker yang kehabisan pekerjaan mengambil task dari worker lain yang masih memilikinya. Strategi ini membantu membagi beban tanpa mewajibkan semua operasi melalui satu antrean global. [6]

Misalnya, satu worker selesai memproses partisi kecil sementara worker lain masih memiliki banyak subtask. Worker yang selesai dapat mengambil subtask siap jalan. Batasnya adalah biaya koordinasi dan kemungkinan berkurangnya lokalitas cache, terutama jika task terlalu kecil dibandingkan biaya memindahkannya. [3][6]

## 94. Event-Driven Concurrency

Dalam **event-driven concurrency**, pekerjaan dijalankan sebagai respons terhadap kejadian, seperti data jaringan siap atau operasi I/O selesai. **Event loop** menjadwalkan callback untuk menangani kejadian tersebut. Pada Node.js, callback JavaScript yang terlalu lama menahan event loop sehingga callback lain ikut terlambat; beberapa operasi dibantu worker pool, tetapi menjalankan perhitungan berat langsung di callback tetap dapat menahan loop. [7]

Contohnya, server dapat menangani koneksi lain saat menunggu satu operasi I/O. Jika handler justru melakukan perhitungan CPU yang panjang, pecah pekerjaan bila sesuai atau pindahkan ke worker, sehingga event loop dapat kembali melayani kejadian lain. [7]

## 95. Read-Copy-Update (RCU)

**Read-Copy-Update (RCU)** mendukung akses baca yang sering dengan memisahkan publikasi versi baru dari pembersihan versi lama. Dalam contoh pembaruan konfigurasi Linux: [8]

1. Writer menyiapkan versi baru dan memublikasikan referensi ke versi itu lewat mekanisme RCU.
2. Reader yang masih berada dalam **read-side critical section** dapat tetap memegang referensi lama.
3. Writer menunggu **grace period**, yaitu sampai read-side critical section yang sudah berlangsung sebelum awal grace period selesai, baru membebaskan versi lama.

RCU menangani publikasi dan umur versi yang masih dibaca. Jika beberapa writer dapat mengubah struktur yang sama, pembaruannya tetap memerlukan koordinasi yang sesuai. [8]

## 96. Race Detection & Thread Sanitizers

Dalam C++, **data race** terjadi saat dua akses yang bertentangan berpotensi bersamaan, setidaknya satu akses bukan atomik, dan keduanya tidak terurut oleh happens-before. Menulis dan membaca objek yang sama dari thread berbeda tanpa sinkronisasi adalah contoh umum. **Race condition** lebih luas: hasil bisa salah karena urutan kejadian walaupun tiap akses sudah atomik. [1]

**ThreadSanitizer (TSan)** adalah detektor data race dinamis. Pada platform yang didukung, bangun program C/C++ dengan Clang menggunakan `-fsanitize=thread` saat kompilasi dan linking, lalu jalankan pengujian. Flag `-g` membantu mengaitkan laporan dengan lokasi sumber. Gunakan laporan untuk menelusuri akses yang bentrok dan sinkronisasi yang seharusnya mengurutkannya. Pengujian yang bersih belum membuktikan semua jalur bebas race; TSan hanya memeriksa eksekusi yang dijalankan. [9]

## Inti Materi

- Lock-free menjamin progres sistem; wait-free memberi jaminan per operasi.
- Happens-before menjelaskan kapan pembacaan data bersama sah menurut model memori.
- Cache coherence tidak menggantikan sinkronisasi, dan false sharing bisa memperlambat akses ke data yang berbeda.
- Pilih mekanisme sesuai masalah: work stealing membagi beban, event loop mengatur kejadian, dan RCU mengelola versi dan umur data untuk pembaca.

## Latihan Mandiri

1. Satu thread selalu gagal memperbarui nilai, tetapi thread lain terus menyelesaikan operasi. Apakah pengamatan ini bertentangan dengan lock-free atau wait-free?
2. Dalam contoh `payload` dan `ready`, mengapa mengganti store dan load menjadi `relaxed` tidak cukup walaupun `ready` tetap atomik?
3. Dua thread memperbarui penghitung berbeda pada satu cache line. Program benar tetapi melambat ketika kedua thread berjalan di core berbeda. Apa penyebab yang masuk akal dan bagaimana mengujinya?
4. RCU telah memublikasikan referensi versi baru. Mengapa versi lama belum boleh langsung dibebaskan?
5. Satu pengujian selesai tanpa laporan ThreadSanitizer. Apa yang masih belum bisa disimpulkan?

<details>
<summary>Kunci jawaban</summary>

1. Progres thread lain sesuai dengan lock-free. Jika thread yang gagal terus mengambil langkah tanpa pernah menyelesaikan operasi, eksekusi itu bertentangan dengan wait-free.
2. Atomisitas `ready` mengatur objek itu saja. Tanpa sinkronisasi release–acquire atau mekanisme setara, penulisan `payload` tidak diurutkan sebelum pembacaan oleh thread lain.
3. False sharing. Uji dengan menempatkan penghitung pada cache line terpisah atau mengakumulasi secara lokal, lalu bandingkan throughput pada beban dan penempatan thread yang sama.
4. Reader lama mungkin masih menggunakannya. Grace period memastikan read-side critical section yang relevan sudah berakhir sebelum versi lama dibebaskan.
5. Hasil itu tidak menjamin jalur dan penjadwalan lain bebas data race, dan tidak membuktikan ketiadaan race condition logis.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — scheduling CPU, thread, dan mutex.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — ruang alamat dan cara OS mengelola memori.

## Referensi

1. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[intro.races]`](https://eel.is/c++draft/intro.races), [`[intro.progress]`](https://eel.is/c++draft/intro.progress), [`[atomics.order]`](https://eel.is/c++draft/atomics.order), dan [`[atomics.lockfree]`](https://eel.is/c++draft/atomics.lockfree), salinan daring draft yang diperbarui.
2. Maurice Herlihy, [Wait-Free Synchronization](https://cs.brown.edu/people/mph/Herlihy91/p124-herlihy.pdf), _ACM Transactions on Programming Languages and Systems_, 13(1), 1991.
3. Vijay Nagarajan, Daniel J. Sorin, Mark D. Hill, dan David A. Wood, [A Primer on Memory Consistency and Cache Coherence](https://pages.cs.wisc.edu/~markhill/papers/primer2020_2nd_edition.pdf), edisi kedua, 2020.
4. The Linux Kernel Documentation, [False Sharing](https://docs.kernel.org/kernel-hacking/false-sharing.html).
5. Linux man-pages, [`sched_setaffinity(2)` dan `sched_getaffinity(2)`](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html).
6. Robert D. Blumofe dan Charles E. Leiserson, [Scheduling Multithreaded Computations by Work Stealing](https://doi.org/10.1145/324133.324234), _Journal of the ACM_, 46(5), 1999.
7. Node.js, [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop).
8. The Linux Kernel Documentation, [What is RCU? — “Read, Copy, Update”](https://docs.kernel.org/RCU/whatisRCU.html), terutama bagian pemisahan penghapusan referensi dan reklamasi memori.
9. LLVM Project, [Clang ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html), bagian _Usage_ dan _Supported Platforms_.

Daftar rujukan umum: [[References & Research Sources]].
