---
title: Architecture Models & Concepts
tags:
  - computer-science
  - computer-architecture
  - io
  - performance
---

## Gambaran Umum

Komputer serbaguna dapat mengganti program tanpa mengubah rangkaiannya. Instruksi tersimpan sebagai data yang dapat diambil dari memori, sedangkan interconnect membantu CPU, memori, dan perangkat I/O bertukar informasi. Model arsitektur menjelaskan hubungan itu dan membantu menemukan bagian yang membatasi performa. [1][2][3]

## Tujuan Belajar

- Menjelaskan model von Neumann dan stored program.
- Membedakan informasi data, alamat, dan kontrol pada koneksi antarkomponen.
- Menelusuri contoh operasi I/O dan menghitung batas speedup akibat bottleneck.

## Prasyarat

Pahami bagian komputer dari [[01. Foundations/Computer Science/04. Computer Architecture/Architecture Fundamentals|Architecture Fundamentals]] dan alur fetch dari [[01. Foundations/Computer Science/04. Computer Architecture/Instruction Execution|Instruction Execution]].

## 25. Von Neumann Architecture

Model **von Neumann** menggambarkan CPU yang mengambil instruksi dan data dari suatu memori yang sama secara konseptual, lalu berinteraksi dengan perangkat I/O. Pemisahan fisik cache instruksi dan cache data pada CPU modern masih dapat berada di atas ruang memori yang sama. Diagram berikut menunjukkan hubungan logis, bukan jalur listrik yang diwajibkan setiap komputer. [1][2]

```mermaid
flowchart LR
  C["CPU: kontrol dan datapath"] <--> M["Memori untuk instruksi dan data"]
  C <--> I["Pengendali I/O"]
  I <--> D["Perangkat"]
  I -->|transfer DMA jika didukung| M
```

## 26. Stored Program Concept

**Stored program** berarti instruksi disimpan dalam bentuk bit dan dapat diambil dari memori untuk dijalankan. Untuk beralih dari menjalankan editor ke kalkulator, komputer dapat menyiapkan instruksi program lain dan mengatur titik mulai eksekusinya; rangkaian ALU tidak perlu dihubungkan ulang. Konsep stored program menjelaskan bagaimana instruksi diperoleh. Model von Neumann juga menekankan bahwa instruksi dan data berbagi memori secara konseptual. [1]

## 27. Buses (Data Bus, Address Bus, Control Bus)

**Bus** membawa informasi antarunit. Dalam model bus paralel klasik, ada tiga peran utama: [2][3]

- **Data bus** membawa nilai instruksi atau data yang sedang dipindahkan.
- **Address bus** menyatakan lokasi memori atau perangkat yang dituju.
- **Control bus** membawa informasi pengendali, misalnya apakah operasi meminta baca atau tulis dan kapan transfer sah.

Pada transaksi baca, peminta menyatakan alamat dan operasi baca, lalu penerima mengembalikan data. Interconnect modern dapat membawa informasi yang sama dalam paket atau menggunakan jalur terpisah dengan aturan berbeda. Jadi, tiga peran ini tidak selalu berwujud tiga kumpulan kabel terpisah. [2][3]

## 28. Input/Output (I/O)

**I/O** mencakup pertukaran informasi dengan perangkat, misalnya membaca blok dari SSD atau mengirim data ke layar. CPU dan driver dapat mengatur pengendali lewat register perangkat. Pada **memory-mapped I/O**, beberapa alamat dipetakan ke register perangkat sehingga akses ke alamat itu berkomunikasi dengan perangkat, bukan RAM biasa. [2][3]

Untuk pemindahan data, **Direct Memory Access (DMA)** memungkinkan pengendali memindahkan data antara perangkat dan RAM tanpa CPU menyalin setiap unit data. CPU dan driver masih menyiapkan transfer, lalu dapat menerima **interrupt** sebagai notifikasi bahwa pekerjaan selesai atau perlu ditangani. [2][3]

## 29. Bottlenecks in Computer Architecture

**Bottleneck** adalah bagian yang paling membatasi target performa suatu beban. Jika banyak core menunggu data yang perlu dikirim dari RAM, mempercepat ALU saja mungkin sedikit membantu. Istilah **von Neumann bottleneck** menyoroti keterbatasan pemindahan informasi antara CPU dan memori. Cache dan interconnect yang lebih cepat dapat mengurangi tekanan pada jalur itu, tetapi program yang berbeda dapat dibatasi oleh compute, memori, atau I/O. [1][3][4]

