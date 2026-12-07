---
title: Advanced Memory Concepts
tags:
  - computer-science
  - memory
  - virtual-memory
  - numa
  - linux
---

## Gambaran Umum

Saat RAM terbatas, OS perlu menentukan halaman yang tetap berada di memori dan halaman yang dapat dilepas. Saat halaman dibagi, disalin, atau ditempatkan pada mesin dengan beberapa node memori, keputusan itu juga memengaruhi isolasi dan performa. Materi ini membedakan model replacement untuk belajar dari mekanisme yang digunakan kernel nyata. [1][2][3][7]

## Tujuan Belajar

- Membandingkan FIFO, LRU, dan Clock, serta menghitung page fault pada rangkaian akses.
- Menjelaskan kaitan working set dengan thrashing.
- Membedakan copy-on-write, shared memory, dan file mapping.
- Menjelaskan trade-off huge pages, penempatan NUMA, dan alokasi memori kernel.

## Prasyarat

Pahami page, TLB, dan page fault dari [[01. Foundations/Computer Science/03. Memory/Virtual Memory and Address Translation|Virtual Memory & Address Translation]], serta allocator dari [[01. Foundations/Computer Science/03. Memory/Memory Allocation and Management|Memory Allocation & Management]].

## 52. Page Replacement Algorithms

**Page replacement** memilih halaman resident yang akan dikeluarkan ketika suatu frame perlu dikosongkan. Tujuannya antara lain mengurangi fault yang tidak perlu. Biaya melepas halaman juga berbeda: halaman bersih yang didukung file sering bisa dibuang, sedangkan halaman yang sudah berubah dapat perlu ditulis kembali atau ditangani sesuai jenis pemetaannya. [1][3]

FIFO, LRU, dan Clock di bawah ini adalah model pembelajaran. Kernel dapat mempertimbangkan akses terbaru, jenis halaman, serta biaya reclaim, tanpa menjalankan persis salah satu algoritme sederhana tersebut. [1][3]

## 53. FIFO Page Replacement

**First-In, First-Out (FIFO)** memilih halaman yang paling dulu masuk ke frame. Akses ulang tidak memindahkan halaman ke belakang antrean. Karena usia tinggal bukan ukuran seberapa sering halaman dipakai, FIFO dapat membuang halaman yang baru saja diakses. [1][2]

## 54. LRU Page Replacement

**Least Recently Used (LRU)** memilih halaman yang paling lama tidak diakses. Akses ulang memperbarui urutan, sehingga halaman yang baru dipakai lebih kecil kemungkinannya langsung dipilih. LRU presisi membutuhkan riwayat akses yang cukup untuk memelihara urutan; implementasi dapat memakai pendekatan yang lebih murah. [1][2]

### Contoh Praktis: Bandingkan FIFO dengan LRU

Gunakan tiga frame yang awalnya kosong dan urutan akses `2, 1, 3, 2, 4, 2, 1`. Setiap akses ke halaman yang tidak resident dihitung sebagai satu fault dalam simulasi. [1]

| Kebijakan | Halaman yang dikeluarkan saat `4` masuk | Hasil akses `2` sesudahnya                    | Total fault |
| --------- | --------------------------------------- | --------------------------------------------- | ----------- |
| FIFO      | `2`, karena masuk pertama.              | Miss; `2` harus dimuat kembali.               | `6`         |
| LRU       | `1`, karena paling lama tidak dipakai.  | Hit; `2` baru saja diakses sebelum `4` masuk. | `5`         |

Selisih muncul karena FIFO mempertahankan urutan masuk, sedangkan LRU memperbarui urutan saat terjadi hit. Hasil contoh tidak berarti LRU selalu unggul pada semua pola dan biaya implementasi. [1][2]

## 55. Clock Algorithm

**Clock** menyusun frame dalam urutan melingkar dan menyimpan posisi pemeriksaan yang disebut _hand_. Pada varian **second chance**, bit referensi `1` berarti halaman telah diakses sejak bit terakhir dibersihkan. Saat mencari korban, Clock membersihkan bit `1`, memberi halaman kesempatan kedua, lalu maju. Jika menemukan bit `0`, frame dapat dipilih. Setelah penggantian, hand maju untuk pencarian berikutnya. [1][2]

Diagram mengikuti pencarian korban ketika tidak ada frame kosong. Bila semua bit awalnya `1`, Clock dapat berputar sambil membersihkannya sebelum memilih korban. [1][2]

```mermaid
flowchart TD
  A["Mulai dari frame pada posisi hand"] --> B{"Bit referensi bernilai 1?"}
  B -->|Ya| C["Ubah ke 0 dan majukan hand"]
  C --> B
  B -->|Tidak| D["Pilih frame sebagai korban"]
  D --> E["Ganti halaman lalu majukan hand"]
```

