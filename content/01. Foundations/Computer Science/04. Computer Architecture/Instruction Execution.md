---
title: Instruction Execution
tags:
  - computer-science
  - computer-architecture
  - instructions
  - risc-v
---

## Gambaran Umum

Instruksi mesin adalah bit yang ditafsirkan CPU menurut ISA. Alur **fetch → decode → execute** membantu menjelaskan bagaimana bit itu menjadi perubahan keadaan, misalnya menulis hasil ke register atau memilih cabang berikutnya. Contoh di sini memakai RISC-V RV32I dan membatasi satu penelusuran pada instruksi `ADDI`. [1][2]

## Tujuan Belajar

- Membedakan instruksi assembly dari encoding mesin.
- Menjelaskan peran PC, opcode, register, dan immediate.
- Menelusuri perubahan register dan PC pada satu instruksi.

## Prasyarat

Pahami ALU, register, dan unit kontrol dari [[01. Foundations/Computer Science/04. Computer Architecture/CPU Fundamentals|CPU Fundamentals]].

## 19. What Is an Instruction?

**Instruction** adalah operasi yang dapat dijalankan CPU sesuai aturan ISA. Instruksi memiliki aksi, seperti menambah nilai atau membaca memori, dan dapat menyatakan **operand** (masukan atau tujuan operasi). Operand dapat berupa nilai pada register, nilai yang dikodekan langsung, atau informasi yang dipakai untuk menghitung alamat memori. [1][2]

## 20. Machine Instructions

**Machine instruction** direpresentasikan sebagai pola bit. **Opcode** membantu mengenali kelompok operasi, dan field lain dapat menentukan variasi operasi atau operand. **Assembly** memakai nama yang mudah dibaca seperti `addi x5, x0, 7`; assembler menerjemahkannya menjadi encoding mesin `0x00700293` untuk RV32I. Instruksi itu menambahkan immediate `7` ke nilai register `x0` dan menulis hasil ke `x5`. [1][2]

## 21. Instruction Cycle

Model sederhana memisahkan pengambilan instruksi, interpretasi, dan pelaksanaannya. Sebagian instruksi juga menggunakan tahap akses memori atau **write-back** (menyimpan hasil ke register). Diagram ini menjelaskan alur logis satu instruksi; jumlah tahap dan siklus fisik dapat berbeda ketika CPU menumpangtindihkan pekerjaan lewat pipeline. [2][3]

```mermaid
flowchart LR
  P["PC menunjukkan alamat instruksi"] --> F["Fetch: ambil bit instruksi"]
  F --> D["Decode: tentukan operasi dan operand"]
  D --> E["Execute: lakukan operasi"]
  E --> W["Simpan hasil jika diperlukan"]
  W --> N["Lanjut ke PC berikutnya"]
```

## 22. Fetch

Pada **fetch**, CPU memakai PC untuk meminta byte instruksi. Cache instruksi dapat melayani permintaan bila isinya tersedia. Dalam contoh RV32I ini, instruksi berukuran `4 byte`, sehingga instruksi non-branch di `0x1000` memiliki alamat lanjutan `0x1004`. Aturan penentuan alamat lanjutan bergantung pada ISA, panjang instruksi, dan operasi kontrol alur. [1][2]

## 23. Decode

Pada **decode**, bit instruksi dipisahkan menjadi field yang diperlukan. Pada contoh `0x00700293`, opcode `0x13` menandai operasi immediate, `funct3 = 0` memilih `ADDI`, `rs1 = 0` menunjuk `x0`, `rd = 5` menunjuk `x5`, dan immediate bernilai `7`. Unit kontrol menggunakan informasi tersebut untuk memilih operasi dan tujuan hasil. [1][2]

## 24. Execute

Pada **execute**, hardware melakukan operasi yang didekode. Pada penjumlahan, ALU menghitung hasil; pada load/store, bagian eksekusi dapat menghitung alamat dan akses memorinya dilakukan melalui jalur memori; pada branch, CPU mengevaluasi kondisi dan menentukan alamat lanjutan. Tidak setiap instruksi menulis register atau mengakses memori data. [1][2]

### Contoh Praktis: Lacak `addi x5, x0, 7`

Mulai dengan `PC = 0x1000` dan isi `x5` lama apa pun. CPU mengambil encoding `0x00700293`, mendekode operasi tambah immediate, lalu ALU menghitung `0 + 7` karena `x0` selalu bernilai nol. Setelah hasil ditulis, `x5 = 7`. Pada alur biasa tanpa gangguan, instruksi berikutnya ada di `0x1004`. Instruksi ini tidak membaca operand dari memori data; pembacaan bit instruksinya tetap terjadi pada tahap fetch. [1][2]

## Inti Materi

- Instruksi mesin mengikuti layout field yang ditentukan ISA.
- Fetch memakai PC; decode mengenali operasi dan operand; execute melaksanakan perubahan yang diminta.
- Tahap logis tidak menetapkan jumlah siklus atau susunan pipeline yang seragam.

## Latihan Mandiri

1. Apa perbedaan `addi x5, x0, 7` dan `0x00700293`?
2. Apa peran opcode dibandingkan field `rd`?
3. Dengan contoh RV32I di atas, berapa `x5` dan alamat instruksi berikutnya jika `ADDI` dimulai di `0x2000`?
4. Mengapa instruksi load dapat menggunakan ALU meskipun tujuannya membaca memori?
5. Apakah jumlah kotak pada diagram menentukan jumlah siklus clock yang dibutuhkan satu instruksi?

<details>
<summary>Kunci jawaban</summary>

1. Bentuk pertama adalah representasi assembly; bentuk kedua adalah satu encoding mesin yang sesuai.
2. Opcode membantu menentukan kelompok operasi, sedangkan `rd` memilih register tujuan pada instruksi tersebut.
3. `x5 = 7` dan instruksi berikutnya berada di `0x2004` pada alur biasa.
4. ALU dapat menghitung alamat efektif dari register dasar dan offset; pemindahan data memakai jalur memori.
5. Tidak. Diagram menunjukkan pembagian fungsi logis, bukan jumlah siklus implementasi tertentu.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/04. Computer Architecture/index|Computer Architecture]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/04. Computer Architecture/CPU Fundamentals|CPU Fundamentals]] — datapath, unit kontrol, dan register.
- [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Fundamentals|Architecture Fundamentals]] — batas antara ISA dan implementasi.
- [[01. Foundations/Computer Science/04. Computer Architecture/Memory and Storage|Memory & Storage]] — jalur pengambilan instruksi dan data.

## Referensi

1. RISC-V International, [RV32I Base Integer Instruction Set, Version 2.1](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html), spesifikasi edisi 20260120, untuk model register, encoding, immediate, dan instruksi integer.
2. _Computation Structures_, [Instruction Set Architectures](https://computationstructures.org/lectures/isa/isa.html) dan [Building the Beta](https://computationstructures.org/lectures/beta/beta.html), untuk peran PC, decode, datapath, dan write-back.
3. _Computation Structures_, [Pipelining the Beta](https://computationstructures.org/lectures/pbeta/pbeta.html), untuk pemisahan tahap dan dampaknya pada eksekusi.

Daftar rujukan umum: [[References & Research Sources]].
