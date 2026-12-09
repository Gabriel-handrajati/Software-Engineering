---
title: Object Relationships
tags:
  - programming-fundamentals
  - oop
  - uml
---

## Gambaran Umum

Objek dapat saling terhubung tanpa harus mewarisi perilaku satu sama lain. Untuk memilih hubungan, tanyakan apakah objek hanya bekerja sama, apakah salah satunya memiliki bagian, atau apakah satu tipe dapat menggantikan tipe lain. [1][2]

## Tujuan Belajar

- Membaca association, aggregation, dan composition dalam UML.
- Membedakan kepemilikan bagian dari keberadaan sebuah reference.
- Memilih delegasi atau inheritance sesuai kontrak.

## Prasyarat

Pahami identity dan reference dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]].

## 29. Association

**Association** menyatakan hubungan antar-instance, misalnya pesanan dibuat oleh pelanggan. Hubungan ini tidak menyatakan bahwa pesanan memiliki lifecycle pelanggan. Pada model ini, setiap pesanan merujuk satu pelanggan, sementara seorang pelanggan bisa memiliki nol atau banyak pesanan. [1]

## 30. Aggregation

**Shared aggregation** digambarkan dengan diamond kosong di sisi keseluruhan. Ia kerap dipakai untuk hubungan whole–part yang tidak memiliki kepemilikan eksklusif, misalnya tim dan anggota yang dapat berpindah tim. UML tidak menetapkan semantik presisi universal untuk shared aggregation, jadi aturan berbagi dan lifecycle perlu dijelaskan terpisah. [1]

## 31. Composition

**Composite aggregation** atau **composition** memakai diamond terisi di sisi pemilik. Satu bagian menjadi milik maksimal satu composite pada satu waktu. Ketika composite dihapus, bagian yang masih menjadi miliknya ikut dihapus dalam model UML; bagian bisa dilepas lebih dulu jika model mengizinkan. Ini adalah aturan desain, bukan janji bahwa garbage collector Java akan menghapus dua objek pada waktu yang sama. [1][3]

Diagram menunjukkan tiga hubungan. Pesanan memiliki item yang tidak dibagi dengan pesanan lain; menghapus pesanan tidak berarti menghapus pelanggan. [1]

```mermaid
classDiagram
  Pelanggan "1" -- "0..*" Pesanan : membuat
  Pesanan "1" *-- "0..*" ItemPesanan : memiliki
  Tim o-- Anggota : menghimpun
```

## 32. Composition vs Inheritance

Dalam desain kode, **composition** sering berarti membangun perilaku dengan memakai objek lain dan **delegation** berarti meneruskan pekerjaan kepadanya. Penggunaan istilah ini tidak selalu menyiratkan kepemilikan eksklusif UML. **Inheritance** membangun subtype dengan mewarisi fitur tipe asal; subtype perlu memenuhi kontrak yang diandalkan pemanggil. [1][2]

### Contoh Praktis: Pilih Cara Mengirim Pesanan

Layanan pesanan dapat menerima objek `Pengirim` dan mendelegasikan pengiriman kepadanya. Implementasi email dan SMS dapat dipertukarkan selama memenuhi kontrak `Pengirim`. Membuat `Pesanan extends Pengirim` justru menyatakan pesanan dapat dipakai sebagai pengirim, hubungan yang tidak diperlukan oleh desain ini. [2]

## Inti Materi

- Association menyatakan hubungan; shared aggregation memberi konteks whole–part dengan aturan domain yang perlu dijelaskan.
- Composition dalam UML memberi batas kepemilikan yang lebih kuat.
- Delegasi membantu mengganti kolaborator; inheritance membutuhkan hubungan subtype yang memenuhi kontrak.

## Latihan Mandiri

1. Mengapa menghapus pesanan tidak menghapus pelanggan pada diagram?
2. Jika satu item yang sama boleh dimiliki dua pesanan sekaligus, apakah relasinya cocok sebagai composite aggregation?
3. Mengapa mendelegasikan pengiriman lebih sesuai daripada membuat pesanan mewarisi pengirim?

<details>
<summary>Kunci jawaban</summary>

1. Hubungannya association, tanpa aturan kepemilikan lifecycle pelanggan.
2. Tidak. Bagian composite hanya boleh memiliki satu pemilik composite pada satu waktu.
3. Pesanan membutuhkan operasi pengiriman tetapi tidak perlu dapat menggantikan objek pengirim.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/OOP Design and Runtime|OOP Design & Runtime]]

## Referensi

1. Object Management Group, [Unified Modeling Language (UML), versi 2.5.1](https://www.omg.org/spec/UML/2.5.1/About-UML) (2017), bagian Associations dan AggregationKind.
2. MIT 6.031 Software Construction (Spring 2021), [Abstract Data Types](https://web.mit.edu/6.031/www/sp21/classes/10-abstract-data-types/) dan [Specifications](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/).
3. Oracle, _Java Language Specification_, Java SE 21, [Execution: Finalization of Class Instances](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.6).
