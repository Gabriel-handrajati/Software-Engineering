---
title: Variable Fundamentals
tags:
  - programming-fundamentals
  - variables
---

## Gambaran Umum

Variabel memungkinkan program memakai kembali suatu nilai dan memberi nama pada maknanya. Menyiapkan nama, memberi nilai pertama, dan mengganti nilai tidak selalu terjadi dalam langkah yang sama. [1][2]

## Tujuan Belajar

- Memilih identifier yang sah dan mudah dipahami.
- Membedakan deklarasi, inisialisasi, assignment, dan reassignment.
- Menelusuri pembaruan nilai dengan compound assignment.

## 1. What Is a Variable?

**Variabel** adalah entitas yang memberi program cara mengakses nilai yang disimpan atau diikat. Di Java, variabel diperlakukan sebagai lokasi penyimpanan bertipe. Di JavaScript, nama dapat berfungsi sebagai **binding**, yaitu pengaitan nama dengan nilai dalam suatu scope. Model persisnya bergantung pada bahasa. [1][2]

## 2. Purpose of Variables

Variabel memberi makna pada data, menyimpan hasil perhitungan, dan menyatakan keadaan yang berubah. `totalRupiah` lebih informatif daripada `x` saat nilai itu akan dipakai pada langkah pembayaran.

## 3. Identifiers

**Identifier** adalah nama yang dikenali sintaks, misalnya `jumlahItem`. Identifier juga dapat menamai fungsi atau class, jadi tidak semua identifier adalah nama variabel. [1]

## 4. Identifier Naming Rules

Dalam subset ASCII JavaScript, identifier dapat diawali huruf, `_`, atau `$`; digit boleh muncul setelah karakter pertama. JavaScript juga mendukung karakter Unicode tertentu. Nama peka huruf besar-kecil, dan kata yang dicadangkan seperti `class` tidak dapat dipakai sebagai nama variabel biasa. [1]

## 5. Naming Conventions

Konvensi adalah kesepakatan gaya, bukan aturan sintaks. `jumlahItem` memakai `camelCase`, sedangkan Python lazim memakai `snake_case` seperti `jumlah_item`. Ikuti konvensi proyek dan sebutkan satuan bila berpengaruh pada perhitungan, misalnya `durasiMs`. [3]

## 6. Variable Declaration

**Declaration** memperkenalkan nama pada scope. `let total;` mendeklarasikan binding JavaScript; ketika statement itu dijalankan, ia juga menginisialisasi binding dengan `undefined`. Di Java, `int total;` di dalam method mendeklarasikan variabel lokal tanpa langsung memberi nilai yang boleh dibaca. [1][2][4]

## 7. Variable Initialization

**Initialization** menetapkan nilai awal. `let total = 10;` menggabungkan deklarasi dengan initializer. Inisialisasi adalah aturan mengenai keadaan awal; diagram pada gambar tidak berarti bahwa tindakan ini selalu mengalokasikan memori baru. Nilai awal bisa berupa reference ke objek yang sudah ada. [1][2]

## 8. Variable Assignment

**Assignment** menetapkan nilai ke target. Pada `total = 20`, ekspresi di kanan dievaluasi dan nilainya ditetapkan pada binding `total` yang sudah ada. Tanda `=` bukan pengujian kesamaan. [1]

## 9. Reassignment & Compound Assignment

**Reassignment** mengganti nilai pada binding yang sudah diisi. **Compound assignment** menggabungkan operasi dan assignment: untuk variabel numerik sederhana, `total += 5` membaca `total`, menambah `5`, dan menyimpan hasilnya kembali. Jangan menggeneralisasi bahwa `+=` selalu membentuk nilai baru; beberapa tipe dan bahasa dapat memutasi objeknya. [1]

### Contoh Praktis: Ikuti Nilai Total

```javascript
let total = 10
total = 20
total += 5
console.log(total) // 25
```

Diagram memisahkan peran tiap langkah. Kotak pertama terjadi dalam satu statement, bukan dua baris yang wajib ditulis terpisah.

```mermaid
flowchart LR
  A["let total = 10: deklarasi dan inisialisasi"] --> B["total = 20: reassignment"]
  B --> C["total += 5: hasilnya 25"]
```

## Inti Materi

- Deklarasi memperkenalkan nama, inisialisasi memberi nilai awal, dan assignment menetapkan nilai.
- Satu statement bisa menggabungkan deklarasi dan inisialisasi.
- Aturan identifier berbeda dari konvensi penamaan.

## Latihan Mandiri

1. Mana yang bukan identifier JavaScript biasa: `jumlah2`, `2jumlah`, atau `_jumlah`?
2. Apa dua peran dari `let total = 10;`?
3. Berapa nilai `total` jika setelah contoh dilakukan `total -= 3`?

<details>
<summary>Kunci jawaban</summary>

1. `2jumlah`, karena digit tidak boleh menjadi karakter pertamanya.
2. Mendeklarasikan nama `total` dan menginisialisasinya dengan `10`.
3. `22`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/01. Variables/Values and Data Types|Values & Data Types]]
- [[01. Foundations/Programming Fundamentals/01. Variables/Variable Safety and Usage|Variable Safety & Usage]]

## Referensi

1. MDN Web Docs, [JavaScript Grammar and Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types); TC39, _ECMAScript Language Specification_, [Statements and Declarations](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html) dan [Expressions](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html).
2. Oracle, _Java Language Specification_, Java SE 21, [Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html).
3. Guido van Rossum, Barry Warsaw, dan Alyssa Coghlan, [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/), bagian _Naming Conventions_.
4. Oracle, _Java Language Specification_, Java SE 21, [Definite Assignment](https://docs.oracle.com/javase/specs/jls/se21/html/jls-16.html).
