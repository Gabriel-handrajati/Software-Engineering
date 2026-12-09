---
title: OOP Fundamentals
tags:
  - programming-fundamentals
  - oop
---

## Gambaran Umum

Object-oriented programming (OOP) menyusun program di sekitar objek yang memiliki keadaan dan perilaku. Sebagai contoh, keranjang belanja dapat menyimpan item sekaligus menyediakan operasi untuk menambah item dan menghitung jumlahnya. [1][2]

## Tujuan Belajar

- Membedakan cara mengorganisasi kode OOP dan prosedural.
- Membedakan class, objek, state, behavior, dan identity.
- Menelusuri bagaimana objek bekerja sama melalui antarmukanya.

## Prasyarat

Pahami parameter dan nilai balik dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]].

## 1. What Is Object-Oriented Programming?

**OOP** adalah pendekatan pemrograman yang mengorganisasi data dan operasi ke dalam objek. Objek menawarkan operasi melalui antarmuka, misalnya `keranjang.tambah("buku")`. Pemanggil tidak perlu mengetahui apakah item disimpan dalam array atau list untuk meminta penambahan. [1][2]

## 2. OOP vs Procedural Programming

Dalam pendekatan prosedural, operasi dapat dinyatakan sebagai fungsi yang menerima data secara eksplisit, misalnya `tambah(keranjang, "buku")`. Pada OOP, tugas itu dapat dinyatakan sebagai method pada objek penerima. Keduanya bisa menjaga aturan data bila dirancang dengan baik dan bisa dipakai bersama dalam satu aplikasi. Fungsi konversi satuan, misalnya, belum tentu membutuhkan objek yang menyimpan state. [1][2]

## 3. Object-Oriented Design

**Object-oriented design** menentukan tanggung jawab objek dan bagaimana objek bekerja sama. Mulailah dari kebutuhan dan perubahan yang perlu dijaga. Jika keranjang memiliki aturan jumlah item, keranjang dapat menjaga aturan tersebut; layar cukup mengirim masukan dan menampilkan hasil. Nama benda dalam kebutuhan dapat memberi petunjuk, tetapi tidak otomatis harus menjadi class. [1][3]

## 4. Objects

**Object** adalah entitas runtime. Dua objek keranjang dapat digunakan bersamaan tanpa harus memiliki daftar item yang sama. Variabel yang merujuk sebuah objek memberi cara untuk mengaksesnya melalui operasi yang disediakan. [1][2]

## 5. Classes

Dalam model berbasis class seperti Java, **class** mendefinisikan tipe dan implementasinya, termasuk field, method, serta constructor. **Instance** adalah objek konkret dari class. Satu definisi `Keranjang` dapat dipakai untuk membuat banyak instance. [1][2]

## 6. Object State, Behavior & Identity

**State** adalah keadaan objek saat ini, misalnya daftar item. **Behavior** adalah tindakan yang dapat dilakukan, seperti menambah item. **Identity** membedakan satu objek dari objek lain. Dua keranjang kosong bisa memiliki state setara tetapi tetap dua objek berbeda. Pada reference Java, `==` memeriksa apakah keduanya menunjuk objek yang sama (atau sama-sama `null`); `equals()` dapat mengenakan aturan kesetaraan nilai jika tipe mendefinisikannya. [1][2][4]

## 7. Object Interaction & Message Passing

Objek berinteraksi dengan meminta objek lain melakukan operasi. Dalam Java, ini biasa diwujudkan melalui pemanggilan method, bukan pengiriman pesan jaringan. Diagram mengikuti permintaan UI untuk menambah item tanpa mengakses internals keranjang. [1][2]

```mermaid
sequenceDiagram
  participant U as Layar toko
  participant K as Keranjang
  U->>K: tambah buku
  Note over K: Perbarui daftar item
  U->>K: jumlahItem
  K-->>U: 1
```

## Inti Materi

- Class mendefinisikan tipe; objek adalah instance yang ada saat program berjalan.
- Kesamaan state tidak membuat dua objek memiliki identitas yang sama.
- Tentukan siapa yang bertanggung jawab atas aturan state sebelum membagi pekerjaan ke objek.

## Latihan Mandiri

1. Dua keranjang berisi buku yang sama. Apakah keduanya harus merupakan objek yang sama?
2. Siapa yang sebaiknya menjaga aturan batas item, layar atau keranjang? Mengapa?
3. Bagaimana fungsi prosedural dan method OOP dapat menyatakan penambahan item yang sama?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Isinya dapat setara meski masing-masing memiliki identitas sendiri.
2. Keranjang, agar aturan tetap berlaku bagi pemanggil selain layar.
3. Fungsi dapat menerima keranjang secara eksplisit; method dipanggil pada keranjang sebagai objek penerima.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/OOP Design and Runtime|OOP Design & Runtime]]

## Referensi

1. Oracle, [Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/), _The Java Tutorials_.
2. Oracle, _Java Language Specification_, Java SE 21, [Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html), [Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html), dan [Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html).
3. MIT 6.031 Software Construction (Spring 2021), [Abstract Data Types](https://web.mit.edu/6.031/www/sp21/classes/10-abstract-data-types/).
4. Oracle, Java SE 21 API, [`Object.equals()`](<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)>).
