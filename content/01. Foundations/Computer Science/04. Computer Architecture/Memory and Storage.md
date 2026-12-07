---
title: Memory & Storage
tags:
  - computer-science
  - computer-architecture
  - memory
  - storage
---

## Gambaran Umum

CPU memerlukan instruksi dan operand lebih cepat daripada storage biasa dapat menyediakannya satu per satu. Sistem membagi penyimpanan menjadi tingkatan: register dan cache dekat dengan core, RAM utama menampung data aktif, sedangkan SSD dan HDD menyimpan data yang perlu bertahan. Perbedaan ini terlihat ketika aplikasi membaca file pertama kali dan membacanya kembali. [1][2][4]

## Tujuan Belajar

- Membedakan cache CPU, RAM, ROM, dan secondary storage.
- Menjelaskan bagaimana SSD dan HDD mengakses data.
- Menelusuri jalur data dari storage serta membedakan cache CPU dari page cache OS.

## Prasyarat

Pahami peran CPU, memori, dan interconnect dari [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Fundamentals|Architecture Fundamentals]].

## 13. Cache Memory

**Cache CPU** menyimpan salinan blok instruksi atau data dekat dengan core. Saat blok tersedia, akses mengalami **hit**. Jika tidak tersedia, akses mengalami **miss** dan prosesor dapat mencarinya di tingkat berikutnya. Cache membantu karena program sering mengakses kembali data atau instruksi yang sama dan bagian lain yang berdekatan. Cache CPU tidak sama dengan page cache yang dikelola OS di RAM. [1][2][5]

## 14. RAM vs ROM

**RAM** (_Random Access Memory_) dalam konteks memori kerja memungkinkan lokasi dibaca dan ditulis. RAM utama yang umum berbasis DRAM dan bersifat **volatile**, yaitu isinya tidak bertahan tanpa daya. **ROM** (_Read-Only Memory_) menyimpan isi yang dimaksudkan untuk dibaca dan bertahan tanpa daya. Firmware modern juga dapat berada pada flash yang bisa ditulis ulang melalui mekanisme pembaruan. [2][3][4]

## 15. Primary Memory

Dalam catatan ini, **primary memory** merujuk pada **main memory**, yaitu memori kerja tempat instruksi dan data aktif tersedia bagi CPU melalui hierarki memori. Saat OS memetakan program, bagian yang dibutuhkan dapat dimuat ke RAM. Tidak semua isi executable harus berada di RAM sejak program mulai; halaman dapat disiapkan ketika diperlukan. [1][2][5]

## 16. Secondary Storage

**Secondary storage** menyimpan file, program, serta data yang perlu dipertahankan setelah program berhenti atau daya dimatikan. SSD dan HDD lazim diakses melalui operasi I/O yang dijalankan pengendali perangkat, dengan koordinasi OS. Untuk akses file biasa, CPU kemudian menggunakan data yang sudah disiapkan di memori. [2][4]

## 17. Storage (SSD & HDD)

- **HDD** menyimpan data di piringan magnetik berputar. Akses acak dapat memerlukan waktu memindahkan head dan menunggu bagian piringan yang sesuai berputar ke posisinya.
- **SSD** lazim menggunakan flash NAND dan pengendali yang memetakan alamat logis ke tempat penyimpanan internal. Tidak ada head mekanis; akses acak lazimnya lebih cepat daripada HDD, walaupun hasil bergantung pada perangkat dan beban kerja. [4]

Ukuran file yang sama belum tentu menghasilkan waktu I/O yang sama. Membaca banyak bagian kecil yang tersebar dapat memiliki biaya berbeda dari membaca satu rentang panjang berurutan, terutama pada HDD. [2][4]

## 18. Memory Hierarchy

Hierarki mengelompokkan resource dari yang cepat dan kecil hingga yang lebih besar dan relatif lambat. Diagram menunjukkan jalur konseptual membaca file yang belum tersedia di RAM. Storage memasok isi melalui I/O; setelah itu CPU dapat memakai blok yang relevan di cache. Diagram tidak berarti setiap load CPU meminta akses ke storage. [1][2][4][5]

```mermaid
flowchart LR
  S["File di SSD atau HDD"] -->|operasi I/O| M["Data file di RAM"]
  M -->|blok yang dibutuhkan| C["Cache CPU"]
  C -->|instruksi load| R["Register CPU"]
```

### Contoh Praktis: Baca Ulang Bagian File

Program membaca bagian file yang belum berada pada **page cache**, yaitu RAM yang dipakai OS untuk menyimpan halaman dari file. OS dapat meminta data dari SSD atau HDD dan menyimpannya di RAM. Ketika bagian yang sama dibaca lagi, page cache dapat menghindari I/O jika isinya masih ada. Saat program memakai byte itu, cache CPU masih dapat mengalami hit atau miss secara terpisah, karena unit dan kebijakan keduanya berbeda. [1][4][5]

## Inti Materi

- Cache CPU menyimpan blok untuk mempercepat instruksi dan akses data.
- RAM utama menampung data kerja; SSD dan HDD menyediakan penyimpanan persisten.
- Page cache OS dapat menghindari I/O storage tanpa menjamin hit di cache CPU.

## Latihan Mandiri

1. Mengapa cache berguna jika program berulang kali mengakses data yang sama?
2. Mengapa firmware yang tetap ada saat daya mati belum tentu berada pada ROM tradisional?
3. Mengapa membaca file yang sama dua kali tidak selalu berarti SSD harus membacanya dua kali?
4. Apa dua sumber penundaan mekanis pada HDD saat membaca lokasi yang tersebar?
5. Jika sistem punya page cache hit, apakah akses load berikutnya pasti L1 hit?

<details>
<summary>Kunci jawaban</summary>

1. Blok yang masih ada di cache dapat digunakan kembali tanpa mencari ke tingkat yang lebih lambat.
2. Flash juga bertahan tanpa daya, tetapi bisa ditulis ulang melalui mekanisme pembaruan.
3. Pembacaan kedua dapat memakai page cache di RAM jika halaman file belum dikeluarkan.
4. Perpindahan head menuju posisi yang sesuai dan penantian rotasi piringan.
5. Tidak. Page cache menyatakan data tersedia di RAM; blok yang dibutuhkan belum tentu ada di L1.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/04. Computer Architecture/index|Computer Architecture]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Hardware Memory and Cache|Hardware Memory & Cache]] — teknologi DRAM dan SRAM, cache L1–L3, serta latency dan bandwidth.
- [[01. Foundations/Computer Science/01. Operating Systems/File Systems and Storage Management|File Systems & Storage Management]] — file dan penyimpanan dari sudut pandang OS.
- [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Models and Concepts|Architecture Models & Concepts]] — interconnect, I/O, dan bottleneck.

## Referensi

1. _Computation Structures_, [The Memory Hierarchy](https://computationstructures.org/lectures/caches/caches.html).
2. Carnegie Mellon University, 15-213, [The Memory Hierarchy](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/11-memory-hierarchy.pdf) (2015).
3. NIST CSRC Glossary, [Read-Only Memory](https://csrc.nist.gov/glossary/term/read_only_memory); IBM, [What is flash memory?](https://www.ibm.com/think/topics/flash-memory).
4. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Hard Disk Drives](https://pages.cs.wisc.edu/~remzi/OSTEP/file-disks.pdf), [Flash-based SSDs](https://pages.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf), dan [I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf).
5. The Linux Kernel Documentation, [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html), bagian page cache dan memori virtual.

Daftar rujukan umum: [[References & Research Sources]].