Contoh: bit tiga frame adalah `[1, 0, 1]` dan hand menunjuk frame pertama. Clock membersihkan bit frame pertama, kemudian memilih frame kedua karena bitnya `0`. [1][2]

## 56. Working Set

**Working set** adalah himpunan halaman berbeda yang baru digunakan oleh suatu proses dalam jendela pengamatan. Jika jendelanya empat referensi terakhir dan urutannya `2, 4, 2, 1`, working set-nya adalah `{1, 2, 4}`. Pengulangan `2` tidak menambah jumlah halaman. Ketika program berganti fase, himpunan halaman aktifnya bisa berubah. [2]

## 57. Thrashing

**Thrashing** adalah keadaan saat sistem terus mengeluarkan lalu memuat kembali halaman sehingga banyak waktu habis untuk penanganan fault dan I/O, dengan sedikit kemajuan aplikasi. Ini dapat terjadi jika halaman yang aktif dipakai oleh beban kerja tidak muat dalam frame yang tersedia. Fault yang banyak saat aplikasi baru dimulai belum cukup untuk menyimpulkan thrashing; periksa apakah fault dan aktivitas reclaim tetap tinggi bersamaan dengan rendahnya kemajuan aplikasi. [1][2][3]

Mengurangi jumlah pekerjaan aktif atau menyediakan lebih banyak memori dapat membantu bila penyebabnya adalah persaingan working set. Efeknya bergantung pada pola akses dan tekanan memori yang sebenarnya. [1][2]

## 58. Copy-on-Write

**Copy-on-write (CoW)** menunda penyalinan sampai ada penulisan. Setelah `fork()` pada Linux, banyak halaman privat proses induk dan anak dapat menunjuk ke frame yang sama. Jika penulisan memicu fault CoW, kernel dapat menyalin isi halaman bila frame masih dibagi. Jika frame sudah dapat dipakai secara eksklusif, kernel dapat mengizinkan penulisan tanpa menyalin lagi. Perubahan pada halaman privat anak tidak otomatis mengubah nilai yang dilihat induk. [3][4]

## 59. Shared Memory

**Shared memory** sengaja memetakan area yang sama ke beberapa ruang alamat. Dua proses bisa melihat perubahan pada data bersama meskipun alamat virtual pemetaannya berbeda. Berbagi halaman tidak otomatis menentukan urutan baca–tulis atau memastikan record sudah lengkap. Aplikasi masih memerlukan sinkronisasi yang mendukung komunikasi antarproses. [4]

CoW dan shared memory menjawab kebutuhan berbeda: CoW pada pemetaan privat menjaga perubahan tetap terpisah, sedangkan pemetaan bersama memungkinkan peserta sengaja melihat perubahan satu sama lain. Lihat [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]]. [4]

## 60. Memory-Mapped Files

**Memory-mapped file** memetakan bagian file ke ruang alamat agar program dapat mengaksesnya lewat operasi memori. Pada Linux, `mmap()` dengan `MAP_SHARED` memungkinkan perubahan terlihat pada pemetaan bersama yang relevan dan diteruskan ke file. Pada `MAP_PRIVATE`, perubahan lokal memakai CoW dan tidak ditulis kembali ke file lewat pemetaan itu. [4]

Visibilitas perubahan antarpemetaan tidak sama dengan kepastian data sudah tersimpan pada media. `msync()` menyediakan antarmuka untuk menyinkronkan perubahan pada pemetaan file. [4]

## 61. Huge Pages

**Huge pages** adalah halaman yang lebih besar daripada ukuran dasar yang dipakai sistem. Misalnya, area `2 MiB` berisi `512` halaman `4 KiB`, tetapi dapat diwakili oleh satu translasi bila dipetakan sebagai satu halaman `2 MiB`. Ini dapat memperbesar jangkauan translasi TLB dan mengurangi sebagian pekerjaan page walk, meskipun kapasitas entri bagi berbagai ukuran halaman bisa berbeda. [5]

Halaman besar memerlukan pemetaan dan penempatan memori yang sesuai. Ia bisa menambah penggunaan memori bila hanya bagian kecil yang dipakai. Linux menyediakan antara lain **HugeTLB** dan **Transparent Huge Pages (THP)**, dengan cara pengelolaan yang berbeda. [5]

## 62. NUMA (Non-Uniform Memory Access)

Pada sistem **Non-Uniform Memory Access (NUMA)**, RAM dibagi ke beberapa **node**, biasanya masing-masing berdekatan dengan kelompok CPU tertentu. CPU dapat mengakses memori node lain, tetapi akses remote dapat memiliki latensi lebih tinggi atau bandwidth berbeda dari akses lokal. Karena itu, lokasi thread dan lokasi halaman sama-sama penting. [3][6]

