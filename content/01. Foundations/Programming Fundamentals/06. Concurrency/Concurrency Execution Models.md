---
title: Concurrency Execution Models
tags:
  - programming-fundamentals
  - concurrency
  - asyncio
---

## Gambaran Umum

Menjalankan beberapa pekerjaan sekaligus dapat berarti membuat thread, menjalankan beberapa proses, atau mengatur banyak coroutine pada satu event loop. Pilihan yang tepat bergantung pada apa yang menahan pekerjaan: menunggu I/O, membutuhkan CPU, atau menunggu hasil pekerjaan lain. [1][2][3]

## Tujuan Belajar

- Memilih thread, proses, atau event loop untuk suatu beban.
- Membedakan synchronous/asynchronous dari blocking/non-blocking.
- Menelusuri `async`/`await` dan menjelaskan peran future serta promise.

## Prasyarat

Pahami proses, thread, dan scheduling dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Fundamentals|Concurrency Fundamentals]].

## 8. Multithreading

**Multithreading** menjalankan beberapa thread dalam satu proses. Thread berbagi ruang alamat, sehingga mudah meneruskan reference, tetapi akses state bersama tetap perlu koordinasi. Pada build CPython yang memakai **Global Interpreter Lock (GIL)**, hanya satu thread dalam satu interpreter yang menjalankan bytecode Python pada suatu saat. Thread tetap berguna untuk menumpangtindihkan I/O. Build free-threaded dan operasi native yang melepas GIL memiliki aturan berbeda. [1]

## 9. Multiprocessing

**Multiprocessing** membagi pekerjaan ke beberapa proses. Proses bisa memakai core berbeda dan, pada CPython, proses terpisah tidak berebut GIL interpreter yang sama. Model ini cocok dipertimbangkan untuk komputasi Python yang berat dan dapat dibagi. Biayanya meliputi pembuatan proses, pertukaran data, dan penyalinan atau serialisasi nilai jika diperlukan. [2][7]

| Model      | Contoh penggunaan                               | Biaya yang perlu diperhatikan                                         |
| ---------- | ----------------------------------------------- | --------------------------------------------------------------------- |
| Thread     | Beberapa I/O dengan pustaka blocking.           | Koordinasi state bersama dan penggunaan worker.                       |
| Proses     | Komputasi Python independen pada beberapa core. | Startup, memori, dan pertukaran data antarproses.                     |
| Event loop | Banyak penantian I/O dengan API async.          | Satu langkah CPU panjang dapat menahan task lain pada loop yang sama. |

## 10. Synchronous vs Asynchronous Programming

Pemanggilan **synchronous** memberikan hasil atau error dalam alur pemanggilan yang sama sebelum pemanggil melanjutkan. Antarmuka **asynchronous** dapat mengembalikan handle atau awaitable sebelum pekerjaan selesai; hasilnya diterima kemudian, misalnya melalui callback atau `await`. Asynchronous tidak menjanjikan eksekusi paralel. [3][4]

## 11. Blocking vs Non-blocking Operations

Operasi **blocking** dapat menahan thread pemanggil sampai dapat melanjutkan. Operasi **non-blocking** tidak menahan thread untuk menunggu kesiapan; misalnya, percobaan membaca socket non-blocking dapat langsung melaporkan bahwa data belum tersedia. Jadi percobaan baca itu dapat bersifat synchronous sekaligus non-blocking. Sebaliknya, memanggil I/O blocking di dalam `async def` tetap dapat menahan thread event loop. [3][5]

## 12. Cooperative vs Preemptive Scheduling

Pada **cooperative scheduling**, alur lain mendapat giliran saat pekerjaan saat ini menyerahkan kendali atau selesai. Task `asyncio` bisa menyerahkan kendali saat menunggu awaitable yang belum siap; `await` pada hasil yang sudah siap belum tentu menangguhkan task. Pada **preemptive scheduling**, OS dapat mengambil CPU dari thread yang masih bisa berjalan, misalnya ketika jatah waktu berakhir. Keduanya dapat berlaku sekaligus: task bekerja secara kooperatif di dalam thread yang dijadwalkan OS. [3][6]

## 13. Event Loop & Event-Driven Execution

**Event loop** menjalankan callback dan task yang siap, serta menangani kejadian seperti timer atau kesiapan I/O. **Event-driven execution** merespons kejadian tersebut ketika terjadi. Diagram menunjukkan task A memberi kesempatan kepada B saat menunggu hasil, lalu siap dijadwalkan kembali ketika hasil tersedia. [3][4]

