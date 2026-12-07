---
title: Virtual Memory & Address Translation
tags:
  - computer-science
  - memory
  - virtual-memory
  - paging
---

## Gambaran Umum

Program mengakses alamat virtual. Untuk membaca atau menulis RAM, CPU perlu menemukan alamat fisik yang sesuai dan memeriksa apakah operasi tersebut diizinkan. **Virtual memory** memberi proses ruang alamat yang dapat dipetakan secara independen, sementara mekanisme seperti page table dan TLB membantu menerjemahkan akses tersebut. [1][2][3][4]

## Tujuan Belajar

- Membedakan alamat virtual, alamat fisik, page, dan page frame.
- Menghitung indeks page table bertingkat dan alamat fisik dari contoh sederhana.
- Membedakan TLB miss, page fault, demand paging, dan swap.
- Membandingkan pembagian alamat dengan paging dan segmentation.

## Prasyarat

Pahami alamat byte dan address space dari [[01. Foundations/Computer Science/03. Memory/Memory Fundamentals|Memory Fundamentals]], serta kode, data, dan stack dalam [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]].

## 27. What Is Virtual Memory?

**Virtual memory** adalah mekanisme untuk memberi program pandangan atas memori melalui pemetaan, izin, dan aturan pemuatan halaman. Proses dapat memakai ruang alamat dengan celah, berbagi beberapa halaman secara sengaja, atau mengakses wilayah yang halamannya baru disiapkan saat diperlukan. Memori virtual tetap berguna tanpa swap karena translasi dan isolasi alamat tidak bergantung padanya. [1][2][5]

## 28. Virtual Address vs Physical Address

**Alamat virtual** adalah alamat yang digunakan instruksi program dalam konteks ruang alamat saat ini. **Alamat fisik** mengidentifikasi lokasi pada ruang alamat fisik yang dipakai perangkat keras, misalnya lokasi RAM. OS dapat memetakan alamat virtual yang sama pada dua proses ke frame fisik berbeda. Sebaliknya, beberapa pemetaan virtual dapat menunjuk ke frame yang sama untuk berbagi data. [1][2][4]

## 29. Memory Management Unit (MMU)

**Memory Management Unit (MMU)** adalah mekanisme perangkat keras yang menerjemahkan alamat dan menegakkan izin akses. Kernel mengatur pemetaan; MMU menggunakan pemetaan itu saat CPU mencoba mengakses memori. Misalnya, sebuah halaman bisa boleh dibaca tetapi tidak boleh ditulis. Jika operasi tidak dapat diselesaikan berdasarkan pemetaan dan izin saat itu, eksekusi dapat masuk ke penangan page fault. [1][4]

## 30. Pages & Page Frames

**Page** adalah blok dalam ruang alamat virtual. **Page frame** adalah slot yang sesuai pada memori fisik. Dengan halaman `4 KiB`, `12` bit terbawah alamat menjadi **offset** (posisi byte dalam halaman). Translasi mengganti nomor page dengan nomor frame tanpa mengubah offset. [2][4]

## 31. Paging

**Paging** membagi alamat menjadi blok berukuran tetap untuk suatu pemetaan. Halaman virtual berurutan dapat dipetakan ke frame fisik yang terpisah. Misalnya, page virtual yang berdekatan tidak perlu memakai dua frame RAM yang berdampingan. Sistem tertentu mendukung beberapa ukuran page, tetapi ukuran page dan peran offset harus konsisten pada pemetaan yang sedang digunakan. [2][4]

## 32. Page Tables

**Page table** menyimpan pemetaan dan metadata suatu ruang alamat. Sebuah **page table entry (PTE)** yang memetakan halaman resident dapat menunjuk frame dan menyertakan izin. Status lain dapat menunjukkan belum adanya pemetaan yang dapat dipakai. Detail bit berbeda menurut arsitektur dan OS; tabel ini bukan daftar isi byte halaman. [2][4]