## 30. Basic Performance Concepts

Bandingkan **latency**, yaitu waktu untuk satu pekerjaan, dan **throughput**, yaitu jumlah pekerjaan per satuan waktu. **Speedup** adalah waktu lama dibagi waktu baru untuk beban yang sama. Ukur bagian waktu yang benar-benar berubah; jika hanya satu bagian dipercepat, bagian lainnya tetap mengambil waktu. Ini inti **Amdahl’s Law** dalam model dengan beban tetap. [2][5]

### Contoh Praktis: Percepat Komputasi, Ukur Seluruh Pekerjaan

Anggap pekerjaan selesai dalam `100 ms`, terdiri dari `40 ms` komputasi dan `60 ms` I/O yang tidak bertumpang tindih. Jika komputasi menjadi `4×` lebih cepat dan I/O tetap:

- Komputasi baru: `40 ÷ 4 = 10 ms`.
- Waktu total baru: `10 + 60 = 70 ms`.
- Speedup keseluruhan: `100 ÷ 70 ≈ 1,43×`.

Dalam model ini, bahkan jika waktu komputasi mendekati nol, pekerjaan tetap memerlukan `60 ms` untuk I/O. Itulah sebabnya peningkatan komponen sebaiknya dinilai terhadap waktu seluruh beban. [5]

## Inti Materi

- Stored program memungkinkan CPU menjalankan instruksi berbeda tanpa mengubah rangkaian.
- Bus atau interconnect membawa data, alamat, dan informasi kontrol.
- DMA dapat memindahkan data tanpa CPU menyalin tiap unit; interrupt dapat memberi tahu CPU saat perangkat perlu ditangani.
- Speedup seluruh pekerjaan dibatasi oleh bagian yang tidak ikut dipercepat.

## Latihan Mandiri

1. Mengapa CPU yang punya L1 instruksi dan L1 data terpisah masih dapat menggunakan model memori bersama secara konseptual?
2. Dalam sebuah transaksi tulis pada bus sederhana, informasi apa yang dibawa oleh masing-masing peran data, alamat, dan kontrol?
3. Apa yang masih perlu dilakukan CPU atau driver bila transfer data memakai DMA?
4. Pada contoh `100 ms`, berapa waktu total dan speedup jika hanya I/O yang menjadi dua kali lebih cepat?
5. Mengapa mempercepat ALU tidak selalu membantu aplikasi yang sering menunggu data RAM?

<details>
<summary>Kunci jawaban</summary>

1. Kedua cache dapat melayani jenis akses berbeda, sementara instruksi dan data tetap dipetakan ke memori yang sama secara logis.
2. Data berisi nilai yang akan ditulis, alamat menunjuk tujuan, dan kontrol menetapkan operasi tulis beserta aturan waktunya.
3. Menyiapkan pengendali dan buffer yang diperlukan, lalu menangani penyelesaian atau error sesuai antarmuka perangkat.
4. Waktu baru `40 + 30 = 70 ms`; speedup sekitar `1,43×`.
5. Jika alur eksekusi sering tertahan karena data belum tersedia, mempercepat operasi ALU tidak menghilangkan waktu tunggu memori itu.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/04. Computer Architecture/index|Computer Architecture]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/04. Computer Architecture/Memory and Storage|Memory & Storage]] — jalur data dari perangkat persisten ke memori.
- [[01. Foundations/Computer Science/01. Operating Systems/I-O and Device Management|I/O & Device Management]] — interrupt, driver, dan DMA dari sudut pandang OS.

## Referensi

1. MIT OpenCourseWare, 6.004 _Computation Structures_ (2017), [Instruction Set Architectures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c9/c9s1/), bagian von Neumann dan stored program.
2. _Computation Structures_, [Building the Beta](https://computationstructures.org/lectures/beta/beta.html), [Interrupts](https://computationstructures.org/lectures/interrupts/interrupts.html), dan [Performance Measures](https://computationstructures.org/lectures/performance/performance.html).
3. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf), untuk bus, pengendali, interrupt, dan DMA.
4. John Backus, [Can Programming Be Liberated from the von Neumann Style? A Functional Style and Its Algebra of Programs](https://www.cs.cmu.edu/~crary/819-f09/Backus78.pdf), _Communications of the ACM_, 21(8), 1978, untuk pembahasan von Neumann bottleneck.
5. _Computation Structures_, [Parallel Processing](https://computationstructures.org/lectures/parallel/parallel.html), bagian Amdahl’s Law.

Daftar rujukan umum: [[References & Research Sources]].
