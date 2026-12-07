---
title: Deadlocks & Liveness
tags:
  - computer-science
  - concurrency
  - deadlock
  - liveness
---

## Gambaran Umum

Sebuah program bisa menjaga data tetap konsisten dan masih gagal menyelesaikan pekerjaan. Dua thread mungkin menunggu lock satu sama lain, terus mengulang percobaan tanpa hasil, atau membuat satu thread selalu kalah mendapat giliran. **Liveness** membahas apakah kemajuan yang diharapkan pada akhirnya terjadi. Materi ini membedakan bentuk kegagalannya dan cara menangani alokasi resource. [1][2][4]

## Tujuan Belajar

- Mengenali empat syarat deadlock dan membaca resource allocation graph.
- Membedakan prevention, avoidance, detection, dan recovery.
- Menjalankan uji safe state pada contoh Banker’s Algorithm.
- Membedakan deadlock, starvation, dan livelock, serta menjelaskan peran fairness.

## Prasyarat

Pahami mutex dan critical section dari [[01. Foundations/Computer Science/06. Process and Thread/Synchronization and Coordination|Synchronization & Coordination]], serta waktu tunggu dan prioritas dari [[01. Foundations/Computer Science/06. Process and Thread/Process Scheduling and Context Switching|Process Scheduling & Context Switching]].

## 65. What Is a Deadlock?

**Deadlock** adalah keadaan ketika sekelompok tugas tidak dapat maju karena masing-masing menunggu kejadian atau resource yang hanya bisa disediakan oleh tugas lain dalam kelompok itu. Misalnya, T1 memegang lock A dan menunggu B, sedangkan T2 memegang B dan menunggu A. Keduanya tidak akan mencapai bagian kode yang melepaskan lock tanpa perubahan dari luar. Menunggu lock saja belum berarti deadlock jika pemegangnya masih dapat maju dan melepaskannya. [1][2]

## 66. Four Necessary Conditions of Deadlock

Dalam model alokasi resource yang dibahas di sini, empat kondisi berikut diperlukan agar deadlock dapat terjadi: [1][2]

1. **Mutual exclusion:** setidaknya satu resource hanya bisa dipakai oleh satu peserta pada satu waktu.
2. **Hold and wait:** tugas memegang resource sambil menunggu resource lain.
3. **No preemption:** resource tidak dapat diambil paksa dengan aman; pemegangnya harus melepaskannya. Ini membahas resource, bukan preemption jatah CPU.
4. **Circular wait:** setiap tugas dalam rantai menunggu resource yang dipegang tugas berikutnya, hingga rantai kembali ke tugas pertama.

Deadlock tidak dapat terjadi dalam model ini jika setidaknya satu kondisi tersebut selalu dicegah. Menemukan beberapa kondisi saja belum membuktikan deadlock. [1][2]

## 67. Resource Allocation Graph

**Resource allocation graph** menggambarkan tugas, resource, dan hubungan di antaranya. Panah **tugas → resource** berarti permintaan belum terpenuhi; panah **resource → tugas** berarti resource sudah dialokasikan. Pada diagram, lock A dan B masing-masing punya satu instans. [1]

```mermaid
flowchart LR
  A["Lock A"] -->|dialokasikan ke| T1(("Thread T1"))
  T1 -->|meminta| B["Lock B"]
  B -->|dialokasikan ke| T2(("Thread T2"))
  T2 -->|meminta| A
```

Jika setiap jenis resource hanya punya satu instans, siklus pada graph dengan permintaan aktif menunjukkan deadlock. Jika suatu jenis punya beberapa instans, siklus saja belum cukup: tugas di luar siklus mungkin bisa menyelesaikan pekerjaan dan melepas instans yang memenuhi permintaan. Tanpa siklus, tidak ada deadlock dalam model graph ini. [1]

## 68. Deadlock Prevention

**Prevention** merancang aturan yang membuat setidaknya satu syarat deadlock tidak dapat terjadi. Contohnya, jika semua thread selalu mengambil lock dari urutan global kecil ke besar, rantai penantian pengambilan lock tidak dapat kembali ke lock yang lebih kecil. Ini memutus circular wait. [1][2]

Cara lain adalah mewajibkan tugas memperoleh seluruh resource yang dibutuhkan sekaligus sebelum mulai. Ini mencegah hold and wait, tetapi dapat membuat resource sudah dipesan padahal belum dipakai. [1]

## 69. Deadlock Avoidance

**Avoidance** menilai keputusan alokasi sebelum memberikannya. **Safe state** berarti masih ada setidaknya satu urutan penyelesaian yang memungkinkan setiap tugas memperoleh kebutuhan maksimum sisanya, selesai, lalu mengembalikan resource agar tugas berikutnya dapat maju. Aturan ini bergantung pada informasi tentang kebutuhan maksimum. [1][3]