## 33. Multi-Level Page Tables

Page table datar untuk ruang alamat besar dapat memerlukan banyak entri meskipun hanya sedikit alamat yang dipakai. **Multi-level page table** membagi nomor page menjadi beberapa indeks. Entri tingkat atas menunjuk ke tabel tingkat berikutnya jika cabang itu dibutuhkan, sehingga bagian ruang alamat yang tidak dipakai tidak perlu memiliki seluruh tabel tingkat bawah. Biaya tambahannya adalah pencarian bertingkat saat translasi belum tersedia di TLB. [3][4]

### Contoh Praktis: Pecah Alamat `0x12345678`

Gunakan model alamat virtual `32 bit`, page `4 KiB`, dan dua tingkat dengan pembagian `10 + 10 + 12 bit`. Ini contoh skema, bukan konfigurasi universal. [2][3]

| Bagian                 | Bit alamat | Nilai   |
| ---------------------- | ---------- | ------- |
| Indeks tingkat pertama | `31–22`    | `0x48`  |
| Indeks tingkat kedua   | `21–12`    | `0x345` |
| Offset                 | `11–0`     | `0x678` |

Jika entri tingkat kedua yang dipilih menunjuk ke frame `0x2A`, alamat fisik adalah `(0x2A × 0x1000) + 0x678 = 0x2A678`. Tabel menentukan nomor frame; offset `0x678` tetap sama. [2][3]

## 34. Translation Lookaside Buffer (TLB)

**TLB** adalah cache translasi alamat, berbeda dari cache CPU yang menyimpan isi instruksi atau data. Pada TLB hit, translasi yang tersimpan dapat dipakai jika pemeriksaan izin lolos. Pada TLB miss, sistem mencari pemetaan, misalnya dengan menelusuri page table. Mekanisme pengisian TLB dapat ditangani hardware atau melibatkan software, tergantung arsitektur. [3][4]

Diagram menyederhanakan jalur satu akses berbasis paging. TLB miss tidak menjadi page fault apabila pemetaan yang dapat dipakai tersedia. [3][4]

```mermaid
flowchart TD
  A["CPU membuat alamat virtual"] --> B{"Translasi ada di TLB?"}
  B -->|Ya| D{"Izin akses sesuai?"}
  B -->|Tidak| E{"Page table menyediakan pemetaan?"}
  E -->|Ya| D
  E -->|Tidak| F["Kernel menangani page fault"]
  D -->|Ya| G["Akses frame fisik dengan offset"]
  D -->|Tidak| F
```

## 35. Page Faults

**Page fault** adalah exception saat CPU tidak dapat menyelesaikan akses berdasarkan pemetaan atau izin yang berlaku. Kernel menilai penyebabnya. Akses yang sah tetapi belum memiliki halaman fisik dapat disiapkan dan instruksinya dicoba ulang. Sebaliknya, akses ke alamat yang tidak sah dapat dilaporkan ke proses, misalnya sebagai `SIGSEGV` pada Linux. Fault juga dapat terjadi saat penulisan sah perlu ditangani lewat copy-on-write. [4][5]

## 36. Demand Paging

**Demand paging** menyiapkan halaman saat benar-benar dibutuhkan. Jika pemetaan baru sah tetapi halamannya belum tersedia, penangan fault dapat menyediakan halaman berisi nol atau mengambil isi dari file atau swap, sesuai jenis pemetaan. Jadi page fault yang berhasil ditangani tidak selalu memerlukan disk I/O. [4][5]

## 37. Swapping

Pada sistem seperti Linux, **swap** menyediakan tempat untuk menyimpan halaman tertentu di luar RAM utama, misalnya di area swap pada file atau partisi. Halaman anonim yang dapat dikeluarkan dari RAM dapat ditulis ke swap dan dimuat kembali ketika dibutuhkan. Halaman file yang bersih sering bisa dibuang dan dibaca kembali dari file sumber, sehingga reclaim tidak selalu menulis halaman ke swap. [5]

