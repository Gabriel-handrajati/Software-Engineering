---
title: Process Scheduling & Context Switching
tags:
  - computer-science
  - processes
  - threads
  - cpu-scheduling
---

## Gambaran Umum

Saat lebih dari satu tugas siap memakai CPU, sistem operasi perlu mengatur giliran. **Scheduling** menentukan tugas mana yang dipilih; **context switching** memungkinkan CPU meninggalkan satu alur eksekusi dan melanjutkan alur lain. Materi ini mulai dari satu core agar perilaku algoritme mudah dihitung, lalu membahas apa yang berubah ketika ada banyak core. [1][2][6]

## Tujuan Belajar

- Membedakan scheduler, dispatcher, antrean, dan pergantian konteks.
- Menghitung waiting, turnaround, dan response time dari jadwal sederhana.
- Membandingkan FCFS, SJF, SRTF, Round Robin, priority, MLQ, dan MLFQ.
- Menjelaskan peran OS dan runtime saat menjadwalkan thread pada sistem multicore.

## Prasyarat

Kenali keadaan ready, running, dan blocked dari [[01. Foundations/Computer Science/06. Process and Thread/Process Fundamentals|Process Fundamentals]], serta konteks register dan pemetaan user/kernel dari [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]]. Catatan ini memakai **tugas** untuk unit yang sedang dijadwalkan, seperti thread pada OS modern atau proses satu thread dalam simulasi.

## 23. What Is CPU Scheduling?

**CPU scheduling** memilih tugas yang siap dijalankan pada CPU. Keputusan dapat dibutuhkan ketika tugas baru siap, tugas berjalan berhenti menunggu I/O, jatah giliran habis, atau tugas keluar. Jadwal yang baik bergantung pada tujuan: respons cepat untuk aplikasi interaktif atau penyelesaian pekerjaan dalam jumlah besar, misalnya. [1][2]

## 24. CPU Scheduler & Dispatcher

**Scheduler** menerapkan kebijakan pemilihan tugas. **Dispatcher** melaksanakan keputusan tersebut: jika tugas berubah, ia membantu memulihkan konteks yang dipilih dan menyerahkan kendali. **Dispatch latency** adalah waktu yang diperlukan untuk menghentikan eksekusi tugas lama dan mulai menjalankan tugas terpilih. Pemisahan ini menjelaskan peran, bukan keharusan adanya dua komponen terpisah dalam kode kernel. [2][3]

## 25. Scheduling Queues

**Ready queue**, sering disebut _run queue_, mencatat tugas yang layak dijalankan. **Wait queue** melacak tugas yang menunggu kejadian tertentu, misalnya data tersedia. Setelah dibangunkan, tugas dapat masuk ready queue; belum tentu langsung menjalankan instruksi. Kata _queue_ di sini tidak mewajibkan urutan FIFO, karena pemilihan dapat mempertimbangkan prioritas atau metrik lain. [2][3][6]

Diagram ini menunjukkan bahwa alur ketika tugas menunggu CPU berbeda dari alur ketika tugas menunggu kondisi lain. [2][3]

```mermaid
flowchart LR
  A["Ready queue"] --> S["Scheduler memilih tugas"]
  S --> D["Dispatcher menjalankan pilihan"]
  D --> R["Tugas berjalan"]
  R -->|diambil giliran CPU| A
  R -->|menunggu I/O atau kondisi| W["Wait queue"]
  W -->|kondisi terpenuhi| A
```

## 26. Context Switching

**Context switch** terjadi ketika CPU beralih dari satu alur eksekusi ke alur lain. OS menyimpan keadaan yang diperlukan dari tugas lama, seperti register dan stack pointer, lalu memulihkan konteks tugas berikutnya. Masuk kernel melalui system call atau interrupt tidak selalu berarti terjadi context switch: kernel bisa kembali ke thread yang sama. [2]

## 27. Process vs Thread Context Switching

Pergantian thread dalam satu proses tetap memerlukan perpindahan konteks eksekusi, tetapi kedua thread biasanya memakai ruang alamat yang sama. Pergantian ke thread di proses lain juga perlu memastikan CPU menggunakan pemetaan memori proses yang baru. Biaya aktual bergantung pada OS, arsitektur, dan keadaan cache serta translasi alamat; pergantian antarproses tidak berarti seluruh cache selalu dikosongkan. [2][6]

## 28. Preemptive vs Non-Preemptive Scheduling