**Unsafe state** berarti tidak ada urutan yang menjamin semua kebutuhan maksimum itu dapat dipenuhi. Ia belum tentu deadlock saat ini: tugas mungkin belum menunggu, atau bisa selesai dengan kebutuhan aktual yang lebih kecil. [1][3]

## 70. Banker’s Algorithm

**Banker’s Algorithm** adalah teknik avoidance untuk beberapa jenis resource yang dapat memiliki lebih dari satu instans. Algoritme melacak `Available` (instans bebas), `Allocation` (yang sudah dipegang), `Max` (kebutuhan maksimum), dan `Need = Max − Allocation`. Permintaan yang masih dalam batas `Need` dan `Available` disimulasikan terlebih dahulu. Jika hasilnya unsafe, permintaan ditunda. [1][3]

### Contoh Praktis: Uji Safe State

Ada dua jenis resource, X dan Y, dengan total `(2, 3)` instans. Angka pada setiap pasangan ditulis dalam urutan `(X, Y)`. Setelah alokasi berikut, `Available = (0, 1)`.

| Tugas | Allocation | Max      | Need     |
| ----- | ---------- | -------- | -------- |
| A     | `(1, 0)`   | `(2, 1)` | `(1, 1)` |
| B     | `(1, 1)`   | `(1, 2)` | `(0, 1)` |
| C     | `(0, 1)`   | `(2, 2)` | `(2, 1)` |

1. Mulai dengan `Work = Available = (0, 1)`. B dapat dipilih karena `Need` B tidak melebihi `Work` pada kedua komponen.
2. Simulasikan B selesai. Tambahkan alokasi B ke `Work`, sehingga menjadi `(1, 2)`. Kebutuhan tambahan B hanya dipinjam lalu dikembalikan dalam simulasi, jadi kenaikan bersihnya adalah alokasi yang B pegang sejak awal.
3. A kini dapat selesai. Setelah alokasinya dikembalikan, `Work = (2, 2)`. C kemudian dapat selesai dan `Work` menjadi `(2, 3)`. Maka `B → A → C` adalah satu urutan aman.

Jika A meminta `(0, 1)` lebih dahulu, permintaan muat di `Available` dan masih dalam `Need` A. Namun pemberian sementara membuat `Work = (0, 0)` dan `Need` A menjadi `(1, 0)`. Tidak ada tugas yang dapat dijamin selesai dengan `Work` tersebut. Banker’s Algorithm menunda permintaan itu meski Y sedang tersedia. [1][3]

## 71. Deadlock Detection

Pendekatan **detection** mengizinkan alokasi berlangsung dan memeriksa apakah deadlock sudah terjadi. Untuk resource satu instans per jenis, **wait-for graph** menyederhanakan graph: `T1 → T2` berarti T1 menunggu resource yang dipegang T2. Siklus menunjukkan deadlock dengan asumsi model ini. [1]

Untuk beberapa instans, deteksi dapat mensimulasikan penyelesaian tugas memakai `Available`, `Allocation`, dan **permintaan yang sedang menunggu**. Ini berbeda dari Banker’s Algorithm yang memakai `Need` maksimum untuk menilai keputusan alokasi. Menjalankan deteksi lebih sering memberi hasil lebih cepat tetapi menambah biaya pemeriksaan. [1]

## 72. Deadlock Recovery

**Recovery** memutus penantian setelah deadlock terdeteksi. Sistem dapat menghentikan salah satu tugas atau, jika resource dan state mendukungnya, mengambil kembali resource serta melakukan **rollback**, yaitu mengembalikan pekerjaan ke titik konsisten sebelumnya. Pada dua transaksi yang saling menunggu lock, membatalkan salah satunya dapat memberi transaksi lain kesempatan menyelesaikan pekerjaan. [1][2]

Pemulihan harus mempertimbangkan pekerjaan yang hilang dan efek yang sudah terlihat di luar tugas. Mengambil paksa mutex tidak otomatis aman karena pemegangnya mungkin baru mengubah sebagian state. Pemilihan korban yang berulang pada tugas yang sama juga dapat menimbulkan starvation. [1][2]

## 73. Starvation

**Starvation** terjadi jika satu tugas terus tertunda sementara tugas lain masih membuat kemajuan. Contohnya, sebuah tugas berprioritas rendah selalu kalah dari tugas berprioritas lebih tinggi yang terus datang. Tidak perlu ada siklus tunggu. **Aging**, yaitu menaikkan prioritas berdasarkan lamanya menunggu, dapat membantu jika aturan scheduler memberi tugas itu kesempatan setelah prioritasnya naik. [1][4]

## 74. Livelock

