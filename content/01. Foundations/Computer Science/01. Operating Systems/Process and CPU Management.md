---
title: Process & CPU Management
tags:
  - computer-science
  - operating-systems
  - processes
  - cpu-scheduling
  - concurrency
---

## Gambaran Umum

Saat editor menunggu data dari disk, CPU tidak harus ikut menunggu. Sistem operasi dapat menjalankan thread lain yang siap, lalu kembali ke editor ketika data tersedia. Untuk melakukan itu, OS melacak keadaan proses, memutuskan siapa memakai CPU, dan menyimpan keadaan eksekusi ketika terjadi pergantian. [1][2][6]

Materi ini membahas model dasar scheduling satu core terlebih dahulu, kemudian mengaitkannya dengan proses, thread, dan pengamatan pada Linux.

## Tujuan Belajar

- Menjelaskan siklus hidup proses serta informasi yang disimpan OS untuk mengelolanya.
- Membedakan scheduler, dispatcher, ready queue, dan context switch.
- Membandingkan FCFS, SJF, Round Robin, priority scheduling, dan MLFQ.
- Menjelaskan kapan proses atau thread perlu komunikasi dan sinkronisasi.

## Prasyarat

Pahami fungsi kernel dari [[01. Foundations/Computer Science/01. Operating Systems/OS Fundamentals and Architecture|OS Fundamentals & Architecture]] serta perbedaan system call, interrupt, dan pergantian mode dari [[01. Foundations/Computer Science/01. Operating Systems/Kernel and System Call Interface|Kernel & System Call Interface]].

## 24. What Is Process Management?

**Process** adalah instans program yang sedang dijalankan. Satu executable dapat dipakai oleh beberapa proses yang memiliki PID, memori, dan keadaan eksekusi berbeda. **Process management** mencakup pembuatan dan penghentian proses, pelacakan statusnya, pemberian waktu CPU, dan pengelolaan resource yang terkait dengannya. [1][6]

OS modern sering menjadwalkan **thread** sebagai satuan eksekusi. Catatan ini memakai kata **tugas** saat penjelasannya berlaku baik untuk proses satu thread maupun untuk thread di dalam proses yang lebih besar.

## 25. Process States

- **New:** masih dibuat.
- **Ready:** bisa berjalan, tetapi belum mendapat core.
- **Running:** sedang menjalankan instruksi pada core.
- **Blocked** atau **waiting:** belum bisa melanjutkan karena menunggu kejadian, misalnya I/O selesai.
- **Terminated:** eksekusi sudah berakhir. [1][6]

Diagram ini menunjukkan perbedaan utama antara **ready** dan **blocked**: tugas ready menunggu CPU, sedangkan tugas blocked belum dapat memanfaatkan CPU meski ada core kosong.

```mermaid
flowchart LR
  New["New"] -->|siap dijadwalkan| Ready["Ready"]
  Ready -->|dispatch| Running["Running"]
  Running -->|dipreempt| Ready
  Running -->|menunggu I/O atau event| Blocked["Blocked"]
  Blocked -->|event selesai| Ready
  Running -->|exit| Terminated["Terminated"]
```

Ini model konseptual. Pada Linux, kode `R` di `ps` mencakup tugas yang sedang berjalan **atau** siap berjalan. `S` menunjukkan tidur yang dapat diinterupsi, dan `Z` menunjukkan proses yang sudah selesai tetapi status keluarnya belum diambil. [7][8]

## 26. Process Control Block (PCB)

**PCB** adalah istilah konseptual untuk catatan kernel tentang suatu proses. Catatan ini dapat memuat PID, status, prioritas, informasi ruang alamat, dan referensi ke resource seperti file terbuka. Untuk melanjutkan eksekusi, OS juga menyimpan konteks CPU seperti register, posisi instruksi, dan stack pointer pada struktur yang sesuai. [1][2][6]

Implementasi tidak harus menyimpan semuanya dalam satu struktur bernama PCB. OS yang mendukung banyak thread dapat memisahkan data proses yang dibagi bersama dari konteks eksekusi tiap thread. [6][8]

## 27. Process Creation & Termination

Pada model Unix/Linux, `fork()` membuat proses anak. Anak dapat menjalankan `execve()` untuk mengganti program yang sedang dijalankannya; `execve()` yang berhasil tidak membuat PID baru. `exit` mengakhiri proses, dan induk dapat mengambil status keluar dengan operasi seperti `waitpid()`. [1][7]

