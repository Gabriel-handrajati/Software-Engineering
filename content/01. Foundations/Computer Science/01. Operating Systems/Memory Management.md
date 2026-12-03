---
title: Memory Management
tags:
  - computer-science
  - operating-systems
  - memory
  - virtual-memory
  - linux
---

## Gambaran Umum

Dua proses dapat memakai alamat virtual yang sama tanpa mengakses lokasi RAM yang sama. OS mengelola pemetaan alamat, mengatur siapa yang boleh mengakses tiap wilayah, dan memutuskan halaman mana yang tetap berada di RAM ketika ruang terbatas. Perangkat keras membantu menerjemahkan alamat dan menegakkan izin. [1][2][4]

Konsep ini membantu menjelaskan kenapa `malloc()` berhasil tanpa langsung menambah banyak pemakaian RAM, kenapa page fault tidak selalu berarti program rusak, dan kenapa proses dapat dihentikan saat terjadi tekanan memori.

## Tujuan Belajar

- Menjelaskan hubungan alamat virtual, frame fisik, MMU, page table, dan TLB.
- Menelusuri bagaimana demand paging, swap, dan page replacement bekerja.
- Membedakan alokasi user space, alokasi kernel, copy-on-write, dan memory-mapped file.
- Membaca indikator tekanan memori serta menjelaskan kapan Linux dapat memakai OOM killer.

## Prasyarat

Pahami proses dan context switch dari [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]], hak eksekusi kernel dari [[01. Foundations/Computer Science/01. Operating Systems/Kernel and System Call Interface|Kernel & System Call Interface]], serta heksadesimal dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]].

## 36. What Is OS Memory Management?

**Memory management** adalah pengelolaan ruang alamat dan memori oleh OS. Kernel membuat atau melepas pemetaan, menetapkan izin, mengalokasikan memori fisik saat diperlukan, dan melakukan **reclaim**, yaitu mencoba mendapatkan kembali memori yang dapat dipakai ulang. [1][4]

OS juga dapat berbagi halaman tertentu secara terkontrol, misalnya agar beberapa proses tidak perlu memiliki salinan terpisah dari isi file yang sama. [4][8]

## 37. Physical vs. Virtual Memory

**Physical memory** dalam contoh ini adalah RAM yang benar-benar tersedia. **Virtual memory** memberi program ruang alamat yang tidak harus meniru letak RAM. Alamat virtual bisa merujuk ke frame RAM, atau ke wilayah sah yang belum memiliki frame saat ini. Sebagian alamat bahkan tidak dipetakan sama sekali. [1][2][4]

Memori virtual bukan nama lain untuk swap. Sistem tanpa swap tetap dapat memakai ruang alamat virtual dan proteksi halaman. [1][4]

## 38. Process Address Space

**Address space** adalah kumpulan alamat virtual dalam konteks proses. Wilayah yang biasa terlihat mencakup kode program, data, heap untuk alokasi dinamis, area pemetaan file atau pustaka, dan stack. Tata letak, posisi, dan ukuran masing-masing bergantung pada OS, arsitektur, serta konfigurasi proses. [1][8]

Alamat yang sama pada dua proses bisa menunjuk ke frame berbeda. Sebaliknya, dua alamat yang berbeda dapat sengaja menunjuk ke frame yang sama, misalnya untuk berbagi halaman dari sebuah pustaka. [1][4]

## 39. Memory Management Unit (MMU)

**MMU** adalah mekanisme perangkat keras yang membantu menerjemahkan alamat virtual dan memeriksa izin. Kernel menetapkan pemetaan; MMU memakai pemetaan itu saat CPU mengakses memori. Diagram ini menyederhanakan satu akses pada sistem dengan paging. [2][4]