```mermaid
sequenceDiagram
  participant A as Task A
  participant L as Event loop
  participant B as Task B
  A->>L: Menunggu hasil yang belum siap
  L->>B: Jalankan B yang siap
  B-->>L: B selesai atau memberi giliran
  Note over L: Hasil untuk A tersedia
  L->>A: Lanjutkan A dengan hasil
```

## 14. Async/Await

Di Python, memanggil fungsi `async def` biasa menghasilkan **coroutine object**; body tidak otomatis mulai saat objek dibuat. Program dapat menunggunya dengan `await` atau menjadwalkannya melalui `asyncio.create_task()`. Menulis `await tugas_a()` lalu `await tugas_b()` membuat dua pemanggilan itu berurutan, kecuali ada pekerjaan lain yang sudah dijadwalkan terpisah. [3]

### Contoh Praktis: Jalankan Dua Penantian Bersama

```python
import asyncio


async def ambil(nama, jeda):
    await asyncio.sleep(jeda)  # Simulasi menunggu I/O tanpa menahan event loop.
    return nama


async def main():
    return await asyncio.gather(ambil("A", 0.02), ambil("B", 0.01))


hasil = asyncio.run(main())
```

Kedua coroutine dijadwalkan untuk berjalan concurrent. `hasil` adalah `["A", "B"]` karena `gather()` mengurutkan hasil sesuai argumen, bukan sesuai urutan selesai. Contoh ini menunjukkan penantian yang bertumpang tindih, bukan dua pekerjaan CPU yang berjalan paralel. [3]

## 15. Futures & Promises

**Future** mewakili hasil yang mungkin belum tersedia. Pada Python, `asyncio.Future` bisa ditunggu tanpa memblokir event loop; ketika selesai, ia dapat membawa nilai atau exception, dan juga bisa dibatalkan. `concurrent.futures.Future` adalah tipe lain: pemanggilan `result()` dapat memblokir thread jika hasil belum ada. Periksa API yang digunakan sebelum menunggu. [7][8]

**Promise** pada JavaScript juga merepresentasikan hasil asynchronous. Promise bisa pending, fulfilled, atau rejected. Pemanggil mengamati penyelesaian melalui `.then()`, `.catch()`, atau `await`. Nama future dan promise tidak dibagi dengan cara yang sama di semua bahasa. [9]

## Inti Materi

- Thread berbagi memori; proses memberi ruang alamat terpisah; event loop mengatur pekerjaan yang sering menunggu.
- Asynchronous mengatur cara menerima hasil, sedangkan blocking membahas apakah thread tertahan.
- Coroutine perlu dijalankan atau dijadwalkan; `await` bukan perintah untuk selalu berpindah task.

## Latihan Mandiri

1. Mengapa beberapa proses layak dipertimbangkan untuk komputasi Python murni pada banyak core?
2. Apa yang terjadi bila callback event loop menjalankan komputasi panjang tanpa jeda?
3. Mengapa baca socket non-blocking masih bisa disebut synchronous?
4. Mengapa hasil `gather()` tetap `["A", "B"]` jika B selesai lebih dulu?

<details>
<summary>Kunci jawaban</summary>

1. Proses terpisah dapat menjalankan interpreter pada core berbeda tanpa berbagi GIL interpreter yang sama.
2. Callback atau task lain pada thread loop yang sama tertunda sampai pekerjaan itu memberi kendali kembali.
3. Pemanggilan langsung memberi data atau laporan bahwa data belum siap; hasil percobaan itu tidak dikirim sebagai penyelesaian terpisah.
4. `gather()` mengumpulkan hasil menurut urutan argumen, bukan urutan selesai.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Fundamentals|Concurrency Fundamentals]]
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]]
- [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]]

## Referensi

1. Python Software Foundation, [`threading`](https://docs.python.org/3/library/threading.html), bagian GIL and performance considerations.
2. Python Software Foundation, [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html), Python 3.
3. Python Software Foundation, [Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html), terutama task, `sleep()`, dan `gather()`.
4. Python Software Foundation, [Event Loop](https://docs.python.org/3/library/asyncio-eventloop.html), Python 3.
5. Python Software Foundation, [`socket`](https://docs.python.org/3/library/socket.html), bagian Notes on socket timeouts.
6. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf).
7. Python Software Foundation, [`concurrent.futures`](https://docs.python.org/3/library/concurrent.futures.html), terutama ProcessPoolExecutor dan Future.
8. Python Software Foundation, [`asyncio` Futures](https://docs.python.org/3/library/asyncio-future.html).
9. MDN Web Docs, [JavaScript `Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).