Pada scheduling **preemptive**, OS dapat menghentikan sementara tugas yang masih siap berjalan dan memberi CPU kepada tugas lain, misalnya saat quantum habis. **Quantum** adalah jatah waktu untuk satu giliran. Pada scheduling **non-preemptive**, tugas biasanya mempertahankan CPU sampai selesai, memblokir diri, atau menyerahkan CPU secara sukarela. Preemption memberi kesempatan merespons tugas baru lebih cepat, dengan biaya pergantian tambahan. [1][2]

## 29. Scheduling Criteria (Waiting, Turnaround, Response Time)

- **Waiting time:** total waktu tugas siap tetapi belum mendapat CPU. Waktu blocked menunggu I/O tidak dihitung.
- **Turnaround time:** waktu selesai dikurangi waktu kedatangan.
- **Response time:** waktu pertama mendapat CPU dikurangi waktu kedatangan, dalam model scheduling ini. Tugas bisa mendapat respons awal cepat tetapi baru selesai jauh sesudahnya. [1][3]

## 30. First Come First Served (FCFS)

**First Come First Served (FCFS)** menjalankan tugas sesuai urutan masuk ke ready queue. Versi dasar bersifat non-preemptive. Tugas pendek dapat tertahan di belakang tugas panjang, gejala yang disebut **convoy effect**. [1][3]

## 31. Shortest Job First (SJF)

**Shortest Job First (SJF)** memilih tugas ready dengan CPU burst berikutnya yang paling pendek. **CPU burst** adalah interval kerja CPU sampai tugas selesai atau menunggu kejadian lain. Versi dasar SJF tidak mengambil kembali CPU setelah tugas mulai. Karena scheduler nyata belum tentu mengetahui burst berikutnya, ia perlu memperkirakannya bila ingin memakai kebijakan ini. [1][3]

## 32. Shortest Remaining Time First (SRTF)

**Shortest Remaining Time First (SRTF)** adalah varian preemptive. Jika tugas baru siap dengan burst lebih pendek daripada sisa burst tugas yang berjalan, scheduler dapat menggantinya. OSTEP menyebut gagasan yang sama **Shortest Time-to-Completion First (STCF)** dalam model tugasnya. Tugas panjang dapat tertunda bila tugas dengan sisa waktu lebih pendek terus hadir. [1][3]

## 33. Round Robin (RR)

**Round Robin (RR)** memberi setiap tugas ready giliran hingga satu quantum. Jika quantum habis dan tugas masih bisa berjalan, tugas masuk kembali ke antrean. Quantum pendek dapat mempercepat giliran pertama, tetapi memperbanyak pergantian konteks. Quantum yang sangat panjang membuat perilakunya mendekati FCFS. [1][3]

### Contoh Praktis: Bandingkan Jadwal untuk Tugas yang Sama

Tugas A, B, dan C tiba pada waktu `0`, `2`, dan `3`, dengan burst CPU `7`, `4`, dan `1`. Asumsikan satu core, tanpa I/O atau overhead. Untuk RR, quantum adalah `2`; tugas yang baru tiba tepat saat quantum habis masuk antrean sebelum tugas yang baru selesai memakai quantum. [1][3]

```text
FCFS:  0–7 A | 7–11 B | 11–12 C
SJF:   0–7 A | 7–8 C  | 8–12 B
SRTF:  0–2 A | 2–3 B  | 3–4 C | 4–7 B | 7–12 A
RR:    0–2 A | 2–4 B  | 4–6 A | 6–7 C | 7–9 B | 9–11 A | 11–12 A
```

Pada SJF, A tetap berjalan saat C tiba karena keputusan tidak preemptive. Pada SRTF, C mulai di waktu `3` dan selesai di `4`; response time-nya `0`, turnaround `1`, dan waiting time `0`. Untuk A, turnaround `12`, waiting time `12 − 7 = 5`, dan response time `0`. Pengurangan burst dari turnaround berlaku untuk contoh tanpa I/O ini.

## 34. Priority Scheduling

**Priority scheduling** memilih tugas berdasarkan tingkat prioritas sesuai kebijakan. Implementasi dapat bersifat preemptive atau non-preemptive. Tugas prioritas rendah bisa mengalami **starvation** jika tugas lebih tinggi selalu siap. **Aging** dapat menaikkan prioritas tugas yang lama menunggu. [3]

## 35. Multilevel Queue Scheduling

