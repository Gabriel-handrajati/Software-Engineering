---
title: OS Fundamentals & Architecture
tags:
  - computer-science
  - operating-systems
  - kernel
  - computer-architecture
---

## Gambaran Umum

Saat editor membuka file sementara pemutar musik tetap berjalan, keduanya memakai CPU, memori, dan perangkat yang sama. **Operating system** (OS) mengatur pemakaian bersama itu, memberi antarmuka yang bisa dipakai program, dan membatasi akses agar satu program tidak sembarang mengganggu yang lain. [1][2]

Cara OS membagi tanggung jawab antara kernel dan program di luar kernel memengaruhi bagaimana layanan berkomunikasi, bagaimana sistem dikembangkan, dan seberapa luas dampak sebuah kegagalan. [2][7][8]

## Tujuan Belajar

- Menjelaskan tugas sistem operasi, kernel, dan layanan di user space.
- Membedakan pengelolaan resource, abstraksi, dan perlindungan.
- Mengenali jenis OS berdasarkan pola penggunaan dan kebutuhan waktu.
- Membandingkan arsitektur monolithic, microkernel, hybrid, dan modular beserta trade-off-nya.

## Prasyarat

Cukup kenali CPU sebagai pelaksana instruksi, RAM sebagai memori kerja, dan perangkat penyimpanan sebagai tempat menyimpan data. Jika ingin melihat bagaimana instruksi dan data diwakili sebagai byte, baca [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]].

## 1. What Is an Operating System?

**Operating system** atau sistem operasi adalah perangkat lunak yang menyediakan lingkungan untuk menjalankan program serta mengelola dan melindungi resource komputer. **Kernel** adalah inti OS yang menjalankan fungsi berhak istimewa, misalnya penjadwalan CPU dan pengelolaan memori. [1][2]

Dalam penggunaan sehari-hari, nama OS juga dapat merujuk pada sistem yang siap dipakai, termasuk layanan sistem di luar kernel. Contohnya, Linux adalah nama kernel, sedangkan distribusi GNU/Linux menyertakan perangkat lunak tambahan seperti shell dan pengelola layanan. [2][9]

## 2. Why Do We Need an Operating System?

Tanpa OS, program pada sistem **bare-metal** harus mengatur perangkat dan sumber daya yang dibutuhkannya sendiri. Pendekatan itu masuk akal untuk sebagian perangkat dengan satu tugas. Ketika beberapa aplikasi harus berjalan bersama, OS menyediakan satu tempat untuk menangani pembagian CPU, akses perangkat, dan aturan izin. [1][2][5]

Misalnya, aplikasi dapat meminta membaca file tanpa mengetahui jenis controller penyimpanannya. OS menangani detail yang berbeda antarperangkat sekaligus memeriksa apakah proses punya izin untuk membaca file itu. [2]

## 3. OS Goals & Design Principles

Sasaran desain bergantung pada penggunaan sistem. Desktop mengutamakan respons interaktif, server dapat mengutamakan throughput, dan sistem real-time menilai apakah tugas selesai sebelum tenggat. Perlindungan, keandalan, dan biaya pemakaian CPU atau memori juga memengaruhi pilihan desain. Tidak semua sasaran dapat dioptimalkan sekaligus. [1][5]

Salah satu prinsip desain adalah membedakan **mechanism** dari **policy**. Mekanisme menentukan _bagaimana_ tindakan dapat dilakukan, sedangkan kebijakan menentukan _kapan_ atau _kepada siapa_ mekanisme itu diterapkan. Contoh: timer dan perpindahan konteks memberi OS cara memindahkan CPU dari satu proses ke proses lain; kebijakan scheduling memilih proses mana yang berjalan berikutnya. [2][3]

## 4. Operating System Services

Tabel ini menghubungkan layanan OS dengan kebutuhan program. Sebagian layanan disediakan kernel, sebagian lain dapat dijalankan oleh program di user space, tergantung arsitektur. [1][2][7]

| Layanan                     | Contoh kebutuhan                                                             |
| --------------------------- | ---------------------------------------------------------------------------- |
| Eksekusi program dan proses | Menjalankan aplikasi, menunggu proses selesai, atau mengakhiri proses.       |
| Pengelolaan memori          | Memberi ruang alamat dan melindunginya dari akses yang tidak diizinkan.      |
| File dan perangkat I/O      | Membuka file, menulis data, atau menerima input.                             |
| Komunikasi                  | Mengirim data antarprogram melalui pipe, atau lewat jaringan melalui socket. |
| Kontrol akses               | Memeriksa apakah identitas proses boleh melakukan operasi tertentu.          |