```mermaid
flowchart TD
  VA["CPU: alamat virtual"] --> TLB["MMU mencari translasi pada TLB"]
  TLB -->|hit dan diizinkan| PA["Akses alamat fisik"]
  TLB -->|hit tetapi akses ditolak| Fault["Page fault ditangani kernel"]
  TLB -->|miss| PT["Cari pemetaan pada page table"]
  PT -->|pemetaan sah dan halaman tersedia| PA
  PT -->|halaman tidak tersedia atau akses ditolak| Fault
```

Izin dapat diperiksa juga saat TLB hit. Cara mengisi TLB saat miss bergantung pada arsitektur: ada yang menelusuri page table dengan perangkat keras, ada yang melibatkan software. [2]

## 40. Paging & Page Frames

**Paging** membagi ruang alamat virtual menjadi unit bernama **page** dan RAM menjadi slot yang cocok bernama **page frame**. Dalam contoh dengan page `4 KiB`, alamat virtual dipecah menjadi nomor page dan **offset**, yaitu posisi byte di dalam page. Saat diterjemahkan, yang diganti adalah nomor page dengan nomor frame; offset tetap. [2][4]

Contoh: `0x1234` berada pada page virtual `0x1` dengan offset `0x234`. Jika page itu dipetakan ke frame fisik `0xA`, alamat fisiknya `0xA000 + 0x234 = 0xA234`. Ukuran `4 KiB` dipakai untuk contoh; sistem dapat mendukung ukuran page lain.

## 41. Page Tables

**Page table** mencatat pemetaan dari page virtual ke frame fisik, beserta status dan izin. Entri yang relevan dapat memuat apakah halaman tersedia, boleh ditulis, atau bisa diakses dari user mode. Detail penamaan dan bit bergantung pada ISA serta OS. [2][4]

**Page table bertingkat** memungkinkan sistem tidak mengalokasikan seluruh tabel untuk alamat yang tidak dipakai. Ini berguna karena sebuah proses bisa memiliki ruang alamat luas dengan banyak celah yang tidak dipetakan. [2][4]

## 42. Translation Lookaside Buffer (TLB)

**TLB** adalah cache kecil untuk hasil translasi alamat, bukan cache isi file atau byte memori. Pada **TLB hit**, translasi yang sesuai sudah tersedia. Pada **TLB miss**, sistem harus menemukan translasi melalui mekanisme page table. Jika pemetaan dan izin sah, miss bisa diselesaikan tanpa page fault. [2][4]

Saat pemetaan berubah, translasi lama tidak boleh dipakai lagi. Cara penggantian atau invalidasi entri adalah bagian dari implementasi hardware dan OS. [2]

## 43. Page Faults & Demand Paging

**Page fault** adalah exception ketika CPU tidak dapat menyelesaikan akses berdasarkan pemetaan atau izin halaman saat ini. Pada **demand paging**, sistem menyiapkan isi page saat benar-benar diperlukan. [3][4]

1. CPU mencoba mengakses alamat dan memicu page fault.
2. Kernel memeriksa apakah alamat dan jenis aksesnya sah.
3. Jika sah, kernel dapat membuat halaman berisi nol, mengambil data dari file atau swap, atau menangani copy-on-write. Setelah pemetaan siap, instruksi dapat dicoba lagi.
4. Jika tidak sah, OS dapat melaporkan kesalahan ke proses, misalnya melalui `SIGSEGV` pada banyak kasus akses memori Linux. [3][4][8]

Page fault yang sah tidak selalu melibatkan akses disk. Halaman baru berisi nol, misalnya, dapat disiapkan tanpa membaca file.

## 44. Swapping

Dalam konteks Linux modern, **swap** menyediakan tempat di luar RAM utama, misalnya file atau partisi, untuk menyimpan halaman yang dapat dipindahkan saat reclaim. Halaman anonim, seperti data heap yang tidak punya file sumber, dapat dipindahkan ke swap jika tersedia. Ketika dibutuhkan lagi, isinya dikembalikan ke RAM. [3][4]

