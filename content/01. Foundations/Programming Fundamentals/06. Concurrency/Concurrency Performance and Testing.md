---
title: Concurrency Performance & Testing
tags:
  - programming-fundamentals
  - concurrency
  - performance
  - testing
---

## Gambaran Umum

Menambah worker dapat menaikkan jumlah pekerjaan yang selesai per detik, tetapi juga menambah perebutan lock atau waktu antre. Materi ini memakai API Java untuk membahas pembagian pekerjaan, pengukuran performa, dan pengujian hasil ketika urutan eksekusi thread bisa berubah. [1][2][5]

## Tujuan Belajar

- Membedakan thread pool, executor, dan fork/join.
- Menjelaskan dampak contention dan granularitas lock.
- Membandingkan throughput, latency, dan scalability serta memilih alat pengujian yang sesuai.

## Prasyarat

Pahami thread dan event loop dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Execution Models|Concurrency Execution Models]], serta atomicity dan lock dari [[01. Foundations/Programming Fundamentals/06. Concurrency/Shared State and Synchronization|Shared State & Synchronization]].

## 39. Thread Pools & Executors

**Thread pool** memakai ulang sejumlah worker untuk menjalankan task. **Executor** memisahkan pengajuan task dari kebijakan eksekusinya; `ExecutorService.submit()` di Java dapat mengembalikan `Future` untuk menunggu hasil atau mengamati kegagalan. Pada `ThreadPoolExecutor`, jumlah worker, kapasitas antrean, dan kebijakan penolakan bersama-sama menentukan perilaku saat beban melampaui kapasitas. Antrean tanpa batas tetap bisa menambah latensi dan pemakaian memori walaupun jumlah worker dibatasi. [1]

Diagram menunjukkan executor dengan antrean terbatas. Jika antrean penuh dan executor tidak bisa menambah worker, kebijakan penolakan menentukan apa yang terjadi pada task baru. [1]

```mermaid
flowchart LR
  A["Pemanggil mengajukan task"] --> E["Executor"]
  E --> Q["Antrean terbatas"]
  Q --> W1["Worker 1"]
  Q --> W2["Worker 2"]
  E -->|pool dan antrean penuh| R["Terapkan kebijakan penolakan"]
  W1 --> F["Future: hasil atau error"]
  W2 --> F
```

## 40. Fork/Join & Work Stealing

**Fork/join** membagi pekerjaan menjadi beberapa subtask (**fork**), lalu menunggu atau menggabungkan hasilnya (**join**). Contohnya, penjumlahan array dapat membagi rentang menjadi dua sampai tiap bagian cukup kecil untuk diproses langsung. `ForkJoinPool` Java memakai **work stealing**: worker yang kehabisan kerja dapat mengambil task dari worker lain. Ambang pemecahan penting karena subtask yang terlalu kecil menambah biaya penjadwalan. Fork di sini berarti menjadwalkan subtask, bukan membuat proses OS. [2]

## 41. Contention & Lock Granularity

**Contention** terjadi ketika banyak thread berebut resource yang sama. Lock **coarse-grained** melindungi area besar, misalnya seluruh map. Ini menyederhanakan aturan penguncian, tetapi operasi pada key berbeda bisa ikut tertahan. Lock **fine-grained** melindungi bagian lebih kecil dan memungkinkan akses independen, tetapi operasi yang melintasi beberapa bagian perlu aturan tambahan, termasuk urutan pengambilan lock. Ukur waktu tunggu dan pahami invariant sebelum memecah lock. [3]

## 42. Throughput, Latency & Scalability

- **Throughput:** jumlah pekerjaan yang selesai per satuan waktu.
- **Latency:** durasi satu pekerjaan, misalnya dari diajukan hingga hasil tersedia, termasuk waktu antre.
- **Scalability:** bagaimana kapasitas atau waktu berubah ketika jumlah resource atau beban bertambah. Bandingkan pada kondisi yang dinyatakan, seperti beban yang sama dan jumlah worker berbeda. [5][6]

Misalnya, menyelesaikan `800` task dalam `10 detik` berarti throughput `80 task/detik`. Dengan lebih banyak worker, throughput dapat naik ke `100 task/detik`, sementara **p95 latency** (batas waktu yang mencakup sekitar 95% pengamatan) naik dari `40 ms` menjadi `90 ms`, misalnya karena antrean pada dependency bersama. Kenaikan throughput belum berarti setiap pengguna mendapat hasil lebih cepat. [5]

## 43. Concurrent Collections & Atomic Variables

**Concurrent collection** menyediakan operasi yang dirancang untuk akses bersamaan. Di Java, `ConcurrentHashMap.merge()` dapat memperbarui satu key secara atomik, tetapi pembaruan dua key terpisah tidak otomatis menjadi satu transaksi. **Atomic variable** seperti `AtomicInteger` mendukung operasi gabungan pada satu nilai. `LongAdder` dapat mengurangi contention pada penghitung statistik yang sering ditambah, tetapi `sum()` saat pembaruan concurrent bukan snapshot atomik. Pilih struktur berdasarkan jaminan yang dibutuhkan pembaca. [4]

## 44. Testing & Debugging Concurrent Programs