Contohnya, shell dapat membuat proses anak, menjalankan program pada anak, lalu menunggu jika perintah berjalan di foreground. Proses yang telah selesai tetapi masih menunggu statusnya diambil disebut **zombie**. Zombie tidak menjalankan instruksi pengguna; yang tersisa adalah informasi yang dibutuhkan agar status keluarnya bisa diambil. [7]

## 28. CPU Scheduling

**CPU scheduling** memilih tugas ready untuk memakai core. Pilihan ini dapat berubah ketika tugas baru siap, tugas berjalan memblokir diri, jatah waktu habis, atau muncul tugas dengan prioritas lebih tinggi. [2][3][8]

| Ukuran          | Pertanyaan                                                    |
| --------------- | ------------------------------------------------------------- |
| Response time   | Berapa lama dari kedatangan sampai pertama kali mendapat CPU? |
| Turnaround time | Berapa lama dari kedatangan sampai tugas selesai?             |
| Waiting time    | Berapa lama total waktu yang dihabiskan dalam kondisi ready?  |
| Throughput      | Berapa banyak tugas yang selesai per satuan waktu?            |

Mengoptimalkan satu ukuran tidak otomatis memperbaiki yang lain. Memberi kesempatan CPU lebih cepat kepada tugas interaktif bisa memperbaiki response time, sementara pergantian yang terlalu sering menambah overhead. [2][3]

## 29. Scheduler & Dispatcher

**Scheduler** menentukan tugas ready mana yang dipilih. **Dispatcher** adalah peran yang melaksanakan pilihan itu, misalnya memulihkan konteks tugas terpilih dan menyerahkan kendali kepadanya. Pembedaan ini membantu memahami **keputusan** dan **pelaksanaannya**; kernel tidak harus mengimplementasikannya sebagai dua program terpisah. [2][6]

**Dispatch latency** adalah waktu transisi yang diperlukan sebelum tugas terpilih mulai berjalan, termasuk pekerjaan pergantian konteks jika diperlukan. [2][6]

## 30. Scheduling Queues

**Ready queue** berisi tugas yang bisa dijadwalkan. **Wait queue** melacak tugas yang menunggu kondisi tertentu, seperti selesainya I/O. Ketika kondisi terpenuhi, tugas dapat kembali berstatus ready; ia belum tentu langsung mendapat CPU. [1][6]

Istilah _queue_ tidak selalu berarti FIFO (_first in, first out_). Scheduler bisa memakai beberapa antrean prioritas atau struktur per core. Yang penting adalah aturan tugas untuk masuk, dipilih, dan dipindahkan. [4][8]

## 31. Preemptive vs. Non-Preemptive Scheduling

| Pendekatan     | Kapan CPU dapat berpindah dari tugas yang sedang berjalan?                                                   | Trade-off                                                                 |
| -------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| Preemptive     | OS dapat mengambil kembali CPU, misalnya ketika jatah waktu habis atau tugas berprioritas lebih tinggi siap. | Respons lebih terjaga, tetapi pergantian menambah overhead.               |
| Non-preemptive | Tugas berjalan sampai selesai, menunggu I/O, atau menyerahkan CPU secara sukarela.                           | Perpindahan lebih sedikit, tetapi tugas panjang dapat menunda tugas lain. |

**Preemption** berarti mengambil kembali CPU dari tugas yang masih bisa berjalan. Ini berbeda dari tugas yang memblokir diri karena memang belum bisa melanjutkan. [2][3]

## 32. Scheduling Algorithms (FCFS, SJF, RR, Priority, MLFQ)

**CPU burst** adalah interval penggunaan CPU sampai tugas memblokir diri atau selesai. Panjang burst di contoh latihan diketahui; dalam sistem nyata scheduler sering harus memperkirakannya. [3]

| Algoritme                           | Cara memilih                                                                                      | Kekuatan dan keterbatasan                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| FCFS (_First-Come, First-Served_)   | Tugas masuk lebih dulu dijalankan lebih dulu, biasanya tanpa preemption.                          | Sederhana; tugas pendek bisa tertahan di belakang tugas panjang.                                       |
| SJF (_Shortest Job First_)          | Di antara tugas ready, pilih yang diperkirakan punya burst terpendek. Versi dasar non-preemptive. | Dapat menurunkan rata-rata waktu tunggu, tetapi burst perlu diketahui atau diperkirakan.               |
| RR (_Round Robin_)                  | Beri tugas giliran terbatas; antrekan kembali jika jatah habis dan tugas masih ready.             | Tugas mendapat kesempatan lebih awal; giliran yang terlalu pendek menambah biaya pergantian.           |
| Priority                            | Pilih tugas dengan prioritas tertinggi; dapat dibuat preemptive atau non-preemptive.              | Tugas penting didahulukan; tugas berprioritas rendah bisa terus tertunda.                              |
| MLFQ (_Multi-Level Feedback Queue_) | Atur beberapa antrean dan sesuaikan prioritas berdasarkan perilaku tugas.                         | Bisa responsif tanpa tahu burst sebelumnya, tetapi perlu aturan perpindahan dan peningkatan prioritas. |

