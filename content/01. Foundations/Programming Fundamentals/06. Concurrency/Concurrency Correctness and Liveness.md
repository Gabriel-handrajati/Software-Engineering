---
title: Concurrency Correctness & Liveness
tags:
  - programming-fundamentals
  - concurrency
  - liveness
---

## Gambaran Umum

Program concurrent bisa gagal walaupun data tidak rusak: dua thread saling menunggu, satu tugas tidak pernah mendapat giliran, atau semua peserta terus mencoba tanpa hasil. Untuk menilai kebenaran, periksa aturan yang harus selalu berlaku sekaligus kemajuan yang harus terjadi. [1][2][3]

## Tujuan Belajar

- Membedakan deadlock, starvation, dan livelock dari gejala progresnya.
- Menjelaskan pembatalan kooperatif dan pembersihan resource.
- Merumuskan safety, liveness, dan termination pada contoh sederhana.

## Prasyarat

Pahami lock dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Shared State and Synchronization|Shared State & Synchronization]] serta dependensi antartugas dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Communication and Coordination|Communication & Coordination]].

## 34. Deadlock

**Deadlock** terjadi ketika peserta dalam suatu kelompok tidak bisa maju karena saling menunggu. Misalnya, A memegang lock pertama dan menunggu lock kedua; B memegang lock kedua dan menunggu lock pertama. Untuk siklus pengambilan lock seperti ini, tetapkan urutan global dan ikuti di semua jalur yang mengambil keduanya. Cara itu tidak otomatis menghapus jenis penantian lain. [1]

## 35. Starvation

**Starvation** terjadi bila satu tugas tertahan tanpa batas sementara tugas lain terus maju. Misalnya, penulis tidak pernah masuk karena pembaca baru selalu diizinkan mendahuluinya. Kebijakan yang memberi giliran pada penunggu dapat membantu, tetapi jaminannya bergantung pada mekanisme lock dan scheduler. Satu penantian yang lama saja belum membuktikan starvation. [2]

## 36. Livelock

Pada **livelock**, peserta aktif mengubah keadaan, tetapi tidak menyelesaikan pekerjaan. Misalnya, dua worker sama-sama melepas resource untuk memberi jalan, lalu langsung mencoba lagi secara serempak. Strategi yang memutus pola serempak, seperti prioritas yang berbeda atau backoff acak, dapat membantu bergantung pada kasusnya. [2]

## 37. Cancellation & Interruption

**Cancellation** meminta pekerjaan dihentikan; permintaan tidak otomatis membatalkan efek yang sudah terjadi. Java `interrupt()` adalah sinyal kooperatif: beberapa operasi blocking dapat melaporkan `InterruptedException`, sementara komputasi lain perlu memeriksa status interupsi. Pada `asyncio`, `Task.cancel()` meminta pengiriman `CancelledError`; task dapat membersihkan resource di `finally`, lalu membiarkan exception merambat. Pemanggil dapat menunggu task agar mengetahui kapan pembatalan selesai. [4][5]

Diagram membedakan permintaan pembatalan dari konfirmasi bahwa pembersihan selesai.

```mermaid
sequenceDiagram
  participant C as Pemanggil
  participant T as Task
  C->>T: Minta pembatalan
  Note over T: Terima CancelledError saat eksekusi dilanjutkan
  C->>T: Tunggu task
  Note over T: Jalankan pembersihan di finally
  T-->>C: Laporkan pembatalan
```

### Contoh Praktis: Tunggu Pembersihan Task

```python
import asyncio


async def worker(siap, log):
    try:
        siap.set()
        await asyncio.sleep(60)
    finally:
        log.append("dibersihkan")


async def main():
    siap = asyncio.Event()
    log = []
    tugas = asyncio.create_task(worker(siap, log))
    await siap.wait()
    tugas.cancel()
    try:
        await tugas
    except asyncio.CancelledError:
        pass
    return log


hasil = asyncio.run(main())
```

Hasilnya `["dibersihkan"]`. Event memastikan worker sudah masuk ke bagian yang dilindungi `try` sebelum pemanggil membatalkannya. `sleep` menyimulasikan penantian dan tidak digunakan untuk menebak kapan worker siap. Di sini exception ditangani oleh pemanggil setelah worker menjalankan `finally`. [4]

## 38. Safety, Liveness & Termination

**Safety** menyatakan bahwa sesuatu yang salah tidak pernah terjadi, misalnya satu kursi tidak diberikan ke dua pemesan. **Liveness** menyatakan bahwa kemajuan tertentu akhirnya terjadi, misalnya setiap permintaan yang diterima akhirnya mendapat hasil dengan asumsi penjadwalan dan dependency yang dinyatakan. **Termination** adalah bentuk progres yang meminta satu komputasi berhingga akhirnya selesai. Layanan yang sengaja terus hidup tidak perlu berhenti untuk memenuhi liveness setiap permintaan. [3]

## Inti Materi

- Deadlock menahan kelompok yang saling menunggu; starvation menahan sebagian peserta; livelock membuat peserta tetap aktif tanpa hasil.
- Pembatalan adalah protokol: minta berhenti, bersihkan resource, lalu amati penyelesaian.
- Safety membatasi hasil yang salah; liveness menyatakan kemajuan yang diharapkan.

## Latihan Mandiri

1. Semua worker terus melepas lalu mencoba mengambil resource, tetapi tak ada yang menyelesaikan tugas. Gejala apa ini?
2. Mengapa menunggu `tugas` setelah `cancel()` lebih informatif daripada berhenti begitu permintaan dikirim?
3. “Stok tidak pernah negatif” dan “pesanan yang diterima akhirnya mendapat status akhir” termasuk kategori apa?

<details>
<summary>Kunci jawaban</summary>

1. Livelock, karena worker masih aktif tetapi tidak maju menuju hasil.
2. Pemanggil bisa mengamati hasil akhir task, termasuk pembatalan setelah task berkesempatan membersihkan resource.
3. Yang pertama safety. Yang kedua liveness.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Execution Models|Concurrency Execution Models]]
- [[01. Foundations/Computer Science/06. Process and Thread/Deadlocks and Liveness|Deadlocks & Liveness]] — syarat deadlock, deteksi, dan pemulihan.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Common Concurrency Problems](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf).
2. Oracle, _The Java Tutorials_, [Starvation and Livelock](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html).
3. Bowen Alpern dan Fred B. Schneider, [Defining Liveness](https://www.cs.cornell.edu/fbs/publications/DefLiveness.pdf), _Information Processing Letters_, 21(4), 1985.
4. Python Software Foundation, [Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html#task-cancellation) dan [Synchronization Primitives](https://docs.python.org/3/library/asyncio-sync.html), Python 3.
5. Oracle, Java SE 21 API, [`Thread`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html), bagian `interrupt()`.