Program meminta operasi kernel melalui **system call**, yaitu antarmuka terkontrol seperti `open()` atau `read()`. Shell, desktop, dan utilitas adalah cara pengguna atau program memakai layanan itu; mereka tidak harus menjadi bagian kernel. [2]

## 5. OS as a Resource Manager

OS menentukan siapa mendapat resource, berapa banyak, dan kapan. **Scheduler** memilih proses atau thread yang siap memakai CPU. Pengelola memori mengatur pemetaan dan kepemilikan halaman memori. Sistem I/O menangani antrean permintaan perangkat. [1][2][3]

Satu resource dapat dibagi menurut waktu atau menurut kapasitas. Pada satu core, tugas bergantian memakai CPU. Pada memori, beberapa proses dapat memiliki alokasi yang berbeda pada saat bersamaan. Kebijakan bisa menimbang respons cepat, pemerataan, prioritas, atau tenggat sesuai tujuan sistem. [1][3][5]

## 6. OS as an Abstraction Layer

**Abstraksi** memberi program model yang lebih sederhana daripada perangkat fisik. Sebuah file terlihat seperti urutan byte, walaupun isi sebenarnya mungkin berada di beberapa blok penyimpanan. **Virtual address space** memberi setiap proses tampilan alamatnya sendiri, sementara kernel dan hardware mengatur pemetaan ke memori yang tersedia. [1][2]

Pengelolaan dan abstraksi menjawab dua pertanyaan berbeda. Abstraksi menjawab **apa yang dilihat program**; pengelolaan menjawab **bagaimana resource nyata dibagi untuk menyediakan tampilan itu**. Pada contoh file, aplikasinya membaca byte dengan `read()`, sementara OS menentukan apakah data tersedia di memori atau perlu diminta dari perangkat. [1][2]

## 7. Types of Operating Systems

Kategori berikut menggambarkan kebutuhan atau pola penggunaan. Satu sistem bisa masuk beberapa kategori; misalnya, OS untuk pengendali perangkat dapat sekaligus **embedded** dan **real-time**. [1][4][5][6]

| Jenis        | Fokus                                                                                                  | Contoh penggunaan                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Batch        | Menjalankan antrean job tanpa menunggu interaksi pengguna selama job berlangsung.                      | Pemrosesan tagihan malam hari.                                           |
| Time-sharing | Membagi waktu CPU agar beberapa sesi atau program mendapat respons interaktif.                         | Banyak pengguna bekerja melalui terminal pada satu mesin.                |
| Real-time    | Menyelesaikan tugas dalam tenggat, bukan sekadar cepat secara rata-rata.                               | Pengendali yang harus merespons pengukuran pada setiap siklus.           |
| Distributed  | Mengelola resource lintas beberapa komputer dengan antarmuka yang terintegrasi.                        | Plan 9 menyatukan akses resource lokal dan jarak jauh melalui namespace. |
| Embedded     | Menjalankan fungsi khusus pada perangkat dengan batas resource atau persyaratan perangkat tertentu.    | Pengendali perangkat yang menjalankan FreeRTOS.                          |
| Mobile       | Mendukung aplikasi bergerak dengan kebutuhan seperti layar sentuh, sensor, baterai, dan izin aplikasi. | Android pada perangkat ponsel.                                           |

Dalam Plan 9, **namespace** adalah tampilan hierarki nama tempat proses menemukan resource. Pada **hard real-time**, melewatkan tenggat dianggap kegagalan untuk tugas tersebut. Sistem time-sharing biasa mengejar respons yang nyaman bagi pengguna, tetapi respons yang cepat secara umum bukan jaminan tenggat. [3][4][5]

## 8. OS Architecture & Structure

**Arsitektur OS** menjelaskan letak tanggung jawab, batas hak akses, dan cara komponen berkomunikasi. Diagram ini menyederhanakan alur permintaan ke kernel. **User mode** membatasi hak program biasa, sedangkan **kernel mode** memungkinkan kernel menjalankan operasi yang lebih berhak istimewa. [2]

```mermaid
flowchart TD
  subgraph UserSpace["User space"]
    App["Aplikasi dan layanan sistem"]
    API["Pustaka atau antarmuka sistem"]
    App --> API
  end
  subgraph KernelSpace["Kernel space"]
    Entry["Antarmuka system call"]
    Core["Pengelola proses, memori, dan I/O"]
    Entry --> Core
  end
  API -->|system call| Entry
  Core --> Devices["CPU, RAM, dan perangkat"]
```