Istilah _swapping_ kadang dipakai untuk pemindahan seluruh proses pada sistem historis. Pada pembahasan Linux di sini, unit yang dipindah adalah halaman. [5]

## 38. Segmentation

**Segmentation** dalam model klasik membagi ruang alamat menjadi wilayah logis dengan panjang berbeda, misalnya kode dan data. Setiap segmen memiliki **base** (alamat awal) dan **limit** (batas). Dalam model segmen yang tumbuh ke arah alamat lebih besar, alamat fisik dihitung sebagai `base + offset` hanya jika offset berada dalam panjang segmen. [1][6]

Misalnya, segmen mulai pada `0x4000` dengan panjang `0x0800` byte. Offset `0x0120` valid dan menghasilkan `0x4120`, tetapi offset `0x0800` sudah berada di luar segmen. Paging membagi alamat menjadi blok tetap, sedangkan segmentation memakai wilayah dengan panjang yang dapat berbeda. Istilah segmentasi ini membahas translasi alamat, bukan sekadar penamaan bagian seperti `.text` pada executable. [2][6]

## Inti Materi

- Translasi berbasis paging mempertahankan offset dan mengganti nomor page dengan nomor frame.
- Page table bertingkat menghemat penyimpanan tabel pada ruang alamat yang banyak celah.
- TLB miss meminta pencarian translasi; page fault memerlukan penanganan kernel.
- Demand paging dan swap mengelola kapan halaman berada di RAM; proteksi tetap berlaku saat halaman sudah resident.

## Latihan Mandiri

1. Untuk page `4 KiB`, berapa offset alamat `0xABCD`? Jika dipetakan ke frame `0x13`, berapa alamat fisiknya?
2. Mengapa tabel bertingkat berguna ketika hanya beberapa bagian dari ruang alamat dipakai?
3. CPU mengalami TLB miss, tetapi page table memiliki pemetaan resident dan izin yang benar. Apakah akses itu harus menjadi page fault?
4. Apa yang membedakan demand paging halaman nol dari memuat halaman kembali dari swap?
5. Sebuah segmen tumbuh ke atas dan berukuran `512 byte`. Apakah offset `512` masih valid?

<details>
<summary>Kunci jawaban</summary>

1. Offset `0xBCD`; alamat fisik `0x13000 + 0xBCD = 0x13BCD`.
2. Cabang tingkat bawah untuk bagian alamat yang tidak dipakai tidak perlu dibuat.
3. Tidak. Translasi dapat diperoleh dari page table tanpa page fault.
4. Halaman nol dapat disiapkan tanpa membaca isi lama dari swap. Swap-in memuat kembali isi halaman yang sebelumnya dikeluarkan.
5. Tidak. Offset yang valid adalah `0` sampai `511`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Advanced Memory Concepts|Advanced Memory Concepts]] — replacement, working set, copy-on-write, huge pages, dan NUMA.
- [[01. Foundations/Computer Science/03. Memory/Hardware Memory and Cache|Hardware Memory & Cache]] — cache data dan instruksi, sebagai pembanding TLB.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — pengelolaan memori dari sisi sistem operasi.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf) dan [Mechanism: Address Translation](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-mechanism.pdf).
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Paging: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf).
3. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Paging: Faster Translations (TLBs)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf) dan [Paging: Smaller Tables](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-smalltables.pdf).
4. The Linux Kernel Documentation, [Page Tables](https://docs.kernel.org/mm/page_tables.html), untuk hierarki, translasi, fault, dan proteksi.
5. The Linux Kernel Documentation, [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html); Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Beyond Physical Memory: Mechanisms](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf).
6. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Segmentation](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-segmentation.pdf).

Daftar rujukan umum: [[References & Research Sources]].
