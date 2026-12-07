---
title: CPU Fundamentals
tags:
  - computer-science
  - computer-architecture
  - cpu
---

## Gambaran Umum

CPU mengubah instruksi mesin menjadi tindakan: membaca operand, melakukan operasi, menyimpan hasil, atau memilih alamat instruksi berikutnya. **ALU**, unit kontrol, dan register menangani peran berbeda dalam proses itu. Clock membantu mengatur kapan perubahan keadaan terjadi, tetapi frekuensi clock saja tidak menentukan kecepatan program. [1][2][3]

## Tujuan Belajar

- Membedakan prosesor, core, datapath, dan unit kontrol.
- Menelusuri aliran operand dari register ke ALU lalu kembali ke register.
- Menghubungkan frekuensi clock, periode, dan jumlah siklus.

## Prasyarat

Pahami komponen sistem dan ISA dari [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Fundamentals|Architecture Fundamentals]].

## 7. What Is a CPU?

**CPU** adalah bagian komputer yang menjalankan instruksi program dan mengubah keadaan sistem sesuai instruksi itu. Contohnya, CPU dapat menjumlahkan nilai, meminta load dari memori, atau melompati bagian kode berdasarkan sebuah kondisi. CPU berkoordinasi dengan cache dan perangkat lain, tetapi tidak menangani setiap pekerjaan sendiri. [1][2]

## 8. CPU (Central Processing Unit)

**Central Processing Unit** adalah kepanjangan CPU. Dalam pemakaian sehari-hari, satu prosesor fisik dapat berisi beberapa **core**, yaitu unit yang menjalankan alur instruksi. Core dapat memiliki register dan unit eksekusi masing-masing, sementara sejumlah resource, seperti tingkat cache tertentu, dapat dipakai bersama. Satu core juga dapat mendukung beberapa hardware thread, tergantung desainnya. [1][2][4]

## 9. ALU (Arithmetic Logic Unit)

**ALU** menjalankan operasi aritmetika dan logika seperti tambah, kurang, AND, OR, dan pengujian kondisi. Instruksi load dapat memakai operasi penjumlahan untuk menghitung alamat, walaupun data hasil load sendiri diperoleh dari hierarki memori. CPU nyata dapat memiliki beberapa unit eksekusi khusus; tidak semua operasi harus berjalan pada satu ALU umum. [1][2]

Diagram ini mengikuti aliran data untuk satu penjumlahan register. Garis dari unit kontrol menunjukkan pilihan operasi dan tujuan hasil. [1][2]

```mermaid
flowchart LR
  I["Instruksi yang didekode"] --> C["Unit kontrol"]
  C -->|pilih operand| R["Register file"]
  C -->|pilih operasi ADD| A["ALU"]
  R -->|baca dua nilai| A
  A -->|hasil| W["Tulis ke register tujuan"]
  C -->|atur register tujuan| W
```

## 10. Control Unit

**Control unit** menafsirkan informasi dari instruksi dan menghasilkan sinyal kontrol. Misalnya, untuk penjumlahan, kontrol memilih register sumber, memilih operasi tambah di ALU, dan mengizinkan hasil disimpan pada register tujuan. Untuk branch, ia membantu menentukan pilihan alamat instruksi berikutnya. [1][2]

## 11. Registers

**Register** adalah penyimpanan kecil dalam CPU yang dapat dibaca atau diperbarui sesuai aturan prosesor. **General-purpose registers** menyimpan operand dan hasil sementara. **Program counter (PC)** berkaitan dengan alamat instruksi, sementara fungsi **stack pointer** pada beberapa ISA dapat diberikan kepada register umum melalui kesepakatan software. **Register file** adalah kumpulan register dan rangkaian untuk membacanya atau menulis hasil. [1][2]

### Contoh Praktis: Penjumlahan RISC-V

Jika `x1 = 7` dan `x2 = 5`, instruksi `add x3, x1, x2` menulis `12` ke `x3`. Register `x1` dan `x2` tetap menyimpan operand awal karena instruksi ini hanya menulis ke register tujuan `x3`. [2]

## 12. CPU Clock

**Clock** adalah sinyal waktu yang membantu menyelaraskan perubahan keadaan pada bagian rangkaian yang sinkron. Frekuensi menyatakan siklus per detik. Pada frekuensi tetap `2,5 GHz`, periodenya `1 ÷ (2,5 × 10⁹) s = 0,4 ns`. Delapan siklus memerlukan `3,2 ns` pada kondisi itu. [1][3]

Satu siklus tidak berarti satu instruksi selesai. Instruksi dapat memerlukan beberapa tahap, dan CPU dengan **pipeline** dapat menumpangtindihkan tahap instruksi yang berbeda. Waktu selesai juga dapat dipengaruhi penantian data. [3]

## Inti Materi

- Core menjalankan alur instruksi; satu prosesor dapat memiliki beberapa core.
- Register menyediakan operand, ALU mengolah nilai, dan unit kontrol mengarahkan tindakan.
- GHz menyatakan siklus per detik, sehingga tidak cukup untuk memperkirakan waktu program tanpa jumlah siklus.

## Latihan Mandiri

1. Mengapa satu prosesor empat core dapat menjalankan lebih dari satu alur instruksi pada saat yang sama?
2. Pada `add x3, x1, x2`, apa yang dilakukan ALU dan apa yang dikendalikan unit kontrol?
3. Jika `x3` mula-mula berisi `9`, berapa nilainya setelah contoh penjumlahan di atas?
4. Berapa periode clock `4 GHz`? Berapa lama delapan siklus pada frekuensi tetap itu?
5. Mengapa program belum tentu menyelesaikan empat miliar instruksi per detik pada CPU `4 GHz`?

<details>
<summary>Kunci jawaban</summary>

1. Core yang berbeda menyediakan resource eksekusi sehingga dapat mengerjakan alur berbeda secara serentak.
2. ALU menjumlahkan nilai. Unit kontrol memilih operand, operasi, dan register yang menerima hasil.
3. `12`. Hasil baru menggantikan nilai lama `x3`.
4. `0,25 ns` per siklus, sehingga delapan siklus membutuhkan `2 ns`.
5. Frekuensi mengukur siklus, bukan instruksi. Jumlah instruksi yang selesai per siklus bergantung pada prosesor dan beban.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/04. Computer Architecture/index|Computer Architecture]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/04. Computer Architecture/Instruction Execution|Instruction Execution]] — penggunaan ALU, register, dan kontrol dalam siklus instruksi.
- [[01. Foundations/Computer Science/04. Computer Architecture/Memory and Storage|Memory & Storage]] — data yang disuplai ke CPU.
- [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]] — konteks eksekusi dan keadaan register per thread.

## Referensi

1. _Computation Structures_, [Building the Beta](https://computationstructures.org/lectures/beta/beta.html), untuk datapath, register file, ALU, dan control logic.
2. RISC-V International, [RV32I Base Integer Instruction Set, Version 2.1](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html), spesifikasi edisi 20260120.
3. _Computation Structures_, [Pipelining the Beta](https://computationstructures.org/lectures/pbeta/pbeta.html), untuk clock, pipeline, dan CPI.
4. _Computation Structures_, [Parallel Processing](https://computationstructures.org/lectures/parallel/parallel.html), untuk pengaturan core dan hardware multithreading.

Daftar rujukan umum: [[References & Research Sources]].