Perpindahan ke kernel mode untuk melayani system call tidak otomatis berarti CPU pindah ke proses lain. Perpindahan proses terjadi bila scheduler memang menjadwalkan proses atau thread lain. Diagram ini juga tidak berarti semua layanan OS wajib berada di dalam kernel. [2]

## 9. Monolithic vs. Microkernel Architecture

Perbedaan utamanya adalah **layanan mana yang berjalan dengan hak kernel**. **IPC** (_inter-process communication_) adalah cara proses saling mengirim data atau pesan. [2][7]

| Aspek              | Monolithic kernel                                                                        | Microkernel                                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Penempatan layanan | Banyak layanan inti, seperti filesystem dan driver, berjalan di kernel space.            | Kernel menyimpan mekanisme inti; banyak layanan lain bisa berjalan sebagai proses user space.                |
| Komunikasi         | Komponen di kernel dapat saling memanggil langsung.                                      | Permintaan ke layanan yang terpisah dapat memerlukan IPC.                                                    |
| Trade-off          | Jalur internal bisa lebih langsung, tetapi bug pada komponen kernel bisa berdampak luas. | Batas antarproses dapat membatasi dampak kegagalan; komunikasi dan pengelolaan layanan terpisah punya biaya. |

Linux adalah contoh kernel monolithic yang mendukung modul; seL4 adalah contoh microkernel. Ini bukan peringkat performa atau keamanan: hasilnya juga bergantung pada implementasi, beban kerja, dan komponen yang dipercaya. [2][7][8]

## 10. Hybrid & Modular Kernel Architecture

**Hybrid kernel** menggabungkan unsur dari beberapa pendekatan arsitektur. Contoh yang menyebut dirinya hybrid adalah **XNU** dari Apple, yang menggabungkan komponen Mach, BSD, dan kerangka driver IOKit. Istilah hybrid tidak menetapkan satu susunan baku untuk semua kernel. [8]

**Modular kernel** mendukung komponen yang dapat ditambahkan sebagai modul. Contohnya, Linux bisa memuat driver yang tidak dibangun langsung ke image kernel. Modul kernel tetap berjalan dengan hak kernel: modularitas mempermudah pengembangan dan penambahan fitur, tetapi tidak menyediakan isolasi user space seperti layanan microkernel. Karena itu, kernel dapat bersifat **monolithic sekaligus modular**. [2][8]

## Contoh Praktis: Editor Membaca File di Tengah Pemutaran Audio

Pada komputer satu core, editor dapat meminta data lewat `read()`. Jika data harus diambil dari penyimpanan, editor dapat menunggu. Saat itu scheduler bisa memilih thread audio yang siap berjalan. Ketika data editor tiba, thread editor kembali siap dan menunggu gilirannya. [1][2][3]

Dalam contoh ini, **file** adalah abstraksi bagi editor, **penjadwalan** mengatur pembagian CPU, dan **isolasi memori** membantu menjaga agar kedua aplikasi tidak sembarang mengakses alamat satu sama lain. Ketiganya bekerja bersama, tetapi menjawab kebutuhan berbeda.

## Kesalahan Umum

- **Menyamakan kernel dengan seluruh OS.** Distribusi siap pakai juga membawa layanan dan utilitas user space.
- **Menganggap system call selalu mengganti proses.** Pemanggilan bisa ditangani lalu kembali ke program yang sama.
- **Menyamakan real-time dengan “paling cepat”.** Real-time menekankan tenggat, termasuk saat sistem dalam kondisi yang diperhitungkan desain.
- **Menganggap kernel modular pasti microkernel.** Lokasi dan hak eksekusi modul lebih penting daripada cara modul ditambahkan.

## Inti Materi

- OS menyediakan layanan, membagi resource, dan menegakkan batas akses antarprogram.
- Kernel adalah bagian berhak istimewa; program biasa meminta layanan kernel melalui system call.
- Abstraksi menentukan apa yang dilihat aplikasi, sedangkan kebijakan resource menentukan bagaimana layanan diberikan.
- Perbandingan arsitektur kernel dimulai dengan pertanyaan: layanan mana yang berhak istimewa, dan bagaimana layanan itu berkomunikasi?

## Latihan Mandiri