Uji invariant dan batas waktu penyelesaian, bukan urutan yang kebetulan terlihat di log. Gunakan latch atau mekanisme koordinasi untuk mengatur titik tertentu; jangan memakai `sleep()` untuk menebak kapan thread mencapai titik itu. Uji juga jalur gagal dan shutdown. Satu test yang lulus tidak membuktikan semua interleaving aman. [3][7][8]

- **Stress test** mengulang skenario untuk mencari hasil yang dilarang; JCStress menguji perilaku concurrency dan model memori JVM.
- **Benchmark** mengukur performa; JMH membantu menjalankan benchmark JVM dengan metodologi yang lebih terkontrol.
- **Thread dump** membantu mendiagnosis program yang macet, misalnya lewat `jcmd <pid> Thread.print` untuk melihat stack dan informasi lock thread Java. [6][7][9]

### Contoh Praktis: Uji Penghitung Bersama

Empat task masing-masing menambahkan `1.000` ke penghitung yang sama. Latch menahan pekerjaan sampai pemanggil membuka gerbang; latch tidak menjamin semua worker benar-benar berjalan serentak. `Future.get()` memastikan semua task selesai sebelum nilai akhir diperiksa dan meneruskan kegagalan dari worker. [1][4][8]

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

class UjiPenghitung {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(4);
        CountDownLatch mulai = new CountDownLatch(1);
        AtomicInteger total = new AtomicInteger();
        List<Future<Void>> pekerjaan = new ArrayList<>();

        try {
            for (int i = 0; i < 4; i++) {
                pekerjaan.add(pool.submit(() -> {
                    mulai.await();
                    for (int n = 0; n < 1000; n++) {
                        total.incrementAndGet();
                    }
                    return null;
                }));
            }
            mulai.countDown();

            for (Future<Void> task : pekerjaan) {
                task.get(5, TimeUnit.SECONDS);
            }
            if (total.get() != 4000) {
                throw new AssertionError("Total tidak sesuai: " + total.get());
            }
        } finally {
            pool.shutdownNow();
        }
    }
}
```

Batas lima detik berlaku per pemanggilan `get()`, bukan untuk seluruh program. Contoh memakai empat task dengan jumlah tetap untuk menguji hasil; konfigurasi ini bukan benchmark atau rekomendasi ukuran pool untuk layanan produksi.

## Inti Materi

- Executor mengatur penjadwalan task; work stealing membantu membagi subtask antarpeserta.
- Lock yang lebih kecil dapat mengurangi contention, tetapi invariant tetap harus terlindungi.
- Ukur throughput dan tail latency bersama; gunakan test kebenaran dan benchmark untuk tujuan berbeda.

## Latihan Mandiri

1. Mengapa pool tetap dengan antrean tak terbatas dapat memiliki latency tinggi?
2. Jika throughput naik tetapi p95 latency memburuk setelah menambah worker, apa yang perlu diperiksa?
3. Mengapa contoh memeriksa `total` setelah semua `Future.get()` selesai?
4. Mengapa dua operasi atomik pada key berbeda tidak cukup untuk menjaga invariant gabungan?

<details>
<summary>Kunci jawaban</summary>

1. Saat task tiba lebih cepat daripada worker menyelesaikannya, backlog bertambah dan task menunggu lebih lama.
2. Periksa waktu antre, contention, dan kapasitas dependency bersama sebelum menyimpulkan bahwa penambahan worker membantu.
3. Sebelum semua task selesai, penghitung masih dapat bertambah. `get()` juga memberi tahu pemanggil jika task gagal.
4. Thread lain masih dapat membaca atau mengubah state di antara kedua operasi. Perlu mekanisme yang menjaga perubahan gabungan.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/06. Concurrency/index|Concurrency]]
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Communication and Coordination|Communication & Coordination]] — latch, join, dan happens-before.
- [[01. Foundations/Programming Fundamentals/06. Concurrency/Concurrency Correctness and Liveness|Concurrency Correctness & Liveness]] — progres dan pembatalan.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — work stealing, false sharing, dan deteksi data race.

## Referensi

1. Oracle, Java SE 21 API, [`ThreadPoolExecutor`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) dan [`ExecutorService`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html).
2. Oracle, Java SE 21 API, [`ForkJoinPool`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ForkJoinPool.html).
3. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_, [Lock-Based Concurrent Data Structures](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks-usage.pdf) dan [Common Concurrency Problems](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf).
4. Oracle, Java SE 21 API, [`ConcurrentHashMap`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html), [`AtomicInteger`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html), dan [`LongAdder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html).
5. Google, _Site Reliability Engineering_, [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/), bagian latency, traffic, dan distribusi pengamatan.
6. OpenJDK, [Java Microbenchmark Harness (JMH)](https://openjdk.org/projects/code-tools/jmh/).
7. OpenJDK, [Java Concurrency Stress tests (JCStress)](https://openjdk.org/projects/code-tools/jcstress/).
8. Oracle, Java SE 21 API, [`CountDownLatch`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html) dan [`Future`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html).
9. Oracle, Java SE 21, [`jcmd`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html), bagian `Thread.print`.
