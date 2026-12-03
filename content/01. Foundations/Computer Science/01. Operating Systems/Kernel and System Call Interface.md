---
title: Kernel & System Call Interface
tags:
  - computer-science
  - operating-systems
  - kernel
  - system-calls
  - linux
---

## Gambaran Umum

Saat program membaca file, ia tidak harus mengendalikan perangkat penyimpanan secara langsung. Program meminta layanan lewat **system call**. CPU memasuki kode kernel melalui jalur yang ditetapkan, lalu kernel memeriksa permintaan dan mengembalikan hasil. Batas ini memungkinkan aplikasi memakai resource tanpa diberi hak kernel. [1][2]

Selain permintaan dari program, kernel juga menangani kejadian seperti data perangkat yang siap atau akses memori yang membutuhkan penanganan. Mengetahui jalur masuk tersebut membantu membedakan permintaan program, kejadian perangkat keras, dan kegagalan akses.

## Tujuan Belajar

- Menjelaskan tanggung jawab kernel serta perbedaan space, mode, dan tingkat privilege.
- Membedakan API, fungsi pustaka, dan system call beserta siklus pelaksanaannya.
- Mengelompokkan system call serta membedakan interrupt, exception, dan trap.
- Menjelaskan peran penangan interrupt dan modul kernel tanpa menyamakannya dengan program user space.

## Prasyarat

Pahami peran OS, kernel, dan layanan user space dari [[01. Foundations/Computer Science/01. Operating Systems/OS Fundamentals and Architecture|OS Fundamentals & Architecture]]. Contoh utama menggunakan Linux; detail register dan istilah kejadian CPU dapat berbeda antararsitektur.

## 11. What Is a Kernel?

**Kernel** adalah inti sistem operasi yang mengelola resource dan menegakkan batas akses. Kernel memiliki jalur terkontrol untuk menerima permintaan program, menangani kejadian perangkat, dan mengoordinasikan eksekusi. Shell, aplikasi, dan banyak layanan pendukung berjalan di luar kernel. [1][2]

## 12. Kernel Responsibilities

Tanggung jawab inti biasanya mencakup **penjadwalan** proses atau thread, **pengelolaan memori**, dan **perlindungan** resource. Kernel mengoordinasikan cara program berjalan bergantian, bagaimana alamat dipetakan ke memori, dan apakah operasi boleh diteruskan. [1][6]

Layanan file, jaringan, dan perangkat juga perlu dikoordinasikan. Lokasi implementasinya bergantung pada arsitektur OS: Linux menempatkan banyak fungsi tersebut di kernel, sedangkan desain microkernel dapat menyerahkan layanan tertentu ke proses user space. [1]

## 13. User Space vs. Kernel Space

**User space** adalah lingkungan tempat aplikasi dan layanan biasa beroperasi. **Kernel space** adalah wilayah yang digunakan kernel untuk kode dan datanya. Pemisahan ini menjaga agar aplikasi tidak dapat langsung mengakses data privat kernel. [1][6]

Perbedaan praktisnya terlihat saat `read(fd, buf, n)` menerima alamat buffer dari aplikasi. Kernel tidak boleh menganggap alamat dari user space otomatis valid. Jalur pemindahan data harus memperlakukan alamatnya sebagai alamat pengguna dan menangani kegagalan jika memori tidak dapat diakses. [2][6]

## 14. User Mode vs. Kernel Mode

**Mode** menjawab hak eksekusi CPU saat menjalankan instruksi. Dalam **user mode**, program dibatasi agar tidak dapat mengubah keadaan sistem yang dilindungi. Dalam **kernel mode**, kode kernel memiliki hak untuk menjalankan operasi administratif tingkat prosesor sesuai aturan arsitektur. [1][5]

Space dan mode berkaitan, tetapi bukan istilah yang sama: **space** membahas lingkungan atau wilayah memori, sedangkan **mode** membahas privilege CPU. Program tidak menjadi program kernel ketika memanggil `read()`; kernel menjalankan kode penangan pada jalur masuk yang ditetapkan, lalu kendali kembali kepada program. [1][2][5]

