---
title: Hardware Memory & Cache
tags:
  - computer-science
  - memory
  - cache
  - hardware
---

## Gambaran Umum

RAM utama dapat menampung banyak data, tetapi CPU jauh lebih sering membutuhkan sebagian kecil darinya. Cache menyimpan blok yang mungkin segera dipakai agar akses tidak selalu menunggu RAM utama. Materi ini membahas teknologi memori yang mendukung hierarki itu dan cara mengukur manfaatnya lewat hit rate, latency, dan bandwidth. [1][2]

## Tujuan Belajar

- Membedakan RAM dan ROM serta peran DRAM dan SRAM.
- Menelusuri pencarian data melalui cache L1, L2, L3, dan RAM utama.
- Mengenali batas cache line dan menjelaskan hit serta miss.
- Menghitung rata-rata latency akses dan bandwidth teoretis dari asumsi yang diberikan.

## Prasyarat

Pahami alamat, hierarki, dan locality dari [[01. Foundations/Computer Science/03. Memory/Memory Fundamentals|Memory Fundamentals]].

## 9. RAM vs ROM

**RAM** (_Random Access Memory_) memungkinkan akses ke lokasi yang beralamat tanpa harus membaca semua lokasi sebelumnya. Dalam pemakaian sehari-hari, RAM utama merujuk pada memori kerja yang bisa dibaca dan ditulis serta biasanya **volatile**: isinya hilang tanpa daya. [1]

**ROM** (_Read-Only Memory_) menyimpan isi yang dimaksudkan untuk dibaca dan tidak berubah selama operasi biasa. ROM tradisional bersifat nonvolatile. Firmware modern juga dapat disimpan dalam flash, yang tetap mempertahankan isi tanpa daya dan dapat ditulis ulang melalui mekanisme yang sesuai. Jadi, firmware yang persisten tidak harus berada pada ROM yang benar-benar hanya-baca. [3]

## 10. DRAM vs SRAM

| Aspek              | DRAM                                                      | SRAM                                                                                                |
| ------------------ | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Cara menyimpan bit | Muatan listrik dalam sel perlu disegarkan secara berkala. | Rangkaian bistabil mempertahankan keadaan selama mendapat daya, tanpa refresh berkala seperti DRAM. |
| Trade-off umum     | Sel lebih ringkas, cocok untuk kapasitas besar.           | Umumnya lebih cepat, tetapi sel memerlukan area lebih besar.                                        |
| Pemakaian lazim    | Main memory.                                              | Cache CPU.                                                                                          |

**Dynamic RAM (DRAM)** dan **Static RAM (SRAM)** biasanya sama-sama volatile. Kata _static_ pada SRAM berarti tidak memerlukan refresh berkala, bukan berarti isinya bertahan tanpa daya. [1][2]

## 11. What Is Cache Memory?

**Cache memory** adalah penyimpanan kecil dan cepat untuk sebagian data atau instruksi dari lapisan di bawahnya. Cache CPU memanfaatkan **temporal locality**, yaitu kemungkinan alamat yang sama segera dipakai ulang, dan **spatial locality**, yaitu kemungkinan alamat dekat segera diakses. Controller cache menentukan apakah blok yang diminta sudah ada atau perlu diambil. [1][2]

## 12. Cache Levels (L1, L2, L3)

- **L1** paling dekat dengan core dan lazimnya kecil. Banyak desain memisahkan cache instruksi (**L1I**) dan cache data (**L1D**).
- **L2** biasanya lebih besar dengan latensi akses lebih tinggi daripada L1. Pengaturannya bergantung pada prosesor.
- **L3** sering menjadi cache tingkat terakhir pada CPU yang memilikinya. Ia dapat dibagi oleh sejumlah core; tidak semua CPU memiliki L3 dan tidak semua desain membaginya dengan cara yang sama. [1][2][4]

Diagram menyederhanakan satu pembacaan data yang mencari blok dari L1 ke tingkat berikutnya saat terjadi miss. Implementasi nyata dapat mengatur lookup dan pengisian cache secara berbeda. [1][2]

```mermaid
flowchart LR
  C["Core meminta data"] --> L1["Periksa L1D"]
  L1 -->|miss| L2["Periksa L2"]
  L2 -->|miss| L3["Periksa L3 jika ada"]
  L3 -->|tidak ditemukan| M["Ambil dari RAM"]
  L1 -->|hit| R["Kembalikan data"]
  L2 -->|hit| R
  L3 -->|hit| R
  M --> R
```

## 13. Cache Line & Cache Block

**Cache block** adalah bagian data berurutan yang dipindahkan sebagai unit antara memori dan cache. Istilah **cache line** lazim dipakai untuk unit penyimpanan cache yang memuat satu blok, atau untuk blok itu sendiri. Cache juga menyimpan metadata seperti **tag** untuk mengenali blok dan **valid bit** untuk menandai bahwa entri memuat blok yang sah. [1][2]

Sebagai contoh, pada cache dengan ukuran blok `64 byte`, alamat `0x1000` hingga `0x103F` berada pada satu blok, sedangkan `0x1040` berada pada blok berikutnya. Mengakses `0x1000` dapat membawa byte-byte lain dalam blok tersebut ke cache, sehingga akses berikutnya ke `0x1020` dapat memanfaatkannya. Ukuran `64 byte` adalah asumsi contoh. [1][2]

## 14. Cache Hit & Cache Miss

