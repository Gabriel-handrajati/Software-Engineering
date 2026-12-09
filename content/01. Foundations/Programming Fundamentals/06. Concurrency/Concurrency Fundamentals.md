---
title: Concurrency Fundamentals
tags:
  - programming-fundamentals
  - concurrency
  - threads
---

## Gambaran Umum

Aplikasi bisa tetap menerima masukan saat menunggu hasil jaringan. Pekerjaan jaringan belum selesai, tetapi aplikasi masih dapat membuat kemajuan di bagian lain. Inilah **concurrency**: beberapa pekerjaan dapat berlangsung dalam rentang waktu yang bertumpang tindih, termasuk ketika salah satunya sedang menunggu. [1][2]

## Tujuan Belajar

- Membedakan eksekusi sequential, concurrent, dan parallel.
- Membedakan pekerjaan aplikasi dari proses atau thread yang menjalankannya.
- Menelusuri perubahan keadaan thread dan menjelaskan context switch.

## Prasyarat

Pahami pemanggilan dan nilai balik dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Fundamentals|Function Fundamentals]].

## 1. What Is Concurrency?

**Concurrency** berarti beberapa pekerjaan sedang berlangsung dalam periode yang tumpang tindih. Misalnya, aplikasi mulai mengambil data dari jaringan, lalu menangani input pengguna sebelum hasil jaringan tiba. Concurrency tidak mengharuskan tiap pekerjaan sedang menjalankan instruksi CPU pada saat yang sama. [1][3]

## 2. Sequential vs Concurrent Execution

Pada model **sequential**, A selesai sebelum B mulai. Pada model **concurrent**, B dapat maju sebelum A selesai bila tidak ada dependensi yang mengharuskannya menunggu. Jika B membutuhkan hasil A, bagian B yang memakai hasil tersebut tetap harus menunggu. [1][3]

Contoh ini menyederhanakan dua pekerjaan dengan mengabaikan overhead. A perlu `100 ms` menunggu jawaban, dan B perlu `20 ms` kerja CPU. Jika B dikerjakan setelah penantian, totalnya `120 ms`. Jika B dikerjakan selama periode penantian A, keduanya dapat selesai sekitar `100 ms`. Diagram memperlihatkan tumpang tindih antara waktu tunggu A dan kerja CPU B, bukan dua instruksi CPU yang berjalan bersamaan.

```mermaid
sequenceDiagram
  participant A as Pekerjaan A
  participant N as Layanan jaringan
  participant B as Pekerjaan B
  A->>N: Kirim permintaan
  Note over A: Menunggu jawaban
  B->>B: Kerjakan B selama A menunggu
  N-->>A: Jawaban tiba
```

## 3. Concurrency vs Parallelism

**Parallelism** berarti beberapa pekerjaan benar-benar dieksekusi pada waktu yang sama. Satu core yang hanya menjalankan satu alur pada satu saat bisa melayani pekerjaan concurrent dengan bergantian. Dua core dapat menjalankan dua alur secara paralel jika pekerjaannya siap dan runtime mengizinkannya. Menambah concurrency tidak selalu mempercepat komputasi: koordinasi juga membutuhkan waktu. [1][2]

## 4. Processes vs Threads

**Process** memiliki ruang alamat dan resource yang dikelola OS. **Thread** adalah alur eksekusi dengan register dan stack sendiri. Thread dalam proses yang sama biasanya berbagi memori proses sehingga pertukaran data langsung lebih mudah, tetapi mutasi bersama perlu dikoordinasikan. Proses terpisah biasanya bertukar data lewat [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|IPC]], seperti pipe atau shared memory yang sengaja dipetakan. [1][4]

## 5. Tasks & Activities

Dalam materi ini, **task** berarti pekerjaan yang diatur, misalnya mengambil satu laporan, dan **activity** berarti langkah di dalamnya, seperti mengirim permintaan atau mengolah respons. Istilah ini bergantung pada runtime. `asyncio.Task`, misalnya, adalah objek yang menjadwalkan coroutine; beberapa task dapat berjalan bergantian pada satu thread event loop. Jadi satu task aplikasi tidak otomatis berarti satu thread OS. [3]

## 6. Thread Lifecycle & States

Model sederhana memakai keadaan **new** (dibuat), **ready** (siap dan menunggu CPU), **running** (sedang memakai CPU), **blocked** (menunggu kejadian), dan **terminated** (selesai). I/O yang selesai bisa membuat thread kembali ready, tetapi scheduler masih menentukan kapan ia benar-benar mendapat CPU. Nama dan pemisahan keadaan yang ditampilkan alat diagnostik bergantung pada OS atau runtime. [2][4]

## 7. Scheduling & Context Switching

**Scheduler** memilih alur yang siap memakai CPU atau, pada runtime tertentu, pekerjaan yang memakai worker. **Context switch** antar-thread menyimpan keadaan eksekusi yang diperlukan dari thread lama, lalu memulihkan keadaan thread berikutnya. OS dapat mengambil alih CPU tanpa mengganti thread, misalnya jika penanganan singkat di kernel kembali ke thread yang sama. Bergantian menjalankan coroutine pada satu thread juga tidak harus memicu pergantian thread OS. [1][2][3]

## Inti Materi

- Concurrency memungkinkan pekerjaan bertumpang tindih; parallelism memerlukan eksekusi serentak.
- Task adalah unit kerja, sedangkan thread dan proses adalah bagian dari cara menjalankannya.
- Ready berarti boleh berjalan; running berarti sudah mendapat CPU.

## Latihan Mandiri

1. Satu core menjalankan B ketika A menunggu jaringan. Apakah kedua pekerjaan concurrent? Apakah instruksi mereka sedang berjalan paralel?
2. Setelah data tiba, mengapa thread yang menunggu belum tentu langsung running?
3. Jika satu event loop menjalankan lima `asyncio.Task`, apakah pasti ada lima thread OS?
4. Mengapa dua thread dapat melihat efek perubahan pada list yang sama?

<details>
<summary>Kunci jawaban</summary>

1. Ya, periode pekerjaan tumpang tindih. Tidak, karena A sedang menunggu, bukan menjalankan instruksi bersamaan dengan B.
2. Data yang tiba membuat thread siap; scheduler masih harus memberinya CPU.
3. Tidak. Beberapa task dapat berbagi satu thread event loop.
4. Thread dalam satu proses dapat memiliki reference ke objek yang sama di ruang alamat bersama.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Execution Models|Concurrency Execution Models]]
- [[01. Foundations/Computer Science/06. Process and Thread/Process Scheduling and Context Switching|Process Scheduling & Context Switching]]
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]]

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf).
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf).
3. Python Software Foundation, [Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html), Python 3.
4. Python Software Foundation, [`threading`](https://docs.python.org/3/library/threading.html) dan [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html), Python 3.