## 15. Privilege Levels & Protection Rings

**Privilege level** adalah tingkat hak eksekusi yang ditegakkan prosesor. Pada x86, tingkatan `0–3` sering disebut **protection rings**. Dalam pemisahan yang lazim, kernel berjalan di ring `0` dan aplikasi di ring `3`; keberadaan ring `1` dan `2` tidak berarti OS harus memakainya. [5]

Arsitektur lain dapat memakai model berbeda. RISC-V mencantumkan mode **U** (_User_), **S** (_Supervisor_), dan **M** (_Machine_), yang penggunaannya bergantung pada implementasi. Tujuannya serupa: membatasi operasi program biasa dan menyediakan jalur terkontrol untuk masuk ke kode berprivilege. [5]

## 16. What Is a System Call?

**System call** adalah permintaan terkontrol dari program ke kernel untuk melakukan suatu operasi. Misalnya, `read()` dapat meminta kernel membaca dari sebuah **file descriptor** (pegangan numerik untuk objek yang sudah dibuka). Program memberi argumen; kernel menentukan apakah operasi dapat dilakukan dan menghasilkan nilai atau kesalahan. [1][2]

System call bukan pemanggilan langsung ke alamat fungsi internal kernel. Program hanya dapat meminta operasi yang ditawarkan oleh antarmuka tersebut. [1][2]

## 17. System Call vs. API vs. Library Call

| Istilah                                   | Artinya                                                                                      | Contoh                                                                  |
| ----------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| API (_application programming interface_) | Kontrak yang dipakai pemanggil: fungsi atau operasi apa yang tersedia dan bagaimana dipakai. | Aplikasi memakai API seperti `read()` dari antarmuka POSIX.             |
| Library call                              | Pemanggilan fungsi yang diimplementasikan pustaka.                                           | `strlen()` dapat menghitung panjang string di user space.               |
| System call                               | Permintaan yang menyeberang ke kernel melalui aturan sistem.                                 | Wrapper `read()` biasanya meminta Linux membaca dari sebuah descriptor. |

Satu fungsi pustaka dapat tidak melakukan system call sama sekali, membungkus satu system call, atau menggunakan beberapa system call. Misalnya, API pustaka dapat menyediakan buffering, sehingga pemanggilan fungsi tulis di aplikasi belum tentu langsung menghasilkan satu `write()` ke kernel. [1][2][4]

## 18. System Call Interface

Di tingkat biner, **system call ABI** (_application binary interface_) menetapkan cara menyampaikan nomor operasi, argumen, dan hasil. Ini berbeda dari bentuk fungsi yang terlihat dalam kode sumber. Wrapper pustaka biasanya menyiapkan detail ABI. [2][3]

Sebagai contoh, Linux x86-64 menggunakan instruksi `syscall` untuk jalur masuk ini, dengan nomor system call di `rax` dan argumen pada register sesuai ABI. Aturan itu tidak otomatis berlaku untuk CPU lain. Dari sisi aplikasi C, pada contoh `read()` wrapper menampilkan kegagalan sebagai `-1` dengan `errno` yang memberi kode kesalahan. [2][3]

## 19. System Call Lifecycle (User → Kernel → User)

Diagram mengikuti satu pemanggilan `read()` biasa. Pemeriksaan dan hasil bergantung pada descriptor, buffer, serta data yang tersedia. [1][2][3][6]

```mermaid
sequenceDiagram
  participant App as Aplikasi (user mode)
  participant Lib as Wrapper pustaka
  participant K as Kernel
  App->>Lib: read(fd, buf, n)
  Lib->>K: Siapkan argumen dan masuk lewat system call
  Note over K: Periksa permintaan dan layani operasi
  K-->>Lib: Kembali ke user mode dengan hasil
  Lib-->>App: Jumlah byte, 0 saat EOF, atau -1 dan errno
```

