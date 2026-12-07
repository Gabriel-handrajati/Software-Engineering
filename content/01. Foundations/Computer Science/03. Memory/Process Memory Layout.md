---
title: Process Memory Layout
tags:
  - computer-science
  - memory
  - process-memory
  - linux
---

## Gambaran Umum

Saat program dijalankan, kode, variabel global, data dari alokasi dinamis, dan konteks pemanggilan fungsi perlu ditempatkan dalam ruang alamat yang sama. Mereka memiliki fungsi dan umur yang berbeda. Materi ini memakai executable **ELF** (_Executable and Linkable Format_) pada sistem seperti Linux sebagai contoh; sistem dan compiler lain dapat memakai tata letak berbeda. [1][2][3]

## Tujuan Belajar

- Membedakan ruang alamat virtual dari RAM fisik dan dari isi file executable.
- Menjelaskan peran code, data, BSS, stack frame, dan heap.
- Membedakan pointer dari objek yang ditunjuk serta menghitung padding pada contoh alignment.

## Prasyarat

Kenali byte dan alamat dari [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]], serta identitas proses dari [[01. Foundations/Computer Science/06. Process and Thread/Process Fundamentals|Process Fundamentals]].

## 17. What Is Process Address Space?

**Process address space** adalah ruang alamat virtual yang dilihat proses. Sebagian rentang dipetakan untuk kode, data, atau file; sebagian lain tidak dipetakan. Dua proses dapat memakai angka alamat virtual yang sama dan tetap merujuk ke lokasi fisik berbeda. Pemetaan juga dapat dibuat untuk berbagi data secara sengaja. [1][3]

Diagram menunjukkan beberapa kategori pemetaan yang dapat dimiliki satu proses. Susunannya bukan urutan alamat dan tidak menunjukkan ukuran relatif. Saat memuat ELF, OS memakai **program headers** untuk mengetahui segmen yang dipetakan; **section headers** mendeskripsikan bagian file seperti `.text` dan `.bss`. Beberapa section dapat berada dalam satu segmen yang dimuat. [2][3]

```mermaid
flowchart TD
  A["Ruang alamat virtual proses"]
  A --> C["Kode dan data read-only"]
  A --> D["Data writable, termasuk area BSS"]
  A --> H["Heap dan pemetaan alokasi dinamis"]
  A --> S["Stack tiap thread"]
  A --> M["Pemetaan lain, misalnya pustaka"]
```

## 18. Code / Text Segment

Bagian **text** memuat instruksi mesin. Pada ELF, instruksi program biasanya ditempatkan di section `.text` dan dimuat pada segmen yang dapat dieksekusi. Kode biasanya tidak perlu dapat ditulis. Konstanta tertentu, seperti literal string yang disimpan, dapat ditempatkan di area read-only terpisah seperti `.rodata`; tidak semua data read-only merupakan instruksi. [2][3]

## 19. Data Segment

Dalam pembagian sederhana, **data segment** merujuk pada data yang dapat ditulis dan yang nilai awalnya disimpan dalam executable. Contohnya adalah variabel global C `int batas = 10;`, yang lazim ditempatkan pada `.data` bila memang perlu disimpan. Variabel itu dapat berubah selama program berjalan. Keyword `static` pada kode sumber membahas aturan bahasa; `.data` adalah keputusan penempatan dalam hasil kompilasi. [2][4]

## 20. BSS Segment

**BSS** adalah bagian untuk data yang perlu tersedia dengan isi awal nol. Pada ELF, `.bss` biasanya bertipe `SHT_NOBITS`: ukurannya dicatat, tetapi byte data untuk section itu tidak disimpan dalam file. Saat segmen dimuat, bagian yang memerlukan memori melebihi data file diisi nol. Contoh umum adalah array global C yang tidak diberi initializer eksplisit. [2][8]

Variabel lokal biasa yang tidak diinisialisasi tidak otomatis masuk BSS atau mulai dari nol. Aturan inisialisasi bergantung pada jenis dan masa penyimpanannya. [4][8]

## 21. Stack Memory