Pada **livelock**, peserta terus bertindak atau mengubah state, tetapi pekerjaan yang dituju tidak selesai. Misalnya, dua thread melepas lock ketika tidak bisa mengambil lock kedua, lalu keduanya langsung mencoba lagi dengan pola waktu yang sama. Keduanya aktif, namun tidak mencapai bagian yang menyelesaikan pekerjaan. Mengubah strategi retry agar peserta tidak terus bergerak serempak dapat membantu; retry saja tidak menjamin progres. [2][4]

## 75. Fairness

**Fairness** adalah sifat kebijakan tentang siapa yang mendapat kesempatan untuk maju. Contohnya, antrean lock dapat mendahulukan peserta yang paling lama menunggu. Fairness pada lock berbeda dari fairness penjadwalan CPU: satu kebijakan tidak otomatis menjamin yang lain. Fairness juga tidak selalu berarti semua tugas mendapat waktu CPU yang sama atau punya batas tunggu dalam detik. [1][5]

Pada Java, mode fair `ReentrantLock` memprioritaskan thread yang sudah lama menunggu ketika ada perebutan, dengan kemungkinan biaya throughput. Pemanggilan `tryLock()` tanpa timeout dapat mengambil lock yang tersedia meski ada thread yang sudah mengantre, sehingga kontrak setiap operasi tetap penting. [5]

## Inti Materi

- Deadlock melibatkan penantian yang saling mengunci; starvation membiarkan sebagian tugas maju; livelock membuat peserta aktif tanpa menyelesaikan pekerjaan.
- Prevention mengubah aturan agar satu kondisi deadlock tidak terpenuhi. Avoidance mengevaluasi keputusan alokasi sebelum resource diberikan.
- Safe state berarti ada urutan penyelesaian yang layak. Unsafe tidak sama dengan deadlock yang sudah terjadi.
- Detection dan recovery menangani keadaan aktual; fairness mengatur kesempatan untuk maju.

## Latihan Mandiri

1. T1 menunggu lock A yang dipegang T2. T2 masih bisa menyelesaikan pekerjaannya tanpa menunggu siapa pun. Apakah ini deadlock?
2. Mengapa aturan mengambil lock menurut urutan global menangkal siklus?
3. Pada contoh Banker’s Algorithm, mengapa resource Y yang tersedia tidak langsung diberikan saat A meminta `(0, 1)`?
4. Sebuah graph memiliki siklus, tetapi salah satu jenis resource punya dua instans. Apakah siklus itu cukup untuk menyimpulkan deadlock?
5. Dua thread aktif mencoba dan melepas lock tanpa menyelesaikan pekerjaan. Pada kasus lain, thread prioritas rendah tidak mendapat giliran saat thread lain terus selesai. Apa nama masing-masing gejala?

<details>
<summary>Kunci jawaban</summary>

1. Belum. T2 masih dapat maju serta melepas A, sehingga penantian T1 dapat berakhir.
2. Setiap penantian mengikuti arah urutan yang sama. Siklus harus kembali ke awal dan itu memerlukan arah yang melanggar urutan.
3. Setelah pemberian sementara, `Available` menjadi `(0, 0)` dan tidak ada tugas yang dapat dijamin selesai. Alokasi akan menghasilkan keadaan unsafe.
4. Tidak. Instans lain mungkin dapat dilepas oleh tugas di luar siklus dan memenuhi permintaan. Periksa alokasi serta permintaan aktual.
5. Kasus pertama adalah livelock. Kasus kedua adalah starvation.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Synchronization and Coordination|Synchronization & Coordination]] — mutex, semaphore, dan dining philosophers.
- [[01. Foundations/Computer Science/06. Process and Thread/Process Scheduling and Context Switching|Process Scheduling & Context Switching]] — prioritas, aging, dan pilihan tugas.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — jaminan progres lock-free dan wait-free.

## Referensi

1. University of Illinois Chicago, [Operating Systems: Deadlocks](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/7_Deadlocks.html), untuk kondisi deadlock, graph, prevention, avoidance, detection, dan recovery.
2. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Common Concurrency Problems](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf), untuk deadlock dan strategi penguncian.
3. Edsger W. Dijkstra, [The Mathematics Behind the Banker’s Algorithm](https://www.cs.utexas.edu/~EWD/transcriptions/EWD06xx/EWD623.html), EWD 623, diterbitkan dalam _Selected Writings on Computing_, Springer, 1982.
4. Oracle, _The Java Tutorials_ — [Starvation and Livelock](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html), untuk pembedaan kegagalan liveness.
5. Oracle, Java SE 21 API, [`ReentrantLock`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html), untuk mode fairness dan kontrak `tryLock()`.

Daftar rujukan umum: [[References & Research Sources]].