**Cache hit** terjadi jika blok yang diperlukan tersedia dan valid pada tingkat yang diperiksa. **Cache miss** terjadi jika blok belum tersedia pada tingkat itu. Miss di L1 dapat tetap menjadi hit di L2; miss tidak selalu berarti harus mengakses RAM. Blok dapat belum pernah dimuat, sudah diganti untuk memberi ruang, atau tersingkir karena berebut tempat yang sama dengan blok lain. [1][2]

**Hit rate** adalah proporsi akses yang hit pada tingkat yang sedang diukur. Jika dari `100` akses ada `95` hit, hit rate adalah `95%` dan miss rate `5%` pada tingkat itu. [1][2]

## 15. Memory Latency

**Memory latency** adalah waktu tunda dari permintaan akses sampai data dapat digunakan dalam konteks pengukuran tertentu. Waktu yang diamati dapat dipengaruhi tingkat cache yang melayani akses, antrean permintaan, dan lokasi data. Pada rangkaian pembacaan yang saling bergantung, permintaan berikutnya mungkin belum dapat dimulai sebelum hasil sebelumnya tersedia. [1][2]

### Contoh Praktis: Hitung Average Memory Access Time

Dalam model satu cache, anggap pemeriksaan cache memerlukan `1 ns`, miss rate `5%`, dan setiap miss menambah waktu `40 ns` setelah pemeriksaan cache. **Average Memory Access Time (AMAT)** pada model ini adalah `hit time + miss rate × miss penalty`, yaitu `1 + 0,05 × 40 = 3 ns`. Angka ini adalah rata-rata; satu akses yang miss tetap memerlukan `41 ns` dalam model tersebut. [2]

## 16. Memory Bandwidth

**Memory bandwidth** menyatakan berapa banyak data yang dapat ditransfer per satuan waktu, misalnya dalam `GB/s`. Bandwidth berbeda dari latency. Latency menjelaskan lamanya menunggu satu permintaan; bandwidth menjelaskan jumlah data yang dapat dikirim terus-menerus ketika cukup banyak pekerjaan tersedia. [1][2]

Untuk contoh teoretis, antarmuka dengan `3.200 MT/s` (_million transfers per second_) dan jalur data `64 bit` mentransfer `8 byte` setiap transfer. Batas lajunya `3,2 × 10⁹ × 8 = 25,6 GB/s` dalam satuan desimal. Laju aplikasi dapat lebih rendah karena pola akses, overhead, atau perebutan bandwidth. Angka itu tidak memberi tahu waktu tunggu satu load. [1][2][5]

## Inti Materi

- DRAM lazim dipakai untuk RAM utama dan SRAM untuk cache; keduanya biasanya memerlukan daya agar isi bertahan.
- Cache bekerja pada blok. Hit atau miss selalu dapat dinyatakan terhadap tingkat cache tertentu.
- Latency dan bandwidth mengukur waktu akses dan laju transfer, yang dapat berubah secara berbeda.
- AMAT memperlihatkan mengapa penurunan miss rate bisa memperbaiki waktu rata-rata walau latensi akses yang miss tetap sama.

## Latihan Mandiri

1. Mengapa kata _static_ pada SRAM tidak berarti datanya bertahan tanpa daya?
2. Pada contoh blok `64 byte`, apakah `0x103C` dan `0x1040` berada dalam blok yang sama?
3. Data tidak ada di L1 tetapi masih valid di L2. Bagaimana menyebut hasil akses pada kedua tingkat?
4. Pada contoh AMAT, berapa rata-rata waktu akses jika miss rate turun menjadi `2,5%` dan asumsi lain tetap?
5. Mengapa bandwidth yang tinggi belum tentu mempercepat program yang akses berikutnya bergantung pada hasil satu load sebelumnya?

<details>
<summary>Kunci jawaban</summary>

1. SRAM mempertahankan bit tanpa refresh berkala selama mendapat daya. Sel biasa tetap kehilangan isi ketika daya hilang.
2. Tidak. `0x103C` berada dalam blok `0x1000`–`0x103F`; `0x1040` memulai blok berikutnya.
3. L1 miss dan L2 hit.
4. `1 + 0,025 × 40 = 2 ns`.
5. Program yang bergantung pada hasil load berturut-turut masih dibatasi waktu tunggu per akses, bukan hanya kemampuan mentransfer banyak byte bersamaan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Memory Fundamentals|Memory Fundamentals]] — hierarki dan pola locality.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — cache coherence dan false sharing.

## Referensi

1. Carnegie Mellon University, 15-213, [_The Memory Hierarchy_](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/11-memory-hierarchy.pdf) dan [_Cache Memories_](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/12-cache-memories.pdf) (2015), untuk SRAM, DRAM, cache line, dan pengukuran cache.
2. MIT OpenCourseWare, 6.004 _Computation Structures_, [Caches and the Memory Hierarchy](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) (2017); [Computation Structures: Caches](https://computationstructures.org/lectures/caches/caches.html), untuk tingkat cache dan AMAT.
3. NIST CSRC Glossary, [Read-Only Memory](https://csrc.nist.gov/glossary/term/read_only_memory); IBM, [What is flash memory?](https://www.ibm.com/think/topics/flash-memory), untuk sifat nonvolatile dan kemampuan tulis ulang flash.
4. AMD, [Ryzen 9 9950X specifications](https://www.amd.com/en/products/processors/desktops/ryzen/9000-series/amd-ryzen-9-9950x.html), contoh spesifikasi prosesor yang mencantumkan beberapa tingkat cache.
5. Micron, [DDR4 SDRAM](https://www.micron.com/products/memory/dram-components/ddr4-sdram), untuk contoh penulisan laju antarmuka DRAM dalam `MT/s`.

Daftar rujukan umum: [[References & Research Sources]].
