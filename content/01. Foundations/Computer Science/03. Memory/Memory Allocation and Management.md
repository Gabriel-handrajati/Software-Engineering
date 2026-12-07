---
title: Memory Allocation & Management
tags:
  - computer-science
  - memory
  - memory-allocation
  - allocators
---

## Gambaran Umum

Program perlu menyediakan ruang untuk data dan menentukan kapan ruang itu dapat dipakai kembali. Sebagian objek ditata saat program disiapkan, sedangkan objek lain dibuat saat kebutuhan diketahui pada runtime. **Allocator** memilih blok yang sesuai, bahasa atau aplikasi mengatur umur objek, dan OS mengelola pemetaan serta proteksi halaman. [1][2][3][4][6][7]

## Tujuan Belajar

- Membedakan alokasi statis, otomatis, dan dinamis beserta cara pelepasannya.
- Menelusuri free-space management dan membedakan fragmentasi internal dari eksternal.
- Membandingkan peran allocator aplikasi, buddy allocator, slab allocator, dan garbage collector.
- Menjelaskan perbedaan memory leak dan proteksi memori oleh OS.

## Prasyarat

Pahami ruang alamat, stack, heap, dan pointer dari [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]]. Untuk kaitan antara pemetaan virtual dan page frame, lihat [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]].

## 39. What Is Memory Allocation?

**Memory allocation** adalah penyediaan ruang penyimpanan untuk objek atau data. Contohnya, program pengolah gambar dapat meminta blok untuk menyimpan piksel setelah mengetahui dimensi gambar. Alokasi dalam ruang alamat virtual tidak selalu langsung menyediakan frame fisik untuk semua byte: pada sistem dengan demand paging, halaman dapat disiapkan saat disentuh. [1][2][6]

## 40. Static vs Dynamic Allocation

- **Static storage:** ruang penyimpanan berlaku sepanjang eksekusi program, misalnya untuk variabel global. Penempatan biasanya disiapkan lewat executable dan loader.
- **Automatic storage:** umur penyimpanan mengikuti eksekusi blok atau pemanggilan, misalnya variabel lokal biasa dalam C/C++. Ini berbeda dari static storage meskipun ukuran objek sudah diketahui.
- **Dynamic storage:** program meminta penyimpanan saat runtime. Blok dapat tetap ada setelah fungsi peminta selesai dan dilepas sesuai aturan kepemilikannya. [2][4]

Ukuran konstan tidak otomatis berarti alokasi statis. Meminta empat elemen melalui `malloc()` tetap merupakan alokasi dinamis. [3]

## 41. `malloc()` & `free()`

Dalam C, `malloc(n)` meminta blok berukuran `n` byte dan mengembalikan pointer, atau null pointer jika permintaan berukuran positif gagal. Isi blok baru tidak otomatis nol. Contohnya, `int *values = malloc(4 * sizeof *values);` meminta ruang untuk empat `int`. Periksa apakah `values` null sebelum mengakses blok, dan isi elemen sebelum membacanya. [3]

`free(values)` mengembalikan blok kepada allocator. Setelah itu, pointer lama tidak boleh dipakai untuk mengakses blok, dan blok yang sama tidak boleh dibebaskan lagi. Melepas blok ke allocator juga tidak selalu langsung menurunkan pemakaian RAM proses; allocator dapat menyimpannya untuk permintaan berikutnya. [3]

## 42. `new` & `delete`

Dalam C++, ekspresi `new` memperoleh penyimpanan sekaligus menginisialisasi objek sesuai ekspresinya. Untuk tipe kelas, ini dapat melibatkan konstruktor. `delete` menghancurkan objek lalu melepaskan penyimpanannya sesuai aturan yang berlaku. Pasangkan `new` dengan `delete`, `new[]` dengan `delete[]`, dan `malloc()` dengan `free()`. [3][4]

Untuk kepemilikan biasa, `std::vector<T>` atau `std::unique_ptr<T>` dapat mengelola pelepasan lewat umur pemiliknya. Prinsip **RAII** (_Resource Acquisition Is Initialization_) mengikat umur resource ke umur objek pemilik, sehingga pelepasan tidak perlu ditulis ulang di setiap jalur keluar. [4]

## 43. Free Space Management

Allocator perlu melacak blok terpakai dan blok bebas, misalnya melalui **free list**, yaitu struktur yang mencatat ruang yang tersedia. Jika blok bebas lebih besar daripada yang diperlukan, allocator dapat melakukan **splitting** dan menyisakan sisanya. Jika dua blok bebas bersebelahan dan aturan allocator mengizinkan, allocator dapat melakukan **coalescing** agar keduanya kembali menjadi satu blok besar. [1]

