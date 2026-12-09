---
title: Values & Data Types
tags:
  - programming-fundamentals
  - variables
  - data-types
---

## Gambaran Umum

Nama `jumlah` belum memberi tahu apakah isinya angka `2`, teks `"2"`, atau penanda bahwa data belum ada. **Tipe** menentukan operasi yang masuk akal, sedangkan **binding** menentukan nilai yang tersedia melalui nama itu. [1][2][3]

## Tujuan Belajar

- Membedakan nama, nilai, objek, dan binding.
- Membandingkan static typing, dynamic typing, dan inferensi tipe.
- Menangani konversi dan nilai absen dengan sengaja.

## Prasyarat

Pahami assignment dari [[01. Foundations/Programming Fundamentals/01. Variables/Variable Fundamentals|Variable Fundamentals]].

## 10. Variables, Values & Objects

Pada Python, nilai direpresentasikan oleh objek yang mempunyai identitas, tipe, dan nilai. Nama `jumlah` dapat diikat ke objek integer `2`. Java membedakan nilai primitif dan nilai reference; jangan menganggap model “semua nilai adalah objek” berlaku pada semua bahasa. [1][3]

## 11. Name Binding

**Name binding** mengaitkan nama dengan suatu nilai atau objek dalam scope tertentu. Pada Python, `a = [2]` lalu `b = a` memberi dua nama ke list yang sama. `b = [3]` mengubah binding `b`, bukan list yang dirujuk `a`. Diagram menunjukkan perubahan pada binding, bukan penyalinan isi list. [1][2]

```mermaid
flowchart LR
  A["Sebelum: a dan b"] --> B["List berisi 2"]
  C["Sesudah: a"] --> B
  D["Sesudah: b"] --> E["List baru berisi 3"]
```

## 12. Type Declaration & Annotation

`int jumlah = 2;` mendeklarasikan tipe variabel di Java. `jumlah: int = 2` memberi anotasi pada Python. Type checker dapat memakai anotasi Python, tetapi interpreter biasa tidak otomatis menolak assignment berikutnya hanya karena tipenya tidak cocok dengan anotasi. [2][3][4]

## 13. Static vs Dynamic Typing

Dalam **static typing**, jenis operasi yang sah diperiksa menggunakan informasi tipe sebelum eksekusi; Java menolak sejumlah kombinasi saat kompilasi. Dalam **dynamic typing** Python, nilai tetap memiliki tipe, tetapi nama dapat diikat ulang ke objek bertipe lain dan banyak pemeriksaan terjadi saat operasi dijalankan. [1][3]

## 14. Type Inference

**Type inference** menentukan tipe dari konteks, misalnya dari initializer. Di Java, `var jumlah = 2;` pada deklarasi lokal menginferensi `int`. Ini bukan dynamic typing: `jumlah = "dua";` sesudahnya tetap tidak sesuai tipe. [3][5]

## 15. Primitive vs Reference Types

Di Java, `int` dan `boolean` adalah tipe primitif. Variabel bertipe class, interface, atau array menyimpan nilai reference atau `null`. Menyalin nilai reference tidak membuat objek kedua. Pembagian tipe ini spesifik bahasa: `int` di Python adalah tipe objek. [1][3]

## 16. Type Compatibility

**Compatibility** menentukan apakah nilai atau ekspresi boleh dipakai pada suatu konteks. Java menerima `long jumlah = 2;` melalui widening dari `int`, tetapi `int kecil = 2L;` tidak sah tanpa konversi yang sesuai. Aturan assignment tidak selalu sama dengan aturan setiap operator atau pemanggilan. [3]

## 17. Type Conversion & Coercion

**Conversion** mengubah representasi tipe. Konversi dapat eksplisit, seperti `Number("2")` di JavaScript, atau implisit (**coercion**) sesuai aturan operasi. `"2" + 3` menghasilkan `"23"` karena operator `+` melakukan penggabungan string dalam kasus ini. `Number("2") + 3` menghasilkan `5`. Konversi masukan juga perlu ditangani jika gagal atau menghasilkan nilai seperti `NaN`. [6]

## 18. Null, Undefined, None & Optional Values

JavaScript memiliki `undefined`, misalnya nilai awal `let nilai;`, dan `null`, yang sering dipakai untuk menandai ketiadaan yang disengaja. Python memakai `None`. **Optional value** berarti hasil bisa ada atau tidak; `int | None` adalah contoh anotasi Python untuk menyatakan kedua kemungkinan, tanpa memvalidasi runtime dengan sendirinya. Ketiadaan berbeda dari `0` atau string kosong yang sah. [1][4][6]

### Contoh Praktis: Bedakan Tidak Ada dari Nol

```javascript
function labelJumlah(jumlah) {
  return jumlah === undefined || jumlah === null ? "belum tersedia" : String(jumlah)
}

console.log(labelJumlah()) // belum tersedia
console.log(labelJumlah(0)) // 0
```

## Inti Materi

- Nama dan objek berbeda; assignment dapat mengganti binding tanpa mengubah objek.
- Inferensi tipe bukan dynamic typing.
- Pisahkan konversi tipe dan pemeriksaan ketiadaan nilai dari logika perhitungan.

## Latihan Mandiri

1. Apa tipe yang diinferensi Java untuk `var jumlah = 2;`?
2. Apa hasil JavaScript `"2" + 3` dan `Number("2") + 3`?
3. Mengapa pemeriksaan `if (jumlah)` tidak cukup jika nol adalah data sah?

<details>
<summary>Kunci jawaban</summary>

1. `int`.
2. String `"23"` dan angka `5`.
3. Nol juga diperlakukan sebagai falsy, sehingga akan tercampur dengan nilai absen pada filter itu.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/01. Variables/References and Memory|References & Memory]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Types and Functional Reasoning|Types & Functional Reasoning]]

## Referensi

1. Python Software Foundation, [Data model](https://docs.python.org/3/reference/datamodel.html).
2. Python Software Foundation, [Simple statements](https://docs.python.org/3/reference/simple_stmts.html).
3. Oracle, _Java Language Specification_, Java SE 21, [Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html) dan [Conversions and Contexts](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html).
4. Python Software Foundation, [`typing`](https://docs.python.org/3/library/typing.html), bagian anotasi dan `Optional`.
5. Oracle, _Java Language Specification_, Java SE 21, [Local Variable Declaration Statements](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.4).
6. MDN Web Docs, [JavaScript Grammar and Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types) dan [Addition](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition).