Linux tidak harus menulis semua halaman yang direclaim ke swap. Contohnya, halaman bersih yang berasal dari file dapat dibuang dari RAM lalu dibaca kembali dari file. Jika sistem terus-menerus memindahkan halaman dan memasukkannya kembali, pekerjaan aplikasi dapat melambat drastis. [3][4]

## 45. Page Replacement Algorithms

Ketika frame perlu dikosongkan, kebijakan **page replacement** membantu memilih halaman yang dilepas. Tabel ini membandingkan model pembelajaran; kebijakan reclaim Linux tidak identik dengan satu algoritme sederhana. [3][4]

| Kebijakan                   | Cara memilih korban                                                          | Pertimbangan                                                       |
| --------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| FIFO                        | Keluarkan halaman yang paling lama masuk.                                    | Sederhana, tetapi halaman yang sering dipakai tetap bisa keluar.   |
| LRU (_Least Recently Used_) | Keluarkan halaman yang paling lama tidak diakses.                            | Memakai riwayat akses; mencatat urutan tepat dapat berbiaya.       |
| Clock / second chance       | Tinjau halaman secara melingkar dan beri kesempatan kedua jika baru dirujuk. | Mendekati gagasan LRU dengan informasi akses yang lebih sederhana. |

Dengan tiga frame kosong dan urutan akses `1, 2, 3, 1, 4, 1`, FIFO menghasilkan `5` fault dan LRU `4`. Saat halaman `4` masuk, FIFO mengeluarkan `1` karena masuk pertama. LRU mengeluarkan `2` karena `1` baru saja dipakai. [3]

## 46. Memory Allocation in OS

Program biasanya meminta memori dinamis memakai allocator pustaka, misalnya `malloc()`. Allocator user space dapat memenuhi permintaan dari ruang yang sudah dikelolanya atau meminta wilayah tambahan dari kernel. Di Linux, allocator seperti glibc dapat memakai `brk()` atau `mmap()` sesuai kebutuhan. `free()` mengembalikan blok ke allocator; itu tidak menjamin RAM langsung dikembalikan ke OS. [5][6]

Alokasi ruang alamat juga berbeda dari menyiapkan RAM fisik. Pada sistem dengan demand paging, sebagian frame dapat disiapkan saat program pertama kali menyentuh wilayah tersebut. [3][4]

## 47. Memory Fragmentation

| Jenis    | Yang terjadi                                                                | Contoh                                                                                                         |
| -------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Internal | Ada ruang terbuang di dalam unit yang sudah dialokasikan.                   | Jika `5.000 B` memakai dua page khusus berukuran `4 KiB`, `3.192 B` pada page terakhir tidak terpakai.         |
| External | Ruang kosong tersebar, sehingga permintaan yang harus berurutan tidak muat. | Dua rentang kosong masing-masing tiga unit tidak dapat memenuhi permintaan empat unit yang harus bersebelahan. |

Paging memungkinkan page virtual yang berurutan dipetakan ke frame yang terpisah. Namun fragmentasi masih bisa terjadi, misalnya ketika kernel membutuhkan blok fisik berurutan atau allocator mengelola blok dengan ukuran berbeda. [2][4][5]

## 48. Copy-on-Write

**Copy-on-write** (CoW) menunda penyalinan sampai ada penulisan. Setelah `fork()` pada Linux, isi banyak halaman privat awalnya dapat berbagi frame antara induk dan anak. Jika salah satunya menulis halaman yang masih dibagi, kernel menyiapkan salinan privat dan memperbarui pemetaan untuk pihak yang menulis. [4][8]

Cara ini menghindari penyalinan halaman yang tidak pernah diubah. CoW tidak berlaku untuk semua pemetaan yang memang dimaksudkan untuk berbagi perubahan. [8]

## 49. Memory Protection & Isolation