Dalam RR, jatah waktu satu giliran disebut **quantum**. Dalam priority scheduling, **starvation** berarti tugas terus menunggu karena tugas lain selalu diprioritaskan. **Aging** menaikkan prioritas tugas yang telah lama menunggu. Salah satu rancangan MLFQ memakai kenaikan prioritas berkala dan menurunkan tugas yang menghabiskan jatah CPU pada satu tingkat. Ini model pembelajaran; scheduler OS nyata dapat memakai kebijakan lain atau menggabungkan beberapa kelas penjadwalan. [3][4][8]

### Contoh Praktis: Bandingkan FCFS, SJF, dan Round Robin

Tiga tugas `A`, `B`, `C` tiba pada waktu `0` dalam urutan itu. Burst-nya `5`, `3`, dan `1` satuan waktu. Asumsikan satu core, tanpa I/O dan tanpa biaya pergantian. Tanda `0–2:A` berarti A berjalan dari waktu `0` sampai `2`.

```text
FCFS:            0–5:A  5–8:B  8–9:C
SJF:             0–1:C  1–4:B  4–9:A
RR (quantum 2):  0–2:A  2–4:B  4–5:C  5–7:A  7–8:B  8–9:A
```

Pada FCFS, C baru mendapat CPU pada waktu `8`. Pada RR, C mendapat giliran pada waktu `4` dan selesai pada `5`, sedangkan A menyelesaikan burst-nya pada waktu `9`, bukan `5`. Semua jadwal menggunakan total `9` satuan CPU dalam model ini; yang berubah adalah waktu mulai dan selesai setiap tugas.

## 33. Context Switching

**Context switch** terjadi saat CPU berhenti menjalankan satu tugas dan melanjutkan tugas lain. Kernel menyimpan register serta keadaan eksekusi tugas lama, memilih atau menerima pilihan tugas berikutnya, lalu memulihkan konteks tugas baru. Jika keduanya memakai ruang alamat berbeda, kernel juga perlu mengganti konteks pemetaan memori. [2][6]

Pekerjaan itu memakai waktu CPU dan bisa memengaruhi penggunaan cache. Masuk kernel karena system call tidak selalu memicu context switch: jika kernel menyelesaikan operasi dan kembali ke thread yang sama, tidak ada pergantian thread. [2][6]

## 34. Process & Thread Management in OS

**Thread** membawa alur eksekusi sendiri, misalnya register, posisi instruksi, dan stack. Thread dalam satu proses biasanya berbagi ruang alamat dan resource proses seperti descriptor file. Proses yang terpisah pada umumnya memiliki ruang alamat terpisah dan berkomunikasi melalui antarmuka yang disediakan OS. [5][6][8][9]

Pada Linux dengan procps-ng, perintah berikut membaca daftar thread shell sendiri. `PID` mengidentifikasi proses dan `TID` mengidentifikasi thread pada keluaran ini. Shell dengan satu thread hanya menampilkan satu baris data. [8]

```bash
ps -L -p "$$" -o pid,ppid,tid,stat,comm
```

## 35. IPC & Process Synchronization in OS

**IPC** (_inter-process communication_) memberi cara bagi proses untuk bertukar data. **Synchronization** mengatur kapan dan dalam urutan apa operasi boleh dilakukan. Keduanya terkait, tetapi bertukar data saja tidak otomatis memastikan akses bersama teratur. [5][6][9]

| Mekanisme     | Contoh kegunaan                                                                          |
| ------------- | ---------------------------------------------------------------------------------------- |
| Pipe          | Mengalirkan byte dari satu proses ke proses lain, misalnya pada pipeline shell.          |
| Shared memory | Memetakan wilayah memori yang sama ke beberapa proses.                                   |
| Mutex         | Membatasi akses ke bagian kritis agar hanya satu peserta memegang kunci pada satu waktu. |

Misalnya, dua thread sama-sama membaca penghitung `10`, lalu masing-masing menghitung dan menulis `11`. Hasil akhirnya `11`, padahal semestinya `12`. Ini contoh **race condition**: hasil bergantung pada urutan operasi. Dengan mutex yang sesuai, satu thread menyelesaikan urutan baca–ubah–tulis sebelum thread lain memulainya. Jika pemakai shared memory adalah proses terpisah, gunakan mekanisme sinkronisasi yang memang mendukung pemakaian antarproses. [5][9]