1. Wrapper menyiapkan nomor operasi dan argumen. Instruksi masuk khusus membawa eksekusi ke titik masuk kernel.
2. Kernel memilih penangan yang sesuai dan memeriksa izin, descriptor, atau alamat memori sesuai kebutuhan operasi.
3. Kernel menjalankan pekerjaan. Jika `read()` harus menunggu data, thread dapat diblokir sehingga thread lain bisa berjalan.
4. Ketika operasi selesai, kernel menyiapkan hasil dan kembali ke user mode. Pada pembacaan file biasa dengan jumlah yang diminta bukan nol, `0` berarti akhir file (_end-of-file_ atau EOF). [1][2][3]

Masuk kernel mode bukan otomatis **context switch** (pergantian thread yang berjalan). Banyak system call selesai dan kembali pada thread yang sama tanpa menjadwalkan thread lain. [1]

## 20. System Call Categories

Daftar ini mengelompokkan contoh Linux berdasarkan tujuan. Satu operasi dapat berkaitan dengan beberapa kategori. [2]

| Kategori          | Contoh                             | Kegunaan                                                     |
| ----------------- | ---------------------------------- | ------------------------------------------------------------ |
| Proses            | `execve`, `wait4`                  | Mengganti program yang dijalankan atau menunggu proses anak. |
| File dan I/O      | `openat`, `read`, `write`, `close` | Membuka serta memakai descriptor.                            |
| Memori            | `mmap`, `munmap`                   | Membuat atau melepas pemetaan memori.                        |
| Komunikasi        | `pipe2`, `socket`, `connect`       | Menyiapkan saluran data antarproses atau jaringan.           |
| Metadata dan izin | `fstat`, `fchmod`                  | Membaca metadata atau mengubah mode file yang sudah dibuka.  |

## 21. Interrupts, Exceptions & Traps

| Istilah   | Pemicu                                                                         | Contoh                                                                               |
| --------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Interrupt | Kejadian yang tidak timbul langsung dari instruksi yang sedang dieksekusi.     | Perangkat memberi tahu bahwa transfer selesai.                                       |
| Exception | Kejadian yang timbul saat mengeksekusi instruksi.                              | _Page fault_ ketika memori yang diakses belum dipetakan dengan cara yang diperlukan. |
| Trap      | Istilah untuk perpindahan kendali yang definisinya bergantung pada arsitektur. | Pada RISC-V, transfer ke penangan akibat interrupt atau exception disebut trap.      |

**Page fault** tidak selalu berarti program salah: kernel dapat menyiapkan halaman yang memang sah diakses. Permintaan system call juga masuk lewat transfer kendali yang disengaja. Pada RISC-V, instruksi `ECALL` memicu exception sinkron; pada x86-64, Linux menyediakan jalur lewat instruksi `syscall`. [1][3][5][6]

## 22. Interrupt Handling & Interrupt Service Routines (ISR)

**Interrupt Service Routine** (ISR) atau interrupt handler adalah kode yang menanggapi interrupt. Prosesor dan kernel memilih penangan yang sesuai berdasarkan informasi dari mekanisme interrupt. [1][7]

Misalnya, setelah sebuah perangkat selesai memindahkan data:

1. Perangkat mengirim notifikasi dan CPU masuk ke jalur penanganan.
2. Handler membaca status serta mengakui atau membersihkan sumber interrupt jika perangkat memerlukannya.
3. Handler menyelesaikan pekerjaan mendesak atau menjadwalkan pekerjaan lanjutan. Pekerjaan yang lebih panjang dapat dipindahkan ke konteks lain, misalnya threaded IRQ, sesuai kebutuhan driver.
4. Eksekusi dilanjutkan; jika data yang ditunggu sudah siap, kernel dapat membangunkan thread yang menunggu. [1][7]

Handler yang berjalan dalam konteks interrupt perangkat keras perlu singkat. Bagian ini berbeda dari thread aplikasi yang hanya menunggu hasil `read()`. [7]