Izin page membantu menentukan apakah kode boleh membaca, menulis, atau mengeksekusi wilayah tertentu. Kernel menetapkan aturan itu, dan perangkat keras memeriksanya saat akses. Ruang alamat terpisah mencegah satu proses memakai alamat virtualnya sebagai akses langsung ke data proses lain. [2][4]

Isolasi tidak melarang berbagi memori yang sengaja dibuat melalui antarmuka OS. Lihat [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] untuk hubungan isolasi dengan batas keamanan.

## 50. Kernel Memory Allocation

Kernel juga membutuhkan memori untuk struktur internal, halaman, dan buffer. Di Linux, **buddy allocator** mengelola kelompok page fisik, sementara allocator **slab** dapat menyimpan dan menggunakan kembali slot untuk objek kernel yang lebih kecil. [4][7]

Dua antarmuka Linux menunjukkan perbedaan penting: memori `kmalloc()` berurutan secara fisik, sedangkan `vmalloc()` menyediakan alamat kernel yang berurutan secara virtual tanpa mensyaratkan semua frame fisiknya berdampingan. Pemilihan allocator bergantung pada syarat pemakai, bukan ukuran saja. [7]

## 51. Memory-Mapped Files

**Memory-mapped file** memetakan isi file ke ruang alamat proses agar program dapat mengaksesnya melalui operasi memori. Di Linux, `mmap()` membuat pemetaan dan page dapat diisi saat diakses. [4][8]

- `MAP_SHARED`: perubahan dapat terlihat oleh pemakai lain yang memetakan wilayah yang sama dan dapat diteruskan ke file.
- `MAP_PRIVATE`: perubahan lokal memakai copy-on-write dan tidak ditulis kembali ke file sumber melalui pemetaan itu.

Berbagi perubahan lewat `MAP_SHARED` tidak otomatis menjamin perubahan sudah mencapai media penyimpanan. [8]

## 52. Out of Memory (OOM) Killer

Saat memori sangat terbatas, Linux dapat mencoba reclaim terlebih dahulu. Jika tekanan memori tidak teratasi dan kondisi pemicu terpenuhi, **OOM killer** dapat memilih proses untuk dihentikan agar memori tersedia kembali. Batas memori **cgroup** juga dapat memicu OOM di dalam kelompok tersebut walaupun host masih memiliki memori. [4][9]

Korban tidak selalu proses dengan penggunaan RAM terbesar; kebijakan dan konteks alokasi ikut menentukan. Alokasi tertentu juga dapat gagal tanpa memicu OOM killer. Saat mendiagnosis, periksa penggunaan memori serta apakah pembatasnya berlaku untuk seluruh host atau cgroup tertentu. [7][9]

## Contoh Praktis: Amati Pemetaan dan Memori Linux

Perintah baca-saja berikut menampilkan beberapa pemetaan shell sendiri dan indikator memori sistem. [10]

```bash
head -n 8 "/proc/$$/maps"
grep -E '^(MemAvailable|SwapTotal|SwapFree):' /proc/meminfo
```

Kolom alamat dan izin pada `maps` menggambarkan wilayah virtual, bukan ukuran RAM fisik yang sedang dipakai. `MemAvailable` memperkirakan memori yang bisa dipakai tanpa swapping. `SwapFree` menunjukkan kapasitas swap yang masih kosong, bukan sisa RAM.

## Kesalahan Umum

- **Menyamakan memori virtual dengan swap.** Swap adalah salah satu cara menangani tekanan RAM.
- **Menganggap TLB miss selalu menyebabkan disk I/O.** Pemetaan bisa ditemukan pada page table dan frame-nya sudah tersedia.
- **Menganggap `free()` langsung menurunkan pemakaian RAM proses.** Allocator dapat menyimpan ruang untuk permintaan selanjutnya.
- **Menganggap OOM selalu berarti seluruh host kehabisan RAM.** Sebuah cgroup bisa mencapai batasnya sendiri.

## Inti Materi

