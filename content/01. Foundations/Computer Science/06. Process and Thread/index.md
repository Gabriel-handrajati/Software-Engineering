---
title: Processes & Threads
---

Bab ini membahas bagaimana proses dan thread menjalankan pekerjaan secara bersamaan, berbagi data, dan memanfaatkan banyak core.

## Materi

- [[01. Foundations/Computer Science/06. Process and Thread/Process Fundamentals|Process Fundamentals]] — identitas dan keadaan proses, PCB, serta siklus `fork`, `exec`, dan `wait`.
- [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]] — konteks thread, model user/kernel, lifecycle, joining, thread pool, dan thread-local storage.
- [[01. Foundations/Computer Science/06. Process and Thread/Process Scheduling and Context Switching|Process Scheduling & Context Switching]] — pemilihan tugas, pergantian konteks, algoritme scheduling, dan penjadwalan multicore.
- [[01. Foundations/Computer Science/06. Process and Thread/Concurrency and Parallelism|Concurrency & Parallelism]] — multitasking, multicore, interleaving, thread safety, dan data race.
- [[01. Foundations/Computer Science/06. Process and Thread/Synchronization and Coordination|Synchronization & Coordination]] — penguncian, semafor, condition variable, operasi atomik, dan masalah sinkronisasi klasik.
- [[01. Foundations/Computer Science/06. Process and Thread/Deadlocks and Liveness|Deadlocks & Liveness]] — siklus tunggu, Banker’s Algorithm, deteksi, pemulihan, starvation, livelock, dan fairness.
- [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]] — shared memory, message passing, pipe, queue, signal, dan socket lokal.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — jaminan progres, model memori, cache multicore, penjadwalan kerja, RCU, dan deteksi data race.

## Bekal Dasar

- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — proses, thread, scheduling, dan sinkronisasi dasar.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — ruang alamat, alokasi, dan isolasi memori.