Kebijakan seperti **first fit** memilih blok pertama yang cukup besar, sedangkan **best fit** mencari blok terkecil yang cukup besar. Pilihan memengaruhi biaya pencarian dan bentuk sisa ruang; tidak ada satu kebijakan yang selalu terbaik untuk semua pola alokasi. [1]

## 44. Memory Fragmentation

**Fragmentation** terjadi ketika tata letak blok membuat sebagian kapasitas tidak berguna untuk permintaan tertentu. Setelah beberapa blok dilepas, total ruang bebas bisa cukup besar, tetapi tidak ada rentang yang cukup panjang. Pembulatan ukuran alokasi juga bisa menyisakan byte tidak terpakai di dalam blok yang sudah diberikan. [1]

## 45. Internal vs External Fragmentation

| Jenis    | Letak ruang yang tidak terpakai        | Contoh                                                                                                               |
| -------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Internal | Di dalam blok yang sudah dialokasikan. | Permintaan `13 byte` mendapat blok `16 byte`; selisihnya `3 byte`, jika overhead diabaikan.                          |
| External | Di antara blok yang masih dipakai.     | Dua ruang bebas terpisah masing-masing `8 byte` tidak dapat memenuhi satu permintaan `12 byte` yang harus berurutan. |

Coalescing bisa membantu fragmentasi eksternal hanya ketika blok bebas memang bersebelahan dan dapat digabung. Mengubah ukuran atau kelas blok dapat mengubah besarnya fragmentasi internal. [1]

## 46. Memory Allocators

Allocator aplikasi seperti implementasi `malloc()` mengatur blok dalam ruang alamat proses. Ia dapat memenuhi permintaan dari wilayah yang sudah dikelola atau meminta pemetaan tambahan dari OS. Kernel memiliki allocator sendiri untuk page frame dan objek internal. Keduanya bekerja pada tingkat berbeda: pengguna `malloc()` tidak memilih page frame fisik secara langsung. [1][3][5][6]

Allocator harus menyeimbangkan waktu alokasi, overhead metadata, alignment, dan fragmentasi. Strategi yang baik untuk banyak objek kecil belum tentu cocok untuk satu blok besar yang harus berurutan. [1][5]

## 47. Buddy Allocator

**Buddy allocator** mengelola blok dengan ukuran berpangkat dua. Blok yang terlalu besar dapat dibagi menjadi dua bagian sama besar yang disebut **buddy**. Saat sebuah blok dilepas, ia dapat bergabung kembali jika buddy yang sesuai bebas dan berukuran sama. Tidak semua blok bebas yang kebetulan bersebelahan adalah pasangan buddy. Linux memakai pendekatan buddy untuk alokasi kelompok page frame fisik. [1][5]

### Contoh Praktis: Bagi dan Gabungkan Blok

Contoh konseptual ini menyederhanakan satu arena `64 byte`, tanpa metadata dan tanpa alokasi lain. Permintaan `13 byte` dibulatkan menjadi `16 byte`. Diagram memperlihatkan blok yang dibagi dan blok yang tetap bebas. [1]

```mermaid
flowchart TD
  A["64 byte bebas"] --> B["32 byte dibagi lagi"]
  A --> C["32 byte tetap bebas"]
  B --> D["16 byte dialokasikan untuk 13 byte"]
  B --> E["16 byte buddy tetap bebas"]
```

Selisih `16 − 13 = 3 byte` merupakan fragmentasi internal dalam model ini. Saat blok `16 byte` dilepas dan kedua buddy masih bebas, penggabungan dapat mengembalikan blok `32 byte`, lalu blok `64 byte`. Pada allocator halaman Linux, unitnya adalah page frame, bukan blok byte kecil seperti diagram ini. [1][5]

## 48. Slab Allocator

**Slab allocator** menggunakan kelompok slot yang disiapkan untuk objek berukuran tertentu. Misalnya, cache objek kernel dapat melayani pembuatan dan pelepasan berulang tanpa meminta sekumpulan halaman baru untuk setiap objek. Halaman yang mendasari slot dapat diperoleh dari allocator halaman, sementara slab mengelola objek yang lebih kecil di dalamnya. [5]

## 49. Garbage Collection

**Garbage collection (GC)** adalah pengelolaan otomatis memori yang tidak lagi dapat digunakan program. Pada **tracing GC**, collector menelusuri referensi dari **roots** seperti referensi global dan referensi dari thread aktif. Objek yang tidak lagi **reachable** (dapat dijangkau dari roots) dapat direklamasi. Siklus referensi bisa direklamasi jika seluruh siklus tidak dapat dijangkau. Waktu reklamasi tidak harus sama dengan saat referensi terakhir terputus. [7]

## 50. Memory Leaks