1. Editor membaca sebuah file tanpa mengetahui letak blok disk. Sebutkan satu abstraksi dan satu keputusan pengelolaan resource yang terlibat.
2. Dua tugas memiliki rata-rata waktu respons sama, tetapi salah satunya kadang melewatkan tenggat wajib. Mengapa rata-rata saja tidak cukup untuk menilai sistem hard real-time?
3. Saat program memanggil `read()` dan datanya sudah tersedia, apakah kernel harus menjalankan proses lain terlebih dahulu? Jelaskan.
4. Sebuah driver berjalan sebagai proses user space yang berkomunikasi lewat IPC. Apa manfaat potensialnya jika dibandingkan dengan driver yang berjalan di kernel, dan apa biaya yang mungkin muncul?
5. Linux bisa memuat modul driver. Mengapa itu tidak otomatis menjadikannya microkernel?

<details>
<summary>Kunci jawaban</summary>

1. File sebagai urutan byte adalah abstraksinya. Contoh keputusan pengelolaannya: melayani data dari cache atau mengantrekan pembacaan dari perangkat.
2. Hard real-time menilai apakah tenggat dipenuhi dalam kondisi yang ditetapkan. Rata-rata yang baik bisa menyembunyikan keterlambatan sesekali.
3. Tidak. Kernel bisa melayani system call dan mengembalikan kendali ke program yang sama tanpa menjadwalkan proses lain.
4. Pemisahan proses dapat membatasi dampak bug driver dan, bergantung pada desain, memudahkan pemulihan layanan. IPC serta koordinasi proses dapat menambah biaya.
5. Modul Linux tetap berjalan di kernel space dengan hak kernel. Kemampuan memuat komponen terpisah adalah modularitas; microkernel memindahkan banyak layanan ke proses user space.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/File Systems and Storage Management|File Systems & Storage Management]] — file sebagai abstraksi dan bagaimana VFS meneruskan operasi.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — pemeriksaan akses dan isolasi proses.
- [[01. Foundations/Computer Science/01. Operating Systems/Boot Process and System Initialization|Boot Process & System Initialization]] — bagaimana kernel dan layanan mulai berjalan.
- [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]] — perbedaan kernel dan distribusi serta contoh layanan Linux.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Introduction to Operating Systems](https://pages.cs.wisc.edu/~remzi/OSTEP/intro.pdf), bab 2: abstraksi, virtualisasi, tujuan desain, serta sejarah batch dan time-sharing.
2. Russ Cox, Frans Kaashoek, dan Robert Morris, [_xv6: A Simple, Unix-like Teaching Operating System_](https://pdos.csail.mit.edu/6.1810/2025/xv6/book-riscv-rev5.pdf), revisi 5 (2025), bab 1–2 dan bab 4: antarmuka OS, organisasi kernel, dan system call.
3. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: The Process](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf), bagian _The Abstraction: A Process_, scheduling, dan konteks proses.
4. Rob Pike, Dave Presotto, Sean Dorward, Bob Flandrena, Ken Thompson, Howard Trickey, dan Phil Winterbottom, [Plan 9 from Bell Labs](https://9p.io/sys/doc/9.html), bagian _Design_ dan _Implementation of Name Spaces_, untuk contoh sistem terdistribusi.
5. FreeRTOS Project — [What Is FreeRTOS?](https://www.freertos.org/Why-FreeRTOS/What-is-FreeRTOS), untuk OS embedded; The Linux Kernel Documentation — [Deadline Task Scheduling](https://docs.kernel.org/scheduler/sched-deadline.html), untuk scheduling berbasis tenggat.
6. Android Open Source Project — [Architecture Overview](https://source.android.com/docs/core/architecture), diagram platform dan peran framework, layanan sistem, serta kernel.
7. Gernot Heiser, seL4 Foundation — [_The seL4 Microkernel: An Introduction_](https://sel4.systems/About/seL4-whitepaper.pdf), revisi 1.4.1 (2026), untuk layanan minimal microkernel dan pemisahan komponen sistem.
8. Apple Open Source — [XNU README](https://github.com/apple-oss-distributions/xnu#readme), definisi XNU sebagai hybrid kernel; The Linux Kernel Documentation — [Building External Modules](https://docs.kernel.org/kbuild/modules.html), untuk dukungan modul kernel yang dapat dimuat.
9. Debian Project — [About Debian](https://www.debian.org/intro/about), untuk hubungan kernel Linux dengan paket dan perangkat lunak distribusi.

Daftar rujukan umum: [[References & Research Sources]].