## 23. Kernel Modules & Loadable Kernel Modules

**Loadable kernel module** adalah komponen yang dapat dimuat ke kernel yang sedang berjalan, misalnya driver atau dukungan filesystem. Komponen yang sudah dibangun langsung ke kernel tidak perlu dimuat sebagai modul. Karena modul yang dimuat berjalan dengan hak kernel, kompatibilitas dengan kernel dan kebijakan pemuatan tetap penting. [8]

`lsmod` menampilkan modul yang sedang dimuat. `modinfo nama_modul` membaca informasi modul bila tersedia. Keduanya berbeda dari tindakan memuat modul: contoh di sini hanya memakai pemeriksaan baca-saja. Pembahasan penggunaan `modprobe` ada di [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]]. [8]

## Contoh Praktis: Amati System Call Program Sendiri

Pada Linux dengan `strace` dan file `/etc/os-release` yang dapat dibaca, jalankan contoh berikut. `strace` menelusuri proses `head` yang baru dimulai dan menampilkan system call yang cocok dengan filter. [9]

```bash
strace -e trace=openat,read,write,close head -n 1 /etc/os-release
```

Coba cari pembukaan `/etc/os-release`, ambil nomor FD pada hasilnya, lalu cocokkan dengan pemanggilan `read` berikutnya. Pembukaan pustaka saat program mulai juga dapat muncul. `head -n 1` menampilkan satu baris, tetapi GNU `head` dapat membaca beberapa baris sekaligus ke buffer sebelum menemukan batas baris pertama. Ini menunjukkan bahwa perilaku antarmuka program tidak selalu berkorespondensi satu banding satu dengan system call. [2][9]

## Kesalahan Umum

- **Menyamakan API dengan system call.** Sebagian fungsi pustaka bekerja seluruhnya di user space.
- **Menganggap system call membuat aplikasi berjalan sebagai kernel.** Kode kernel yang menangani permintaan; aplikasi tetap tunduk pada aturan user mode.
- **Menyamakan interrupt dan exception.** Interrupt perangkat dapat datang di luar alur instruksi yang sedang dijalankan; exception timbul dari eksekusi instruksi.
- **Menganggap semua driver harus muncul di `lsmod`.** Driver bisa sudah tertanam dalam image kernel.

## Inti Materi

- Kernel menyediakan titik masuk terkontrol dan menegakkan akses terhadap resource.
- System call ABI mengatur bagaimana program menyampaikan operasi; wrapper pustaka menyediakan antarmuka yang lebih mudah dipakai.
- Interrupt, exception, dan system call dapat memasuki kernel dari sebab yang berbeda. Masuk kernel tidak otomatis mengganti thread.
- Modul menambah fungsi kernel yang sedang berjalan, tetapi tetap berjalan dengan hak kernel.

## Latihan Mandiri

1. Mengapa `strlen()` biasanya tidak perlu system call, sedangkan `read()` dari sebuah file descriptor memerlukan layanan kernel?
2. Apa bedanya kernel space dan kernel mode dalam contoh `read(fd, buf, n)`?
3. Jika data sudah siap dan `read()` langsung selesai, apakah CPU harus menjalankan thread lain sebelum kembali ke aplikasi? Jelaskan.
4. Disk memberi notifikasi bahwa transfer selesai. Pada kejadian lain, sebuah instruksi akses memori memicu page fault. Mana interrupt dan mana exception?
5. `lsmod` tidak menampilkan driver yang ternyata sedang dipakai. Mengapa itu mungkin terjadi?

<details>
<summary>Kunci jawaban</summary>