**Stack** mendukung pemanggilan fungsi dan biasanya menampung sebagian objek lokal berumur otomatis. Setiap thread memiliki stack sendiri. Ketika fungsi dipanggil dan kembali, ruang yang dipakai untuk konteks panggilan dapat disiapkan dan dilepas. Rekursi yang terlalu dalam atau frame yang terlalu besar dapat menghabiskan ruang stack. Tidak semua variabel lokal berada di stack; compiler dapat memakai register atau menghilangkan penyimpanan yang tidak diperlukan. [1][4][5][6]

## 22. Stack Frame

**Stack frame** adalah bagian stack yang berkaitan dengan satu pemanggilan fungsi. Ia dapat memuat variabel lokal, register yang perlu disimpan, dan informasi untuk kembali kepada pemanggil. **ABI** (_Application Binary Interface_) menetapkan aturan pemanggilan fungsi pada platform, termasuk argumen yang dikirim lewat register atau stack. Bentuk frame tidak seragam: sebuah fungsi yang di-inline tidak menambah panggilan biasa, dan lokasi alamat kembali bergantung pada arsitektur. [5]

## 23. Heap Memory

**Heap** adalah istilah umum untuk memori yang dipakai allocator bagi objek atau blok dinamis, yang ukurannya atau masa hidupnya dapat ditentukan saat program berjalan. Pada Linux, allocator seperti glibc dapat mengambil memori dari area heap tradisional maupun pemetaan terpisah seperti `mmap()`. Karena itu, tidak semua blok dari `malloc()` harus muncul dalam rentang `[heap]` pada `/proc/<pid>/maps`. [3][7]

## 24. Stack vs Heap

| Aspek          | Stack                                                                     | Heap atau alokasi dinamis                                                                                                        |
| -------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Kebutuhan umum | Konteks panggilan dan objek lokal otomatis yang perlu disimpan.           | Data dengan ukuran atau umur yang ditentukan saat berjalan.                                                                      |
| Masa hidup     | Konteks panggilan dapat dilepas saat fungsi selesai.                      | Blok dapat tetap ada setelah fungsi yang membuatnya kembali, sesuai mekanisme alokasi dan pemiliknya.                            |
| Pengelolaan    | Compiler dan runtime mengikuti aturan pemanggilan serta masa hidup objek. | Allocator mengelola blok; pelepasan dapat dilakukan eksplisit, melalui pemilik objek, atau oleh garbage collector sesuai bahasa. |

Contoh: pointer lokal dapat berhenti ada saat fungsi kembali, tetapi blok dinamis yang ditunjuk belum tentu ikut dilepas. Itu bergantung pada kepemilikan blok, bukan lokasi pointer. [4][7]

## 25. Pointers & Memory Addresses

**Pointer** menyimpan nilai yang dapat mengacu pada suatu objek atau fungsi, atau menyatakan bahwa tidak ada target, seperti null pointer. Dalam proses biasa, alamat memori yang digunakan program adalah alamat virtual. **Dereference** adalah akses melalui pointer ke objeknya; akses itu hanya sah jika pointer merujuk pada objek yang dapat diakses dan masih hidup. Menyimpan alamat tidak memperpanjang umur objek secara otomatis. [3][4]

## 26. Memory Alignment

**Alignment** adalah persyaratan posisi awal objek. Jika sebuah tipe memiliki alignment `4`, alamat awal objeknya harus memenuhi kelipatan `4` byte pada model alamat byte yang dipakai di sini. Compiler dapat menyisipkan **padding** (byte pengisi) di antara member dan di akhir struct agar setiap elemen array struct juga memenuhi alignment. [4][5]

### Contoh Praktis: Hitung Padding pada Struct

Asumsikan ABI yang menempatkan member sesuai urutan deklarasi dengan padding minimum, `char` berukuran dan ber-alignment `1`, serta `uint32_t` berukuran dan ber-alignment `4`. Tanpa pengaturan packing khusus, bandingkan urutan berikut: [5]

- `char tag; uint32_t count; char kind;` → offset `0`, `4`, `8`, dengan total ukuran `12` byte.
- `uint32_t count; char tag; char kind;` → offset `0`, `4`, `5`, dengan total ukuran `8` byte.