**Memory leak** terjadi ketika memori tetap dialokasikan meskipun aplikasi tidak lagi membutuhkannya. Pada C, pointer terakhir bisa hilang sebelum blok dibebaskan. Pada bahasa dengan tracing GC, cache yang terus menyimpan referensi ke objek tak terpakai masih membuatnya reachable, sehingga collector tidak menganggapnya sampah. Mengukur objek atau alokasi yang masih hidup membantu membedakan leak dari ruang yang sengaja disimpan allocator untuk dipakai ulang. [3][7]

## 51. Memory Protection & Isolation

Kernel mengatur pemetaan dan izin halaman, misalnya hak untuk membaca, menulis, dan mengeksekusi. Perangkat keras menegakkan izin tersebut saat alamat diakses. Ruang alamat yang terpisah mencegah satu proses memakai alamat virtualnya untuk langsung mengakses memori privat proses lain; OS tetap dapat mengizinkan pemetaan bersama secara sengaja. [2][6]

Proteksi halaman tidak melacak umur setiap objek kecil di dalam halaman. Karena itu, membebaskan satu blok aplikasi tidak berarti seluruh halaman langsung kehilangan izin akses. Kebenaran kepemilikan dan umur objek tetap perlu dijaga di tingkat program. [3][6]

## Inti Materi

- Bedakan alokasi ruang alamat, penyediaan frame RAM, dan umur objek.
- Fragmentasi internal berada di dalam blok teralokasi; fragmentasi eksternal muncul karena ruang bebas terpecah.
- Buddy allocator membagi dan menggabungkan blok berpangkat dua; slab allocator memakai kembali slot objek.
- GC menangani objek yang tidak reachable, sementara proteksi OS menangani akses halaman dan isolasi proses.

## Latihan Mandiri

1. Fungsi membuat blok dengan `malloc(64)` lalu kembali tanpa membebaskannya. Mengapa berakhirnya fungsi tidak otomatis mengakhiri alokasi?
2. Allocator memberi blok `32 byte` untuk permintaan `25 byte`. Berapa fragmentasi internal model ini jika metadata diabaikan?
3. Ada dua blok bebas `8 byte` yang terpisah oleh blok terpakai. Dapatkah keduanya langsung memenuhi permintaan blok `12 byte` yang berurutan?
4. Pada contoh buddy allocator, kapan dua blok `16 byte` dapat digabung kembali menjadi `32 byte`?
5. Mengapa aplikasi dengan GC masih bisa bocor memori jika sebuah cache menyimpan referensi yang sudah tidak diperlukan?

<details>
<summary>Kunci jawaban</summary>

1. Blok dari `malloc()` memiliki umur yang mengikuti alokasinya, bukan scope fungsi yang menyimpan pointer lokal. Program harus membebaskannya sesuai aturan kepemilikan.
2. `32 − 25 = 7 byte`.
3. Tidak. Totalnya cukup, tetapi ruangnya tidak berurutan. Itu fragmentasi eksternal.
4. Keduanya harus merupakan buddy yang sesuai, berukuran sama, dan sama-sama bebas.
5. Referensi cache membuat objek tetap reachable. Collector tidak dapat mengetahui bahwa aplikasi sebetulnya tidak memerlukannya lagi.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]] — heap, pointer, dan alignment.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — paging, page fault, copy-on-write, dan pemulihan tekanan memori.
- [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]] — pemetaan shared memory.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf), untuk free list, splitting, coalescing, fragmentasi, dan buddy allocation.
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf).
3. The Open Group, POSIX.1-2024, [`malloc()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/malloc.html) dan [`free()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/free.html); Linux man-pages, [`malloc(3)`](https://man7.org/linux/man-pages/man3/malloc.3.html), untuk perilaku implementasi Linux.
4. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[basic.stc]`](https://eel.is/c++draft/basic.stc), [`[expr.new]`](https://eel.is/c++draft/expr.new), dan [`[expr.delete]`](https://eel.is/c++draft/expr.delete); _C++ Core Guidelines_, [R.1: Manage resources automatically using resource handles and RAII](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii).
5. The Linux Kernel Documentation — [Physical Memory](https://docs.kernel.org/mm/physical_memory.html) dan [Memory Allocation Guide](https://docs.kernel.org/core-api/memory-allocation.html), untuk buddy dan cache objek slab.
6. The Linux Kernel Documentation — [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html) dan [Page Tables](https://docs.kernel.org/mm/page_tables.html); Linux man-pages, [`mprotect(2)`](https://man7.org/linux/man-pages/man2/mprotect.2.html), untuk izin halaman.
7. The Go Project, [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide), untuk tracing, roots, reachability, dan pengukuran heap.

Daftar rujukan umum: [[References & Research Sources]].