1. `strlen()` bisa menghitung byte pada memori yang sudah dapat diakses program. `read()` meminta kernel menangani descriptor, aturan akses, dan sumber data.
2. Kernel space adalah lingkungan atau wilayah memori yang dipakai kernel. Kernel mode adalah tingkat privilege CPU saat menjalankan penangan `read()`; buffer pengguna tetap berasal dari user space.
3. Tidak. System call dapat selesai lalu kembali ke thread pemanggil. Pergantian thread diperlukan hanya jika scheduler memilih thread lain.
4. Notifikasi disk adalah interrupt. Page fault timbul dari instruksi akses memori, sehingga termasuk exception.
5. `lsmod` menampilkan modul yang dimuat secara terpisah. Driver itu dapat sudah dibangun langsung ke image kernel.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/OS Fundamentals and Architecture|OS Fundamentals & Architecture]] — peran OS dan pilihan letak layanan kernel.
- [[01. Foundations/Computer Science/01. Operating Systems/File Systems and Storage Management|File Systems & Storage Management]] — file descriptor, open file description, dan operasi file.
- [[01. Foundations/Computer Science/01. Operating Systems/I-O and Device Management|I/O & Device Management]] — interrupt, polling, driver, dan transfer DMA.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — pemisahan akses, isolasi proses, dan integritas modul kernel.

## Referensi

1. Russ Cox, Frans Kaashoek, dan Robert Morris, [_xv6: A Simple, Unix-like Teaching Operating System_](https://pdos.csail.mit.edu/6.1810/2025/xv6/book-riscv-rev5.pdf), revisi 5 (2025), bab 1, 2, dan 4: system call, hak eksekusi, traps, dan interrupt.
2. Linux man-pages — [`syscalls(2)`](https://man7.org/linux/man-pages/man2/syscalls.2.html), bagian _System Calls and Library Wrapper Functions_; [`read(2)`](https://man7.org/linux/man-pages/man2/read.2.html), argumen dan nilai balik.
3. Linux man-pages — [`syscall(2)`](https://man7.org/linux/man-pages/man2/syscall.2.html), bagian _Architecture Calling Conventions_; The Linux Kernel Documentation — [Kernel Entries on x86-64](https://docs.kernel.org/arch/x86/entry_64.html).
4. The Open Group, POSIX.1-2024 — [`read()`](https://pubs.opengroup.org/onlinepubs/9799919799/functions/read.html), contoh kontrak API; Linux man-pages — [`strlen(3)`](https://man7.org/linux/man-pages/man3/strlen.3.html) dan [`stdio(3)`](https://man7.org/linux/man-pages/man3/stdio.3.html), untuk fungsi pustaka dan buffering.
5. Intel, _80386 Programmer’s Reference Manual_ (salinan MIT) — [§6.3: Segment-Level Protection](https://pdos.csail.mit.edu/6.828/2018/readings/i386/s06_03.htm), tingkat privilege; RISC-V International, spesifikasi versi 20260120 — [Privileged Architecture: Introduction](https://docs.riscv.org/reference/isa/v20260120/priv/priv-intro.html) dan [Unprivileged Architecture: Introduction](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html), mode serta istilah interrupt, exception, dan trap.
6. The Linux Kernel Documentation — [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html) dan [Unreliable Guide to Hacking the Linux Kernel](https://docs.kernel.org/kernel-hacking/hacking.html), bagian pemindahan data dari atau ke user space.
7. The Linux Kernel Documentation — [Linux Generic IRQ Handling](https://docs.kernel.org/core-api/genericirq.html), bagian IRQ flow handling dan threaded IRQ.
8. The Linux Kernel Documentation — [Building External Modules](https://docs.kernel.org/kbuild/modules.html); kmod — [`lsmod(8)`](https://man7.org/linux/man-pages/man8/lsmod.8.html) dan [`modinfo(8)`](https://man7.org/linux/man-pages/man8/modinfo.8.html).
9. strace Project — [`strace(1)`](https://man7.org/linux/man-pages/man1/strace.1.html), opsi `-e trace=`; GNU Coreutils — [`src/head.c`](https://github.com/coreutils/coreutils/blob/master/src/head.c), fungsi `head_lines`.

Daftar rujukan umum: [[References & Research Sources]].