- Page table mencatat pemetaan, MMU menerjemahkan, dan TLB mempercepat translasi berulang.
- Page fault dapat menjadi bagian normal dari demand paging, tetapi juga dapat menandakan akses yang tidak sah.
- Alokasi alamat, ketersediaan frame RAM, dan ruang swap adalah hal berbeda.
- CoW, reclaim, dan batas cgroup memengaruhi kapan halaman ditempatkan, disalin, atau dilepas.

## Latihan Mandiri

1. Ukuran page `4 KiB`. Alamat `0x2456` berada pada page virtual `0x2` yang dipetakan ke frame `0xB`. Berapa offset dan alamat fisiknya?
2. Sebuah akses mengalami TLB miss, tetapi page table menunjukkan izin yang sah dan frame yang sudah tersedia. Apakah harus ada page fault atau disk I/O?
3. Mengapa penulisan pada halaman privat oleh anak setelah `fork()` tidak langsung mengubah data induk?
4. Apa perbedaan efek penulisan ke file antara `MAP_SHARED` dan `MAP_PRIVATE`?
5. Sebuah aplikasi di container dihentikan karena OOM, tetapi host masih punya RAM. Apa yang perlu diperiksa?

<details>
<summary>Kunci jawaban</summary>

1. Offset `0x456`; alamat fisik `0xB000 + 0x456 = 0xB456`.
2. Tidak harus. Translasi dapat ditemukan lewat page table dan akses dilanjutkan tanpa membaca disk.
3. CoW membuat salinan privat saat halaman yang masih dibagi ditulis, sehingga pemetaan induk tidak berubah.
4. `MAP_SHARED` dapat meneruskan perubahan ke file; `MAP_PRIVATE` membuat perubahan privat dan tidak menulisnya kembali lewat pemetaan itu.
5. Periksa batas dan kejadian OOM pada memory cgroup. Batas kelompok dapat tercapai sebelum memori host habis.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — proses, `fork()`, dan context switching.
- [[01. Foundations/Computer Science/01. Operating Systems/File Systems and Storage Management|File Systems & Storage Management]] — page cache dan sinkronisasi data.
- [[01. Foundations/Computer Science/01. Operating Systems/Virtualization and Containers|Virtualization & Containers]] — translasi alamat pada VM dan batas memori cgroup.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf).
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Paging: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf), [Paging: Faster Translations (TLBs)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf), dan [Paging: Smaller Tables](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-smalltables.pdf).
3. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Beyond Physical Memory: Mechanisms](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf) dan [Beyond Physical Memory: Policies](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf).
4. The Linux Kernel Documentation — [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html) dan [Page Tables](https://docs.kernel.org/mm/page_tables.html).
5. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf), untuk fragmentasi dan alokasi.
6. Linux man-pages — [`malloc(3)`](https://man7.org/linux/man-pages/man3/malloc.3.html), bagian _Notes_.
7. The Linux Kernel Documentation — [Memory Allocation Guide](https://docs.kernel.org/core-api/memory-allocation.html), untuk `kmalloc()`, `vmalloc()`, dan perilaku allocator; [Physical Memory](https://docs.kernel.org/mm/physical_memory.html), untuk buddy allocator.
8. Linux man-pages — [`fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html), bagian implementasi Linux; [`mmap(2)`](https://man7.org/linux/man-pages/man2/mmap.2.html), `MAP_SHARED`, `MAP_PRIVATE`, dan proteksi.
9. The Linux Kernel Documentation — [Out Of Memory Handling](https://docs.kernel.org/mm/oom.html) dan [Control Group v2: Memory](https://docs.kernel.org/admin-guide/cgroup-v2.html), khususnya `memory.max` dan `memory.events`.
10. Linux man-pages — [`proc_pid_maps(5)`](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html) dan [`proc_meminfo(5)`](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html).

Daftar rujukan umum: [[References & Research Sources]].
