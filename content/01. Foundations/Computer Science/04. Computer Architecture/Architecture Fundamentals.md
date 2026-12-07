---
title: Architecture Fundamentals
tags:
  - computer-science
  - computer-architecture
  - fundamentals
---

## Gambaran Umum

Dua prosesor dapat menjalankan kumpulan instruksi yang sama, tetapi menyelesaikan program dengan waktu berbeda. Untuk memahami alasannya, pisahkan aturan yang dilihat software dari cara hardware menerapkan aturan tersebut. Materi ini juga menunjukkan bagaimana CPU, memori, storage, dan perangkat I/O bekerja sebagai satu sistem. [1][2][3]

## Tujuan Belajar

- Membedakan architecture, ISA, dan microarchitecture.
- Menjelaskan hubungan CPU, RAM utama, storage, interconnect, dan I/O.
- Menelusuri alur instruksi dan membandingkan waktu CPU dengan jumlah siklus.

## Prasyarat

Pahami bit, byte, dan alamat dari [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]].

## 1. What Is Computer Architecture?

**Computer architecture** membahas bagaimana komputer dirancang untuk menjalankan program, termasuk perilaku yang terlihat oleh software dan hubungan antarbagian sistem. Pada batas software–CPU, **Instruction Set Architecture (ISA)** menetapkan instruksi yang tersedia dan maknanya, register yang terlihat, serta aturan akses memori. RISC-V adalah contoh keluarga ISA. [1][4]

## 2. Components of a Computer System

**CPU** menjalankan instruksi. **Main memory** menyediakan tempat kerja bagi kode dan data aktif. **Storage** menyimpan file dan program secara persisten. **Input/output (I/O)** menghubungkan komputer ke perangkat, misalnya keyboard, layar, atau jaringan. **Interconnect** membawa permintaan dan data antarkomponen. Diagram ini menyederhanakan hubungan itu; laptop modern dapat menggabungkan beberapa pengendali ke dalam satu chip. [1][2][5]

```mermaid
flowchart LR
  C["CPU"] <--> B["Interconnect"]
  B <--> M["Main memory"]
  B <--> S["Pengendali storage"]
  B <--> I["Pengendali perangkat I/O"]
  S <--> D["SSD atau HDD"]
  I <--> P["Keyboard, layar, atau jaringan"]
```

## 3. Hardware vs Architecture

**Hardware** adalah implementasi fisik: chip, rangkaian, modul memori, dan perangkat lain. **ISA** menyatakan apa yang harus dilakukan instruksi. **Microarchitecture** menyatakan bagaimana sebuah prosesor mewujudkan ISA, misalnya berapa tahap pipeline atau bagaimana cache disusun. Dua CPU dengan ISA yang kompatibel bisa menjalankan instruksi yang sama, walau ukuran cache dan waktu eksekusinya berbeda. Menjalankan binary lengkap juga memerlukan lingkungan yang sesuai, seperti OS dan ABI yang kompatibel. [1][2][4]

## 4. Functional Units of a Computer

Satu **functional unit** adalah bagian yang dilihat menurut tugasnya. Unit input menerima data; unit memori menyimpan instruksi dan data; unit output mengirim hasil. Di CPU, **datapath** membawa serta mengolah nilai, misalnya lewat register dan ALU. **Control unit** memberi sinyal yang menentukan bagian datapath mana yang bekerja. Pembagian fungsi ini tidak mengharuskan setiap unit menjadi perangkat fisik terpisah. [1][2]

## 5. How a Computer Executes Instructions

Compiler atau assembler menghasilkan instruksi mesin. Saat program berjalan, CPU memakai **program counter** untuk menemukan instruksi, lalu menafsirkan operasi dan operand-nya. Setelah instruksi dijalankan, hasilnya dapat mengubah register, memori, atau posisi instruksi berikutnya. Branch dapat mengalihkan alur, sehingga mesin tidak selalu menjalankan byte instruksi menurut urutan alamat. [1][2][4]