**Multilevel Queue (MLQ)** memisahkan tugas ke beberapa antrean, misalnya interaktif dan batch. Tiap antrean dapat memakai kebijakan berbeda, dan pembagian CPU antar-antrean perlu aturan sendiri, seperti prioritas tetap atau jatah waktu per kelas. Dalam model MLQ dasar, kelas tugas tetap setelah ditentukan. [3]

## 36. Multilevel Feedback Queue (MLFQ)

**Multilevel Feedback Queue (MLFQ)** mengizinkan tugas berpindah antrean berdasarkan perilakunya. Contoh kebijakan menurunkan tugas yang menghabiskan total jatah CPU pada tingkat tertentu dan menaikkan prioritas tugas secara berkala untuk mengurangi starvation. Feedback membantu melayani tugas interaktif tanpa harus mengetahui panjang burst di awal. [4]

## 37. Thread Scheduling

Pada pemetaan one-to-one, kernel menjadwalkan thread aplikasi sebagai entitas masing-masing. Pada runtime yang memetakan banyak alur user-level ke thread OS, ada dua keputusan: runtime memilih alur yang berjalan pada worker-nya, lalu kernel memilih kapan thread OS itu memakai CPU. Kebijakan produksi juga dapat berbeda dari algoritme latihan; misalnya `SCHED_RR` di Linux adalah kebijakan real-time dengan prioritas, bukan satu antrean RR global untuk semua thread. [3][5]

## 38. Multiprocessor Scheduling

Dengan banyak core, scheduler perlu memilih **tugas dan penempatannya**. Antrean global memudahkan pembagian pekerjaan, tetapi dapat menjadi titik perebutan. Antrean per CPU mengurangi perebutan bersama, tetapi memerlukan **load balancing** agar suatu CPU tidak kosong saat tugas menumpuk di CPU lain. Mempertahankan **CPU affinity**, yaitu kecenderungan atau pembatasan untuk tetap pada CPU tertentu, dapat membantu lokalitas cache; migrasi bisa memperbaiki pemerataan beban. [5][6]

## Inti Materi

- Scheduler memilih alur yang siap; dispatcher menjalankan keputusan dan context switch terjadi bila alurnya berubah.
- Waiting, turnaround, dan response time mengukur aspek berbeda dari jadwal.
- SRTF dapat mengambil CPU dari tugas yang sedang berjalan, sementara SJF dasar hanya memilih saat CPU tersedia.
- MLQ mengelompokkan tugas menurut kelas; MLFQ menyesuaikan kelas antrean berdasarkan feedback.
- Penjadwalan multicore menyeimbangkan pemerataan beban dan biaya migrasi.

## Latihan Mandiri

1. Tugas selesai menunggu disk. Kenapa masuk ready queue belum berarti langsung berjalan?
2. Apakah system call yang kembali ke thread pemanggil selalu melakukan context switch?
3. Pada contoh RR, kapan C mulai dan selesai, serta berapa response dan turnaround time-nya?
4. Mengapa C bisa berjalan segera pada SRTF tetapi harus menunggu A pada SJF?
5. Apa trade-off memindahkan tugas dari antrean CPU yang padat ke CPU kosong?

<details>
<summary>Kunci jawaban</summary>

1. Selesainya I/O membuat tugas layak berjalan, tetapi scheduler masih harus memilihnya.
2. Tidak. CPU bisa berpindah mode dan menjalankan kernel tanpa mengganti thread.
3. C mulai di `6` dan selesai di `7`. Karena tiba di `3`, response time-nya `3` dan turnaround `4` satuan waktu.
4. SRTF dapat mengambil alih CPU saat tugas baru memiliki burst lebih pendek daripada sisa pekerjaan yang berjalan. SJF menunggu A selesai.
5. Migrasi dapat mengurangi antrean dan memakai CPU yang kosong, tetapi data tugas mungkin belum hangat di cache CPU baru.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]] — interleaving dan eksekusi multicore.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — CPU affinity dan work stealing.
- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — pengelolaan proses dan scheduler dari sisi OS.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf).
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf).
3. University of Illinois Chicago, [Operating Systems: CPU Scheduling](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/6_CPU_Scheduling.html), untuk dispatcher, kriteria scheduling, algoritme, dan thread scheduling.
4. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Scheduling: The Multi-Level Feedback Queue](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf).
5. Linux man-pages, [`sched(7)`](https://man7.org/linux/man-pages/man7/sched.7.html), khususnya `SCHED_RR` dan CPU affinity.
6. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Multiprocessor Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf), untuk cache affinity dan antrean multiprosesor.

Daftar rujukan umum: [[References & Research Sources]].