Pada susunan pertama, byte `1–3` mengisi celah sebelum `count`, lalu byte `9–11` mengisi akhir struct. Pada susunan kedua, hanya byte `6–7` yang menjadi padding. Nilai tersebut mengikuti asumsi ABI contoh; pada target nyata, periksa `sizeof` dan `offsetof`. [4][5]

## Inti Materi

- Ruang alamat proses mencakup berbagai pemetaan virtual; section executable dan segmen yang dimuat punya peran berbeda.
- BSS menyediakan data bernilai nol tanpa menyimpan seluruh byte nol tersebut dalam executable.
- Stack mendukung panggilan fungsi; allocator menangani memori dinamis dengan masa hidup yang berbeda.
- Pointer tidak menjamin umur objek, dan ukuran struct dapat lebih besar daripada jumlah ukuran member-nya.

## Latihan Mandiri

1. Dua proses memiliki variabel pada alamat virtual `0x1000`. Apakah keduanya harus memakai lokasi RAM yang sama?
2. Mengapa array global yang dimulai dari nol bisa memerlukan ruang memori besar tanpa menambah ukuran data file executable sebesar itu?
3. Mengapa dua pemanggilan rekursif fungsi yang sama dapat menyimpan nilai lokal berbeda?
4. Fungsi membuat blok dinamis lalu mengembalikan pointer ke blok itu. Mengapa berakhirnya frame fungsi tidak otomatis membebaskan blok?
5. Dengan asumsi alignment pada contoh, berapa total ukuran struct dengan member `char a; char b; uint32_t c;`?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Masing-masing ruang alamat dapat memetakan angka alamat yang sama ke lokasi fisik berbeda.
2. Section BSS menyimpan informasi ukuran tanpa menyimpan byte datanya. Loader menyiapkan isi awal nol di memori.
3. Setiap pemanggilan memiliki konteks dan masa hidup objek lokalnya sendiri. Bila disimpan di stack, objek itu berada pada frame panggilan masing-masing.
4. Blok mengikuti masa hidup alokasi dan pengelolaan pemiliknya. Frame hanya menyimpan konteks fungsi, termasuk variabel pointer lokal jika disimpan di sana.
5. `8` byte: offset `0` dan `1` untuk kedua `char`, dua byte padding, lalu empat byte untuk `c` mulai dari offset `4`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Memory Allocation and Management|Memory Allocation & Management]] — alokasi dinamis, fragmentasi, dan pelepasan blok.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — translasi alamat dan proteksi halaman.
- [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]] — stack thread, register, dan program counter.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf).
2. Xinuos, _System V Application Binary Interface_ — [ELF Section Header](https://gabi.xinuos.com/elf/03-sheader.html) dan [Program Header](https://gabi.xinuos.com/elf/07-pheader.html), untuk `.text`, `.data`, `SHT_NOBITS`, dan `PT_LOAD`.
3. Linux man-pages, [`proc_pid_maps(5)`](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html), untuk pemetaan alamat, izin, dan label `[heap]` serta `[stack]`.
4. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[basic.stc]`](https://eel.is/c++draft/basic.stc), [`[basic.life]`](https://eel.is/c++draft/basic.life), [`[basic.align]`](https://eel.is/c++draft/basic.align), dan [`[dcl.init]`](https://eel.is/c++draft/dcl.init), tentang masa penyimpanan, umur objek, alignment, dan inisialisasi.
5. Microsoft, [x64 software conventions](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions?view=msvc-170), untuk contoh ABI, alignment, dan layout struct; [x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170), untuk register dan stack pada pemanggilan fungsi.
6. Linux man-pages, [`pthread_create(3)`](https://man7.org/linux/man-pages/man3/pthread_create.3.html) dan [`getrlimit(2)`](https://man7.org/linux/man-pages/man2/getrlimit.2.html), untuk ukuran stack dan batas `RLIMIT_STACK`.
7. Linux man-pages, [`malloc(3)`](https://man7.org/linux/man-pages/man3/malloc.3.html), bagian _Notes_ tentang heap dan pemetaan anonim.
8. ISO/IEC JTC 1/SC 22/WG14, [_Programming Languages — C_](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf), draft N1570 (2011), §6.2.4 dan §6.7.9 tentang masa penyimpanan dan inisialisasi.

Daftar rujukan umum: [[References & Research Sources]].