## 6. Performance in Computer Architecture

**Latency** mengukur waktu untuk menyelesaikan satu pekerjaan; **throughput** mengukur jumlah pekerjaan selesai per satuan waktu. Perbandingan CPU perlu memakai beban yang sebanding. Untuk model dengan frekuensi tetap, waktu CPU dapat dihitung dari `jumlah instruksi × CPI rata-rata ÷ frekuensi`, dengan **CPI** berarti siklus per instruksi. Waktu CPU tidak otomatis sama dengan waktu dari mulai hingga selesai yang dialami pengguna ketika ada penantian I/O. [3][5]

### Contoh Praktis: Clock Lebih Tinggi Belum Tentu Lebih Cepat

Untuk `10.000.000` instruksi pada contoh tanpa penantian I/O, CPU A memiliki CPI `1,2` pada `2 GHz`, sehingga waktu CPU `6 ms`. CPU B memiliki CPI `2,1` pada `3 GHz`, sehingga waktu CPU `7 ms`. B memiliki clock lebih tinggi, tetapi pekerjaan ini memerlukan lebih banyak siklus. Perbandingan tersebut berlaku untuk beban dan asumsi ini. [3]

## Inti Materi

- ISA mendefinisikan perilaku bagi software; microarchitecture menentukan cara hardware melaksanakannya.
- CPU, memori, storage, dan I/O memiliki peran berbeda dan berkomunikasi melalui interconnect.
- Waktu CPU dipengaruhi jumlah instruksi, CPI, dan frekuensi.

## Latihan Mandiri

1. Dua CPU mendukung ISA yang sama tetapi memakai ukuran cache berbeda. Perbedaan cache termasuk ISA atau microarchitecture?
2. Mengapa file program di SSD tidak memberi CPU semua data kerja secara langsung?
3. Apa perbedaan peran datapath dan control unit?
4. Jika `8.000.000` instruksi berjalan dengan CPI `1,5` pada `2 GHz`, berapa waktu CPU?
5. Server menyelesaikan lebih banyak request per detik, tetapi satu request tetap membutuhkan waktu yang sama. Metrik mana yang membaik?

<details>
<summary>Kunci jawaban</summary>

1. Microarchitecture. ISA dapat tetap sama walaupun cara implementasinya berbeda.
2. SSD menyediakan penyimpanan persisten, sedangkan instruksi dan data aktif diakses CPU melalui hierarki memori. OS dan pengendali storage membantu menyiapkannya.
3. Datapath memindahkan dan mengolah nilai; control unit memilih operasi yang harus dilakukan.
4. `8.000.000 × 1,5 ÷ 2.000.000.000 = 0,006 s`, atau `6 ms`.
5. Throughput membaik. Latency per request tidak berubah pada contoh itu.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/04. Computer Architecture/index|Computer Architecture]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/04. Computer Architecture/CPU Fundamentals|CPU Fundamentals]] — fungsi internal CPU.
- [[01. Foundations/Computer Science/04. Computer Architecture/Instruction Execution|Instruction Execution]] — alur fetch, decode, dan execute.
- [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Models and Concepts|Architecture Models & Concepts]] — bus, I/O, dan bottleneck.

## Referensi

1. MIT OpenCourseWare, 6.004 _Computation Structures_ (2017), [Instruction Set Architectures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c9/c9s1/).
2. _Computation Structures_, [Building the Beta](https://computationstructures.org/lectures/beta/beta.html), untuk datapath, control logic, register, dan memori.
3. _Computation Structures_, [Performance Measures](https://computationstructures.org/lectures/performance/performance.html) dan [Pipelining the Beta](https://computationstructures.org/lectures/pbeta/pbeta.html), untuk latency, throughput, dan CPI.
4. RISC-V International, [RV32I Base Integer Instruction Set, Version 2.1](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html), spesifikasi edisi 20260120.
5. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf).

Daftar rujukan umum: [[References & Research Sources]].