Pada kebijakan alokasi lokal Linux dalam kondisi normal, halaman yang perlu dialokasikan saat fault umumnya dicoba pada node CPU yang sedang menjalankan thread, dengan kemungkinan fallback. Jika thread kemudian dipindah, halaman yang sudah ada tidak otomatis menjadi lokal hanya karena thread pindah. [6]

## 63. Kernel Memory Management

Kernel juga perlu mengalokasikan page frame dan objek internal, mengelola pemetaan, serta melakukan reclaim saat memori tertekan. Di Linux, allocator halaman memasok kelompok page frame, dan slab cache mengatur objek kernel yang lebih kecil. [3][7]

Pemilihan API bergantung pada kebutuhan. `kmalloc()` dapat menyediakan blok yang berurutan secara fisik, sedangkan `vmalloc()` menyediakan rentang virtual berurutan tanpa mengharuskan seluruh frame fisiknya berdampingan. Konteks juga penting: penggunaan flag seperti `GFP_KERNEL` dapat mengizinkan reclaim dan tidur, sehingga tidak cocok pada konteks yang tidak boleh tidur. [7]

## Inti Materi

- FIFO mengikuti usia masuk; LRU mengikuti riwayat pakai; Clock memakai informasi referensi yang lebih sederhana.
- Working set berubah selama eksekusi; thrashing terjadi ketika pertukaran halaman mengalahkan kemajuan aplikasi.
- CoW menjaga perubahan privat, sedangkan shared memory dan pemetaan file bersama dapat membuat perubahan terlihat oleh pihak lain.
- Huge pages dan NUMA mengubah biaya translasi serta akses; allocator kernel dipilih sesuai kebutuhan fisik, virtual, dan konteks eksekusi.

## Latihan Mandiri

1. Pada contoh FIFO dan LRU, mengapa akses `2` tepat setelah `4` memberi hasil berbeda?
2. Apa working set jika lima referensi terakhirnya `3, 3, 5, 2, 5`?
3. Clock memeriksa bit `[1, 0, 1]` mulai dari frame ketiga dan berjalan melingkar. Frame mana yang dipilih, dan bit mana yang dibersihkan sebelumnya?
4. Proses anak menulis halaman privat setelah `fork()`. Bagaimana hasil itu berbeda dari menulis pada pemetaan `MAP_SHARED`?
5. Apa manfaat satu halaman `2 MiB` dibandingkan `512` halaman `4 KiB` untuk translasi, dan apa batasnya untuk area yang jarang diakses?

<details>
<summary>Kunci jawaban</summary>

1. FIFO sudah mengeluarkan `2` saat `4` masuk. LRU mengeluarkan `1`, sehingga `2` masih resident.
2. `{2, 3, 5}`, berisi tiga halaman berbeda.
3. Frame kedua. Clock lebih dulu membersihkan bit frame ketiga, lalu bit frame pertama, sebelum menemukan bit `0` pada frame kedua.
4. CoW memisahkan perubahan privat anak dari data induk. Pada `MAP_SHARED`, perubahan dapat terlihat pada pemetaan bersama yang relevan; akses tetap perlu sinkronisasi.
5. Satu translasi besar dapat mencakup seluruh area. Jika hanya sebagian kecil area dipakai, halaman besar bisa menghabiskan lebih banyak RAM daripada menyediakan beberapa halaman dasar saja.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Virtual Memory and Address Translation|Virtual Memory & Address Translation]] — page table, TLB, paging, dan page fault.
- [[01. Foundations/Computer Science/03. Memory/Memory Allocation and Management|Memory Allocation & Management]] — pengelolaan blok, fragmentasi, buddy, dan slab.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — tekanan memori, reclaim, dan OOM pada OS.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Beyond Physical Memory: Policies](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf).
2. University of Illinois Chicago, [Operating Systems: Virtual Memory](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/9_VirtualMemory.html), bagian page replacement, second chance, working set, dan thrashing.
3. The Linux Kernel Documentation, [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html), untuk reclaim, page cache, dan NUMA.
4. Linux man-pages — [`fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html), [`shm_overview(7)`](https://man7.org/linux/man-pages/man7/shm_overview.7.html), [`mmap(2)`](https://man7.org/linux/man-pages/man2/mmap.2.html), dan [`msync(2)`](https://man7.org/linux/man-pages/man2/msync.2.html).
5. The Linux Kernel Documentation, [HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html) dan [Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html).
6. The Linux Kernel Documentation, [NUMA Memory Policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html).
7. The Linux Kernel Documentation, [Physical Memory](https://docs.kernel.org/mm/physical_memory.html) dan [Memory Allocation Guide](https://docs.kernel.org/core-api/memory-allocation.html), untuk allocator halaman, allocator objek, dan `GFP_KERNEL`.

Daftar rujukan umum: [[References & Research Sources]].