## Kesalahan Umum

- **Menyamakan ready dan blocked.** Tugas ready menunggu core; tugas blocked menunggu kejadian supaya bisa berjalan.
- **Menganggap `execve()` membuat proses baru.** Ia mengganti program proses yang memanggilnya jika berhasil.
- **Menganggap semua system call memicu context switch.** Masuk kernel mode berbeda dari pergantian thread yang berjalan.
- **Menganggap shared memory otomatis aman.** Berbagi wilayah memori tidak menjamin akses dari semua peserta sudah tersinkronisasi.

## Inti Materi

- OS melacak proses dan thread, termasuk status serta konteks yang diperlukan agar eksekusi bisa dilanjutkan.
- Scheduler memilih tugas ready; dispatcher melaksanakan perpindahan kendali.
- Algoritme scheduling menyeimbangkan respons, penyelesaian tugas, prioritas, dan overhead dengan cara berbeda.
- IPC menyediakan jalur komunikasi; sinkronisasi menjaga urutan operasi pada data atau resource yang dipakai bersama.

## Latihan Mandiri

1. Sebuah tugas berhenti karena menunggu disk, lalu disk mengirim sinyal penyelesaian. Ke keadaan apa tugas berpindah sebelum scheduler memberinya CPU?
2. Apa yang membedakan efek `fork()` dan `execve()`? Sebutkan apa yang terjadi pada PID.
3. Dari contoh RR pada subbab 32, berapa response time dan turnaround time B?
4. Kenapa quantum yang semakin kecil tidak selalu membuat Round Robin lebih baik?
5. Dua proses memetakan shared memory dan sama-sama mengubah penghitung. Mengapa shared memory belum cukup untuk memastikan hasil benar?

<details>
<summary>Kunci jawaban</summary>

1. Dari blocked ke ready. Selesainya I/O berarti tugas bisa dijalankan, belum berarti core sudah dialokasikan.
2. `fork()` membuat proses anak dengan PID baru. `execve()` mengganti program yang berjalan di proses pemanggil dan mempertahankan PID-nya.
3. B pertama mendapat CPU pada waktu `2`, jadi response time-nya `2`. B selesai pada `8` dan tiba pada `0`, jadi turnaround time-nya `8`.
4. Quantum kecil memberi giliran lebih cepat, tetapi memperbanyak context switch dan waktu yang dihabiskan untuk pergantian.
5. Kedua proses dapat membaca nilai lama yang sama dan menimpa hasil satu sama lain. Perlu aturan sinkronisasi antarproses untuk melindungi rangkaian operasi.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Kernel and System Call Interface|Kernel & System Call Interface]] — system call, timer interrupt, dan pemisahan mode.
- [[01. Foundations/Computer Science/01. Operating Systems/I-O and Device Management|I/O & Device Management]] — bagaimana kejadian perangkat membangunkan tugas yang menunggu.
- [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]] — pengamatan proses dengan `ps`, `top`, dan `htop`.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: The Process](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf), untuk keadaan proses dan struktur data kernel.
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf), untuk timer, preemption, dan context switching.
3. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf), untuk metrik scheduling, FIFO, SJF, dan Round Robin.
4. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Scheduling: The Multi-Level Feedback Queue](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf), untuk feedback, starvation, dan periodic priority boost.
5. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) dan [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf), untuk thread, race condition, dan mutual exclusion.
6. Russ Cox, Frans Kaashoek, dan Robert Morris, [_xv6: A Simple, Unix-like Teaching Operating System_](https://pdos.csail.mit.edu/6.1810/2025/xv6/book-riscv-rev5.pdf), revisi 5 (2025), bab 1, 2, dan 7: proses, pipe, organisasi kernel, dan scheduling.
7. Linux man-pages — [`fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html), [`execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html), dan [`wait(2)`](https://man7.org/linux/man-pages/man2/wait.2.html).
8. Linux man-pages — [`sched(7)`](https://man7.org/linux/man-pages/man7/sched.7.html) dan [`pthreads(7)`](https://man7.org/linux/man-pages/man7/pthreads.7.html); procps-ng — [`ps(1)`](https://man7.org/linux/man-pages/man1/ps.1.html), bagian _Process State Codes_ dan _Thread Display_.
9. Linux man-pages — [`pipe(7)`](https://man7.org/linux/man-pages/man7/pipe.7.html) dan [`shm_overview(7)`](https://man7.org/linux/man-pages/man7/shm_overview.7.html), untuk IPC dan kebutuhan sinkronisasi shared memory.

Daftar rujukan umum: [[References & Research Sources]].
